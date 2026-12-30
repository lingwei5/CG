# 对象生命周期与内存管理

## UE 中并存哪两套内存管理体系

UE 里并存两套内存世界。弄清一个对象属于哪套世界，就能确定应该使用哪种创建方式和哪种指针。

| | **世界 A：UObject 宇宙** | **世界 B：普通 C++ 宇宙** |
|---|---|---|
| 包含谁 | 所有 `UObject` 派生类（`AActor`、`UActorComponent`、`UObject` 子类） | 普通 C++ 类、`F` 开头的结构体/类、Slate、引擎内部辅助类 |
| 谁管内存 | **GC（垃圾回收）**，标记-清扫，可达性分析 | **开发者自己**，或靠智能指针（引用计数 / RAII） |
| 能用 `new/delete` 吗 | **绝对不能** | 可以，但推荐用智能指针 |
| 能用 `TSharedPtr` 吗 | **绝对不能**（会双重释放/崩溃） | 正是它的主场 |

**最核心的一条规则：`UObject` 归 GC 管，普通 C++ 对象靠智能指针管，两套不能混。**

GC 能"看见" `UPROPERTY` 成员，靠的正是 `GENERATED_BODY` 生成的反射信息，这也是为什么 UObject 必须带 `GENERATED_BODY`、而普通 C++ 类不需要。

## UObject 有哪些创建方式，各自的使用时机是什么

`UObject` **永远不要 `new`**，只能使用引擎提供的工厂函数：

| 函数 | 用途 | 调用时机 | Outer | CDO/编辑器可见性 | 内存归属 | 运行时能否用 |
|---|---|---|---|---|---|---|
| `CreateDefaultSubobject<T>(Name)` | 创建默认子对象/组件（如 Mesh、碰撞体），也含普通 UObject 子对象 | **只能在构造函数里**调用 | 自动 = `this` | ✅ 进 CDO、可编辑、可序列化、可网络复制 | 随父对象，引擎托管 | ❌ 会崩 |
| `NewObject<T>(Outer, Class, Name)` | 运行时动态创建任意 UObject（含组件） | **任意时刻**（构造/BP 构造/BeginPlay/运行时） | 手动传，通常 `this` | ❌ 不进 CDO，属性面板不显示 | GC 回收 | ✅ |
| `SpawnActor<T>(Class, Loc, Rot)` | 在世界里生成 Actor（可见实体） | 运行时（也别在构造里） | Level/World | Actor 本身走 CDO 复制 | 加入 Level 的 Actor 数组 | ✅ |
| `SpawnActorDeferred<T>` + `FinishSpawning` | 延迟生成：生成 → 配置 → `FinishSpawning` 三段式，适合生成前要设置参数的场景 | 运行时 | 同上 | 同上 | 同上 | ✅ |

```cpp
// 构造函数里：默认组件
MeshComp = CreateDefaultSubobject<UStaticMeshComponent>(TEXT("MeshComp"));

// 运行时：普通 UObject
UMyObject* Obj = NewObject<UMyObject>(this);

// 运行时：世界里的 Actor
AMyActor* A = GetWorld()->SpawnActor<AMyActor>(AMyActor::StaticClass(), SpawnLoc, SpawnRot);
```

**构造要轻**：UObject 构造函数只设默认值、建子对象，不要在其中执行逻辑；初始化逻辑放 `BeginPlay()`。蓝图组件的构造发生在 `OnConstruction`。

### CreateDefaultSubobject 为什么只能在构造函数中调用

这是崩溃级的硬限制，而不是编码习惯：函数内部要取当前的 `FObjectInitializer`，而 `FObjectInitializer` 只在构造函数执行期间存在。在构造函数外调用 → 断言失败 → 直接崩编辑器。官方和社区的一致结论是：**Never use CreateDefaultSubobject outside a constructor**。

`CreateDefaultSubobject` 不止能建组件，也能建普通 UObject 子对象，只要它在构造函数里创建、Outer 是 `this`、成员标了 `UPROPERTY` 即可，不能把它和"组件"划等号。

### 运行时如何动态添加组件

运行时想动态添加**组件**时，`CreateDefaultSubobject` 用不了，正确做法是：

```cpp
UMyComp* Comp = NewObject<UMyComp>(this);        // Outer=this，别给固定 Name（用 NAME_None）
Comp->RegisterComponent();                       // 必须手动注册
Comp->AttachToComponent(Root, Rules);            // 需要的话再挂
AddInstanceComponent(Comp);                      // 可选：让它在编辑器 Details 里显示
```

- 不调用 `RegisterComponent` 的话，组件不会进入世界，Tick/渲染都不生效。
- 动态组件不要指定固定 Name（用 `NAME_None`）；必要时调用 `AddInstanceComponent`；挂接要在 `BeginPlay`/`OnConstruction` 里做（此时 socket 才有效）。

### NewObject 的 Outer 参数只是归属，不是保活保证

`NewObject(this)` 里的 `this` 只是 Outer，不是"保活保证"。不能把 `NewObject(this)` 当成"挂靠即安全"，仍要用 `UPROPERTY` 兜底，具体机制见后文"一个 UObject 由谁保活"一节。

### 创建方式速查表

| 目标 | 用什么 | 在哪调 | 别忘了 |
|---|---|---|---|
| 给 Actor 声明一个**默认组件** | `CreateDefaultSubobject<T>` | **构造函数** | 成员标 `UPROPERTY`、设 RootComponent / SetupAttachment |
| 给 Actor 声明一个**默认普通 UObject 子对象** | `CreateDefaultSubobject<T>` | **构造函数** | UPROPERTY + Instanced（想随 Actor 序列化） |
| **运行时**动态创建一个 UObject | `NewObject<T>(this)` | BeginPlay / 任意运行时 | 存进 UPROPERTY，否则会被 GC |
| **运行时**动态加一个组件 | `NewObject<T>(this)` + `RegisterComponent()` | BeginPlay / OnConstruction | 别指定 Name、`AddInstanceComponent`、再挂接 |
| 在世界里**生成一个 Actor** | `GetWorld()->SpawnActor<T>()` | 运行时 | 进 Level 数组自动保活，`Destroy()` 销毁 |
| 生成前要先设参数再完成 | `SpawnActorDeferred` → 配置 → `FinishSpawning` | 运行时 | 同上 |
| 非 UObject 类持有 UObject | `TStrongObjectPtr<T>` / 继承 `FGCObject` | 任意 | 别用 TObjectPtr 假装有 UPROPERTY |
| 纯 C++ 对象 | `TSharedPtr/TUniquePtr` | 任意 | 别用它们管 UObject |

创建方式可归纳为三句口诀："默认用 CreateDefaultSubobject（构造期）、动态用 NewObject、生成 Actor 用 SpawnActor"。

## Outer、Subobject 与 Component 三个概念有什么区别

### Outer（外部对象 / 逻辑归属者）

- 每个 UObject 都有一个 `Outer` 指针，指向"包住它的那个对象"。
- 所有 UObject 靠 Outer 串成一棵树，树根是 `UPackage`（`.uasset` 包）或引擎全局对象：

```
UPackage "/Game/Maps/TestMap"        ← 资产包（根）
└── UWorld                           世界
    └── ULevel (PersistentLevel)     关卡
        └── AMyCharacter             Actor
            ├── UStaticMeshComponent 组件，Outer = AMyCharacter
            └── UCameraComponent     组件，Outer = AMyCharacter
```

- 作用：**全名/路径**（`GetPathName()` 拼出 `/Game/.../MyCharacter.Mesh`）、**资产管理**（卸载 Package 连带回收）、**GC 集群优化**。
- `NewObject<T>(Outer)` 的第一个参数就是 Outer；传 `this` 表示当前对象是它的外部对象。
- **Outer 关系 ≠ GC 保活关系**。"A 是 B 的 Outer"并不自动让 A 保活 B，也不自动让 B 保活 A；真正决定生死的是 **UPROPERTY（及根集/容器）构成的强引用可达链**。Outer 主要提供**命名路径和逻辑归属**，并参与 GC 的"集群归并/一起清扫"优化，但它不等价于强引用。

### Subobject（子对象）

- **官方没有独立类型**，它是一个约定概念：**"一个 Outer 不是 UPackage 的 UObject，就叫它 Outer 的子对象"**。
- 通过 `CreateDefaultSubobject<T>()` 在构造函数里创建的，叫 **DefaultSubobject（默认子对象）**：它和类的 CDO 绑定，每个实例都会自动拥有一份，并记录进 CDO 的默认子对象表。
- 子对象**不一定是组件**，可以在普通 UObject 里用 `CreateDefaultSubobject` 建一个普通 UObject 子对象。
- 销毁/查找：`GetDefaultSubobjects()`、`GetObjectsWithOuter()`。

### Component（组件）

- 特指 **`UActorComponent` 及其子类**（如 `UStaticMeshComponent`、`UCameraComponent`）。
- **组件是子对象的一个特例**：专为 Actor 服务的、可挂载/可渲染/可碰撞的子对象。
- 组件是实例化（Instanced）的：同一个 Actor 类的每个实例都有自己独立的一份组件实例，不需要手动加 `Instanced` 说明符。
- 容器：`AActor` 有 `OwnedComponents` 数组持有所有组件，这就是"Actor 保活组件"的那条 UPROPERTY 链。

### 三者的关系

> **Outer 是"归属指针"（每个 UObject 都有）；Subobject 是"Outer 非 Package 的对象"这个集合（按 Outer 关系定义）；Component 是"专门给 Actor 用的、实例化子对象"（Subobject 的一个特例）。**
> 创建组件/默认子对象用 `CreateDefaultSubobject`（构造期内），运行时加普通子对象用 `NewObject(Outer)`。

## UObject 派生类的构造函数有什么特点

### 构造函数会被调用多次：CDO 一次加每个实例一次

构造函数不是"创建对象时调一次"，而是**每个 UClass 的 CDO 调一次 + 每个实例各调一次**，且 CDO 那一次是在"没有 World、没有游戏上下文"的空环境下执行的。

UE 为**每个 UClass 都创建一个 CDO（Class Default Object）**，作为该类所有实例的"模板"：

```
引擎启动 / 类加载
    └── 构造 CDO          ← 构造函数第 1 次执行（此时没有 World！）

每次 NewObject / SpawnActor / CreateDefaultSubobject
    └── 构造实例          ← 构造函数第 2、3、4... 次执行
```

构造函数里的代码会在"根本没有游戏对象"的时候也执行一遍，这是 UE 独有的、和普通 C++ 最大的区别。

### 构造函数中禁止做的事

| ❌ 禁止 | 原因 |
|---|---|
| `GetWorld()->SpawnActor(...)` | CDO 构造时 `GetWorld()` 返回 **nullptr**，直接崩 |
| 访问其他 Actor / 组件 | 此时世界还没建好，拿不到 |
| 加载资源（`LoadObject`、`StaticLoadObject`） | 拖慢启动，且 CDO 阶段加载的资源管理混乱 |
| 调用虚函数 | CDO 构造时虚表未完全建立（C++ 通用规则，UE 里更易踩） |
| 抛异常 | UE 默认禁用异常 |
| 做游戏逻辑 / 网络通信 / 计时器 | 该放 `BeginPlay` |

### 构造函数中应该做的事

```cpp
AMyActor::AMyActor()
{
    // ✅ 设默认值
    Health = 100.f;
    bReplicates = true;
    PrimaryActorTick.bCanEverTick = true;

    // ✅ 创建默认子对象（只能在这里！）
    MeshComp = CreateDefaultSubobject<UStaticMeshComponent>(TEXT("MeshComp"));
    RootComponent = MeshComp;

    CameraComp = CreateDefaultSubobject<UCameraComponent>(TEXT("Camera"));
    CameraComp->SetupAttachment(MeshComp);   // 挂接也在这里做
}
```

原则：**只设默认值、建默认子对象、设挂接关系、设标志位。** 一切依赖"世界存在"的逻辑，挪到 `BeginPlay`。构造函数只设"基线默认值"，让蓝图能够覆盖。

### 两种构造函数签名与 FObjectInitializer 的用途

| 签名 | 用途 |
|---|---|
| `AMyActor()` | 简单场景，直接 `Super()` |
| `AMyActor(const FObjectInitializer& ObjectInitializer)` | 需要**精细控制子对象**时用，必须 `Super(ObjectInitializer)` |

`FObjectInitializer` 的三个高级用途：

```cpp
AMyActor::AMyActor(const FObjectInitializer& OI)
    : Super(OI)
{
    // 1. 替换父类默认子对象的实际类（比如换成自己的子类）
    // OI.SetDefaultSubobjectClass<UMyMeshComponent>(TEXT("MeshComp"));

    // 2. 禁止创建父类的某个默认子对象
    // OI.DoNotCreateDefaultSubobject(TEXT("SomeComp"));

    // 3. 正常创建
    MeshComp = CreateDefaultSubobject<UStaticMeshComponent>(TEXT("MeshComp"));
}
```

### 蓝图子类的构造顺序

```
C++ 构造函数（CDO 与实例各一次）
    ↓
蓝图默认值覆盖（蓝图里改的属性值覆盖 C++ 默认值）
    ↓
OnConstruction()（每次在编辑器里移动/改属性、或运行时 Spawn 时调用）
    ↓
BeginPlay()（游戏开始，仅一次）
```

`OnConstruction` 是"根据当前属性重建视觉"的最佳位置（比如程序化生成、根据缩放调整网格），它会在编辑器里实时触发，而构造函数不会。

## CDO 是什么，由谁在何时创建

### 一个 UClass 只有一个 CDO

一个 UClass 有且仅有一个 CDO，全类所有实例共享这一个 CDO 当模板。CDO 挂在 `UClass` 上（`UClass::ClassDefaultObject`），不挂在实例上。实例通过 `GetClass()` 指向那个唯一的 `UClass`，再拿到那个唯一的 CDO。不是"每个实例一个、类型相同"，而是"**全类就一个，大家共用**"。

```
UClass (AMyActor::StaticClass())        ← 全程序唯一
   └── ClassDefaultObject (CDO)         ← 唯一一个！所有实例共享
          Health = 100
          Name   = "Default"

实例 A  ──GetClass()──▶ UClass ──▶ 同一个 CDO（只读模板，用来拷贝）
实例 B  ──GetClass()──▶ UClass ──▶ 同一个 CDO
实例 C  ──GetClass()──▶ UClass ──▶ 同一个 CDO
```

实例 A/B/C 各有自己的 Health、Name 内存（拷贝出来的），但它们背后没有各自的 CDO，而是共用那一个 CDO 当"出厂快照"。官方原话：**"每个 UCLASS 都保留一个称作 CDO 的对象"**。

### CDO 由谁创建

CDO 由引擎和 UClass 系统创建，而不是由开发者创建。引擎在**类注册 / 首次被需要**时自动创建它，走 `StaticAllocateObject`，打上 `RF_ClassDefaultObject` 标记。不要手动 new 它，也基本不该改它。

### CDO 的创建时机

| 类类型 | CDO 创建时机 |
|---|---|
| **C++ Native 类** | 所在**模块被加载**时（引擎启动阶段）。默认 `SetPreCreateCompiledInClassDefaultObjects(true)`，会**主动**为新注册的 UClass 构造 CDO；也可以设成 false 变成**懒创建**，首次 `GetDefault()` / `Class->GetDefaultObject()` / 首次 `NewObject` 时才建 |
| **蓝图类** | 蓝图**编译**时生成 `UBlueprintGeneratedClass`，CDO 立刻随之创建 |

触发 CDO 真正被构造（懒创建）的常见时机，满足任一即触发：

- 首次调用 `GetDefault<T>()` 或 `Class->GetDefaultObject()`；
- 首次 `NewObject` / `SpawnActor` 这个类（要先拿 CDO 当模板拷贝）；
- 编辑器打开该类的属性面板（要读默认值显示）。

无论哪种情况，CDO 都远早于任何游戏实例被创建。

### CDO 的生命周期

CDO **引擎启动/类加载时创建，引擎关闭才销毁**，与 `UClass` 同生命周期，贯穿整个程序运行。它**永不进 World、永不 Spawn**，因而也不带运行时状态，纯当模板。

### CDO 创建时会调用构造函数

CDO 本身是个**真实的类实例**（真实内存对象），构造它时**会调用 C++ 构造函数**。这就是"构造函数会先为 CDO 跑一次、再为每个实例各跑一次"的根源：

```
模块加载 → 建 CDO          → 构造函数第 1 次（此时无 World）
NewObject 实例 A → 拷贝 CDO → 构造函数又跑一次
NewObject 实例 B → 拷贝 CDO → 构造函数又跑一次
```

Native 类的构造函数每个实例都会真正执行（成本照付）；CDO 省的不是"构造函数调用"，而是"**默认值的再计算**"，对蓝图类尤其明显，Spawn 时直接 memcpy 拷贝 CDO，不用重跑蓝图图表。

### NewObject 如何用 CDO 初始化实例

`NewObject` 创建实例时，属性初始化阶段**以 CDO 内存为模板整体拷贝**：

1. **浅拷贝**：POD 属性（int/float/FVector）直接 `memcpy`；
2. **深拷贝**：`UPROPERTY` 对象指针触发子对象深拷贝（每实例一份子对象）。

```
CDO:  Health=100, Name="Default"
          ↓ memcpy + 深拷贝
实例A: Health=100, Name="Default"   ← 之后运行时改成 75 / "Player"，互不影响
实例B: Health=100, Name="Default"
```

正因为拷贝自同一个 CDO，改 CDO 会影响"之后"所有新实例，但不影响已存在的实例（除非编辑器 RerunConstructionScripts 主动同步）。

### CDO 的默认值由三层叠加而成

CDO 的最终值 = ①C++ 构造函数 → ②ini 配置覆盖 → ③蓝图/编辑器序列化值。"CDO = 构造函数结果"是错觉：**存在蓝图子类时，蓝图里改的默认值优先级高于 C++ 硬编码**。

### 运行时不应修改 CDO

`GetDefault<T>()` 拿 CDO 读默认值是安全的；**改它会影响所有后续实例**。CDO 不带运行时状态、不 PostLoad、生命周期跟 UClass 走，只应只读使用。

### CDO 要点小结

| 问题 | 答案 |
|---|---|
| 每个实例有自己的 CDO 吗？ | ❌ 没有。**全类唯一一个 CDO**，所有实例共享 |
| 只是类型一样吗？ | ❌ 不是"多个同类型 CDO"，是"**就一个**"。实例各自的是**普通实例内存**，不是 CDO |
| CDO 是谁创建的？ | 引擎 / UClass 系统，随模块加载或首次 `GetDefaultObject` 懒创建，打 `RF_ClassDefaultObject` 标记 |
| 什么时候创建？ | Native 类：模块加载（或懒创建）；蓝图类：编译即建。总之**远早于任何游戏实例** |
| CDO 存在哪？ | `UClass::ClassDefaultObject`，跟 UClass 同生命周期（引擎启动→关闭） |
| 实例默认值哪来？ | `NewObject` 时从这唯一的 CDO 拷贝 |
| 能改 CDO 吗？ | 只读使用；运行时改会影响所有后续实例 |

CDO 是"类"的出厂模具：一个类只有一副模具，挂在 `UClass` 上、随类加载由引擎造出来、活到引擎关闭；所有实例都从这同一副模具拷贝默认值，但各自拥有拷贝后的独立内存。

从反射到实例的完整链条：**反射（UCLASS/GENERATED_BODY）让引擎能登记类 → 引擎为类造唯一 CDO → GC 靠 UPROPERTY 反射信息做可达性 → NewObject 从 CDO 拷贝默认值**。CDO 正是反射系统在序列化与默认值方面的落点。

## 构造函数中的 CreateDefaultSubobject 如何在 CDO 和实例中产生子对象

### 因果顺序：构造函数执行 CreateDefaultSubobject 语句

`CreateDefaultSubobject` 是构造函数里的**一条语句**，它不会"触发构造函数"，而是"在构造函数执行过程中被执行"。准确的顺序是：**构造函数被调用 → 执行到 `CreateDefaultSubobject` 这句 → 产生子对象。**

```
CDO 构造 → 跑构造函数 → 执行 CreateDefaultSubobject → 产出 CDO 的子对象
实例构造 → 跑构造函数 → 执行 CreateDefaultSubobject → 产出实例的子对象
```

### CDO 的子对象是"原创"，实例的子对象是"复制"

`CreateDefaultSubobject` 这句代码在 CDO 和实例上**都执行了**，但**内部行为完全不同**：

| 构造对象 | `CreateDefaultSubobject` 实际干了什么 |
|---|---|
| **CDO** | **真正 `NewObject` 创建一个全新子对象**，挂在 CDO 下，并把"名字 + 类"登记进 `UClass` 的默认子对象描述表 |
| **实例** | **按名字去 CDO 的默认子对象表里找到模板，然后 Duplicate 一份**给当前实例，不是凭空再造一个 |

```cpp
AMyActor::AMyActor()
{
    MeshComp = CreateDefaultSubobject<UStaticMeshComponent>(TEXT("MeshComp"));

    // 内部逻辑（简化）：
    // if (当前正在构造 CDO)
    //      MeshComp = 全新 NewObject 一个 UStaticMeshComponent
    //      登记 "MeshComp" 到 CDO 的默认子对象表
    // else
    //      找到 CDO 上名为 "MeshComp" 的模板
    //      MeshComp = Duplicate(模板)   // 复制一份给本实例
}
```

结果是：**CDO 里有一份 `MeshComp`，每个实例里也各有一份 `MeshComp`**，且实例那份的初始属性来自 CDO 那份。

`CreateDefaultSubobject` 创建的子对象会**注册进 CDO 的默认子对象表**，每个实例化时，引擎按这张表**为每个实例复制一份**。由此可以推出：

- 子对象名在同一类里必须**唯一**（重复会断言）；
- 组件天然"每个实例独立一份"，不用手动标 `Instanced`；
- 构造函数里 `CreateDefaultSubobject` 的组件，**实例化时自动有，无需 `RegisterComponent`**。

### 子对象名字为什么必须唯一

实例化时是**按名字**去 CDO 表里找模板的：

```cpp
CreateDefaultSubobject<UStaticMeshComponent>(TEXT("MeshComp"));  // 名字 = 查找 key
CreateDefaultSubobject<UStaticMeshComponent>(TEXT("MeshComp"));  // ❌ 同名 → 断言崩溃
```

名字就是"CDO 模板 ↔ 实例副本"之间的匹配键。重名会导致找不到模板或覆盖，引擎直接断言。

### Native 类实例与蓝图类实例的子对象来源

| 实例类型 | 构造函数是否再跑 | 子对象怎么来 |
|---|---|---|
| **Native C++ 类实例**（`NewObject<AMyActor>`） | ✅ 会跑，`CreateDefaultSubobject` 执行"复制模式" | 从 CDO 按名字复制 |
| **蓝图类实例**（`SpawnActor<BP_MyActor>`） | ❌ C++ 构造函数不再跑（蓝图 CDO 编译时已跑过） | 直接从蓝图 CDO **整棵子对象树复制** |

两条路径殊途同归：**每个实例最终都拿到自己独立的子对象副本**。区别只在于"复制动作发生在 C++ 构造函数里，还是在蓝图实例化流程里"。

### 组件模板如何变成每个实例的组件

`CreateDefaultSubobject` 创建的组件，在 CDO 上确实只有一份"模板"，但 Actor 组件有专门的实例化机制：

```
构造期在 CDO 建组件模板（唯一）
   ↓ SpawnActor
为每个实例把模板 Duplicate 成独立组件实例 → Register
```

运行时每个 Actor 的组件是独立实例（改 A 的组件不影响 B），但这个"每实例一份"不是 `CreateDefaultSubobject` 干的，而是后续 Spawn 流程复制的。

### 普通 UObject 子对象默认不会每实例复制

"每实例自动复制一份"对 **Actor 组件**（`UActorComponent` 派生）是成立的，但对**普通 UObject 子对象**不成立：

```cpp
UCLASS()
class UMyData : public UObject { GENERATED_BODY() };

UCLASS()
class AMyActor : public AActor
{
    GENERATED_BODY()
public:
    UPROPERTY()
    TObjectPtr<UMyData> Data;   // 普通 UObject 子对象
};

AMyActor::AMyActor()
{
    Data = CreateDefaultSubobject<UMyData>(TEXT("Data"));
}
```

- **CDO 上**：确实创建了一份 `Data`。
- **实例上**：默认**不会**自动每实例复制一份独立副本，除非给成员加 `UPROPERTY(Instanced)`，或给类加 `UCLASS(DefaultToInstanced)`。

不加 `Instanced` 的后果：实例的 `Data` 可能指向**共享的 CDO 子对象**，在 `BeginPlay` 里改它，改的是全局共享那份，所有实例一起变，这是一个经典坑。组件没有这个问题的原因是，Actor 的组件有 `OwnedComponents` 这套专门的实例化机制兜底；普通 UObject 子对象没有。

### 构造函数中不应条件创建子对象

CDO 和实例都会执行同一个构造函数，如果里面有**条件创建**：

```cpp
AMyActor::AMyActor()
{
    if (SomeCondition)   // ❌ 危险
    {
        MeshComp = CreateDefaultSubobject<UStaticMeshComponent>(TEXT("MeshComp"));
    }
}
```

CDO 构造时 `SomeCondition` 可能是 true，实例化时可能是 false（或反过来），导致 **CDO 表和实例对不上**，出现"实例缺组件""找不到模板"等问题。

**规则：默认子对象的创建必须是无条件的、确定的。** 需要条件逻辑就放到 `BeginPlay` / `OnConstruction` 里用 `NewObject` + `RegisterComponent` 动态处理。

### 子对象产生机制小结

| 问题 | 答案 |
|---|---|
| CDO 和实例都有自己的 subobject 吗？ | ✅ 都有，且是**各自独立的内存** |
| CDO 的 subobject 怎么来的？ | 构造函数执行 `CreateDefaultSubobject` → **真正 NewObject 创建** |
| 实例的 subobject 怎么来的？ | 构造函数执行 `CreateDefaultSubobject` → **按名字从 CDO 模板 Duplicate** |
| 构造函数会为每个实例跑吗？ | Native 类：✅ 会；蓝图类实例：❌ C++ 构造函数不再跑，直接复制蓝图 CDO |
| 名字为什么必须唯一？ | 它是"CDO 模板 ↔ 实例副本"的匹配键 |
| 普通 UObject 子对象也自动每实例复制吗？ | ❌ 默认不。需要 `Instanced` / `DefaultToInstanced`；组件则有 `OwnedComponents` 机制兜底 |
| 构造函数里能写条件创建吗？ | ❌ 不能。CDO 和实例的条件求值可能不一致，导致模板对不上 |

构造函数为 CDO 跑一次、为每个实例各跑一次（蓝图实例除外）；`CreateDefaultSubobject` 在 CDO 上是"原创"，在实例上是"按名字从 CDO 复制"。因此 CDO 和每个实例都拥有自己独立的子对象，初始值同源，运行后互不影响，但普通 UObject 子对象要加 `Instanced` 才有这个效果，组件则天生如此。

CDO 不只是"默认值的快照"，它还带着一整棵默认子对象树，作为所有实例的复制源。`CreateDefaultSubobject` 只能在构造函数里调用的根源也在这里：只有构造函数执行期间存在 `FObjectInitializer`，才能完成"CDO 原创 / 实例复制"这套按名字匹配的机制。

## 运行时动态创建的 UObject 如何保存进 UPROPERTY

"存进 UPROPERTY"不是运行时动作，而是两步：先在类头文件里声明一个带 `UPROPERTY()` 的成员变量，再在运行时把 `NewObject` 的返回值赋给它。UPROPERTY 是编译期由 UHT 扫描头文件生成的反射标记，运行时无法"给一个变量补上 UPROPERTY"，只能事先声明好。UPROPERTY 是编译期声明、运行时赋值的两段式，不存在"运行时动态给变量加 UPROPERTY"这回事。

### 最小完整示例

第 1 步：头文件里声明成员，标 `UPROPERTY()`。

```cpp
UCLASS()
class AMyActor : public AActor
{
    GENERATED_BODY()

public:
    // 关键：这个成员必须是类成员 + 标 UPROPERTY
    UPROPERTY()
    TObjectPtr<UMyObject> RuntimeObj;   // UE5 推荐 TObjectPtr；写 UMyObject* 也行

    // 想让蓝图/Details 面板看到，再加说明符：
    // UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category="My")
    // TObjectPtr<UMyObject> RuntimeObj;
};
```

第 2 步：运行时 `NewObject` 并赋值。

```cpp
void AMyActor::BeginPlay()
{
    Super::BeginPlay();

    // Outer 传 this：命名路径挂在当前 Actor 下
    RuntimeObj = NewObject<UMyObject>(this);

    // 可选：初始化
    if (RuntimeObj)
    {
        RuntimeObj->Init(...);
    }
}
```

只要 `AMyActor` 活着，`RuntimeObj` 就被这条 UPROPERTY 强引用链保活；`AMyActor` 被销毁/引用断开后，它跟着被 GC。

### 多个对象用 UPROPERTY 容器保存

```cpp
// 头文件
UPROPERTY()
TArray<TObjectPtr<UMyObject>> RuntimeObjs;

UPROPERTY()
TMap<FName, TObjectPtr<UMyObject>> ObjMap;
```

```cpp
// cpp
for (int32 i = 0; i < 5; ++i)
{
    UMyObject* Obj = NewObject<UMyObject>(this);
    RuntimeObjs.Add(Obj);                 // 容器标了 UPROPERTY → 元素全部保活
}

ObjMap.Add(TEXT("Key"), NewObject<UMyObject>(this));
```

**容器本身标 UPROPERTY，里面的元素就被 GC 追踪。** 反过来，如果容器没标 UPROPERTY，哪怕元素是 UObject 指针，GC 也看不见，整批可能被回收。

### 规则清单

| 规则 | 说明 |
|---|---|
| **UPROPERTY 只能写在类成员上** | 函数内的局部变量写 `UPROPERTY()` 无效（UHT 不认），局部 `NewObject` 不存进成员 → 下一轮 GC 就没了 |
| **外围类必须是 UObject 体系** | 类要有 `UCLASS()` + `GENERATED_BODY()`；普通 C++ 类里写 UPROPERTY 无效，改用 `TStrongObjectPtr` 或 `FGCObject` |
| **成员类型** | `TObjectPtr<T>`（UE5 推荐）或裸 `T*`，两者标了 UPROPERTY 都能被 GC 追踪 |
| **赋值就是普通赋值** | `RuntimeObj = NewObject<UMyObject>(this);`，没有特殊 API |
| **Outer 传谁** | 一般传 `this`（当前 Actor/对象），决定命名路径与 GC 集群；**但 Outer ≠ 保活**，保活靠 UPROPERTY |
| **Name 参数** | 动态创建一般省略或传 `NAME_None`，让引擎自动生成唯一名；传固定名重复创建会冲突 |
| **别用 TSharedPtr 管它** | UObject 只能走 GC，`TSharedPtr<UMyObject>` 会双重释放崩溃 |

### 高频错误

**错误 1：只在局部变量里 NewObject，不存成员**

```cpp
void AMyActor::Foo()
{
    UMyObject* Temp = NewObject<UMyObject>(this);  // 函数结束就没人引用 → 被 GC
}
```

改为赋给 UPROPERTY 成员，或存进 UPROPERTY 容器。

**错误 2：以为 `NewObject(this)` 就安全了**

Outer 只是归属，不是强引用。必须有 UPROPERTY 指着。

**错误 3：在普通 C++ 类里写 `UPROPERTY() TObjectPtr<UMyObject> Obj;`**

能编译，但 UHT 不生成反射，GC 看不见 → 野指针。改用 `TStrongObjectPtr<UMyObject>`。

**错误 4：容器忘标 UPROPERTY**

```cpp
TArray<TObjectPtr<UMyObject>> Bad;   // 没 UPROPERTY → 元素不保活
```

### 什么时候需要 Instanced、序列化或复制说明符

如果对象还需要**跟随 Actor 存档、进蓝图、网络复制**，要加说明符：

| 需求 | 说明符 | 效果 |
|---|---|---|
| 想在 Details 面板看到、蓝图能读 | `VisibleAnywhere, BlueprintReadOnly` | 编辑器可见 |
| 想让这个 UObject **作为子对象被序列化进关卡/蓝图**（不是只存引用） | `Instanced` | 序列化时内联存储，重新加载后对象还在 |
| 想让它参与网络复制 | `Replicated`（配合 `Instanced`） | 服务器创建，客户端同步 |
| 想让它随 Actor 一起被复制/保存 | `Instanced` + Outer 设为该 Actor | 成为"实例化子对象" |

```cpp
UPROPERTY(VisibleAnywhere, Instanced, Category="My")
TObjectPtr<UMyObject> PersistentObj;
```

`Instanced` 主要面向"设计期就该存在、要跟着资产走"的子对象。纯运行时用完即弃的临时对象**不需要** Instanced，加了反而增加序列化负担。

## 裸指针、C++ 标准智能指针与 UE 智能指针分别应该怎么用

### 裸指针 T* 的安全用法

- 在 UE 里**唯一安全的用法**：**局部变量、函数参数、临时引用**（不参与 GC、生命周期在这一帧内确定）。
- 作为 `UPROPERTY` 成员时：UE5 里实际会被编译成 `TObjectPtr<T>`，被 GC 追踪。
- 非 UPROPERTY 成员裸指针指向 UObject → **GC 看不见，对象可能随时被回收，留野指针**。

### C++ 标准智能指针

`std::unique_ptr/shared_ptr/weak_ptr` 在 UE 里**几乎不用**，用 UE 自定义的智能指针实现替代。

### UE 引用计数智能指针（用于普通 C++ 对象）

对应 `std` 那套，用于"世界 B（普通 C++ 对象）"：

| 类型 | 所有权 | 对应 std | 要点 |
|---|---|---|---|
| `TSharedPtr<T>` | 共享（引用计数） | `shared_ptr` | 最后一个释放时删除；可空；用 `MakeShared<T>()` 创建 |
| `TSharedRef<T>` | 共享 | （非空 shared_ptr） | **永不可空**，函数要"保证收到有效对象"时用 |
| `TWeakPtr<T>` | 观察 | `weak_ptr` | 不增计数、破循环引用；用前先 `Pin()` 升格成 `TSharedPtr` 并判空 |
| `TUniquePtr<T>` | 独占 | `unique_ptr` | 禁拷贝只能移动（`MoveTemp`）；RAII 独占资源 |

```cpp
TSharedPtr<FMyData> A = MakeShared<FMyData>();  // 计数=1
TSharedPtr<FMyData> B = A;                      // 计数=2
A.Reset();                                      // 计数=1
B.Reset();                                       // 计数=0 → 自动 delete

TWeakPtr<FMyData> W = B;                         // 弱观察，不增计数
if (TSharedPtr<FMyData> Locked = W.Pin()) { /* 还活着，安全用 */ }

TUniquePtr<FMyData> U = MakeUnique<FMyData>();
TUniquePtr<FMyData> U2 = MoveTemp(U);            // 转移所有权，U 变空
```

多线程共享要显式开线程安全：`MakeShared<T, ESPMode::ThreadSafe>()`（默认 `NotThreadSafe` 更快）。

### UE 中用于 UObject 的指针类型

这些指针不是引用计数，而是 GC 感知的：

| 类型 | 用途 | 影响 GC？ | 能否 UPROPERTY |
|---|---|---|---|
| `T*` 裸指针 | 局部/参数临时用 | 否（除非 UPROPERTY） | 可（UHT 特殊处理） |
| **`TObjectPtr<T>`** | **成员强引用，替代裸指针**（UE5 默认） | ✅（标 UPROPERTY 时） | ✅ 推荐 |
| `TWeakObjectPtr<T>` | 弱观察 UObject，不阻止 GC | ❌ | ✅ |
| `TSoftObjectPtr<T>` | **软引用**，只存路径，用时不强制加载 | ❌（按需加载） | ✅ |
| `TStrongObjectPtr<T>` | 非 UObject 类里强持有 UObject | ✅（到处都算） | ❌ |
| `TLazyObjectPtr<T>` | **已弃用**，用 `TSoftObjectPtr` 替代 | — | — |

```cpp
UPROPERTY()
TObjectPtr<AActor> MyActor;          // 强引用，GC 保活

TWeakObjectPtr<AActor> WeakActor;    // 弱观察，对象没了 IsValid()=false
if (WeakActor.IsValid()) { WeakActor->DoSomething(); }

UPROPERTY()
TSoftObjectPtr<UTexture2D> SoftTex;  // 只存路径，不占内存，用再 Load
```

### 指针选择决策表

| 场景 | 用什么 |
|---|---|
| 局部变量/函数参数/临时引用 | `T*` 裸指针 |
| 成员强引用一个 UObject（要防 GC） | `UPROPERTY() TObjectPtr<T>`（UE5） |
| 弱观察一个 UObject（可随时销毁） | `TWeakObjectPtr<T>` |
| 引用资产但不强制加载 | `TSoftObjectPtr<T>` |
| 非 UObject 类里强持有 UObject | `TStrongObjectPtr<T>` 或继承 `FGCObject` |
| 普通 C++ 对象，多人共享 | `TSharedPtr<T>`（`MakeShared`） |
| 普通 C++ 对象，函数要求非空 | `TSharedRef<T>` |
| 普通 C++ 对象，独占所有权 | `TUniquePtr<T>`（`MakeUnique`） |
| 打破普通 C++ 对象循环引用 | `TWeakPtr<T>` + `Pin()` |
| 容器装 UObject 且要保活 | `UPROPERTY() TArray<TObjectPtr<T>>` |

### 指针使用的高频错误

1. `new` / `delete` UObject，或用 `TSharedPtr` 管 UObject → 崩溃红线。
2. 非 UPROPERTY 裸指针成员指向 UObject → GC 悄悄回收，变野指针。
3. `TWeakPtr` / `TWeakObjectPtr` 用前不 `Pin()` / 不 `IsValid()` 判空。
4. `NewObject` 出来的东西没挂上引用链 → 下轮 GC 就没了。
5. 该用 `CreateDefaultSubobject` 的地方（构造函数里的默认组件）错用 `NewObject`。
6. `AddToRoot` 忘了 `RemoveFromRoot` → 关卡切换泄漏；优先用 `UPROPERTY` / `FGCObject`。
7. `TUniquePtr` 想拷贝 → 编译报错（本就只能移动）。
8. 跨线程共享 `TSharedPtr` 没开 `ESPMode::ThreadSafe`。

### 判别标准

**UObject 用 `NewObject/SpawnActor/CreateDefaultSubobject` 建、靠 GC 加 `UPROPERTY/TObjectPtr` 管、用 `Destroy()` 或断引用销毁；普通 C++ 对象靠 `TSharedPtr/TUniquePtr/TWeakPtr` 管。** 判别的唯一标准就一句：这个对象是不是 UObject。是，走 GC + `TObjectPtr/TWeakObjectPtr`；不是，走智能指针。永远别让 `TSharedPtr` 去碰 UObject。

## 为什么不能用 TSharedPtr 或 TUniquePtr 管理 UObject 的生命周期

**绝不要用 `TSharedPtr<UObject>` / `TUniquePtr<UObject>` 去管 UObject 的生命周期。**

原因：GC 想用"标记-清扫"回收它，`TSharedPtr` 又想用"引用计数"回收它，两个机制都以为自己拥有最终释放权 → **双重释放 / 野指针 / 随机崩溃**，且往往只在运行时偶发，极难排查。用 `TSharedPtr` 持有蓝图生成的 Actor 后 `Reset()`，会直接触发 `GetFName() == NAME_None` 断言崩溃。

正确做法：

- 要**保住** UObject → `UPROPERTY()` 强引用 / `TObjectPtr`（或 `TStrongObjectPtr`）。
- 要**观察** UObject → `TWeakObjectPtr`。
- 普通 C++ 对象 → 才用 `TSharedPtr/TUniquePtr/TWeakPtr`。

## TObjectPtr 的使用有哪些限制

`TObjectPtr<T>` 的约束：

1. **模板参数 T 必须是 UObject 派生类**（它不是引用计数智能指针，是"带 GC/编辑器追踪的 UObject 指针包装"）。
2. **要真正起到"防 GC + 序列化 + 反射"的作用，必须同时满足两个条件**：
   - 它所在的外围类**本身是 UObject 体系**（有 `UCLASS`/`USTRUCT` + `GENERATED_BODY`）；
   - 这个成员**被 `UPROPERTY()` 标记**。

官方原话：**"TObjectPtr 只有在被标记为 UPROPERTY 时才是 GC 安全的强引用。"**

```cpp
UCLASS()
class UMyObject : public UObject
{
    GENERATED_BODY()
public:
    UPROPERTY()                    // ✅ 合法且有效：UCLASS 类 + UObject 成员 + UPROPERTY
    TObjectPtr<UOtherObject> Other;

    TObjectPtr<UOtherObject> Raw;  // ⚠️ 编译能过，但没有 UPROPERTY → GC 不追踪，等于裸指针
};

class FPlainClass                   // ❌ 普通 C++ 类，不是 UObject
{
    TObjectPtr<UMyObject> Obj;     // 能编译，但 UPROPERTY 无效 → GC 看不见，别这么用
    // 想在这里安全持有 UObject → 用 TStrongObjectPtr，或继承 FGCObject
};
```

非 UObject 类里想强持有 UObject，UE 专门提供了 `TStrongObjectPtr<T>`（它不依赖 UPROPERTY，到处都算强引用）。因此，"TObjectPtr 只能用在 UCLASS 类的 UObject 成员上"作为**推荐的强引用写法**是正确的；但它不是编译期硬限制，在外部使用只是失去 GC 追踪意义而已。

## UObject 与 UPROPERTY 在垃圾回收中分别承担什么职责

UObject 与 UPROPERTY 的分工是：UObject 派生类使对象进入 GC 的管辖范围，UPROPERTY 使引用边对 GC 可见。UPROPERTY 保证的不是"回收时机"，而是"**可达性**"；UObject 也**没有"出作用域就回收"这个模型**。

### GC 的真实模型：周期性、批量、非确定性

UE 的 GC 不是"引用没了立刻回收"，而是**隔一段时间执行一次的全量标记-清扫**：

```
每隔 N 秒（或手动触发）：
  1. 标记阶段：从 Root Set 出发，沿所有"GC 可见的引用边"递归标记可达对象
  2. 清扫阶段：把所有没被标记的对象一次性回收
```

| 性质 | 含义 |
|---|---|
| **非即时** | 对象失去最后一个引用后，**不会马上消失**，要等下一次 GC 才被扫掉 |
| **非作用域驱动** | 跟 C++ 的"出花括号就析构"完全无关，GC 不看作用域 |
| **批量** | 一次 GC 回收一批，不是逐个判断 |

"建出来、出了作用域就被 GC"这个模型在 UE 里不存在。一个孤儿 UObject 可能活好几秒甚至更久，只是没人能找到它而已。

### UPROPERTY 保证的是可达性，而不是回收时机

UPROPERTY 保证的是：这条引用边对 GC 可见，从而让被引用的对象"可达"，于是不被回收。

```cpp
UPROPERTY()
TObjectPtr<UMyObject> Obj;   // UHT 生成反射信息 → GC 扫描时能读到这条边
```

| 写法 | GC 扫描时 | 结果 |
|---|---|---|
| `UPROPERTY() TObjectPtr<T> Obj;` | 能看到这条引用 → 标记 T 可达 | **只要 Obj 不置空，T 永不回收** |
| `TObjectPtr<T> Obj;`（无 UPROPERTY） | 看不到 → T 不可达 | 下次 GC 就被扫掉，Obj 变野指针 |
| 局部变量 `T* Temp = NewObject<>(...)` | 函数执行期间栈被扫描到 → 暂时可达；函数返回后栈没了 | 返回后变孤儿，等下次 GC 回收 |

准确的说法是：UPROPERTY 保证的不是"GC 在某个指定时机发生"，而是"**这个对象始终处于可达状态，因此永远不会被 GC 选中**"。开发者能控制的是"**引用何时断开**"（把 UPROPERTY 置空、从容器 Remove、Actor Destroy），控制不了的是"**GC 何时执行**"，那由引擎按周期决定。

打个比方：UPROPERTY 不是"定时器"，而是"**一根拴着气球的绳子**"。绳子在，气球永远飞不走；剪断绳子，气球也不会立刻消失，要等下一阵风吹过（下次 GC）才被带走。

### 三种内存模型的回收触发条件对比

| 模型 | 回收触发条件 | 确定性 | 例子 |
|---|---|---|---|
| **C++ 栈对象** | 出作用域（`}`） | ✅ 确定、立即 | `FVector V;` |
| **C++ 智能指针** | 引用计数归零 | ✅ 确定、立即 | `TSharedPtr<T>` 最后一个 Reset |
| **UObject + GC** | 不可达 + **下一次 GC 跑到** | ❌ 不确定、延迟 | `NewObject<T>()` |

**UObject 世界里没有"作用域"这个概念。** 局部指针变量出作用域，消失的只是"栈上那个指针"，对象本体还在堆上，要等 GC 才发现它成了孤儿。

### 局部裸指针在函数执行期间为什么是安全的

局部变量用裸指针 `UMyObject* Temp = NewObject<>(...)` 在函数内是安全的，原因不是 UPROPERTY，而是 **GC 会保守扫描当前执行栈**：函数还没返回时，栈上的这个指针被当作 root，对象暂时可达。函数一返回，栈帧销毁，这份"临时保护"就没了。因此局部裸指针只在**函数执行期间**安全，想跨帧持有必须存进 UPROPERTY。

### 准确的因果链

| 常见说法 | 准确表述 |
|---|---|
| "UObject 保证了能进 GC" | ✅ 基本正确。更准确：**UObject 派生 → 注册进 `GUObjectArray` → 受 GC 管辖**。但"受管辖"意味着"**默认随时可能被回收**"，不是"安全" |
| "UPROPERTY 保证了 GC 的时机是指定时机" | ❌ 应为：**UPROPERTY 保证"这条引用对 GC 可见"，使对象保持可达、不被回收**。它管的是"**会不会被回收**"，不是"**何时被回收**" |
| "建出来之后除了作用域就被 GC" | ❌ UE 里**没有"出作用域就回收"这回事**。GC 是周期性批量执行的，孤儿对象要等下一次 GC 才被扫掉 |

```
UCLASS + GENERATED_BODY  →  对象注册进 GUObjectArray，纳入 GC 管辖
                              （此时它是"待宰羔羊"，无人引用就会被回收）

UPROPERTY 成员/容器      →  UHT 生成反射信息，GC 扫描时能看到这条引用边
                              →  对象被标记为"可达"
                              →  只要引用不断，永远不被回收

置空 / Remove / Destroy  →  引用边消失，对象变为不可达
                              →  等下一次 GC 执行时被批量清扫
```

### 职责分工小结

> **UObject 决定"归 GC 管"，UPROPERTY 决定"GC 看得见、因而动不了它"。前者是入场券，后者是免死金牌。免死金牌的有效期由引用是否存在决定，执行清除的时间由引擎（GC 周期）决定，两者都不能精确控制回收时刻。**

UE 的生死规则只有一条：**Root Set 出发的可达性**。让引用边"可达"的正规手段是 UPROPERTY（或 FGCObject / AddToRoot 这类显式申报）。

## 一个 UObject 由谁保活，根集包含哪些内容

GC 从 **Root Set** 出发做可达性分析，**没有强引用 = 下轮 GC 被回收**。

### 保住一个对象的几种方式

| 方式 | 说明 | 推荐度 |
|---|---|---|
| **`UPROPERTY()` 强引用** | 成员指针/容器标 `UPROPERTY`，GC 扫描得到，最标准 | ⭐⭐⭐ 首选 |
| 被另一个"活的" UObject 当作 Outer/子对象 | Outer 关系本身不保活，但配合引用链有效 | 常用 |
| `AddToRoot()` / `RemoveFromRoot()` | 钉进根集，永不被回收 | ⚠️ 需手动配对，易泄漏 |
| 容器 `TArray<TObjectPtr<T>>` 标 `UPROPERTY` | 容器活，元素就活；clear 后自动回收 | ⭐⭐⭐ |

```cpp
UPROPERTY()  // 强引用，GC 不会回收，别人活着我就不死
TObjectPtr<UMyObject> MyObj;

UPROPERTY()
TArray<TObjectPtr<AActor>> SpawnedList;   // 容器保活所有元素
```

非 UObject 的普通类想安全持有 UObject，可以继承 `FGCObject` 并重写 `AddReferencedObjects`，把自己"借道"注册进 GC 视野。这比 `AddToRoot` 安全（析构自动注销，不会崩溃）。

### 引用链如何让对象保持可达

GC 是"从根往下递归可达性分析"，任何一个 UObject 都一定被某条从 Root Set 出发的引用链挂着。以一个持有三个子对象引用的 `UAxxx` 为例：

```
UAxxx
 ├── UPROPERTY TObjectPtr<UBxxx> B;
 ├── UPROPERTY TObjectPtr<UCxxx> C;
 └── UPROPERTY TObjectPtr<UDxxx> D;
```

B/C/D 因为被 UAxxx 的 UPROPERTY 指着，**只要 UAxxx 活着，它们就活着**。UAxxx 本身由下面的持有者之一保活：

| UAxxx 的类型/用途 | 通常被谁持有（谁让它活） |
|---|---|
| **AActor 的组件** `UAxxx : UActorComponent` | 被 **AActor 的组件数组**（`AActor::OwnedComponents` / 蓝图 Components 列表）持有；Actor 活→组件活 |
| **挂在 Object 下的子对象** | 被 **Outer 对象的 UPROPERTY** 或默认子对象表持有 |
| **某处的成员变量** | 被 **另一个活着的 UObject 的 `UPROPERTY TObjectPtr<UAxxx>`** 持有 |
| **单例/全局管理器** | `AddToRoot()` 钉进根集，或被 `GameInstance`/`Subsystem` 这类常驻对象持有 |
| **引擎子系统的对象** | 被 `UGameInstance`、`USubsystem`、`UWorld` 等**引擎常驻根**持有 |
| **临时变量** | 栈上/局部作用域的引用，在 GC 那一刻若还在栈上，也算根 |

```
UGameInstance / UWorld / AActor(在Level里)      ← 引擎根，天生可达
        │ UPROPERTY
        ▼
      UAxxx                                     ← 因为被上面的根/活对象指着 → 活
        │ UPROPERTY  ×3
        ▼
   B / C / D                                    ← 因为被 UAxxx 指着 → 活
```

只要一个对象一直在某条"从根可达"的引用链上，它和它持有的 B/C/D 全都不会被回收；一旦链断开（比如持有它的 Actor `Destroy()`、或那个 UPROPERTY 被置空），下一轮 GC 会把 **UAxxx 连同 B/C/D 一起**判定为不可达并回收。

### 根集包含什么

GC 每轮从这些"根"出发标记可达：

- `AddToRoot()` 的对象；
- `FGCObject` 通过 `AddReferencedObjects` 申报的引用；
- **引擎核心常驻对象**：`UWorld`、`ULevel`、`GEngine`、`UGameInstance`、`UWorldSubsystem` 等；
- 当前执行栈上的 UObject 引用。

### 各种创建方式由谁负责保活

| 创建方式 | 谁负责让它活下来 |
|---|---|
| `CreateDefaultSubobject` | 自动：注册进 **CDO 的默认子对象表** + 每个实例由 **Actor 的 OwnedComponents / 默认子对象数组** 持有 → 跟着父对象活 |
| `NewObject` 建组件 | **开发者自己**：成员加 `UPROPERTY` 指向它 + `RegisterComponent` + 通常 `AddInstanceComponent`；否则下一轮 GC 可能收走 |
| `NewObject` 建普通 UObject | **开发者自己**：至少有一处 `UPROPERTY TObjectPtr<>` 或一个活的 UPROPERTY 容器指着它；否则流浪儿被 GC |
| `SpawnActor` | 自动进 **Level 的 Actors 数组**（根可达），不用管；要销毁就 `Destroy()` |

**"进了引擎的某个数组/CDO/被 UPROPERTY 指着"才叫活；"Outer 是谁"跟"活不活"没有必然关系。** 保活看的是"**UPROPERTY 引用链 / CDO / 引擎数组 / Root Set**"，不是 Outer，也不是用了哪个创建函数。

## UObject 如何销毁，为什么不应依赖析构函数做清理

### Actor 的销毁

调用 `Destroy()`，走完整销毁流程（下帧从世界移除）。

### 普通 UObject 的销毁

**不要手动管**，去掉所有强引用，让它自然被 GC。想提前标记为待回收，用 `MarkAsGarbage()`（旧 `MarkPendingKill`），下轮 GC 清除并把 `UPROPERTY` 引用置空。

### 手动触发 GC

`GEngine->ForceGarbageCollection()`。

### 禁止手动 delete 或用 TSharedPtr 持有 UObject

裸 `delete` UObject，或用 `TSharedPtr` 持有后 `Reset()` → **绕过引擎销毁流程，直接崩溃**。

### 为什么不能依赖析构函数

UObject 的析构函数**几乎不该用**：GC 回收时机不确定、引擎退出时可能根本不调用，真正的清理点是 `BeginDestroy()`。

| 问题 | 说明 |
|---|---|
| **时机不确定** | GC 什么时候跑不知道，析构可能延迟几秒甚至更久 |
| **引擎退出时可能不调** | 进程直接终止，大量对象不走析构 |
| **销毁顺序不可控** | 析构时其他 UObject 可能已被销毁，访问即崩 |
| **不能访问 World** | World 可能已在销毁流程中 |

**结论：不要在 `~UMyObject()` 里写业务清理逻辑。** 它不是可靠的清理点。因为回收是非确定性、批量、延迟的，"析构即清理"这套 C++ 直觉在 UE 里失效，清理必须提前到一个"确定会被调用、且其他对象还活着"的钩子上，那就是 `BeginDestroy` / `EndPlay`。

### GC 销毁 UObject 的三个阶段

GC 决定销毁一个 UObject 时，走这条链：

```
标记为 Garbage（MarkAsGarbage / ConditionalBeginDestroy）
    ↓
BeginDestroy()              ← ✅ 清理点：释放非 UObject 资源
    ↓                        （文件句柄、第三方库句柄、解绑委托）
IsReadyForFinishDestroy()   ← 返回 false 可推迟（异步资源未释放完）
    ↓
FinishDestroy()             ← 最终清理，之后内存被释放
    ↓
~UMyObject()                ← 真正的 C++ 析构，此时已无 World、无其他对象
```

### BeginDestroy 中的正确写法

```cpp
class UMyObject : public UObject
{
    GENERATED_BODY()
public:
    virtual void BeginDestroy() override
    {
        // ✅ 在这里释放非 UObject 资源
        if (FileHandle) { FPlatformFileManager::Get().GetPlatformFile().CloseFile(FileHandle); FileHandle = nullptr; }
        MyDelegate.Unbind();
        Super::BeginDestroy();
    }

    // ❌ 不要在这里做业务清理
    // virtual ~UMyObject() { ... }
};
```

### Actor 的销毁流程

Actor 不直接用 `BeginDestroy` 做逻辑清理，而是：

```
Actor->Destroy()
    ↓
EndPlay(EEndPlayReason::Destroyed)   ← ✅ Actor 的"逻辑结束"清理点
    ↓                                 （解绑、停计时器、通知其他系统）
Destroyed()                           ← 蓝图事件
    ↓
标记 PendingKill / Garbage
    ↓
（下次 GC）BeginDestroy → FinishDestroy → 内存释放
```

Actor 的清理放 `EndPlay`，不是析构，也不是 `BeginDestroy`。关卡切换、游戏结束、手动 Destroy 都会触发 `EndPlay`。`Destroy()` 只做标记，真正回收在下一次 GC。

### 组件的清理点

```cpp
virtual void OnComponentDestroyed(bool bDestroyingHierarchy) override;
```

## UObject 从构造到销毁经历哪些生命周期阶段

### 生命周期钩子全景图

```
【构造期】
  构造函数                 设默认值、建默认子对象（CDO + 每实例各一次）
      ↓
  PostInitProperties()     属性初始化完成（比构造函数更适合"依赖属性"的初始化）
      ↓
  PostLoad()               从磁盘反序列化完成后（仅加载路径）
      ↓
  OnConstruction()         每次编辑器改动/运行时 Spawn（重建视觉的好地方）
      ↓
【运行期】
  BeginPlay()              游戏开始，仅一次（游戏逻辑起点）
      ↓
  Tick()                   每帧
      ↓
【结束期】
  EndPlay()                Actor 逻辑结束（Destroy / 关卡切换 / 游戏结束）
      ↓
  BeginDestroy()           开始销毁，释放非 UObject 资源
      ↓
  IsReadyForFinishDestroy() 可否真正释放（可推迟）
      ↓
  FinishDestroy()          最终清理
      ↓
  ~析构函数                内存释放（此时什么都别碰）
```

构造函数只负责"对象长什么样"，`BeginPlay` 负责"开始干活"，`EndPlay`/`BeginDestroy` 负责"收拾东西走人"，析构函数什么都不管。

### 构造与析构的高频错误与正确做法

| # | 坑 | 正确做法 |
|---|---|---|
| 1 | 构造函数里 `GetWorld()->...` → CDO 阶段崩溃 | 挪到 `BeginPlay` |
| 2 | 构造函数里 `LoadObject` 加载资源 → 启动卡顿 | 用 `TSoftObjectPtr` 延迟加载，或在 `BeginPlay` 加载 |
| 3 | 在析构函数里清理资源 → 泄漏或崩溃 | 用 `BeginDestroy`（UObject）/ `EndPlay`（Actor） |
| 4 | 构造函数里创建子对象没标 `UPROPERTY` → 被 GC 收走 | 成员标 `UPROPERTY()` |
| 5 | 同名 `CreateDefaultSubobject` 两次 → 断言 | 名字唯一 |
| 6 | 在构造函数里 `SpawnActor` 生成别的 Actor | 挪到 `BeginPlay` / `OnConstruction` |
| 7 | 以为 `Destroy()` 会立刻析构 | 它只标记，真正回收在下次 GC |
| 8 | 在构造函数里调虚函数 | 挪到 `PostInitProperties` 或 `BeginPlay` |
| 9 | 蓝图子类改了默认值，C++ 构造函数里又硬编码覆盖 | 构造函数只设"基线默认值"，让蓝图能覆盖 |
| 10 | 在 `BeginDestroy` 里访问其他 UObject | 可能已被销毁，只碰自己的资源 |

## UE 为什么不采用 Qt 那种父子树的方式管理对象生命周期

UE 的 UObject/Outer 体系与 Qt 的 QObject/parent 体系很相似：都有"父指针"、都能形成树、都靠 UHT/moc 生成元数据、都服务反射/序列化/信号反射。但两者在**生命周期管理**这个关键点上走了完全相反的路：

- **Qt**：`parent` 就是**所有权**，父死子必死，**确定性、同步、即时**。
- **UE**：`Outer` 只是**归属与命名**，父死子不一定死；生死由**根集出发的可达性分析**决定，**非确定性、延迟、批量**。

UE 不是"没想到"Qt 那种写法，而是**游戏引擎的问题域容不下"单父所有权树"这个假设**。

### Qt 父子树的核心假设：一个对象只有一个 Owner

```cpp
auto* child = new QObject(parent);   // parent 拥有 child
delete parent;                        // child 自动 delete
```

Qt 的模型隐含三条规则：

1. **一个对象最多一个 parent**（单继承所有权）；
2. **parent 析构 = 立即同步 delete 整棵子树**（确定性析构）；
3. **所有权 = 生命周期**，谁 new 谁负责，由 parent 负责 delete。

这套模型**特别适合 GUI**：一个窗口拥有它的按钮、布局、timer，窗口关了，子控件一起没，干净、直观、零 GC 开销。Qt 官方原话：这套机制"fits the needs of GUI objects very well"。

### 游戏引擎中这三条规则都不成立

UE 的对象图不是 GUI 那种"整齐的树"，而是**一张互相引用的网**。

**规则一被打破：游戏里到处是多对多共享引用**

一个 `UTexture2D` 可能被几十个材质引用；一个 `UAnimSequence` 被多个 SkeletalMesh 共用；一个 `UDataTable` 被整个项目的系统读。

- Qt 模型下，纹理只能有一个 parent → 别人的引用全是**裸观察指针** → 谁先死都不知道 → 悬空崩溃。
- UE 模型下，**谁还 UPROPERTY 指着它，它就活**，引用者可以任意多。

共享资源是游戏引擎的常态，Qt 的树表达不了"N 个拥有者"。

**规则二被打破：游戏里有大量非拥有引用**

AI 的"当前目标"指向某个 Actor、UI 缓存一个"上次选中的对象"、技能系统记录"施法者"，这些都是"认识它，但不该决定它死活"的引用。

- Qt 用 `QPointer`（弱观察）也能做，但**前提依然是有一个明确 parent 决定生死**。
- UE 直接把"强引用 / 弱引用 / 软引用"做成一等公民：`UPROPERTY` 强、`TWeakObjectPtr` 弱、`TSoftObjectPtr` 软（连加载都不强制）。**引用语义和所有权解耦**，这是 Qt 树做不到的。

**规则三被打破：游戏里不能同步递归析构**

一个 Actor 挂了几百个组件、引用了一堆资源、被几十个系统缓存着。如果按 Qt 模型同步递归 delete：

- 析构顺序难以控制，跨系统回调容易踩已死对象；
- 一帧里可能触发成千上万次析构，**帧率直接尖刺**；
- 跨线程（渲染/物理/音频）根本没法安全同步删。

UE 的做法是**标记不可达 → 下一轮 GC 批量清 → 可增量分帧**，把析构成本摊平。这也是"孤儿对象不会立刻消失，要等下次 GC"的根源。

**游戏引擎特有的其他硬需求**

| 需求 | 为什么 Qt 树扛不住 |
|---|---|
| **循环引用遍地** | A 持有 B、B 又持有 A（技能↔Buff、角色↔武器、蓝图双向引用），Qt 单父树直接不允许；引用计数也会泄漏，只有可达性 GC 能正确处理 |
| **序列化 / 蓝图 / 编辑器** | 资产要「存成 .uasset、加载回来自动重建引用关系」。UE 靠反射 + 可达性图天然支持；Qt 的 parent 树是运行期内存结构，不解决磁盘序列化 |
| **世界分区 / 关卡流送** | 大世界按格加载卸载，对象要「一批一批」进出。UE 的 Cluster + 增量 GC 就是为这个优化的；Qt 树只能手工管理 |

### UE 中的树结构与 GC 的分工

UE 不是没有树，而是"树归树、GC 归 GC"：

| UE 里的"树" | 干什么 | 是否决定生死 |
|---|---|---|
| **Outer 链** | 命名路径（`/Game/Map.Actor.Mesh`）、Package 归属、GC 集群优化、查找 | ❌ 不决定（Outer 活着不代表 child 活） |
| **Actor → OwnedComponents** | 组件的容器（本质是 `UPROPERTY` 数组） | ✅ 决定（因为它是 UPROPERTY 强引用，不是因为 Outer） |
| **CDO 默认子对象表** | 构造函数里 `CreateDefaultSubobject` 注册的默认子对象 | ✅ 决定（进 CDO + 实例复制，跟 Qt 最像的一块） |
| **World / Level / GameInstance** | 根集一部分，天然可达 | ✅ 决定（因为它们在根集里） |

UE 把"Qt 那种父子所有权"降级成了局部优化（组件表、CDO、Cluster），而把"全局生死判据"统一交给可达性 GC。Outer 树看起来像 Qt parent 树，但它是"名分树"，不是"生死树"。

### 为什么不能既用 Qt 式的树又用 GC

假设 Outer 既是归属又自动保活，GC 只做兜底，会产生**语义冲突**：

- 如果 Outer 自动保活 child → 那 `NewObject(this)` 就永远不死 → 大量临时子对象（技能实例、UI 临时控件、网络包处理对象）会全部泄漏，除非手工 `RemoveFromOuter`（UE 没这个 API，因为语义就不同）。
- 如果 Outer 不自动保活（现在的设计）→ 那它就是纯归属/命名，**保活必须显式声明（UPROPERTY）** → 规则清晰、可控、可序列化。

UE 选了后者：**"归属"和"所有权"分开**。"A 是 B 的 Outer" ≠ "B 拥有 A"。想要所有权，显式加 `UPROPERTY`。这个设计牺牲了一点"新手直觉"，换来了**共享、循环、流送、编辑器、蓝图、序列化**全都能用同一套规则搞定。

### Qt 与 UE 的对照表

| 维度 | Qt QObject 树 | UE UObject + GC |
|---|---|---|
| 所有权模型 | 单 parent，唯一所有权 | 多 UPROPERTY 引用，可达即活 |
| 析构时机 | parent 析构 → 同步立即 delete 子树 | 不可达 → 下次 GC 批量清，可增量 |
| 引用类型 | 裸指针 + QPointer（弱） | UPROPERTY 强 / TWeakObjectPtr / TSoftObjectPtr |
| 循环引用 | 不允许（树） | 天然支持（图 + 可达性） |
| 跨模块共享 | 困难（要人为选 parent） | 天然支持（谁引用谁保活） |
| 序列化 | 不管（运行期结构） | 反射驱动，存盘/加载自动重建 |
| 大世界流送 | 不管 | Cluster + 增量 GC 专门优化 |
| 适合的领域 | GUI / 局部对象组合 | 大型开放世界 / 编辑器 / 蓝图 / 网络 |

Qt 的 parent 树是"所有权树"，适合 GUI 那种"一个窗口拥有若干控件"的确定性地盘；UE 的对象图是"可达性图"，适合游戏那种"资源共享、交叉引用、循环、流送、编辑器、蓝图、序列化"全都要的复杂地盘。UE 把 Qt 那种"父子所有权"保留在了组件/默认子对象这一层（CDO、OwnedComponents），但把 Outer 降级成了"名分与归属"，全局生死交给 GC。树的直觉还在，只是不再是唯一的真相。

## 附：VS Code 下 F7 为什么不能编译，应如何构建与运行

**F7 是 Visual Studio 的"生成解决方案"快捷键，不是 VS Code 的。** VS Code 默认的 F7 没绑定 UE 构建任务，因此按了没反应。UE 官方文档给的方式是：

| 操作 | 快捷键/方式 |
|---|---|
| 构建（Build） | **Ctrl+Shift+B**（Run Build Task），选 `项目名Editor Win64 Development` |
| 运行/调试（编译+启动编辑器） | **Ctrl+Shift+D** → 选 `Launch 项目名Editor (Development)` → F5 |
| 默认生成任务 | Terminal → Run Build Task |

如果 Ctrl+Shift+B 里**没有构建任务选项**，说明 `.vscode/tasks.json` 没生成好。解决办法：

1. 右键 `.uproject` → **Generate Visual Studio Code project files**（生成 `.vscode`）；
2. 还不行就手动在 `.vscode/tasks.json` 里补一段调用 `Engine/Build/BatchFiles/Build.bat` 的任务；
3. 确保装了 VS2022 的 **C++ 桌面开发工作负载 + UE 所需组件**，且 VS Code 的 C/C++ 扩展没和第三方 Unreal 扩展打架。

若要沿用 F7 的按键习惯，可以在 VS Code `keybindings.json` 里手动把 F7 绑定到 `workbench.action.tasks.build`。

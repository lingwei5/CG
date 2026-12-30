# 反射系统与说明符

## UE 为什么需要自己的反射系统，官方文档如何概述它

### C++ 本身没有反射

标准 C++ 只能做到 `typeid` 这种极弱的 RTTI——运行时问不出"这个类有哪些成员、成员叫什么名字、类型是什么、能不能被编辑器改"。而 UE 需要这些能力来做：

- 编辑器的 Details 面板自动列出属性
- 蓝图系统把 C++ 变量/函数变成可视化节点
- 垃圾回收器知道哪些指针指向 UObject
- 序列化（存档、复制、网络同步）知道该存哪些字段

于是 UE **自己造了一套反射系统**（UObject 系统）。宏、UHT、UClass 全都是为这套系统服务的。

### 官方文档 Reflection System 的定位

UE 官方的 Reflection System 文档是对**反射系统（Reflection System）的总纲式介绍**，不深入实现细节，而是说明"这套系统由哪些零件组成、各自干什么"。核心内容可以归纳成几块：

1. **出发点**：UE 的基类是 `UObject`，每个类都是新 Actor/Object 的模板；但普通 C++ 类/函数/变量引擎是"看不见"的，需要用宏把它们**纳入引擎的感知范围**。
2. **宏家族**：`UCLASS`（标记继承自 `UObject` 的类）、`USTRUCT`（独立数据结构）、`UFUNCTION` / `UPROPERTY`（让引擎"感知"函数与变量）——文档原话就是 "make UE aware of"。
3. **元数据的用途**：一旦被感知，这些成员就能**被编辑器编辑和显示**、**被引擎垃圾回收**、**在蓝图里用**。
4. **Metadata Specifiers（元数据说明符）**：控制类/接口/结构体/枚举/函数/属性如何与引擎和编辑器的各方面交互，即 `EditAnywhere`、`BlueprintReadWrite` 这类写在宏括号里的参数。
5. **配套的周边机制**：`TSubclassOf`（提供 UClass 类型安全）、智能指针库（Shared/Weak/Unique 指针，管内存）、接口（Interface）等，都是围绕 UObject 体系展开的"配套工具"。

整篇文档的主线是"用宏标记 → 引擎感知 → 获得编辑器/GC/蓝图能力"，相当于"反射系统 + UObject 生态"的全景地图。

### 反射系统的整体流程

**宏做标记 → UHT 预处理生成注册代码 → 启动时构建 UClass/FProperty/UFunction 这张运行时类型表 → 供编辑器、蓝图、GC、序列化、配置系统统一消费。**

配置系统（把 ini 中 `[/Script/...]` 节的键值灌进对应属性）也依赖这张表。

## UCLASS、UPROPERTY 等宏在反射系统中如何工作

### 宏是给 UHT 看的标记

```cpp
UCLASS()
class MYGAME_API AMyActor : public AActor
{
    GENERATED_BODY()
public:
    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="Stats")
    float Health = 100.f;

    UFUNCTION(BlueprintCallable)
    void TakeDamage(float Amount);
};
```

`UCLASS()`、`UPROPERTY()`、`UFUNCTION()` 这些宏**在 C++ 编译阶段几乎不产生实际代码**，它们的真正作用是：**被 Unreal Header Tool（UHT）扫描识别**。

UHT 是 UE 在正式编译前跑的一个独立预处理工具，它读头文件，看到这些宏，就生成两份额外文件：

- `AMyActor.generated.h`（头文件里必须 `#include` 它，且必须是最后一个 include）
- `AMyActor.gen.cpp`（里面是静态注册代码）

这些生成代码会在模块加载时执行，把"有个类叫 AMyActor、父类是 AActor、有个 float 属性叫 Health、可编辑可蓝图读写"这些元数据**注册进全局类型表**。

> `GENERATED_BODY()` 不是装饰，它是 UHT 生成代码的插入点，删了直接编译不过。

### 宏在 C++ 编译阶段几乎是空的

`UCLASS` / `UPROPERTY` / `UFUNCTION` / `UENUM` / `USTRUCT` 这些宏，对 C++ 编译器来说几乎什么都不做。它们在 `Engine/Source/Runtime/CoreUObject/Public/UObject/ObjectMacros.h` 里，本质是**空宏或近乎空的宏**：

```cpp
// 概念示意（真实定义更复杂）
#define UCLASS(...)            // 空
#define UPROPERTY(...)         // 空
#define UFUNCTION(...)         // 空
#define USTRUCT(...)           // 空
#define UENUM(...)             // 空
#define UMETA(...)             // 空
#define UPARAM(...)            // 空
#define GENERATED_BODY(...)    BODY_MACRO_COMBINE(...)  // 这个是例外，会展开
```

`(...)` 表示"吞掉括号里所有 specifier"，`// 空` 意味着**预处理后这些宏直接消失**，不影响类声明语法。括号里的 `BlueprintReadWrite`、`Category="Stats"`、`Config`、`meta=(...)` 等，**全部是 UHT 的"输入数据"**，C++ 编译器完全忽略它们。

**唯一的例外是 `UCLASS`（部分情况）和 `GENERATED_BODY()`**：

- `GENERATED_BODY()` 会展开成一串拼接标识符（如 `FID_xxx__GENERATED_BODY`），最终指向 `YourClass.generated.h` 里 UHT 生成的类体内联代码（构造函数声明、`StaticClass()`、`NewObject` 支撑等）。
- "类体第一个成员必须是 `GENERATED_BODY()`"和"最后一个 include 必须是 `#include "Xxx.generated.h"`"都是硬性要求——否则拼接出的标识符对不上，就报一堆"未定义"。

### 与 Java、Python、Qt 注解机制的比较

"用宏做注解"的类比方向正确，但有几处需要更精确的表述：

**"像注解/注记"——准确，但有本质差异。** Java 的 `@Annotation`、Python 的 decorator 在**运行时真实存在**于语言里；而 UE 的 `UCLASS()`/`UPROPERTY()` 这些宏，**本身在标准 C++ 编译阶段几乎是"空的"**——它们真正的身份是"给 UHT 看的标记"。这一点比"注解"更接近 **Qt 的 `Q_OBJECT` / `Q_PROPERTY` + moc 预处理器**的模式：**编译前跑一个独立工具扫描源码、生成额外代码**。所以与 Qt 的类比最贴切。

**"通过 UHT 获取 meta 数据"——对，但有一个细节。** UHT 扫描头文件后生成 `.generated.h` 和 `.gen.cpp`，后者里的静态注册代码在**模块加载时执行**，把元数据注册进去。所以不是 UHT 直接"填表"，而是 UHT **生成"填表的代码"**，由这些代码在启动时填。

**"存到一张运行时类型信息表"——对，它就是 UObject 反射系统的核心。** 这张表的实体见下一节。

| 粗略的说法 | 更精确的说法 |
|---|---|
| "像 Java/Python 的注解" | 机制上更像 **Qt 的 Q_OBJECT + moc**：宏是给**预处理器（UHT）**看的标记，本身不产生运行时实体 |
| "UHT 获取 meta 数据" | UHT **生成注册代码**，由这些代码在**模块加载时**把元数据填进反射表 |
| "存到运行时类型信息表" | 表的实体是 `UClass` / `FProperty` / `UFunction`，跑在 `UObject` 体系上 |

### 关于"宏被垃圾回收"的措辞

文档里有句 "These macros are garbage collected by the engine"，字面容易被误读成"宏被 GC"。实际含义是：**被这些宏标记的 UObject 会纳入引擎的垃圾回收**。宏只是标记，被回收的是对象。

### 宏家族及其收益

| 宏 | 标记对象 | 进入反射后的收益 |
|---|---|---|
| `UCLASS()` | class | 可被蓝图继承、可被 GC 管理、可做配置节宿主 |
| `USTRUCT()` | struct | 可作为 UPROPERTY、可用于蓝图、可序列化 |
| `UENUM()` | enum | 蓝图可用、可序列化 |
| `UPROPERTY()` | 成员变量 | GC 追踪、序列化、编辑器可见、蓝图读写 |
| `UFUNCTION()` | 成员函数 | 蓝图可调用/可实现、可做 RPC |
| `UINTERFACE()` | 接口 | 可被蓝图实现 |

宏括号里的**说明符（specifier）**才是真正定义行为的地方，比如：

- `UPROPERTY(EditAnywhere)` 编辑器可改 / `VisibleAnywhere` 只读显示
- `UPROPERTY(BlueprintReadWrite)` 蓝图可读写
- `UPROPERTY(Replicated)` 参与网络同步
- `UFUNCTION(BlueprintCallable)` 蓝图可调 / `BlueprintImplementableEvent` 蓝图实现、C++ 调用
- `UFUNCTION(Server/Client/NetMulticast)` RPC 方向

## 反射系统在运行时如何表示类型信息

### 运行时的元数据对象

注册完成后，运行时就有了对应的**元数据对象**：

| 元数据类 | 描述什么 | 如何获取 |
|---|---|---|
| `UClass` | 一个类的全部信息（名字、父类、属性列表、函数列表） | `GetClass()`、`StaticClass()` |
| `FProperty` | 一个成员变量的信息（名字、类型、偏移、标志） | `FindPropertyByName()` |
| `UFunction` | 一个成员函数的信息（参数、返回值、标志） | `FindFunction()` |

这张"表"的实体主要是：

- `UClass` / `UScriptStruct` / `UEnum` → 描述**类型**（对应 class / struct / enum）
- `FProperty`（及其子类 `FBoolProperty`、`FObjectProperty` 等）→ 描述**属性**
- `UFunction` → 描述**函数**

它们共同运行在 `UObject` 体系之上，这就是 UE 版的"运行时类型信息（RTTI）"，而且比 C++ 原生 RTTI 强得多。

`UClass` 是关键概念：**它是"描述类的类"**。每个 `UCLASS()` 标记的 C++ 类，运行时都有一个对应的 `UClass` 对象。`AMyActor::StaticClass()` 返回的就是它。

### 依赖反射表的上层系统

有了这张表，上层系统全部打通：

```
反射系统（UClass / FProperty / UFunction）
   ├─ 编辑器：遍历 FProperty → 自动生成 Details 面板
   ├─ 蓝图：遍历 UFUNCTION → 生成可拖拽节点
   ├─ GC：遍历 UPROPERTY 里的对象指针 → 标记存活
   ├─ 序列化：遍历 UPROPERTY → 决定存哪些字段
   └─ 网络：遍历标了 Replicated 的属性 → 决定同步什么
```

### 未标记 UPROPERTY 的裸指针为什么会悬空

裸 `UObject*` 指针不在反射表里，GC 看不见它，对象可能被回收，指针就悬空了。这就是"忘了加 UPROPERTY"会出 bug 的原因，也是 UE C++ 最常见的坑之一。

### 整条链路

**用 `UCLASS/UPROPERTY/UFUNCTION` 打标记 → UHT 扫描生成注册代码 → 编译后模块加载时把元数据写进反射系统 → 运行时得到 `UClass/FProperty/UFunction` → 编辑器、蓝图、GC、序列化、网络全都靠这张表工作。原生类是编译期注册的条目，蓝图类是运行时从资产构造的条目，两者在反射系统里平权，但蓝图必须挂在原生类之下。**

## 原生类与蓝图类在反射系统中是什么关系

两者**都是 UClass**，都活在反射系统里，但来源和存在方式完全不同：

| | 原生类（Native Class） | 蓝图类（Blueprint Class） |
|---|---|---|
| 定义在哪 | C++ 头文件，编译进二进制 | 编辑器里创建，存为 `.uasset` |
| UClass 何时产生 | **编译期**由 UHT 生成注册代码，模块加载时注册 | **运行时**从资产反序列化构造出来 |
| 路径 | `/Script/模块名.类名` | `/Game/路径/BP_名.BP_名_C` |
| 能否独立存在 | 能，是根基 | **不能**，必须有一个 C++ 祖先（最终追到 `UObject`） |
| 属性来源 | `UPROPERTY` 声明的成员 | 蓝图里加的变量（同样进反射，运行时生成） |
| 执行方式 | 机器码，快 | 蓝图虚拟机解释字节码，慢 |
| 典型用途 | 核心逻辑、性能敏感部分 | 配置、组合、快速迭代、策划改数值 |

几个关键认知：

1. **蓝图类不是"另一种语言"，它就是 UClass 的一个实例**，只不过它的元数据是运行时从磁盘资产读出来的，而不是编译期写死的。
2. **蓝图类必有 C++ 父类**。新建一个蓝图时选的那个父类，一路往上追一定是某个 `UCLASS()`。所以"纯蓝图项目"也逃不开 C++ 类，只是不需要自己写而已。
3. **蓝图类可以继续被继承**，形成蓝图继承链，每一层都是一个 UClass，`SuperStruct` 指向上层。
4. **蓝图变量也在反射系统里**，所以蓝图类同样能被 GC、被序列化、被网络复制——机制和原生类一致，只是注册时机不同。

### 配置节使用 `/Script/` 前缀的原因

- `[/Script/Engine.Engine]` 这类配置节的节头用 `/Script/`，是因为**只有 UCLASS 才可能有 `Config` 属性**，而 `Config` 说明符本身就依赖反射系统识别；
- 引擎启动时要"把这个节的值灌进某个类的成员"，前提是它得先在反射表里查到"这个类有这个属性"——这正是 UHT + 反射提供的；
- 蓝图类虽然理论上也能有配置，但因为它的属性是运行时才有的，实践里极少这么用。

## 说明符与元数据说明符有什么区别，各自的参考文档在哪里

### 宏括号里的两种参数

```cpp
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="Stats", meta=(ClampMin="0", ClampMax="100"))
float Health;
```

括号里的内容分成两组：

| | **说明符（Specifiers）** | **元数据说明符（Metadata Specifiers）** |
|---|---|---|
| 位置 | 直接写在括号里 | 写在 `meta=(...)` 里面（枚举值用 `UMETA(...)`） |
| 例子 | `EditAnywhere`、`BlueprintReadWrite`、`Config`、`Replicated`、`BlueprintCallable` | `ClampMin`、`DisplayName`、`ToolTip`、`Bitmask`、`MakeStructureDefaultValue` |
| 性质 | **运行时效应**：变成 flag，影响 GC、序列化、网络、蓝图暴露等实际行为 | **仅编辑器**：控制显示方式、控件形态、提示文字，**官方明确"只存在于编辑器，不要写依赖它的游戏逻辑"** |
| 页面 | 按 UCLASS/UPROPERTY/UFUNCTION 分好几个 | 集中在一个页面 |

`metadata-specifiers-in-unreal-engine` 这一个页面只覆盖 `meta=(...)` 这一组，不包含 `EditAnywhere`、`BlueprintReadWrite` 这些真正决定行为的 specifiers。官方文档也是把它们分成两套独立页面维护的。

### 官方参考文档入口

它们是**互相独立**的官方页面（英文版路径）：

| 内容 | 文档 | 管什么 |
|---|---|---|
| **Class Specifiers** | `dev.epicgames.com/documentation/unreal-engine/class-specifiers` | `UCLASS()` 里：`Blueprintable`、`Config`、`Abstract`、`BlueprintType`… |
| **Property Specifiers** | `dev.epicgames.com/documentation/unreal-engine/property-specifiers`（另有中文 `…/zh-cn/…/property-specifiers`） | `UPROPERTY()` 里：`EditAnywhere`、`BlueprintReadWrite`、`Category`、`Config`、`Replicated`… |
| **Function Specifiers** | 在 **UFunctions** 文档里（`…/unreal-engine/ufunctions`） | `UFUNCTION()` 里：`BlueprintCallable`、`BlueprintImplementableEvent`、`BlueprintNativeEvent`、`Server/Client/NetMulticast`… |
| **Struct Specifiers** | Structs 相关文档 | `USTRUCT()` 里 |
| **Metadata Specifiers** | `metadata-specifiers-in-unreal-engine` | 所有 `meta=(...)` / `UMETA(...)` |

> 中文/旧版镜像里，说明符还常散落在 **《Gameplay Classes》**（类说明符）、**《属性 / UProperties》**（属性说明符）、**《UFunctions》**（函数说明符+函数元标签）这几篇里，`Reflection System` 那篇则只是个总索引。

完整的"括号里能写什么"由四部分拼成：**Property Specifiers + Function Specifiers + Class Specifiers 三张表**（日常写代码对照用），再加上 **Metadata Specifiers**（打磨编辑器体验时用）。

### 选择判据

- **想改"行为和能力"**（能不能被蓝图继承、能不能编辑、要不要进 ini、走不走网络）→ 查 **Specifiers**（Class / Property / Function 各自的表）。
- **想改"显示和体验"**（显示成什么名字、数值范围滑块、提示文字、节点截断）→ 查 **Metadata Specifiers**。
- 位置判据：**在 `meta=(...)` 外面的就是 Specifier，在里面的是 Metadata。**

## UCLASS、UPROPERTY、UENUM、UFUNCTION 的说明符是如何定义和实现的

### 说明符的合法词表定义在 UHT 中

C++ 端是空宏，所以 specifier 的"合法词表"和含义就定义在 **UHT 自己的 C#/C++ 代码**里（UHT 是用 C++ 写的独立工具）。

UHT 内部有一套"关键字—说明符—验证器"的描述体系（这正是文档里提到的 `UhtKeyword` / `UhtSpecifier` / `UhtSpecifierValidator` 等元素）：

| UHT 概念 | 含义 |
|---|---|
| `UhtKeyword` | 关键字本身，如 `UCLASS`、`UPROPERTY`、`UENUM` |
| `UhtSpecifier` | 某个关键字下**允许的说明符**，如 `UCLASS` 下的 `Config`、`Blueprintable`；`UPROPERTY` 下的 `EditAnywhere`、`Config` |
| `UhtSpecifierValidator` | 校验规则：这个说明符**能不能带值**、**能用在哪个关键字上**、**和其他说明符是否冲突** |

关键结论：

- **`UCLASS` 和 `UPROPERTY` 虽然都叫 `Config`，但它们是两个完全独立的 `UhtSpecifier` 条目**，属于不同关键字的"词表"，各自有各自的 validator 和处理逻辑。它们**同名纯属语义相关，不是同一份定义**。
- 写了 UHT 不认识的说明符、或写错位置（比如把 `EditAnywhere` 写到 `UCLASS` 上），**UHT 阶段就会报错**，根本走不到 C++ 编译。这也是为什么"编译期报错信息"和"UHT 报错信息"长得不一样。

### 从宏到运行时对象的完整流水线

整条链路是 **UBT 扫描 → UHT 解析 → 生成代码 → C++ 编译 → 运行时构建反射对象**：

```
带 UCLASS/UPROPERTY... 宏 + specifier 的 .h
        │  UBT 扫描：发现含反射宏的头文件，若比上次有改动
        ▼
UHT 解析宏 & specifier → 校验 → 收集反射信息
        │
        ▼
生成两类文件：
  • Xxx.generated.h   —— 类体内联代码（StaticClass、GENERATED_BODY 展开物、thunk 声明）
  • Xxx.gen.cpp       —— 反射数据注册代码（.generated.inl 汇总到模块）
        │
        ▼
C++ 编译器把所有东西一起编译进二进制
        │
        ▼
引擎启动 / 模块加载时：执行注册代码，构造运行时反射对象
```

### 每种宏对应的运行时对象

**运行时每种宏对应一个 `UField` 派生对象**（这是反射系统的类型体系）：

| 宏 | 运行时生成的对象 | 作用 |
|---|---|---|
| `UCLASS()` | **`UClass`** | 类的引擎表示，持有属性链、函数表、父类指针、**CDO（类默认对象）** |
| `USTRUCT()` | `UScriptStruct` | 结构体的反射表示（**注意它不是 UObject**） |
| `UENUM()` | `UEnum` | 枚举项名 ↔ 值映射 |
| `UFUNCTION()` | **`UFunction`** | 函数的反射表示，蓝图调用 / RPC / `ProcessEvent` 全靠它 |
| `UPROPERTY()` | **`FProperty`（及其子类，如 `FFloatProperty`）** | 成员变量的反射表示，GC 追踪、序列化、Details 面板、网络复制全靠它 |

### 说明符最终被翻译成标志位与元数据

- 一部分变成 `EClassFlags` / `EPropertyFlags` / `EFunctionFlags` 等**枚举标志位**（如 `CPF_Config`、`FUNC_BlueprintCallable`）。
- 一部分（尤其 `meta=(...)` 和 `Category=`）变成 **元数据键值对**，主要供编辑器读取（文档明确："元数据只存在于编辑器，别写依赖它的游戏逻辑"）。
- `Config=Game` 这类还会在 `UClass` 上记录"用哪个 ini 类别"。

以 `UPROPERTY` 为例，生成的 `FProperty` 对象会带上：

- flags（由 `EditAnywhere`、`BlueprintReadWrite`、`Config`、`Replicated` 等翻译而来）
- 内存偏移、类型信息（`FFloatProperty` / `FObjectProperty` 等）
- 元数据（`Category`、`DisplayName`、`ClampMin`…）

`UClass` 内部用**链表**串起自己所有 `FProperty` 和 `UFunction`（配合父类链做继承查询），并持有一个 **CDO**——这就是"序列化时只存和 CDO 不同的值""编辑器重置为默认值"的底层依据。

## 不同宏的说明符之间如何配合

这些宏和 specifier 之间存在协作关系，而且是"分工 + 配合"的设计，不是各管各。`Config` 是教科书级的例子。

### `UCLASS(Config=Game)` 与 `UPROPERTY(Config)`：总开关与分项标记

它们**分工明确、必须配合**：

- **`UCLASS(Config=Game)`** —— **类级别的总开关**。做两件事：① 声明"这个类**可以**从 `.ini` 读写配置"；② 指定**用哪个配置类别/文件**（`Game` → 对应 `DefaultGame.ini` 等，`Engine`/`Editor`/`Input` 同理，类别清单定义在 `FConfigCache.ini`）。
  > 只写它 = "这个类有资格用配置"，但**不会有任何变量真的被存**。
- **`UPROPERTY(Config)`** —— **成员级别的分项标记**。声明"**这个具体变量**要参与配置存取"。它**不带类别参数**（类别由类那头统一指定）。
  > 只写它而不写类级别 `Config` = 无效/无主，因为没有指定往哪个 ini 类别读写。

**只有两者同时存在**，这个变量才会在 `obj SaveConfig` / `SaveConfig()` 时被写进对应 `.ini`，并在对象创建时载入。落盘格式形如：

```ini
[/Script/模块名.类名]
ExampleVariable=0.0f
```

关联细节：

- **可继承**：父类的 `Config` 属性，子类会自动继承并同样处理，且归入**同一配置类别**，只是落在以**子类名**命名的段标题下。
- `UCLASS(Config=...)` 会传播给子类且无法关闭，但子类可**重新声明 `Config=别的类别`** 来换文件。
- `UPROPERTY(GlobalConfig)` ≈ `Config`，区别是**子类不能覆盖**，且隐含 `BlueprintReadOnly`。
- 变体 `UCLASS(PerObjectConfig)`：**按实例**存配置，每个对象在 ini 里一个 `[对象名 类名]` 段。

### 其他跨宏协作关系

`Config` 不是孤例，UE 里大量 specifier 都是这种"类级声明能力 + 成员级启用"的**两级配合**：

| 场景 | 类/容器级（声明能力） | 成员级（启用） |
|---|---|---|
| **配置系统** | `UCLASS(Config=Game)` | `UPROPERTY(Config)` |
| **蓝图暴露** | `UCLASS(Blueprintable/BlueprintType)` | `UPROPERTY(BlueprintReadWrite)` / `UFUNCTION(BlueprintCallable)` |
| **网络复制** | （Actor 需 `bReplicates`） | `UPROPERTY(Replicated)` + `UFUNCTION(Server/Client/NetMulticast)` |
| **序列化/GC** | `UCLASS` 进反射系统 | `UPROPERTY()` 才会被 GC 追踪、序列化（**没标 `UPROPERTY` 的裸指针，GC 看不见，会被当野指针回收**） |
| **细节面板** | — | `UPROPERTY(EditAnywhere/VisibleAnywhere, Category=...)` |

### `meta=(...)` 与 `UMETA` 是横切所有宏的通用元数据通道

`UCLASS` / `USTRUCT` / `UENUM` / `UFUNCTION` / `UPROPERTY` **都支持 `meta=(...)`**（枚举值用 `UMETA`）。它是统一的"编辑器表现层"参数通道（如 `DisplayName`、`ClampMin`、`Bitmask`、`DeprecatedFunction` 等），这是这些宏在**语法结构层面**的共性联系。典型如位掩码：`UENUM(meta=(Bitflags))` 定义枚举 + `UPROPERTY(meta=(Bitmask))` 使用变量，两者配套才有编辑器下拉。

### 小结

**这些宏对 C++ 编译器基本是空的，真正读取 `UCLASS/UPROPERTY/UFUNCTION/UENUM` 及其 specifier 的是 UHT。UHT 在项目编译前扫描头文件，用自己内部的"关键字→说明符→验证器"词表解析并校验这些 specifier，然后生成 `Xxx.generated.h` 和 `.gen.cpp`；后者在运行时构造出 `UClass` / `FProperty` / `UFunction` / `UEnum` 等反射对象，specifier 被翻译成这些对象上的 flags 与 metadata。**

**各宏/specifier 之间采用"类级声明能力 + 成员级启用"的两级配合：`UCLASS(Config=Game)` 只是"这个类可用配置、并指定 ini 类别"的总开关，而 `UPROPERTY(Config)` 是"哪个变量真的存取配置"的分项标记——两者必须搭配才生效，且都可继承。蓝图暴露、网络复制、GC/序列化、Details 面板等都是同一套设计哲学。另外 `meta=(...)`/`UMETA` 是横跨所有宏的通用元数据通道。**

## 说明符按功能可以分为哪几类，同类之间如何配合

按**"specifier 影响哪个子系统"**来归类，可以分成 7 大类。这些 specifier 最终就是被 UHT 翻译成不同子系统的 flag，所以"分类"本质是**按它们最终置位的 flag 归到哪个子系统**。

### 七个功能域总览

| 功能域 | 影响的子系统 | 主要落在哪个宏上 |
|---|---|---|
| ① 蓝图交互 | 蓝图虚拟机 / 节点图 | UPROPERTY / UFUNCTION / UCLASS |
| ② Details 面板 / 编辑器显示 | 属性面板、编辑器 UI | UPROPERTY / UCLASS（+ meta）|
| ③ 配置文件 | .ini 配置系统 | UCLASS ⟷ UPROPERTY |
| ④ 序列化 / 持久化 | 存盘、加载、复制、导出 | UPROPERTY |
| ⑤ 网络复制 | 多人同步 | UPROPERTY ⟷ UFUNCTION ⟷ Actor |
| ⑥ GC / 内存 | 垃圾回收、引用追踪 | UPROPERTY |
| ⑦ 实例化 / 生命周期 | CDO、对象创建、模板 | UCLASS / UPROPERTY |

这些 specifier 被 UHT 翻译成 `EPropertyFlags`（CPF_*）、`EClassFlags`、`EFunctionFlags`（FUNC_*）和元数据。

### ① 蓝图交互组（Blueprint）

**成员**：

- 属性：`BlueprintReadOnly` / `BlueprintReadWrite` / `BlueprintGetter=Func` / `BlueprintSetter=Func`
- 函数：`BlueprintCallable` / `BlueprintPure` / `BlueprintNativeEvent` / `BlueprintImplementableEvent` / `BlueprintAuthorityOnly` / `BlueprintCosmetic`
- 类：`Blueprintable` / `NotBlueprintable` / `BlueprintType`

**组内配合（互斥 + 组合）**：

- 属性**读写级别四选一**：`ReadOnly`（蓝图能 Get 不能 Set）/ `ReadWrite`（能 Get 能 Set）；`Getter`/`Setter` 是把读写**路由到自己的 C++ 访问器函数**（可以校验/触发逻辑）。
  - `BlueprintGetter` 隐含 `BlueprintReadOnly`；`BlueprintSetter` 隐含 `BlueprintReadWrite`。
- 函数：`BlueprintCallable`（有执行引脚）vs `BlueprintPure`（无执行引脚、无副作用，纯取值）；`NativeEvent`（C++ 给默认实现 `_Implementation`，蓝图可覆写）vs `ImplementableEvent`（C++ 只声明，蓝图必须实现）。
- 类：`Blueprintable`（此类可被蓝图继承，默认关）/ `BlueprintType`（此类可作为蓝图变量类型）。

**跨组搭配（高频）**：

- **蓝图访问与编辑器可见是两条独立轴**，可自由组合。最经典：`EditAnywhere, BlueprintReadOnly` —— 策划在 Details 里调，蓝图只读，运行时只有 C++ 能改。
- `Category="X"` 同时影响**蓝图菜单分组**和 **Details 面板分组**（它是跨①②的公共项）。
- 私有成员要暴露给蓝图，必须加 `meta=(AllowPrivateAccess="true")`，否则 UHT 报错。
- `BlueprintNativeEvent` 常配合 `UFUNCTION` 的 `CallInEditor` 等做调试。

### ② Details 面板 / 编辑器显示组（Editor）

**成员**：

- 可编辑性（**六选一，互斥**）：`EditAnywhere` / `EditDefaultsOnly` / `EditInstanceOnly` / `VisibleAnywhere` / `VisibleDefaultsOnly` / `VisibleInstanceOnly`
- 显示修饰（meta）：`Category` / `ClampMin/Max` / `UIMin/Max` / `ToolTip` / `DisplayName` / `AdvancedDisplay` / `SimpleDisplay` / `EditCondition` / `EditConditionHides` / `InlineEditConditionToggle` / `NoResetToDefault` / `NoClear` / `ShowOnlyInnerProperties` / `Units`
- 类级：`ClassGroup` / `CollapseCategories` / `HideCategories` / `ShowCategories`

**组内配合**：

- **Edit 组和 Visible 组互斥**（不能同时标 `EditAnywhere` 和 `VisibleAnywhere`）。六选一：

| specifier | 类默认值(CDO/蓝图) | 摆放的实例 |
|---|---|---|
| EditAnywhere | 可编辑 | 可编辑 |
| EditDefaultsOnly | 可编辑 | — |
| EditInstanceOnly | — | 可编辑 |
| VisibleAnywhere | 只读 | 只读 |
| VisibleDefaultsOnly | 只读 | — |
| VisibleInstanceOnly | — | 只读 |

- **经验法则**：所有实例共享的调参值（移速、伤害）→ `EditDefaultsOnly`；每实例不同的设置 → `EditAnywhere`/`EditInstanceOnly`；**组件指针 → `VisibleAnywhere`**（指针本身不可换，但组件自己的属性仍可展开编辑）。
- meta 是"叠加修饰"：可以任意多个一起加，只调显示不改语义。比如 `ClampMin/Max` 硬钳制、`UIMin/Max` 只改滑条范围不钳制、`EditCondition="bEnable"` 让属性随某个 bool 动态启用/隐藏。

**跨组搭配**：

- `AdvancedDisplay` 把属性收进 Details 的"高级"折叠区；`SimpleDisplay` 相反。
- 和③配置组：`Config` 属性隐含 `BlueprintReadOnly`，但**不自动可见**，要显示仍需配 `Edit*`/`Visible*`。
- 和①：`Category` 是①②共用。

### ③ 配置文件组（Config）

**成员**：`UCLASS(Config=类别)` ⟷ `UPROPERTY(Config)` / `GlobalConfig`；变体 `PerObjectConfig`

**组内配合**：采用"类级总开关 + 成员级分项"的两级结构。`UCLASS(Config=Game)` 声明"此类可用配置"并指定 ini 类别（Engine/Editor/Input/Game…）；`UPROPERTY(Config)` 标记"哪个变量真的存取"，**不带类别**（继承类的类别）；两者**必须搭配**才生效，只写类级则没有变量被存，只写成员级则无主。`GlobalConfig` 与 `PerObjectConfig` 的差异、继承规则和落盘格式见「`UCLASS(Config=Game)` 与 `UPROPERTY(Config)`：总开关与分项标记」一节。

**跨组**：Config 属性隐含 `BlueprintReadOnly`（跨①）；配 `SaveGame` 是另一回事（走存档而非 ini，见④）。

### ④ 序列化 / 持久化组（Serialization）

这是最需要"选对窄旗标"的一组，因为有多个近似成员，各自排除**不同的序列化流程**。

**成员与行为矩阵**：

| specifier | 存盘(磁盘) | 对象复制/Duplicate | PIE 过渡 | 文本导出(复制粘贴) |
|---|---|---|---|---|
| `Transient` | ❌不存 | ✅复制 | ✅ | ✅导出 |
| `DuplicateTransient` | ✅存 | ❌重置默认 | ✅ | ✅导出 |
| `NonPIEDuplicateTransient` | ✅存 | ✅复制（PIE除外）| ❌重置 | ✅导出 |
| `TextExportTransient` | ✅存 | ✅复制 | ✅ | ❌不导出 |
| `SkipSerialization` | ❌不序列化 | — | — | ✅仍可文本导出 |
| `SaveGame` | 走**存档**序列化 | — | — | — |
| `Export` | 对象整体导出为子块 | — | — | — |
| `SerializeText` | 按文本 Import/Export | — | — | — |

**组内配合（选最窄的那个）**：

- `Transient`：纯运行时缓存/可重算值，加载时清零。**最常用**。
- `DuplicateTransient`：需要每实例唯一的值（如唯一 ID），复制时重置。
- `SaveGame`：只标记要进**存档**的字段（配合自定义 SaveGame 对象；它本身不自动存，需走存档流程）。
- 关键区分：**`Config` 走 .ini，`SaveGame` 走存档文件，`Transient` 不存**——三条不同的持久化通道，别混。

**跨组**：

- 和②：`VisibleAnywhere` + `Transient` 常见（运行时状态显示但不存）。
- 和⑤：网络复制的属性通常**不该**标 `Transient`（Transient 只管磁盘不管网络），但运行时缓存常同时 `Transient` + 不 `Replicated`。

### ⑤ 网络复制组（Network / Replication）

**成员**：

- 属性：`Replicated` / `ReplicatedUsing=OnRep_Xxx` / `NotReplicated` / `RepRetry`
- 函数：`Server` / `Client` / `NetMulticast` + `Reliable` / `Unreliable` + `WithValidation`
- 类/Actor：`bReplicates`（Actor 成员，非 specifier 但必需）

**组内配合（三级开关 + 回调）**：

1. **Actor 级**：`bReplicates = true`（构造函数里）——总开关。
2. **属性级**：`Replicated`（变化即同步）或 `ReplicatedUsing=OnRep_X`（同步后回调，客户端刷新 UI/播动画）。
3. **cpp 侧**：必须重写 `GetLifetimeReplicatedProps` + `DOREPLIFETIME`（或带条件的 `DOREPLIFETIME_CONDITION`），否则标了也不复制。
4. `NotReplicated`：结构体整体复制时，把某个纯本地字段剔除。
5. 函数 RPC：`Server`/`Client`/`NetMulticast` 决定方向，配 `Reliable`（保证到达）/`Unreliable`，`WithValidation` 加 `_Validate` 反作弊。

**跨组配合（关键坑）**：

- `ReplicatedUsing` 的回调 `OnRep_` 要标 `UFUNCTION()`（跨到函数反射）。
- **C++ 与蓝图差异**：蓝图 Set 节点自动触发 OnRep；C++ 直接改值不会自动触发，需手动调。
- 和④：`Replicated` 管网络、`Transient` 管磁盘，二者正交；一个属性可同时 `Replicated`（网络同步）但不 `SaveGame`（不进存档）。
- 条件复制 `COND_OwnerOnly` 等（在 cpp 的 DOREPLIFETIME_CONDITION，非宏 specifier）控制"发给谁"。

### ⑥ GC / 内存组（Garbage Collection）

**这一组几乎只有一个但最重要：`UPROPERTY()` 本身。**

- **裸 C++ 指针不标 `UPROPERTY` → GC 看不见 → 对象可能被回收成野指针**。所以任何持有 UObject 指针的成员变量都要标 `UPROPERTY()`（哪怕不带别的 specifier）。
- 容器里放 UObject（`TArray<AActor*>` 等）也要 `UPROPERTY()`，GC 才会追踪其元素。
- 相关：`TObjectPtr<>`、`TWeakObjectPtr<>`、`TStrongObjectPtr` 是 C++ 侧的智能指针辅助，与 `UPROPERTY` 配合。

**跨组**：几乎所有其他组的属性都以 `UPROPERTY(...)` 为基础——**GC 追踪是"默认底座"，其他组是叠加语义**。

### ⑦ 实例化 / 生命周期组（Instancing）

**成员**：

- `Instanced`（属性：内嵌对象实例，每实例独立一份，序列化时内嵌）
- `EditInline` / `EditFixedSize`（编辑器内编辑内嵌对象/数组）
- `DefaultToSelf` / `CallInEditor` / `DisplayName`（函数侧编辑器行为）
- 类级：`Abstract` / `Deprecated` / `PerObjectConfig` / `Within=`

**组内配合**：`Instanced` 常配 `EditInline`（或 `DefaultToInstanced` 类级）让内嵌对象在 Details 里可展开编辑、且每个拥有者一份独立实例（典型如自定义组件配置对象）。

### 跨组搭配的通用规律

1. **正交轴自由组合**：蓝图访问（①）、编辑器可见（②）、持久化（③④）、网络（⑤）是**四条独立的轴**，可任意叠加。一个属性常常是这样的"全家桶"：

```cpp
UPROPERTY(EditDefaultsOnly, BlueprintReadOnly,         // ①②：策划调、蓝图读
           Category="Stats", meta=(ClampMin="0"),       // ② 显示
           ReplicatedUsing=OnRep_Health)                // ⑤ 网络
float Health;
```

2. **互斥组只能选一个**：Edit/Visible 六选一、蓝图读写四选一。选错 UHT 直接报错。
3. **两级配合模式**（类级开关 + 成员级启用）反复出现：Config、Blueprintable、PerObjectConfig 都是这个套路。
4. **持久化三条通道别混**：`Config`(.ini) / `SaveGame`(存档) / `Transient`(不存)。
5. **`UPROPERTY()` 是底座**：要 GC 追踪、要进任何系统，先有 `UPROPERTY`。
6. **meta 是横切装饰**：`meta=(...)` 横跨所有宏，只影响编辑器表现，不写游戏逻辑依赖它。

### 小结

specifier 可以按**它最终置位的 flag 属于哪个子系统**分成 7 组：**①蓝图交互、②Details/编辑器、③配置文件、④序列化持久化、⑤网络复制、⑥GC、⑦实例化**。**组内**多为"互斥选一"（如 Edit/Visible 六选一、蓝图读写四选一）+ "meta 叠加修饰"；**组间**是四条正交轴（蓝图/编辑器/持久化/网络）自由组合，外加反复出现的"**类级总开关 + 成员级分项**"两级配合（Config、Blueprintable 皆如此）。三条持久化通道（Config/SaveGame/Transient）别混、`UPROPERTY()` 是 GC 与一切的地基。

## UClass 类型、UClass 对象与它所描述的类之间是什么关系

讨论反射时，"`UClass` 这个 C++ 类型"和"某个 `UClass` 的实例对象"很容易被混用为同一个词，需要先区分。

### 三个术语的约定

| 术语 | 指什么 | 举例 |
|---|---|---|
| **`UClass`（类型）** | C++ 里的那个 class 定义，`class UClass : public UStruct` | 编译期概念 |
| **UClass 对象** | `UClass` 这个类型的**实例**，运行时真实存在于堆上 | `UMyThing::StaticClass()` 的返回值 |
| **XXX** | 被描述的那个类，可能是 native C++ 类，也可能只是个蓝图 | `UMyThing`、`BP_Enemy_C` |

通常所说的"一个 UClass"，指的都是 UClass 对象。

### 系统中 UClass 对象的数量与来源

UClass 对象很多，几千到上万个，来源三类：

1. 每个带 `UCLASS()` 的 native 类型 → 一个 UClass 对象（`UMyThing::StaticClass()` 缓存的那个）
2. 每个蓝图类 → 一个 UClass 对象（类型是 `UBlueprintGeneratedClass`，**没有对应的 C++ 类**）
3. 引擎内部的元类 → `UObject`、`UClass`、`UStruct`、`UFunction` 自己也各有一个 UClass 对象

它们的 C++ 类型**不全是 `UClass`**，而是 `UClass` 或其子类（`UBlueprintGeneratedClass`、`UDynamicClass` 等），统一按 `UClass*` 使用：

```cpp
UMyThing::StaticClass()->GetClass()          // == UClass::StaticClass()
SomeBPClass->GetClass()                      // == UBlueprintGeneratedClass::StaticClass()
```

但都能当 `UClass*` 用，这就是多态。

### 三个层次的示意图

```
【第 0 层：C++ 类型，编译期】
   UObject      UClass      UMyThing      UEnemy
      │            │            │            │
      │ 每个 UCLASS 类型在运行时生成一个 UClass 对象
      ▼            ▼            ▼            ▼
【第 1 层：UClass 对象，运行时元数据】
   U_Object     U_Class      U_MyThing    U_Enemy
   (名字"Object")(名字"Class")  │            │
                              │ 各持有一个 CDO
                              ▼            ▼
【第 2 层：CDO 与业务实例】
   CDO_MyThing  CDO_Enemy     实例A 实例B   实例C ...
   (类型 UMyThing)(类型 UEnemy)  (类型 UMyThing)
```

关键：**第 1 层的每个对象，类型都是 `UClass`（或子类）；但它们各自持有的 CDO，类型完全不同**——`U_MyThing` 的 CDO 是 `UMyThing` 类型，`U_Enemy` 的 CDO 是 `UEnemy` 类型。也就是说，每个 UClass 对象指向的 CDO 不只是指针不同，**CDO 的类也不同**。

```cpp
UClass* U_MyThing = UMyThing::StaticClass();
UClass* U_Enemy   = UEnemy::StaticClass();

U_MyThing->GetDefaultObject()->GetClass() == U_MyThing;  // true
U_Enemy  ->GetDefaultObject()->GetClass() == U_Enemy;    // true
// 两个 CDO 的类不同，但两个 UClass 对象的类相同：
U_MyThing->GetClass() == U_Enemy->GetClass();            // true，都是 UClass
```

### 实例化与持有关系

- **`UClass` 本身是个类，可以实例化。** `UClass` 是普通 C++ 类，它的实例就是那些 UClass 对象。实例化由引擎在模块加载/蓝图编译时完成，不手动 `new`。
- **它描述的那个类 XXX 也是个类，也可以实例化**，分两种：
  - XXX 是 native 类（`UMyThing`）→ 是 C++ 类，能 `NewObject<UMyThing>()`
  - XXX 是蓝图类 → **没有 C++ 类**，只有那个 UClass 对象。所谓"实例化蓝图"就是拿这个 UClass 对象当模板 spawn，产出的对象 `GetClass()` 指向它。此时"类"这个概念完全由 UClass 对象承载。
- **系统里有很多个 UClass 对象，类型都是 `UClass`（或子类）**，统一按 `UClass*` 使用。
- **每个 UClass 对象指向的 CDO 不一样，但不止于此。** 每个 UClass 对象还各自持有自己的 `Children` 链（`FProperty`/`UFunction` 描述）、自己的名字、自己的父类指针。CDO 只是它持有的众多东西之一。

### 关系汇总表

| 关系 | 数量比 | 说明 |
|---|---|---|
| `UClass` 类型 → UClass 对象 | 1 : N | 类型与实例 |
| UClass 对象 → 它描述的 XXX | 1 : 1 | native 时对应一个 C++ 类；蓝图时 XXX 只有这一个代表 |
| UClass 对象 → 自己的 CDO | 1 : 1 | 强引用持有，`ClassDefaultObject` |
| UClass 对象 → XXX 的实例 | 1 : N | 靠实例的 `ClassPrivate` 反向指回，UClass 不维护列表 |
| CDO → XXX 的实例 | 1 : N | 克隆源，构造时拷属性 |
| UClass 对象 → FProperty/UFunction | 1 : N | **这个才是真"包含"**，`Children` 链聚合 |

### 唯一真正的"包含"关系

只有一处算包含：**UClass 对象聚合了描述信息**（属性、函数、接口、父类），这些是它的组成部分，生命周期绑死。

而对 CDO 和实例，都不是包含：

- UClass 对象 → CDO：**持有引用**（语义上是"我的模板"，不是"我的部件"）
- UClass 对象 → 实例：**完全没有正向关系**，只有实例单方面指回来

### 元层次的尽头

```cpp
UMyThing* A = NewObject<UMyThing>();
A->GetClass()                    // U_MyThing   （第 1 层对象）
A->GetClass()->GetClass()        // U_Class     （UClass::StaticClass()）
A->GetClass()->GetClass()->GetClass()  // 还是 U_Class，自指，到顶
```

三层就到头了：业务对象 → 描述它的 UClass 对象 → 描述 UClass 的那个 UClass 对象（自指）。

`UClass::StaticClass()->GetDefaultObject()` 确实返回一个对象，它的类型是 `UClass`——也就是"UClass 这个类的 CDO"。它是个 UClass 对象，但不描述任何具体业务类，纯粹是模板占位。日常开发不用碰，知道有这么个东西即可。

### 小结

`UClass` 是类，UClass 对象是它的实例；每个 UClass 对象描述一个 XXX 并各持一个类型为 XXX 的 CDO；XXX 的实例通过 `ClassPrivate` 指回那个 UClass 对象。三样东西、三个指针、没有包含。

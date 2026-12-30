# 引擎架构与渲染框架

## Engine、Editor、Game 分别是什么

三者是一组"底层平台 → 开发工具 → 最终成品"的分层关系。

### 一句话定位

| 概念 | 本质 | 类比 |
|---|---|---|
| **Engine（引擎）** | 可复用的**底层框架/运行时**，提供所有游戏通用的能力 | 汽车的**发动机+底盘**（与装什么车壳无关） |
| **Editor（编辑器）** | 建在引擎之上的**可视化开发工具**（即 `UnrealEditor.exe`） | 汽车**工厂+装配车间** |
| **Game（游戏）** | 用引擎和编辑器做出的**最终成品**（内容+规则） | 造出来的**那辆具体的车** |

关键关系：**Engine 是地基，Editor 和 Game 都建立在它之上**。Editor 用来"造" Game；Game 运行时"只带 Engine、不带 Editor"。

### Engine 包含什么

引擎 = 所有游戏都需要、但不应该每个项目重写一遍的通用能力。官方把引擎的功能归纳为三大类模块：**Runtime（运行时）、Editor（编辑器功能）、Developer（开发工具）**。"引擎包含什么"主要指 **Runtime 运行时部分**，它涵盖：

- **核心基础**：`Core`、`CoreUObject`（反射/UObject 系统所在）、内存、容器、数学、文件/配置系统（ini 就在这层）
- **渲染（Rendering / RHI）**：把模型、材质、光照画到屏幕上（Lumen、Nanite、阴影、后处理…）
- **物理与碰撞**：Chaos 物理、碰撞检测、射线追踪
- **动画**：骨骼网格、动画蓝图、蒙太奇
- **音频**：混音、3D 定位音效
- **输入系统**：键鼠/手柄/触屏映射
- **网络（Networking/Replication）**：客户端-服务器模型、属性与 RPC 复制
- **Gameplay 框架骨架**：`AActor`、`APawn`、`ACharacter`、`AController`、`AGameMode`、`UWorld`/`ULevel`、各种 `UActorComponent`
- **资源与序列化**：`UTexture`/`UMaterial`/`UStaticMesh` 等资产类型、`UObject` 加载与序列化、GC
- **脚本/反射**：蓝图虚拟机 + UHT 反射系统

凡是"帧循环、画一帧、算物理、播声音、读输入、跑网络、管内存/GC、加载资源"这些与具体游戏内容无关的通用机制，都是引擎负责的工作。引擎不知道也不关心做的是射击还是种田游戏。

在代码层面，引擎还体现为一个全局对象 `GEngine`（`UEngine` 类型），它有两个子类：

- **`UGameEngine`**：运行**游戏**时使用的引擎实例（管理 `GameInstance`、游戏视口等）；
- **`UEditorEngine`**（实际是 `UUnrealEdEngine`）：运行**编辑器**时使用的引擎实例（多了 Actor 工厂、选择/撤销、PIE 等功能）。

编辑器本身也是"运行在引擎上的一个程序"——官方注释原话："Engine that drives the Editor. Separate from UGameEngine because it may have much different functionality." 换言之，Editor 是引擎的一个"特殊宿主"，Game 是另一个宿主。

### Editor 是什么

Editor 就是 `UnrealEditor.exe`——日常打开的整个可视化开发环境。它本身是一个 UBT "目标（target）"，类型是 `TargetType.Editor`，即"扩展了虚幻编辑器"的构建目标。

它包含引擎的全部能力，再加上一套只在开发期需要、不应该进入最终游戏的工具：

- 关卡编辑器（摆放 Actor、地形、光照）
- 各种资产编辑器（材质编辑器、动画编辑器、蓝图编辑器、Niagara…）
- 细节面板（Details，依靠反射系统遍历 `FProperty` 自动生成）
- 内容浏览器、世界大纲、视口
- **PIE（Play-In-Editor）**：在编辑器里直接"试玩"
- 导出/导入、打包、Build 光照、Cook 等流程工具

在代码组织上，这些工具放在 **Editor 模块**里。官方文档明确：Editor 模块"只为编辑器构建编译"，好处是"创建自定义编辑器功能时不臃肿运行时（Shipping）构建"。这也是 `Config=Editor` 这类配置只在编辑器存在、打包后没有的原因。

Editor = Engine + 一堆"开发期专用工具"。它是生产力工具，玩家永远看不到它。

### Game 是什么

Game 有两层含义，需要区分：

**① 作为"UBT 构建目标"（TargetType.Game）**：官方定义是"一个独立运行的游戏，需要 cooked（烘焙过）的数据才能运行"，也就是打包出来的可执行程序（如 `MyGame.exe`）。它：

- 链接 Engine（Runtime 模块），但不链接 Editor 模块；
- 需要把内容 **Cook（平台化烘焙）+ 打包**才能运行；
- 是面向玩家的成品。

**② 作为"项目内容"**：即游戏的玩法本身——Gameplay 模块代码（`Source/项目名/`）加上 Content 里的关卡、蓝图、资产、角色、规则、数值。这一层是"一个游戏区别于其他游戏"的部分。

Engine 与 Game 的分界线：

> **帧时序、文件加载、图形驱动 → 属于引擎；关卡、角色、剧情、美术风格、数值平衡 → 属于游戏。**

引擎提供"怎么运行"的通用机制，游戏提供"运行什么内容、按什么规则玩"。

### 三者与构建目标的对应关系

UBT 能构建的几种 target 正好是这三个词的工程化体现：

| Target 类型 | 是什么 | 包含 Editor？ | 产物 |
|---|---|---|---|
| **Editor** | 扩展虚幻编辑器 | ✅ 含 | `UnrealEditor.exe`（开发时使用） |
| **Game** | 独立游戏 | ❌ 不含 | 打包后的玩家程序 |
| **Client / Server** | Game 的联网分化版 | ❌ | 客户端 / 专用服务器 |

每个 target 又能按**状态**编译：Debug / DebugGame / **Development**（编辑器默认）/ **Shipping**（发布，剥掉控制台与统计工具）。VS 解决方案里看到的 `Development Editor`、`Development`、`Shipping` 之类的组合，就是"**状态 + 目标**"两个维度的组合。

### 三者与 ini 配置类目的对应关系

`Config=Engine / Game / Editor` 三个配置类目分别对应这三个层次的配置：

- **Engine 类目** → 引擎级通用设置（渲染、网络、默认地图…），**运行时也要使用**；
- **Game 类目** → 游戏/项目设置（玩法数值、项目信息…）；
- **Editor 类目** → 仅编辑器工具设置，**打包成 Game 后不存在**。

运行时需要读取的配置不能写进 `Config=Editor`，因为 **Editor 那一层在最终 Game 里不会被编译/打包进去**。

### 分层示意图

```
┌──────────────────────────────────────────┐
│  Game（成品：内容 + 玩法规则 + 项目代码）       │  ← 玩家看到的部分
├──────────────────────────────────────────┤
│  Editor（可视化工具：关卡/蓝图/材质/细节面板…） │  ← 仅开发期，不进包
│         （Editor 模块，TargetType.Editor）     │
├──────────────────────────────────────────┤
│  Engine（Runtime：渲染/物理/音频/输入/网络/     │
│          UObject反射/GC/资源/Gameplay骨架…）   │  ← 通用地基，Editor 和 Game 都靠它
│         （Core / CoreUObject / Engine 模块）   │
└──────────────────────────────────────────┘
```

总结：

- **Engine** 是"所有游戏共用的通用运行时框架"（渲染、物理、反射、GC、网络…），它本身不代表任何具体游戏；
- **Editor** 是"建在引擎上的可视化开发工具"（`UnrealEditor`），只在开发期存在；
- **Game** 是"用前两者做出的最终成品"（内容+规则），打包后只带 Engine、不带 Editor。

**Editor 用来造 Game，Engine 是两者共同的地基。**

## UEngine、UGameEngine、UEditorEngine、UUnrealEdEngine 之间是什么派生关系、有什么区别

这几个类的正确拼写是 `UUnrealEdEngine`。`UUnrealEdEngine` 是 `UEditorEngine` 的子类，与 `UGameEngine` 没有继承关系；它们不是"三层并列"的结构，而是"一个基类 + 两大分支 + 编辑器分支下面再有一层具体实现"。

### 继承关系

```
UObjectBase → UObjectBaseUtility → UObject → UEngine → ...
                                              （另：UEngine 还继承自 FExec，提供控制台命令）

                              ┌─ UGameEngine          （Runtime/Engine 模块，打包游戏用）
                    UEngine ───┤
                              └─ UEditorEngine        （Editor/UnrealEd 模块，编辑器基类）
                                     │
                                     └─ UUnrealEdEngine （Editor/UnrealEd 模块，编辑器「真正」的实现）
                                            （同时多重继承 FNotifyHook）
```

官方 API 文档的继承树对这几条给得很明确：

- `class UGameEngine : public UEngine` —— 遗产链 `UObjectBase→...→UObject→UEngine→UGameEngine`（派生类还有 `UDisplayClusterGameEngine`）
- `class UEditorEngine : public UEngine` —— 官方注释原话：**"Engine that drives the Editor. Separate from UGameEngine because it may have much different functionality than desired for an instance of a game itself."**
- `class UUnrealEdEngine : public UEditorEngine, public FNotifyHook` —— 遗产链 `UObjectBase→...→UEngine→UEditorEngine→UUnrealEdEngine`（派生类有 `UDisplayClusterEditorEngine`）

### 各类的职责

| 类 | 所在模块 | 角色 | 全局指针 |
|---|---|---|---|
| **`UEngine`** | `Runtime/Engine`（Core 运行时） | **抽象基类**：公共的引擎机制——`WorldList` 管理、`Tick(DeltaTime)`、配置/ini、`GameInstance` 基类管理、视口/客户端、客户端-服务器公共逻辑。**本身不区分"游戏"还是"编辑器"** | `GEngine`（类型就是 `UEngine*`，指向实际子类实例） |
| **`UGameEngine`** | `Runtime/Engine` | **独立游戏 / 打包后的 Player 宿主**。持有一个 `UGameInstance* GameInstance`、一个 `GameViewportClient`、单一 Game WorldContext | `GEngine` 指向它 |
| **`UEditorEngine`** | `Editor/UnrealEd` | **编辑器驱动基类**：PIE/SIE、Actor 工厂、选择/撤销事务、多 World（`EditorWorld` + `PlayWorld`）、视口客户端、Commandlet 运行环境 | `GEditor`（类型 `UEditorEngine*`） |
| **`UUnrealEdEngine`** | `Editor/UnrealEd` | **`UEditorEngine` 的完整实现**，是 `UnrealEditor.exe` 真正实例化的那个类。增加了 CookOnTheFly 服务器、组件可视化器管理、编辑器选项实例、材质/音效复制粘贴缓冲区、自动重导入管理等编辑器功能 | `GEngine` 和 `GEditor` **都指向同一个实例** |

### UGameEngine 与 UEditorEngine 的区别

两者是"同一个进程宿主的两套引擎实现"，差异集中在三点：

**① World / GameInstance 的数量语义不同**

- **`UGameEngine`**：一个 `GameInstance` + 一个 Game World（单一 `FWorldContext`）。符合"一场游戏只运行一个世界"的直觉。
- **`UEditorEngine`**：**同时管理多个 World**——视口里编辑的 `EditorWorld`、点击 Play 后运行的 `PlayWorld`（PIE）、可能还有预览 World。对应地就有多个 `FWorldContext`、多个 `GameInstance`（编辑态一个、PIE 一个）。

两者的 `Tick` 都会遍历 `WorldList`，区别在于编辑器的 `WorldList` 里通常不止一个世界。

**② 能力集不同**

- `UGameEngine`：只带"运行游戏"必需的视口、输入、GameInstance、网络。
- `UEditorEngine`：额外包含 Actor 工厂（`ActorFactories`）、选择/变换/撤销（`BeginTransaction`、`ApplyDeltaToActor`）、关卡与包管理、PIE/SIE 生命周期（`StartPlayInEditor`、`EndPlayMap`）、Commandlet 执行等。**这些功能在打包的游戏里不需要，所以被隔离在 Editor 模块**——`IS_MONOLITHIC` / `WITH_EDITOR` 宏可以把这些代码整体裁掉。

**③ 为什么 `UEditorEngine` 和 `UGameEngine` 是平级而不是继承关系**

官方的理由就是那句注释：编辑器的需求"可能与游戏实例想要的功能大相径庭"。强行做成继承只会造出一个臃肿的公共父类，所以 Epic 选择"公共部分放到 `UEngine`，差异分到两个兄弟子类"。

### UEditorEngine 与 UUnrealEdEngine 为什么要分两层

- **`UEditorEngine`** 是"编辑器引擎的接口/基类"，功能不全。典型场景是 **Commandlet（命令行批处理）**：`FEngineLoop::PreInit` 里读取 `/Script/Engine.Engine` 的 `EditorEngine` 键，`StaticLoadClass(UEditorEngine::StaticClass(), ...)` 实例化的是它——因为 Commandlet 只需要轻量的编辑器环境，不需要完整编辑器。也正因为如此，有些编辑器功能（如 `SelectActor`）在 `UEditorEngine` 上**没有实现**，在 Commandlet 模式下调用会失败。
- **`UUnrealEdEngine`** 是"完整编辑器"：`FEngineLoop::Init` 里读取同一个配置段的 `UnrealEdEngine` 键，`StaticLoadClass(UUnrealEdEngine::StaticClass(), ...)` 实例化它。**启动 `UnrealEditor.exe` 时，`GEngine`/`GEditor` 实际指向的就是这个类的对象。**

`UEditorEngine` 是"编辑器能力的抽象层"（供 Commandlet 等轻量场景复用），`UUnrealEdEngine` 是完整编辑器的完整实现。

### 引擎实例的类是如何选出的

`FEngineLoop` 初始化时不写死类，而是**从 ini 反射式地查类名再加载**：

```cpp
// 编辑器路径（FEngineLoop::Init 中）
FString UnrealEdEngineClassName;
GConfig->GetString(TEXT("/Script/Engine.Engine"), TEXT("UnrealEdEngine"),
                   UnrealEdEngineClassName, GEngineIni);
EngineClass = StaticLoadClass(UUnrealEdEngine::StaticClass(), nullptr, *UnrealEdEngineClassName);

// Commandlet / 轻量编辑器路径（FEngineLoop::PreInit 中）
GConfig->GetString(TEXT("/Script/Engine.Engine"), TEXT("EditorEngine"), ...);
UClass* EditorEngineClass = StaticLoadClass(UEditorEngine::StaticClass(), ...);

// Game 路径：读同一个段的 "GameEngine" 键，默认 /Script/Engine.GameEngine
```

由此可得：

1. **`[/Script/Engine.Engine]` 里的 `GameEngine=` / `EditorEngine=` / `UnrealEdEngine=` 条目，就是在指定"用哪个类当引擎实例"**。这也是 `StaticLoadClass` 的第一个参数要传"期望的基类"做类型约束的原因（传错基类会直接返回 `nullptr`）。
2. **可以自定义引擎子类**：写好类后在 `DefaultEngine.ini` 里修改这几行指向自定义子类即可（`GameEngine=/Script/MyModule.MyGameEngine` 之类）。
3. **`GEngine` 的静态类型永远是 `UEngine*`**：运行期到底是 `UGameEngine` 还是 `UUnrealEdEngine`，由"当前启动的是哪个 Target（Game 还是 Editor）"决定。这就是"**Editor 和 Game 共用同一份主循环骨架，只是 `GEngine` 的多态实例不同**"的具体落点。

### 示意图与要点

```
               UEngine  (GEngine : 公共机制 / 主循环 / WorldList / Tick / 配置)
                  │
     ┌────────────┴─────────────┐
 UGameEngine                 UEditorEngine  (GEditor : 编辑器能力 + Commandlet 轻量环境)
 「一个 GameInstance              │
  一个 World」              UUnrealEdEngine  ← UnrealEditor.exe 真正实例化的那个
  = 打包游戏宿主                「多个 World(Editor+PIE)、Actor工厂、选择/撤销、Cook…」
```

要点：

- **`UEngine`** = 引擎的"公共基因"，全局单例 `GEngine`。
- **`UGameEngine`** = **运行时分支**：一个世界、一个 GameInstance，打包游戏使用。
- **`UEditorEngine`** = **编辑器分支的基类**：多世界、PIE、事务、工厂；Commandlet 使用它。
- **`UUnrealEdEngine`** = **编辑器分支的"完全体"**：平时打开的 `UnrealEditor` 就是它，`GEngine` 和 `GEditor` 同指一个实例。
- **选择哪个类实例化**：由启动的 Target 类型 + `[/Script/Engine.Engine]` 里的 `GameEngine` / `EditorEngine` / `UnrealEdEngine` 配置项决定，**通过反射加载，不写死**。

## AActor、APawn、AController、ACharacter、AHUD 之间是什么关系

这五个类都是 Unreal **Gameplay 框架**的核心类。理解它们要分两条线看：**继承关系（谁是谁的父类）**和**协作关系（运行时谁管理谁）**。混淆这两个概念通常是因为把这两条线混在了一起。

### 继承关系

这五个类全都是 `AActor` 的后代（AActor 自己是根）。

```
UObject （引擎所有对象的根基）
 └── AActor （能放进关卡/世界里的实体基类）  ← 其余四个类都继承它
      │
      ├── APawn （"可被控制器附身的身体"）
      │    └── ACharacter （"会走会跳、带骨骼网格的强化版 Pawn"）★最常用
      │
      ├── AController （"控制 Pawn 的大脑"，本身无实体）
      │    ├── APlayerController （人类玩家的大脑：处理输入/相机/HUD）
      │    └── AAIController    （AI 的大脑：行为树/寻路）
      │
      └── AHUD （平视显示器，往屏幕上画血条/准星/UI）
```

- `AActor` 是所有这些类的**根**。
- `APawn` → `ACharacter` 是**父子**关系（Character 是 Pawn 的子类）。
- `AController`（及其子类 PlayerController/AIController）**也是** AActor 的子类，但它**和 Pawn 是平行的两支**，互不继承。
- `AHUD` 同样是 AActor 的一个独立分支。

**"大脑"（Controller）和"身体"（Pawn/Character）是两套并列的体系，只是都继承了 AActor。**

### 运行时的协作关系

继承只是"血统"，游戏运行时它们按下面的方式分工协作：

```
                    ┌──────────────────────────────┐
                    │  AGameMode（裁判/规则，只在服务器）
                    │  负责"生成谁、指定用哪个类"
                    └───────────────┬──────────────┘
                                    │ 生成 & 指定
            ┌───────────────────────┼───────────────────────┐
            ▼                       ▼                       ▼
   ┌────────────────┐    ┌──────────────────┐    ┌──────────────┐
   │ AController    │────▶│  APawn /         │    │ AHUD         │
   │ (大脑/无实体)   │控制  │  ACharacter      │    │(屏幕信息层)  │
   │ PlayerController│Possess│(身体/有实体)    │    │ 由 PlayerCon-│
   │ 或 AIController │     │ 有网格/碰撞/移动  │    │ troller 持有  │
   └────────────────┘    └──────────────────┘    └──────────────┘
         │ 持有                    │ 反向引用
         │ MyHUD ──────────────────┘ GetController()
         ▼
   输入→指挥身体；还提供相机、HUD
```

核心互动机制 —— **Possess（附身）**：

- `AController` 通过 **`Possess(Pawn)`** 附身一个 Pawn，用 `UnPossess()` 放弃。
- 附身后，两者**互相持有指针**：`Controller->GetPawn()` 拿到身体；`Pawn->GetController()` 反向拿到大脑。
- 默认**一个 Controller 同一时刻只控制一个 Pawn**（一一对应）。

### 各类的职责

| 类 | 本质 | 有没有实体(网格/碰撞) | 类比 | 职责 |
|---|---|---|---|---|
| **AActor** | 一切"能放进世界"的对象的基类 | 可有可无 | "万物之基" | 提供变换、组件容器、网络复制等基础能力 |
| **APawn** | 可被 Controller 附身的"身体" | ✅ 有 | 身体（无意识） | 世界的物理呈现，接收大脑指令去行动 |
| **ACharacter** | Pawn 的子类（人形专用） | ✅ 有（胶囊+骨骼网格+移动组件） | 有血有肉的身体 | 自带行走/跳跃/游泳/动画，做角色首选它 |
| **AController** | 控制 Pawn 的"大脑"，**非物理** | ❌ 无 | 大脑 | 决定 Pawn 做什么、怎么表现；持有 ControlRotation（朝向意图） |
| ├ APlayerController | 人类玩家的大脑 | ❌ 无 | 玩家的大脑 | 处理键鼠输入、管相机(PlayerCameraManager)、**持有 HUD** |
| └ AAIController | AI 的大脑 | ❌ 无 | AI 的大脑 | 用行为树/寻路/感知驱动 Pawn |
| **AHUD** | 屏幕信息绘制层 | ❌ 无 | 显示屏 | 画血条/准星/小地图；由 PlayerController 生成并持有 |

### 容易混淆的几点

**1. 为什么 Controller 是"无实体"的？**

它只是"意志/逻辑"，不需要在世界里可见。真正站在世界里、有碰撞有模型的是 Pawn/Character。**大脑（Controller）指挥身体（Pawn）**——这是整个框架最核心的比喻。

**2. Pawn 和 Character 如何选择？**

- 需要人形、能走跳、要骨骼动画 → 使用 **Character**（自带 `CapsuleComponent` + `Mesh` + `CharacterMovementComponent` 三件套）。
- 只是被 AI 简单驱动的载具、怪物、飞行物等 → 直接使用 **Pawn** 更轻。

**3. HUD 挂在哪里？谁来决定使用哪个类？**

- HUD 由 **PlayerController 生成并持有**（`MyHUD` 指针，`GetHUD()` 可取）。
- "到底用哪个 Pawn 类、哪个 Controller 类、哪个 HUD 类"——全部由 **GameMode** 统一指定（`Default Pawn Class` / `Player Controller Class` / `HUD Class`）。GameMode 是"总装配图"，只在服务器存在。

**4. 分层记忆**

- **身体层**：Pawn / Character（有实体，被控制）
- **控制层**：Controller / PlayerController / AIController（大脑，无实体）
- **表现层**：HUD / UMG（画到屏幕上）
- **规则层**：GameMode（裁判，指定以上所有类）

### 总结

它们**全是 `AActor` 的子类**（同一家族）。其中 **`APawn`→`ACharacter` 是"身体"分支**（Character 是能走跳的强化 Pawn），**`AController`(→PlayerController/AIController) 是"大脑"分支**（无实体，通过 `Possess` 附身身体）。**`AHUD`** 是另一个独立分支，负责把信息画到屏幕上，由 PlayerController 持有。"该用哪个身体、哪个大脑、哪个 HUD"统一由**裁判 `GameMode`** 来指定。

心智模型：`GameMode` 当裁判分配角色 → `Controller`（大脑）附身 `Pawn/Character`（身体）→ `HUD` 把状态显示到屏幕。

## 引擎主循环是如何运作的

引擎主循环（Engine Loop）是"一帧一帧不停地运行、驱动整个世界往前走"的 `while` 循环。它的源码集中在 `Engine/Source/Runtime/Launch/` 里的 **`Launch.cpp`（`GuardedMain`）+ `LaunchEngineLoop.cpp`（`FEngineLoop`）**。

### FEngineLoop 的生命周期

主循环的核心是 **`FEngineLoop`**（官方定义："Implements the main engine loop"）。它的生命周期分为以下几个阶段，其中只有 `Tick` 是"循环"：

| 阶段 | 做什么 | 是不是循环 |
|---|---|---|
| `PreInit` | 搭建基础设施（日志、线程池、配置、模块、RHI、Slate…） | ❌ 运行一次 |
| `Init` | 创建 `GEngine`、建视口、加载第一张地图 | ❌ 运行一次 |
| **`Tick`** | **推进一帧**（世界、Actor、输入、渲染…） | ✅ **每帧调用，这就是"主循环"** |
| `Exit` | 拆除（停渲染线程、关模块、RHI 退出…） | ❌ 运行一次 |

真正"循环"的地方在 `GuardedMain` 里：

```cpp
// Launch.cpp（简化）
EnginePreInit(CmdLine);          // GEngineLoop.PreInit —— 失败就直接 return，此时还没有 GEngine
...
EngineInit();                    // GEngineLoop.Init —— 在这里 NewObject 出 GEngine（Editor→UEditorEngine / Game→UGameEngine）
...
while (!IsEngineExitRequested()) // ★ 主循环本体
{
    EngineTick();                // → GEngineLoop.Tick()：一帧
}
// 循环结束 → RAII CleanupGuard 保证走 GEngineLoop.Exit()
```

**引擎主循环 = `while` 循环反复调用 `FEngineLoop::Tick()`，直到调用 `RequestEngineExit`（关闭窗口、按 Alt+F4、控制台 `quit`…）。**

平台的入口各不相同——Windows 是 `WinMain`、Linux 是标准 `main`、Mac/安卓各有各的 `Launch*.cpp`——但它们**最终都汇入同一个 `GuardedMain`**。这是 UE 能跨平台的原因：平台差异被挡在入口之外，主循环是统一的。

### 从 GuardedMain 到 Actor::Tick 的调用链

每个 `Tick` 都是被这条链一层层调下来的：

```
GuardedMain
 └─ while(!IsEngineExitRequested) EngineTick()
     └─ FEngineLoop::Tick()                    ← 一帧的"总调度"（游戏线程）
         └─ GEngine->Tick(DeltaTime, bIdle)    ← UGameEngine / UEditorEngine::Tick
             └─ 遍历 WorldList（可有多个 World）
                 └─ UWorld::Tick(TickType, DeltaSeconds)   ← 一张地图推进一帧
                     ├─ 网络收包 / 分发 (TickDispatch)
                     ├─ 按 TickGroup 分组驱动 Actor/Component 的 Tick ← 游戏逻辑在这里
                     └─ 收尾（延迟 Spawn、完成帧、交给渲染）
```

这条链是：`FEngineLoop`（进程/帧级）→ `GEngine`（引擎级）→ `UWorld`（地图级）→ `Actor/Component`（对象级）。在 Actor 里写的 `Tick`，最顶端就是被那个 `while` 驱动的。

### FEngineLoop::Tick 一帧做了什么

游戏线程视角，5.x 略有增减但骨架不变。按顺序：

```
① BeginFrame 广播        FCoreDelegates::OnBeginFrame + flush 线程日志
② 基准测试门控           超过 MaxFrameCounter / MaxTickTime → RequestExit
③ 更新时间               UpdateTimeAndHandleMaxTickRate
                         → 写 FApp::CurrentTime / DeltaTime；帧率上限在这里 Sleep
④ 渲染线程 BeginFrame     ENQUEUE_RENDER_COMMAND(BeginFrame) 投给 RT；各 Scene 投 StartFrame
⑤ 泵消息 + 判 Idle        PumpMessages(true)；ShouldUseIdleMode → bIdleMode（失焦降频）
⑥ 采集输入               Slate 轮询设备状态 → FinishedInputThisFrame（GWorld 本帧就能读到）
⑦ ★ GEngine->Tick(Δt)    —— World/Actor/网络/异步加载时间片全在这一句里
⑧ 启动动画门控           WaitForMovieToFinish（还没播完就阻塞后续）
⑨ Slate UI Tick          ProcessLocalPlayerSlateOperations + FSlateApplication::Tick
                         （UMG 的 OnTick 晚于 Actor Tick）
⑩ RHI Tick               RHITick（每帧更新，不是"提交"）
⑪ 帧尾同步               FFrameEndSync::Sync → 让 GT 与 RT / RHI 对齐
⑫ 清理 + 帧号           删上一帧 PendingCleanupObjects（下一帧才真正 delete）；GFrameCounter++
⑬ EndFrame 回调          FTSTicker / OnEndFrame 模块级回调、控制台命令落地
```

几个容易产生错误认识的要点：

**1. DeltaTime 是怎么来的**：Windows 用高精度计时器读取当前时间，"本帧时间 − 上帧时间"就是 `DeltaTime`。物体速度 100/s，一帧（60fps≈0.0167s）大约移动 `100×0.0167≈1.67` 单位。所有"每帧移动"都靠这个 Δt 保持帧率无关。

**2. 主循环里 `GEngine->Tick` 只有一行，但内部极重**——所有 gameplay 都在里面。主循环和游戏逻辑的分界是：主循环负责**调度与时序**（何时开始帧、计算 Δt、采集输入、提交渲染、同步线程），具体内容由 `GEngine→UWorld→Actor` 逐层填充。

**3. Idle 模式会"变节奏"**：窗口失焦等情况下 `bIdleMode` 会降频，Δt 和 Tick 次数都可能变化。不能把"每帧一次"当成硬实时——依赖固定频率的逻辑要自己按 Δt 累积。

**4. 帧尾同步是"多线程错峰"的关键**：游戏线程（GT）默认**领先渲染线程（RT）约一帧**，对 RHI 线程可领先更多（`r.OneFrameThreadLag` / `r.GTSyncType`）。GT 不必等 GPU 画完就推进下一帧的逻辑，这是 UE 高吞吐的原因。

### GEngine->Tick 与 UWorld::Tick：为什么不是"直接更新一个世界"

进入 `UGameEngine::Tick` 后，引擎**不假设只有一个世界**，而是遍历 `WorldList`。因为编辑器里常常同时存在多个 World：

- 正在编辑的关卡是一个 World；
- 点击 PIE（在编辑器中运行）后，运行的游戏是**另一个** World；
- 材质球/角色预览面板还可能有自己的 World；
- 无缝切换地图时，新旧 World 会短暂共存。

引擎挑出有效 World 后调用 `UWorld::Tick`，其内部主干是：

```cpp
// LevelTick.cpp · UWorld::Tick（简化）
广播 OnWorldTickStart;
网络 TickDispatch();  TickNetClient();        // 收包/分发，先于逻辑
ProcessAsyncLoading(...);                     // 给异步加载时间片
导航系统 Tick();
广播 OnWorldPreActorTick;
按 TickGroup 分组驱动 Actor/Component::Tick();  // ★ 游戏逻辑
广播 OnWorldPostActorTick;
... 延迟 Spawn 处理 / 完成帧
```

### TickGroup：一帧内的执行顺序

`Actor/Component` 的 Tick 不是无序执行的，而是**按组顺序执行**，保证"物理前/中/后"的因果正确：

| 顺序 | Tick 组 | 含义 |
|---|---|---|
| 1 | **`TG_PrePhysics`** | 帧的开始；**默认组**。要跟物理对象交互的运动放这里，这样位移能进入本帧物理模拟 |
| 2 | `TG_StartPhysics` | 物理模拟即将开始 |
| 3 | **`TG_DuringPhysics`** | 到达此处时物理模拟**已经开始**（可与游戏线程并行） |
| 4 | `TG_EndPhysics` | 物理模拟结束 |
| 5 | `TG_PostPhysics` | 物理算完之后（读物理结果、做后处理） |
| 6 | `TG_PostUpdateWork` | 相机等更新；处理本帧创建的延迟 Spawn |
| — | （Timer 夹在 PostPhysics 与相机之间） | |

规则要点：

- **每个组会把组内所有 Actor/Component 的 Tick 跑完，才进入下一个组**；
- 除了分组，还能设置 **Tick 依赖（Tick Dependency）**：指定"A 的 Tick 跑完我才执行"，用来处理物理/顺序相关的行为；
- 不指定最小间隔就每帧一次；也可设置"最小间隔"或"完全不 Tick"。

主循环保证"物理前 → 物理中 → 物理后 → 相机/收尾"这个顺序；在哪个组 Tick，决定了读到的物理/Transform 是"这一帧的"还是"上一帧的"。

### GT / RT / RHI 三条线程的分工与时序

主循环不是单线程运行，它协调三条线程：

| 线程 | 职责 | 时序关系 |
|---|---|---|
| **游戏线程 GT**（运行 `FEngineLoop::Tick`） | 逻辑、Actor Tick、网络、输入 | 每个 `Tick` 开头把绘制命令 `ENQUEUE` 给 RT |
| **渲染线程 RT** | 场景遍历、绘制命令、视图计算 | 典型**落后 GT 一帧** |
| **RHI 线程** | 把渲染命令翻译成 GPU API 调用 | 可再落后；`RHITick` 每帧更新但**不是"提交完成"** |

**绘制发生在所有业务 Tick 完成之后**——先逻辑后渲染。GT 通过 `FFrameEndSync::Sync` 在帧尾和 RT/RHI 对齐，形成"GT 领先 RT 一帧"的流水线，这是 UE 吞吐高的核心设计。

### 主循环维护的多条时间轴

主循环推进的不只有一个时间。世界时间（`LevelTick.cpp`）有几种语义，选错会出 bug：

| 时间 | 是否受暂停影响 | 是否受 Time Dilation（慢动作）影响 |
|---|---|---|
| `RealTimeSeconds` | ❌ 不受 | ❌ 不受（真实时间） |
| `TimeSeconds` | ✅ 暂停即停 | ✅ 变慢/变快（游戏时间） |
| `UnpausedTimeSeconds` | ✅ 排除暂停累计 | ✅ 仍受膨胀 |
| `AudioTimeSeconds` | 音频专用 | 通常不跟随全局膨胀 |

**默认 `FTimerManager` 使用游戏时间**——所以暂停菜单会冻结 Timer；要"暂停时仍播放"的 UI/动画，需要用真实时间驱动。

### 主循环与其他引擎子系统的关联

- **反射系统**：主循环里 `GEngine->Tick → UWorld::Tick` 能找到并调用 `Tick`，依靠的是反射表里的 `UClass`/`UFunction`（`Tick` 本身是可被反射/蓝图实现的函数）。
- **配置 ini**：主循环 `PreInit` 阶段 `AppInit` 里 `GConfig` 才可用；`[/Script/Engine.Engine]`、`RendererSettings`、`GarbageCollectionSettings`、`NetworkSettings` 等关键节，正是在启动早期被读进 CVar 并应用到对应系统的。
- **垃圾回收**："删除上一帧 `PendingCleanupObjects`"——主循环里对象不是立刻销毁，而是标记后**下一帧才真正 delete**，这是为了避免 Tick 途中出现悬空指针。
- **Engine / Game / Editor**：`while` 循环和 `Tick` 骨架三者共用；区别只是 `GEngine` 到底是 `UGameEngine`（Game/打包）还是 `UEditorEngine`（Editor），以及 Editor 会多运行 PIE 的第二个世界。

### 总纲

- **引擎主循环 = `GuardedMain` 里的 `while(!IsEngineExitRequested()) EngineTick()`，本体是 `FEngineLoop::Tick()`**，由 `FEngineLoop` 这个"顶层运行时驱动"承载。
- **一帧做的事**：广播 BeginFrame → 计算 Δt/限帧 → 投 BeginFrame 给渲染线程 → 采集输入 → **`GEngine->Tick`（世界/Actor/网络/异步加载）** → Slate UI → RHI Tick → **帧尾同步 GT/RT/RHI** → 清理待删对象 → 帧号++ → EndFrame。
- **下钻链**：`FEngineLoop`(帧) → `GEngine`(引擎) → `UWorld`(地图，可多个) → 按 **TickGroup（物理前/中/后）** 驱动 `Actor/Component::Tick`。
- **并发模型**：GT 领先 RT 约一帧、先逻辑后渲染、帧尾同步——这是高吞吐的关键；对象延迟一帧销毁，`bIdleMode` 会降频（不是硬实时）。
- **跨平台**：入口因平台而异，但都汇入同一个 `GuardedMain` → `FEngineLoop`（PreInit/Init/**Tick 循环**/Exit）。

## 在 Actor 的 Tick 中编写逻辑是否属于游戏逻辑（Gameplay）开发

是的，而且是最标准、最"上层"的那一类。

按分层来看：

```
┌─ Gameplay 业务逻辑层  ← Actor::Tick 在这里
├─ Gameplay 框架骨架 (AActor/APawn/AController/AGameMode...)  ← 引擎提供
├─ 反射/UObject/GC/主循环 (CoreUObject + Launch)  ← 引擎地基
├─ 渲染 (RenderCore/Renderer/RHI)  ← 图形方向在这层
└─ 平台/RHI 后端 (VulkanRHI/D3D12RHI)
```

`AActor::Tick` 运行在 **GT（游戏线程）** 上，被 `UWorld::Tick` 按 **TickGroup**（PrePhysics/DuringPhysics/PostPhysics…）驱动。在 `Tick` 里写的"每帧移动、检测、扣血、状态机推进、触发技能"这类逻辑，就是教科书定义的 gameplay 逻辑。Epic 官方的分界线：

> **帧时序、文件加载、图形驱动 → 属于引擎；关卡、角色、剧情、数值平衡 → 属于游戏。**

`Tick` 里做的就是后半句的事。

区分"业务"与"引擎/图形"的判断标准：

| 编写的内容 | 属于哪个方向 |
|---|---|
| `Actor::Tick` 里改 Transform、跑状态机、处理输入反应、AI 决策、伤害结算 | ✅ **Gameplay 业务** |
| 组件（`UActorComponent`）封装一块可复用行为 | ✅ Gameplay（偏架构） |
| 自定义 `FPrimitiveSceneProxy` / 写 Pass / HLSL | ❌ 图形方向 |
| 改 `TickGroup`、处理 GT↔RT 数据同步 | ⚠️ **交界**：动机是 gameplay，但已经碰到引擎线程机制 |

`Tick` 里**不能直接访问渲染资源、不能假设数据对其他线程可见**。在 `Tick` 里"修改了某些数据并让画面跟着变化"时，需要跨线程通信——这正是 `ENQUEUE_RENDER_COMMAND` 存在的理由。这三个概念构成一条递进链：`Tick`(GT) → 想影响渲染 → `ENQUEUE_RENDER_COMMAND` 跨到 RT → RT 最终通过 `FDynamicRHI` 下令给 GPU。

## ENQUEUE_RENDER_COMMAND 宏做了什么

### 定位

**它是"游戏线程 → 渲染线程"投递一段待执行代码的标准方式**：把一段 lambda **打包成一个任务放进渲染线程的命令队列**，渲染线程轮到自己时再取出来执行。官方原话："两个线程间通讯的主要方法……游戏线程将命令插入渲染命令队列，渲染线程在开始时调用执行函数。"

### 为什么需要它

GT 和 RT 是两个并行线程，各自持有自己的数据（GT 拥有 `UObject`/`UPrimitiveComponent`，RT 拥有 `FPrimitiveSceneProxy`）。在 GT（比如 `Tick`）里修改了东西、想让渲染线程做对应操作时，**不能直接调用 RT 的函数**（线程不安全 + 时序错乱），而必须"投递一个命令，让 RT 在它的时间片上安全地执行"。

### 宏展开后做了什么

```cpp
ENQUEUE_RENDER_COMMAND(MyCmd)(
    FRHICommandListImmediate& RHICmdList   // ← 这段 lambda 会在 RT 上运行
    { ... 渲染线程里做的事 ... }
);
```

展开分两步：

**① 宏本身**只定义一个"名字标签"结构体 + 转发到 `EnqueueUniqueRenderCommand<那结构体>`：

```cpp
#define ENQUEUE_RENDER_COMMAND(Type) \
    struct Type##Name { static const char* CStr(){return #Type;} ... }; \
    EnqueueUniqueRenderCommand<Type##Name>
```

**② `EnqueueUniqueRenderCommand` 是真正的逻辑**，它做了一个关键分支判断：

```cpp
if (IsInRenderingThread())
{
    // 如果本来就在 RT 上 → 不绕弯，直接执行
    Lambda(RHICmdList);
}
else
{
    // 如果是在 GT（或其它线程）→ 打包成 GraphTask 投递
    TGraphTask<EURCType>::CreateTask()
        .ConstructAndDispatchWhenReady(Forward<LAMBDA>(Lambda));
}
```

投递出去的那个 `EURCType`（`TEnqueueUniqueRenderCommandType`）**继承自 `FRenderCommand`**，而 `FRenderCommand::GetDesiredThread()` **固定返回 `ENamedThreads::GetRenderThread()`**——这就是"这个任务必须由渲染线程执行"的指定点。之后：

- `TGraphTask` 被放进 **TaskGraph** 的渲染线程队列；
- 渲染线程主循环（`RenderingThreadMain` → `ProcessThreadUntilRequestReturn`）从自己的队列取出任务 → `TGraphTask::Execute` → 调 `DoTask`；
- `DoTask` 里拿到 `FRHICommandListImmediate& RHICmdList`，**把 lambda 送进去执行**。

完整语义是：在 GT 写的 lambda，**被搬运到 RT 执行，并拿到一个 `RHICmdList` 用来录渲染命令**。这也是 lambda 的参数永远是 `FRHICommandListImmediate&` 的原因——在这条命令真正落地时，它提供了"录 GPU 命令"的入口。

### 使用规则

1. **捕获必须"自给自足"**：lambda 捕获的变量要在 RT 执行时仍然有效。**不要捕获 GT 随时会修改/会被 GC 的 `UObject` 裸指针**——正确做法是**在 GT 把数据拷贝/快照出来（堆上、值拷贝），捕获这份拷贝**，让 RT 拥有它（官方 `USkinnedMeshComponent` 更新骨骼变形就是"堆上分配 → 拷贝变形 → 传过去 → RT 负责删除"的范例）。
2. **它是异步的**：入队就返回，不保证 RT 何时执行。要"等 RT 追上"使用 **`FRenderCommandFence`**（`BeginFence`/`Wait`/`GetNumPendingFences`），或编辑器离线操作使用 **`FlushRenderingCommands`**（阻塞 GT 直到 RT 追平）。
3. **在 RT 上调用它不会死循环**：`IsInRenderingThread()` 分支会**直接同步执行**，避免自己给自己投递。
4. **性能**：每条命令都是一个 GraphTask，有开销；高频小操作不要滥用，应批量合并。

### 与图形方向开发的关系

这个宏是"从 gameplay 世界跨进渲染世界"的那道门。自定义 `FPrimitiveSceneProxy`、更新顶点缓冲、上传纹理、修改渲染线程资源时，从 GT 侧触发改动基本都依靠它（或其 RDG/场景代理的等价机制）。

## FDynamicRHI 是什么

### 定位

**`FDynamicRHI` 是"动态绑定的 RHI"所实现的抽象接口**——官方定义原话："The interface which is implemented by the dynamically bound RHI." 头文件在 `Runtime/RHI/Public/DynamicRHI.h`。它是 **UE 把"平台无关的渲染命令"翻译成"具体图形 API 调用"的那个多态根**。

### 在架构中的位置

`FDynamicRHI` 是 RHI 那一层的抽象定义处：

```
上层（Renderer / RenderCore / RDG）  ← 只面对 RHI 抽象，不知道底下是啥 API
        │  调用 FRHICommandList / RHI 接口
        ▼
   FDynamicRHI  ★（抽象基类，定义"一个图形后端该提供哪些能力"）
        │  运行时多态：全局单例 GDynamicRHI 指向实际后端
        ├── FVulkanDynamicRHI   (VulkanRHI 模块)   → vkCmd* / vkQueueSubmit
        ├── FD3D12DynamicRHI    (D3D12RHI 模块)
        ├── FOpenGLDynamicRHI   (OpenGLDrv)
        ├── FMetalDynamicRHI    (Apple/MetalRHI)
        └── FNullDynamicRHI     (空实现，如无渲染/服务器)
```

官方 API 文档的继承树列出了这几个子类：`FDynamicRHI` → `ID3D12DynamicRHI`、`IVulkanDynamicRHI`(实现 `FVulkanDynamicRHI`)、`FOpenGLDynamicRHI`、`FNullDynamicRHI` 等。

### 它提供的能力

`FDynamicRHI` 里是一大堆 **`RHI...` 开头的虚函数**——即"一个图形后端必须提供的原子能力"：

- **资源创建**：`RHICreateBuffer`、`RHICreateTexture2D`、`RHICreateBlendState`、`RHICreateBoundShaderState`、各种 Shader/PSO 创建…
- **提交与同步**：`RHISubmitCommandLists`（把录好的 command list 批量提交给 GPU）、`RHIBlockUntilGPUIdle`、`RHIAdvanceFrameFence`…
- **设备/队列查询**：`RHIGetNativeDevice`、`RHIGetNativeInstance`、`RHIGetNativeGraphicsQueue`、`RHIGetNativeCommandBuffer`…（这些返回的就是底层 `VkDevice`/`VkQueue`/`VkCommandBuffer` 之类的原生句柄）
- **生命周期**：`PostInit`（RHI 初始化后、渲染线程启动前调用）、`Shutdown`、`RHIAcquireThreadOwnership`/`RHIReleaseThreadOwnership`（RHI 线程 ownership 切换）。
- **类型识别**：`GetInterfaceType()` 返回 `ERHIInterfaceType`（`D3D12`/`Vulkan`/`OpenGL`/`Metal`/`Null`），供上层在少数需要"知道当前后端是什么"的地方分支。

**为什么叫 "Dynamic"（动态）**：因为 **UE 在启动时根据平台/项目设置（`DefaultGraphicsRHI` 配置）动态选择并实例化一个具体后端**，把它赋给全局指针 **`GDynamicRHI`**。之后所有上层 RHI 调用都通过 `GDynamicRHI->RHIxxx(...)` 走**虚函数分派**到实际后端的实现。这就是"动态绑定"的含义——**编译期不写死用哪个 API，运行期（启动时）多态选定**。

### 与 FRHICommandList 的分工

| 概念 | 角色 | 类比 Vulkan |
|---|---|---|
| **`FRHICommandList` / `FRHICommandListImmediate`** | **"录制"侧**：RT 用它录下"要做什么"（draw、设置状态、资源屏障） | 在 `ENQUEUE_RENDER_COMMAND` 的 lambda 里拿到的那个对象 ≈ **正在录制的 `VkCommandBuffer`** |
| **`FDynamicRHI`（+ 其后端子类）** | **"执行/翻译"侧**：把录好的命令真正翻译成图形 API 调用、提交给 GPU | ≈ **驱动后端**：`vkCmd*` 的实现 + `vkQueueSubmit` 的落地 |

**`FRHICommandList` 负责"记剧本"（延迟执行），`FDynamicRHI` 负责"照剧本执行"（真正调 API）**。"RHI 线程把 `FRHICommandList` 翻译成 `vkCmd*` 再 `vkQueueSubmit`"这个"翻译+提交"的落地代码就在 `FVulkanDynamicRHI` 里。

版本演进细节：老图形 API（D3D11/OpenGL）不支持真正的管线/多线程录制，`FDynamicRHI` 之外还得继承 `IRHICommandContextPSOFallback` 来"模拟"PSO 行为；而 D3D12/Vulkan/Metal 这些现代 API 的 `FDynamicRHI` 子类**直接继承 `FDynamicRHI` 就够**，因为现代 API 本身就原生支持命令缓冲/管线对象。这也是 UE5 的现代后端实现更"干净"的原因。

### 从 Actor::Tick 到 GPU 的递进链路

这三个概念是从上层业务一路下沉到 GPU 的三个台阶：

```
① Actor::Tick (GT, Gameplay 业务)         ← "每帧要干什么"
        │ 想让渲染随逻辑变化
        ▼
② ENQUEUE_RENDER_COMMAND(...)  (GT→RT 投递)  ← "把活打包派给渲染线程"
        │ lambda 在 RT 执行，拿 FRHICommandListImmediate 录命令
        ▼
   FRHICommandList 录命令（记剧本，延迟执行）
        │ RHI 线程取出、翻译
        ▼
③ FDynamicRHI (GDynamicRHI 多态后端)        ← "照剧本调真实 API、提交 GPU"
        │ 具体是 FVulkanDynamicRHI / FD3D12DynamicRHI ...
        ▼
      vkQueueSubmit → GPU
```

- **① 是纯 Gameplay**：编写角色/规则/表现逻辑，运行在 GT。
- **② 是跨线程桥梁**：GT 想影响渲染时的标准投递手段，把一段代码搬到 RT 运行并给它录命令的入口。
- **③ 是引擎最底层的图形抽象**：定义"后端该有哪些能力"，运行时多态选 Vulkan/D3D12/...，把录好的命令真正翻译、提交给 GPU。

`Tick` 是 Gameplay 方向的日常工作；要跨进图形方向，第一道要掌握的机制就是 `ENQUEUE_RENDER_COMMAND` 这套 GT↔RT 通信；`FDynamicRHI` 属于"按需下沉"的 RHI 底层——日常做效果不需要接触，只有在修改底层资源/排查平台渲染 bug 时才需要深入。

## GameThread、RenderThread、RHI 的结构与 Vulkan 的 CPU、command buffer、GPU 是什么关系

两者的结构是同一套"先记录、后提交、延迟执行"的现代图形 API 设计哲学。UE 的三线程结构本质上就是把 Vulkan 那套 CPU→command buffer→GPU 的流水线**在 CPU 侧又细分了几层，并在最底下用 RHI 抽象掉了具体的图形 API**。

### 核心映射关系

| Vulkan 世界 | UE 世界 | 角色本质 |
|---|---|---|
| **CPU（应用线程）** | **GT + RT + RHI（三个都在 CPU 上）** | "生产者"：准备并提交工作 |
| —— 决定画什么（游戏逻辑） | **Game Thread（GT）** | 攒场景状态（`FScene`/`SceneProxy`），产"剧本" |
| `vkCmd*` 把命令**录进** `VkCommandBuffer`（不执行） | **Render Thread（RT）** 把命令录进 **`FRHICommandList`**（不执行） | **录制命令缓冲区**（延迟执行的核心） |
| `VkCommandBuffer`（GPU 原生指令） | `FRHICommandList`（**平台无关**的中间指令） | "命令缓冲区"这个载体 |
| （驱动内部把 cmd buffer 变成 GPU 指令） | **RHI Thread**：把 `FRHICommandList` **翻译**成 `vkCmd*` / D3D12 `CommandList` | 翻译 + 提交 |
| `VkQueue` + `vkQueueSubmit` | RHI 线程 `vkQueueSubmit(Queue, ...)` → GPU 队列 | **提交到队列，GPU 开始执行** |
| **GPU** | **GPU** | 真正的"执行者" |

> **RT 录 `FRHICommandList` ≈ `vkCmd*` 录 `VkCommandBuffer`；RHI 线程翻译并提交 ≈ `vkQueueSubmit`；GPU 执行两者完全一致。**

官方源码也印证了这一点——Vulkan RHI 后端的 `FVulkanCmdBuffer` 就是直接包装 `VkCommandBuffer`，`FVulkanQueue` 包装 `VkQueue`，最后在 `VulkanQueue.cpp` 里调用 `vkQueueSubmit` 把一批 submit 交给 GPU。

### 记录与执行分离的延迟解耦

这是 Vulkan command buffer 的核心，也是 UE 多线程渲染的核心：

- **Vulkan**：`vkCmdDraw` 只是往 buffer 里追加一条指令，**立刻返回**；真正执行要等 `vkQueueSubmit`。录制便宜，提交（`vkQueueSubmit` 里驱动校验+交给 GPU）才贵。
- **UE**：RT 调 `RHICmdList.DrawPrimitive` 也只是 `ALLOC_COMMAND` 把一条命令 `placement new` 进 `FRHICommandList` 链表，**不立即执行**；等 RHI 线程取出来翻译、提交。

"CPU 提前准备、GPU 稍后执行"带来同一个红利：CPU 可以领先 GPU 好几帧地准备命令，GPU 在那头运行之前提交的命令——这就是 UE 的 **"single frame behind"（落后一帧）渲染器**和 Vulkan 的 **frames-in-flight（多帧在飞）** 完全是同一回事。

### 多线程并行录制

- **Vulkan**：可以从多个线程**并行录制多个** `VkCommandBuffer`，前提是**每个线程使用自己的 `VkCommandPool` + `VkCommandBuffer`**；但最终 `vkQueueSubmit` **不是线程安全的，只能一个线程提交**。
- **UE**：**RT（以及并行任务）可以并行生成多个 `FRHICommandList`（Parallel Commandlist Generation）**；但**提交必须有序、由 RHI 线程统一完成**。官方规则原话："任何线程都可以创建 command list，但只能在（RHI）线程提交；录制和翻译可乱序，但分发和提交必须按序。"

"为什么要单独设置一个提交线程"的理由两者相同：**"在大型引擎里，通常从后台线程完成提交，这样主渲染循环线程可以继续执行"**——这正是 RHI 线程存在的意义：把"翻译+提交"从 RT 剥离，让 RT 继续去准备下一帧。

### 同步原语的对应关系

| UE | Vulkan | 用途 |
|---|---|---|
| `FFrameEndSync::Sync` | 帧间同步逻辑 | 让 GT/RT/RHI 之间保持"最多领先一帧"的流水线 |
| `FRHICommandListImmediate::RHIThreadFence` | `vkQueueSubmit` 的 `VkFence` | 标记提交完成、CPU 等 GPU 到某点 |
| （资源屏障/状态转换） | `vkCmdPipelineBarrier` | 管理资源状态与可见性 |
| `r.OneFrameThreadLag` | frames-in-flight 深度 | 控制 GT 领先 RT/RHI 的帧数 |

UE 文档明确说明：无论怎么并行化，**"向 GPU 提交命令的顺序与单线程渲染器完全相同"**——这与 Vulkan 里 `vkQueueSubmit` 保证"batch 按数组顺序开始执行"是同一种"乱序准备、有序提交"的契约。

### UE 与 Vulkan 的结构差异

数据流上的类比完全成立，但结构上有三处 UE 比 Vulkan 多出来的东西：

**① UE 把"CPU 侧"拆成了三个阶段，Vulkan 只有一个笼统的"CPU"。**

Vulkan 视角里 CPU 就是"录命令的那个东西"；UE 则把它切成 **GT（定内容）→ RT（录命令）→ RHI（翻译提交）**。UE 的三线程 ≈ Vulkan 的"CPU 那一格"被放大成了三级流水线。GT 做的事（场景逻辑、可见性）在纯粹的 Vulkan 程序里通常也是"CPU 做的"，只是没有单独分线程。

**② RHI 的 `FRHICommandList` 是"平台无关的中间表示"，而 `VkCommandBuffer` 已经是 GPU 原生指令。**

这是最大的区别。**RHI 是一层硬件抽象（Hardware Abstraction Layer）**：

- RT 录的是 `FRHICommandList`——与 D3D12 / Vulkan / Metal 都无关的统一指令；
- RHI 线程负责把它**翻译**成当前后端的原生命令（Vulkan 后端翻成 `vkCmd*`、D3D12 后端翻成 ID3D12GraphicsCommandList 的命令）。

准确地说：**`FRHICommandList` 更像是"UE 自己定义的、比 Vulkan command buffer 更高一层的中间命令流"，RHI 线程才是真正做"Vulkan 应用主线程"工作的地方。** Vulkan 没有这一层——Vulkan 录的就是 GPU 的"母语"；UE 录的是"世界语"，RHI 负责翻译成"母语"。

**③ RHI 线程是可选的，且存在"单机模式"。**

- 老 API（D3D11/OpenGL）没有真正的 command buffer，RHI 命令可能直接在 RT 上"同步执行"（等价 `Bypass`，直接调图形 API）；
- D3D12/Vulkan 这类现代 API 才真正走"录制→翻译→提交"；UE5 甚至支持**去掉独立 RHI 线程、由 RT 直接提交（单机 RHI 模式）**，因为现代 API 本身支持多线程录制 command buffer。

### 对照示意图

```
【纯 Vulkan 应用】                    【UE 引擎】

  CPU 线程                             GT  ── 决定画什么（场景状态）
   ├ 游戏/场景逻辑                      │        │ ENQUEUE / 同步 SceneProxy
   └ vkCmd* 录命令 ──────┐             RT  ── 录 FRHICommandList（平台无关）
        (VkCommandBuffer) │              │        │ 可多线程并行录多个
                          │             RHI ── 翻译 → vkCmd* / D3D12 CmdList
  vkQueueSubmit ──────────┼───▶         vkQueueSubmit ─────────┐
                          │                                    │
  GPU 执行 ◀──────────────┘             GPU 执行 ◀─────────────┘

  ※ 多帧在飞 / 并行录 / 有序提交 / Fence 同步 —— 两边完全一致
  ※ 差异：UE 多一个"GT 定内容"阶段 + RHI 那层"平台无关→原生"的翻译抽象
```

### 结论

- **RT ≈ "录 `VkCommandBuffer` 的 CPU"**：延迟录制、不立即执行；
- **`FRHICommandList` ≈ `VkCommandBuffer`**：命令缓冲区的载体；
- **RHI 线程 ≈ "调 `vkQueueSubmit` 的那个提交线程"**：翻译 + 提交给 GPU 队列；
- **GPU 就是 GPU**，两边一致；
- **多帧在飞（GT 领先 RT 一帧）、多线程并行录制、有序提交、Fence 同步**——这些设计两边一一对应。

UE 在这条流水线前面加了 **GT（专门决定画什么）**，在底下加了 **RHI（把平台无关命令翻译成具体 API 的抽象层）**：

> **Vulkan 提供的是"裸的 command buffer → GPU"；UE 的三线程是把"CPU 那一头"细化成"定内容(GT) → 录命令(RT) → 翻译提交(RHI)"三级流水线，再用 RHI 把这层流水线与具体图形 API 解耦。** 底层落到 Vulkan 后端时，RHI 线程做的就是手写 Vulkan 程序时主线程做的工作：`vkCmd*` 录好、`vkQueueSubmit` 提交。

### 各图形后端的对应实现

- **Vulkan 后端**：`FVulkanCmdBuffer`、`FVulkanQueue`、`VulkanQueue.cpp` 里的 `vkQueueSubmit`；
- **D3D12 后端**：`FD3D12CmdBuffer`、`FD3D12Queue`、`D3D12Queue.cpp` 里的 `ID3D12GraphicsCommandList::ExecuteCommandLists`；
- **Metal 后端**：`FMetalCmdBuffer`、`FMetalQueue`、`MetalQueue.cpp` 里的 `MTLCommandBuffer::commit`。

## Render Dependency Graph 是什么，UE 为什么需要它

UE 里 RDG 和 RHI 是两层不同的东西，一个管"这一帧怎么排"，一个管"排好了怎么发给具体 GPU"。借助 Vulkan 的背景来理解这两层会特别顺畅——它们正好对应现代显式 API 抛给应用的两大负担：**调度/同步** 和 **跨平台翻译**。

### 两个概念：RHI 与 RDG

**RHI = Render Hardware Interface（渲染硬件接口）**

UE 对 D3D11 / D3D12 / Vulkan / Metal / OpenGL 这些底层图形 API 的一层封装。上层渲染代码只调 RHI 的统一接口和资源类型（`FRHITexture`、`FRHIBuffer`、`FRHICommandList` 等），启动的时候引擎按平台实例化对应的 `FDynamicRHI` 子类，底层走 D3D12 还是 Vulkan 是运行期决定的。

**RDG = Render Dependency Graph（渲染依赖图）**

在 RHI **之上**再加一层。渲染代码不再一条条下发 RHI 命令，而是把一帧里所有的"Pass"（画阴影、算光照、后处理……）连同它们的输入/输出资源**先注册**到一张图里；等整帧登记完了，RDG 统一**编译 + 调度 + 执行**。

分层关系如下：

```
游戏逻辑 / 渲染特性（Lumen、Niagara、后处理…）
        ↓
      RDG          ← 管"Pass 之间谁先谁后、资源怎么复用、屏障怎么插"
        ↓
      RHI          ← 管"这些调用翻译成 D3D12 / Vulkan / Metal 的 API"
        ↓
  D3D12 / Vulkan / Metal / OpenGL 驱动
```

### RHI 的职责：抹平 API 差异

RHI 承担的工作比较偏"体力活"，但很关键：

- **统一资源类型**：`FRHITexture` / `FRHIBuffer` / `FRHIPipelineState` 等基类，各平台派生实现里塞的是各自的 native 资源（ID3D12Resource、VkImage 等）
- **统一命令录制**：`FRHICommandList` 提供 Draw / Dispatch / Copy / Barrier 等接口，背后翻译成对应 API 的调用
- **统一管线与描述符概念**：不同 API 对 PSO、Descriptor、Root Signature 的建模差异很大，RHI 收敛成一套
- **多线程录制**：部分图形 API（DX12、Vulkan、主机）支持并行录制时，RHI 线程会把渲染线程推来的中间指令转译到对应平台的 GPU 指令，支持并行的图形 API 可以并行转译

更直白地说：**没有 RHI，UE 就得为每个平台写一遍渲染器**。有了 RHI，一份 Deferred Shading 代码能同时跑 PC（D3D11/12/Vulkan）、主机、移动（Vulkan/Metal）、Mac（现在也能走 KosmicKrisp）。

### RDG 的职责：管理整帧依赖

这是现代 UE 渲染真正"重"的部分，也与手写 Vulkan 时的痛点最为贴合。RDG 的核心是**延迟执行**——调用 `AddPass` 的时候 Pass 不会立刻执行，只是把描述和 lambda 记下来；等整帧 Pass 全部登记完，RDG 才一次性做**编译**，然后**执行**。

它在这三个阶段里自动处理的事，正是手写 Vulkan 时最繁琐的几类工作：

| 痛点（手写 Vulkan 时需自行处理） | RDG 自动完成 |
|---|---|
| 两个 Pass 之间插 barrier / 布局转换 | **自动屏障**，按资源访问声明推导需要的 sync |
| 临时 RT 什么时候创建、什么时候销毁 | **按生命周期分配**，用完了自动回收 |
| 生命期不重叠的 RT 想复用同一块显存 | **内存别名（Memory Aliasing）**，自动重叠 |
| 想用 async compute 队列但同步很难写 | **异步计算自动调度 + 栅栏** |
| 一帧几十个 Pass 想多线程录 command buffer | **命令列表并行录制** |
| 某个 Pass 的输出其实没人读 | **Pass / 资源剔除**，直接不执行 |
| 忘了设某个资源状态，跑起来花屏 | **API 使用与依赖校验**，编辑器里就报 |

UE 官方文档把这几条直接列进特性清单，也明确要求"所有高级渲染代码都应该用 RDG 写"——延迟渲染器、移动渲染器和相关插件都已经迁移到 RDG。

### UE 为什么必须有 RDG

原因分为三层，越往上越本质。

**① 现代 API 把负担甩给了应用**

D3D11 / OpenGL 时代，驱动会替应用猜测资源什么时候该同步、内存什么时候能复用。D3D12 / Vulkan / Metal 2 直接把这套工作甩回应用层——**性能上限更高，但需要编写的代码量爆炸式增长**。UE 这种一帧几十上百个 Pass 的引擎，如果每个 Pass 都手写 barrier、手写 RT 生命周期，代码无法维护，也不可能拿到多线程录制的收益。

**② 只有引擎自己有"整帧视角"**

驱动只能看单个 draw call，看不到"这帧后面还有 30 个 Pass"。RDG 把整帧先收集完再编译，因而能做驱动根本做不了的优化：把生命期不交叠的 RT 叠到同一块显存、把不产生可见结果的 Pass 直接剔除、把 async compute 与图形队列的等待插到最省的位置。

**③ 跨平台 + 可调试**

RHI 抹平了 API 差异，RDG 再抹平"调度差异"——同一份 Pass 图，在 D3D12 走 D3D 的 barrier，在 Vulkan 走 `vkCmdPipelineBarrier2`，上层代码一行不动。再配合 **RDG Insights**（UE 的可视化工具）能在编辑器里直接看到整帧的 Pass 图、资源生命周期、内存占用峰值，性能调优时比抓帧直观得多。

### 与手写 Vulkan 的对应关系

手写 Vulkan 程序，相当于在做 RDG + RHI 合起来做的工作，只不过只针对一个 API、一个平台：

- 手写的 `VkImage` 创建 / 布局转换 / `vkCmdPipelineBarrier2` → RDG 的**自动屏障 + 生命周期管理**
- 手写的 swapchain 重建、descriptor set 更新、管线创建 → RHI 封装的那一层
- 开发者规划的"这帧先阴影再 GBuffer 再光照再后处理" → RDG 的**Pass 依赖图**

有了 Vulkan 基础再看 UE 渲染源码，会发现这些工作是可以被自动化的——**RDG 存在的意义，就是让渲染程序员不用每天手写那些 Vulkan 样板代码**。这也是像 Frostbite 的 FrameGraph、Unity 的 RenderGraph 这类方案的思路都和 RDG 非常接近的原因。

> **一个判断标准：如果渲染代码里出现了显式的"创建 RT / 插 barrier / 管生命周期"，那大概率可以直接改成 RDG Pass，交由依赖图管理。** UE 官方也是这么建议的。

## RDG 在 OpenGL 上是否没用，RHI 的 OpenGL 后端还有什么价值

需要分两层看：**RDG 在 OpenGL 上"能跑但收益缩水"，RHI 的 OpenGL 后端则一直很有用**。"RDG 在 OpenGL 上没用"这一说法只在很窄的一个意义上成立。

### RDG 在 OpenGL 上：结构还在，硬收益打折

RDG 最有价值的那几件事，本质上是**替应用补上现代 API 甩给应用的活**：自动 barrier、隐式布局转换、瞬态资源内存别名、async compute 调度、拆分屏障隐藏延迟。这些是 Vulkan / D3D12 / Metal 2 的核心痛点，也是 RDG 的主战场。

OpenGL 是**隐式状态机**——驱动替应用猜测什么时候该刷缓存、什么时候能复用内存、资源状态怎么过渡。RDG 各项能力在两类 API 上的表现对比如下：

| RDG 的能力 | 在 Vulkan / D3D12 上 | 在 OpenGL 上 |
|---|---|---|
| 自动屏障 / 布局转换 | 省掉大量手写 `vkCmdPipelineBarrier2` | **几乎没用**，GL 根本没有 barrier 概念 |
| 内存别名（Memory Aliasing） | 显式控制显存复用，收益大 | **收益很小**，GL 的显存由驱动管，应用管不着 |
| 异步计算调度 | 多队列同步是大麻烦，RDG 帮助很大 | **基本没用**，GL 只有一条隐式队列 |
| 拆分屏障隐藏延迟 | 靠 subresource 粒度 barrier 提升重叠 | **做不到**，GL 侧驱动自己决定 |
| Pass 依赖图 / 未用资源剔除 | 有用 | **有用**，这部分跟 API 无关 |
| 资源生命周期管理 / 校验 | 有用 | **有用**，编辑器里能早报错 |
| 命令列表并行录制 | 现代 API 可以 | **OpenGL 做不到**，只有一条隐式上下文，且 D3D11/GL 在 RHI 里走的是不支持真正并行录制路径，RDG 也就没法发挥 |

总结起来：**RDG 里"调度显式 GPU"的那部分在 OpenGL 上发挥不出作用，但"组织 Pass、剔除资源、做校验"的那部分照样生效**。Epic 官方文档也直接点破了这个前提——RDG 是**借 DirectX 12 这类现代 API 把低级 GPU 管理交给应用后才有意义**，OpenGL 那种即时模式本来就是旧世界。

准确的说法不是"RDG 在 GL 里没用"，而是：**同一套 RDG 在 GL 后端上，收益会比在 Vulkan / D3D12 上小很多**。UE 的渲染代码不会因为后端是 GL 就另写一套，RDG 仍照常执行——只是很多优化在 GL 上无处落地。

### RHI 的 OpenGL 后端一直很有用

这与 RDG 是两回事。RHI 的职责是"**抹平 API 差异**"，OpenGL 恰恰是最需要被抹平的那个：

- UE 要把一份渲染代码同时跑在 Windows / Linux / Android / Mac / WebGL 上，历史上 OpenGL 是**唯一跨平台选项**，尤其在 Mac、iOS、老 Linux、HTML5 上没替代品
- `FOpenGLDynamicRHI` 把 `RHICreateVertexBuffer` 翻译成 `glGenBuffers + glBufferData`，把 `RHIDrawIndexedPrimitive` 翻译成 `glDrawRangeElements`，还顺手处理 **GL 4.x / 3.x / ES2 / ES3 之间的分支**和扩展查询，一套代码复用到所有 GL 变种
- HLSL 走 HLSLCC 交叉编译到 GLSL，着色器也是一份源码全平台通用

因此 RHI 层里的 OpenGL 后端不是"没用"，而是**早期 UE 跨平台的地基**。手写 Vulkan 时那些 hand-rolled 的 buffer/image/pipeline 创建代码，在 UE 里就是被 `FRHIVertexBuffer` / `FRHITexture` / `FOpenGLDynamicRHI` 这些类统一接管的。

### 2026 年的现状：OpenGL 在 UE 里已退居"兼容兜底"

了解这一背景有助于判断投入方向：

- UE5 的**主路径是 D3D12（PC）+ Vulkan（Android / Linux）+ Metal（Apple）**，OpenGL 更多是编辑器和老设备的兼容路径
- UE 5.6 在 Android 上跑 ARCore 时，**已经强制要求 Vulkan**，勾掉"Support Vulkan"会直接报 `AR_ERROR_MISSING_GL_CONTEXT` 起不来，官方 release note 也把 GL 在 AR 路径上的地位写明
- 国产 GPU / 信创平台适配 UE5 的结论也是同一句：**Vulkan 是唯一现实的运行时主路径，OpenGL 只能做编辑器与兼容兜底，不能承载运行时主渲染**

因此，在学习 Vulkan 的过程中是否值得顺手研究 UE 的 OpenGL 后端，答案是**不值得**——那是一条正在收缩的兼容路径，阅读 D3D12 / Vulkan RHI 的源码回报高得多。

### 要点归纳

- **RDG 的价值 = 解决显式 API 的复杂度**。OpenGL 没有这种复杂度，因而 RDG 那部分最锋利的刀在 GL 上就钝了
- **理解 RDG 最好的方式不是看它在 GL 上做什么，而是看它在 Vulkan 上省了什么**——手写 barrier、手写 RT 生命周期、手写 swapchain 重建，每一处痛点都能在 RDG 里找到对应的"被自动化"
- **RHI 则是另一回事**：它是"一份渲染代码跑所有平台"的工程手段，跟 API 是显式还是隐式无关，OpenGL 是它最需要覆盖的对象之一，只是未来覆盖的重心会继续往 Vulkan / Metal 挪

> **"RDG 在 OpenGL 上没用"这句话只对了一半**——对的部分是那些显式的同步/别名优化在 OpenGL 上确实发挥不出作用；错的部分是 RDG 作为**整帧 Pass 组织与调度框架**这件事跟 API 无关，UE 照常使用，只是收益缩水。真正跟 OpenGL 告别的是 UE 自身，而不是 RDG。

## IMPLEMENT_UNIFORM_BUFFER_STRUCT、SHADER_PARAMETER 系列宏是做什么的，如何声明着色器参数与 Uniform Buffer

UE 这一族宏都在做同一件事——**用宏声明一份 C++ 结构体，让 UE 在编译期生成反射元数据，运行期自动完成"C++ 侧数据 ↔ HLSL 侧资源 ↔ RHI 绑定"**。用 Vulkan 类比，它们等价于"描述符布局 + 更新写 + pipeline barrier"的组合，只不过被宏和 RDG 隐藏掉了。

下面按用途分组说明，遇到陌生的宏可以按用途对号入座。

### 三个层次：Shader Parameter Struct、Uniform Buffer 与 RDG 扩展

UE 里"给 shader 传参数"其实是三层不同的东西，宏也分三族：

1. **Shader Parameter Struct**：一次 draw / dispatch 用到的参数集合（普通数值、纹理、采样器、UAV、uniform buffer 引用等）。可以是"全局"的，也可以是"每 pass 一份"的。
2. **Uniform Buffer**：对应 HLSL 的 `cbuffer` / Vulkan 的 uniform buffer，是"全局可见的一份常驻数据"，比如 `View`、`SceneTextures`。**它本身就是一种特殊的 shader parameter struct**，称为"全局着色器参数结构"。
3. **RDG 扩展**：让参数结构里的资源交给 Render Graph 跟踪生命周期和同步，宏名基本都是 `SHADER_PARAMETER_RDG_*`。

理清这个层次后，各宏就能对号入座。

### Shader Parameter Struct 的声明宏

用来把"这个 pass / shader 需要哪些参数"用 C++ 结构体写出来，同时生成反射信息给 RHI 用。

| 宏 | 作用 | 备注 |
|---|---|---|
| `BEGIN_SHADER_PARAMETER_STRUCT(Name, ApiMacro)` | 开始一个 shader 参数结构体 | 第二个参数一般填模块导出宏（如 `ENGINE_API`），没有就留空 |
| `END_SHADER_PARAMETER_STRUCT()` | 结束 | 必须成对 |
| `BEGIN_GLOBAL_SHADER_PARAMETER_STRUCT(...)` | 声明"全局"参数结构，即 uniform buffer 的头文件侧 | **等价于 `BEGIN_UNIFORM_BUFFER_STRUCT`**，是老名字，源码里就是 `#define` 到后者 |
| `END_GLOBAL_SHADER_PARAMETER_STRUCT()` | 配套结束 | 同上 |

> **记忆点：看到 `GLOBAL` 就想到"Uniform Buffer"，看到不带 `GLOBAL` 的 `SHADER_PARAMETER_STRUCT` 就想到"pass 参数集"**。

### 成员声明宏（写在 BEGIN / END 之间）

这是最常用的一族，`AddPass` 之前填写参数结构体所用的字段全靠它们声明。

**普通数值（会被 UE 打包进 cbuffer / uniform buffer）**

- `SHADER_PARAMETER(Type, Name)` — 单个变量，`float`、`FVector4`、`FMatrix` 等
- `SHADER_PARAMETER_EX(Type, Name, Precision)` — 带精度修饰
- `SHADER_PARAMETER_ARRAY(Type, Name, ArrayDecl)` — 定长数组，如 `[16]`
- `SHADER_PARAMETER_ARRAY_EX(...)`

**资源引用**

- `SHADER_PARAMETER_TEXTURE(ShaderType, Name)` — `Texture2D` / `Texture3D` 等只读纹理
- `SHADER_PARAMETER_TEXTURE_ARRAY(...)`
- `SHADER_PARAMETER_SAMPLER(ShaderType, Name)` — 采样器
- `SHADER_PARAMETER_SAMPLER_ARRAY(...)`
- `SHADER_PARAMETER_SRV(ShaderType, Name)` — `StructuredBuffer` / `ByteAddressBuffer` 等只读 buffer
- `SHADER_PARAMETER_UAV(ShaderType, Name)` — RW 纹理 / RW buffer

**结构体组合**

- `SHADER_PARAMETER_STRUCT(StructType, Name)` — 内嵌另一个 shader parameter struct
- `SHADER_PARAMETER_STRUCT_ARRAY(...)`
- `SHADER_PARAMETER_STRUCT_INCLUDE(StructType, Name)` — **把另一个参数结构整体"摊平"合进来**（常见如把 `FViewShaderParameters` 直接 include 进 pass 参数）

**引用 Uniform Buffer**

- `SHADER_PARAMETER_STRUCT_REF(StructType, Name)` — 引用一个**非 RDG 跟踪**的 uniform buffer（老的 RHI 资源）
- `SHADER_PARAMETER_RDG_UNIFORM_BUFFER(StructType, Name)` — 引用一个**由 RDG 跟踪**的 uniform buffer，用 `GraphBuilder.CreateUniformBuffer(...)` 创建

**RDG 版本（资源交给 Render Graph 管理）**

- `SHADER_PARAMETER_RDG_TEXTURE(...)`
- `SHADER_PARAMETER_RDG_TEXTURE_SRV(...)` / `SHADER_PARAMETER_RDG_TEXTURE_UAV(...)`
- `SHADER_PARAMETER_RDG_BUFFER_SRV(...)` / `SHADER_PARAMETER_RDG_BUFFER_UAV(...)`
- `SHADER_PARAMETER_RDG_UNIFORM_BUFFER(...)`（即"引用 Uniform Buffer"一组中的同一个宏）

区别：非 RDG 版本就是"持有一个已经存在的 `FRHITexture*`"，需要自己保证它的存活期足够长；**RDG 版本则由依赖图自动计算生命周期、插 barrier、做内存别名**，正是手写 Vulkan 时最繁琐的那部分工作。

**光栅 Pass 专用**

- `RENDER_TARGET_BINDING_SLOTS()` — 在参数结构里开一个 `RenderTargets[]` 槽，RDG 会自动 begin/end render pass

### Uniform Buffer 的实现与注册宏

头文件里 `BEGIN_UNIFORM_BUFFER_STRUCT` 只是声明，**必须**在某个 `.cpp` 里再实现一次，引擎启动时会把这些信息收集进全局链表，用于把 C++ 结构体和 HLSL 里的 `cbuffer` 名字对上。

| 宏 | 作用 |
|---|---|
| `IMPLEMENT_UNIFORM_BUFFER_STRUCT(Type, "HLSLName")` | 把一个 uniform buffer 结构注册到着色器系统，第二个参数是 HLSL 侧可见的名字 |
| `IMPLEMENT_GLOBAL_SHADER_PARAMETER_STRUCT(Type, "HLSLName")` | 老写法，等价于 `IMPLEMENT_UNIFORM_BUFFER_STRUCT` |
| `IMPLEMENT_STATIC_UNIFORM_BUFFER_SLOT(SlotName)` | 声明一个"静态绑定槽" |
| `IMPLEMENT_STATIC_UNIFORM_BUFFER_STRUCT(Type, "HLSLName", Slot)` | 把这个 uniform buffer 绑定到指定静态槽，绑定发生在**pass 频率**而不是 PSO 频率，多个 draw 共享，RDG 在执行每个 pass 前自动 `SetStaticUniformBuffers` |

> **注意：`#include` / 名字对不上是最常见的坑**——HLSL 侧要 `#include "/Engine/Generated/UniformBuffers/<Name>.ush"` 或 `Common.ush`，否则会报"未声明标识符"。

### 把 Shader 类和参数结构绑起来

写完参数结构，还需要告诉 `FShader` 子类它使用的是哪个参数结构：

- 在 `FShader` 派生类里 `using FParameters = MyShaderParameters;` 或 `typedef`
- `SHADER_USE_PARAMETER_STRUCT(FMyShader, FGlobalShader)` — 生成构造函数，把反射元数据挂到 shader type 上
- 提交时用 `SetShaderParameters(RHICmdList, Shader, Shader.GetShaderBindings(), Parameters)` 一次性把整包参数绑到 RHI command list

更换 PSO 会使所有 shader 绑定失效，因而 UE 的惯例是"**先 `SetPipelineState`，再 `SetShaderParameters`**"。

### 完整流程示例

以"一个 RDG pass + 一个自定义 uniform buffer"为例，宏的使用顺序通常是这样：

```cpp
// ===== MyPassParams.h =====
// 1) 定义 uniform buffer（全局参数结构）
BEGIN_UNIFORM_BUFFER_STRUCT(FMyPassUniformParameters, )
    SHADER_PARAMETER(FVector4f, MyColor)
    SHADER_PARAMETER_TEXTURE(Texture2D, MyGlobalTex)
END_UNIFORM_BUFFER_STRUCT()

// 2) 定义本 pass 的参数结构
BEGIN_SHADER_PARAMETER_STRUCT(FMyPassParameters, )
    SHADER_PARAMETER_STRUCT_INCLUDE(FViewShaderParameters, View)     // 摊开 View
    SHADER_PARAMETER_RDG_UNIFORM_BUFFER(FMyPassUniformParameters, Pass) // 引用 RDG 管理的 UB
    SHADER_PARAMETER_RDG_TEXTURE(Texture2D, InputTex)               // RDG 跟踪的输入
    SHADER_PARAMETER_RDG_TEXTURE_UAV(RWTexture2D, OutputTex)        // RDG 跟踪的输出
    RENDER_TARGET_BINDING_SLOTS()                                   // 若需要光栅 RT
END_SHADER_PARAMETER_STRUCT()

// ===== MyPassParams.cpp =====
IMPLEMENT_UNIFORM_BUFFER_STRUCT(FMyPassUniformParameters, "MyPass"); // 注册到 HLSL 侧叫 "MyPass"

// ===== MyPass.cpp =====
class FMyPS : public FGlobalShader
{
    DECLARE_GLOBAL_SHADER(FMyPS);
    using FParameters = FMyPassParameters;
    SHADER_USE_PARAMETER_STRUCT(FMyPS, FGlobalShader);
};
IMPLEMENT_GLOBAL_SHADER(FMyPS, "/Engine/Private/MyPass.usf", "MainPS", SF_Pixel);

// 在 AddPass 里：
auto* Params = GraphBuilder.AllocParameters<FMyPassParameters>();
Params->InputTex = ...;
Params->OutputTex = ...;
auto UB = GraphBuilder.CreateUniformBuffer(MyUniformParams);
Params->Pass = UB;
GraphBuilder.AddPass(
    RDG_EVENT_NAME("MyPass"),
    Params,
    ERDGPassFlags::Raster,
    FRHICommandList& RHICmdList {
        // 这里才能拿到真实的 RHI 资源
        FMyPS::FParameters ShaderParams;
        ShaderParams.InputTex = Params->InputTex->GetRHI();
        ...
        SetShaderParameters(RHICmdList, PS, PS.GetPixelShader(), ShaderParams);
        RHICmdList.DrawPrimitive(...);
    });
```

对照 Vulkan：**`BEGIN_SHADER_PARAMETER_STRUCT` 相当于一份"描述符布局声明 + 一个 uniform buffer 的 C++ 镜像"**，`SHADER_PARAMETER_RDG_*` 相当于"这张图的 barrier 不由自己管理，交给 RDG"，`IMPLEMENT_UNIFORM_BUFFER_STRUCT` 相当于"把这个结构体和 HLSL 里的 `cbuffer` 按名字绑起来"。

## 着色器参数相关宏的完整列表去哪里查

**UE 这一族宏没有一份"官方统一总表"**，因为它们分散在 `ShaderParameterStruct.h`、`UniformBuffer.h`、`RenderGraphResources.h` 等头文件里，且随版本增减。最靠谱的做法是直接在源码里查定义：

- `Engine/Source/Runtime/RHI/Public/ShaderParameterStruct.h` — **宏的中枢**，绝大多数 `SHADER_PARAMETER_*` 的 `#define` 都在这
- `Engine/Source/Runtime/RHI/Public/UniformBuffer.h` — `IMPLEMENT_UNIFORM_BUFFER_STRUCT` 系列
- `Engine/Source/Runtime/RenderCore/Public/RenderGraphResources.h` — `SHADER_PARAMETER_RDG_*` 系列
- `Engine/Source/Runtime/RHI/Public/RHIStaticStates.h`、`RHICommandList.h` — 静态槽绑定相关

用 IDE 跳到定义就能看到当前版本的**所有**宏的清单和互相 `#define` 的关系（比如 `BEGIN_GLOBAL_SHADER_PARAMETER_STRUCT` 到底 `#define` 成什么）。这是唯一能称得上"完整"的列表——**任何博客或文档都只是节选**，例如 UE 官方的 Render Dependency Graph 文档（https://dev.epicgames.com/documentation/unreal-engine/render-dependency-graph-in-unreal-engine）中也只是列出了其中一部分类似的宏。

> **建议的读法**：先从一个常用的 pass（比如 `PostProcessTonemap.cpp` 或 `DistortionPass.cpp`）跳进它使用的 `FParameters` 结构体，一路 `Ctrl+点击` 追进宏定义，比"背列表"效率高得多。可以看到 `SHADER_PARAMETER_RDG_TEXTURE` 最终落到 `LAYOUT_FIELD`、`FShaderParametersMetadata` 这些真正干活的底层结构上。

## UE 图形开发的整体方式是什么，宏和 C++ 是否会被编译成着色器

"用这些宏写 C++ 然后编译成着色器"的说法并不准确，它把两件事混在了一起——**C++ 宏和 HLSL/.usf 着色器是两条独立的线，只是通过"名字对得上"绑在一起**。真正被编译成 GPU 着色器的是 `.usf` / `.ush` 文件里的 HLSL 代码，不是 C++。`BEGIN_SHADER_PARAMETER_STRUCT` 这类宏只是给 C++ 侧生成一份"反射元数据 + 绑定描述"，让 UE 在运行期能把 C++ 结构体里的字段自动对应到 HLSL 里的同名变量。

UE 图形开发不是"只有宏 + C++"，而是**至少三条并行的线**，具体写什么取决于所在的是哪一层。

### 三条线：着色器侧、C++ 侧与调度侧

**① 着色器侧：.usf / .ush 文件里的 HLSL**

这是真正在 GPU 上跑的代码，文件后缀是 `.usf`（Unreal Shader File）和 `.ush`（Unreal Shader Header），不是 `.hlsl`。UE 对 HLSL 做了封装：

- **不写 `cbuffer`**，直接用全局 `float4 MyColor;`、`Texture2D MyInputTexture;` 这样的声明，UE 编译期会根据 C++ 侧参数结构生成对应布局
- **跨平台采样用 `Texture2DSample(Tex, TexSampler, UV)`** 之类的宏，而不是 `Tex.Sample(...)`，这样 HLSL → GLSL → Metal 交叉编译不会出问题
- **入口函数自己写**，如 `MainVS` / `MainPS` / `MainCS`，但在材质 shader 里入口是被 `MaterialTemplate.usf` 的占位符包起来的
- 编译由 UE 的 Shader Compiler 完成，产出 SPIR-V（Vulkan）/ DXIL（D3D12）/ Metal Shading Language 等目标平台代码

**② C++ 侧：参数结构 + Shader 类 + RDG Pass**

`BEGIN_SHADER_PARAMETER_STRUCT` 等宏就属于这一层。它们**不生成着色器代码**，只做三件事：

- 声明一份 C++ 结构体，字段名和类型要和 HLSL 里的变量**对得上**
- 生成反射元数据（`FShaderParametersMetadata`），记录每个成员的名字、HLSL 类型、字节偏移
- 运行期由 RDG / RHI 拿这份元数据，自动完成描述符绑定、barrier、生命周期管理

配套的还有：

- `FGlobalShader` 子类 + `IMPLEMENT_GLOBAL_SHADER(...)` 把"哪个 C++ 类对应哪个 .usf 文件、哪个入口函数、什么频率"注册进引擎
- `AddPass` lambda 里录制 RHI 命令——**这才是真正下发 draw / dispatch 的地方**
- `ShouldCompilePermutation` 决定这个 shader 在哪些平台 / 特性级别下要编译出哪些排列

**③ 调度侧：Renderer / RDG / RHI**

- **Renderer**（如 `FDeferredShadingSceneRenderer::Render`）决定一帧里 Pass 的顺序：PrePass → BasePass → Lighting → Translucency → PostProcess
- **RDG** 收集 Pass、编译依赖图、插 barrier、跑多线程录制
- **RHI** 把 `FRHICommandList` 的调用翻译成 D3D12 / Vulkan / Metal 的实际 API

这一层基本不用宏，是纯 C++ 逻辑。

### 不同角色各自在写什么

取决于角色和要做的东西，切入点完全不同。

**① 技术美术 / 材质效果路线**

**几乎不写 C++**，主战场是材质编辑器和材质函数：

- 材质编辑器里连节点，出材质实例
- **Custom 节点**：在材质图里插一段 HLSL 片段，UE 自动包成函数体，输入引脚就是函数参数
- **后处理材质 / 后处理体积**：把材质挂到后处理链上，做屏幕空间效果
- **材质函数（Material Function）**：把常用节点打包复用

这条路不需要引擎源码，Launcher 版就能做，也不涉及 RDG 和那些宏。**能做到大量视觉效果**，包括大部分后处理、程序化贴图、顶点动画等。

局限：拿不到 UAV、不能直接读写 RT、没法自定义 Pass、Custom 节点打断常量折叠优化。

**② 引擎 / 渲染程序路线**

需要源码版引擎，会同时接触三条线。典型工作流：

1. 写 `.usf`：真正的 HLSL 入口函数
2. 写 C++ 参数结构：`BEGIN_SHADER_PARAMETER_STRUCT` 把 HLSL 里用到的资源声明一遍
3. 写 `FGlobalShader` 子类 + `IMPLEMENT_GLOBAL_SHADER` 注册
4. 在 Renderer 里找一个合适的插入点，用 `GraphBuilder.AddPass` 把 pass 加进 RDG
5. 在 lambda 里 `SetShaderParameters` + `DrawPrimitive` / `Dispatch`

需要处理的额外功课：

- **Shader 虚拟路径映射**：插件模块要在 `StartupModule` 里 `AddShaderSourceDirectoryMapping`，把 `/MyGame` 这种逻辑路径映射到磁盘目录；晚了会撞上 "Shader type was loaded too late"
- **排列组合爆炸**：`ShouldCompilePermutation` 要精细控制，否则一个 `Common.ush` 的改动能触发上万 shader 变体重编
- **RenderDoc 抓帧**：几乎必备，`Edit > Plugins` 里启用内置插件就能截帧

**③ 底层 RHI / 平台路线**

改 `FOpenGLDynamicRHI` / `FD3D12DynamicRHI` / `FVulkanDynamicRHI`，处理具体 API 的翻译、扩展查询、平台 bug。这一层跟宏关系不大，是纯 C++ 对图形 API 的封装。2026 年这一层的主要工作在 Vulkan / Metal / D3D12 上，OpenGL 已经退到兼容兜底。

### 与手写 Vulkan 的层级对照

把 UE 图形开发想成"**编辑器是材质，运行时是 RDG，GPU 是 .usf**"：

| 层 | 写的内容 | 对应手写 Vulkan 时写的内容 |
|---|---|---|
| 材质 / Custom 节点 | 节点图 + HLSL 片段 | ——（这套 Vulkan 里没有对应物，是引擎级的便利层） |
| .usf / .ush | HLSL 着色器源码 | GLSL → SPIR-V 的 shader 源文件 |
| Shader Parameter Struct | C++ 结构体 + UE 的宏 | 手写 descriptor set layout + uniform buffer C++ 镜像 |
| RDG Pass | `AddPass` lambda | 手写 command buffer 录制 |
| RDG 自动管理 barrier / 生命周期 | 无感 | 手写 `vkCmdPipelineBarrier2` + 内存分配 |
| RHI | `FRHICommandList` 调用 | 直接调 Vulkan API |

手写 Vulkan 时最头疼的"每帧要管 barrier、要管 RT 生命周期、要管 descriptor 更新"，在 UE 引擎程序路线上就是被**宏 + RDG 一起接管**的——宏负责"描述我需要什么"，RDG 负责"怎么把这些需求排好并执行"。

### 结论

**不是**——宏和 C++ 并不会被编译成着色器。准确的说法是：

- **着色器**是 HLSL 代码，写在 `.usf` / `.ush` 里，由 UE 的 Shader Compiler 编译
- **那些宏**写的是 C++ 侧的"参数描述 + 反射元数据"，用来把 C++ 结构体和 HLSL 变量在运行期绑起来
- **两者是靠命名对齐的**（C++ 里的 `SHADER_PARAMETER(FVector4, MyColor)` 对应 HLSL 里的 `float4 MyColor;`），不是靠"C++ 编译成着色器"

是否需要走"宏 + C++"这条路，取决于要做的东西：

- 只想做视觉/材质效果 → 材质编辑器 + Custom 节点就够了，宏基本不用碰
- 想写后处理 / Compute / 自定义 Pass → 才需要碰 Global Shader + 这些宏 + RDG
- 想改引擎渲染管线本身 → 才需要往 Renderer / RHI 更深的地方走

> **从 Vulkan 切换到 UE 的一个心智转换：不要把 UE 的这一套当成"更方便的 Vulkan"**。它是"**引擎已经替开发者把显式 API 的复杂度吃掉了，只需要在合适的层描述意图**"。宏是描述意图的工具之一，不是着色器本身。

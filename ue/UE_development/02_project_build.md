# 工程结构与构建体系

## UE 应用、UE 客户端与游戏客户端分别指什么

这三个词不属于同一维度，混在一起容易混淆。按 UE 官方的术语体系拆开来看：一个是工程/产物形态，一个是运行角色，一个是游戏语境下的运行角色。

### UBT 的五种 Target 类型

UE 的编译系统（UnrealBuildTool）本身定义了 5 种目标类型：

| Target 类型 | 官方定义 | 产物 |
|---|---|---|
| **Game** | 需要烘焙数据才能运行的 standalone 游戏 | `MyProject.exe` |
| **Client** | 与 Game 相同，但**不含服务器代码**，用于联网游戏 | `MyProjectClient.exe` |
| **Server** | 与 Game 相同，但**不含客户端代码**，专用服务器 | `MyProjectServer.exe` |
| **Editor** | 扩展虚幻编辑器的目标 | `UE4Editor-MyProject.dll` |
| **Program** | 基于 UE 打造的 standalone 工具程序 | 工具 exe |

在 VS 的配置下拉列表中可以直接看到这套类型：`Development Editor` / `Development Client` / `Development Server` / `Shipping` / `Shipping Client` / `Shipping Server`。

游戏客户端就是这里的 Client 或 Game Target 打包出来的产物：一个能独立运行的 exe，由玩家/用户直接运行。

### 三个术语分别对应的含义

#### 游戏客户端（Game Client）

游戏语境下的说法，指玩家电脑上运行的那份 exe，对应 UBT 的 `Game` 或 `Client` Target 打包产物。特点：
- 本地渲染、本地运行 Gameplay 逻辑
- 单机游戏就是 Game Target；联网游戏里叫 Client Target（把服务器逻辑剥掉了，防止作弊/减小体积）
- 双击就能玩，不需要 Unreal Editor

#### UE 应用（Unreal Engine Application）

更宽泛的说法，官方像素流文档里即使用这一称呼，指"任何一个打包后能独立运行的 UE 程序"，不限于游戏：
- 游戏 exe 是 UE 应用
- 数字孪生可视化 exe 是 UE 应用
- 模拟器渲染节点 exe 也是 UE 应用

关键词是"运行在用户可能永远看不到的机器上"：它可以在玩家电脑上，也可以在云服务器、渲染农场节点上。

> 游戏客户端 ⊂ UE 应用：所有游戏客户端都是 UE 应用，但不是所有 UE 应用都是游戏客户端。

#### UE 客户端的两种用法

这个词在业界有两种用法，需要看上下文。

**用法 A：等同"游戏客户端"。** UE 客户端指 Client Target 打包出来的那份程序，与"游戏客户端"是同一个东西，只是叫法不同。

**用法 B：像素流/云渲染语境下的"浏览器端"。** 在 Pixel Streaming 架构里，"客户端"指接收视频流的一端——浏览器、移动端 WebView。此时真正的 UE 应用运行在远端服务器上，浏览器只负责显示 H.264/H.265 视频，并回传键鼠事件。

```
┌────────────────────┐  WebRTC   ┌──────────────────┐
│  UE 应用（服务器）   │ ◄──────► │ 浏览器"客户端"     │
│  PixelStreaming插件 │  视频流   │ 只收画面+发输入    │
└────────────────────┘           └──────────────────┘
```

### 容易混淆的两个相关概念

**Standalone Game**：编辑器"运行"按钮的一个模式——不进入 PIE（Play In Editor），而是像打包后一样启动一个独立进程运行当前关卡。它不是一种产物类型，而是一种启动方式。

**.uproject**：工程源文件，不是应用。双击它打开的是 Unreal Editor；打包后才变成 exe。

## UE 编译与工程体系由哪些概念与工具链组成

本节按总览、工程目录、UBT、Target.cs、Build.cs、UHT、Module 与 Plugin、UAT 与打包流水线、工具清单、完整闭环、常见报错和术语表的顺序，说明 UE 编译体系涉及的完整概念与工具链。

### 总览：一个 UE 工程从源码到 exe 经过哪些层次

```
┌──────────────────────── 配置层 ────────────────────────┐
│ .uproject          工程描述：模块、插件、引擎版本        │
│ .Target.cs         产物规则：编 Editor 还是 Game        │
│ .Build.cs          模块规则：依赖哪些模块/库、怎么编     │
│ Config/*.ini       运行/打包配置：默认地图、Cook 目录…   │
└───────────────────────────────────────────────────────┘
                          │
┌──────────────────────── 构建工具层 ─────────────────────┐
│ UBT (UnrealBuildTool)   总调度：解析规则 → 生成编译图     │
│ UHT (UnrealHeaderTool)  反射代码生成：.generated.h/.gen.cpp│
│ UAT (UnrealAutomationTool) 高层自动化：BuildCookRun 等     │
│ MSVC / MSBuild / cl.exe / link.exe   真正编译链接         │
│ UnrealPak / IoStore     打包资源容器 .pak/.utoc/.ucas     │
│ ShaderCompileWorker / DDC / Cook   烘焙材质、编译 Shader   │
└───────────────────────────────────────────────────────┘
                          │
┌──────────────────────────── 产物层 ───────────────────────────┐
│ Binaries/Win64/UnrealEditor-TP_ThirdPerson.dll (Editor 目标) │
│ Binaries/Win64/ThirdPersonDemo.exe            (Game/Shipping) │
│ Intermediate/   UHT 生成物、.obj、.gen.cpp、Unity 文件       │
│ Saved/Cooked/   Cook 之后的资源，打包输入                    │
└───────────────────────────────────────────────────────────────┘
```

各层分工：`.uproject` 指路，`Target.cs` 定产物，`Build.cs` 定模块，UBT 负责执行，UHT 补反射，UAT 负责打包流水线。

图中产物名取自下文使用的示例工程 `ThirdPersonDemo`：它的工程名是 `ThirdPersonDemo`（Target 文件名必须与工程名对应），而模块名保留了模板的 `TP_ThirdPerson`，这样模板自带的蓝图和地图可以继续引用 C++ 类，不需要修改资产。

### 工程文件与目录体系

#### 源码与配置目录（进版本库，跟人走）

下文的示例均取自 UE 5.0「Third Person（C++）」模板生成的示例工程 `ThirdPersonDemo`。

| 目录/文件 | 作用 | 示例工程实例 |
|---|---|---|
| `*.uproject` | 工程根描述：引擎版本、模块列表及类型、启用插件 | [ThirdPersonDemo.uproject](demo/ThirdPersonDemo/ThirdPersonDemo.uproject) |
| `Source/` | C++ 源码，每个子目录 = 一个模块（目录名必须等于模块名） | `Source/TP_ThirdPerson` |
| `Source/*.Target.cs` | 目标规则，放在 `Source/` 根下 | [ThirdPersonDemo.Target.cs](demo/ThirdPersonDemo/Source/ThirdPersonDemo.Target.cs)、[ThirdPersonDemoEditor.Target.cs](demo/ThirdPersonDemo/Source/ThirdPersonDemoEditor.Target.cs) |
| `Source/<模块>/*.Build.cs` | 模块规则 | [TP_ThirdPerson.Build.cs](demo/ThirdPersonDemo/Source/TP_ThirdPerson/TP_ThirdPerson.Build.cs) |
| `Config/` | 项目 ini 配置，默认 `DefaultEngine.ini`、`DefaultGame.ini`、`DefaultInput.ini` 等 | 见下文「Config/*.ini 配置体系」 |
| `Content/` | 资产（uasset、蓝图、地图） | `Content/ThirdPerson/Blueprints/BP_ThirdPersonCharacter.uasset`、`Content/ThirdPerson/Maps/ThirdPersonMap.umap` |
| `Plugins/` | 项目内嵌插件（可为引擎插件或第三方插件） | 无；示例工程启用的 `ModelingToolsEditorMode` 是引擎自带插件，直接在 `.uproject` 里声明 |
| `Shaders/` | 项目自定义全局 shader（如有） | 无 |

#### 生成目录（可删除可重建，通常 `.gitignore`）

| 目录/文件 | 生成者 | 内容 |
|---|---|---|
| `Binaries/` | UBT/链接器 | 最终 dll/exe、PDB |
| `Intermediate/` | UBT/UHT/MSVC | UHT 生成的 `.generated.h/.gen.cpp`、Makefile 元数据、`.obj`、PCH、Unity `.cpp`、Rules 程序集 |
| `Saved/` | 编辑器/打包 | 日志、截图/Cook 结果 `Saved/Cooked`、Staged 输出、用户 ini |
| `DerivedDataCache/`（或全局 DDC） | 引擎 | 着色器/派生数据缓存，加速二次编译 |
| `*.sln`、`.vs/` | UBT 生成工程 / VS | VS 解决方案与 IntelliSense 缓存 |

通常项目的 `.gitignore` 会忽略 `.vs`、`Saved`、`Intermediate`、`*.sln`，只把源码/配置/Content 入库。

#### Module / Target / Rules 文件的命名约束

UBT 靠**命名约定**查找规则，不符合就报错：

- `Source/TP_ThirdPerson/TP_ThirdPerson.Build.cs` → `public class TP_ThirdPerson : ModuleRules`（类名必须等于模块名）
- `Source/ThirdPersonDemo.Target.cs` → `public class ThirdPersonDemoTarget : TargetRules`（文件名 = 类名去 `Target`）
- 模块目录下的 `.cpp` 需 `#include "Modules/ModuleManager.h"` 并写 `IMPLEMENT_MODULE(...)`；主游戏模块用 `IMPLEMENT_PRIMARY_GAME_MODULE`：
  - [TP_ThirdPerson.cpp](demo/ThirdPersonDemo/Source/TP_ThirdPerson/TP_ThirdPerson.cpp#L4-L6)：`IMPLEMENT_PRIMARY_GAME_MODULE( FDefaultGameModuleImpl, TP_ThirdPerson, "TP_ThirdPerson" );`
  - 其他非主游戏模块用 `IMPLEMENT_MODULE(FDefaultGameModuleImpl, Xxx, "Xxx")`，并可在自定义的模块类里重写 `StartupModule`/`ShutdownModule` 注册控制台命令等；示例工程只有一个模块，不涉及这种写法

#### Config/*.ini 配置体系

UE 配置是**分层覆盖**的，同名配置越靠后优先级越高（引擎 → 项目 → 平台 → 用户 → 命令行 `-ini:`）：

```
Engine/Config/Base*.ini            引擎出厂默认
Engine/Config/Default*.ini         引擎默认
<Project>/Config/Default*.ini      项目默认 ← 版本库里的项目配置
<Project>/Saved/Config/Windows*/   本机覆盖/编辑器改出来的用户配置
命令行 -ini:Engine:[/Section]:Key=Value
```

分类对应：`Engine.ini`（引擎/渲染/地图）、`Game.ini`（打包、游戏规则）、`Input.ini`、`Editor.ini`、`EditorPerProjectUserSettings.ini`（本地用户）、`Cooker.ini` 等。

示例工程中的三个实例：

[DefaultEngine.ini](demo/ThirdPersonDemo/Config/DefaultEngine.ini#L1-L4) 中的配置：

```ini
[/Script/EngineSettings.GameMapsSettings]
GameDefaultMap=/Game/ThirdPerson/Maps/ThirdPersonMap.ThirdPersonMap
EditorStartupMap=/Game/ThirdPerson/Maps/ThirdPersonMap.ThirdPersonMap
GlobalDefaultGameMode="/Script/TP_ThirdPerson.TP_ThirdPersonGameMode"
```

`GlobalDefaultGameMode` 的格式是 `/Script/<模块名>.<类名>`，指向 C++ 反射类；这里的 `/Script/TP_ThirdPerson.TP_ThirdPersonGameMode` 就是 UHT 注册后的反射路径。

[DefaultGame.ini](demo/ThirdPersonDemo/Config/DefaultGame.ini) 中的配置：

```ini
[/Script/EngineSettings.GeneralProjectSettings]
ProjectID=(A=118,C=0,D=0)
ProjectName=ThirdPersonDemo
ProjectVersion=0.1
```

示例工程的 `DefaultGame.ini` 只声明了工程名，没有打包相关的配置。如果需要强制 Cook 某张未被引用的地图，或者把 Content 下的非资产文件原样随包分发，需要在 `DefaultGame.ini` 的打包设置里显式配置 `MapsToCook`、`DirectoriesToAlwaysCook`、`DirectoriesToAlwaysStageAsNonUFS` 等项。这类配置只在 **Cook/打包**阶段生效，是打包配置而不是编译配置：没有被关卡硬引用的资产默认不会进入 Cook 结果，要用 AlwaysCook 显式列出；不能进入 uasset 的原始文件，要用 NonUFS 原样拷贝。

[DefaultInput.ini](demo/ThirdPersonDemo/Config/DefaultInput.ini#L28-L39) 用 `+ActionMappings` 与 `+AxisMappings` 声明了 `Jump`、`Move Forward / Backward`、`Move Right / Left` 等动作与轴映射，它们与 [TP_ThirdPersonCharacter.cpp](demo/ThirdPersonDemo/Source/TP_ThirdPerson/TP_ThirdPersonCharacter.cpp#L57-L78) 中 `SetupPlayerInputComponent` 里的 `BindAction`/`BindAxis` 按名字一一对应。

### UBT（UnrealBuildTool）

#### 定位与本质

- UE 的官方构建系统，**C# 程序**，引擎里位于 `Engine/Binaries/DotNET/UnrealBuildTool/`，源码版在 `Engine/Source/Programs/UnrealBuildTool/`。
- 它把 `.uproject` + `*.Target.cs` + `*.Build.cs` 这套 C# DSL 当成"构建脚本"，生成编译/链接任务图，再调用平台工具链（Windows 下 MSVC）。
- IDE 只是壳：VS/Rider 点 Build 实际是 MSBuild 调 UBT；编辑器里的 Compile 按钮/热编译也走 UBT 或其 Live Coding 变体。

#### 一次构建中 UBT 执行的步骤

1. **收集信息**：读 `.uproject` 的 `EngineAssociation`、`Modules`、`Plugins`；读所有 `Source/**/*.Target.cs` 与 `Source/**/*.Build.cs`。
2. **编译规则程序集**：Target.cs/Build.cs 本身是 C#，UBT 先编译它们（产物在 `Intermediate/Build/BuildRules/` 一类目录），再反射出规则对象。
3. **解析 Target**：根据命令行 `Build <TargetName> <Platform> <Configuration>` 找到对应 TargetRules，确定 TargetType、Configuration、平台、模块集合。
4. **解析模块图**：为每个启用模块读 ModuleRules，合并 `PublicDependency` / `PrivateDependency`，算出包含路径、宏定义、链接库、依赖顺序。检测循环依赖/缺失模块。
5. **跑 UHT**：对每个模块收集需要反射的头文件，调用 UnrealHeaderTool 生成 `.generated.h` 和 `.gen.cpp`。
6. **生成 Makefile / 构建图**：在 `Intermediate/Build/Win64/<TargetType>/<Configuration>/<Module>/` 下生成 UBT 自己的 makefile 元数据，并把编译任务拆成 action graph：
   - 每个 `.cpp` 编译成 `.obj`
   - UHT 的 `.gen.cpp` 也作为源文件编译
   - Unity build 合并文件、PCH 预编译头
   - 依赖关系决定编译顺序
7. **执行编译**：调 MSVC（`cl.exe`、`link.exe`、`lib.exe`、`rc.exe`），支持多进程并行。
8. **链接/输出**：Editor 目标链接成模块 DLL；Game 目标链接成 exe（静态/整体链接）。
9. **缓存与增量**：根据时间戳/依赖/宏哈希决定重编范围；支持 `-Rebuild`、`-Clean` 等。

#### 常用命令行

命令里的 `Engine\Build\BatchFiles\...` 相对于引擎根目录，`demo\ThirdPersonDemo\...` 相对于本文档所在目录；实际执行时请换成对应的完整路径。

```bat
:: 1) 生成 VS 工程（等价于右键 .uproject → Generate Visual Studio project files）
Engine\Build\BatchFiles\GenerateProjectFiles.bat -project="demo\ThirdPersonDemo\ThirdPersonDemo.uproject" -game -rocket -progress

:: 2) 直接编某个 Target + 配置（不经过 VS）
Engine\Build\BatchFiles\Build.bat ThirdPersonDemoEditor Win64 Development -Project="demo\ThirdPersonDemo\ThirdPersonDemo.uproject" -WaitMutex

:: 3) 编译 Game 目标 Shipping
Engine\Build\BatchFiles\Build.bat ThirdPersonDemo Win64 Shipping -Project="demo\ThirdPersonDemo\ThirdPersonDemo.uproject" -WaitMutex
```

目标名就是 `.Target.cs` 去掉 `Target` 后缀：示例工程是 `ThirdPersonDemo` 与 `ThirdPersonDemoEditor`。

#### 关键构建机制

| 机制 | 说明 |
|---|---|
| **Module 依赖 / API 宏** | UHT 为每个模块生成 `<模块名大写>_API` 导出宏（示例工程的 `TP_ThirdPerson` 模块对应 `TP_THIRDPERSON_API`），带这个宏的类/函数才能跨 DLL 模块引用。示例工程的两个类只在模块内部使用，声明时没有加 API 宏；其中 [TP_ThirdPersonGameMode.h](demo/ThirdPersonDemo/Source/TP_ThirdPerson/TP_ThirdPersonGameMode.h#L9-L10) 用 `UCLASS(minimalapi)` 只导出类信息，供蓝图和配置按名字找到这个类。Editor 目标里模块是 dll，跨模块调用要导出；Game 整体链接也保持一致写法。 |
| **Unity Build（合并编译）** | UBT 默认把多个 `.cpp` 拼成 `Module.Module.N.cpp` 一起编，加快编译；副作用是文件内匿名命名空间/同名 `static` 可能冲突，可用 `bUseUnityBuild = false` 或 `-DisableUnity` 排查。 |
| **PCH（预编译头）** | 预编译 `CoreMinimal.h`、`Engine.h` 等大头的编译结果，避免每个 cpp 重复解析。[TP_ThirdPerson.Build.cs](demo/ThirdPersonDemo/Source/TP_ThirdPerson/TP_ThirdPerson.Build.cs#L9) 里的 `PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs` 表示使用 UBT 提供的共享 PCH（`SharedPCH.Engine.h` 等），头文件必须显式 include 自己用的（IWYU 风格）。 |
| **IWYU / IncludeOrderVersion** | Include What You Use：不依赖隐式传递包含。UE5 在 Target.cs 里用 `IncludeOrderVersion = EngineIncludeOrderVersion.Unreal5_x` 指定旧项目兼容顺序。 |
| **Modular vs Monolithic** | Editor 目标通常是模块化（每个模块一个 DLL，便于局部重编）；打包的 Game/Shipping 是单可执行文件整体链接（速度快、发一种包）。 |
| **Target 级 vs Module 级开关** | `bUseUnityBuild`、`bUsePCHFiles` 等既可在 Target.cs 全局设，也可在 Build.cs 按模块覆盖。 |
| **Rules 程序集** | 因为 Target.cs/Build.cs 是编译执行的 C#，改完规则文件后 UBT 会先重编规则程序集，这也是为什么改了 Build.cs 一定会触发重新解析。 |

#### UBT 输入输出路径规律

| 内容 | 路径模式 |
|---|---|
| UHT 生成头 | `Intermediate/Build/Win64/UnrealEditor/Inc/TP_ThirdPerson/UHT/*.generated.h`（如 `TP_ThirdPersonGameMode.generated.h`；Game 目标则是 `UnrealGame` 等对应目录） |
| UHT 生成源 | `Intermediate/Build/Win64/UnrealEditor/Inc/TP_ThirdPerson/UHT/*.gen.cpp` |
| 模块中间文件/Unity/PCH | `Intermediate/Build/Win64/UnrealEditor/Development/TP_ThirdPerson/` |
| Editor 模块产物 | `Binaries/Win64/UnrealEditor-TP_ThirdPerson.dll`（带 PDB） |
| Game 产物 | `Binaries/Win64/ThirdPersonDemo.exe`（打包后位于 Staged 目录） |

### Target.cs：产物规则

#### TargetRules 常用字段

```csharp
public class ThirdPersonDemoEditorTarget : TargetRules
{
    public ThirdPersonDemoEditorTarget(TargetInfo Target) : base(Target)
    {
        Type = TargetType.Editor;                     // 产物类型（最重要）
        DefaultBuildSettings = BuildSettingsVersion.Latest; // 一组构建默认开关的预设版本
        ExtraModuleNames.Add("TP_ThirdPerson");      // 编入本 Target 的模块
        // 其他常用：
        // IncludeOrderVersion = EngineIncludeOrderVersion.Unreal5_3; // 头文件包含顺序兼容
        // bUseLoggingInShipping = true;              // Shipping 下是否保留日志
        // bUseChecksInShipping = true;               // Shipping 下是否保留 check()
        // bUseUnityBuild = false;                    // 关闭合并编译
        // BuildEnvironment = TargetBuildEnvironment.Unique; // 使用自己的环境/定义
    }
}
```

上面的代码取自 [ThirdPersonDemoEditor.Target.cs](demo/ThirdPersonDemo/Source/ThirdPersonDemoEditor.Target.cs#L6-L13)，只省略了文件开头的 `using` 行；Game 目标 [ThirdPersonDemo.Target.cs](demo/ThirdPersonDemo/Source/ThirdPersonDemo.Target.cs#L6-L13) 与它只差一行：`Type = TargetType.Game;`。

| 字段 | 作用 |
|---|---|
| `Type` | `TargetType.Game / Editor / Client / Server / Program` |
| `DefaultBuildSettings` | 选择一套 UBT 默认构建规则预设（版本升级时避免逐项配）；V1 旧、V2+ 新默认（如关闭旧公共包含路径等），示例工程写的是 `BuildSettingsVersion.Latest` |
| `ExtraModuleNames` | 把模块加入该 Target；不写则只含 `.uproject` 自动推断的模块（Editor 目标默认会带上 Runtime + Editor 模块，显式写出更清楚） |
| `IncludeOrderVersion` | 头文件包含顺序/旧式传递包含的兼容档位 |
| `bUseLoggingInShipping` / `bUseChecksInShipping` | 控制 Shipping 下日志/断言是否编进去 |
| `bUseUnityBuild` / `bForceUnityBuild` | 控制 unity build |
| `bOverrideBuildEnvironment` + `BuildEnvironment` | 自定义 Target 构建环境，少用 |
| `GlobalDefinitions` | 给整个 Target 加宏定义（也可用 Build.cs 的 `PublicDefinitions`） |

#### TargetType 的五种类型

`TargetType` 的五个取值与「UBT 的五种 Target 类型」一节中的表格一一对应，各取值的用途及示例工程对应文件如下：

| `TargetType` | 用途 | 说明 |
|---|---|---|
| `Game` | 单机/普通发布 | 独立可执行 exe；示例工程对应 [ThirdPersonDemo.Target.cs](demo/ThirdPersonDemo/Source/ThirdPersonDemo.Target.cs) |
| `Client` | 联网游戏客户端 | 独立 exe，不含服务器代码 |
| `Server` | 专用服务器 | 独立 exe，不含客户端渲染/UI |
| `Editor` | 日常开发、编辑器工具 | 编辑器模块 DLL，被 UnrealEditor 加载；示例工程对应 [ThirdPersonDemoEditor.Target.cs](demo/ThirdPersonDemo/Source/ThirdPersonDemoEditor.Target.cs) |
| `Program` | 基于 UE 基础库的工具（如引擎自带的 UnrealHeaderTool、UnrealPak） | 独立工具 exe；需源码版引擎更合适|

另：`TargetType.Program` 不是游戏/应用；`TargetType.Unified` 等扩展不常见。

#### Configuration（构建配置）与宏

UBT 的配置维度（VS 下拉里的前半段）：

| 配置 | 优化 | 调试符号/PDB | `check()`/日志 | 适用 |
|---|---|---|---|---|
| `Debug` | 引擎和游戏都不优化 | 有 | 全开 | 最慢，深度调试 |
| `DebugGame` | 引擎优化、**游戏模块不优化** | 有 | 全开 | 调自家 C++ 逻辑（引擎太重不重编） |
| `Development` | 有优化，保留符号和检查 | 有 | 有 | 日常开发、Editor 默认 |
| `Shipping` | 全优化，剥离编辑器代码 | 默认基本不带/精简 | `WITH_EDITOR=0`，默认关闭日志与 `DO_CHECK` | 发布 |
| `Test` | 介于 Development 与 Shipping | 部分 | 部分 | 引擎自动化测试/特定中间态 |

对应宏（条件编译）：

| 宏 | 何时为真 |
|---|---|
| `UE_BUILD_DEBUG` / `UE_BUILD_DEBUGGAME` / `UE_BUILD_DEVELOPMENT` / `UE_BUILD_SHIPPING` / `UE_BUILD_TEST` | 对应 Configuration |
| `UE_EDITOR` / `WITH_EDITOR` | Editor 目标或编辑器构建；Shipping Game 里为 0 |
| `UE_GAME` | Game/Client/Server 目标 |
| `WITH_EDITORONLY_DATA` | Editor 相关数据保留开关 |
| `DO_CHECK` / `DO_GUARD_SLOW` | 断言与慢速检查开关 |
| `PLATFORM_WINDOWS` | 平台 |
| `<模块名大写>_API`（如 `TP_THIRDPERSON_API`） | 模块的导出宏（UHT 生成） |

Shipping 下 `UnrealEd`/`LevelEditor`/`AssetTools` 这类编辑器模块根本不存在，因此依赖它们的模块只能编入 Editor Target。示例工程只有一个 Runtime 模块，不依赖任何编辑器模块；如果以后新增编辑器工具代码，就必须把它放进独立的 Editor 模块。这也是编辑器工具代码与运行时逻辑**必须拆模块**的编译层原因，而不仅是"习惯问题"。

#### VS 下拉框与解决方案的对应关系

以示例工程生成的 `.sln` 为例：

- **Platform**：`Win64`
- **Solution Configuration**（VS 顶栏"解决方案配置"下拉）是"配置 + Target"的组合：
  - `Development Editor` → `ThirdPersonDemoEditorTarget`，Configuration=Development → 编出 `UnrealEditor-TP_ThirdPerson.dll`
  - `DebugGame Editor` → `ThirdPersonDemoEditorTarget`，Configuration=DebugGame
  - `Debug Editor` → `ThirdPersonDemoEditorTarget`，Configuration=Debug
  - `Development`（或 `Development ThirdPersonDemo`）→ `ThirdPersonDemoTarget`，Configuration=Development → Game exe
  - `DebugGame` → `ThirdPersonDemoTarget`，Configuration=DebugGame
  - `Debug` → `ThirdPersonDemoTarget`，Configuration=Debug
  - `Shipping` → `ThirdPersonDemoTarget`，Configuration=Shipping
  - 若项目定义了 Client/Server Target，还会出现 `Development Client`、`Shipping Client`、`Development Server`、`Shipping Server` 等；程序 Target 出现 `Development Program` 等；示例工程没有
- 只有定义了对应 Target 且引擎安装齐全的配置才可用（Launcher 安装版与源码版可选配置可能不同，Debug/DebugGame 可能受限）。
- 解决方案里除了 `Games/ThirdPersonDemo`（项目），还包含 `Engine` 下大量引擎项目（只为 IDE 跳转/IntelliSense/符号浏览，不会全编）、`Programs/UnrealHeaderTool`、`Rules` 等文件夹。
- VS 里的"启动项目"通常设为 `ThirdPersonDemo`（Editor 目标，启动 `UnrealEditor.exe ...uproject`），而不是双击 exe。

#### 编译完成后如何运行与调试

| 方式 | 说明 |
|---|---|
| Unreal Editor + `Development Editor` | 正常打开 `.uproject`，编辑器加载 `UnrealEditor-TP_ThirdPerson.dll`；PIE/Standalone/`-game` 运行 |
| `-game` 参数 | `UnrealEditor.exe Project.uproject -game` 用编辑器 exe 当运行时跑游戏，不打开编辑器界面，也不需要 Cook |
| `-debug` 参数 | 给 DebugGame/Debug 构建的编辑器/游戏加 `-debug`（见 01_dev_workflow.md） |
| VS 附加进程 | 附加到 `UnrealEditor.exe`（Development Editor 编出来的 PDB 在 `Binaries/Win64`）或 `ThirdPersonDemo.exe` |
| Standalone Game | 编辑器运行按钮的一个模式，起独立进程，不是产物类型 |
| Live Coding | 编辑器开着，改 `.cpp` 函数体后 `Ctrl+F11`/`Ctrl+Alt+F11`（版本不同快捷键有差异，文档写法 `Ctrl+Alt+F11`）经 `LiveCodingConsole.exe` 热 patch；改反射宏/结构/构造函数需全量重编重启 |
| Hot Reload | 老机制，易坏蓝图/资产，已淘汰不推荐 |

### Build.cs：模块规则

#### ModuleRules 常用字段

以 [TP_ThirdPerson.Build.cs](demo/ThirdPersonDemo/Source/TP_ThirdPerson/TP_ThirdPerson.Build.cs#L5-L12) 为例：

```csharp
public class TP_ThirdPerson : ModuleRules
{
    public TP_ThirdPerson(ReadOnlyTargetRules Target) : base(Target)
    {
        PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;

        PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "InputCore", "HeadMountedDisplay" });
    }
}
```

示例工程没有用到 `PrivateDependencyModuleNames`；如果某个模块只在 `.cpp` 里使用别的模块，就把它写进 `PrivateDependencyModuleNames`。

| 字段 | 作用 |
|---|---|
| `PublicDependencyModuleNames` | 依赖模块；**公开**：依赖者也会继承这些模块的头文件/链接，通常用于本模块公共头里出现的类型 |
| `PrivateDependencyModuleNames` | 私有依赖，只在自身 cpp/private 头用，不传递 |
| `PublicIncludePaths` / `PrivateIncludePaths` | 额外头文件搜索路径 |
| `PublicDefinitions` / `PrivateDefinitions` | 模块级宏定义（`-D`） |
| `PublicAdditionalLibraries` | 链接第三方 `.lib`（静态库/导入库） |
| `PublicSystemLibraries` | 链接系统库 |
| `PublicDelayLoadDLLs` | 延迟加载 DLL（配合运行时 CopyDLL） |
| `RuntimeDependencies` | 声明运行时需要的额外文件（DLL、数据文件）随包分发 |
| `PCHUsage` | `Default` / `UseSharedPCHs` / `UseExplicitOrSharedPCHs` / `NoSharedPCHs` |
| `PrivatePCHHeaderFile` | 模块自己的显式 PCH 头 |
| `bEnableExceptions` / `bUseExceptions` 等 | 异常开关（UE 默认关闭异常/RTTI） |
| `CppStandard` | C++ 标准（如 `CppStandardVersion.Cpp20`） |
| `bUseUnity` / `bUseUnityBuild` | 模块是否参与合并编译 |
| `bCompileWithWarningsAsErrors` 等 | 警告级别 |
| `PrivateIncludePaths` | 私有头路径 |
| `bEnableShadowVariableWarnings` | 变量遮蔽警告 |

#### 模块依赖的公共规则

- `Core`（基础，如 `FString`、`TArray`、日志）和 `CoreUObject`（UObject/反射）是最底层的模块；对它们的依赖需要在 `Build.cs` 中显式写出，模板中一般都已包含。
- 编辑器模块只能依赖 `Editor` 侧模块（`UnrealEd`、`AssetTools`、`LevelEditor`、`EditorSubsystem`、`EditorScriptingUtilities`…），且只能在 Editor Target 下存在。
- Runtime 模块不应依赖编辑器模块，否则 Shipping 编不过；若 Runtime 代码里写编辑器专属逻辑，要用 `#if WITH_EDITOR` / `#if WITH_EDITORONLY_DATA` 包起来，或把编辑器逻辑拆到独立 Editor 模块。Game Target 根本不链接 `UnrealEd` 等编辑器模块，因此如果在 Gameplay 模块的 public 头文件里 `#include "UnrealEd.h"`，或把编辑器模块写进 `PublicDependencyModuleNames`，就会出现"编辑器里编译正常，一打包 Game/Shipping 就报 `无法打开源文件 / 未声明标识符`"。正确做法是：编辑器专属代码要么放进独立的 `Editor` 类型模块，要么用 `#if WITH_EDITOR` 包起来，不让它泄漏到运行时依赖链里。
- 依赖决定**头文件搜索路径**和**链接库**，缺模块的典型报错是找不到头文件、`unresolved external symbol`。
- 第三方库集成：`PublicAdditionalLibraries.Add(...)` + `PublicIncludePaths.Add(...)` + `RuntimeDependencies.Add(...)`；对应 ThirdParty 模块的集成做法。

#### Target.cs 与 Build.cs 的对比

| 维度 | `*.Target.cs` | `*.Build.cs` |
|---|---|---|
| 粒度 | 最终产物（exe 或编辑器扩展） | 单个模块（按模块编译的代码单元） |
| 关键字段 | `Type`、`ExtraModuleNames`、配置相关开关 | 依赖模块、包含路径、库、编译选项 |
| 数量 | 每个产物类型一个（示例工程 2 个：Game 与 Editor） | 每个模块一个（示例工程 1 个） |
| 影响 | 决定这个目标里包含哪些模块、宏、链接方式 | 决定这个模块怎么编、能 include/link 什么 |
| 类比 | 一次"项目配置/子系统" | 一个"library target"的 CMakeLists 片段 |

### UHT（UnrealHeaderTool）与反射代码生成

#### 为什么需要 UHT

标准 C++ 编译后类型信息丢失，而 UE 需要（动机说明见 04_reflection.md）：
- 序列化/反序列化（CDO、SaveGame、网络）
- GC（追踪 `UPROPERTY` 引用）
- 编辑器细节面板/蓝图节点（`UPROPERTY`、`UFUNCTION`）
- `Cast<>`/`StaticClass`/`UObject` 工厂
- 网络复制、委托、反射调用

UHT 是 UBT 在 C++ 编译前调用的 C# 工具（`Engine\Binaries\Win64\UnrealHeaderTool.exe`），只做**解析与生成**，不检查 C++ 语法细节。

#### UHT 的工作流程

```
模块头文件 *.h
   │  UHT 扫描（识别宏、类声明、模块 API 宏）
   ▼
Intermediate/.../UHT/xxx.generated.h   ← 被原 .h 最后一行 #include
Intermediate/.../UHT/xxx.gen.cpp       ← 注册类/属性/函数元数据
   │  MSVC 编译 .cpp + .gen.cpp
   ▼
最终 dll/exe 内含反射数据（UClass/UProperty/UFunction 元信息）
```

#### 头文件写法规则

[TP_ThirdPersonGameMode.h](demo/ThirdPersonDemo/Source/TP_ThirdPerson/TP_ThirdPersonGameMode.h#L3-L16)：

```cpp
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/GameModeBase.h"
#include "TP_ThirdPersonGameMode.generated.h"   // 必须最后 include，且文件名与头文件同名

UCLASS(minimalapi)
class ATP_ThirdPersonGameMode : public AGameModeBase
{
    GENERATED_BODY()                // UCLASS 内首行（成员声明前）

public:
    ATP_ThirdPersonGameMode();
};
```

[TP_ThirdPersonCharacter.h](demo/ThirdPersonDemo/Source/TP_ThirdPerson/TP_ThirdPersonCharacter.h#L9-L26) 展示了 `UPROPERTY` 的写法：

```cpp
UCLASS(config=Game)
class ATP_ThirdPersonCharacter : public ACharacter
{
    GENERATED_BODY()

    /** Camera boom positioning the camera behind the character */
    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = Camera, meta = (AllowPrivateAccess = "true"))
    class USpringArmComponent* CameraBoom;

    /** Follow camera */
    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = Camera, meta = (AllowPrivateAccess = "true"))
    class UCameraComponent* FollowCamera;

public:
    ATP_ThirdPersonCharacter();

    /** Base turn rate, in deg/sec. Other scaling may affect final turn rate. */
    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category=Input)
    float TurnRateGamepad;
```

`DECLARE_MULTICAST_DELEGATE(FXxx);` 这类非动态委托 UHT 不生成反射，只是普通 C++ 声明；示例工程没有用到委托。

#### 常见 UHT 反射宏

| 宏 | 作用 |
|---|---|
| `UCLASS(...)` | 标记 UObject 派生类，可配 `BlueprintType`、`Blueprintable`、`Abstract` 等 |
| `USTRUCT(...)` | 标记结构体（`BlueprintType` 可进蓝图） |
| `UENUM(...)` | 标记枚举，蓝图用需底层 `uint8` |
| `UPROPERTY(...)` | 成员变量反射：`EditAnywhere`/`VisibleAnywhere`/`BlueprintReadWrite`/`Transient`/`Replicated` 等 |
| `UFUNCTION(...)` | 函数反射：`BlueprintCallable`/`BlueprintImplementableEvent`/`BlueprintNativeEvent`/`Server`/`Client`/`Reliable` 等 |
| `GENERATED_BODY()` | 类体插入生成代码 |
| `GENERATED_USTRUCT_BODY()` | 旧写法，现代多直接用 `GENERATED_BODY()` |
| `UINTERFACE(...)` / `IInterface` | 接口反射 |
| `DECLARE_DYNAMIC_MULTICAST_DELEGATE_...` | 可反射/可蓝图绑定的动态委托 |
| `UMETA(...)` | 枚举/属性元数据（DisplayName、Hidden 等） |

#### 常见 UHT 报错与注意事项

- **`Cannot open include file: 'xxx.generated.h'`**：文件还没经过 UHT 生成，编一次就有；或头文件里 `#include "xxx.generated.h"` 没放最后、文件名/模块名不匹配。
- **UCLASS 缺 `GENERATED_BODY()`**、`GENERATED_BODY()` 不在类体首行、类不在命名空间内嵌套反射宏等。
- **改了 UCLASS/UPROPERTY 签名**：反射代码结构变了，需全量重编并重启编辑器，Live Coding 不处理。
- **UHT 只管反射声明，不管宏以外的 C++ 语法**，且一个模块至少在一个可编入的 Target 中参与 UHT 扫描。
- `UINTERFACE`、`USTRUCT` 等反射类型必须放在包含 `.generated.h` 的头文件中，且该头文件被模块内（直接或间接）纳入 UHT 扫描；注意 UHT 默认只扫模块目录里的头文件，不扫其他模块或第三方目录（除非通过 `PublicIncludePaths`/`bEnable...` 特殊声明）。
- `TP_ThirdPersonGameMode.generated.h` 等生成物进入 `Intermediate`，不进版本库；所以仓库里只有手写头文件。

### Module 与 Plugin 体系

#### Module 的 Type 与 LoadingPhase

`.uproject` 中的模块声明，以 [ThirdPersonDemo.uproject](demo/ThirdPersonDemo/ThirdPersonDemo.uproject#L6-L21) 为例：

```json
"Modules": [
  {
    "Name": "TP_ThirdPerson",
    "Type": "Runtime",
    "LoadingPhase": "Default"
  }
],
"Plugins": [
  {
    "Name": "ModelingToolsEditorMode",
    "Enabled": true,
    "TargetAllowList": [
      "Editor"
    ]
  }
]
```

| Module Type | 编译/运行范围 |
|---|---|
| `Runtime` | 运行时模块，Editor 和 Game 都编 |
| `RuntimeNoCommandlet` | 运行时，但 commandlet 模式下不加载 |
| `RuntimeAndProgram` | 运行时且可用于 Program 目标 |
| `CookedOnly` | 只在 Cooked 构建加载/运行 |
| `UncookedOnly` / `Developer` | 只在非 Cooked/开发/Editor 环境使用，不随 Shipping 发布 |
| `Editor` | 只在 Editor Target 编译，Shipping/Game 不含 |
| `EditorNoCommandlet` | 编辑器但 commandlet 不加载 |
| `EditorAndProgram` | 编辑器且程序目标可用 |
| `Program` | 独立工具程序模块 |

`LoadingPhase` 控制模块 `StartupModule` 在引擎启动序列中的时机：`EarliestPossible` → `PostConfigInit` → `PreEarlyLoadingScreen` → `PreLoadingScreen` → `PreDefault` → `Default` → `PostDefault` → `PostEngineInit`。示例工程的 `TP_ThirdPerson` 模块是 `Default`。如果新增一个模块要在引擎初始化完成后再做事（例如在 `StartupModule` 里生成资产），可以在 `StartupModule` 中挂钩 `FCoreUObjectDelegates::OnPostEngineInit`，确保引擎初始化完再执行；若还要创建关卡，可再用 ticker 推迟到编辑器首帧后，并在 `IsRunningCommandlet()` 为真时跳过切关卡，避免在 Cook 等 commandlet 模式早期切关卡。

#### Module 的加载与卸载

- 每个模块在 `IMPLEMENT_MODULE`/`IMPLEMENT_PRIMARY_GAME_MODULE` 注册工厂；启动时 `ProcessEvent`/模块管理器按 phase 调 `StartupModule()`，卸载调 `ShutdownModule()`。
- 一个 `.uproject` 项目只能有一个 `IMPLEMENT_PRIMARY_GAME_MODULE`（示例工程是 `TP_ThirdPerson`）；其他模块用 `IMPLEMENT_MODULE`。
- DLL 模块（Editor 开发态）可被热重编/加载；Shipping 打包时统一链接。

#### Plugin

- 目录结构：`MyPlugin/MyPlugin.uplugin` + `Source/` + `Content/` + `Resources/`；`.uplugin` 里声明多个模块、插件类型（Runtime/Editor/Developer 等）及依赖插件。
- 与 Module 的关系类似"可独立分发的模块+资源包"。Plugins 可以是引擎自带 `Engine/Plugins/...` 或项目级 `Project/Plugins/...`。
- 示例工程 `.uproject` 启用了 `ModelingToolsEditorMode`（建模工具编辑器模式），并用 `TargetAllowList: ["Editor"]` 限定它只在 Editor 目标中加载；`TP_ThirdPerson.Build.cs` 不依赖它，它属于纯编辑器侧的插件。一般来说，运行时类型的插件（代码里在 `Build.cs` 依赖其模块）会随 Shipping 一起带；编辑器类型的插件在 Shipping 不加载。
- 插件可以出现在 VS 解决方案的 `Plugins/` 文件夹并作为独立模块参与 UBT 编译。

### UAT（UnrealAutomationTool）与打包流水线

`RunUAT.bat BuildCookRun ...` 的一行形式见 01_dev_workflow.md，本节展开说明。

#### UAT 的定位

- `Engine\Build\BatchFiles\RunUAT.bat` → 启动 `AutomationTool`（`Engine\Binaries\DotNET\AutomationTool\AutomationTool.exe`，C#）。
- 它是**高层构建/自动化流水线调度器**：串起 UBT 编译、Cook、Stage、Pak、部署、测试等步骤。
- 通过命令 `BuildCookRun` 等调用，也被编辑器"打包项目"菜单、CI 脚本调用。
- 常见命令：`BuildCookRun`（打包总流程）、`BuildPlugin`、`Cook`、`BuildTarget`、`RunTests`、`BuildGraph`（脚本化流水线）等。

#### BuildCookRun 的阶段化流程

```
Build → Cook → Stage → Pak/IoStore → Archive/Deploy
```

| 阶段 | 做什么 | 关键点 |
|---|---|---|
| **Build** | 调 UBT 编译 Game Target 的 Editor/Game/Client/Server 二进制 | `-build`；Shipping 下编发布版 |
| **Cook** | 运行 `UnrealEditor-Cmd.exe ... -run=Cook`，把 Content 资产转成平台/配置可用的 cooked 文件，并编译材质 shader | 输入地图/资产依据 `MapsToCook`、`DirectoriesToCook`、`DirectoriesToAlwaysCook`（这些打包列表需要在 `DefaultGame.ini` 的打包设置里显式配置；示例工程的 [DefaultGame.ini](demo/ThirdPersonDemo/Config/DefaultGame.ini) 没有额外配置，按默认只 cook 被引用的资产）；输出 `Saved/Cooked/<Platform>/` |
| **Stage** | 把 exe、cooked 资源、配置、插件等按运行布局拷入临时 Staging 目录 | `DirectoriesToAlwaysStageAsNonUFS` 会把原样非资产文件拷入（同样需要在 `DefaultGame.ini` 的打包设置里显式配置；示例工程没有这类文件） |
| **Pak/IoStore** | 把资源打成 `.pak` 或 UE5 IoStore 的 `.utoc/.ucas` 容器，或分发为 loose files | 由 UAT 的 Pak 步骤内部调 `UnrealPak.exe` 等；`-pak` 控制 |
| **Archive** | 把最终可分发目录输出到 `-archivedirectory` | 产物形如 `Windows/` 目录里含 `ThirdPersonDemo.exe`、`Engine/`、`ThirdPersonDemo/Content/...` |
| **Deploy/Run** | 部署到设备/启动 | 本地开发常用 `-deploy -run` 或打包后手动运行 |

Cook 的补充概念：
- **Shader 编译**：材质 shader 由 `ShaderCompileWorker.exe` 工作进程/多进程异步编译，结果进 DDC；Shipping 打包时 Cook 会把目标平台的 shader 编好。
- **DDC（DerivedDataCache）**：缓存派生物（shader、纹理压缩等），加速二次 Cook/编译；分本地/共享 DDC。
- **Commandlet**：编辑器 exe（`UnrealEditor-Cmd.exe`）以无界面模式执行的批处理任务，Cook 就是一个 commandlet：`UnrealEditor-Cmd.exe <uproject> -run=Cook -TargetPlatform=Windows`；模块可在 `IsRunningCommandlet()` 判断当前是否处于该类流程。
- **非资产文件**：Content 里被当作"原始文件"按磁盘路径读取的文件（非 `.uasset`，例如外部数据文件），不能被 UHT/资产管线识别；需要在 `DefaultGame.ini` 的打包设置里显式配置 `DirectoriesToAlwaysStageAsNonUFS`，并在运行时用 `FPaths::ProjectContentDir()` 拼路径读取（Shipping 下 Content 已变成 pak 内路径或 staging 目录，需确认读取方式；选择 NonUFS 原样拷贝时文件保持原始格式）。示例工程没有这类文件，Content 下全是 uasset/umap 资产。
- **Cooked 配置**：Shipping 不带编辑器，许多依赖 `WITH_EDITOR` 的资产路径、动态类必须在 Cook 前显式配置；示例工程 `DefaultEngine.ini` 里 `GlobalDefaultGameMode=/Script/TP_ThirdPerson.TP_ThirdPersonGameMode` 指向的 GameMode 类要随模块编入 Game Target，否则运行时找不到。

#### 命令行示例

```bat
:: 打包 Windows Shipping（UE 引擎根目录假设为 %UE_ROOT%）
%UE_ROOT%\Engine\Build\BatchFiles\RunUAT.bat BuildCookRun ^
  -project="demo\ThirdPersonDemo\ThirdPersonDemo.uproject" ^
  -noP4 -platform=Win64 -clientconfig=Shipping ^
  -build -cook -stage -pak -archive ^
  -archivedirectory="Build\ThirdPersonDemo" ^
  -nocompileeditor -utf8output
```

说明：另一处示例写的是 `-configuration=Shipping`，BuildCookRun 里单客户端目标更常见的规范参数是 `-clientconfig=Shipping`（也支持 `-configuration`，按引擎版本行为为准）。`-nocompileeditor` 常用于仓库自动打包时跳过编辑器二进制编译（前提是已有构建好的编辑器）；`-build` 会先编译 Game 目标。

#### 编辑器菜单打包与命令行打包

- 编辑器菜单 `平台 → Windows → 打包项目` 内部也是调 UAT `BuildCookRun`，只是加了 UI 交互。
- 差别：手动打包适合快速出包；命令行/CI 适合可重复、可版本化的发布流程（结合 Horde、BuildGraph、UnrealGameSync 等可选工具）。

### 工具全景清单

| 工具 | 位置/形态 | 作用 |
|---|---|---|
| **UnrealBuildTool (UBT)** | `Engine/Binaries/DotNET/UnrealBuildTool` | 编译调度核心：解析规则、生成构建图、调用 UHT/MSVC |
| **UnrealHeaderTool (UHT)** | `Engine/Binaries/Win64/UnrealHeaderTool.exe` | 扫描反射宏，生成 `.generated.h`/`.gen.cpp` |
| **AutomationTool / UAT** | `Engine/Build/BatchFiles/RunUAT.bat` | 高层打包/测试/自动化流水线 |
| **MSBuild / MSVC（cl/link/lib/rc）** | VS 安装的 Build Tools | 实际 C++ 编译、链接；UBT 调用 |
| **.NET / dotnet** | 系统或引擎自带 | UBT/UAT 自身 C# 运行环境 |
| **UnrealEditor.exe** | `Engine/Binaries/Win64/` | 编辑器本体，加载 Editor 模块 DLL、做资产编辑/PIE 调试 |
| **UnrealEditor-Cmd.exe** | 同上 | 无界面 commandlet 宿主：Cook、自动化脚本等 |
| **GenerateProjectFiles.bat / UnrealVersionSelector** | `Engine/Build/BatchFiles/` / 系统右键菜单 | 生成 `.sln`；右键 `.uproject` 切换引擎版本/生成工程文件 |
| **Build.bat** | `Engine/Build/BatchFiles/Build.bat` | UBT 命令行入口 |
| **UnrealPak.exe** | `Engine/Binaries/Win64/` | 创建/检查 `.pak` 资源包；UE5 IoStore 流程生成 `.utoc/.ucas` |
| **ShaderCompileWorker.exe** | `Engine/Binaries/Win64/` | 材质 shader 编译工作进程（Cook/DDC 后端） |
| **LiveCodingConsole.exe** | `Engine/Binaries/Win64/` | Live Coding 热补丁控制台 |
| **UnrealInsights.exe** | `Engine/Binaries/Win64/` | 性能分析/追踪（运行时 profiling） |
| **UnrealFrontend.exe** | 引擎 | 老的打包/设备管理前端（部分版本） |
| **Deployment Tool / UnrealConsole** | 引擎工具 | 部署到设备/调试输出（移动/主机常用） |
| **DerivedDataCache / DDC** | 本地/共享缓存目录 | 缓存 shader/纹理等派生数据 |
| **UnrealBuildAccelerator (UBA)** | 引擎内置可选编译加速 | 分布式/并行编译加速（新版本） |
| **BuildGraph / Horde / UnrealGameSync (UGS)** | Epic 工具链 | CI 流水线、分布式构建、版本同步（团队级可选） |
| **Visual Studio Tools for Unreal Engine** | VS 扩展 | 一键附加进程、日志、蓝图调试等（见 01_dev_workflow.md） |

### 从源码到 Shipping 的完整闭环

```
1. 写代码：Source/TP_ThirdPerson/**，头文件（如 TP_ThirdPersonCharacter.h）里加 UCLASS/UPROPERTY，
            Include "xxx.generated.h" 放最后
2. 右键 .uproject → Generate Visual Studio project files（或 GenerateProjectFiles.bat）
   → 生成 ThirdPersonDemo.sln、.vs/、为 UBT 准备工程描述
3. VS 选 "Development Editor"，Generate
   → UBT 编译规则程序集
   → UHT 扫头文件生成 TP_ThirdPersonGameMode.generated.h / TP_ThirdPersonCharacter.generated.h 等
   → UHT 生成 .gen.cpp + 手写 .cpp 编译
   → 链接 Binaries/Win64/UnrealEditor-TP_ThirdPerson.dll
4. 双击 .uproject 打开编辑器（或 VS 附加/启动）
   → 编辑器按 .uproject 的 Modules 加载 TP_ThirdPerson 模块 DLL
   → 按 DefaultEngine.ini 打开 ThirdPersonMap，并使用 TP_ThirdPersonGameMode
   → GameMode 构造函数把 BP_ThirdPersonCharacter 设为默认 Pawn，PIE 调试
5. 日常迭代：改 .cpp 函数体 → Live Coding（Ctrl+Alt+F11，会话内即时生效）
           改 .h 反射签名/构造函数 → 关编辑器全量重编
6. 发布：RunUAT BuildCookRun 或 编辑器菜单打包
   → UBT 编 ThirdPersonDemoTarget + Win64 + Shipping（UE_BUILD_SHIPPING，WITH_EDITOR=0）
   → Cook：按 DefaultGame.ini 的打包设置执行（MapsToCook 等需显式配置，
         未配置时只 Cook 被引用的资产，示例工程默认即可）
   → Stage + Pak/IoStore → 输出目录
7. 交付机器：运行 ThirdPersonDemo.exe
```

### 常见编译与工程报错排查

| 现象 | 原因 | 处理 |
|---|---|---|
| `Cannot open include file: 'xxx.generated.h'` | 还没跑 UHT / 头文件没被模块扫描 / include 顺序不对 | 完整编译一次；检查 `#include "xxx.generated.h"` 位置；确认头在模块 Source 目录 |
| `Cannot open include file: ...` 但头文件存在 | 缺依赖模块或缺少 include 路径 | 在该模块 `Build.cs` 补 `Private/PublicDependencyModuleNames` 或 `IncludePaths` |
| `unresolved external symbol` | 缺链接库/缺模块/API 导出宏 | 补 `Build.cs` 依赖、确认类有 `<模块名大写>_API` 导出宏 |
| VS 里改 Target.cs 不生效 | 规则程序集缓存/工程文件过期 | 重新生成工程文件或完整 Build，清理 `Intermediate` |
| Live Coding 后新类/USTRUCT 不认 | 反射结构变化 | 关编辑器全量重编并重启 |
| `Debug`/`DebugGame` 无法编译或缺符号 | 安装版引擎未带对应配置二进制/源 | 换 Development Editor 或使用源码引擎构建 |
| Shipping 包运行缺资产/ Crash | 资产未被引用且没进 `AlwaysCook`；原始文件没 Stage；动态类路径未配 | 完善 `DefaultGame.ini` 打包列表，检查 `/Script/<Module>.<Class>` 与 NonUFS 目录 |
| 编辑器工具代码编进 Shipping 报 UnrealEd 找不到 | Runtime 模块依赖编辑器模块/代码没 `#if WITH_EDITOR` | 拆到 Editor 模块，仅 Editor Target 引入 |
| intellisense 满屏红波浪线 | 没生成工程文件、没编过导致 UHT 生成物不存在、ipch 损坏 | 重新 Generate project files；清理 `.vs/ipch`；先成功 Build 一次 |
| 改 `.h` 默认值不生效 | Live Coding/CDO 限制 | 重启编辑器或全量重编（见 01_dev_workflow.md） |
| UHT 报错 `BlueprintType enum must be uint8` | UENUM 底层类型不正确 | 写成 `enum class EMyEnum : uint8` |
| 项目路径带中文编译失败 | 工具链/UBT 路径兼容问题 | 路径全英文（见 01_dev_workflow.md） |

### 术语速查表

| 术语 | 一句话 |
|---|---|
| **UBT** | UE 的构建工具，读工程配置、调 UHT/编译器、产出 exe/dll |
| **UHT** | UE 的反射代码生成器，编译前扫描 UCLASS/UPROPERTY 生成 generated.h/.gen.cpp |
| **UAT** | UE 的自动化流水线工具，BuildCookRun 打包总流程入口 |
| **Target** | 一个构建产物目标，由 `*.Target.cs` 描述（Game/Editor/Client/Server/Program） |
| **Configuration** | 构建配置（Debug/DebugGame/Development/Shipping/Test），决定优化、符号、宏 |
| **Module** | 代码模块，由 `*.Build.cs` 描述依赖与编译选项，可编成 DLL 或链接进 exe |
| **Rules** | `Target.cs`/`Build.cs` 统称，本身是 UBT 编译执行的 C# 规则代码 |
| **`.uproject`** | 工程描述文件，声明模块、插件、引擎版本 |
| **`.sln` / `.vs`** | UBT 生成的 VS 解决方案与本地 IDE 缓存，可重建 |
| **`.generated.h` / `.gen.cpp`** | UHT 反射代码，位于 `Intermediate`，不要手改/提交 |
| **Unity Build** | UBT 把多个 cpp 合并编译的加速机制 |
| **PCH** | 预编译头，加速编译，由 `PCHUsage` 控制 |
| **IWYU** | Include What You Use，显式包含依赖头 |
| **Cook** | 把 Content 资产转换成运行时可用形式（平台/配置），输出 `Saved/Cooked` |
| **Stage** | 把运行所需文件按布局拷到暂存目录 |
| **Pak / IoStore** | 打包资源容器（`.pak` / `.utoc+.ucas`） |
| **DDC** | 派生数据缓存（Shader/纹理压缩等） |
| **Commandlet** | 编辑器 exe 无界面执行的批处理命令（Cook 是其中一种） |
| **Live Coding** | 编辑器运行中热补丁 cpp 的机制；Hot Reload 是其前身 |
| **Shipping** | 发布级构建配置：全优化、无编辑器代码、默认关日志与 check，需 Cook 打包 |
| **Monolithic / Modular** | 单 exe 整体链接 / 多模块 DLL 拆分 |
| **`<模块名>_API`** | 模块 API 导出宏（如 `TP_THIRDPERSON_API`），跨模块引用时需要 |
| **Plugin** | 可复用的模块+资源打包单元（`.uplugin`），如示例工程启用的 `ModelingToolsEditorMode` |
| **`.ini` 配置** | 分层覆盖的项目/引擎配置，决定地图、GameMode、Cook 目录等运行时与打包行为 |
| **`/Script/<Module>.<Class>`** | 反射类的配置引用路径，如示例工程的 `/Script/TP_ThirdPerson.TP_ThirdPersonGameMode` |

## Editor Target 的产物是什么、编辑器如何加载、为何区分多种 Target

### Editor Target 的定义与产物形态

`Editor` 是 `TargetType` 枚举里的一个值（`Game / Editor / Client / Server / Program` 五选一）。在 `MyProjectEditor.Target.cs` 中写 `Type = TargetType.Editor`，表示这套编译设置产出的目标是"能够扩展虚幻编辑器"的程序。

官方定义：Editor = 可扩展虚幻编辑器的目标。它与 Game 最本质的区别在于**产物形态**：

| Target | 产物形态 | 说明 |
|---|---|---|
| **Game / Client / Server** | **Monolithic（单体）** | 所有模块**静态链接**进一个 `.exe`（如 `MyProject.exe`、`MyProjectServer.exe`），编译完就是单一可执行文件 |
| **Editor** | **Modular（模块化）** | 一个 `UnrealEditor.exe` 主程序 + **一堆 DLL**（`UnrealEditor-Core.dll`、`UnrealEditor-MyProject.dll`、各插件 `UnrealEditor-Xxx.dll`…） |

UBT 源码注释原文：
- Game = *"Cooked **monolithic** game executable"*
- Editor = ***"Uncooked modular** editor executable **and DLLs** (UE4Editor.exe, UE4Editor\*.dll, GameName\*.dll)"*

因此，Editor Target 的编译产物主要是 DLL；Game 类 Target 则相反，是单体 exe，没有那一堆模块 DLL。「单体 vs 模块化」的区分是后文各项差异的根源。

### 编译产物与运行加载的两个层面

**编译产物层面：Editor Target 把各模块编成 DLL。** 每个模块（游戏模块、引擎模块、插件模块）编译成一个 `UnrealEditor-<模块名>.dll`。这是 Editor Target 的**固有形态**，不是可选项。

**运行加载层面：打开编辑器时由 `UnrealEditor.exe` 动态加载这些 DLL。** 流程：双击 `MyProject.uproject` → 系统启动关联的 `UnrealEditor.exe`（**主程序本身不含游戏逻辑**）→ 引擎开始初始化 → 模块管理器（`FModuleManager`）按 `LoadingPhase` 顺序，把模块 DLL 逐个**映射进进程、解析符号、找到 `IMPLEMENT_MODULE` 注册的工厂函数、调用 `StartupModule()`**。

两点补充说明：
- 并非所有模块都在打开时全部加载，而是按 `LoadingPhase` 分阶段加载（顺序见「Module 的 Type 与 LoadingPhase」一节），大部分 gameplay 模块属于 `Default` 阶段。
- Editor Target 编出的 DLL 只在"用编辑器打开项目"这个场景下按上述方式加载。同一项目也可以用 Game Target 编成 `MyProject.exe` 独立运行，此时是**单体 exe，没有这些 DLL，也不经过模块动态加载**。

### 编辑器定位并加载模块 DLL 的链路

入口是 `.uproject` 文件（因此双击的是它而不是 exe）。完整链路：

```
双击 MyProject.uproject
   │  ① .uproject 里记录了引擎关联版本 → 启动对应的 UnrealEditor.exe
   ▼
② 引擎读取 .uproject 里的 "Modules" 数组：
   [ { "Name": "MyProject", "Type": "Runtime", "LoadingPhase": "Default" }, ... ]
   → 知道「这个项目由哪些模块组成、各自什么类型、什么阶段加载」
   ▼
③ 读 Binaries/Win64/UnrealEditor.modules（UBT 编译完顺手生成的清单，JSON）：
   { "MyProject": "UnrealEditor-MyProject.dll", "MyPlugin": "UnrealEditor-MyPlugin.dll", ... }
   → 知道「每个模块对应的 DLL 文件名是什么」（这就是加载器的索引表）
   ▼
④ FModuleManager 按 LoadingPhase 顺序，逐个把 DLL 加载进进程、执行 StartupModule()
```

- 靠 `.uproject` 的路径和内容定位"这是哪个项目、由哪些模块组成"；
- 靠同目录下 `Binaries/Win64/*.modules` 清单定位"模块 → DLL 文件名"的映射；
- `.uplugin` 对插件起同样作用（列出插件内含哪些模块、类型、加载阶段）。

模块 `Type` 字段（`Runtime / Editor / Developer / Program / UncookedOnly` 等）还决定该模块在当前 Target 下是否参与编译和加载，例如 `Type: Editor` 的模块只在 Editor Target 下编译，打包 Game Target 时直接被丢弃。

### 区分 Game / Editor / Client / Server 等 Target 的原因

根本原因是"开发期需要的产物"和"发给玩家的产物"不是一回事，用同一个编译配置要么塞不下、要么不安全、要么跑不起来。

| Target | 存在意义 | 关键特征 |
|---|---|---|
| **Editor** | 开发期使用 | 带整个编辑器 UI、资源管线、细节面板、热加载；含所有 `WITH_EDITOR` 代码 |
| **Game** | 单机/打包发布 | 不含编辑器代码，需要 cooked 数据 |
| **Client** | 网游客户端 | = Game **减去服务器代码**，不把服务端逻辑放进玩家手里 |
| **Server** | 专用服务器 | = Game **减去客户端代码**（无渲染/音频/输入），headless 运行在云端 |
| **Program** | 独立工具 | 基于引擎的小工具（如 `UnrealPak`、`ShaderCompileWorker`） |

区分 Target 的核心价值：
1. **体积与安全**：玩家包不应带编辑器（几个 G 的编辑器代码、暴露内部工具）；客户端包不应带服务器逻辑。
2. **运行环境**：Server 要能在**无显卡的 Linux 云主机**上运行，就必须能编译掉渲染/音频模块。
3. **编译迭代速度**：Editor 用模块化 DLL，改一个模块只重链一个 DLL；Game 用单体，运行时启动快、布局紧凑。
4. **能力裁剪**：Editor 需要反射、热更新、资源编辑等整套开发期能力，这些在运行时是纯负担。

### Target 之间隔离机制的三个层次

Target 之间的隔离并非完全依靠宏。隔离发生在三个不同层次，宏只是其中一层。

#### 层次一：Target / 模块级——决定代码"编不编进来"（最根本，不是宏）

- 某个模块**不出现在**某个 Target 的依赖链里，UBT 就**根本不编译、不链接**它。例如 Game Target 不依赖 `UnrealEd` 模块，编辑器代码在打包时**物理上就不存在**。
- 靠 `.uproject`/`.uplugin` 里模块的 `Type` + `IncludelistTargets / ExcludelistTargets` 控制（可用的 target 值正是 `Game / Server / Client / Editor / Program`）。
- 这是模块/文件级的粗粒度隔离，依靠的是"编译包含的边界"，不是宏。

#### 层次二：宏级——决定同一文件里的代码保留与否

对于同一个文件里既要给 Editor 又要给 Game 使用的代码，才用编译期宏切换：

| 宏 | 含义 | 何时为真 |
|---|---|---|
| `WITH_EDITOR` | 编译期宏，**正在构建 Editor target** 时为 1 | 构建期决定，Game 包里这段代码被**整个删掉** |
| `UE_EDITOR` | 与 `WITH_EDITOR` 类似的编辑器编译判断 | 同上 |
| `UE_SERVER` / `WITH_SERVER` | 区分 Server target | Server 包里客户端代码被剥掉 |
| `GIsEditor` | **运行期全局变量**（不是宏） | "当前是否运行在编辑器里"，连 PIE 也为 true |

```cpp
#if WITH_EDITOR
    // 只在 Editor target 编译时存在；Game/Shipping 包里这段直接消失
#endif

if (GIsEditor) { /* 代码在所有构建里都在，只是运行期才判断走不走 */ }
```

> `WITH_EDITOR`（编译期、代码会被删除）和 `GIsEditor`（运行期、代码还在只是不执行）**不能混用**，这是高频踩坑点。

#### 层次三：Build.cs 中的 C# 条件（编译脚本级）

在模块的 `Build.cs` 里可以读取 `Target.Type`，从而在**编译脚本层面**决定依赖哪些模块、添加哪些宏：

```csharp
if (Target.Type == TargetType.Editor)
{
    PublicDependencyModuleNames.AddRange(new[] { "UnrealEd", "AssetRegistryModule" });
}
```

#### 三个层次的总览

```
区分 target 的手段（由粗到细）：
  ① 模块在不在依赖链里  → 整个模块/文件编不编进来   ← 最根本，非宏
  ② Build.cs 里 if(Target.Type==...) → 条件加依赖/加宏  ← 编译脚本级
  ③ 源码里 #if WITH_EDITOR / UE_SERVER → 同文件内裁剪代码 ← 宏，最细粒度
```

**小结**：`.uproject` 是入口；Editor Target 是模块化 DLL 形态的开发期目标，引擎依靠 `.uproject` 的 Modules 列表与 `Binaries/Win64/*.modules` 清单找到并按需加载这些 DLL。区分 Target 是为了把"开发期能力"和"发布期产物"彻底解耦；Editor 和 Game 的隔离以**模块/依赖边界 + 产物形态（模块化 DLL vs 单体 exe）**为主，宏（`WITH_EDITOR` 等）只用于处理"同一份源码中的编辑器专属片段"这一**补充手段**，并非"全靠宏切换"。

## UBT 中的 Module 和 Target 与 CMake 的 target 是什么关系

"编译单元"和"target"在 UBT 与 CMake 两套体系中不在同一层：UBT 的 Module 和 Target 各自对应 CMake 中不同的东西。

### 编译单元不是 Module 也不是 target

无论 UBT 还是 CMake，真正的"编译单元"（translation unit）都是单个 `.cpp` 文件（预处理后的源文件 → `.obj`/`.o`）。Module 和 CMake target 都**不是**编译单元，而是把一组编译单元聚合起来、定义"怎么编译 + 怎么链接"的逻辑产物。

UBT 还有一个特殊机制 **Unity Build**：把同一个 module 里的多个 `.cpp` 拼成一个大文件再编译，以加速编译。这只是"把多个编译单元临时合并"的实现细节，不改变概念边界。

### 核心映射表

| UBT 概念 | CMake 概念 | 说明 |
|---|---|---|
| **Module**（`Xxx.Build.cs` + `ModuleRules`） | ≈ **`add_library()` 定义的 library target**（最贴切） | 一组代码的封装单元，声明依赖、包含路径、宏、链接库；编译成一个 DLL / 静态库 |
| Module 的依赖（`Public/PrivateDependencyModuleNames`） | `target_link_libraries()` + `PUBLIC/PRIVATE` | 语义几乎一一对应（见下文「依赖的 PUBLIC / PRIVATE 语义对应」） |
| **Target**（`Xxx.Target.cs` + `TargetRules`） | ≈ 整个 CMake 项目的"最终产物"链接（`add_executable` + 汇聚所有库），但**没有严格等价物** | 决定"构建什么可执行/程序"：Game / Editor / Client / Server / Program，及其全局配置 |
| 一个 `.cpp` 文件 | 一个源文件（编译单元） | 真正的 translation unit |
| Unity Build 合并块 | CMake 无原生对应（Unity Build 是社区技巧） | UBT 内建、默认开启 |
| `ModuleType.External` 的纯第三方 module | `add_library(... IMPORTED)` / INTERFACE 库 | 无源码，只提供头/库/宏 |
| `.uproject` / `.uplugin` | 近似"工程/包清单"（不是构建目标本身） | 声明有哪些 module、加载阶段；UBT 真正构建仍看 Build.cs |

### Module 与 CMake library target 的对应关系

这是两套体系之间最贴切的对应关系：

- **封装性**：一个 module 封装一组功能，对外暴露公共接口（`Public/` 头文件 + `XXX_API` 宏），隐藏 `Private/`，等价于 CMake library 的 public/private 头文件划分。
- **链接产物**：这些模块默认被编译为 DLL，并由单一可执行文件加载（modular 模式）；也可以配置成 monolithic（单块可执行文件，全部静态链接进去），对应 CMake 中 **SHARED vs STATIC** 库的区别。
  - `XXX_API` 宏正是为此存在：modular 下展开成 `__declspec(dllexport/dllimport)`，monolithic 下展开成**空**。这与 CMake 中用 `xxx_EXPORT` / `GenerateExportHeader` 处理符号导出是同一套路。
- **描述文件**：`Build.cs`（C# 的 `ModuleRules` 类）描述"该模块怎么编译、依赖谁"；在 CMake 中就是 `CMakeLists.txt` 里该 library target 的属性集合。

一个 `Xxx.Build.cs` 约等于一个 `add_library(Xxx ...)` 的 target 定义。

### 依赖的 PUBLIC / PRIVATE 语义对应

| UBT (`Build.cs`) | CMake | 含义 |
|---|---|---|
| `PublicDependencyModuleNames` | `target_link_libraries(foo PUBLIC bar)` | 依赖会**传递到下游**：其他模块依赖本模块时，也能看到 bar 的头/符号 |
| `PrivateDependencyModuleNames` | `target_link_libraries(foo PRIVATE bar)` | 依赖**不传递**：只在自己的实现里使用，下游看不见 bar |

"头文件里出现的类型放 Public 依赖，只在 `.cpp` 里使用的放 Private 依赖"——这条 UBT 最佳实践与 CMake 的 `PUBLIC/PRIVATE` 使用准则是同一条。

### Target 与 CMake 的近似对应

Target 是 UBT 比 CMake 多出来的一层抽象：

- UBT 官方定义：*"Games、Programs 和 Editor 都是 UBT 构建的 target。每个 target 由若干 C++ module 编译而成。"* 类型有 **Game / Client / Server / Editor / Program**。
- `.target.cs`（继承 `TargetRules`）描述**最外层构建环境**：构建哪种产物、平台、配置（Debug/Development/Shipping）、全局宏、是否 monolithic、链接哪些额外 module 等。
- 官方分工：**"与外部编译环境相关的归 `.target.cs` 管；与 module 自身相关的归 `.build.cs` 管。"**

Target 在 CMake 中没有严格等价物，只能近似理解：

| 视角 | 类比 CMake |
|---|---|
| Target = "最终要产出的那一个程序" | `add_executable()` 那个最终 target（Editor 就是 `UnrealEditor.exe`，Game 就是打包的 `Xxx.exe`） |
| Target = "把一大堆 library module 汇聚链接起来的顶层" | 顶层的 `add_executable` + 所有 `target_link_libraries(它 ... 全部依赖 module)` |
| Target 的全局配置（类型/平台/配置/全局宏） | CMake 的顶层 `CMakeLists.txt` + toolchain + `CMAKE_BUILD_TYPE` 等全局设置 |

**关键差异**：CMake 里 `add_executable` 和 `add_library` 是**平级的 target 种类**；而 UBT 里 **Target 和 Module 是两层不同的东西**——Target 是"要构建哪个程序"（粗粒度、数量少），Module 是"这个程序由哪些代码块组成"（细粒度、数量成百上千）。**一个 Target 组合 N 个 Module；同一批 Module 可以被不同 Target（如 Game Target 和 Editor Target）复用**。

### UBT 与 CMake 的层级对照

```
【UBT 世界】                          【CMake 世界】
Target (Xxx.target.cs)               ≈ 顶层项目 + add_executable(最终程序)
  │  "构建什么程序、全局环境"              （Game/Editor/Client/Server 各一个 Target）
  │
  ├─ Module A (A.Build.cs)           ≈ add_library(A SHARED/STATIC)
  │    ├─ 依赖: Public/Private ...   ≈   target_link_libraries(A PUBLIC/PRIVATE ...)
  │    ├─ foo.cpp  ← 真正编译单元      ≈   foo.cpp（translation unit）
  │    └─ bar.cpp  ← 真正编译单元      ≈   bar.cpp
  │    （Unity Build: foo+bar 拼一起编译，UBT 专有优化）
  ├─ Module B (B.Build.cs)           ≈ add_library(B)
  └─ ... (Core / CoreUObject / Engine / Renderer / VulkanRHI ...)
       │  模块间依赖形成有向图（UBT 据此定编译/链接顺序、裁剪）
       ▼
  最终: 一个可执行文件 + 若干 DLL（modular）或单块 exe（monolithic）
```

### UBT 相对 CMake 的独有差异

1. **Module 有运行时身份**：UBT 的 module 不只是链接期概念，还能被 `FModuleManager` 在运行时**按需加载/卸载/热重载**（`IMPLEMENT_MODULE` + `StartupModule/ShutdownModule`）。CMake library 一般只是链接期概念，没有这套运行时加载生命周期。
2. **依赖图自动裁剪**：UBT 从 Target 出发，沿着 `DependencyModuleNames` 递归收集**真正用到的 module**，没被引用的不会被编进该 Target——类似 CMake 传递性链接，但 UBT 由 Target 类型 + 平台 + 配置共同决定裁剪结果（这也是为什么"Editor target 会编 UnrealEd、Game target 不会"）。
3. **Build.cs / Target.cs 是 C# 脚本**：UBT 自己编译执行这些 C# 来算构建环境，**完全忽略 IDE 的 `.sln`/`.vcxproj`**；CMake 则是生成 `.sln`。两者都"以描述文件为准，IDE 工程只是产物/辅助"。
4. **UHT 前置步骤**：UBT 流程在编译前还会运行 UHT 处理反射宏生成代码（见「UHT（UnrealHeaderTool）与反射代码生成」一节），这是 CMake 世界没有的、UE 特有的预处理阶段。
5. **配置维度**：UBT 把"Target 类型(Game/Editor/...) × 平台(Win/Android/...) × 配置(Debug/Dev/Shipping)"三维组合；CMake 通常靠 toolchain + `CMAKE_BUILD_TYPE` + 选项拼出来，没有内建"Target 类型"这一维。

### 总结

- **真正的"编译单元"**：两边都是**单个 `.cpp`**，不是 module / target。UBT 的 Unity Build 只是把同一 module 的多个 cpp 合并编译的优化。
- **UBT Module ≈ CMake 的一个 library target**（`add_library` + `target_link_libraries` 的 `PUBLIC/PRIVATE` 依赖语义几乎逐字对应；DLL vs 静态库 ≈ modular vs monolithic；`XXX_API` 导出宏 ≈ CMake 的 export header）。
- **UBT Target ≈ CMake 顶层"最终 `add_executable` + 汇聚所有库 + 全局构建配置"**，但 UBT 把它显式抽象成一层（Game/Editor/Client/Server/Program），CMake 没有这个强概念。
- **层级关系**：`1 个 Target : N 个 Module : N 个 .cpp`。Target 定"构建哪个程序、全局环境"，Module 定"这块代码怎么编译、依赖谁"，cpp 才是被编译的最小单元。

## Build.h 如何把构建配置类型与 Target 类型翻译成宏

`Engine/Source/Runtime/Core/Public/Misc/Build.h` 中的宏分为两大段，分别对应构建配置（Configuration）和目标类型（Target Type）两个维度；调试配置的不同类型和 Target 的不同类型都与这个文件直接相关。

### Build.h 的两大段与两个维度

`Build.h` 开头一段的注释是 `"Build configuration coming from UBT"`：

```cpp
// 第一段：构建"状态"（Configuration）
#ifndef UE_BUILD_DEBUG         ... #endif
#ifndef UE_BUILD_DEVELOPMENT   ... #endif
#ifndef UE_BUILD_TEST          ... #endif
#ifndef UE_BUILD_SHIPPING      ... #endif
// 保证四个里有且只有一个为 1
#if UE_BUILD_DEBUG + UE_BUILD_DEVELOPMENT + UE_BUILD_TEST + UE_BUILD_SHIPPING != 1
    #error Exactly one of [...] should be defined to be 1
#endif
```

第二段的注释是 **`"Mandatory bridge options coming from UBT"`**，包含 `WITH_EDITOR` / `WITH_ENGINE` / `WITH_UNREAL_DEVELOPER_TOOLS` / `WITH_PLUGIN_SUPPORT` / `IS_MONOLITHIC` / `IS_PROGRAM` 这些宏。

两段分别对应 VS/VSCode 中配置组合框的两半：

| VS 配置名 `Development Editor` | 由谁决定 | 落到 Build.h 的哪些宏 |
|---|---|---|
| **前半 `Development`** = **状态(Configuration)** | 决定优化级别、断言、符号 | **第一段**：`UE_BUILD_DEVELOPMENT=1`（其余为 0） |
| **后半 `Editor`** = **目标类型(Target Type)** | 决定"编出什么程序、带不带引擎/编辑器" | **第二段**：`WITH_EDITOR=1`、`WITH_ENGINE=1`、`WITH_PLUGIN_SUPPORT=1`… |

VS 中看到的 `Debug / DebugGame / Development / Shipping` × `Editor / (空=Game) / Client / Server` 这套组合，最终就是被翻译成这个文件里的一组 `0/1` 宏。UBT 在编译时通过 `/D` 把这些定义传入；文件中的 `#ifndef ... #error` 只是"保险"：如果直接用 IDE 智能提示或单独编译某个文件、UBT 没有参与，就会使用一个占位默认值并通过 `#error` 提示这些宏本应由 UBT 注入。

### UE_BUILD_* 系列宏（Configuration）

`UE_BUILD_*` 对应 `Debug / DebugGame / Development / Test / Shipping` 五种 Configuration（各配置的对比见「Configuration（构建配置）与宏」一节），主要影响：

- **优化与调试**：`Debug` 引擎和游戏都不优化、`DebugGame` 只不优化游戏代码、`Development` 开大部分优化（编辑器默认）、`Shipping` 最高优化。
- **断言开关**：这些宏会联动 `DO_CHECK` / `DO_ENSURE` / `DO_GUARD_SLOW`。例如 `Development` 下 `check`/`ensure` 还在、`checkSlow` 被禁；`Shipping` 下默认 `DO_CHECK=DO_ENSURE=0`（除非开启 `USE_CHECKS_IN_SHIPPING`）。
- **符号**：即便是 Shipping，只要从 VS 构建或勾选了"包含调试文件"，也会产出 PDB，因此理论上都可以调试，只是 Shipping 更难调试。

### WITH_* 系列宏（Target 类型）

第二段的宏**绝大多数由 `.target.cs` 里的 `TargetType` 和各类 `bXxx` 开关决定**，而不是由 Configuration 决定。UBT 源码（`UEBuildTarget.cs`）中的逻辑如下：

| 宏 | 由什么决定 | 典型取值 |
|---|---|---|
| `WITH_ENGINE` | `TargetRules.bCompileAgainstEngine` | 只链 Core 的独立工具=0，其余=1 |
| `WITH_EDITOR` | `TargetType == Editor`（`bIsEditor` 等） | **Editor 目标=1；打包 Game=0** |
| `WITH_UNREAL_DEVELOPER_TOOLS` | `bBuildDeveloperTools` | 非 Shipping 的开发工具 |
| `WITH_PLUGIN_SUPPORT` | 是否支持插件 | Editor 一般=1 |
| `IS_MONOLITHIC` | `LinkType`（Monolithic vs Modular） | **Game/Shipping 默认=1；Editor=0** |
| `IS_PROGRAM` | 是不是 Program 目标 | ShaderCompileWorker 等=1 |
| `UE_SERVER` | `TargetType == Server` | 专用服务器=1 |

这些宏在代码中的用途是**编译期裁剪**：
- `WITH_EDITOR` → 包裹编辑器专用代码（`#if WITH_EDITOR ... 只在编辑器里运行`）。编辑器专属的设置在打包后不存在，就是因为对应代码根本没有被编进 Game。
- `IS_MONOLITHIC` → 决定 `XXX_API` 宏展开成 `__declspec(dllexport/import)`（Modular、有 DLL）还是**空**（Monolithic、单块 exe）。Shipping 构建没有 module DLL 的源头就在这里。
- `WITH_UNREAL_DEVELOPER_TOOLS` / `WITH_PLUGIN_SUPPORT` → 决定调试/开发工具、插件系统是否编译进来。

### 从配置组合到宏的完整链路

```
VS/VSCode 中选择的配置组合    例："Development Editor | Win64"
   = 状态(Configuration) + 目标类型(TargetType) + 平台
                │
                ▼ UBT 读 *.target.cs + *.Build.cs，算出一组 -D 宏
   ┌──────────────────────────────────────────┐
   │ 状态 → UE_BUILD_DEVELOPMENT=1  (第一段)    │ → 优化/断言/符号
   │ 目标 → WITH_EDITOR=1 WITH_ENGINE=1        │ → 第二段(bridge options)
   │        IS_MONOLITHIC=0 WITH_PLUGIN_SUPPORT=1│ → 裁剪功能/是否DLL
   └──────────────────────────────────────────┘
                │
                ▼ 编译期 #if 决定哪些代码编进去
   最终：带编辑器、Modular、多个 DLL 的 UnrealEditor.exe
   （换成 "Shipping" 则是：UE_BUILD_SHIPPING=1 + WITH_EDITOR=0 + IS_MONOLITHIC=1 → 单块 exe，无编辑器、无 module DLL）
```

### 小结

- `Build.h` 是"调试/构建配置"在 C++ 层面的落地处：UBT 按所选的 Configuration + Target 类型把它填成一组 `0/1` 宏，整个引擎依靠 `#if` 分支做编译期裁剪。
- 需要分清两段：
  - `Debug/DebugGame/Development/Shipping`（状态）→ 对应第一段的 `UE_BUILD_DEBUG/DEVELOPMENT/TEST/SHIPPING`；
  - `Editor/Game/Client/Server/Program`（目标类型）及各种开关 → 对应第二段的 bridge options（`WITH_EDITOR`、`WITH_ENGINE`、`IS_MONOLITHIC`…）。
- 文件中的几个 `#error` 不是"报错"，而是**防呆设计**：正常通过 UBT 编译时这些宏一定被定义；只有脱离 UBT（例如纯 IDE 补全、单文件编译）时才会命中占位值并提示"该由 UBT 提供"。
- `WITH_EDITOR` 决定编辑器代码/配置是否编译进来；`IS_MONOLITHIC` 决定产物是"一堆 DLL"还是"单块 exe"；`XXX_API` 宏据此展开或置空。Shipping 没有 module DLL 的源头就是 `IS_MONOLITHIC=1`。

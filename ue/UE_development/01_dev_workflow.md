# 开发环境与调试流程

## UE 项目的开发、编译和调试分别如何进行，编辑器与 IDE 如何分工

"编辑器"在 UE 项目中有两层含义，需要先区分清楚：

- **Unreal Editor（双击 `.uproject` 打开的程序）**：引擎自带的编辑器，用于制作关卡、蓝图、材质、动画和打包，不是代码编辑器。
- **代码 IDE（VS / VSCode / Rider）**：只用来编写 C++、编译和断点调试。

日常开发就是在这两边来回切换：在 IDE 里修改 C++ → 编译 → 回到 Unreal Editor 查看效果或打断点。

### 编译器与构建工具：IDE 不负责编译

真正的编译入口是 UnrealBuildTool（UBT）。在 VS 里点击"生成"，本质是 VS 调用 UBT，UBT 再运行 UHT（生成反射代码）和底层 C++ 编译器。

底层 C++ 编译器按平台区分：

| 平台 | 编译器 | 说明 |
|---|---|---|
| Windows | **MSVC** | 随 Visual Studio 安装，UE 官方默认 |
| macOS | **Clang/LLVM** | 跟 Xcode 绑定 |
| Linux | **Clang 11+** | Ubuntu 20.04 起官方支持 |

因此，即使使用 VSCode 或 Rider 编写代码，Windows 上仍然需要安装 Visual Studio（为了获取 MSVC 工具链），只是不一定使用 VS 的界面。

### 必备组件

| 组件 | 说明 |
|---|---|
| **Epic Games Launcher** | 用来安装/管理虚幻引擎版本 |
| **虚幻引擎（UE5）** | 建议 5.1+，安装时勾选：Starter Content、模板、引擎源码与调试符号（Editor Symbols for Debugging，方便调试引擎）|
| **Visual Studio 2022** | Windows 官方首选 IDE（Community 社区版免费）|
| **（可选）Rider** | JetBrains 出品，UE 代码导航/理解更强，个人可免费 |

### Visual Studio 必装工作负载

安装 VS 时在 Installer 里勾选 **"使用 C++ 的游戏开发（Game development with C++）"**，它会自动带上核心项。需要手动确认以下组件：

- **使用 C++ 的桌面开发**（MSVC v143 生成工具、C++ 核心功能）
- **Windows 10/11 SDK**（10.0.18362 或更高）
- **.NET 桌面开发**
- 可选增强：**Visual Studio Tools for Unreal Engine**（在 VS 里直接加类/看日志/展开宏/调试蓝图调用）、C++ 性能分析工具、AddressSanitizer、HLSL Tools

UE5.1+ 支持 VS2019 / VS2022（版本要求：VS 2019 v16.11.5+ 或 VS 2022）。安装完成后，建议把 VS 设为引擎默认 IDE（Launcher → 虚幻引擎设置 → 源代码）。

### IDE 的选择

**Windows：首选 Visual Studio 2022**

- UE 官方默认集成的就是 VS，Windows 上做 C++ 项目它是一等公民
- 微软专门做了 **Visual Studio Tools for Unreal Engine**，带 UE 工具栏、一键附加 UnrealEditor 进程、蓝图资产扫描、UE 日志窗口
- 调试体验最好：能识别 `FString`/`TArray`/`FName` 这些 UE 类型，调用栈里能看到蓝图节点

**JetBrains Rider：C++ 重度用户推荐**

- UE 官方和 JetBrains 已经在深化合作，Rider 能直接看 C++ 类和蓝图的继承/调用关系、跳到蓝图编辑器、显示被蓝图覆盖的默认值
- 大代码库跳转/重构比 VS 快很多，跨平台一致
- 调试器是 JetBrains 自研的，UE 类型格式化也支持，还带 "Build and Reload" 按钮配合 Live Coding
- 付费（有非商用/试用），Windows 上仍需装 VS 拿 MSVC

**VSCode：轻量 / 跨平台 / 只想看代码**

- 官方明确支持，但要手动配置：C/C++ 扩展、C# 扩展、编译工具集、tasks.json、launch.json、compile_commands.json
- 适合：纯内容项目偶尔改两行 C++、Linux/Mac 开发、远程 SSH 到构建机
- 短板：IntelliSense 对 UE 宏（`UCLASS`/`UFUNCTION`）解析不如 VS/Rider，调试要自己接 PDB 符号路径，开箱体验一般

**macOS**：Xcode（提供 Clang + LLDB）是必须的，代码编辑可以配 VSCode 或 Rider。

**Linux**：Clang + VSCode / Rider / CLion / QtCreator 都可以，官方把这几个列为选配 IDE。

选型建议：Windows 新手选 VS2022；重度 C++ 或团队选 Rider；跨平台或轻量需求选 VSCode 加对应平台的编译器。

### 环境搭建的常见问题

- 项目路径不要有中文，否则编译易报错
- 磁盘预留充足（引擎+项目建议 SSD，100GB+）
- IntelliSense 卡死：删掉项目目录下 `.vs` 里的 `ipch` 缓存后重载

## UE C++ 有哪些区别于标准 C++ 的核心概念

UE C++ 不等同于标准 C++：UE 在标准 C++ 之上加了一层反射系统、内存管理和框架类。

### 反射系统

C++ 编译后类型信息几乎被抹掉，UE 靠 UHT（Unreal Header Tool）在编译前扫描头文件里的宏，生成 `*.generated.h` / `.gen.cpp`，把类型信息"补回来"，从而支持序列化、垃圾回收、编辑器面板、蓝图调用、网络复制。

常用宏：

| 宏 | 作用 |
|---|---|
| `UCLASS()` | 标记类，让引擎/蓝图识别 |
| `USTRUCT()` | 标记结构体 |
| `UPROPERTY()` | 标记成员变量（暴露到编辑器/蓝图、防 GC 误删）|
| `UFUNCTION()` | 标记成员函数（可被蓝图调用等）|
| `GENERATED_BODY()` | 每个 UE 类体首行必写，插入生成代码 |

### 命名前缀约定

- `A` → 继承自 **AActor**，可直接放进场景（如 `AMyCharacter`）
- `U` → 继承自 **UObject**，不能独立进场景，多作组件/对象（如 `UMyComponent`）
- `F` → 普通结构体/类（如 `FVector`、`FMyData`）
- `E` → 枚举　`T` → 模板（如 `TArray`、`TMap`）
- `I` → 接口

### 内存管理：UObject 不使用 new/delete

- **UObject 不用 `new/delete`**，由引擎 GC 管理。
- 创建对象：`NewObject<T>()`（普通对象）、`CreateDefaultSubobject<T>()`（构造函数里建组件）、`SpawnActor<T>()`（生成 Actor）。
- 只要被 `UPROPERTY()` 标记引用，就不会被 GC 误回收。
- 容器用 UE 版：`TArray`（类似 vector）、`TMap`、`TSet`，而非 `std::`。

### 对象生命周期

- **构造函数**：只初始化 CDO（类默认对象模板），仅放本地数据/静态资产加载
- **BeginPlay()**：实例进场景后的初始化（初始位置、绑定事件）
- **Tick()**：每帧逻辑
- **BeginDestroy()**：清理（不是析构函数，销毁时机由引擎定）

### 模块与插件

- **模块（Module）**：独立代码块，项目自带一个主模块，源码分 `Public/`（对外头文件）和 `Private/`（内部实现）。
- **插件（Plugin）**：可含多个模块+资源，可复用、分发。
- 构建配置由 `*.target.cs` / `*.Build.cs` 描述，UBT（UnrealBuildTool）负责编译。

### 蓝图与 C++ 的关系

推荐 **"C++ 定义骨架，蓝图填细节"**：C++ 写高性能逻辑并暴露属性/函数，蓝图继承后配资源、调数值。改资源不用重编译 C++，迭代快。

## UE C++ 项目的日常开发流程是怎样的

### 新建项目与生成工程文件

1. 通过 Epic Launcher 安装 UE，新建项目时选择"C++"模板；也可以先建蓝图项目，之后在编辑器里用 `工具 → 新建 C++ 类`（Add C++ Class）添加代码，编辑器会自动把项目转成代码项目并生成模块。
2. 生成工程文件：蓝图项目转 C++ 时，UE 会自动生成 `.sln`；或者右键 `.uproject → Generate Visual Studio project files`。

### 添加类

用编辑器的 C++ 类向导（或 VS 的 UE Tools）选择父类（Actor / Character / ActorComponent / GameModeBase 等），自动生成配好宏的 `.h` / `.cpp`。

### 编写代码与编译

在 VS 里打开 `.sln`，修改 `.h`/`.cpp`。UE 的反射宏（`UCLASS`、`UPROPERTY`、`UFUNCTION`）由 UHT 在编译前扫描一遍并生成 `*.generated.h`。

三种编译方式：

- **编辑器内**点"Compile"按钮
- **VS 里** Build（可 F5 调试）：在 VS 顶部下拉选择配置，然后 `生成 → 生成解决方案`
- **Live Coding**：`Ctrl+Alt+F11`，编辑器开着也能改 `.cpp` 函数体（Windows）

构建配置：

| 配置 | 用途 |
|---|---|
| **Development Editor**（`DevelopmentEditor`） | 日常开发默认，能在 Unreal Editor 里看到改动；默认的编辑器调试配置 |
| **DebugGame Editor**（`DebugGame`） | 引擎优化过、游戏模块不优化，游戏代码可调试，调 C++ 逻辑用这个 |
| **Debug** | 引擎和游戏都不优化、都带符号，最慢但最好调试，一般不用 |
| **Shipping** | 发布包，无调试符号 |

> 用 Debug/DebugGame 配置编译后，从编辑器启动要加 `-debug` 参数；未烘焙配置加 `-game`。

### 热重载与 Live Coding

- **Hot Reload（热重载）**：老旧机制，容易搞坏蓝图/资源，官方已视为遗留功能，不推荐。
- **Live Coding**：4.22+ 的替代方案，更安全，但仍有局限：
  - 改 `.cpp` 普通函数实现 → Live Coding 可靠
  - 改 `.h`（涉及 UCLASS/UPROPERTY/UFUNCTION 等宏的签名），或新增类、`USTRUCT`/`UENUM` → Live Coding 不支持（对结构变更支持有限），需要关闭编辑器后全量编译再打开
  - 改构造函数 → 关编辑器重编（CDO 不会热更新）
  - 改默认值 → Live Coding 对 `.cpp` 构造函数里赋的默认值不刷新已有实例；改 `.h` 里的 `UPROPERTY` 默认值会立即生效，否则需要重启编辑器

### 运行与调试

三种方式，按场景选择：

- **Live Coding（最快）**：编辑器开着的时候，改完 C++ 直接按 `Ctrl+Alt+F11`，热编译进当前进程，不用重启编辑器。PIE 运行中也能用
- **VS 附加编辑器进程**：VS 的 UE 工具栏里有"快速附加"下拉，选择 `UnrealEditor.exe`，然后正常打断点、F5
- **从 VS 直接启动**：把 UnrealEditor 设为启动项目，带 `.uproject` 参数运行，命中断点后调用栈里能看到蓝图帧

调试建议：在 VS 里用"附加到进程"或 F5 启动，关掉"仅我的代码（Just My Code）"，可以断点进 C++，配合 UE Tools 还能看蓝图引脚值。

### 完整迭代闭环

```
改 C++ 代码 → 编译(优先关编辑器全量编 / 或 Live Coding)
   → 回编辑器 → 蓝图继承/配置 → 运行测试(PIE) → 调试(VS断点)
```

### 打包

`编辑器菜单 → 平台 → Windows → 打包`，或者命令行运行 `RunUAT.bat BuildCookRun -project=... -platform=Win64 -configuration=Shipping`。

### 开发流程中的常见问题

- **"Project is out of date" 一直弹**：VS 误判，勾掉"不再显示"点否即可
- **Debug 配置报"No Debugging Information"**：因为 UE 自带编辑器 exe 是 Development 编的，正常现象，游戏代码照样能断
- **VSCode 打不上断点**：多半是没配 `compile_commands.json`，或符号路径没有指到 `Intermediate/Build/Win64/xxx/Development/*.pdb`

入门最省事的组合：Windows + VS2022 + Development Editor 配置 + Live Coding（改代码后按 Ctrl+Alt+F11）+ 需要细调时附加编辑器打断点。熟悉之后可以换 Rider 提效，或者用 VSCode 做轻量跨平台开发。

### 入门学习顺序

1. 先跑通环境：建一个 C++ 第三人称模板项目，成功编译运行
2. 吃透反射宏、命名前缀和 UObject 生命周期（这是地基）
3. 练习"C++ 写逻辑 / 蓝图调参"的协作模式
4. 再深入模块、插件、网络复制、GC 内存等进阶主题

## UE 提供哪些调试手段，分别如何使用

> 相关的调试说明基于以下前提：UE 5.0、C++ 工程、编辑器内 Play 与独立运行两种运行方式、VS 断点已可用。带 `*` 的命令或操作没有在示例工程中实际使用过，以官方文档为准。
>
> 示例工程为 [ThirdPersonDemo](demo/ThirdPersonDemo/ThirdPersonDemo.uproject)，取自 UE 5.0 自带的「Third Person（C++）」模板：`.uproject` 声明一个 Runtime 模块 `TP_ThirdPerson`，Game 与 Editor 两个 Target 分别由 `ThirdPersonDemo.Target.cs`、`ThirdPersonDemoEditor.Target.cs` 描述；GameMode 为 `ATP_ThirdPersonGameMode`，默认 Pawn 设为蓝图角色 `BP_ThirdPersonCharacter`；角色类为 `ATP_ThirdPersonCharacter`，继承 `ACharacter`；默认关卡为 `Content/ThirdPerson/Maps/ThirdPersonMap`。下文提到的"示例工程"均指它。

### 调试工具入口速查

| 工具 | 在哪 | 主要用途 |
|---|---|---|
| 日志窗口（Output Log） | 菜单 Window → Output Log | 看报错、执行控制台命令 |
| 日志文件 | `Saved\Logs\<工程名>.log` | 崩溃后回看，时间戳是世界时 |
| 控制台 | 运行画面里按 `~`（反引号） | 执行引擎命令，以及工程自己注册的控制台命令 |
| 详情面板（Details） | 选中资产或 Actor 后 | 改参数 |
| 视口左上角下拉菜单 | 视口内 | 切换显示模式、显示开关 |
| Visual Studio 断点 | 调试 → 附加到进程 → 选 `UnrealEditor.exe` | 跟 C++ 代码 |
| RenderDoc | 见「抓帧分析」一节 | 抓一帧，逐个绘制调用检查 GPU 数据 |
| Unreal Insights | 见「性能统计与分析」一节 | 分析每帧耗时 |

### C++ 调试：断点与调试器

- 编辑器里点 Play 时，断点照常生效；编辑器工具栏的暂停按钮也能让 VS 中断。
- 断点可以下在渲染线程的代码上，但断下来后整个程序都会停住，不会只有渲染线程停。
- 想知道一个函数的调用时机，在函数第一行下断点，查看 VS 的"调用堆栈"窗口。
- C++ 用 Visual Studio/Rider 打断点单步；启动参数 `-WaitForAttach` 让进程等调试器挂上再运行（调试启动流程必用）。所有配置（含 Shipping）只要有符号（pdb）都能调试。

### 日志

- 代码里用 `UE_LOG(LogTemp, Warning, TEXT("..."))` 打印，严重程度从低到高是 `Verbose`、`Log`、`Display`、`Warning`、`Error`。
- `UE_LOG` 按 Log Category 分类并配合 Log Category 开关控制输出，比无脑用 Print String 更有效。蓝图侧使用 Print String 时，善用 Key 字段去重叠，避免刷屏。
- Output Log 右上角可以按关键字和严重程度过滤。
- 崩溃报告和调用栈会出现在日志文件里，另外 `%LOCALAPPDATA%\CrashReportClient\Saved\Logs\` 下也有崩溃时的日志副本。

### 对象与内存检查

- UE 会自动回收不被引用的对象。用 C++ 指针长期持有的对象必须标成 `UPROPERTY`，否则会被回收，再次访问就会崩溃。
- `obj list` 列出所有 UObject，`obj list class=Texture2D` 列出当前存在的某类对象；`obj dump` 打印对象的全部 UPROPERTY；`obj refs <对象名>` 查看谁引用了它（用于排查对象为什么没有被 GC 回收，是查内存泄漏的工具）；`obj gc` 手动触发一次回收。其中 `obj list`、`obj refs`、`obj gc` 适合检查对象是否被意外回收*。

### 控制台的打开方式与控制台变量的用法

**打开方式**

- 游戏运行画面里按 `~`（反引号，Esc 下面的键）。示例工程的 [Config/DefaultInput.ini](demo/ThirdPersonDemo/Config/DefaultInput.ini) 中有 `+ConsoleKeys=Tilde`，对应的就是这个键。
- 编辑器里也可以在 Output Log 底部的 Cmd 输入框里输入。

**控制台变量的用法**

- 任意 cvar 支持三种用法：`cvarname value`（设值）、`cvarname`（查当前值）、`cvarname ?`（查帮助）。渲染相关的大多以 `r.` 开头。
- 查找变量：`DumpConsoleVars` 或使用控制台输入时的自动补全。
- 常用开关：`show <flag>` 切换某显示标志（输入 `show` 列出全部）；`showflag.Bloom 0` 等直接用 cvar 关闭特性；`r.Shadow.*`、`r.SSR.MaxRoughness`、`r.ScreenPercentage` 等按需调整。

**工程自己注册的命令**

示例工程没有注册任何自定义控制台命令，下面说明需要扩展时的通用做法：

- 注册方式：在模块的 C++ 代码里用 `FAutoConsoleCommand`（注册命令）、`FAutoConsoleVariable`（注册带值的变量），或者通过 `IConsoleManager` 的 `RegisterConsoleCommand`、`RegisterConsoleVariable` 注册；建议集中放在一个源文件里，并给命令加统一前缀，避免与引擎命令重名。
- 用法：注册之后在控制台里的用法与引擎命令完全一致（`命令 参数` 设值、`命令` 查当前值、`命令 ?` 查帮助），输入时的自动补全也会列出它们。
- 检查是否注册成功：在控制台执行 `DumpConsoleCommands`，在输出里搜索自己的命令名。

这类命令的价值在于把运行时可以调整的参数做成开关：改一个变量、看一次画面变化，不必重启编辑器，后文"圈定问题范围"的流程大量依赖这一点。

**引擎自带命令**

| 命令 | 作用 |
|---|---|
| `viewmode unlit`、`viewmode wireframe` | 切到无光照、线框显示 |
| `viewmode lightcomplexity`、`viewmode shadercomplexity`、`viewmode lodcoloration`、`viewmode quad_overdraw` | 排查光照叠加、着色器开销、LOD 选择、像素重复绘制* |
| `ShowFlag.Fog 0`、`ShowFlag.PostProcessing 0`、`ShowFlag.SkyAtmosphere 0` | 临时关闭某个渲染特性，确认问题是否来自它 |
| `ToggleDebugCamera` | 切换到自由调试相机，用 WASD 加鼠标右键飞行，会显示所指对象的名字*；可配合 `Teleport` 传送、`ToggleDisplay`（Backspace）一键隐藏 HUD 截图 |
| `Pause`、`Slomo 0.1` | 暂停（暂停逻辑但继续渲染）、慢放（如 `slomo 0.01` 放慢时间，用于分析瞬时现象） |
| `FreezeRendering` | 冻结画面渲染，游戏逻辑继续* |
| `Screenshot`、`HighResShot 1920x1080` | 截图，存到 `Saved/Screenshots` |
| `t.MaxFPS 30`、`r.VSync 0` | 限制帧率、关垂直同步 |
| `ListTextures`、`InvestigateTexture <贴图名>` | 列出运行时全部贴图及其状态* |
| `recompileshaders changed`（Ctrl+Shift+.） | 热重载 `.usf`，改着色器源码后增量重编译*；配合 `r.ShaderDevelopmentMode 1` 开详细编译日志，`r.DumpShaderDebugInfo 1` 导出 shader 调试信息 |
| `DumpConsoleCommands` | 列出全部可用命令* |

**控制台变量的保存**

- 控制台里输入只对本次运行有效。
- 要长期生效，写进 `Config/DefaultEngine.ini`，例如示例工程的 [Config/DefaultEngine.ini](demo/ThirdPersonDemo/Config/DefaultEngine.ini) 中有：

```ini
[/Script/Engine.RendererSettings]
r.Shadow.Virtual.Enable=1
```

- 也可以写进 `ConsoleVariables.ini`（`cvarname=value`）。
- 启动时用 `-ExecCmds="r.VSync 0, stat unit"` 参数也可以设置多条*。

### 性能统计与分析

- `stat unit`：屏幕显示每帧的总耗时（Frame）、游戏线程耗时（Game）、绘制提交耗时（Draw）、GPU 耗时，谁最大谁就是瓶颈。Game 高 = 逻辑/蓝图/AI/Tick；Draw 高 = 可见图元/绘制调用/动态阴影太多；GPU 高 = 像素着色/光照/后处理/分辨率过重。
- `stat fps`：只看帧率帧时。
- `stat unitgraph`：趋势图，查看卡顿尖峰。
- `stat slow 0.01 10`：抓超过 10ms 的卡顿，定位 hitch。
- `stat RHI`：绘制调用次数（性能大户）、图元数量、显存相关统计。
- `stat game`、`stat streaming`、`stat SceneRender`：分别查看游戏逻辑、贴图流送、场景渲染的开销。
- `profilegpu`（Ctrl+Shift+;）：GPU 各 pass 的耗时，查看阴影、光照、后处理中哪一项开销大。
- Unreal Insights：录制 trace，精确到函数/线程的耗时分析，是深度性能剖析的首选。启动参数加 `-trace=frame,cpu,gpu,log` 记录跟踪数据*，用 `Engine\Binaries\Win64\UnrealInsights.exe` 打开。它能看到每一帧里游戏线程和渲染线程各自的时间花在哪里。

### 视口显示模式与 Show Flags

- **View Modes 菜单**（视口左上角下拉菜单）：Lit / Lighting Only / Detail Lighting / Light Complexity（光照复杂度，越暗越好）/ Shader Complexity / Wireframe 等。对应的命令形式为 `viewmode unlit`、`viewmode wireframe`、`viewmode lightcomplexity`、`viewmode shadercomplexity` 等。
- **Show 菜单 / Show Flags**：逐项关掉 Dynamic Shadows、Distance Field Shadows、Contact Shadows、SSR、AO、PostProcessing 等，一个一个关，观察问题随哪个开关消失，就能锁定是哪个系统在画。命令形式为 `ShowFlag.Fog 0`、`ShowFlag.PostProcessing 0`、`ShowFlag.SkyAtmosphere 0` 等。
- 阴影专用：`r.Shadow.VisualizeCSMOverlay 1` 给级联着色；VSM 项目用 `View Modes → Virtual Shadow Map → Shadow Casters` 查看谁在投影。
- `Vis` / `VisualizeTexture`：直接查看 GBuffer、各种渲染目标的内容（查颜色/法线/深度异常必备），可用来排查"整块纯白"这类问题。

### 编辑器中修改参数

**参数存在哪里**

- 类默认值：这个类所有实例共有的初始值。C++ 类的默认值来自代码里的初始值。
- 实例值：只在当前关卡里选中某个 Actor 后，在 Details 面板里修改的值。
- C++ 用 `UPROPERTY` 里的说明符控制哪里能改：`EditAnywhere` 两处都能改，`EditDefaultsOnly` 只能改类默认值，`VisibleAnywhere` 只能看不能改，`Transient` 不保存到关卡。

**示例工程的情况**

- GameMode 这类 Actor 不是手动放进关卡的，而是由引擎在运行时生成，参数读的是类默认值，所以关卡里选中不到它们来修改。示例工程的默认 GameMode 在 `Config/DefaultEngine.ini` 里通过 `GlobalDefaultGameMode` 指定为 `ATP_ThirdPersonGameMode`。
- 想在编辑器里修改这类参数，或者换成自己的 GameMode，可以建一个蓝图子类，再在 World Settings 的 Game Mode Override 里指定它*。
- 角色的移动速度、跳跃高度、相机臂长度等参数在 [TP_ThirdPersonCharacter.cpp](demo/ThirdPersonDemo/Source/TP_ThirdPerson/TP_ThirdPersonCharacter.cpp) 的构造函数里用代码设置，修改代码里的初始值最直接；模板注释也提示，这类数值可以直接在角色蓝图 `BP_ThirdPersonCharacter` 的 Details 面板里调整，不必重新编译 C++。

**确认改动是否生效**

- 资产改完要保存。
- 查看日志：贴图导入或重新加载时会打印类似 `Building textures: <资产路径> (RGBA16F, 1024X1024)` 的一行，括号里就是实际格式。
- 注意由代码重新生成或重新导入的资产会覆盖手工修改。如果工程里有重建资产的脚本或命令，运行前先确认手工改动是否需要保留。

**Call in Editor**

给函数开 `CallInEditor`，会在 Details 面板生成按钮，可以随时手动触发来测试。

### Play 的运行方式与按键

| 方式 | 操作 | 用途 |
|---|---|---|
| 编辑器内 Play | Alt+P | 最常用，断点和控制台都可用 |
| 独立运行 | Play 按钮右侧下拉 → Standalone Game | 排除编辑器环境带来的差异 |
| 命令行运行 | `UnrealEditor.exe -Project="demo/ThirdPersonDemo/ThirdPersonDemo.uproject" -game -windowed -resx=1280 -resy=720 -abslog=<日志路径>` | 可重复、便于自动化，日志写到指定文件 |

Play 状态下常用按键：`Shift+F1` 放出鼠标，`Esc` 停止，`F8` 在"控制角色"和"自由编辑相机"之间切换。切到自由相机后可以在 Outliner 里选中运行中的对象，在 Details 里查看实时数值。

### 材质调试

**材质编辑器内**

- 左侧预览窗口查看结果。
- 菜单 Window → Platform Stats 查看指令数和贴图采样次数。
- 编译错误列在材质编辑器的消息面板里，改完节点后错误不会自动消失，需要查看这里。
- 在某个节点的输出引脚上右键选择 Start Previewing Node，预览窗口只显示这个节点及其上游的结果，用来逐节点定位数值在哪一步出错。

**把数值显示出来**

- 材质是 Unlit 时，输出什么屏幕上就是什么。把要查看的量直接接到自发光颜色上，就是最直接的调试输出。
- 小数位数太多时肉眼分不清，用取余或分段函数把数值变成条纹或色块再输出。
- 用 `viewmode` 配合视口的 Buffer Visualization 可以单独查看基础色、法线、粗糙度等中间结果*。

**常见的材质编译错误**

- 采样器类型不匹配：贴图是浮点数据时，采样节点的 Sampler Type 必须选 Linear Color。
- 集合参数无效：`UMaterialParameterCollection` 的参数必须设置 `ParameterId`。
- 缺少默认贴图：贴图参数必须指定默认贴图，否则材质无法编译。

**深入到着色器和 GPU**

- 修改 `.usf` 着色器源码后，按 `recompileshaders changed` 的方式重编译*。
- 更细的检查用 RenderDoc 抓帧。

### 纹理调试

**格式由什么决定**

- 纹理的像素格式由 Compression Settings 决定，编辑器里不能直接选择像素格式。
- 常见对照关系如下，实际格式以日志为准：

| Compression Settings | 得到的格式 | 适用 |
|---|---|---|
| HDR | RGBA16F | 浮点数据 |
| Vector Displacementmap | 8 位 | 只适合 0 到 1 的数据 |
| Normalmap | 法线压缩格式 | 法线贴图 |

- 编辑器里选不到 RGBA32F，这种格式只能用 C++ 创建。
- 数据贴图要关闭 sRGB，否则数值会被伽马曲线改变。

**怎么确认格式**

- 查看日志里的 `Building textures` 一行。
- 双击打开纹理编辑器，左上角可以只查看 R、G、B、A 单个通道。
- 5.0 的纹理编辑器读不出单个像素的数值。需要精确数值时，用 C++ 读回，或者用 RenderDoc，或者直接用脚本检查源文件。

**其他检查点**

- 运行时由 C++ 读取的小贴图（例如查找表）要打开 Never Stream，否则内容可能还没加载。
- 离线验证源数据：贴图显示不对时，先用能读取该格式的工具直接读取源文件（例如用 Python 的 OpenEXR 模块读取 `.exr`），确认各通道的含义和范围，再与 UE 里的导入结果对照。

**用 C++ 创建纹理的规则**

- 声明的像素格式必须与实际写入的字节数一致。
- 创建后必须调用 `UpdateResource()`，否则 GPU 资源不存在。
- 更新贴图的 `UpdateTextureRegions` 所接收的区域参数会被异步读取，不能传栈上临时变量的地址。

### 蓝图、Gameplay 与 UI 调试工具

- **蓝图调试器**（Tools → Debug → Blueprint Debugger）：单步、下断点、查看引脚实时值，是蓝图侧"追进代码"的工具。
- **蓝图断点**：在蓝图节点上按 F9 下断点，需要先在蓝图编辑器工具栏启用调试，并选择调试的目标实例。程序执行时，经过的连线和引脚会高亮显示，可以直观看出执行到了哪一步。监视（Watch）窗口可以实时查看变量值，调用堆栈窗口可以查看这个节点是从哪里被调用的。
- **蓝图断点不命中的常见原因**：没有启用调试、蓝图有编译错误、运行的是另一个实例。
- **C++ 父类**：蓝图的父类是 C++ 类时，在 C++ 函数里下断点同样有效。
- **蓝图异常自动中断**：在 Editor Preferences 里开启 Blueprint Break on Exceptions，空引用等异常会当场断下。
- **Visual Logger（可视记录器）**：记录 Actor 状态并在时间轴上回放（`UE_VLOG` 宏采集），专治偶现、难复现的 bug，录下来后拖到出错的那一帧慢慢查看。
- **Gameplay Debugger（GDT）**（撇号键 `'` / `EnableGDT`）：运行时叠加显示 AI/行为树/黑板/EQS/感知/NavMesh 等数据，是调试 AI 的首选。
- **Widget Reflector**（Ctrl+Shift+W）：排查 UI 布局、断层问题。

示例工程的移动、跳跃、视角等逻辑都在 C++ 里，角色蓝图 `BP_ThirdPersonCharacter` 只负责配置骨骼网格体和动画蓝图，因此用不上蓝图断点；如果自己的工程大量使用蓝图，上面这些调试操作就是日常工具。

### 渲染目标读回与抓帧分析

**读回渲染目标的数值**

- 如果画面来自 SceneCapture（场景捕获），结果会存放在一个 Render Target 里；读回之前先约定每个通道的含义，后续检查数值时才有依据。
- 示例工程没有读回渲染目标的代码。需要时可以用 C++ 把 Render Target 读回并保存成文件，建议浮点数据、显示图、当时的参数分别保存，便于事后对照。
- 保存浮点数据时注意文件格式：OpenEXR 与 Radiance HDR 是两种不同的 HDR 格式，读取时要选支持该格式的库。
- 用读回的数据可以区分两类问题：读回的数值正确但屏幕不对，问题在显示环节；读回的数值本身就不对，问题在场景或材质。

**抓帧分析（RenderDoc）**

- RenderDoc 可以抓下某一帧，逐个查看绘制调用、顶点数据、像素着色器的输入输出和贴图内容。
- Epic 提供了集成插件，按官方文档安装后，可以在编辑器启动时附加。

### 官方资料

官方文档总入口：https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-5-0-documentation
建议在站内搜索下面的标题。文档站对不存在的地址也返回正常页面，所以链接以标题检索为准。

| 主题 | 文档标题 |
|---|---|
| 开发环境与断点 | Setting Up Visual Studio Development Environment for C++ Projects in Unreal Engine |
| 热更新 | Live Coding in Unreal Engine |
| 日志 | Logging in Unreal Engine |
| 控制台 | Console Variables in Unreal Engine、Console Manager in Unreal Engine |
| 性能统计 | Stat Commands in Unreal Engine |
| 性能分析 | Unreal Insights Overview、Trace in Unreal Insights |
| 抓帧 | Using RenderDoc with Unreal Engine |
| 蓝图调试 | Blueprint Debugging Overview、Debugging with Breakpoints in Unreal Engine |
| 材质 | Introduction to Materials in Unreal Engine、Material Properties in Unreal Engine、Material Editor UI Reference in Unreal Engine |
| 纹理 | Textures in Unreal Engine |
| 运行设置 | Play In Editor Settings in Unreal Engine |
| 显示模式 | View Modes in Unreal Engine |

## 如何通过修改参数并观察变化来圈定问题范围

UE 官方推荐的调试哲学是"先现象、后定位、再深入代码"，对应一条"黑盒 → 灰盒 → 白盒"的递进路径：先用外部手段改动参数观察现象（黑盒），逐步缩小范围（灰盒），最后追到具体代码（白盒）。其通用内核是"改一个变量 → 观察变化 → 变量收敛 → 定位元凶"；核心原则是：不靠猜测，动手测量，改一个变量观察一个变量，让范围单调收敛。

### 调试入口的分类

| 调试动作 | UE 里的正式手段 | 主要用途 |
|---|---|---|
| 用控制台命令修改参数、查看性能 | **控制台变量（cvar）/ 控制台命令 / `stat` 系列** | 性能定位、开关渲染特性、改运行参数 |
| 在编辑器 UI 里修改光照、投影 | **视口 View Modes + Show Flags 菜单** | 视觉/渲染问题定位 |
| 选中 Actor 修改 Details | **细节面板（Details）+ 实时属性热改** | 内容/参数级问题定位 |
| 追进代码修改或查看 | **IDE 断点 + 日志 + 单步** | 根源定位与修复 |

### 调试的基本原则

1. **分层排查，一次只动一层。** 以示例工程为例，从按键到画面要经过的链路是：
   按键映射（`Config/DefaultInput.ini`）→ 输入绑定（`ATP_ThirdPersonCharacter::SetupPlayerInputComponent`）→ 角色逻辑（移动、跳跃）→ 相机（`CameraBoom`、`FollowCamera`）→ 场景渲染（几何体、光照、后处理）→ 屏幕显示。
   哪一层出错，就只验证哪一层的输入和输出。
2. **看数值，不看肉眼。** "画面是白的"不足以定位，"某个中间量的数值全是 NaN"才能定位。凡是中间结果能导出的，都导出来用脚本检查。
3. **先读日志和断言，再改代码。** 崩溃时弹出窗口或日志里的第一条断言信息通常就是根因，先把它读完整再动手。
4. **缩小复现环境。** 编辑器里 Play 会出问题，就用独立运行再试一次，确认问题是否只存在于编辑器。
5. **用断点的调用栈回答"谁在什么时候调用了它"。** 不熟悉引擎时，这比读源码快得多。
6. **永远先测量，再动手。** 不凭直觉优化。

### 性能问题的测量原则

- 用毫秒（ms）衡量，不要用 fps。
- profiling 时尽量用独立进程（Standalone）而非编辑器，编辑器本身有开销噪声。
- 关闭 VSync（`r.VSync 0` / `-NoVSync`），否则会被锁在 30/60fps 干扰判断。
- 先用 `stat unit` 确定瓶颈在哪一根线程，再用 `profilegpu`、Unreal Insights 等工具深入。

### 追进代码阶段的常用手段

1. **从现象反查代码**：控制台命令名、draw event 名在 VS 里用 Find in Files 直接定位到实现（例如渲染从 `FDeferredShadingSceneRenderer::Render` 入手）。
2. **二分/隔离法**：关掉一半特性，查看问题是否还在，再对有问题的那一半继续二分。这与"改一个观察一个"是同一思路的系统化版本。
3. **最少复现 + 对照**：构造一个最小可复现场景（干净关卡、关掉无关系统），和正常案例做 A/B 对照。
4. 日志分级、IDE 断点、`obj` 系列命令、Call in Editor 等工具的用法见「UE 提供哪些调试手段，分别如何使用」一节。

### 标准调试流程

```
① 复现 & 稳定场景   —— Pause / Slomo 让现象可控，记录复现步骤
② 看类/定位方向      —— 性能问题: stat unit 定线程; 视觉问题: View Mode/Show Flag 定系统; 逻辑问题: 日志/蓝图调试器
③ 二分收敛范围       —— 逐个开关特性(cvar/show)、逐个改 Details 参数，观察现象随哪个变量变化
④ 深入取证           —— 偶现→Visual Logger 回放; AI→GDT; 渲染→profilegpu/Vis; 绘制→stat rhi
⑤ 追进代码           —— 断点单步 / UE_LOG / obj refs / Find in Files 反查
⑥ 修复 & 验证        —— 改完回到 ② 用同一场景对比 ms 与现象，确认无回归
```

在此基础上，三类问题各有提效重点：性能问题用 `stat unit`/`profilegpu`/Insights 先确定线程与瓶颈；视觉问题用 View Mode + Show Flag 二分定位是哪个渲染系统；逻辑问题用蓝图调试器 / Visual Logger / Gameplay Debugger。

### 示例工程的分阶段排查顺序

以示例工程 ThirdPersonDemo 为例，出现问题时按下面的顺序逐阶段确认，每一阶段都通过再进入下一阶段：

1. **工程能否打开**：关卡 `ThirdPersonMap` 能在编辑器里正常打开，也能通过独立运行（Standalone Game）启动，Output Log 里没有加载失败的报错。
2. **模块是否正确加载**：启动时没有弹出"模块缺失或与引擎版本不匹配"的提示，说明 `TP_ThirdPerson` 模块已经编译并被加载。
3. **代码是否被调用**：用 `UE_LOG` 在 `ATP_ThirdPersonGameMode::ATP_ThirdPersonGameMode` 或角色类的 `Tick` 中打印一行日志，确认代码被调用。示例工程的角色类默认没有重写 `Tick`，需要自行添加。
4. **输入是否正常**：确认 `ATP_ThirdPersonCharacter` 的移动、跳跃、视角输入正常；不正常时在 `SetupPlayerInputComponent` 的绑定处下断点，对照 `Config/DefaultInput.ini` 里的映射名称。
5. **渲染与性能是否正常**：用 `stat unit`、`stat fps`、`stat RHI` 查看每帧耗时与绘制情况，用 `profilegpu` 查看 GPU 各 pass 的耗时，用 `viewmode` 和 `ShowFlag` 逐个关闭渲染特性。
6. **配置是否生效**：修改 `Config/DefaultEngine.ini` 中的通用设置（例如 `r.Shadow.Virtual.Enable`）后重启编辑器，观察画面变化，确认配置文件确实被读取。

### 示例工程常见问题对照表

| 现象 | 根因 | 定位手段 |
|---|---|---|
| 启动时提示模块缺失或与引擎版本不匹配 | `TP_ThirdPerson` 模块未编译，或编译所用引擎与当前打开的引擎不一致 | 查看启动弹窗与 `Saved/Logs` 下的日志，重新生成工程文件并编译 |
| 运行后角色不动、不能跳或视角不受控 | 按键映射名称与 `SetupPlayerInputComponent` 里绑定的名称不一致 | 在绑定处下断点，对照 `Config/DefaultInput.ini` 里的 `ActionMappings`、`AxisMappings` |
| 运行后没有生成第三人称角色 | GameMode 的 `DefaultPawnClass` 没有找到蓝图类 | 在 `ATP_ThirdPersonGameMode` 构造函数里检查 `FClassFinder` 使用的资产路径 |
| 材质编译失败 | 采样器类型、参数 ID、默认贴图未设置 | 材质编辑器消息面板 |
| 贴图数值被截断到 0 到 1 | 压缩设置选成了 8 位格式 | 日志里的格式，改用 HDR |
| C++ 创建的贴图不显示 | 创建后没有调用 `UpdateResource()`，GPU 资源不存在 | 用读回的数据与屏幕画面对比 |
| 帧率低但不知道瓶颈在哪 | 没有先确定瓶颈在哪一线程 | `stat unit` 定线程，再用 `profilegpu`、Unreal Insights 深入 |

### 注意事项

- **别在 Debug 配置下测性能**，用 Development；Shipping 最快但默认裁掉控制台/`stat unit`，需要时得手动开启。
- **编辑器里测不准**：内容浏览器开着都会增加渲染开销，性能结论以 Standalone/打包后为准。
- **`show` 隐藏 ≠ 省性能**：有些特性（如粒子）隐藏了仍在 Tick 模拟，要真正节省性能得用 `fx.FreezeParticleSimulation` 之类的命令。
- 很多调试视图 **Shipping 包里没有**（依赖 debug view mode），要在带调试功能的构建里使用。

## 掌握断点调试、反射系统和模块化 DLL 之后，如何深入 UE C++ 图形方向

在已经能够用断点单步调试（意味着可以对任何引擎源码就地求证，而不是靠猜测）、理解反射系统以及模块化 DLL 与单体（monolithic）单 exe 这两种代码组织方式之后，深入图形方向还缺少两类知识："哪些类负责什么"的类地图，以及"一帧如何流动"的帧流程。C++ 图形方向开发的本质是与渲染器源码打交道：添加自定义 Pass、编写 Global Shader / Compute Shader、用 RDG 组织、必要时修改渲染管线。图形方向适合采用"读官方概述 → 抓帧找入口 → 断点看栈 → 自己写一个最小 pass"的实证式路径，下面按"从外到内、层层下钻"的顺序展开，每一层都列出要看的文档、要读的代码、要做的 demo 以及使用的手段。

### 一帧的图形流程总览

GT 侧的主循环是 `FEngineLoop::Tick → GEngine->Tick → UWorld::Tick`。图形方向需要补充的是这一帧结束后如何变成像素。下面的总图是后续各类的挂载点：

```
GT:  UWorld::Tick 跑完（Actor/Component 逻辑）
  │   └─ 组件改动 → 标记 SceneProxy 脏 / ENQUEUE_RENDER_COMMAND 投给 RT
  ▼
RT: FDeferredShadingSceneRenderer::Render(GraphBuilder)   ← 图形方向的总入口
  │   ├─ InitViews / ComputeViewVisibility   （可见性剔除）
  │   ├─ PrePass（深度）→ BasePass（写 GBuffer）→ 阴影 → Lighting → 半透明 → 后处理
  │   └─ 全程用 RDG：GraphBuilder.AddPass(...) 然后 GraphBuilder.Execute()
  ▼
RHI 线程: FRHICommandList → 翻译成 vkCmd* / D3D12 → vkQueueSubmit → GPU
```

GT/RT/RHI 三层的关系对应 Vulkan 的 CPU → command buffer → GPU 流程，上图是这一关系在 UE 中的落地。图形开发 90% 的时间花在 RT 那一层（`Renderer` 模块），偶尔下沉到 RHI。

### 先决条件：源码版引擎与图形调试命令

图形方向绕不开修改 Renderer 模块，因此需要：

1. **安装源码版引擎**（GitHub 版，Epic 账号绑定 GitHub 后拉取；5.8 及以前走 github.com/EpicGames/UnrealEngine，5.9+ 使用新仓库）。
2. 构建依靠 **Visual Studio 2022**（勾选"游戏开发/Desktop C++"工作负载）。
3. 掌握图形程序员日常使用的调试命令：
   - `profilegpu`（Ctrl+Shift+;）：查看每个 Pass 的 GPU 耗时，找到 draw event 名后在 VS 里用 Find in Files 反查 C++ 实现；
   - `VisualizeTexture` / `Vis`：可视化任意一个中间 RT（GBuffer、SceneColor、自定义的 Render Target），是排查"整块纯白"这类问题的工具；
   - `recompileshaders changed`（Ctrl+Shift+.）热重载 `.usf`；`r.ShaderDevelopmentMode=1` 开启详细编译日志；`r.DumpShaderDebugInfo=1` 导出 shader 调试信息。

官方《图形编程介绍》明确说明，读代码的最佳入口是 `FDeferredShadingSceneRenderer::Render`：一帧渲染从这里开始，顺着它往下读就是整条管线。

### 官方学习主线与文档清单

官方资料的推荐学习顺序为：① 概念（图形编程介绍、着色器开发、坐标空间）→ ② 最小可用技能（Adding Global Shaders to Unreal Engine）→ ③ 现代写法（渲染依赖图 RDG 与 RDG 编程指南）→ ④ 后处理挂点（后处理、自定义网格 Pass）。

| 文档 | 掌握内容 / 解决什么 |
|---|---|
| ⭐⭐⭐ Threaded Rendering（线程渲染） | GT↔RT 边界、SceneProxy、跨线程命令 |
| ⭐⭐⭐ Mesh Drawing Pipeline（网格体绘制管道）、自定义网格 Pass | 物体→draw call 全链路；新增一个 `EMeshPass` |
| ⭐⭐⭐ Render Dependency Graph（渲染依赖图）、RDG 编程指南 | 现代 pass 的标准写法：用 `FRDGBuilder::AddPass` 组织 Pass、`BEGIN_SHADER_PARAMETER_STRUCT` 声明参数、Compute 用 `FComputeShaderUtils::Dispatch`。新代码一律用 RDG 编写 |
| ⭐⭐⭐ Shader Development（着色器开发）、Plugins 中的 Shader / Adding Global Shaders to Unreal Engine | 自定义 HLSL + C++ 绑定。不靠材质、纯 C++ 写一个 `.usf` 的 VS/PS（`FGlobalShader` + `IMPLEMENT_SHADER_TYPE`），这是"自定义 Pass"的 Hello World |
| ⭐⭐ Graphics Programming Overview（图形编程介绍）、坐标空间 | Pass 顺序、绘制策略、静态/动态渲染路径；渲染线程、场景代理、坐标空间术语 |
| ⭐⭐ 后处理 | 把自己的 Pass 插进后处理链 |
| ⭐⭐ RHI reference（编译配置参考同区） | 何时下沉、Feature Level |
| ⭐ 具体特性深挖：Lumen / Nanite / VSM / Substrate / Path Tracer 技术文档 | 研究某个 UE5 大特性 |

### 游戏线程与渲染线程的边界

这是图形编程最容易写出崩溃 bug 的地方，也是从 gameplay 跨到图形的第一道门槛，需要最先掌握。

**必读文档（官方，短而关键）**：

- **《Threaded Rendering》（线程渲染）**：核心文档。讲清 `UPrimitiveComponent`（GT 拥有）与 `FPrimitiveSceneProxy`（RT 拥有）的镜像关系、为什么 RT 绝不能直接碰 `UObject`、`ENQUEUE_RENDER_COMMAND` 怎么跨线程传数据、`FRenderCommandFence`、`FlushRenderingCommands`。
- **《Graphics Programming Overview》（图形编程概述）**：讲 Pass 顺序、`DrawShared`/`SetMeshRenderState`、`FDrawingPolicy`、动态 vs 静态渲染路径。

**这一层要建立的核心心智**：GT 和 RT 各持一份数据，`RegisterComponent` 时由 GT 构造出一份 `FPrimitiveSceneProxy` 交给 RT，之后 RT 只碰 Proxy、不碰 UObject。"渲染线程落后 GT 一帧"的知识在这里变成具体的编码纪律。

**代码入口**：`Engine/Source/Runtime/Engine/.../PrimitiveSceneProxy.h`（`FPrimitiveSceneProxy` 基类）、`StaticMeshSceneProxy.cpp`。

### 网格绘制管线

这是 UE 渲染的骨架数据流，回答"一个物体怎么变成 draw call"。《Mesh Drawing Pipeline in Unreal Engine》（网格体绘制管道）给出的四级链路是图形开发者的主干记忆：

```
UPrimitiveComponent (GT)
   → FPrimitiveSceneProxy  (RT 表示，提交 FMeshBatch)
   → FMeshBatch            (代理与渲染通道的"解耦层")
   → FMeshPassProcessor    (把 MeshBatch 转成通道相关的 FMeshDrawCommand)
   → FMeshDrawCommand      (★ "与 RHI 之间的接口"，无状态绘制描述)
   → SubmitMeshDrawCommands → RHICommandList → GPU
```

这条链回答了"想让某类物体用特殊方式渲染，该在哪一层动手"：

- 想改**某个组件的渲染表现** → 自定义 `FPrimitiveSceneProxy`（重载 `GetDynamicMeshElements`/`DrawStaticElements`）；
- 想改**某类物体的批次处理/通道逻辑** → 自定义 `FMeshPassProcessor`；
- 想改**最终怎么发 draw call** → 到 `FMeshDrawCommand` / RHI 层。

**代码入口**：`Renderer/Private/MeshDrawCommand*`、`MeshPassProcessor.*`、`StaticMeshSceneProxy.cpp`、`Engine/Private/.../PrimitiveSceneProxy.cpp`。

### RDG、自定义全局 Pass 与自定义 Shader

现代 UE（UE5）编写高级渲染代码几乎都用 RDG，官方的定位是"所有高级渲染代码都应使用 RDG 编写"。

**必读文档**：

- **《Render Dependency Graph（渲染依赖图）》**：把 pass 组织成 `Setup → Compile → Execute` 三阶段，自动处理资源生命周期、屏障转换、并行录制、剔除未使用的 pass。
- **《Shader Development（着色器开发）》**和**《Plugins 中的 Shader / 新建全局着色器并作为插件》**：讲 `FGlobalShader`、`IMPLEMENT_GLOBAL_SHADER`、`BEGIN/END_GLOBAL_SHADER_PARAMETER_STRUCT`（C++ 侧参数结构体如何与 HLSL 对应）、`.ush/.usf` 的放置位置。

**一个自定义全屏 pass 的最小骨架**由四部分组成：

1. 一个 `.usf` 里写 HLSL（`float4 MainPS(...) : SV_Target0`）；
2. 一个 C++ `FGlobalShader` 子类 + 参数结构体；
3. 在某个渲染时机（如 `FDeferredShadingSceneRenderer::Render` 末尾，或 `PostProcess` 阶段）用 `GraphBuilder.AddPass(...)` 注册 pass，在里面调用 `RHICmdList.SetShaderParameters` + `DrawRectangle`；
4. 一个 `ENQUEUE_RENDER_COMMAND` 或 `FSceneViewExtension` 把逻辑挂进帧。

**关键挂载点**：`ISceneViewExtension`（`FSceneViewExtensionBase`）是"不修改引擎源码、以插件/模块形式往帧里插 pass"的官方扩展点，第一手实操应从这里开始，因为它符合模块体系（独立模块、Build.cs 加依赖），不需要重编引擎。

**关键工程细节**（容易出错的区域）：`.usf` 放在 `Engine/Shaders` 或 `Plugin/Shaders`；模块 `LoadingPhase` 要设成 **`PostConfigInit`**，否则报"Shader type was loaded too late"；`Build.cs` 要加 `RHI`、`RenderCore`、`Projects` 依赖。

### RHI 与后端（按需下沉）

这一层知道它在哪、什么时候需要下去即可，不必一开始就钻研：

- **接口**：`Runtime/RHI/Public/RHICommandList.h`（`FRHICommandListImmediate`、`DrawPrimitive`、`SetGraphicsPipelineState`…）、`RHIResources.h`（Buffer/Texture/Shader/PipelineState 的抽象）。
- **后端实现**：`Runtime/VulkanRHI`（`VulkanCommandBuffer.cpp` 是录制 `VkCommandBuffer` 的地方、`VulkanQueue.cpp` 对应 `vkQueueSubmit`）、`D3D12RHI`、`Apple/MetalRHI`。
- **什么时候下到这一层**：要修改/优化底层资源绑定、添加新的 RHI 特性、排查平台相关渲染 bug 时。日常做效果、做 pass 不需要接触。

### 读源码的代码入口

按"能改哪里"分层，越往下越需要源码能力：

```
材质/后处理  →  光照模型(Shading Model)  →  渲染Pass  →  资源&Shader管线
```

按"从外到内"的顺序阅读，不要一开始就钻进 Renderer 的私有目录：

| 层 | 关键文件/类 | 目录 |
|---|---|---|
| 组件(GT) | `UPrimitiveComponent`、`UMeshComponent`、`ULightComponent`；`UPrimitiveComponent::CreateSceneProxy` | `Runtime/Engine` |
| 代理(RT) | `FPrimitiveSceneProxy`、`FStaticMeshSceneProxy`、`FScene` | `Engine/Public` + `Renderer/Private` |
| 帧组织 | `FSceneRenderer`、`FDeferredShadingSceneRenderer::Render`、`InitViews` | `Renderer/Private/SceneRendering.cpp`、`DeferredShadingRenderer.cpp` |
| 可见性 | `ComputeViewVisibility`、`GatherDynamicMeshElements` | `Renderer/Private/SceneVisibility.cpp` |
| 各 Pass | `RenderBasePass`、`RenderLights`、阴影、后处理 | `Renderer/Private/BasePassRendering.cpp` 等 |
| 后处理链 | `AddPostProcessingPasses` | `PostProcess` 目录（自定义后处理效果挂在这里） |
| 绘制链 | `FMeshDrawCommand`、`FMeshPassProcessor`、`SubmitMeshDrawCommands` | `Renderer/Private/` |
| RDG | `RenderDependencyGraph.h`、`FRDGBuilder`、`AddPass` | `Runtime/RenderCore/Public`（`RenderGraphBuilder.h`） |
| Shader 框架 | `FGlobalShader`、`FShaderParameterMacros` | `Runtime/RenderCore`、`ShaderCore` |
| RHI | `RHICommandList.h`、`RHIResources.h` | `Runtime/RHI/Public` |
| 后端 | `VulkanCommandBuffer.cpp`、`VulkanQueue.cpp` | `Runtime/VulkanRHI/Private` |
| 进阶系统 | Nanite、Lumen、VirtualShadowMaps | 各自一个子目录 |

**主循环衔接**：`RenderViewFamily_RenderThread`（调用 `SceneRenderer->Render(GraphBuilder)`，然后 `GraphBuilder.Execute()`）就是 GT 交棒给 RT 的位置，断点可以从它一路跟到 `BasePass`。

### 练习项目：从看懂到会用

只读不写无法真正掌握，图形方向进步最快的方式是做一串递进的小目标，每个都能独立验证。下面的练习以示例工程 ThirdPersonDemo 为宿主：它的场景简单，渲染改动带来的画面变化容易观察。做这些练习需要在 [TP_ThirdPerson.Build.cs](demo/ThirdPersonDemo/Source/TP_ThirdPerson/TP_ThirdPerson.Build.cs) 里按前文「RDG、自定义全局 Pass 与自定义 Shader」一节的要求补充 `RHI`、`RenderCore`、`Projects` 等模块依赖。

1. **自定义 `FPrimitiveSceneProxy`**：做一个"程序化画一个彩色几何体/自定义线框"的 Component。目标：吃透 GT→Proxy→`FMeshBatch`→`GetDynamicMeshElements`。
2. **最小全局 Shader + 全屏 Pass（通过 `FSceneViewExtension`）**：以"灰度→伪彩"为例：拷一份官方 Global Shader 例子 → 用 `FScreenPassTexture` 拿 SceneColor → `.usf` 里做亮度计算 + 伪彩查表 → `AddPass` 挂到后处理链末尾。目标是走通 `FGlobalShader` + RDG `AddPass` + `DrawRectangle` 全部四步，做完就拥有了一个挂在示例工程后处理链末尾的自定义效果。这是图形方向的"Hello World"，是整个学习路线的分水岭，务必亲手做一遍。
3. **自定义 Mesh Pass / 修改 `FMeshPassProcessor`**：让某类物体只在特定 pass 里以特殊方式渲染。目标：理解 pass 与批次。
4. **Compute Shader 做直方图 + autoRange**：仿照引擎自带的 EyeAdaptation（`PostProcessEyeAdaptation.cpp` 的 `AddHistogramEyeAdaptationPass`），用 Compute 统计亮度直方图，自动求 `[min,max]` 范围。这正好解决画面"整块全白、看不出细节"的问题，引擎自带实现是现成的最佳模板。
5. **自定义 Shading Model / GBuffer 扩展**（进阶）：若要在 BasePass 阶段输出自定义数据，而不只是在后处理阶段做图像处理，就添加一个自定义 Shading Model，修改 `ShadingModels.ush` + `FMaterial` 相关编译分支。这是最难但最"物理正确"的做法。目标：理解 BasePass 怎么写 GBuffer、Lighting 怎么读。
6. **官方大示例对照阅读**：
   - **Lyra**：学习整体工程架构、模块划分、Gameplay 框架（偏 gameplay/架构，不是纯图形，但值得通读一遍建立"大项目长什么样"的感觉）；
   - **引擎自带渲染特性源码**（Lumen/Nanite/RDG 的 `RDGInsights`）：想研究某个 UE5 大特性时，直接阅读它。

### 用断点调试能力反查渲染代码

能够断点意味着可以"就地求证"，在图形方向上可以把它升级为两条"反查法"。

**① 截帧反查法（找任何效果的代码入口）**：

1. 开启 RenderDoc 插件，在编辑器里截一帧；
2. 找到关心的 pass（如 `BasePass` 下的某个 draw）；
3. 拿 pass/事件名去全工程文本搜索，找到 `AddPass(...)` / `RDG_EVENT_NAME(...)` 的位置；
4. 在那里打断点，命中后从调用栈就能看到整个渲染流程从哪里来。

这是读 UE 渲染源码最高效的入口方式，比"从 `Render()` 顺着读几千行"快一个数量级。

**② 打印/可视化法**：

- `GPUDump Viewer` / `r.RDG.Debug`：把 RDG 中间资源 dump 出来查看；
- `stat gpu` / `profilegpu` / RDG Insights：查看 pass 耗时与资源生命周期；
- 在自定义 pass 里输出纯色/UV 可视化，验证数据是否正确。

### 社区进阶资料

官方资料偏"教科书"，深入实际工程时可以补充以下社区公认高质量的资料：

- **源码注释向博客**：搜索"UE5 渲染管线源码解析""UE 渲染详解"，按"能改哪里"组织，附关键类与断点清单，适合边读源码边对照。
- **RDG/Compute 实战笔记**：个人博客的"在 UE5 加一个 screen pass""RDG 计算管线调用流程"这类跟做型文章，从建空白 C++ 工程到跑通第一个 Pass，最适合起步。
- **GitHub 开源 demo**：搜索 `Unreal custom pass / global shader / post process` 能找到大量可 clone 的插件式示例；把自定义 Pass 做成 Plugin 是最干净的做法，不污染引擎源码。
- **英文资料**：`Adding Global Shaders to UE` 官方文档本身就是最好的起点；再往深是各类图形技术分享（RDG、GPU Scene、MeshDrawCommand 等）。

### 推荐执行顺序

**按文档与 Demo 推进**：

1. **读** Threaded Rendering + Mesh Drawing Pipeline（建立边界与主干），半天。
2. **读** Render Dependency Graph + Shader Development（了解现代写法），半天。
3. **做** 练习 2：自定义全屏 pass（`FGlobalShader` + `FSceneViewExtension` + RDG）。这一步做完，图形方向就算入门。
4. **找入口练手**：RenderDoc 截帧 → 搜索 pass 名 → 断点 → 顺着调用栈读一个真实 pass（如 `RenderBasePass`）的源码。
5. **做** 练习 1：自定义 `FPrimitiveSceneProxy`（吃透绘制管线）。
6. 之后按兴趣选择：想做**效果/后处理** → 深挖 RDG/后处理链；想做**材质/光照** → BasePass/Lighting/ShadingModel；想做**引擎特性/性能** → 下沉 `Renderer` 内部与 RHI；想研究 **Nanite/Lumen** → 对应技术文档 + 源码。
7. 全程穿插阅读 **Lyra** 建立工程架构感。

**按源码版引擎与 Shader 技能推进**：

```
源码版引擎 + VS2022 + profilegpu/Vis 调试
   ↓
官方文档：图形编程介绍 → 着色器开发
   ↓
Adding Global Shaders（纯C++写第一个.usf）
   ↓
RDG 编程指南（用 FRDGBuilder 重写上面的 Pass）
   ↓
读 FDeferredShadingSceneRenderer::Render 跟完一帧
   ↓
【动手】自定义后处理 Pass 做灰度→伪彩
   ↓
Compute Shader 直方图 → autoRange（仿 EyeAdaptation）
   ↓
（进阶）自定义 Shading Model / 改 Mesh Pass / Nanite·Lumen 定制
```

### 路线总结

断点调试器提供了"就地求证"的能力，反射和模块知识提供了理解引擎元结构的基础，图形方向还需要一张类地图和一次"亲手进过管线"的经验。路线是：先吃透 GT↔RT 边界与绘制管线（`FPrimitiveSceneProxy → FMeshBatch → FMeshDrawCommand → RHI`）这条主干 → 用 RDG + `FGlobalShader` + `FSceneViewExtension` 亲手做一个自定义全屏 pass（分水岭）→ 用 RenderDoc 截帧 + 搜索 pass 名 + 断点反查来阅读真实 pass 源码 → 按需下沉 RHI。文档以官方的 Threaded Rendering / Mesh Drawing Pipeline / Render Dependency Graph / Shader Development 这一组为核心，代码以 `FSceneRenderer::Render` 为总入口，实践以"自定义 pass"为第一目标。

## 有哪些官方与非官方的示例工程可用于进阶学习

UE 的学习资源分为两大类：官方的"手把手课程 + 示例项目"（质量最高、最权威），以及非官方的开源 demo/社区教程。

### 官方手把手课程

这类课程是视频 + 项目文件，一步一步带领完成，不需要自己啃源码：

| 课程 | 适合阶段 | 内容 |
|---|---|---|
| **《初识虚幻引擎》(Your First Hour)** | 纯新手 | 从安装→界面导航→做个小平台跳跃游戏→打包，约 1 小时 |
| **《你的第一个虚幻引擎游戏》** | 新手进阶 | 接上一课的项目，加计时器、加速道具、动态平台、UMG 界面、胜负判定，约 2h43min，分 6 个模块 |
| **《程序员路径 / 编写第一人称冒险游戏》** | 想学 **C++** | 从零用 C++ 写角色、相机、拾取系统 |
| **《设计师系列教程 / 设计解谜冒险游戏》** | 想学**蓝图+关卡** | 灰盒测试→钥匙门机关→HUD→谜题→敌人AI→通关，纯蓝图，附成品项目下载 |
| **《美术师专题教程》** | 偏美术 | 材质、光照、资产工作流 |

入口：`unrealengine.com → 学习(Learning)` 或 Epic Games 启动器的 **"学习(Learn)" 选项卡**。官方文档里还有专门的 **《虚幻引擎新用户指南》** 串起整条路径。

### 官方示例项目

官方对示例项目的定位是"拆开分析、把有用的部分拿去用"，不是照抄。获取方式：Epic 启动器 → 虚幻引擎 → **库 / 样本(Samples)**，或在 **Fab** 里搜索（Fab 插件要求引擎 5.3+）。

| 示例项目 | 学什么 | 定位 |
|---|---|---|
| **Stack O Bot** | PCG 程序化生成、蓝图、关卡实例，还有**游戏内"开发者解说气泡"**讲实现思路 | 官方推荐的最佳入门学习项目 |
| **内容示例 (Content Examples)** | 一个个编号"展台"展示动画/材质/音频/物理/地形等单项技术，可自由改 | 查"某个功能怎么做"的活字典 |
| **Lyra 初学者游戏包** | 完整的第三人称射击、Gameplay Ability 系统、EOS 跨平台联机、可扩展架构 | 中高级，想做正经项目就研究它 |
| **Cropout** | 休闲 RTS，展示跨平台项目最佳实践 | 中级 |
| **城市示例 (City Sample)** | 世界分区、Nanite、Lumen、Mass AI、MetaHuman 大场景 | 高级，大世界/性能优化 |
| **游戏动画示例 / Valley of the Ancient / 车辆配置器 / Electric Dreams** | 动画最佳实践 / UE5 新特性展示 / 变体管理器+Sequencer / PCG 丛林 | 按需求选 |

以 C++ 与渲染为主的工程，重点看 **内容示例**（查单项渲染/后处理/视口功能的标准做法）和 **Lyra**（学规范的 C++/蓝图架构和控制台变量管理）。

### 非官方社区开源 demo 与教程

官方内容偏"教科书"，工程实战感不够时可以补充以下内容。

**中文（B 站为主）**：

- 搜索 **"UE5 蓝图 入门/进阶 教程"**、**"UE5 C++ 从零"** 系列，很多 up 主会配套开源 GitHub 项目（比如"纯蓝图 FPS demo"这类，可跟随视频一步步搭建）；
- 特点：中文讲解 + 跟做型项目文件，适合起步；缺点是版本杂、质量参差不齐，注意选择对应引擎版本（5.3/5.6/5.7）的教程。

**英文/国际**：

- **GitHub** 搜索关键词 `Unreal Engine 5 sample / demo / portfolio`，可以找到大量开源小项目（动作 demo、GAS 技能系统 demo、AI 行为树 demo 等），直接 `git clone` 后用对应版本的引擎打开；
- **YouTube**：`Unreal Sensei`（快速出成果）、`Ryan Laley`（蓝图/C++ 系统向）、`Gorka Games`（上手快）口碑较好；
- **Fab / 原商城**：有大量免费或付费的示例级项目模板（后处理、植被、程序化生成等），可以直接拆解。

### 推荐进阶路线

1. **《初识》+《你的第一个游戏》** → 补齐编辑器、蓝图、UMG 基础（已有基础可以跳过）；
2. **Stack O Bot**（开游戏内解说走一遍）+ **内容示例**（当字典查）→ 建立"引擎功能全景"；
3. **Lyra** → 学正规项目架构、GAS、控制台变量（`stat`、`viewmode` 这类控制台命令的管理方式在这里能看到规范用法）；
4. 需要单项技术时，去 **内容示例对应关卡 + B 站/YouTube 对应专题 demo** 深挖；
5. 最后用 **城市示例 / Electric Dreams** 学大世界与 PCG 优化。

示例项目都绑定特定引擎版本（例如 Stack O Bot 官方包基于 5.6）。下载前看清版本，尽量用相同或更新的引擎版本打开，否则容易报"项目版本过旧/需重新构建"。

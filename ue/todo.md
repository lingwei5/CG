## 1
好的，这是一份为不同起点的学习者设计的 **Unreal Engine 5 系统学习计划**。它遵循从基础到精通的路径，你可以根据自己的目标（游戏开发、影视、建筑可视化等）进行调整。

### **第一阶段：奠基与认知 (约2-4周)**

目标：熟悉引擎、建立核心概念、完成第一个可交互场景。

1.  **安装与配置：**
    *   从 Epic Games Launcher 安装 UE5（建议最新稳定版）。
    *   了解项目模板：熟悉 **First Person, Third Person, Top Down** 等游戏模板，以及**影视与现场活动、建筑可视化**模板。
    *   创建你的第一个项目（建议用 Third Person 模板开始）。

2.  **核心界面与工作流：**
    *   **界面认知：** 视图窗口、世界大纲、细节面板、内容浏览器、工具栏、模式面板。
    *   **基本操作：** 视图导航（鼠标+WSAD），物体的移动、旋转、缩放。
    *   **资产导入：** 学会导入一个静态网格体（例如从 https://bridge.quixel.com/ 免费获取 Megascans 资产，直接拖入项目）。

3.  **核心概念初探：**
    *   **Actor：** 场景中一切可放置对象的基类。
    *   **组件：** 理解如何通过添加组件（如静态网格体组件、摄像机组件）来构建功能。
    *   **关卡：** 你的游戏场景或世界。
    *   **蓝图可视化脚本：** 知道这是UE中无需编写C++即可实现逻辑的强大工具。尝试在关卡蓝图中播放一个音效或移动一个物体。

4.  **第一个“作品”：**
    *   用 BSP 几何体或免费资产，快速搭建一个简单场景（如一个房间、一个小岛）。
    *   放入角色，并添加一个触发器，当角色走过时，在屏幕上打印“Hello, Unreal！”。

**本阶段学习资源：**
*   **官方文档：** https://docs.unrealengine.com/5.0/zh-CN/getting-started-with-unreal-engine/
*   **官方视频：** Unreal Engine 官方YouTube频道的“UE5 初学者教程”系列。

---

### **第二阶段：核心技能构建 (约2-3个月)**

这是最关键的学习阶段，需要分模块深入学习。

1.  **蓝图可视化脚本（核心中的核心）：**
    *   **变量、事件、函数、流程控制**（分支、循环）。
    *   **类、对象、Actor 通信**（Casting, Interfaces, Event Dispatchers）。
    *   实现一个完整的游戏机制，例如：**拾取物品、开门、开关灯、简单的敌人AI（巡逻、追逐）**。

2.  **环境构建与光照：**
    *   **Landscape 地形系统：** 创建、雕刻、绘制材质。
    *   **植被系统：** 使用植被工具种植草地、树木。
    *   **光照系统：** 理解 Lightmass（静态光照）与 Lumen（实时光照追踪）的区别与应用。
    *   **后期处理体积：** 调整场景的色调、曝光、景深等，大幅提升画面表现力。

3.  **材质系统：**
    *   学习 **材质编辑器** 的基础。
    *   理解 **PBR（物理基础渲染）流程**：基础颜色、金属度、高光、粗糙度、法线贴图。
    *   创建一个基础的、可调节的材质（如木头、金属、石头）。
    *   了解材质实例，实现高效的材质变化。

4.  **动画与角色：**
    *   **角色蓝图：** 理解角色移动组件。
    *   **动画蓝图：** 状态机、混合空间。实现角色的走、跑、跳动画混合。
    *   **蒙太奇：** 用于播放一次性动画，如攻击、受伤、拾取。

**本阶段学习资源：**
*   **油管频道：**
    *   **Unreal Sensei:** 非常适合新手的完整项目教程。
    *   **Matt Aspland:** 大量实用的蓝图技巧和小功能实现。
    *   **PrismaticaDev:** 专注于高品质视觉效果和光照。
*   **付费平台（高质量、系统化）：**
    *   **Udemy:** 搜索“Unreal Engine 5”课程，选择评价高、内容新的。
    *   **CG Spectrum, Thinkniatic:** 更专业的游戏开发学院。

---

### **第三阶段：深入与专项 (持续)**

根据你的兴趣方向，选择一个或多个领域深入。

*   **游戏方向：**
    *   **游戏框架：** GameMode, PlayerController, Pawn, HUD。
    *   **AI 行为树：** 创建拥有复杂决策能力的敌人。
    *   **UMG UI 设计：** 创建游戏菜单、血条、背包界面。
    *   **多人游戏基础：** 了解复制和 RPC 的概念。

*   **影视/动画方向：**
    *   **Sequencer 影片编辑器：** 这是UE5的“时间轴”，用于制作过场动画、影片。
    *   **摄像机动画、镜头语言。**
    *   **Control Rig 与角色动画：** 制作更复杂的角色动画。
    *   **虚拟制片流程：** 了解LED影棚、摄像机追踪、实时合成。

*   **建筑/可视化方向：**
    *   **Datasmith：** 从 3ds Max, SketchUp, Revit 等软件高效导入场景。
    *   **程序化生成：** 使用 PCG 工具快速布置场景。
    *   **高质量静态渲染与全景图输出。**
    *   **交互式演示：** 制作可自由行走、开关灯、切换材质的交互式应用。

---

### **第四阶段：项目实践与进阶 (持续)**

**“做项目是最好的学习。”**

1.  **复刻经典小游戏：** 如《吃豆人》、《打砖块》、《超级马里奥》的2D关卡。目标明确，功能聚焦。
2.  **打造你的作品集项目：**
    *   确定一个 **非常具体** 的核心玩法（例如：一个拥有“时间暂停”能力的解谜游戏）。
    *   从零开始，完成一个可玩的、包含完整核心循环的 **垂直切片**。
    *   优化性能，打包成可执行文件。

3.  **学习C++（可选但强烈推荐，如果你想成为职业开发者）：**
    *   在掌握蓝图后，学习UE C++能让你理解引擎底层，实现更高效、复杂的功能。
    *   从“在UE项目中创建C++类”开始，学习如何将蓝图与C++结合。

### **学习建议与心态**

*   **二八定律：** 用20%的时间学习理论，80%的时间动手操作。
*   **善用官方资源：** Epic提供的文档、示例项目和免费学习资源质量极高。
*   **拆解范例：** UE5自带的 **“内容示例”** 和 **“功能示例”** 项目是绝佳的代码库，拆开看它们是怎么做的。
*   **加入社区：** Unreal Engine 官方论坛、Reddit的 r/unrealengine、Discord相关频道，提问和搜索。
*   **管理好你的资产：** 从一开始就养成良好的文件夹命名和资产管理习惯。
*   **不要完美主义：** 先实现功能，再优化美化。完成比完美更重要。

**最后，一个简化的6个月时间表示例：**

*   **第1-2月：** 完成第一阶段，并扎实学习蓝图核心。
*   **第3-4月：** 深入学习环境、光照、材质，并开始尝试复刻小游戏。
*   **第5-6月：** 选择专项深入，并开始规划并实施你的第一个原创垂直切片项目。

祝你学习顺利，在Unreal Engine 5的世界里创造出令人惊叹的作品！



## 2 有自研引擎 SDK 开发经验、想转 UE 图形开发，下一步应该看什么？先看文档够吗？还是直接进源码？

**结论：先看文档，但要压缩成 1~2 周的“术语对齐”（P0.5），然后进入 P0 读帧流程。你的差距不在渲染原理，而在 UE 的名词与架构——原理可以靠源码 + RenderDoc 验证，名词必须先对齐。**

你带着自研引擎的经验过来，帧图、Pass 提交、资源/描述符、Shader 变体、剔除、后处理链这些概念都能直接迁移，缺的是 UE 对同一件事的叫法与分层。所以顺序是：**P0.5 术语对齐 → P0 打通一帧 → P1 能改 → P2 能造**，Gameplay 只作边界了解。

> **前置约定**：锁定一个引擎版本（建议 UE 5.4 / 5.5），文档与源码都只看这一版。UE 迭代快，资料版本错配是这类学习最大的坑。

### P0.5 术语对齐（1~2 周，不要更长）

**产出**：一张自己的映射表，左边是你熟悉的自研引擎叫法，右边是 UE 的对应物。

| 你熟悉的 | UE 里 |
|---|---|
| 帧图 / 手动 Barrier | RDG：`FRDGBuilder`，`Setup` / `Execute`，Barrier 自动推导 |
| Pass 提交 | `FSceneRenderer` / `FDeferredShadingSceneRenderer::Render()`、`FMeshPassProcessor` |
| RT / 资源句柄 | `FRDGTexture` / `FRHITexture` / `FSRV` |
| Shader 编译与变体 | `FShader` / `FMaterial` / `MaterialTranslator` + permutation + PSO precaching |
| 场景与剔除 | `FScene` / `FPrimitiveSceneProxy` / GPU Scene / `FSceneView` |
| 材质 | 材质图 + 材质实例 + MPC + Substrate |
| 线程模型 | Game / Render / RHI Thread + `ENQUEUE_RENDER_COMMAND` |

**文档只读这几类，当索引不当教程：**

- Rendering 总览 / Graphics Programming 概览（建立模块全景）
- **RDG**（全篇最“讲机制”的一章，值得精读）
- Materials / Shader Development / PSO caching（变体从哪来、为什么启动慢）
- Nanite / Lumen / VSM / VolumetricCloud 各自的 Overview（只看能力边界与术语）

**不要读**：“Getting Started with UE”“UE5 初学者教程”这类面向美术/游戏方向的入门系列，对你几乎零收益。也不要指望文档解释实现细节——它多数只回答“有没有”，实现要跳源码。

**节奏**：映射表填到七成就动手，不要等“文档看完”。UE 文档是参考手册，线性读永远读不完。

**验收**：随便给一个 UE 渲染名词（`FSceneView`、RDG Pass、PSO precaching、Substrate），你能说出它对应你原来引擎里的什么、大概在哪个模块。

### 环境前置（与 P0.5 并行，第一周内必须完成）

这两条不做，后面所有“产出/验收”都落不了地：

- **从 GitHub 拉源码版引擎并编译一次**。Launcher 版不便 step into 源码，也不便 dump shader debug info。
- **RenderDoc 能正常抓到 UE 的帧**，并能把 Pass 对回 `.usf` 行号。

### P0 打通：一帧是怎么走完的

不先看 RDG，先看流程。否则你知道怎么加 Pass，却不知道该加在哪。

- **线程模型**：Game Thread / Render Thread / RHI Thread 的分工与同步点（`ENQUEUE_RENDER_COMMAND`、帧末同步）。
- **帧流程**：`FSceneRenderer` → `FDeferredShadingSceneRenderer::Render()` 里的 Pass 顺序；`FSceneView` / `FViewFamily` 各自承担什么；哪些资源常驻、哪些是 RDG 里的瞬态资源。
- **工具**：用已经配好的 RenderDoc（或 PIX / Nsight Graphics）抓一帧，把每个 Pass 与源码调用一一对上。
- **产出**：一张自己画的“一帧 Pass 顺序图”，并能在 RenderDoc 里逐 Pass 指认“这是源码哪一行提交的”。
- **验收**：随便点一个 Pass（`BasePass`、`SSR`、`TSR`…），你能说出它在帧里的位置、输入输出资源、对应的源码文件。

### P1 能改：RDG 与 Shader 编译链

- **RDG**：`Setup`（声明式、可并行录制）与 `Execute`（按依赖调度）两条时间线；`FRDGBuilder::AddPass` / `AddUAVPass` / `AddComputePass`；资源生命周期与 Barrier 由谁推导，什么时候才需要手动处理或注册外部资源。
- **Shader 链**：材质图 → `FMaterial` / `MaterialTranslator` → HLSL → `FShader` 编译与缓存。重点搞清楚 **变体（permutation）从哪来**、**PSO 预编译（precaching）为什么是业务里最疼的启动开销**、以及改一个 `*.usf` 为什么会引发大面积重编译。
- **产出**：一个可开关的自定义后处理 Pass（RDG + 自己的 `.usf`），用 CSV Profiler / `ProfileGPU` 给出开关前后的 GPU 耗时对比。
- **验收**：能解释自己 Pass 的资源依赖关系，能读懂变体数量与 PSO 缓存命中情况。

### P2 能造：选一个特性往下钻

**只选一个**，不要同时开 Nanite 和 Lumen。推荐优先级：

1. **`VolumetricCloud` + `SkyAtmosphere`**（最贴合你的背景）：直接对应 PBRT 里的 RTE / 体积散射，可以把你在 Nubis 和 PBRT 里积累的理论落到工程实现上——采样策略、降噪、时间重投影、froxel 布局、相位函数近似，都能拿来做可量化的实验。
2. **Nanite**：GPU-driven 剔除与软光栅化。注意其限制随版本变化（masked material、programmable raster、skeletal mesh 支持都是这几个版本间陆续加入的），以你锁定的版本为准。
3. **Lumen**：软/硬件光追与辐射度缓存，理论门槛最高。
4. **VSM（虚拟阴影图）**：阴影方向的深水区。

- **正确做法**：不要“逐行拆解”整个特性（几十万行，不现实）。选**一条 Pass 端到端追踪**：`Render()` 调用 → RDG 提交 → `.usf` 入口 → 关键算法函数，全程用 RenderDoc 验证资源与数值。
- **产出**：对该特性做一次可量化的改动（换采样策略 / 降精度 / 换降噪），并给出 perf（ms）与画质（截图或误差）两组数据。
- **验收**：改动是“有理由、有数据、可回滚”的，而不是靠运气调参。

### P3 略懂即可：Gameplay Framework

不需要 GAS 的网络同步与技能配置细节，但要知道业务层如何驱动渲染层：

- `Actor` / `Pawn` / `Character` / `PlayerController` / `GameMode` 的生命周期与职责划分。
- 材质参数集合（MPC）、Niagara 参数、受击/状态变化如何触发材质与特效。
- 涉及多人时，了解 `Gameplay Tags` 与 RPC 概念即可。
- C++/蓝图边界：哪些必须放 C++（Tick 逻辑、物理回调、渲染线程操作），哪些暴露给蓝图（`UFUNCTION(BlueprintCallable)`、`BlueprintImplementableEvent`）。蓝图 VM 开销与缓存未命中在规模化时确实是性能负担。

### 工具链（缺了这层，源码阅读会变成“读小说”）

- **GPU 抓帧**：RenderDoc（首选）/ PIX（D3D12）/ Nsight Graphics。
- **性能**：Unreal Insights（CPU/GPU/内存/加载）、`stat GPU`、`ProfileGPU`、CSV Profiler、`stat Nanite`、`r.Nanite.Visualize`。
- **Shader 调试**：`r.ShaderPrint`、`r.DumpShaderDebugInfo`、RenderDoc 里对回 `.usf` 行号。

### 常读源码目录（按需，不要一次全读）

- `Engine/Source/Runtime/Renderer/Private/`：`SceneRendering.cpp`、`PostProcessing/`、`Nanite/`、`Lumen/`、`VolumetricCloud*`、`SkyAtmosphere*`
- `Engine/Source/Runtime/RHI/`
- `Engine/Shaders/Private/`（`.usf` / `.ush`）

### 资源怎么用

- **「Graphics Programming for Unreal Engine」这类资料当“地图”，不当“教材”**：它帮你建立名词与模块的对应关系，真正的教材是源码 + RenderDoc。
- **理论**：《Real-Time Rendering》《PBRT》按需查阅即可（你已有基础）。比再读一本渲染书更值的是补一份 **GPU 架构 / D3D12·Vulkan 关键章节**（descriptor、bindless、barrier、occupancy）。
- **Lyra**：读它的渲染模块与 C++/蓝图分层设计，但别把 Game Feature 插件架构当成渲染学习的主线。
- **官方课程**：EDC 的 *C++ Introduction to Unreal Engine for Programmers* 用来补框架认知，其余渲染课程按需。

### 一句话总结

路径是：**P0.5 术语对齐（1~2 周）→ P0 一帧跑通并能在 RenderDoc 里指认 → P1 自己加 Pass 并看懂 Shader 变体 → P2 在一个特性上做出带数据的改动**。Gameplay System 站在边界上了解即可。若你有具体的业务场景（特殊地形渲染 / 天气系统 / 自定义材质节点），直接切到对应模块的源码级讲解效率最高。

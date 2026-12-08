Unreal Engine 5.x Documentation

# Basics 基础

## Foundation

### Terminology 术语


https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-4-terminology?application_version=4.27
1. object->actor可以放置在场景world中的object  actor->pawn可以进行控制的actor(non-player characters)  pawn->character人形pawn
2. content browser里的东西应该都是project的asset，包含![alt text](ue内容浏览器可创建的asset.png)
   1. 基本资产material ，paticle-system， level 以及 blueprint class
   2. 高级资产，如特效 动画 物理 声音 ai等
   3. blueprint class是一种特殊的资产，提供了直观 基于node的编程脚本，用来生成不同的actor以及level event 
   4. level是一组actors(mesh light volume)的组合，进行game所在的虚拟scene称为level,多个level可以组成streaming experience,
3. 不同类型的蓝图及材质![alt text](不同的蓝图类型.png)![alt text](不同的材质类型.png)
4. Component是分为actor或者场景的组件 
5. game default map:初始加载的地图，否则是黑屏
6. editor start map
7. game mode
8. 
   1. tools 完成某项工作，如将actor放置在world中
   2. editor是一组tools的集合
   3. system是更复杂的功能，如blueprint system
9. 从内容浏览器选择ASSET，右键，asset actions进行批量编辑或者detail面板里的matrix property
10. Project， ue工程文件.uproject,包含了硬盘上的一系列文件夹,如Blueprints, Materials等
11. Blueprint 蓝图，完整的游戏脚本系统，通过编辑器基于node 的接口实现游戏逻辑,用来定义OO类或对象
12. Object
13. Class
14. Actor Technically speaking, an Actor is a programming class used within the Unreal Engine to define an object that has 3D position, rotation, and scale data. Think of an Actor as any object that can be placed in your levels.
    Actor Type: 
    1. static mesh
    2. brush
    3. skeletal mesh
    4. camera 
    5. playerstart
    6. triggers
    7. pointlight
    8. spotlight
    9. directionallight
    10. particleemitter
15. xx

### Tools and Editors

Tool:
Editor: a collection of tools to achieve some more complex things
System:a large collection of features that work together to produce some aspect of the game or application,如蓝图系统

1. level editor 关卡编辑器
   gameplay level
   有5种模式，默认是select actor模式，地形编辑 植被编辑 画刷 mesh-painter
2. static mesh editor 
   You can use the Static Mesh Editor to preview the look, collision, and UV mapping, as well as set and manipulate the properties of Static Meshes
3. material editor
   ![alt text](材质编辑器UI.png)
	1 菜单栏
	2 工具栏
	3 视口面板
	4 细节面板
	5 材质图面板
	6 统计信息面板
	7 控制板面板 以分类的形式显示所有材质节点
	材质表达式（Material Expressions） 和 材质函数（Material Functions） 是在虚幻引擎中创建功能齐全材质的基本单位。每个表达式或函数都是材质图表中完全独立的节点。 这些节点对其输入运行HLSL代码的小片段，并输出结果。
4. blueprint编辑器
	修改 编辑blueprint的地方，blueprint是一种可以创建游戏元素(如控制actor或创建event script等)、修改材质、实现其他feature而不需要编写c++代码的特殊资产
5.  physics asset editor
	创建Skeletal Meshes的物理属性
6.  Behavior Tree Editor
	行为树编辑器 通过可视化节点为关卡中的Actor编写脚本的地方，可以为敌人 npc 载具等创建各种行为
7. font editor
8. UMG UI
	
9.  sequence editor 通过tracks轨道实现动画
   1.  Tracks can consist of things like Animations (for animating a character), Transformations (moving things around in the scene), Audio (for including music or sound effects), and so on
   2.  过场动画及动态事件编辑
10. Animation editor
11. Control Rig Editor
12. Sound Cue Editor
13. Media Editor
14. nDisplay 3D Config Editor多屏显示编辑器
15. DMX Library Editor


## content browser
对package file的管理，asset的操作
collection：自定义的asset引用的集合，

## 定制化引擎

## 项目与模板
## 项目设置
## 关卡
每一个关卡都是一个独立的.umap文件，所以有时关卡也称为地图
## 资产与内容包
## actor与geometry
## 游戏与模拟

# work with content
## Alembic File 导入
## Artist Quick Start
## FBX 内容管线
## 毛发渲染与模拟
## Interchange Framework
## Skeleton Meshes 骨骼mesh
## Static Meshes 静态网格
## Mutable Skeletal Mesh Generation 可变骨骼网格生成
## Datasmith
## glTF
## Universal Scene Description
## LiDAR 点云插件
## Modeling and Geometry Scripting
## Work with Scene Variants
## SpeedTree
## Localization本地化


# build virtual world
# Design Visuals, Rendering, and Graphics

## Materials
![alt text](<MaterialEditor UI.png>)  
1	Menu Bar  
2	Toolbar  
3	Viewport Panel  
4	Details Panel  
5	Material Graph Panel  
6	Stats Panel  
7	Palette Panel  

### Essential Material Concepts
shader graph   
material graph  
material expression:每个node貌似都是一个  
material function  
main material node  

材质编辑器中的 材质图面板里，材质图是那个图，里面的节点有材质表达式和材质函数，材质表达式（Material Expressions） 和 材质函数（Material Functions） 是在虚幻引擎中创建功能齐全材质的基本单位。每个表达式或函数都是材质图表中完全独立的节点。 这些节点对其输入运行HLSL代码的小片段，并输出结果。  

The main difference between Material Expressions and Functions is that Material Expressions are created directly in the source code of the engine, while Material Functions exist as editable assets in the Content Browser.材质表达式是引擎内嵌的，只能通过改源码改动；材质函数可以通过编辑器进行编辑

可以对材质的数据进行append合并或者componentmask拆解，以方便输出不同的通道

### Physically Based Materials

<!-- #### PBR Material Attributes -->
#### base color
![alt text](<base color.png>)  
Measured BaseColor values for nonmetals (intensity only):
Material	BaseColor Intensity
Charcoal	0.02
Fresh asphalt	0.02
Worn asphalt	0.08
Bare soil	0.13
Green grass	0.21
Desert sand	0.36
Fresh concrete	0.51
Ocean Ice	0.56
Fresh snow	0.81

Measured BaseColors for metals:
Material	BaseColor (R, G, B)
Iron	(0.560, 0.570, 0.580)
Silver	(0.972, 0.960, 0.915)
Aluminum	(0.913, 0.921, 0.925)
Gold	(1.000, 0.766, 0.336)
Copper	(0.955, 0.637, 0.538)
Chromium	(0.550, 0.556, 0.554)
Nickel	(0.660, 0.609, 0.526)
Titanium	(0.542, 0.497, 0.449)
Cobalt	(0.662, 0.655, 0.634)
Platinum	(0.672, 0.637, 0.585)

#### roughness
![alt text](非金属粗糙度效果.png)  
 
![alt text](金属粗糙度效果.png)

![alt text](metal_roughness/金属粗糙度变化.png) ![alt text](metal_roughness/金属粗糙度变化-1.png) ![alt text](metal_roughness/金属粗糙度变化-2.png) 
![alt text](metal_roughness/金属粗糙度变化-3.png) ![alt text](metal_roughness/金属粗糙度变化-4.png) ![alt text](metal_roughness/金属粗糙度变化-5.png)
![alt text](metal_roughness/金属粗糙度变化-6.png) ![alt text](metal_roughness/金属粗糙度变化-7.png) ![alt text](metal_roughness/金属粗糙度变化-8.png)
![alt text](metal_roughness/金属粗糙度变化-9.png) ![alt text](metal_roughness/金属粗糙度变化-10.png) ![alt text](metal_roughness/金属粗糙度变化-11.png) 
![alt text](metal_roughness/金属粗糙度变化-12.png) ![alt text](metal_roughness/金属粗糙度变化-13.png) ![alt text](metal_roughness/金属粗糙度变化-14.png)
![alt text](metal_roughness/金属粗糙度变化-15.png) ![alt text](metal_roughness/金属粗糙度变化-16.png) ![alt text](metal_roughness/金属粗糙度变化-17.png)
![alt text](metal_roughness/金属粗糙度变化-18.png) ![alt text](metal_roughness/金属粗糙度变化-19.png) ![alt text](metal_roughness/金属粗糙度变化-20.png)

#### metallic
![alt text](金属度效果.png)
![alt text](metalic/image.png)
![alt text](metalic/image-1.png)
![alt text](metalic/image-2.png)
![alt text](metalic/image-3.png)
![alt text](metalic/image-4.png)
![alt text](metalic/image-5.png)
![alt text](metalic/image-6.png)
![alt text](metalic/image-7.png)
![alt text](metalic/image-8.png)
![alt text](metalic/image-9.png)
![alt text](metalic/image-10.png)

#### mapping metalic
with a coat of paint covering some or all of the metal金属上漆(车身)
一个二值的mask，金属部分为1，非金属部分为0，金属度乘以这个mask，就可以得到金属度在金属部分为1，非金属部分为0的效果

#### specular
The Specular input takes a value between 0 and 1, and controls how much specular light the surface reflects.

A Specular value of 0 is fully non-reflective.
A Specular value of 1 is fully reflective.

#### Cavity Maps
One reason to modify Specular is to add micro occlusion or small scale shadowing, say from cracks represented in the normal map. These are sometimes referred to as cavities. Small scale geometry, especially details only present in the high poly and baked into the normal map, will not be picked up by the renderer's real-time shadows.

To capture this shadowing, you can generate a cavity map, which is typically an AO map with very short trace distance. This is multiplied by the final BaseColor before output and multiplied with 0.5 (Specular default) as the Specular output.

To be clear this is BaseColor = CavityOldBaseColor, Specular = Cavity0.5.

For advanced use, this can be used to control the index of refraction (IOR). We have not found this to be necessary for 99% of Materials. Below are Specular values based off of measured IOR.

### Material Propeties
https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-material-properties 列出了有哪些材质 已经这些的含义

### Material Inputs
### Material Editor Guide
### Material Instances
![alt text](MaterialInstanceEditor.png)  
1 Toolbar - Save your asset, locate it in the Content Browser, show hidden parameters, display inheritance hierarchy and platform stats.
2 Viewport - A realtime viewport showing a preview of the Material instance.
3 Viewport display options - Allows you to edit the camera and display settings in the viewport, and change the mesh used for the Material preview.
4 Details Panel - All exposed Material parameters and properties are found here  
### Material Functions
可以把材质图的一部分打包成可复用的资产
### Decals
### Layered Materials
### Material Expression Reference


## XR
# Create Visual Effects
# Gameplay Tutorials
# Blueprint Visual Scripts
蓝图在引擎里会保存为uasset资产，有不同类型的蓝图资产

## Types of Blueprints
1. blueprint class
2. level blueprint
3. blueprint interface
4. blueprint Library
   1. blueprint function library
   2. blueprint marco library
5. blueprint utility(editor only)


## Introduction to Blueprints

## Blueprint Workflows

## Anatomy of Blueprint


# Programming With C++ 
# Gameplay System 游戏系统
# Mobile Development
# Animating Actors and Objects
# Motion Design 运动设计
# Creating User Interfaces
# Work with Audio
# Work with Media
# Setup Your Production Pipeline
# Test and Optimization
# API



# 快捷键
alt切换窗口一类的操作，如alt1-9分别是不同的光照 线框 shader复杂度 光照复杂度的显示
alt p/s进行游戏/上帝视角观察游戏
alt+L：地形显隐
alt+F：雾显隐
alt+c：碰撞开闭

ctrl是控制actor之类的操作以及复制粘贴啥的
ctrl+g：打组 shift+G取消打组
G上帝视角吧？

# UE前缀含义 
UE 的前缀不是装饰，是**类型系统的视觉标签**——一眼看出这个类归哪一套体系、有没有反射、能不能进关卡、谁管它的内存。

## 一、核心前缀速查

| 前缀 | 适用类型 | 典型例子 | 背后含义 |
|---|---|---|---|
| **U** | 继承 `UObject` | `UActorComponent`、`UStaticMesh`、`UTexture` | 走反射、序列化、GC、蓝图可见 |
| **A** | 继承 `AActor` | `ACharacter`、`APlayerController` | UObject 的子集，能放进关卡、有 Transform、有 Tick |
| **F** | 普通类/结构体，不继承 UObject | `FVector`、`FSceneInterface`、`FHitResult` | 原生 C++ 类型，无 GC，靠栈/智能指针/手动管理 |
| **I** | 接口类（抽象契约） | `IRendererModule`、`IAssetRegistry` | 纯虚或默认实现的抽象基类 |
| **S** | Slate UI 控件 | `SButton`、`SCompoundWidget` | Slate 即时模式 GUI 体系 |
| **T** | 模板类 | `TArray`、`TMap`、`TSharedPtr` | 泛型，实例化后别名按实际类型改前缀 |
| **E** | 枚举 | `ECollisionChannel`、`ENetRole` | 枚举项本身不再带 E |
| **b** | 布尔成员（不是类型前缀） | `bPendingDestruction` | 变量级约定 |
| **G** | 全局单例/全局对象 | `GEngine`、`GWorld` | 全局状态 |

这套规则里，U/A/S/I/T/E 对**被反射的类型**基本是 UHT（Unreal Header Tool）强制要求的，前缀写错会直接编译不过或反射生成异常 。

## 二、你举的两个例子拆开看

### `IRendererModule`
- `I` = 接口。它定义“渲染模块应该提供什么能力”，不关心具体是谁实现（可能是 D3D12、Vulkan、Metal 各自的模块）
- 模块通过 `IModuleInterface` 派生 + 工厂返回 `IRendererModule*`，调用方只依赖接口，不依赖具体渲染后端
- 类似你写 C++ 时的纯虚基类，但在 UE 里是“模块解耦”的核心手法

### `FSceneInterface`
- `F` = 普通引擎类型（不是 UObject，不被 GC 管）
- `SceneInterface` 是场景系统的抽象接口，但用 `F` 而不是 `I`——因为**它往往带数据成员、有具体子类（如 `FScene`）**，不是纯契约
- 这说明一个细节：**UE 里 `I` 和 `F` 的界限不是“有没有虚函数”，而是“是不是纯抽象契约”**

## 三、为什么非得有这套前缀

### 1. UHT 和反射系统要靠它工作
UE 的反射（UCLASS/USTRUCT/UENUM 宏）在预处理阶段由 UHT 扫描头文件，前缀错了，生成的 `.generated.h` 里符号对不上，链接或运行时反射就废了 。

### 2. 一眼区分“谁管内存”
- `A`/`U`：垃圾回收管，你一般不该手动 `delete`
- `F`/`I`/`S`：传统 C++ 生命周期，栈上、智能指针、或引擎显式释放
- 看前缀就知道 `delete` 这行代码该不该写

### 3. 区分“能不能进世界”
- `A`：能 Spawn 到关卡
- `U`：必须挂在某个 Actor/Component 上
- `F`：纯数据/工具，跟关卡无关

### 4. 避免命名冲突 + 可读性强
大型引擎几千个类，`FColor` 和 `AColor` 和 `UColor` 一眼分开，不用翻头文件。

## 四、几个容易踩的误区

> ⚠️ **F 不是“结构体专属”**：`F` 现在泛指“其他一切普通类型”，包括有虚函数、有多态、有复杂状态的类（如 `FScene`、`FRenderer`）。它最早来自 Tim Sweeney 写 `FVector` 时的 “Float” ，后来语义泛化了。

> ⚠️ **I 不是 Java 式接口**：UE 的 `I` 类通常是带默认实现的抽象类，而且常配合 `UInterface` 宏做反射（C++ 层是多重继承：`public AActor, public IMyInterface`）。

> ⚠️ **T 实例化后要改前缀**：`TArray<FString>` 的别名应该叫 `FStringArray`，不是 `TStringArray` 。

> ⚠️ **S 只在 Slate 层**：UMG 的 `UUserWidget` 是 U 前缀，它里面包裹的 Slate 控件才是 S 前缀，两层是不同体系。

## 五、一句话记忆法

- **A**ctor 在场景里，**U**Object 在内存里
- **F** 就是普通 C++ 类（Float 遗风）
- **I** 是契约，**T** 是模板，**E** 是枚举，**S** 是界面
- 前缀错了，UHT 先报错；就算编过，读代码的人也会先骂你

**你想继续了解 UHT 的反射生成机制，还是 UE 模块系统中 `IModuleInterface` 的注册与加载流程？**

# 编辑器相关知识
## 蓝图节点 材质节点都是node based的graph，但两者代表的东西不同，底层的基类不同是吗？
是的，你的理解非常准确。在虚幻引擎（Unreal Engine）中，蓝图（Blueprint）和材质（Material）虽然都采用了**基于节点的图（Node-based Graph）**的可视化编辑形式，但它们代表的东西截然不同，**底层的基类也完全不一样**。

它们只是在**编辑器 UI 层**都复用了“图（Graph）”的抽象概念，但在**数据层和运行时层**是两套独立的体系。

以下是具体的底层基类对比与本质区别：

### 1. 蓝图节点（Blueprint Node）
* **核心基类**：**`UEdGraphNode`**（继承链：`UObject` → `UEdGraphNode`）
* **图基类**：`UEdGraph`
* **代表的东西**：**游戏逻辑与执行流程**。蓝图节点最终会被编译成字节码，在虚幻引擎的虚拟机（VM）上运行。它包含变量获取/设置、函数调用、流程控制（如 Branch、Sequence）等。
* **编辑器与运行时的关系**：编辑器中的 `UEdGraphNode` 主要负责可视化布局（位置、引脚、连线）。编译后，它们会生成对应的运行时结构（如 `UFunction`、字节码），实际运行时不再依赖编辑器节点对象。

### 2. 材质节点（Material Node / Material Expression）
* **核心基类**：**`UMaterialExpression`**（继承链：`UObject` → `UMaterialExpression`）
* **图基类**：`UMaterialGraph`（继承自 `UEdGraph`）
* **代表的东西**：**渲染管线中的着色器（Shader）代码生成**。材质节点并不是用来“执行逻辑”的，而是用来**编译生成 HLSL 代码**的。每个材质节点都有一个核心的虚函数 `Compile(FMaterialCompiler* Compiler)`，在材质编译时，引擎会递归调用节点的 `Compile` 方法，将其转化为 GPU 能理解的 HLSL 指令。
* **编辑器与运行时的关系**：`UMaterialExpression` 本身就是材质数据的核心部分（资产数据）。在编辑器中，为了显示节点图，会有一个包装类 **`UMaterialGraphNode`**（继承自 `UEdGraphNode`）来负责 UI 表现，但它内部持有并操作的是 `UMaterialExpression` 对象。材质一旦编译完成，生成的 Shader 被送入渲染管线后，用户就无法在运行时动态修改了（只能通过修改材质参数来驱动实例）。

### 3. 核心区别总结

| 维度 | 蓝图节点 (Blueprint Node) | 材质节点 (Material Expression) |
| :--- | :--- | :--- |
| **底层基类** | `UEdGraphNode` | `UMaterialExpression` (编辑器UI层包装为 `UMaterialGraphNode`) |
| **核心职责** | 游戏逻辑、事件响应、执行流控制 | 数学运算、纹理采样、生成 HLSL 着色器代码 |
| **编译目标** | 虚幻引擎字节码（在 CPU 虚拟机运行） | HLSL 代码（在 GPU 上运行） |
| **运行时表现** | 实时执行逻辑，可动态创建/销毁 | 编译后固化在渲染管线中，不可动态改图结构 |
| **典型节点** | `Get Variable`, `Branch`, `Print String` | `Texture Sample`, `Multiply`, `SphereMask` |

**简单来说：**
它们“长得像”是因为都画了节点和连线（都用了 `UEdGraph` 这套图编辑器框架），但蓝图的节点是**“给 CPU 看的逻辑指令”**，而材质的节点是**“给 GPU 看的图形计算公式”**。因此，它们底层必须分家，使用完全不同的基类来承载各自的数据和编译逻辑。

如果你在做源码级研究，可以重点关注：
- 蓝图逻辑：`Engine/Source/Runtime/Engine/Classes/EdGraph/EdGraphNode.h`
- 材质表达式：`Engine/Source/Runtime/Engine/Classes/Materials/MaterialExpression.h`
- 材质编辑器图节点：`Engine/Source/Editor/UnrealEd/Private/MaterialGraphNode.cpp` 中的 `UMaterialGraphNode` 如何桥接 `UEdGraphNode` 和 `UMaterialExpression`。
  
## UEd前缀
是的，**`UEd`** 在虚幻引擎（Unreal Engine）的命名规范中确实有特殊的含义。

拆解来看：
* **`U`**：是虚幻引擎 C++ 命名规范中的前缀，代表该类继承自 **`UObject`**（虚幻引擎最基础的反射/垃圾回收对象基类）。
* **`Ed`**：是 **`UnrealEd`（Unreal Editor，虚幻编辑器）** 的缩写。

因此，**`UEdGraph`** 字面意思就是“**虚幻编辑器图表（Unreal Editor Graph）**”，而 **`UEdGraphNode`** 就是“**虚幻编辑器图表节点**”。

### 1. 它代表什么架构层？
`UEdGraph` 和 `UEdGraphNode` 属于虚幻引擎**编辑器（Editor）专用**的通用节点图框架。

在引擎的 MVC（模型-视图-控制器）架构中：
* **Model（数据层）**：`UEdGraph` / `UEdGraphNode` 负责存储纯粹的图结构数据——有哪些节点、引脚（Pin）怎么连接、节点的位置坐标等。它不包含任何渲染代码或 UI 逻辑。
* **View（视图层）**：由 Slate UI 框架中的 `SGraphEditor`、`SGraphNode` 等负责绘制你看到的节点方块和连线。
* **Controller（控制层）**：由 `UEdGraphSchema` 负责定义连接规则、右键菜单等交互逻辑。

### 2. 为什么叫“Ed”？（生命周期与编译）
加上 `Ed` 前缀是为了明确其**生命周期仅限于编辑器环境**：
* 当你在蓝图、材质编辑器、行为树编辑器中拖拽节点时，你操作的就是 `UEdGraph` 数据。
* 当你点击“编译（Compile）”时，引擎会读取这些 `UEdGraph` 数据，将其转化为**运行时专用的数据结构**（例如蓝图被编译为字节码 `Bytecode`，材质被编译为 `HLSL` 代码并生成 `UMaterialExpression` 数据）。
* **打包发布游戏后，所有的 `UEdGraph` 数据及其视觉层都会被剥离**，最终程序只包含编译后的运行时代码/数据。这也是为什么运行时无法动态修改节点图结构的原因。

### 3. 结合上一轮的对比
回看你上一轮关于“蓝图节点 vs 材质节点”的问题：
* **蓝图节点**：编辑器层用 `UEdGraphNode` 包装，蓝图专属的进一步派生为 `UK2Node`（Kismet 节点），编译时生成蓝图字节码。
* **材质节点**：编辑器层也是用 `UEdGraphNode` 的派生类（如 `UMaterialGraphNode`）来负责“画出来”，但它内部真正代表的运行时/资产数据是 **`UMaterialExpression`**（它直接继承 `UObject`，**没有 `Ed` 前缀**），负责编译生成着色器代码。

所以，`UEd` 这个前缀非常精准地界定了这套基类体系的身份：**它们是服务于各种可视化节点编辑器（蓝图、材质、动画、AI等）的底层“编辑器数据模型”**，为所有节点系统提供统一的图操作基础。

如果你要查阅源码，可以看到该文件位于：
`Engine/Source/Runtime/Engine/Classes/EdGraph/EdGraph.h`
（虽然放在 Runtime 模块下，但 `Ed` 明确标识了它的主要用途是编辑器图数据）。

## ue里还有哪些graph？

在虚幻引擎（Unreal Engine）中，几乎所有你能在编辑器里看到并交互的“节点图（Node-based Graph）”，其底层数据模型都继承自 **`UEdGraph`**。

结合你之前对“蓝图逻辑图”和“材质图”的对比，以下是 UE 中主要的 `UEdGraph` 派生图表类型，按功能领域分类梳理：

### 1. 核心蓝图系统（Blueprint）
这是最通用的逻辑图，对应你之前提到的蓝图节点。
* **事件图表（Event Graph）**：对应 `UEdGraph`（由 `UBlueprint` 持有），是逻辑执行的入口。
* **函数图表（Function Graph）**：对应 `UEdGraph`，用于封装可复用的逻辑。
* **宏图表（Macro Graph）**：对应 `UEdGraph`，用于封装蓝图宏。
* **构造脚本（Construction Script）**：本质也是一个函数图表。
* *注：蓝图节点具体由 `UK2Node`（继承 `UEdGraphNode`）承载，编译时生成字节码。*

### 2. 动画系统（Animation）
动画蓝图拥有自己独立的图表体系，用于计算骨骼姿态。
* **`UAnimationGraph` (AnimGraph)**：动画蓝图的主图表，负责姿态混合（Pose Blending）。
* **`UAnimationStateMachineGraph`**：状态机图表，包含状态和过渡规则。
* **`UAnimationStateGraph`**：状态机中的单个状态图。
* **`UAnimationTransitionGraph`**：状态之间的过渡规则图。
* **`UAnimationCustomTransitionGraph`**：自定义过渡图。
* **`UAnimationBlendSpaceSampleGraph`**：混合空间采样图。
* *注：运行时编译为 `FAnimNode_Base` 数组，在多线程中高效执行姿态计算。*

### 3. AI 与行为树（AI / Behavior Tree）
用于定义 AI 的决策逻辑。
* **`UAIGraph`**：AI 图表的基类。
* **`UBehaviorTreeGraph`**：行为树主图表（由 Composite、Task、Decorator、Service 节点组成）。
* **`UBehaviorTreeDecoratorGraph`**：行为树中的装饰器子图。
* **`UEnvironmentQueryGraph` (EQS)**：环境查询系统图表，用于 AI 感知周围世界。
* **`UConversationGraph`**：对话系统图表（较老或特定插件使用）。

### 4. 渲染与材质（Rendering / Material）
对应你之前提到的“材质节点”。
* **`UMaterialGraph`**：材质编辑器主图表。
* **`UMaterialGraph` (Material Function)**：材质函数图表。
* *注：编辑器层用 `UMaterialGraphNode` 包装，核心数据由 `UMaterialExpression` 承载，编译时生成 HLSL 代码给 GPU 执行。*

### 5. 粒子/特效系统（VFX）
* **`UNiagaraGraph`**：Niagara 粒子系统的脚本图表（系统/发射器/模块脚本）。
* *注：Niagara 是高度特化的图系统，编译后生成高效的模拟/渲染指令。*

### 6. 音频系统（Audio）
* **`USoundCueGraph`**：Sound Cue 音频节点图（控制音效播放逻辑、衰减、随机等）。
* **`USoundClassGraph` / `USoundSubmixGraph`**：音频类和子混音的图表。
* **`UMetasoundEditorGraph`**：MetaSound（UE 新一代音频系统）的图表。

### 7. 绑定与物理（Rigging / Physics / Control Rig）
* **`UControlRigGraph`**：Control Rig 图表，用于程序化动画绑定。
* **`URigVMEdGraph`**：RigVM（绑定虚拟机）的底层图基类，Control Rig 派生自它。
* **`UDataflow`**：Dataflow 图（用于程序化内容生成、物理/几何处理）。

### 8. 游戏能力系统（GAS）
* **`UGameplayAbilityGraph`**：Gameplay Ability System (GAS) 的能力图表，用于定义技能逻辑。

### 9. 过程化内容生成（PCG）
* **`UPCGGraph`**：Procedural Content Generation（程序化内容生成）图表（UE5 引入，用于大规模场景自动生成）。

### 10. 编辑器工具与杂项（Editor Utility / Tools）
* **`UEdGraph_ReferenceViewer`**：引用查看器（查看资源依赖关系的只读图）。
* **`UScribbleEdGraph`**：涂鸦/笔记图。
* **`UObjectTreeGraph`**：对象树图。
* **`UTG_EdGraph`**：测试/工具类图。

---

### 源码级补充：架构的统一与特化
从源码角度看（`Engine/Source/Runtime/Engine/Classes/EdGraph/EdGraph.h`），所有这些图都遵循同一套模式：
1. **`UEdGraph`**：作为 `UObject` 派生类，只负责存储 `Nodes`（节点数组）、`SubGraphs`（子图）和 `Schema`（规则）。
2. **`UEdGraphSchema`**：每个图都关联一个 Schema，负责定义右键菜单有什么、哪些引脚能连、如何创建新节点。例如蓝图用 `UEdGraphSchema_K2`，动画用 `UAnimationGraphSchema`。
3. **编译目标不同**：虽然编辑器里长得一样（都由 `SGraphEditor` 渲染），但点击编译时：
   * 蓝图 → 字节码（CPU 虚拟机执行）
   * 材质 → HLSL（GPU 执行）
   * 动画 → `FAnimNode_Base` 数组（多线程姿态计算）
   * 行为树 → 运行时节点实例（AI 决策执行）
   * Niagara → 模拟/渲染指令

**扩展：自定义图表**
如果你在开发插件需要自定义节点编辑器（如对话树、任务编辑器），你只需：
* 继承 `UEdGraph` 定义你的图数据。
* 继承 `UEdGraphNode` 定义你的节点数据。
* 继承 `UEdGraphSchema` 定义连线规则。
* 用 Slate 的 `SGraphNode` 负责渲染。

这样就能无缝接入 UE 的编辑器框架，复用其撤销/重做、拖拽、自动连线等基础设施。

> 参考源码路径：
> - 图基类：`Engine/Source/Runtime/Engine/Classes/EdGraph/EdGraph.h`
> - 蓝图图/节点：`Engine/Source/Editor/BlueprintGraph/`
> - 材质图/节点：`Engine/Source/Editor/UnrealEd/Private/MaterialGraphNode.cpp`
> - AI/行为树图：`Engine/Source/Editor/AIGraph/`

如果你对其中某一种特定图表（比如 Niagara 或 Control Rig）的底层编译和运行时机制感兴趣，可以指定方向，我们可以继续逐层深挖。

## 蓝图及事件graph function graph，Marco graph， construct script，都是啥？关系是什么，怎么协作的？
在虚幻引擎（Unreal Engine）的蓝图体系中，**事件图表（Event Graph）**、**函数图表（Function Graph）**、**宏图表（Macro Graph）** 和 **构造脚本（Construction Script）** 共同构成了蓝图逻辑的载体。

结合你之前对 `UEdGraph` 底层架构的探讨，它们本质上都是继承自 **`UEdGraph`** 的图表数据容器，但在**编译目标、执行时机、作用域**上有本质区别。

以下是逐点深挖与关系梳理：

---

### 一、 核心概念解析

#### 1. 事件图表（Event Graph）
* **本质**：蓝图逻辑的“主舞台”和“路由器”。默认每个蓝图类创建时都会自带一个，你也可以添加多个用于分类组织（如“输入事件图”、“战斗逻辑图”）。
* **执行驱动**：完全由**事件（Event）**驱动。左侧的红色事件节点（如 `Event BeginPlay`、`Event Tick`、输入事件、自定义事件 `CustomEvent`）是执行流的入口。没有事件触发，里面的逻辑就不会执行。
* **状态访问**：可以直接访问和修改蓝图的成员变量（状态），生命周期与蓝图实例一致。
* **底层编译**：**运行时并不存在“多个事件图表”**。编译时，编译器会将所有事件图表合并成一个巨大的函数——**Ubergraph**。每个事件节点（如 BeginPlay）在 Ubergraph 中只是一个**入口点（Entry Point）**，从该入口沿执行引脚向下流转。

#### 2. 函数图表（Function Graph）
* **本质**：封装好的、可复用的逻辑块。类似 C++ 中的成员函数。
* **执行特征**：有明确的输入参数和输出返回值（也可以没有返回值，称为纯函数 `Pure Function`）。函数内部有独立的局部变量，不能直接访问外部事件图表的执行流，必须通过调用（Call）进入。
* **底层编译**：每个函数图表会被编译成独立的 **`UFunction`** 和对应的**字节码（Bytecode）**。在事件图表中调用函数，本质上是向蓝图虚拟机（BPVM）发送一个调用指令。
* **注意**：构造脚本（Construction Script）在底层**本质也是一个函数**（`UserConstructionScript`）。

#### 3. 宏图表（Macro Graph）
* **本质**：编译期的“逻辑模板”或“快捷逻辑包”。用于封装常用的节点组合（如自定义的数学计算、流程控制）。
* **执行特征**：看起来像函数，但**没有独立的字节码**。宏可以有多个执行输出引脚（例如自己实现一个类似 `FlipFlop` 的宏）。
* **底层编译**：**内联展开（Inlined）**。编译时，宏节点会被直接“展开”替换成它内部的实际节点，粘贴到调用它的地方。因此，宏在编译后**不复存在**，不产生函数调用开销，但会增加所在图表编译后的总体积。宏不能递归调用自身（会导致无限展开）。

#### 4. 构造脚本（Construction Script）
* **本质**：特殊的函数图表，仅在**对象实例化/生成时**以及**编辑器属性变更时**执行。
* **执行时机**：
  * 在编辑器中放置/移动/修改属性时执行（实时预览）。
  * 运行时 `SpawnActor` 时，在组件初始化之后、`BeginPlay` 之前执行。
  * **不每帧执行**，不参与运行时的游戏逻辑循环。
* **用途**：初始化组件、设置材质、根据变量动态调整外观（如随机化 NPC 体型）。**不要**在里面写游戏逻辑（如播放音效、修改血量）。
* **底层**：编译为 `UserConstructionScript` 函数。

---

### 二、 关系与协作机制

#### 1. 容器与逻辑的层级关系
* **`UEdGraph` 是画布**：事件图表、函数图表、宏图表都是画布。
* **事件图表是调度中心**：它响应外部事件，然后**调用**函数或展开宏来完成具体工作。
* **函数/宏是工具箱**：被事件图表（或其他函数）调用。宏是“复制粘贴”的快捷方式，函数是“独立执行”的模块。

#### 2. 典型协作流程（以“玩家开门”为例）
1. **构造脚本（初始化阶段）**：门被放置到场景或生成时，构造脚本执行，根据“是否损坏”的变量决定显示哪种门框 Mesh。
2. **事件图表（运行时响应）**：玩家按 `E` 键（输入事件触发）或角色触碰碰撞体（碰撞事件触发）-> 执行流开始。
3. **调用宏（流程判断）**：执行流进入一个“检查是否拥有钥匙”的宏（内联展开，判断变量并返回分支）。
4. **调用函数（具体行为）**：如果拥有钥匙，事件图表调用 `OpenDoor()` 函数（独立执行，播放动画、修改状态、播放音效）。
5. **返回结果**：函数执行完毕，返回事件图表，继续后续逻辑（如触发 UI 更新）。

#### 3. 源码/编译视角的协作关系
当点击“编译”时，`FKismetCompilerContext` 开始工作：
1. **构造脚本** 被提取为 `UserConstructionScript` 函数上下文编译。
2. **所有事件图表** 被合并（Merge）进一个 `Ubergraph` 上下文。事件节点成为 `Ubergraph` 的入口桩（Entry Stub）。
3. **函数图表** 各自获得一个 `FKismetFunctionContext`，独立编译生成 `UFunction`。
4. **宏图表** 在编译前期被**内联展开**到引用它的图表中，随后宏图表数据本身在运行时被剥离。
5. 最终生成 `UBlueprintGeneratedClass`，包含属性、函数表（含构造脚本、普通函数、Ubergraph 中的事件逻辑）。

---

### 三、 核心差异对比表

| 维度 | 事件图表 (Event Graph) | 函数图表 (Function Graph) | 宏图表 (Macro Graph) | 构造脚本 (Construction Script) |
| :--- | :--- | :--- | :--- | :--- |
| **底层本质** | 合并为 Ubergraph 函数 | 独立的 `UFunction` | 编译期内联展开的模板 | 特殊的函数 (`UserConstructionScript`) |
| **执行入口** | 事件节点 (BeginPlay, Tick 等) | 被其他节点调用 (Call) | 被其他节点调用 (展开) | 对象生成/编辑器变更时 |
| **执行时机** | 运行时，事件驱动 | 运行时，被调用时 | 编译期展开，运行时随调用处执行 | 实例化时 / 编辑时 (非运行时循环) |
| **执行流控制** | 可分支、循环、延迟 | 可分支、循环、延迟 | 可多执行输出 (如自定义流程) | 顺序执行，无延迟/异步 |
| **局部变量** | 无 (只有成员变量) | 有 (栈上分配) | 无 (展开后使用调用处上下文) | 无 (只有成员变量) |
| **递归支持** | N/A | 支持 | 不支持 (编译期无限展开) | 不支持 |
| **性能特征** | 入口开销小，逻辑复杂时臃肿 | 有调用开销，结构清晰 | 无调用开销，增加编译体积 | 仅初始化执行一次 |
| **典型用途** | 响应输入、协调系统、驱动 Tick | 复用算法、计算、状态查询 | 封装常用节点组合、流程控制 | 初始化组件、编辑器预览 |

---

### 四、 最佳实践建议（源码级视角）

1. **事件图表保持轻量**：事件图表只做“路由”。`BeginPlay` 里只调用 `InitializeXXX()` 函数，不要把几百个节点直接连在 `Tick` 后面。
2. **复杂逻辑提取为函数**：如果一段逻辑超过十几节点、有多个分支，或者多处复用，请提取为函数。这有利于调试（函数有独立断点），且减少编译后字节码体积（函数只存一份，宏展开多份）。
3. **宏用于视觉简化**：宏适合封装极简的、不需要调试断点的节点组合（如 `IsValid` + 分支）。注意纯函数（Pure Function）在每次读取输出时都会重新执行，若被多次读取请缓存到本地变量。
4. **构造脚本只做外观/初始化**：绝对不要在构造脚本里写依赖游戏运行状态的逻辑（如“如果玩家血量大于 50 则...”），因为编辑时构造脚本也会跑，会导致编辑器报错或崩溃。

如果你希望进一步深挖某一个具体类型（例如 `Ubergraph` 在 `FKismetCompilerContext` 中的合并源码，或者宏内联展开的 `ExpandMacro` 过程），可以继续指定方向。

## UE里还有其他的编辑器，如关卡编辑器，这些跟蓝图编辑器 材质编辑器等node based graph的有啥区别？还有哪些？
在虚幻引擎（Unreal Engine）中，编辑器体系是高度模块化且分层的。你提到的**关卡编辑器（Level Editor）**与**蓝图/材质编辑器**在底层架构、核心视图和交互范式上有本质区别。

结合你之前对 `UEdGraph` 的关注，以下是深度的逐层对比与梳理：

### 一、 核心区别：关卡编辑器 vs 节点图编辑器

从源码架构（EditorFramework / Toolkits）来看：
* **统一基础**：所有编辑器（Toolkits）都继承自 `IToolkit` / `FBaseToolkit`，由 `FToolkitManager` 统一管理。资源编辑器通常继承自 **`FAssetEditorToolkit`**。
* **关卡编辑器（Level Editor）**：是引擎启动后的**主宿主环境（Host）**。它不编辑单一资源，而是承载整个 `UWorld`。它使用 `FEditorModeToolkit` 来支持不同的编辑模式（如放置模式、地形模式、植被模式）。其核心是 **3D 视口（Viewport）** 和 **世界大纲（World Outliner）**，交互依赖 Gizmo（平移/旋转/缩放手柄）、视口点击和细节面板（Details Panel）。
* **节点图编辑器（蓝图/材质/行为树等）**：通常是**资源编辑器（Asset Editor）**。双击内容浏览器中的资源（如 Blueprint、Material）会弹出独立的编辑器窗口。其核心是 **`SGraphEditor` 控件**，数据模型是 `UEdGraph`。交互依赖节点拖拽、引脚连线、右键菜单（`UEdGraphSchema`）。

**简单类比**：
* **关卡编辑器** = 舞台搭建现场（放置 Actor、调整灯光、布置场景）。
* **节点图编辑器** = 蓝图/图纸设计室（定义逻辑怎么跑、材质怎么算、AI 怎么决策）。

---

### 二、 UE 中还有哪些其他编辑器（非节点图为主）

除了基于 `UEdGraph` 的节点图编辑器（蓝图、材质、动画蓝图、行为树、Niagara 等），UE 还包含大量其他形态的编辑器。按功能分类如下：

#### 1. 3D 视口与资产预览类（核心为 Mesh/骨骼/物理）
* **静态网格体编辑器（Static Mesh Editor）**：预览模型、设置 LOD、碰撞体、UV、材质槽。
* **骨架网格体编辑器（Skeletal Mesh Editor）**：编辑骨骼层次、分配材质、测试 Morph Target。
* **物理资产编辑器（Physics Asset Editor / PhAT）**：创建布娃娃（Ragdoll）物理形体与约束。
* **Control Rig 编辑器**：直接在引擎内操纵角色骨骼、制作动画（包含节点图，但核心是 3D 视口操控）。

#### 2. 时间轴与序列类（核心为轨道/关键帧）
* **Sequencer 编辑器（Level Sequence Editor）**：多轨时间轴编辑器，用于过场动画、电影化叙事。包含动画轨、音频轨、事件轨、相机切轨等。
* **动画序列编辑器（Animation Sequence Editor）**：编辑骨骼动画的关键帧、曲线、通知（Anim Notify）、蒙太奇（Montage）。
* **曲线编辑器（Curve Editor）**：编辑 float/vector 曲线的控制点和插值。

#### 3. 2D 界面与 UI 类
* **UMG UI 设计器（Widget Blueprint Editor）**：可视化创建 HUD、菜单。核心是 2D 画布拖拽、锚点布局、层级管理（Hierarchy）。
* **字体编辑器（Font Editor）**：导入字体、设置字体参数。
* **媒体编辑器（Media Editor）**：定义媒体源（视频/URL）及播放设置。

#### 4. 音频类
* **Sound Cue 编辑器**：可视化混合/衰减音频（注：UE5 正逐渐被 MetaSound 节点图取代，但 Sound Cue 仍存在）。
* **MetaSound 编辑器**：新一代音频节点图系统。

#### 5. 专用工具与模式（EdMode）
* **地形编辑器（Landscape Editor）**：地形雕刻、植被绘制（关卡编辑器内的模式）。
* ** foliage 工具（植被模式）**：批量刷植被。
* **几何体编辑模式（Geometry Mode）**：简单的几何体建模。
* **nDisplay 配置编辑器**：多屏/穹顶同步渲染配置。

#### 6. 其他辅助编辑器
* **引用查看器（Reference Viewer）**：查看资源依赖的只读图（其实也是基于 `UEdGraph` 的简化版）。
* **游戏能力系统（GAS）相关**：技能图表（节点图）。
* **DMX 库编辑器**：灯光控制台协议控制。

---

### 三、 架构统一与特化总结

从源码视角看，UE 的编辑器体系遵循 **“框架统一，视图特化”** 的原则：

| 编辑器类型 | 核心基类/框架 | 核心视图组件 | 数据模型 | 典型代表 |
| :--- | :--- | :--- | :--- | :--- |
| **关卡编辑器** | `FLevelEditorToolkit` / `EdMode` | 3D Viewport, Outliner | `UWorld`, `AActor` | 场景搭建 |
| **节点图编辑器** | `FAssetEditorToolkit` | `SGraphEditor` | `UEdGraph` + `UEdGraphNode` | 蓝图、材质、行为树、Niagara |
| **时间轴/序列** | `FAssetEditorToolkit` | `SSequencer` (时间轴) | `UMovieScene` | Sequencer, 动画序列 |
| **UI/2D 设计** | `FAssetEditorToolkit` | `SDesignerView` (画布) | `UWidgetTree` | UMG Widget Blueprint |
| **网格/物理预览** | `FAssetEditorToolkit` | 3D Viewport | `UStaticMesh`/`USkeletalMesh` | 静态网格、物理资产 |

**协作关系**：
关卡编辑器是**容器和最终呈现地**。你在蓝图编辑器里写好的逻辑、在材质编辑器里连好的着色器、在 Sequencer 里排好的动画，最终都会被实例化或引用，放置到**关卡编辑器**的 `UWorld` 中运行。

> **源码扩展提示**：
> 如果你要开发插件扩展编辑器：
> - 扩展节点图：继承 `UEdGraph` / `UEdGraphNode` / `UEdGraphSchema` + `FAssetEditorToolkit`。
> - 扩展关卡工具：继承 `FEdMode` 或 `UEditorMode`，在视口做交互。
> - 扩展 UI 面板：使用 Slate (`SCompoundWidget`) 嵌入到现有 Toolkit 的 Tab 中。

如果你对某一种特定编辑器（例如 Sequencer 的底层轨道系统，或 UMG 的控件树）的源码实现感兴趣，可以继续指定方向，我们可以继续逐层深挖。


## 在蓝图编辑器里右键搜索，没找到event beginplay节点
结合图片和虚幻引擎（UE）的蓝图机制，右键搜索 `event begin` 没有找到 `Event BeginPlay` 节点，通常由以下几个原因导致：

### 1. 勾选了“情境关联（Context Sensitive）”
图片中右上角的 **Context Sensitive** 处于勾选状态。在此模式下，UE 会根据当前蓝图的类型、当前所在的图表（Graph）以及引脚上下文，过滤掉“不适用”的节点。
* **解决办法**：取消勾选 **Context Sensitive**（或按住 `Ctrl` + 点击右键），此时搜索框会显示所有可用的节点，再输入 `BeginPlay` 试试。

### 2. 当前蓝图类型不支持 BeginPlay
`Event BeginPlay` 是 **Actor（及其子类，如 Pawn、Character、蓝图Actor）** 生命周期中的事件。如果你打开的不是普通的 Actor 蓝图，而是其他特殊类型的蓝图，是找不到该节点的：
* **UMG 控件蓝图（Widget Blueprint）**：没有 `BeginPlay`，对应的初始化事件是 **`Event Construct`**。
* **动画蓝图（Anim Blueprint）**：对应的是 **`Event Blueprint Initialize Animation`**。
* **GameplayEffect 蓝图（GAS）**：不支持 `BeginPlay`。
* **解决办法**：确认你当前编辑的蓝图父类是否是 Actor。如果是控件蓝图，请搜索 `Construct`。

### 3. 当前不在“事件图表（Event Graph）”中
结合我们之前讨论的蓝图图表类型：`Event BeginPlay` 只能存在于 **事件图表（Event Graph）** 中。
* 如果你当前正处于 **函数图表（Function Graph）**、**宏图表（Macro Graph）** 或 **构造脚本（Construction Script）** 中，是无法添加 `Event BeginPlay` 的。
* **解决办法**：检查蓝图编辑器顶部的图表标签，确保你当前在 **Event Graph** 中。

### 4. 图中已经存在一个 BeginPlay 节点
UE 规定：每个 Actor 的 Event Graph 中，**只能有一个** `Event BeginPlay` 节点。
* 较新版本的 UE 在新建蓝图时，会默认在事件图表中放置一个灰色的（未连线的）`Event BeginPlay` 节点。
* **现象**：如果你强行搜索添加，引擎不会新建节点，而是会自动把视图聚焦（跳转）到已经存在的那个节点上。
* **解决办法**：在当前的事件图表中四处看看，或者按 `F` 键聚焦视图，找找是否已经有一个 `Event BeginPlay` 节点了。

---

### 💡 快速添加 BeginPlay 的小技巧
如果确认自己在普通的 Actor 蓝图且处于事件图表中，除了右键搜索，还可以：
1. **使用快捷键**：在事件图表的空白处，按住键盘上的 **`P`** 键，同时点击鼠标左键，即可快速生成 `Event BeginPlay` 节点。
2. **通过菜单添加**：右键空白处 -> 展开 **Add Event（添加事件）** -> 选择 **Event BeginPlay**。


## 蓝图父类
结合你上一轮搜索 `Event BeginPlay` 找不到的问题，理解**蓝图类型（Blueprint Type）**和**父类（Parent Class）**是解开疑惑的关键。

在虚幻引擎中，蓝图本质是一套**面向对象编程（OOP）**的可视化脚本系统。你在内容浏览器里创建的一个蓝图，本质上就是一个**“类（Class）”**，而它必须继承自某个**“父类（Parent Class）”**。父类决定了这个蓝图**是什么**、**能做什么**、**拥有哪些生命周期事件**。

### 一、 蓝图类（Blueprint Class）与父类
当你新建一个蓝图时，首先弹出的选择窗口就是让你指定它的**父类**。
* **继承关系**：蓝图继承父类后，就拥有了父类的所有变量、组件和函数。例如，你基于 `Character` 创建一个 `MyCharacter` 蓝图，`MyCharacter` 就自动拥有了移动、跳跃、胶囊体碰撞等能力。
* **自定义父类**：你甚至可以基于自己写好的蓝图（如 `Animal` 蓝图）再派生出子类（如 `Dog` 蓝图），实现属性和逻辑的复用。

### 二、 常用蓝图父类及其功能
引擎提供了众多可继承的 C++ 类，以下是最常用的核心父类（按继承层级和功能分类）：

| 父类 (Parent Class) | 继承关系 | 核心功能与特征 | 典型用途 |
| :--- | :--- | :--- | :--- |
| **Actor** | 继承自 `UObject` | 最基础的、可放入/生成在 3D 世界中的对象。支持三维变换（位置、旋转、缩放）。拥有 `BeginPlay`、`Tick` 等生命周期事件。 | 门、宝箱、武器、特效发射器、静态装饰物等一切可交互物体。 |
| **Pawn** | 继承自 `Actor` | 可被控制器（Controller）占有的 Actor。能接收玩家或 AI 的输入并做出响应。 | 载具、无人机、简单的可移动方块、AI 控制的非人形生物。 |
| **Character** | 继承自 `Pawn` | **专为“人形角色”设计**。内置了胶囊体碰撞、骨骼网格体、角色移动组件（处理重力、跳跃、行走、爬坡）。 | 玩家角色、NPC、敌人、怪物（90% 的角色类都选这个）。 |
| **PlayerController** | 继承自 `Actor` | 负责将玩家的硬件输入（鼠标、键盘）转化为游戏内指令，控制对应的 Pawn。 | 自定义玩家控制逻辑、相机管理、输入映射处理。 |
| **AIController** | 继承自 `Controller` | 负责控制 AI 对应的 Pawn，执行行为树、寻路等逻辑。 | 敌人 AI 逻辑、NPC 自动巡逻。 |
| **GameModeBase** | 继承自 `GameMode` | 定义游戏规则：玩家如何生成、胜利/失败条件、默认 Pawn 和 Controller 类。仅存在于服务器端。 | 吃鸡模式、夺旗模式、关卡规则控制。 |
| **ActorComponent** | 继承自 `UObject` | **不能独立放入世界**，必须附加到 Actor 上。用于封装可复用的功能模块。 | 生命值系统、武器管理、交互系统（附加到门/宝箱/角色上）。 |
| **Widget (UMG)** | 独立于 3D 世界 | **UI 界面蓝图**。工作在屏幕空间或世界空间，没有 3D 变换。生命周期是 `Construct` 而非 `BeginPlay`。 | HUD、血条、背包界面、主菜单、设置面板。 |

> **注**：除了上述核心类，还有 `GameInstance`（全局游戏实例）、`LevelSequenceActor`（过场动画）、`AnimBlueprint`（动画蓝图）等特化类型。

### 三、 其他特殊的“蓝图类型”
除了标准的蓝图类（Blueprint Class），UE 中还有几种特殊的蓝图形态：
1. **关卡蓝图（Level Blueprint）**：每个关卡（`UMap`）自带一个，全局单例。负责场景级调度（如关卡开始/结束、全局天气、过场触发）。**不推荐**把角色/道具的个体行为写在这里。
2. **蓝图宏库（Blueprint Macro Library）**：只存放宏（Macro），编译期内联展开，无独立实例。
3. **蓝图接口（Blueprint Interface）**：只定义函数签名（无实现），作为不同蓝图间通信的“契约”。
4. **仅包含数据的蓝图（Data-Only Blueprint）**：只能改变量和继承属性，不能加节点逻辑。

### 四、 结合你的问题：为什么搜不到 BeginPlay？
回到你上一张截图搜索 `event begin` 没找到 `Event BeginPlay` 的情况：
* 如果你创建的是 **Actor / Pawn / Character** 等继承自 `AActor` 的蓝图，并且处于**事件图表（Event Graph）**中，是**一定能**找到 `Event BeginPlay` 的（或已默认存在）。
* 如果你创建的是 **UMG 控件蓝图（Widget Blueprint）**，它不继承 `AActor`，没有 3D 世界生命周期，因此**没有 `BeginPlay`**。在事件图表中你应该搜索 **`Event Construct`**（事件构造）。
* 如果你处于**函数图表/宏图表/构造脚本**中，也无法添加事件节点。

**最佳实践建议**：
开发时请务必**选对父类**。需要移动的角色选 `Character`；静态可交互物选 `Actor`；UI 选 `Widget Blueprint`。选错父类会导致后续要手动重新实现大量底层逻辑（比如用 Actor 做角色，就得自己写移动和碰撞）。

如果你愿意，可以告诉我你当前打开的蓝图名字和它选择的父类，我可以帮你确认它应该具有哪些正确的生命周期事件。

## 蓝图类型
在虚幻引擎（UE）中，除了上一轮讨论的**“蓝图父类（继承关系）”**外，从**资产类型与功能定位**的角度来看，蓝图体系主要分为以下几类核心类型：

### 一、 核心逻辑类蓝图（游戏对象与交互）
这类蓝图用于定义游戏中的实际对象、交互逻辑和全局规则。

| 蓝图类型 | 核心定位与功能 | 典型应用场景 |
| :--- | :--- | :--- |
| **蓝图类**<br>(Blueprint Class) | 最常用、功能最强的蓝图。基于现有C++类（父类）扩展，包含组件、变量、函数、宏和事件图表。定义了一种新的对象模板。 | 门、武器、道具、角色、特效等任何可放入场景的对象。 |
| **关卡蓝图**<br>(Level Blueprint) | 每个关卡自带一个全局单例蓝图。不能新建，只能编辑。用于调度该关卡内的全局事件。 | 关卡开始/结束逻辑、过场动画触发、全局天气控制、检查点管理。 |
| **控件蓝图**<br>(Widget Blueprint) | 继承自 `UUserWidget`，专门用于UI设计。工作在屏幕空间，生命周期事件是 `Event Construct`。 | 游戏菜单、HUD血条、背包界面、按钮交互。 |
| **动画蓝图**<br>(Anim Blueprint) | 专用于角色动画控制。内部包含动画图表（状态机、混合空间）。 | 控制角色走路/跑步/跳跃的动画切换、骨骼控制。 |
| **数据资产蓝图**<br>(Data Asset) | 仅用于存储和管理数据，不包含可执行逻辑（无事件图表）。 | 武器属性配置、任务配置表、角色数值设定。 |

---

### 二、 辅助与架构类蓝图（复用与解耦）
这类蓝图不直接生成游戏对象，而是用于优化代码结构、实现逻辑复用和通信。

| 蓝图类型 | 核心定位与功能 | 典型应用场景 |
| :--- | :--- | :--- |
| **蓝图宏库**<br>(Macro Library) | 存放可复用的“节点组合模板”。**无状态**，不拥有自身变量上下文，编译时内联展开到调用处。 | 封装常用的分支判断、循环逻辑、打印调试模板。 |
| **蓝图函数库**<br>(Function Library) | 包含全局**静态函数**的集合。不需要创建实例即可在任何蓝图中直接调用。 | 数学坐标转换、通用调试工具、获取当前游戏时间。 |
| **蓝图接口**<br>(Interface) | 定义函数签名的“契约”。不同类的蓝图可以实现同一个接口，实现多态通信。 | 统一交互逻辑（如“可交互”接口，让门、宝箱、开关都能被玩家统一调用）。 |
| **蓝图结构体**<br>(Structure / Struct) | 自定义数据容器。将多个不同类型的变量打包成一个整体。 | 定义“坐标点”、“物品信息（ID、数量、图标）”等复合数据。 |
| **蓝图枚举**<br>(Enum) | 定义一组命名的整型常量。用于替代魔法数字，提高可读性。 | 定义“游戏状态（菜单、游戏中、暂停）”、“物品类型（武器、药水）”。 |

---

### 三、 蓝图类的内部细分（数据形态）
对于普通的**蓝图类（Blueprint Class）**，根据其内部包含的内容，还分为两种形态：

1. **完整蓝图类（Full Blueprint Class）**：
   * 包含图表（事件、函数、宏）、变量和组件。这是我们平时最常用的形态。
2. **仅包含数据的蓝图（Data-Only Blueprint）**：
   * 只有从父类继承来的变量和组件，**没有逻辑图表**。
   * 本质是原型的替代品，专门用于策划或美术调整属性参数（如把红色的门改成蓝色的门）。

---

### 💡 结合你之前的问题（找不到 BeginPlay）
现在回头看，你之前右键搜索 `event begin` 没找到节点，除了上下文筛选和图表位置的原因外，还有一个可能是**蓝图类型选错了**：
* 如果你创建的是 **控件蓝图（Widget Blueprint）**，它没有 3D 世界的生命周期，所以**绝对没有 `Event BeginPlay`**，你应该用 `Event Construct`。
* 如果你创建的是 **关卡蓝图**，它有自己的专属事件（如 `Event BeginPlay` 是针对关卡Actor的），但通常我们不在关卡蓝图里写具体物体的逻辑。

**命名规范小贴士**（便于在内容浏览器中识别）：
* 蓝图类（Actor）：`BPA_` (如 `BPA_Door`)
* 控件蓝图：`WBP_` (如 `WBP_MainMenu`)
* 动画蓝图：`ABP_` (如 `ABP_Character`)
* 蓝图接口：`BPI_` (如 `BPI_Interactable`)
* 蓝图函数库：`BFL_` (如 `BFL_Utilities`)
* 蓝图宏库：`BML_` (如 `BML_Macros`)

如果你目前在做一个具体的功能（比如想做一个可拾取的道具，或者玩家的技能系统），你可以告诉我，我可以建议你需要创建哪种**蓝图类型**以及选择什么**蓝图父类**。


## 所有的蓝图文件都是uasset吗？为啥说蓝图本质是个类？全部蓝图类型都是类吗？还是Blueprint class类型的蓝图是类？
结合你之前对 `UEdGraph`、蓝图图表和父类的深挖，我们逐层拆解这三个问题：

### 一、 所有的蓝图文件都是 `.uasset` 吗？
**是的，在磁盘物理存储层面，所有蓝图文件都是 `.uasset`。**

在虚幻引擎中，内容浏览器里的所有资源（包括静态网格、材质、声音、蓝图等）都被称为 **资产（Asset）**，它们统一以 `.uasset` 格式（包 Package）序列化存储在磁盘上。

但蓝图有一个**特殊之处**：一个蓝图 `.uasset` 文件内部，实际上序列化了**两个资产对象**：
1. **`UBlueprint` 对象**：路径如 `/Game/MyFolder/MyBP.MyBP`。这是你在编辑器里操作的“配方”，包含了 `UEdGraph`（节点图）、变量、组件列表等。它**仅存在于编辑器环境**，打包发布后通常会被剥离。
2. **`UBlueprintGeneratedClass` 对象**：路径如 `/Game/MyFolder/MyBP.MyBP_C`（注意 `_C` 后缀）。这是点击“编译”后，由 `UBlueprint` 生成的**运行时类**，包含字节码和默认属性。游戏运行时实际使用的就是这个 `_C` 类。

### 二、 为什么说“蓝图本质是个类”？
这句话是**从运行时和面向对象（OOP）的角度**说的，但严格来说：**你编辑的蓝图资产不是类，它编译后的产物才是类。**

* **编辑器视角（配方）**：你创建的蓝图（如基于 `Actor` 创建的 `BPA_Door`）在编辑器里是一个 `UBlueprint` 资产。它更像是一份“配置说明书”或“修改器”，记录了节点怎么连、变量叫什么。
* **编译过程**：点击“编译”时，引擎的 `FKismetCompilerContext` 会读取 `UEdGraph` 中的数据，将其转化为字节码，并生成一个 `UBlueprintGeneratedClass`（继承自你选择的父类，如 `AActor`）。
* **运行时视角（实例）**：当你在关卡里放置一个 `BPA_Door` 时，引擎实际上是实例化了 `BPA_Door_C` 这个 `UClass`，在世界中生成了一个 `AActor` 对象。

**源码级总结**：
`UBlueprint` 持有 `UEdGraph` → 编译 → 生成 `UBlueprintGeneratedClass`（本质是个 `UClass`） → 运行时实例化 → 生成 `AActor` 对象。
所以大家常说“蓝图是个类”，是指**蓝图最终定义并生成了一个运行时类**，你可以像使用 C++ 类一样用它生成成百上千个实例。

### 三、 全部蓝图类型都是类吗？还是只有 Blueprint Class 是类？
**不是所有蓝图类型都是“可实例化的类”。只有“蓝图类（Blueprint Class）”及其派生（如关卡蓝图、控件蓝图、动画蓝图等）在编译后生成 `UClass`。**

结合我们之前梳理的蓝图类型，可以明确区分：

#### 1. 生成“类”的蓝图（Blueprint Class 体系）
这些蓝图继承自 `UBlueprint`，编译后都会生成 `UBlueprintGeneratedClass`，可以在世界中实例化或被调用：
* **蓝图类（Actor / Pawn / Character 等）**：最典型的类，可拖入场景。
* **关卡蓝图（Level Blueprint）**：每个关卡自带的特殊类，全局单例。
* **控件蓝图（Widget Blueprint）**：继承 `UUserWidget`，生成 UI 类。
* **动画蓝图（Anim Blueprint）**：生成动画实例类。
* **GameMode / PlayerController / AIController 等**：都是特殊的蓝图类。

#### 2. 不生成“类”的蓝图（辅助/数据类型）
这些虽然也叫“蓝图资产”（`.uasset`），但**不产生可实例化的 `UClass`**，而是作为数据容器、模板或契约存在：
* **蓝图宏库（Macro Library）**：本质是节点模板，编译期内联展开，无独立类。
* **蓝图函数库（Function Library）**：包含全局静态函数，不生成实例类。
* **蓝图接口（Blueprint Interface）**：定义函数签名（契约），本身不可实例化。其他类“实现”它以实现多态。
* **蓝图结构体（Structure / Struct）**：自定义数据类型（`UScriptStruct`），不是类，不能拥有函数和继承。
* **蓝图枚举（Enumeration / Enum）**：自定义整型常量集合（`UEnum`），不是类。
* **数据资产（Data Asset）**：纯数据容器（虽然底层是 `UDataAsset` 的子类，但不包含逻辑图表，通常不视为常规“蓝图类”）。

---

### 💡 总结对照表
| 蓝图类型 | 磁盘文件 | 编辑器对象 | 编译/存在形式 | 是否“类”（可实例化） |
| :--- | :--- | :--- | :--- | :--- |
| **蓝图类 (Actor等)** | `.uasset` | `UBlueprint` | `UBlueprintGeneratedClass` (`_C`) | ✅ 是 |
| **关卡蓝图** | 关卡内嵌 | `UBlueprint` | 关卡专属类 | ✅ 是（单例） |
| **控件/动画蓝图** | `.uasset` | `UWidget/AnimBlueprint` | 对应 GeneratedClass | ✅ 是 |
| **宏库 / 函数库** | `.uasset` | `UBlueprint` | 内联 / 静态函数 | ❌ 否 |
| **接口** | `.uasset` | `UBlueprint` | 契约（无实现） | ❌ 否（被实现） |
| **结构体 / 枚举** | `.uasset` | `UStruct/UEnum` | 数据类型 | ❌ 否 |

**回到你最初找不到 `BeginPlay` 的问题**：
如果你创建的是**结构体、枚举、宏库或接口**，它们根本不是“类”，没有 3D 世界生命周期，自然没有 `Event BeginPlay`。只有当你创建的是**继承自 `AActor` 的蓝图类**，并在**事件图表**中时，才具备 `BeginPlay` 事件。

如果你在源码层面（如 `UBlueprint` 或 `FBlueprintCompiler` 相关代码）想继续深挖编译细节，可以随时指明方向。

# 开发相关的知识

> 本章按“改引擎、读源码、定位问题”的视角整理目录。路径基于本机安装的 **UE 5.0.3**（`C:\Program Files\Epic Games\UE_5.0`，`Engine\Build\Build.version`：5.0.3 / CL 20979098 / `++UE5+Release-5.0`）。Launcher 安装版与 GitHub 源码版在 `Engine\Binaries`、`Engine\Source` 上的形态不同，下文会标注差异。

## 一、安装根目录（`...\UE_5.0`）

| 目录 | 功能 | 备注 |
| :--- | :--- | :--- |
| `.egstore` | Epic 启动器的安装元数据（版本清单、校验信息） | 用于更新、验证、修复安装；不要手动改 |
| `Engine` | 引擎本体：源码、二进制、Shader、默认配置、内置插件、独立工具 | 下面单独展开 |
| `FeaturePacks` | 可选内容包，`*.upack` | 如 `StarterContent.upack`、`TP_ThirdPersonBP.upack`；在编辑器里通过 Add Feature or Content Pack 导入工程 |
| `Samples` | 随安装附带的示例工程 | 5.0 里是 `PixelStreaming`、`StarterContent`；Lyra 不在这里，需从 Epic 单独获取 |
| `Templates` | 新建工程的模板 | `TP_Blank`、`TP_FirstPerson`、`TP_ThirdPerson`、`TP_TopDown`、`TP_VirtualRealityBP`、`TP_AEC_ArchvisBP` 等，决定新工程初始的 Content / Config |

## 二、`Engine` 目录

| 子目录 | 功能 | 备注 |
| :--- | :--- | :--- |
| `Binaries` | 预编译可执行文件与动态库，按平台分目录：`Win64`、`Linux`、`LinuxArm64`、`Mac`、`Android`、`IOS`、`DotNET`、`ThirdParty` | `Win64` 下有 `UnrealEditor.exe`、`UnrealEditor-Cmd.exe` 及大量第三方 dll；另有 `D3D12`、`Android` 等子目录放平台相关二进制 |
| `Build` | 构建与打包基础设施 | `BatchFiles`（`GenerateProjectFiles.bat`、`Build.bat`、`RunUAT.bat`）、各平台打包脚本（`Windows`、`Android`、`IOS`、`TVOS`、`HoloLens`）、`Build.version`；Launcher 版还有 `InstalledBuild.txt` 标记这是“已安装构建” |
| `Config` | 引擎级默认配置 | 全是 `Base*.ini`：`BaseEngine.ini`、`BaseGame.ini`、`BaseEditor.ini`、`BaseScalability.ini`（画质档位）、`BaseDeviceProfiles.ini`（设备分级）、`BaseInput.ini`、`ConsoleVariables.ini`（CVar）、`ShaderCategories.csv`。工程的 `Config\Default*.ini` 优先级更高，会覆盖这些 `Base` |
| `Content` | 引擎自带内容资产 | 编辑器 UI、默认材质、图标、字体等；打包时只烘焙被引用到的部分 |
| `DerivedDataCache` | DDC 派生数据缓存 | 存放 Shader 编译产物、距离场、光照等中间结果。可整体删除，代价是重建；改 `.usf` 后的大面积重编译与它直接相关 |
| `Documentation` | 本地文档 | Launcher 版基本为空，实际以在线文档为准 |
| `Extras` | 附加工具与资源 | `NatvisHelpers`、`VisualStudioDebugging`（VS 调试可视化器）、`UnrealVS`（VS 扩展）、`GPUDumpViewer`、`3dsMaxScripts`、`Maya*` 系列、`Redist`、`ThirdPartyNotUE` |
| `Intermediate` | 引擎自身构建的中间产物 | 编译 obj、UHT 生成的代码、Shader 中间文件；可删，触发重编 |
| `Plugins` | 引擎内置插件（37 个顶层分类） | `FX`（Niagara）、`Editor`、`Runtime`、`Developer`、`Experimental`（5.0 的 Chaos、Geometry Collection 等在这里）、`RenderGraphInsights`、`VirtualProduction`、`Media`、`Online`、`Compositing`、`AI`、`Animation` 等 |
| `Programs` | 独立工具程序 | `UnrealHeaderTool`（UHT，生成反射代码）、`ShaderCompileWorker`（SCW，Shader 编译子进程）、`UnrealLightmass`（光照烘焙）、`UnrealInsights`（性能分析）、`UnrealFrontend`、`CrashReportClient`、`LiveCodingConsole`、`BuildPatchTool`、`UnrealMultiUserServer`、`UnrealRecoverySvc` |
| `Shaders` | 全局 Shader 源码（`.usf` / `.ush`） | 分 `Private`、`Public`、`Shared`、`StandaloneRenderer`。注意：材质节点生成的 HLSL 不在这里，而是运行时由 `MaterialTranslator` 拼出来 |
| `Source` | 引擎 C++ 源码与构建目标 | 见下一节 |

### `Engine\Shaders` 细分

- `Private`：按特性分目录 —— `Nanite`、`Lumen`、`VirtualShadowMaps`、`TemporalSuperResolution`、`Strata`（5.1 起改名 Substrate）、`PostProcessing`、`GPUScene`、`RayTracing`、`ScreenSpaceDenoise`、`SSRT`、`DiaphragmDOF`、`MotionBlur`、`Bloom`、`InstanceCulling`、`HairStrands`、`Landscape`、`OIT`、`PathTracing`、`Tools`。
- `Public`：供其他模块 `#include` 的公共 `.ush`（类型、常量、工具函数）。
- `Shared`：引擎与外部工具（如 ShaderCompileWorker）共用的定义。
- `StandaloneRenderer`：不依赖完整引擎的独立渲染器（如 Slate 独立程序）用到的 Shader。

### `Engine\Config` 里最常改的三个

- `BaseEngine.ini`：渲染、网络、GC 等全局默认；`r.*` CVar 的默认值多在这里。
- `BaseScalability.ini`：Low/Medium/High/Epic/Cinematic 各档位的具体设置。
- `ConsoleVariables.ini`：启动时强制生效的 CVar，调试时最方便。

## 三、`Engine\Source` 目录

| 子项 | 功能 | 备注 |
| :--- | :--- | :--- |
| `Runtime` | 运行时模块，共 168 个；打包后游戏真正运行的代码 | 图形相关：`Core` / `CoreUObject` / `Engine`（对象与框架）、`RenderCore`（**RDG 就在这里**，见 `Private\RenderGraph*.cpp`）、`RHI` / `RHICore` / `D3D12RHI` / `VulkanRHI` / `OpenGLDrv`（RHI 抽象与各后端）、`Renderer`（延迟管线、Nanite、Lumen、VSM、VolumetricCloud 的 CPU 侧实现）、`Slate` / `SlateCore` / `UMG`（UI）、`Experimental`（实验模块，5.0 的 Chaos 等） |
| `Editor` | 编辑器专用模块，共 123 个 | `UnrealEd`、`LevelEditor`、`ContentBrowser`、`MaterialEditor`、`Kismet`（蓝图编辑器）、`DetailCustomizations`、`PlacementMode`、`Sequencer`；只在编辑器目标中链接，不进发行包 |
| `Developer` | 开发期工具与基础设施，共 115 个 | `DerivedDataCache`、`ShaderCompiler`、`TargetPlatform`、`MessageLog`、`Settings` 等；同样不进发行包 |
| `Programs` | 给 `Engine\Programs` 下独立工具使用的模块，共 14 个 | `UnrealHeaderTool`、`UnrealLightmass`、`UnrealBuildTool`、`AutomationTool`、`UnrealTraceServer`、`TextureShare`；`UnrealBuildTool` 用 C# 写，在 `Engine\Binaries\DotNET\UnrealBuildTool` |
| `ThirdParty` | 第三方库的构建封装，共 109 个 | 每个库一个目录，内含 `<Lib>.Build.cs` 与 `include` / `lib`；引擎与插件通过它引用第三方依赖 |
| `UnrealEditor.Target.cs` | 编辑器构建目标 | 定义编辑器目标包含哪些模块、用哪种配置（Development / DebugGame / Shipping） |
| `UnrealGame.Target.cs` | 游戏（独立运行）构建目标 | 定义打包后的游戏包含哪些模块；很多 Editor / Developer 模块在这里被排除 |

### 图形开发最常进的几个位置（UE 5.0）

| 想看什么 | 去哪里 |
| :--- | :--- |
| RDG 本身 | `Runtime\RenderCore\Private\RenderGraph*.cpp`（`RenderGraphBuilder.cpp`、`RenderGraphResources.cpp`、`RenderGraphPass.cpp`…）与 `Public\RenderGraphBuilder.h` |
| 一帧的 Pass 顺序 | `Runtime\Renderer\Private\SceneRendering.cpp`（`FDeferredShadingSceneRenderer::Render()`） |
| 各渲染特性 | `Runtime\Renderer\Private\` 下的 `Nanite\`、`Lumen\`、`VirtualShadowMaps\`、`PostProcess\`、`RayTracing\`、`Strata\`、`InstanceCulling\`、`OIT\`、`VT\`；体积云在 `VolumetricCloudRendering.cpp` |
| 对应 Shader | `Engine\Shaders\Private\` 下同名特性目录 |
| RHI 后端 | `Runtime\D3D12RHI`、`Runtime\VulkanRHI`、`Runtime\OpenGLDrv`；抽象层在 `Runtime\RHI` |


## 主要读的文件夹
大体正确，但这三个只是**主干**；只读它们会遇到两种断裂：不知道场景数据从哪来，也不知道 shader 从哪来。所以更准确的说法是“**RHI + RenderCore + Renderer 是主干，Engine（场景/材质）+ Engine\Shaders 是另外两条必要线，D3D12RHI 是底层后端**”。

### 三个模块各自负责什么（5.0 实际规模）

| 模块 | 负责 | 规模 |
|---|---|---|
| `RHI` | 抽象接口层：资源类型、命令列表、PipelineState、DescriGptor | 26 个公开头 |
| `RenderCore` | `FShader` 与参数绑定、UniformBuffer、PixelFormat、**RDG（RenderGraph）** | 55 个 cpp |
| `Renderer` | 一帧怎么组织：`FSceneRenderer`、MeshDrawCommand、BasePass/光照/后处理、Nanite/Lumen/VSM | 263 个 cpp |

顺序不能反：**RHI（怎么发一条命令）→ RenderCore（资源和依赖怎么管）→ Renderer（一帧的 Pass 怎么排）**。反过来读，会一直卡在类型定义上。

### 只读这三个会缺的四块

1. **场景数据从哪来**：`Runtime\Engine`。`FPrimitiveSceneProxy`、`USceneComponent`、`UMaterial`、`UWorld` 都在这里，`Renderer` 只负责消费 `FScene`。不懂这层，看到 `FScene` 就是凭空出现的数据。
2. **Shader 从哪来**：材质图 → `MaterialTranslator`（`Runtime\Engine\Private\Materials`）→ HLSL；手写 shader 在 `Engine\Shaders\Private`，且要和 `Renderer` 里的 Pass 一一对应着读（如 `BasePassPixelShader.usf` + `DeferredShadingCommon.ush`）。
3. **Shader 怎么变成 GPU 二进制**：`Developer\ShaderCompiler`、`Engine\Programs\ShaderCompileWorker`、DDC。这就是变体与 PSO 预编译那套东西的根源。
4. **真正的后端实现**：`D3D12RHI` / `VulkanRHI` / `OpenGLDrv`。RHI 只是抽象；barrier、descriptor heap、PSO 具体行为都在后端模块里。

### 建议的入门 6 个入口（都在 5.0 里存在）

- `Runtime\RHI\Public\RHI.h`、`RHIResources.h`、`RHICommandList.h`
- `Runtime\RenderCore\Public\RenderGraphBuilder.h`
- `Runtime\Renderer\Private\SceneRendering.cpp`（找 `FDeferredShadingSceneRenderer::Render()`）
- `Runtime\Renderer\Private\MeshDrawCommands.cpp`
- `Shaders\Private\BasePassPixelShader.usf` 与 `DeferredShadingCommon.ush`

### 两个避免浪费时间的问题

- **不要按目录顺序通读 `Renderer\Private`**（263 个 cpp）。按 Pass 切入：先搞清 `Render()` 的调用序列，再顺着一条 Pass 往下钻。
- `RHICore` 不用单独当作学习目标，它是 RHI 与后端之间的共享工具层（shader 参数校验、D3D 公共部分），用到时再看。

一句话：**Yes，但这三个是骨架；把 `Engine`（场景代理 + 材质翻译）和 `Engine\Shaders` 接上，才是完整的图形链路。**


# UE最短的一帧
下面这张图就是「UE 一帧渲染」的**主线代码地图**，按它从入口往下点函数就行。画的是 **PC / 主机延迟渲染路径（DeferredShadingRenderer）**，Movile、前向、Nanite/Lumen 分支会在对应位置岔开，但主干不变。

## 一、线程视角的顶层图（先建立“三条线在跑”的感觉）

```
GameThread                RenderThread                    RHIThread / GPU
─────────                 ───────────                     ──────────────
FEngineLoop::Tick
  └ UGameEngine::Tick
      └ UEngine::RedrawViewports
          └ FViewport::Draw
              └ FSceneViewport::Draw
                  └ EndDrawWindow ──ENQUEUE_RENDER_COMMAND──► ┐
                                                              │
Frame N+1 逻辑 ◄─────── 单帧落后 ───────►  Frame N 渲染命令生成 │
                                              FDeferredShadingSceneRenderer::Render
                                              （前端：生成 RHICommandList）
                                                                      │
                                                                      ▼
                                                        RHIThread 翻译命令
                                                        （IRHICommandContext::xxx）
                                                                      │
                                                                      ▼
                                                              GPU 执行 / Present
```

**要点**：
- 游戏线程不直接画东西，它只是把“画一帧”的任务 `ENQUEUE_RENDER_COMMAND` 丢给渲染线程 
- 渲染线程也不直接调图形 API，它把命令塞进 `FRHICommandList`，RHI 线程再翻译成 DX12/Vulkan 调用 
- 三者进度差一帧，由 `FFrameEndSync` 和 `RHIThreadFence` 仲裁，但**提交到 GPU 的顺序和单线程版本完全一致** 

## 二、渲染线程内部：`FDeferredShadingSceneRenderer::Render` 主链路

**入口文件**：`Engine/Source/Runtime/Renderer/Private/DeferredShadingRenderer.cpp`（UE5 里这个函数很长，1500+ 行，用 IDE 折叠看最好）

**在 Render 之前的一小段**（SceneRendering.cpp 里）：
```
FRendererModule::BeginRenderingViewFamily
  └ FSceneRenderer::CreateSceneRenderer   // 根据 FeatureLevel 选 Deferred / Mobile / Forward
      └ new FDeferredShadingSceneRenderer
          └ Render()                       // ★ 一帧的真正起点
```

**`Render()` 里面的主流程**（按执行顺序，标了源码里能搜到的关键函数名）：

```
FDeferredShadingSceneRenderer::Render
│
├─[0] 帧前准备
│   ├ GRenderTargetPool.TransitionTargetsWritable
│   ├ SceneContext.Allocate                    // 分配 SceneColor / Depth 等全局 RT
│   ├ GSystemTextures.InitializeTextures
│   └ FScene::UpdateAllPrimitiveSceneInfos     // CPU 端图元数据同步到 GPU（GPU Scene 上传）
│
├─[1] InitViews   ← SceneVisibility.cpp        ★ 可见性核心
│   ├ PreVisibilityFrameSetup
│   ├ ComputeViewVisibility
│   │   ├ 视锥剔除 FrustumCull（ParallelFor 并行）
│   │   ├ 遮挡剔除（上一帧的遮挡查询结果在这里被消费）
│   │   └ 生成 FViewInfo 里的可见 Primitive 列表
│   ├ PostVisibilityFrameSetup
│   ├ InitRHIResources（View UniformBuffer 等）
│   └ 半透明排序
│
├─[2] Distance Field / Lumen Scene 更新（若启用）
│
├─[3] RenderPrePass  ← DepthRendering.cpp       ★ Z-PrePass
│   ├ 只写深度，不写颜色
│   ├ 生成 HiZ（Hierarchical Z-Buffer），供后续遮挡剔除和 SSR 用
│   └ 三种模式：Disabled / OcclusionOnly / Complete（由 r.EarlyZPass 控制）
│
├─[4] RenderOcclusion                          // 遮挡查询，结果下一帧 InitViews 用
│   └ BeginOcclusionTests
│
├─[5] RenderShadowDepthMaps ← ShadowDepthRendering.cpp
│   ├ CSM 级联阴影
│   ├ 点光/聚光 Shadow Atlas
│   ├ VSM（Virtual Shadow Map，UE5）
│   └ 距离场阴影
│
├─[6] RenderBasePass ← BasePassRendering.cpp   ★ 写 GBuffer
│   ├ 若 bDBuffer：先做 Deferred Decal 的 DBuffer
│   ├ BeginRenderingGBuffer
│   ├ RenderBasePassInternal
│   │   ├ （UE5）RenderNaniteBasePass 走 Nanite 路径
│   │   └ 传统 Static/Dynamic Mesh DrawCommand
│   └ 产出：
│       GBufferA: Normal + PerObjectGBufferData
│       GBufferB: Metallic/Specular/Roughness/ShadingModel
│       GBufferC: BaseColor + AO
│       GBufferD/E: 自定义数据
│       SceneColor (Emissive 预累加)
│       VelocityBuffer
│
├─[7] RenderAmbientOcclusion（SSAO / GTAO）
│   └ Lumen Screen Probe Gather（若开 Lumen）
│
├─[8] RenderLights ← LightRendering.cpp        ★ 延迟光照
│   ├ AddClusteredDeferredShadingPass   // 大量小光源批量处理（Light Grid）
│   ├ Standard Deferred                 // 体积光 / 带阴影 / 带 LightFunction 的光
│   └ SimpleLights                      // 无阴影的简单光
│
├─[9] RenderDeferredReflectionsAndSkyLighting
│   ├ SSR（屏幕空间反射）或 Lumen Reflections
│   └ SkyLight（含 IBL）
│
├─[10] SkyAtmosphere / VolumetricCloud / VolumetricFog
│
├─[11] SingleLayerWater（若场景有水）
│
├─[12] RenderFog（高度雾 / 局部雾体积）
│
├─[13] RenderTranslucency ← TranslucentRendering.cpp   ★ 半透明（前向）
│   ├ 从后往前排序
│   ├ 逐物体 forward 渲染，读 GBuffer 深度做软粒子/折射
│   └ RenderDistortion（扭曲）
│
├─[14] AddPostProcessingPasses ← PostProcess*.cpp      ★ 后处理链
│   ├ Bloom / DoF / MotionBlur
│   ├ SSR（若没在延迟阶段做）、SSAO 应用
│   ├ Tonemapper（含 ColorGrading、EyeAdaptation）
│   ├ TAA / TSR / FXAA
│   └ Slate UI 合成
│
└─[15] GraphBuilder.Execute()                  // RDG 执行所有已注册的 Pass
```

> 这是简化版主线。真读代码时会看到很多 `if (ViewFamily.EngineShowFlags.XXX)` 分支，先跳过，只追默认开的那条路径。完整 pass 列表在 `Render()` 里按注释段就能对上 

## 三、RDG：现代 UE 里的“pass 都跑在哪”

UE5 里几乎上面每个带“Render”前缀的 pass 都不是直接画，而是 `GraphBuilder.AddPass(...)` 注册一个 lambda，最后统一执行 。所以读代码时要分两段：

```
设置阶段（Setup）：
  RenderXxx()
    └ GraphBuilder.AddPass(参数, FRHICommandList& RHICmdList {
           // 执行阶段（Execute）才跑的 lambda
           RHICmdList.DrawIndexedPrimitive(...)
       })

FRDGBuilder::Execute()
  ├ 编译 pass 依赖图
  ├ 裁剪没被消费的资源
  └ 按依赖并行/串行执行 lambda，把命令录进 RHICommandList
```

**记住一句话**：`Render()` 里看到的都是“声明要画什么”，真正“画”发生在 `Execute()` 里跑 lambda 的时候。这解释了为什么断点打在 `RenderBasePass` 里，调用栈看起来不像在执行绘制 。

## 四、读代码时的 5 个锚点（建议按这个顺序下钻）

1. **`FDeferredShadingSceneRenderer::Render`** —— 通读一遍，用 IDE 折叠，只看函数调用不看实现，把 [0]~[15] 这十几段位置记下来
2. **`InitViews` / `ComputeViewVisibility`** —— 搞清“什么东西会被画”，重点看 `PrimitiveVisibilityMap`、`FViewInfo`
3. **`RenderBasePassInternal`** —— 搞清“GBuffer 怎么填”，重点看 `FMeshPassProcessor` 体系：`BasePassRendering.cpp` 里的 `FBasePassMeshProcessor`
4. **`RenderLights` → `AddClusteredDeferredShadingPass` / 标准延迟光照** —— 搞清光源怎么作用于 GBuffer，shader 在 `Engine/Shaders/Private/DeferredLightPixelShaders.usf`
5. **`AddPostProcessingPasses`** —— 后处理每个效果一个文件，都在 `Renderer/Private/PostProcess/` 下，按需看

Shader 侧对应目录：`Engine/Shaders/Private/` 下 `BasePassPixelShader.usf`、`DeferredShading*.usf`、`Translucent*.usf` 和上面 C++ 的各 pass 一一对上。

## 五、几个容易读岔的地方（提前打预防针）

- **行号别信任何博客**：UE4.26、UE5.0、UE5.3、UE5.5 的 `DeferredShadingRenderer.cpp` 结构差很多，网上“532 行是 Render 入口”这种只在特定版本成立。用函数名搜，别用行号
- **Nanite 是岔道**：开了 Nanite 后 BasePass 会走 `RenderNaniteBasePass`，和传统 `MeshDrawCommand` 是两套代码，读之前先确定你关注哪个
- **Lumen 也是岔道**：它会在 [1] 之后更新 Surface Cache、在 [7] 做 Screen Probe Gather、在 [9] 替换 SSR，注意 `GetViewPipelineState(View).DiffuseIndirectMethod == Lumen` 这种分支
- **Mobile 是另一棵树**：`MobileShadingRenderer.cpp` 里的 `FMobileSceneRenderer::Render`，和延迟路径不共享主流程
- **Editor 视图模式**（Unlit / LightingOnly 等）会强制走动态路径，调试时如果怀疑“怎么和我代码不一致”，先切回 Lit 再看 

---

按这张图追完一遍，你对“一帧到底发生了什么”会有具体到函数级的画面。下一步可以在任意一个你最关心的 pass 里停下，比如**光照**或**BasePass**，把那个 pass 内部的 `FMeshPassProcessor` → `FMeshDrawCommand` → shader 的下钻路径单独拆开讲。

要不要挑一个你最想深入的阶段（BasePass / 阴影 / 延迟光照 / Lumen / 后处理），我按源码行把那条支线再展开一层？
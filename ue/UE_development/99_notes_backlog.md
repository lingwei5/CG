# 待研究问题与零散笔记

原笔记末尾的待办问题与关键词记录，尚未展开成正文，按原文收录。

## 渲染与主循环

- TickGroup
- `UWorld->Tick()`：world 在哪里？对应 `LaunchEngineLoop.cpp` 中的 `Tick()`（约 5209 行）与 `GEngine->Tick`
- `FDynamicRHI* GDynamicRHI`
- `ENQUEUE_RENDER_COMMAND`
- GraphBuilder 是否实现了 Vulkan 1.0 中 render pass、sub pass 等概念
- 各种 component（light、camera 等）：`UActorComponent`、`UPrimitiveComponent`
- `FRenderCommand`
- `GraphTask`

## 编辑器与资源

- 纹理资源、编辑器
- 材质编辑器
- 蓝图编辑器
- RenderDoc 已经可以抓帧，但还不清楚如何查看；需要先熟悉渲染流程，以及自己的代码在哪一步被调用。先跑通，再研究。
- 地形、植被、云、海
- 能不能直接启动场景 level 而不是空 level？目前有哪些 level？在编辑器中如何操作？

## 蓝图与 C++ 交互

- 自定义 Actor 后创建蓝图子类，在蓝图里添加组件；蓝图编辑器的编译在做什么
- 蓝图与 C++ 的交互：蓝图调用 C++ 函数、C++ 调用蓝图函数、蓝图调用蓝图函数、C++ 调用蓝图中调用的 C++ 函数、C++ 调用蓝图中调用的蓝图函数
- 蓝图编辑器里要将 component 对齐到 DefaultSceneRoot，方便旋转、平移操作

## 其他

- `Instanced` 在序列化和网络复制里的具体行为
- 用 Delta 实现帧率无关
- Shipping 版本只能在编辑器里打包吗？能不能用 VS Code 启动？不同版本的区别还不清楚
- 当前实现方式是否有问题：没有独立的 shader 文件，也不清楚写的代码在哪里被调用；是否应该直接启动 Shipping 版本，省去各种 Pass

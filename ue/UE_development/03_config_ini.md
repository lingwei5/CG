# 配置文件（INI）

UE 的 `Config/*.ini` 使用自定义的类 INI 格式，由 `FConfigCacheIni` 解析。它比标准 INI 多几个关键特性，尤其是**数组操作符**和**分层合并**。

## UE 的 INI 文件有哪些基本语法

### 文件位置与分层

| 层级 | 路径 | 说明 |
|---|---|---|
| 引擎基线 | `Engine/Config/Base*.ini` | 只读，供引擎自带的默认值 |
| 项目默认 | `<Project>/Config/Default*.ini` | 团队配置，纳入版本管理，日常修改的就是这里 |
| 用户/运行时 | `<Project>/Saved/Config/<Platform>/*.ini` | 最高优先级，编辑器/运行时会写入 |

加载后优先级从高到低为 `Saved > Default > Base`。标量键由高优先级覆盖低优先级；数组则先继承低层，再依次应用 `+`、`-`、`!`。

常见文件：`DefaultEngine.ini`、`DefaultGame.ini`、`DefaultInput.ini`、`DefaultEditor.ini` 等。

### 基本结构

```ini
; 分号是唯一的注释符号，可整行也可行尾
[/Script/WindowsTargetPlatform.WindowsTargetSettings]
DefaultGraphicsRHI=DefaultGraphicsRHI_DX12
+D3D12TargetedShaderFormats=PCD3D_SM6

[/Script/EngineSettings.GameMapsSettings]
GameDefaultMap=/Game/Maps/Main.Main
bUseSplitscreen=False
```

- **节头**：`[名称]` 单独占一行。
- **键值**：`Key=Value`。
- **注释**：只用 `;`，`#` 不是注释，会被当作普通字符或导致解析异常。
- 节名和键名**不区分大小写**；但拼写错误不会报错，只会静默失效。

### 数组操作符

数组操作符是 UE INI 的核心特性，只对数组/多值属性有意义：

```ini
+Key=Value    ; 追加一项（即使重复也会追加）
-Key=Value    ; 移除匹配项（常用于删掉引擎基线里的默认项）
!Key          ; 清空该键对应的整个数组（注意没有等号）
Key=Value     ; 标量覆盖；对数组则是覆盖式赋值
```

典型用法是继承后修改：

```ini
; 清掉上层累积，再重新加
!MapsToCook
+MapsToCook=(FilePath="/Game/Maps/Main")
```

### 值类型的写法

```ini
; 布尔 / 数字
bUseSplitscreen=False
MaxFPS=60
; 枚举（直接写枚举名）
DefaultGraphicsRHI=DefaultGraphicsRHI_DX12
; 字符串（含空格、逗号等特殊字符时加双引号）
GameDefaultMap=/Game/Maps/Main.Main
FriendlyName="My Project, Inc."
; 结构体：圆括号内 Key=Value，可嵌套
+CustomProfile=(Name="A",Location=(X=0,Y=0,Z=0),bEnabled=True)
; 数组元素：逗号分隔 或 每行一个 +Key=
+GameModeClassAliases=(Key="Test",Value="/Game/...")
```

### 与 C++ 的绑定关系

```cpp
UCLASS(config=Engine, defaultconfig)
class UMySettings : public UObject
{
    UPROPERTY(config, EditAnywhere)
    bool bEnableFeature = true;           // → bEnableFeature=True

    UPROPERTY(config)
    TArray<FString> ExtraPaths;           // → +ExtraPaths=/Game/...
};
```

- `config=Engine` → 落在 `DefaultEngine.ini`
- `config=Game` → 落在 `DefaultGame.ini`
- 结构体成员也需 `config` 才能被序列化进 ini。

### 常见注意事项

- 改了 `Default*.ini` 后，若 `Saved/Config` 里存在更高优先级的同名键，改动会被覆盖，需要删除或同步 `Saved` 下的配置。
- 数组用 `+` 重复添加会产生重复项，去重要用 `.`（或改用 `!` 清空后重加）。
- `!Key` 后面**不要**写 `=`。
- 值里 `)`、`,` 需要成对且正确嵌套，否则结构体解析失败且往往无明确报错。
- 行尾多余的 `\` 或跨行结构体需要保证括号平衡。
- 节头前不要加空格或 BOM，标准 UTF-8（含中文建议 UTF-8 with BOM 或全英文）。

## UE 的 INI 节名有哪些命名规则

### "字母字符串"的含义

UE 官方文档对节名的描述是：*"Section names are alphabetic strings you can set to any value."* 这里的 **alphabetic string（即"字母字符串"）指的是"一段文本/字符串"，而不是"只能由 26 个英文字母组成"**。文件里到处都是含 `.`、`/`、`_`、`@`、数字的节名，比如 `[Core.Log]`、`[/Script/Engine.Engine]`、`[PostProcessing@2]`、`[ConsoleVariables]`。

因此，**节名几乎可以使用任意可见字符**（字母、数字、点、斜杠、下划线、连字符、`@` 等都常见）。

### 命名的约定与边界

真正需要注意的不是"字符集限制"，而是几个"约定俗成的边界"：

- **不要包含 `[` `]`**：方括号是节头的定界符，写进去会破坏解析。
- **`=` 属于键值行，不写在节名里**。
- **大小写不敏感**：官方文档明确"命名对比不区分大小写"（`[systemsettings]` 和 `[SystemSettings]` 等效）。
- **行首 `;` 是注释**，不是节名的一部分。

## UE 的 INI 节名有哪些形态，类路径是什么

节名有两种形态：普通节名，以及类路径 / 对象路径型节名。

### 普通节名

```ini
[MyConfigSection]     ; 自定义的名字，纯分组
[Core.Log]            ; 引擎认识的特殊名字
[SystemSettings]      ; 引擎认识的特殊名字
```

普通节名就是一个标识符字符串，可以自己起，也可以是约定好的特殊名。

没有对应 UObject 的普通命名节，供代码手动 `GConfig->GetXxx(..., TEXT("URL"), ...)` 读取，比如 `[URL]`、`[Internationalization]`，以及 `[/Script/Engine.RendererSettings]` 之外的自定义段。

自定义节名需要被引擎或代码"认领"：自行命名的 `[MyConfigSection]` 在语法上完全合法、也能被加载，但如果没有代码去手动查询它，里面的键值就没有任何效果——引擎不会自动把它映射到某个类。

### 类路径 / 对象路径型节名

```ini
[/Script/Engine.Engine]                    ; C++ 类：/Script/ + 模块名 + . + 类名
[/Script/EngineSettings.GameMapsSettings]   ; 同上
[/Game/Blueprints/BP_Foo.BP_Foo_C]         ; 蓝图资产：内容路径 + 资产名._C
```

这类节名不是任意的字符串，而是一个**引擎能解析、用来定位到具体类或资产的路径**，格式固定为：

```
/Script/<模块名>.<类名>      → 指向 C++ 原生类
/<内容路径>/<资产名>.<资产名>_C → 指向蓝图资产
```

UE 的对象路径体系用前置"虚拟根"区分来源：`/Script/` 表示"编译进二进制的 C++ 类"，`/Game/` 表示"Content 目录下的蓝图资产"。点号后面的部分是"包名.对象名"。

#### 绑定 UObject 默认对象（CDO）

`[/Script/<模块名>.<类名>]` 型节名绑定 UObject 默认对象（CDO），类名去掉 `U`/`A` 前缀：

```ini
[/Script/Engine.Engine]              ; UEngine
[/Script/EngineSettings.GameMapsSettings] ; UGameMapsSettings
[/Script/WindowsTargetPlatform.WindowsTargetSettings]
```

这里写的键必须对应 C++ 中标记了 `config` 说明符、且类标记了 `config=Engine`（或 `Game` 等）的 `UPROPERTY` 成员。

## UE 的 INI 有哪些特殊节头

节名在**语义上**分为两类：**被引擎/代码硬编码识别的"特殊节名"**，以及**自定义、需手动消费的"自定义节名"**。特殊节名不是随便起的，而是引擎内部写死了含义，写在里面会被特定系统读取：

| 节头 | 作用 |
|---|---|
| `[SystemSettings]` | 与性能/画质相关的控制台变量（`r.XXX=...`），按平台/画质档应用 |
| `[SystemSettingsEditor]` | 同上，但只在编辑器下生效 |
| `[ConsoleVariables]` | 另一处设置控制台变量默认值的常用节（优先级高于 SystemSettings） |
| `[Startup]` | 引擎/编辑器启动时执行的控制台命令与变量 |
| `[Core.Log]` | 各日志分类的输出级别（如 `LogTemp=warning`） |
| `[URL]` / `[Paths]` | 启动地图、游戏名、以及各种目录路径映射等引擎启动参数 |
| `[/Script/模块名.类名]` | **类配置节**：下面的键值映射到某个 `UCLASS` 中标了 `Config` 的属性（最核心、最常见） |
| `[/Script/插件名.类名]` | 同上，但目标类来自插件 |
| `[/Path/资产名.资产名_C]` | 蓝图/资产的配置节（指向 Content 里的 `.uasset`） |
| `[ScalabilitySettings]` 及 `[某组@档位]` | 可延展性（Scalability）分档设置，如 `[PostProcessing@2]` |
| DeviceProfile 相关节 | 按设备档位覆盖控制台变量 |

表中带 `/` 和 `.` 的三类节名（`[/Script/模块名.类名]`、`[/Script/插件名.类名]`、`[/Path/资产名.资产名_C]`）属于"**类路径 / 对象路径**"型节名——它们看起来特殊，本质只是"用一个路径字符串当节名"，使引擎知道这段配置归属哪个类或资产。

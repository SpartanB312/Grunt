# Grunteon

[English](README.md) · [正體中文](README.zh-TW.md) · **简体中文** · [Deutsch](README.de.md) · [Русский](README.ru.md) · [日本語](README.ja.md)

**以 Kotlin 编写的 JVM 字节码混淆器与转换框架，也是 [Grunt](https://github.com/SpartanB312/Grunt) 的第三代。**

Grunteon 结合并行转换流水线、Flow IR、SSA IR，以及集成的 C++／JNI 原生编译流程。它可以重构 JVM 控制流、加密常量、隐藏引用、重命名类与成员，并将指定方法编译成原生库，封装到输出 JAR 中。Compose 桌面编辑器与 JSON 命令行入口共用同一套引擎；另提供以队列处理工作的 HTTP 后端。

Grunteon 3.0.0 仍在开发中，这一代的开发始于 2025 年 11 月。实验功能与未完成项目请见[开发状态](#status)。

## 目录

- [功能总览](#features)
- [控制流与中间表示](#controlflow)
- [原生混淆](#native)
- [执行流程](#pipeline)
- [快速入门](#quick-start)
- [插件扩展](#extensions)
- [仓库结构](#repository)
- [开发状态](#status)
- [文档索引](#documentation)
- [社区](#community)
- [许可证](#license)
- [Stargazers · Star 数量变化](#stargazers)

<a id="features"></a>

## 功能总览

[内置注册表](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/TransformerRegistry.kt)包含 **38 个转换器**，其中也包含诊断工具与后处理。Yapyap 和 GLSL 另提供 **4 个可选转换器**。每个项目都有独立设置，并可指定在流水线中的执行位置。

| 分类 | 转换器 | 功能 |
| --- | --- | --- |
| [控制流](manual/USER_GUIDE.zh-CN.md#controlflow) | `ControlflowFlattening`, `ControlflowJump`, `ControlflowFlatteningSSA` | 以 dispatcher 进行扁平化，加入不透明分支、假路径，以及实验性的 SSA 区域扁平化。 |
| [IR 诊断](manual/USER_GUIDE.zh-CN.md#flow-ir-round-trip) | `FlowIRRoundTrip`, `SSARoundTrip` | 将方法导入 IR 再导出，检查转换与验证行为。 |
| [常量与算术](manual/USER_GUIDE.zh-CN.md#encryption) | `NumberBasicEncrypt`, `StringArrayedEncrypt`, `ArithmeticSubstitute` | 替换数字常量与算术表达式；把字符串移入加密池并产生解码程序。`StringArrayedEncrypt` 在界面中显示为 **StringBasicEncrypt**。 |
| [调用重定向](manual/USER_GUIDE.zh-CN.md#redirect) | `InvokeProxy`, `FieldAccessProxy`, `InvokeDispatcher` | 为方法与字段访问建立代理，或通过 dispatcher 集中分派调用。 |
| [重命名](manual/USER_GUIDE.zh-CN.md#renaming) | `ClassRenamer`, `FieldRenamer`, `MethodRenamer`, `LocalVarRenamer`, `MixinClassRenamer`, `MixinFieldRenamer` | 依可设置字典重命名类与成员，结合方法继承关系分析，并提供 Mixin 专用处理。 |
| [运行时材料与分析诱饵](manual/USER_GUIDE.zh-CN.md#antidebug) | `RuntimeMaterial`, `AntiLLM` | 产生会受运行环境影响的密钥材料，供引用混淆使用；或注入干扰分析的字符串、注解与资源。 |
| [优化与清理](manual/USER_GUIDE.zh-CN.md#optimization) | `ClassShrink`, `DeadCodeRemove`, `EnumOptimize`, `KotlinClassShrink`, `MethodInliner`, `SourceDebugInfoHide`, `StringEqualsOptimize` | 移除指定元数据与冗余指令、内联符合条件的方法，以及应用枚举与字符串的特定改写。 |
| [字段、参数与额外类](manual/USER_GUIDE.zh-CN.md#miscellaneous) | `DeclaredFieldsExtract`, `ParameterObfuscate`, `TrashClassGenerator` | 将符合条件的静态常量初始化移入 `<clinit>`、隐藏参数类型，并产生额外类。 |
| [反射与类结构](manual/USER_GUIDE.zh-CN.md#other) | `ReflectionSupport`, `ReferenceObfuscate`, `DecompilerCrasher`, `FakeSyntheticBridge`, `ShuffleMembers`, `Watermark` | 保留并重映射能辨识的反射字符串字面量；通过 `invokedynamic` 隐藏方法引用；改动元数据、标志与成员顺序，以及加入水印。 |
| [原生编译准备](manual/USER_GUIDE.zh-CN.md#native) | `NativePreProcessor`, `NativeCandidate` | 通过 Java 辅助方法桥接 JVM 动态操作，并标记要进行原生编译的方法。 |
| [资源后处理](manual/USER_GUIDE.zh-CN.md#post-process) | `PostProcess` | 更新 manifest、`plugin.yml`、`bungee.yml`、`fabric.mod.json`、`velocity-plugin.json` 中的入口映射，并清除内部转换标记。 |

类／成员筛选器与命名字典控制处理范围及产生的名称。桌面编辑器依注册的设置类型显示参数，包含插件参数，并以 JSON 保存工作。[用户手册](manual/USER_GUIDE.zh-CN.md)说明每个设置的意义、默认值、可用值与实际限制。

<a id="controlflow"></a>

## 控制流与中间表示

**Flow IR** 保留 JVM 指令、操作数栈与局部变量的 frame、控制流边和异常区域。`ControlflowFlattening` 选择区域后，依兼容的入口 frame 将块分成多个 dispatcher island，再以状态桥接块把进入边导向 dispatcher。可设置的机制包含：由产生的 processor 方法计算状态键、假 switch case、共用垃圾路径终点、块排列打乱，以及在 dispatcher switch 下方放置无关块。

`ControlflowJump` 加入不透明分支、改写后的条件跳转、假循环、dispatcher 落点垃圾块，以及可选的异常桥接。谓词 processor 可使用运行时随机界限，仍维持预先确定的分支结果。产生的状态键与谓词辅助方法也能标记为后续原生编译的候选。

**SSA IR** 明确表示值与块参数，用于实验性的区域扁平化，以及原生后端的标量直接转译。Flow／SSA round-trip 转换器用于诊断；控制流转换器也提供字节码验证及方法大小或复杂度限制。

实现入口：[Flow 图](grunt-ir/src/main/kotlin/net/spartanb312/grunt/ir/flow/core/FlowGraph.kt) · [Flow 扁平化器](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/process/FlowControlFlowFlattener.kt) · [Jump 转换器](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/ControlflowJump.kt) · [SSA 表示](grunt-ir/src/main/kotlin/net/spartanb312/grunt/ir/ssa/core/SSAFunction.kt)

<a id="native"></a>

## 原生混淆

原生流程在 JVM 转换之后执行。`NativePreProcessor` 将 `invokedynamic`、`ConstantDynamic` 及指定的 `MethodHandle` 调用移入 Java 桥接方法；`NativeCandidate` 规则或包含注解选定方法，再由扫描器与验证器判定可转译的范围。

C++ 后端提供三条转译路径：

| 路径 | 适用范围 | 产生的实现 |
| --- | --- | --- |
| `PrimitiveInt` | 支持范围较窄的静态 `int` 方法 | 直接产生整数表达式，所需的运行时支持较少。 |
| `SsaDirect` | 具有 SSA 表示且符合条件的静态基本类型标量方法 | 将 SSA 值、分支与块参数转成 C++ 变量及控制流。 |
| `FullJvm` | 支持范围内的实例／静态方法、引用、字段、调用、数组、异常与 monitor | 以 JNI 辅助程序将 JVM 指令转成 C++，并为接口方法与类初始化器建立代理。 |

运行时支持包含类／成员 handle 缓存、局部引用跟踪、异常分派、monitor 处理与基本类型 intrinsic。产生的 C++ 可拆成多个源文件。编译器模式涵盖 GNU 风格、MSVC 风格与 Zig；Zig 提供 Windows、Linux、macOS 的 x86-64 与 AArch64 目标预设。

编译成功后，Grunteon 将原生库嵌入 JAR、注入依平台选择库的加载器，并回写通过验证的方法。原生编译默认关闭；默认会跳过不支持的方法，编译失败则保留 JVM 字节码，也可设置遇到失败就中止工作。候选规则、工具链与目标设置请见[原生设置与示例](manual/USER_GUIDE.zh-CN.md#native)。

实现入口：[验证器](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/nativecode/NativeValidator.kt) · [C++ 后端](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/nativecode/NativeCppBackend.kt) · [编译器](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/nativecode/NativeCompiler.kt) · [原生流程执行器](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/nativecode/NativePipelineRunner.kt)

<a id="pipeline"></a>

## 执行流程

```mermaid
flowchart LR
    WorkResources --> JvmObfuscation
    JvmObfuscation --> NativeObfuscation
    NativeObfuscation --> FinalOutput
```

1. **加载输入与依赖库。** 输入类和资源形成待输出的工作数据；依赖类提供引用解析及继承关系信息，依赖 JAR 不会复制到输出中。
2. **建立 JVM 流水线。** 启用的项目保留设置中的顺序，引擎检查顺序规则并拒绝不合法的组合。相邻的并行类操作合并成批次执行，串行操作与 barrier 负责同步。
3. **应用映射与跨转换器处理。** 重命名器收集映射，引擎在最后一个产生映射的重命名器之后插入 `MappingApplier`。`ReflectionSupport` 事先记录能辨识的字符串字面量，供应用映射时更新；`RuntimeMaterial` 为 `ReferenceObfuscate` 提供密钥材料；`PostProcess` 更新支持的资源入口。
4. **执行可选的原生阶段并写出 JAR。** 原生编译处理已转换的类；输出器纳入产生的类与资源，并应用归档设置。

实现入口：[引擎](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/Grunteon.kt) · [并行调度](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/PipelineBuilder.kt) · [运行阶段](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/pipeline/InternalStages.kt)

<a id="quick-start"></a>

## 快速入门

### 环境需求与构建

使用 **JDK 25** 构建与执行此版本。通用桌面 JAR 包含 **Windows x64、Linux x64、macOS x64、macOS arm64** 的 Compose 运行组件。原生输出的目标平台另行设置。

从成功的 [Grunteon CI 执行](https://github.com/SpartanB312/Grunt/actions/workflows/gradle.yml)下载 `grunteon-ui-universal-jar` 产物，或在仓库根目录构建。以下两个命令请分开执行，确保封装时使用刚构建好的核心 JAR。

```sh
./gradlew :grunt-bootstrap:jar :grunt-index:jar :grunt-ir:jar :grunt-main:jar
./gradlew :grunt-ui:packageUniversalUberJar
```

Windows PowerShell：

```powershell
.\gradlew.bat :grunt-bootstrap:jar :grunt-index:jar :grunt-ir:jar :grunt-main:jar
.\gradlew.bat :grunt-ui:packageUniversalUberJar
```

输出位置：`grunt-ui/build/compose/jars/Grunteon-3.0.0-all.jar`。

### 桌面编辑器

在 JAR 所在目录执行：

```sh
java --enable-native-access=ALL-UNNAMED -jar Grunteon-3.0.0-all.jar
```

1. 在 **General** 选择输入 JAR，于 **Libraries** 加入依赖库，并指定另一个输出路径。
2. 在 **Editor** 加入转换器、调整设置与执行顺序。从需要的功能开始加入；默认工作没有转换器。
3. 若需要原生编译，在 **Native** 设置，再使用 **Save Config** 与 **Run Obfuscation**。查看日志，并在程序原本的运行环境或宿主应用程序中测试输出。

### 命令行

同一个 JAR 也包含命令行入口。将 `input.jar` 放在旁边，并把以下示例存成 `config.json`。此示例执行数字／字符串常量加密与资源后处理；如有依赖库，请在 `libs` 填入实际路径。

```json
{
  "globalConfig": {
    "input": "input.jar",
    "output": "output.jar",
    "libs": []
  },
  "transformers": [
    {
      "config": {
        "type": "net.spartanb312.grunteon.obfuscator.process.transformers.encrypt.number.NumberBasicEncrypt.Config"
      }
    },
    {
      "config": {
        "type": "net.spartanb312.grunteon.obfuscator.process.transformers.encrypt.string.StringArrayedEncrypt.Config"
      }
    },
    {
      "config": {
        "type": "net.spartanb312.grunteon.obfuscator.process.transformers.PostProcess.Config"
      }
    }
  ]
}
```

```sh
java --enable-native-access=ALL-UNNAMED -cp Grunteon-3.0.0-all.jar net.spartanb312.grunteon.obfuscator.MainKt --config config.json
```

支持 `--config <path>` 与 `--config=<path>`，默认读取 `config.json`。相对路径以进程工作目录为基准。较复杂的工作可先在编辑器保存设置，再将 JSON 交给命令行入口执行。组合更多转换器前，请阅读[设置格式与顺序规则](manual/USER_GUIDE.zh-CN.md#configuration)。

<a id="extensions"></a>

## 插件扩展

| 插件 | 转换器 | 处理范围 |
| --- | --- | --- |
| [Yapyap](manual/USER_GUIDE.zh-CN.md#plugins) | `NumberSPECKEncrypt`, `NumberAttributeBasedEncrypt`, `StringAttributeBasedEncrypt` | SPECK 数字加密，以及配有运行时辅助程序的属性式数字／字符串加密池。 |
| [GLSL](manual/USER_GUIDE.zh-CN.md#glsl-obfuscator) | `GlslObfuscator` | 处理着色器资源：解析 include、重命名局部变量／参数／私有函数，并内联符合条件的函数。目前标为开发中。 |

插件 JAR 需另外构建：

```sh
./gradlew :grunt-yapyap:jar :grunt-glsl:jar
```

```powershell
.\gradlew.bat :grunt-yapyap:jar :grunt-glsl:jar
```

将需要的 JAR 从各模组的 `build/libs/` 复制到应用程序工作目录下的 `plugins/`，再重新启动。探索插件时会检查 manifest 元数据、API 版本与依赖关系，再注册转换器。包含插件类型的设置必须在插件加载后才能解析。这些插件实现未封装在核心 UI JAR 中。

开发自订扩展可从 [GruntPlugin](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/plugin/GruntPlugin.kt)、[PluginContext](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/plugin/PluginContext.kt) 与 [GLSL 入口](grunt-glsl/src/main/kotlin/net/spartanb312/grunt/glsl/GlslPlugin.kt)开始。

<a id="repository"></a>

## 仓库结构

| 模组 | 职责 | 入口 |
| --- | --- | --- |
| `grunt-main` | 引擎、设置、转换器、继承关系分析与原生流程 | [Grunteon.kt](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/Grunteon.kt) |
| `grunt-ir` | Flow／SSA IR、JVM 导入导出、验证器与 IR 工具 | [模组构建](grunt-ir/build.gradle.kts) |
| `grunt-index` | 类／成员元数据索引与 `.gi` 序列化 | [索引入口](grunt-index/src/main/kotlin/net/spartanb312/grunteon/index/Main.kt) |
| `grunt-bootstrap` | 启动与插件所用的外部类加载机制 | [ExternalClassLoader](grunt-bootstrap/src/main/java/net/spartanb312/everett/bootstrap/ExternalClassLoader.java) |
| `grunt-ui` | Compose Fluent 桌面应用程序与设置编辑器 | [App.kt](grunt-ui/src/main/kotlin/net/spartanb312/grunteon/ui/App.kt) |
| `grunt-backend` | Spring Boot HTTP API、Redis 队列、独立 JVM worker 与结果下载 | [后端手册](manual/USER_GUIDE.zh-CN.md#backend) |
| `grunt-yapyap` | 可选的加密扩展包 | [Yapyap.kt](grunt-yapyap/src/main/kotlin/net/spartanb312/grunt/yapyap/Yapyap.kt) |
| `grunt-glsl` | 着色器解析、分析、重命名与内联 | [GlslProcessor.kt](grunt-glsl/src/main/kotlin/net/spartanb312/grunt/glsl/shader/GlslProcessor.kt) |
| `grunt-testcase` | 供转换器测试使用的 Java 测试程序 | [模组构建](grunt-testcase/build.gradle.kts) |

<a id="status"></a>

## 开发状态

- `ControlflowFlatteningSSA` 在一般转换器清单中隐藏，并标为 **Experimental（实验性）**。Flow／SSA round-trip 转换器属于诊断工具。
- `NativePreProcessor`、`NativeCandidate` 与 `GlslObfuscator` 在源代码中标为 **Developing（开发中）**。原生支持逐方法验证；选为候选不代表一定能转换。
- `Cpp` 是已实现的原生后端；`Llvm` 只是预留的设置值，尚未实现。
- 常量池提取与 HardwareID 验证仍是项目路线图中的未完成项目。

功能选择会影响体积、执行成本与兼容性。反射支持处理能辨识的字符串字面量，无法涵盖任意计算出的名称。`EnumOptimize` 移除 `values()` 的数组复制，`StringEqualsOptimize` 改用哈希比较；这些转换存在可观察的语意差异，手册会在对应设置旁说明。

<a id="documentation"></a>

## 文档索引

每种语言各有一份完整用户手册，涵盖安装、设置格式、所有转换器设置、原生流程、插件、桌面偏好设置、后端与故障排查。

| 语言 | README | 用户手册 |
| --- | --- | --- |
| English | [README](README.md) | [User guide](manual/USER_GUIDE.md) |
| 正體中文 | [README](README.zh-TW.md) | [使用者手冊](manual/USER_GUIDE.zh-TW.md) |
| 简体中文 | [README](README.zh-CN.md) | [用户手册](manual/USER_GUIDE.zh-CN.md) |
| Deutsch | [README](README.de.md) | [Benutzerhandbuch](manual/USER_GUIDE.de.md) |
| Русский | [README](README.ru.md) | [Руководство пользователя](manual/USER_GUIDE.ru.md) |
| 日本語 | [README](README.ja.md) | [ユーザーガイド](manual/USER_GUIDE.ja.md) |

常用入口：[全局设置](manual/USER_GUIDE.zh-CN.md#global-config) · [筛选器](manual/USER_GUIDE.zh-CN.md#filters) · [字典](manual/USER_GUIDE.zh-CN.md#dictionaries) · [原生设置](manual/USER_GUIDE.zh-CN.md#native-pipeline) · [故障排查](manual/USER_GUIDE.zh-CN.md#troubleshooting)。

<a id="community"></a>

## 社区

问题与建议可到 [Discord](https://discord.gg/ysB2fMfeYW) 或 QQ 群 `554702632`。可复现的问题请通过 [GitHub Issues](https://github.com/SpartanB312/Grunt/issues)报告，尽可能附上相关设置、日志与最小输入示例。

<a id="license"></a>

## 许可证

| 元件 | 授权 | 授权全文 |
| --- | --- | --- |
| 核心仓库 | Apache License 2.0 | [LICENSE.md](LICENSE.md) |
| Yapyap 扩展 | PolyForm Strict License 1.0.0 | [Yapyap 授权](grunt-yapyap/LICENSE.md) |
| 原生代码实现 | PolyForm Strict License 1.0.0 | [原生代码授权](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/nativecode/LICENSE.md) |

<a id="stargazers"></a>

## Stargazers · Star 数量变化

[![Star 数量变化](https://starchart.cc/SpartanB312/Grunt.svg?variant=adaptive)](https://starchart.cc/SpartanB312/Grunt)

![仓库活动](https://repobeats.axiom.co/api/embed/ea2d273dbb7a9cb21f070102f01e31234afc2627.svg)

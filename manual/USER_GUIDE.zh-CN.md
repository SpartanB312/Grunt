# Grunteon 用户手册

[English](USER_GUIDE.md) · [正體中文](USER_GUIDE.zh-TW.md) · **简体中文** · [Deutsch](USER_GUIDE.de.md) · [Русский](USER_GUIDE.ru.md) · [日本語](USER_GUIDE.ja.md)

[项目 README](../README.zh-CN.md)

本手册适用于 Grunteon 3.0.0，涵盖桌面与命令行工作、所有内置转换器、原生流水线，以及此仓库提供的 Yapyap 与 GLSL 扩展。设置键及枚举值保留 JSON 中的原文。

## 目录

- [快速入门](#quick-start)
- [设置档与执行顺序](#configuration)
- [全局设置](#global-config)
- [类与成员筛选](#filters)
- [命名字典](#dictionaries)
- [优化](#optimization) — [DeadCodeRemove](#dead-code-remove), [EnumOptimize](#enum-optimize), [KotlinClassShrink](#kotlin-class-shrink), [ClassShrink](#class-shrink), [SourceDebugInfoHide](#source-debug-info-hide), [StringEqualsOptimize](#string-equals-optimize), [MethodInliner](#method-inliner)
- [控制流与 IR 诊断](#controlflow) — [ControlflowFlattening](#controlflow-flattening), [ControlflowFlatteningSSA](#controlflow-flattening-ssa), [ControlflowJump](#controlflow-jump), [FlowIRRoundTrip](#flow-ir-round-trip), [SSARoundTrip](#ssa-round-trip)
- [常量与算术](#encryption) — [ArithmeticSubstitute](#arithmetic-substitute), [NumberBasicEncrypt](#number-basic-encrypt), [StringArrayedEncrypt (StringBasicEncrypt)](#string-arrayed-encrypt)
- [字段、参数与额外类](#miscellaneous) — [DeclaredFieldsExtract](#declared-fields-extract), [ParameterObfuscate](#parameter-obfuscate), [TrashClassGenerator](#trash-class-generator)
- [运行时 material 与分析诱饵](#antidebug) — [AntiLLM](#anti-llm), [RuntimeMaterial](#runtime-material)
- [调用与字段重定向](#redirect) — [InvokeDispatcher](#invoke-dispatcher), [InvokeProxy](#invoke-proxy), [FieldAccessProxy](#field-access-proxy)
- [重命名](#renaming) — [ClassRenamer](#class-renamer), [FieldRenamer](#field-renamer), [MethodRenamer](#method-renamer), [LocalVarRenamer](#local-var-renamer), [MixinClassRenamer](#mixin-class-renamer), [MixinFieldRenamer](#mixin-field-renamer)
- [反射、引用与类元数据](#other) — [ReflectionSupport](#reflection-support), [FakeSyntheticBridge](#fake-synthetic-bridge), [ReferenceObfuscate](#reference-obfuscate), [DecompilerCrasher](#decompiler-crasher), [ShuffleMembers](#shuffle-members), [Watermark](#watermark)
- [原生混淆与编译](#native) — [NativePreProcessor](#native-pre-processor), [NativeCandidate](#native-candidate), [Native 流水线设置](#native-pipeline), [Zig 目标平台与资源 ID](#native-targets), [Native 示例](#native-example)
- [随源代码提供的扩展](#plugins) — [NumberSPECKEncrypt](#number-speck-encrypt), [NumberAttributeBasedEncrypt](#number-attribute-based-encrypt), [StringAttributeBasedEncrypt](#string-attribute-based-encrypt), [GlslObfuscator](#glsl-obfuscator)
- [后处理](#postprocess) — [PostProcess](#post-process)
- [桌面应用程序设置](#desktop)
- [可选 HTTP 后端](#backend)
- [故障排查](#troubleshooting)
- [源代码索引](#source-reference)

<a id="quick-start"></a>

## 快速入门

<a id="install"></a>

### 取得或构建应用程序

使用 JDK 25，先用 `java -version` 确认目前的 Java。从 [Grunteon CI](https://github.com/SpartanB312/Grunt/actions/workflows/gradle.yml)取得 `grunteon-ui-universal-jar` 产物，或从仓库根目录构建：

```sh
./gradlew :grunt-bootstrap:jar :grunt-index:jar :grunt-ir:jar :grunt-main:jar
./gradlew :grunt-ui:packageUniversalUberJar
```

```powershell
.\gradlew.bat :grunt-bootstrap:jar :grunt-index:jar :grunt-ir:jar :grunt-main:jar
.\gradlew.bat :grunt-ui:packageUniversalUberJar
```

构建输出 `grunt-ui/build/compose/jars/Grunteon-3.0.0-all.jar`。内含 Windows x64、Linux x64、macOS x64 与 macOS arm64 的桌面运行组件；这些平台与[原生编译目标](#native-targets)分开。

<a id="desktop-run"></a>

### 桌面版操作

在 JAR 所在目录启动。以下步骤使用英文界面标签。

```sh
java --enable-native-access=ALL-UNNAMED -jar Grunteon-3.0.0-all.jar
```

1. 开启 **General**。设置 **Input**、在 **Libraries** 加入依赖库，并选择不同的 **Output** 路径。
2. 开启 **Editor**。加入如 **DeadCodeRemove** 的转换器，选中后编辑设置，并依由上而下的顺序排列启用项目。
3. 用 **Save Config** 保存项目 JSON。点 **Run Obfuscation**，检查日志，并在与原输入相同的环境执行或加载产物。

<a id="cli-run"></a>

### 命令行操作

将输入 JAR 与 Grunteon JAR 放到工作目录。把此示例保存成 `config.json`。它只启用一项清理转换，原生编译维持关闭。

```json
{
  "globalConfig": {
    "input": "input.jar",
    "output": "output.jar",
    "libs": []
  },
  "transformers": [
    {
      "name": "Cleanup",
      "enabled": true,
      "config": {
        "type": "net.spartanb312.grunteon.obfuscator.process.transformers.optimize.DeadCodeRemove.Config"
      }
    }
  ]
}
```

使用同一个 JAR 执行命令行入口。若 Grunteon JAR 位于其他位置，请填实际路径。

```sh
java --enable-native-access=ALL-UNNAMED -cp Grunteon-3.0.0-all.jar net.spartanb312.grunteon.obfuscator.MainKt --config config.json
```

命令行接受 `--config <path>` 或 `--config=<path>`，默认 `config.json`。未指定 `--silent` 时，日志输出到控制台及 `logs/`；指定时不启用该日志器，但仍印出启动画面与运行时间。桌面版则接受 `--disablePlugin` 跳过外挂探索。

输入、输出、依赖路径与外挂目录等相对路径，均以进程工作目录为基准，不以 JSON 位置为基准。若输出已存在，引擎可能覆写。可执行 JAR 可试 `java -jar output.jar`；模组或库则在平常的宿主及依赖库下测试。

<a id="configuration"></a>

## 设置档与执行顺序

表中默认值以 JSON 字面量表示。默认 `{}` 代表嵌套对象采自己的默认值。省略字段会用默认；未知键会被忽略，手写时请检查拼字。枚举值与类型 ID 区分大小写。桌面只读字段可用 JSON 设置。

**UI** 与 **Δ** 分别标示编辑器范围及步长，并非 JSON 验证。作用栏说明运行时限制与特殊值。一般整数字段可解析 32 位有号整数，实际使用请依各设置限制。Decimal 概率与缩放以加引号的小数表示，例如 `"0.25"`；一般整数或 Double 不加引号。概率建议用 0 到 1（含），仍受方法资格、各阶段限制及动态调整影响。

<a id="obf-config"></a>

### ObfConfig

[源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/ObfConfig.kt)

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `globalConfig` | `{}` | JSON 对象 | 工作层级的输入、输出及默认行为，见[全局设置](#global-config)。 |
| `transformers` | `[]` | 对象数组 · [TransformerEntry](#transformer-entry) | 依序执行的转换器。空数组不执行 JVM 转换。 |
| `nativePipeline` | `{}` | JSON 对象 | JVM 转换后的可选阶段，见 [Native 设置](#native-pipeline)。 |

<a id="transformer-entry"></a>

### TransformerEntry

[源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/ObfConfig.kt)

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `name` | `""` | 字符串 | 选填的项目标签，不决定转换器种类。 |
| `enabled` | `true` | `true`, `false` | 为 true 才执行。停用项目仍会解析，其类型也必须已注册。 |
| `config` | 必填 | JSON 对象 | 设置对象；必填的 `type` 是各转换器表上方列出的完整标识符。 |

<a id="order"></a>

### 顺序与兼容性

启用项目依数组顺序执行。违反顺序规则会被拒绝，引擎不会自动重排。可重复加入，但后面的项目会看到先前的改写。引擎会在最后一个产生映射的重命名器之后自动插入 `MappingApplier`，它没有用户设置。

依所启用的功能，可从此顺序开始：ReflectionSupport → 优化 → TrashClassGenerator → AntiLLM → 控制流 → 常量 → 重定向 → RuntimeMaterial → 重命名 → 其他转换 → NativePreProcessor → NativeCandidate → PostProcess。原生流水线使用独立的顶层对象。额外限制请看各转换小节或引擎顺序错误。

<a id="global-config"></a>

## 全局设置

[源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/ObfConfig.kt)

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `input` | `"input.jar"` | 字符串 | 现有的 JAR／ZIP，或包含类文件及资源的目录。 |
| `libs` | `[]` | 字符串数组 | 供解析用的依赖库，不复制至输出。每项可为压缩档，或递归寻找 `.jar` 的目录。 |
| `output` | `"output.jar"` | 字符串, `null` | 输出 JAR 路径；`null` 跳过写档。请使用与输入不同的路径。 |
| `dumpMappings` | `true` | `true`, `false` | 只有调用方提供映射输出位置时才写出类、字段及方法映射，例如后端服务。标准 UI／CLI 不会建立映射档。 |
| `exclusions` | `["net/example/package/**", "net/example/Class"]` | 字符串数组 | 多数转换器采用的全局类排除规则，也影响输出时的堆叠框架策略。特殊情况见[筛选规则](#filters)。 |
| `mixinExclusions` | `["net/spartanb312/client/mixins/**", "net/spartanb312/common/MixinExampleClass"]` | 字符串数组 | Mixin 类规则。多数一般转换跳过命中的类；Mixin 重命名器以此作为纳入范围。 |
| `controllableRandom` | `true` | `true`, `false` | 启用时使用 `baseSeed`，关闭时取随机种子。部分转换器有独立的随机来源。 |
| `baseSeed` | `"114514"` | 字符串 | 种子字符串，不是数值；仅在 `controllableRandom` 启用时使用。不能保证每次输出逐位相同。 |
| `customDictionary` | `"customDictionary.txt"` | 字符串 | `CustomDictionary` 使用的 UTF-8 文件路径，每行一个名称。找不到时改用 `Alphabet`；请提供可用且非空的名称。 |
| `customIncrementalDictionary` | `["a", "b", "c", "d", "e", "f", "g", "h", "i", "j", "k", "l", "m", "n", "o", "p", "q", "r", "s", "u", "w", "x", "y", "z"]` | 字符串数组 | `CustomIncrementable` 的名称片段，请提供非空数组及有效名称。单项用完后可组合片段。 |
| `forceComputeMax` | `false` | `true`, `false` | 写出类时优先用 ASM `COMPUTE_MAXS` 而非 `COMPUTE_FRAMES`；与详细日志无关。 |
| `missingCheck` | `true` | `true`, `false` | 输出时报告未解析的类／引用，并允许因此退回 `COMPUTE_MAXS`；关闭不会补足依赖库。 |
| `corruptHeaders` | `false` | `true`, `false` | 改用会变更 ZIP 标头的写入器。一般 ZIP 工具或运行环境可能拒绝产物。 |
| `corruptCRC32` | `false` | `true`, `false` | 刻意写入错误的 CRC32；会验证 CRC 的读取器可能拒绝产物。 |
| `removeTimeStamps` | `false` | `true`, `false` | 将输出项目的时间设为零；单靠此项不能保证输出可复现。 |
| `compressionLevel` | `9` | `-1`, `0`–`9` | Deflate 层级：`-1` 采库默认，`0` 不压缩，`1` 最快，`9` 压缩最强。 |
| `archiveComment` | `""` | 字符串 | 一般 ZIP 输出的归档注解，空字符串省略。请保持在 UTF-8 65,535 字节内。 |
| `fileRemovePrefix` | `[]` | 字符串数组 | 省略名称以任一指定字符串开头的归档项目。空字符串会符合所有名称。 |
| `fileRemoveSuffix` | `[]` | 字符串数组 | 省略名称以任一指定字符串结尾的归档项目，例如 `".SF"`。空字符串会符合所有名称。 |
| `profiler` | `false` | `true`, `false` | 隐藏且已弃用；后端工作进程会交给文件日志器。它不会启用 UI／CLI 的效能分析器。 |

<a id="filters"></a>

## 类与成员筛选

类规则使用区分大小写的 JVM 内部名称。`com/acme/Main` 为精确类，`com/acme/**` 符合包前缀下的类，`com/acme/Event**` 符合名称前缀，`**` 全选。只有结尾 `**` 是通配符；点号、单星号及正则表达式语法不会转换。

方法规则也可用类名匹配其中所有方法、`com/acme/Main.run` 匹配所有重载，或用 `com/acme/Main.run(I)V` 匹配单一 JVM 描述符。末尾 `**` 对完整方法签名作前缀匹配。字段规则依转换器不同，见 [FieldRenamer](#field-renamer) 与 [MixinFieldRenamer](#mixin-field-renamer)。

下列筛选选择应用程序类，排除公开 API 包及一个指定入口：

```json
{
  "classFilter": {
    "includeStrategy": [
      "com/acme/**"
    ],
    "excludeStrategy": [
      "com/acme/api/**",
      "com/acme/Main"
    ]
  }
}
```

多数 JVM 转换器将 `globalConfig.exclusions`、`mixinExclusions` 与自己的类筛选合用。ControlflowJump 只用自己的筛选选目标；Mixin 重命名器纳入 Mixin 范围；GLSL 筛选资源而非类。从某项转换排除，不会阻止其他转换或写入器更新重命名所需的引用。

<a id="class-filter-config"></a>

### ClassFilterConfig

[源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/TransformerConfig.kt)

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `excludeStrategy` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Event**"]` | 字符串数组 | 任何命中的排除规则均优先于纳入；`[]` 不排除任何类。 |
| `includeStrategy` | `["**"]` | 字符串数组 | 类须符合至少一条规则；`[]` 不选任何类。 |

<a id="dictionaries"></a>

## 命名字典

- `Alphabet`: 小写 a–z 与大写 A–Z。
- `Numbers`: 数字 0–9；若目标也需是合法 Java 源代码标识符，请加前缀。
- `ConfuseIL`: 使用 `I`、`i`、`l`、`1`。
- `Confuse0O`: 使用 `O`、`o`、`0`。
- `ConfuseS5`: 使用 `S`、`s`、`5`、`$`。
- `Arabic`: 使用 U+0600–U+06FF 码位。
- `CustomIncrementable`: 使用 `globalConfig.customIncrementalDictionary` 的片段。
- `CustomDictionary`: 读取 `globalConfig.customDictionary` 指定的文件。

<a id="optimization"></a>

## 优化

<a id="dead-code-remove"></a>

### DeadCodeRemove

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.DeadCodeRemove.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/DeadCodeRemove.kt)

移除特定没有实际作用的局部字节码模式。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `pop` | `true` | `true`, `false` | 移除紧接 `POP` 的合适单槽加载。 |
| `pop2` | `true` | `true`, `false` | 移除紧接 `POP2` 的合适双槽加载，或成对单槽加载。 |
| `fallthrough` | `true` | `true`, `false` | 移除跳到下一个位置的多余 `GOTO`。 |

<a id="enum-optimize"></a>

### EnumOptimize

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.EnumOptimize.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/EnumOptimize.kt)

移除合适的 enum `values()` 方法中的数组复制。返回的数组可能共用；调用方修改它会影响后续结果。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |

<a id="kotlin-class-shrink"></a>

### KotlinClassShrink

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.KotlinClassShrink.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/KotlinClassShrink.kt)

移除 Kotlin 元数据并变更部分运行时检查。使用前请测试 Kotlin 反射、序列化与 null 处理。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `metaData` | `true` | `true`, `false` | 移除 Kotlin 元数据与调试注解，可能使 Kotlin 反射失效。 |
| `intrinsics` | `true` | `true`, `false` | 启用 Kotlin `Intrinsics` 调用处理，包含移除选定的非空检查。 |
| `intrinsicsRemoval` | `["checkExpressionValueIsNotNull", "checkNotNullExpressionValue", "checkReturnedValueIsNotNull", "checkFieldIsNotNull", "checkParameterIsNotNull", "checkNotNullParameter"]` | 字符串数组 | 可移除的 Kotlin `Intrinsics` 方法精确名称，仍须是支持的签名。 |
| `replaceLDC` | `true` | `true`, `false` | 将保留的 `Intrinsics` 调用中符合条件的错误消息换成 `REMOVED BY GRUNT`。 |

<a id="class-shrink"></a>

### ClassShrink

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.ClassShrink.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/ClassShrink.kt)

减少类元数据并移除冗余字节码标记。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `innerClasses` | `true` | `true`, `false` | 清除内部／外部类元数据，可能影响嵌套类的内省。 |
| `unusedLabels` | `true` | `true`, `false` | 移除unused labels |
| `nopRemove` | `true` | `true`, `false` | 移除redundant NOP instructions |
| `methodSignatures` | `true` | `true`, `false` | 移除方法的泛型签名属性；JVM 调用描述符仍保留。 |

<a id="source-debug-info-hide"></a>

### SourceDebugInfoHide

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.SourceDebugInfoHide.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/SourceDebugInfoHide.kt)

移除或取代源文件与行号信息。移除后堆叠跟踪可用信息较少。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `sourceFiles` | `"Remove"` | `"Off"`, `"Remove"`, `"Replace"` | `Off` 保留源文件／调试字段，`Remove` 清除两者，`Replace` 从 `sourceNames` 选值。 |
| `lineNumbers` | `true` | `true`, `false` | 移除方法的行号，不受 `sourceFiles` 影响。 |
| `sourceNames` | `[""]` | 字符串数组 | 替代值的候选。`Replace` 模式须用非空数组；`[""]` 会填空字符串。 |

<a id="string-equals-optimize"></a>

### StringEqualsOptimize

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.StringEqualsOptimize.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/StringEqualsOptimize.kt)

用哈希比较取代字符串相等。碰撞可能使不同字符串被视为相等；null 可能抛出异常而非返回 false。只有能接受这些改变时才启用。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `ignoreCase` | `true` | `true`, `false` | 也用大写字符串哈希改写 `equalsIgnoreCase`；false 仍会改写符合条件的 `equals`。 |

<a id="method-inliner"></a>

### MethodInliner

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.MethodInliner.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/MethodInliner.kt)

将同一类中的小型方法内联至合适的调用点。方法排除同时适用于调用方与目标。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `maxInstructions` | `10` | UI `1–128` · Δ `1` | 被调用方法的实际指令上限，包含 return；≤0 没有符合的方法本体。 |
| `maxInlinePerMethod` | `64` | UI `1–512` · Δ `1` | 每个调用方方法最多成功内联次数；≤0 停用置换。 |
| `inlineStatic` | `true` | `true`, `false` | 内联 static 方法 |
| `inlinePrivate` | `true` | `true`, `false` | 内联 private 实例方法 |
| `inlineFinal` | `true` | `true`, `false` | 允许 final 实例方法，及 final 类中可安全内联的方法。 |
| `preserveNullCheck` | `true` | `true`, `false` | 保留内联实例调用的接收者 null 检查；false 可能改变 null 接收者是否抛出异常。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 字符串数组 | 跳过符合[方法规则](#filters)的方法。 |

<a id="controlflow"></a>

## 控制流与 IR 诊断

<a id="controlflow-flattening"></a>

### ControlflowFlattening

`net.spartanb312.grunteon.obfuscator.process.transformers.controlflow.ControlflowFlattening.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/ControlflowFlattening.kt)

用分派器 switch 重构符合条件的 Flow IR 区域，依入口框架将兼容块分组。同时启用两项 Flow 转换时，先放 ControlflowFlattening，再放 ControlflowJump。

处理器步数成对设置。引擎把主步数下限设为 1，额外／常量链步数下限设为 0；最大值若低于最小值便提高。界面上限是编辑器限制。步数宜小，以控制方法膨胀。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `verifyBytecode` | `true` | `true`, `false` | 以 ASM `BasicInterpreter` 检查导出的 JVM 字节码；调校时建议保持启用。 |
| `flowAnalyzer` | `"Hierarchy"` | `"Basic"`, `"Hierarchy"` | `Basic` 使用基本 JVM 类型；`Hierarchy` 查阅类阶层以取得更精确的框架。阶层分析须提供依赖库。 |
| `includeMethodEntry` | `true` | `true`, `false` | 在分派器扁平化中包含方法入口块 |
| `includeExceptionBlocks` | `true` | `true`, `false` | 包含 try/catch 保护区域和异常处理器中的块 |
| `includeConstructors` | `false` | `true`, `false` | 包含 JVM 构造方法 |
| `includeSyntheticBridgeMethods` | `true` | `true`, `false` | 包含 synthetic 或 bridge 方法 |
| `includeDefaultHelperMethods` | `true` | `true`, `false` | 包含 Kotlin/JVM default helper 方法 |
| `includeUninitializedFrames` | `false` | `true`, `false` | 允许入口框架有未初始化值的块成为候选；保守设置请保持 false。 |
| `minFlattenedBlocks` | `2` | 32 位整数 | 区域内符合条件的 Flow 块数下限；运行时至少为 2。 |
| `maxFlattenedBlocks` | `0` | 32 位整数 | 选择的 Flow 块数上限；≤0 不限。 |
| `maxDispatcherIslands` | `0` | 32 位整数 | 区域内兼容入口框架群组的数量上限；≤0 不限。 |
| `fakeCasesPerDispatcher` | `1` | 32 位整数 | 每个分派器群组的假 switch case 数；负值等同 0。 |
| `junkCases` | `true` | `true`, `false` | 允许分派器伪 case 通过生成的 JunkCode 结束 |
| `junkCaseChance` | `"0.35"` | `0.0–1.0` · UI Δ `0.01` | 单个伪分派 case 变为终止型 JunkCode case 的概率。 |
| `sharedFakeCaseTerminatorChance` | `"0.65"` | `0.0–1.0` · UI Δ `0.01` | 假 case 重用入口框架兼容的垃圾／抛异常终止块的概率。 |
| `maxJunkPreludeCalls` | `2` | UI `0–8` · Δ `1` | 终止前最多插入的垃圾调用数；负值等同 0。 |
| `assignableJunkReturns` | `true` | `true`, `false` | 当类层级可证明类型可赋值时，使用 public static 方法作为 junk 返回值 |
| `naturalReferenceValues` | `true` | `true`, `false` | 使用字符串、包装类型和空数组等自然引用返回值 |
| `expandedJunkCalls` | `false` | `true`, `false` | 允许扫描库类以寻找 junk 调用候选 |
| `minStateOpsPerCase` | `2` | 32 位整数 | 行内计算状态键的最少运算数；运行时至少为 1。 |
| `maxStateOpsPerCase` | `5` | 32 位整数 | 行内计算状态键的最多运算数；低于有效最小值时提高到最小值。 |
| `stateKeyMode` | `"Mixed"` | `"Inline"`, `"Processor"`, `"Mixed"` | `Inline` 就地计算；`Processor` 用产生的辅助方法；`Mixed` 依下列概率逐次选择。 |
| `stateKeyProcessorChance` | `"0.5"` | `0.0–1.0` · UI Δ `0.01` | Mixed 模式下单次状态键更新使用生成处理器的概率。 |
| `keyProcessorComplexity` | `"Light"` | `"Light"`, `"Balanced"`, `"Heavy"` | `Light` 采较简单算术且停用常量链；`Balanced`、`Heavy` 容许更复杂的表达式。 |
| `keyProcessorMinMainSteps` | `1` | UI `1–16` · Δ `1` | 生成状态键处理器动作中主 salt 混合流程的最小步数 |
| `keyProcessorMaxMainSteps` | `3` | UI `1–16` · Δ `1` | 生成状态键处理器动作中主 salt 混合流程的最大步数 |
| `keyProcessorMinExtraSteps` | `0` | UI `0–16` · Δ `1` | 生成状态键处理器动作中可选额外表达式的最小步数 |
| `keyProcessorMaxExtraSteps` | `1` | UI `0–16` · Δ `1` | 生成状态键处理器动作中可选额外表达式的最大步数 |
| `keyProcessorMinChainSteps` | `0` | UI `0–16` · Δ `1` | 生成状态键处理器动作使用的最小常量链步数 |
| `keyProcessorMaxChainSteps` | `0` | UI `0–16` · Δ `1` | 生成状态键处理器动作使用的最大常量链步数 |
| `keyProcessorNativeCandidate` | `false` | `true`, `false` | 将生成的状态键处理器方法标记为 Native 代码生成候选 |
| `keyProcessorNativeCandidateRatio` | `"0.1"` | `0.0–1.0` · UI Δ `0.01` | 启用状态键处理器 Native 候选时，生成方法被标记为候选的比例 |
| `shuffleRegionBlocks` | `false` | `true`, `false` | 打乱被选入扁平化区域的 Flow 块物理布局顺序 |
| `dispatcherTrailingRealBlock` | `false` | `true`, `false` | 将不相关的真实块放在分派器 switch 后面，但不新增指向它的 switch 边。 |
| `dispatcherTrailingRealBlockChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | 单个分派器 switch 后跟随无关真实块的概率。 |
| `maxExecutableInstructions` | `0` | 32 位整数 | 导入前每方法的可执行指令数上限；≤0 不限。 |
| `maxFlowBlocks` | `0` | 32 位整数 | 导入后每方法的 Flow 块数上限；≤0 不限。 |
| `workerBatchSize` | `16` | 32 位整数 | 每个并行工作批次的类数；引擎至少使用 1。 |
| `logSkips` | `true` | `true`, `false` | 在调试日志报告因规划或预算限制跳过的方法。 |
| `ignoreFailures` | `false` | `true`, `false` | 单一方法失败时保留该方法并继续；false 报告错误。 |

<a id="controlflow-flattening-ssa"></a>

### ControlflowFlatteningSSA

`net.spartanb312.grunteon.obfuscator.process.transformers.controlflow.exp.ControlflowFlatteningSSA.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/exp/ControlflowFlatteningSSA.kt)

实验性的 SSA 控制流重构。请先用窄的类筛选测试，再扩大应用。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `verifyExportedMethod` | `true` | `true`, `false` | 以 ASM `BasicInterpreter` 检查导出的 JVM 字节码；调校时建议保持启用。 |
| `skipExceptionRegions` | `false` | `true`, `false` | 跳过受异常保护的区域和异常处理器区域 |
| `skipConstructors` | `true` | `true`, `false` | 跳过实例构造方法，因为 JVM 的 uninitializedThis 不能安全地经过分派器 |
| `skipSyntheticBridgeMethods` | `true` | `true`, `false` | 跳过 synthetic 和 bridge 方法 |
| `skipDefaultMethods` | `true` | `true`, `false` | 跳过名称以 $default 结尾的方法 |
| `skipUninitializedObjectFlow` | `true` | `true`, `false` | 跳过未初始化 NEW 对象跨越控制流的方法 |
| `maxInstructions` | `1000` | 32 位整数 | 每方法的可执行指令数上限；≤0 不限。 |
| `maxBasicBlocks` | `0` | 32 位整数 | 导入前估算的每方法基本块数上限；≤0 不限。 |
| `maxLocals` | `64` | 32 位整数 | 每方法的 JVM 局部变量槽数上限；≤0 不限。 |
| `minRegionBlocks` | `2` | 32 位整数 | 每个扁平化区域的基本块数下限；运行时至少为 1。 |
| `maxRegionBlocks` | `8` | 32 位整数 | 区域基本块数上限；低于有效最小值时提高。 |
| `maxEstimatedDispatcherArgs` | `64` | 32 位整数 | 每区域的分派器参数估算预算；≤0 不限。 |
| `parallelBatchSize` | `16` | 32 位整数 | 每个并行工作批次的类数；引擎至少使用 1。 |
| `logBudgetSkips` | `true` | `true`, `false` | 记录因控制流扁平化预算而跳过的方法 |
| `ignoreFailures` | `false` | `true`, `false` | 单一方法失败时保留该方法并继续；false 报告错误。 |

<a id="controlflow-jump"></a>

### ControlflowJump

`net.spartanb312.grunteon.obfuscator.process.transformers.controlflow.ControlflowJump.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/ControlflowJump.kt)

用不透明谓词包装真实 Flow IR 边，并可加入抛出／捕捉异常的桥接。假路径有闸门；边的框架须兼容。此转换器用自己的 classFilter 选择目标，请把需要排除的全局／Mixin 规则填入此筛选。

处理器步数的下限及最大值调整同 [ControlflowFlattening](#controlflow-flattening)。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `chance` | `"0.25"` | `0.0–1.0` · UI Δ `0.01` | 用不透明 junk 分支包裹符合条件的 Flow 边的概率。 |
| `mangledIfChance` | `"0.25"` | `0.0–1.0` · UI Δ `0.01` | 将符合条件的 IF 跳转扩展为不透明真 gate 和伪 junk 分支的概率。 |
| `maxBranchesPerMethod` | `4` | UI `1–32` · Δ `1` | 每方法的普通垃圾分支上限；运行时至少为 1。用 `chance: "0"` 关闭一般插入。 |
| `maxMangledIfsPerMethod` | `4` | UI `0–32` · Δ `1` | 每方法展开的 IF 指令数上限；≤0 停用展开。 |
| `mangledFakeLoopChance` | `"0.35"` | `0.0–1.0` · UI Δ `0.01` | 被混淆的 IF 伪分支回跳到 gate，而不是通过 JunkCode 返回的概率。 |
| `sharedJunkExitChance` | `"0.65"` | `0.0–1.0` · UI Δ `0.01` | 伪 junk 分支发出 junk 前奏并跳到共享终止 junk 出口，而不是拥有独立终止器的概率。 |
| `junkTerminalThrowChance` | `"0.2"` | `0.0–1.0` · UI Δ `0.01` | 终止型 junk 出口抛出 null 而不是返回 junk 值的概率。 |
| `dispatcherLandingJunkChance` | `"0.0"` | `0.0–1.0` · UI Δ `0.01` | 通过不透明的假边，在 CFF switch 旁放置假落点的概率；合法路径仍走真边。 |
| `maxDispatcherLandingJunkBlocksPerMethod` | `4` | UI `0–32` · Δ `1` | 假落点上限；≤0 停用，且不超过有效的 `maxBranchesPerMethod`。 |
| `exceptionBridgeChance` | `"0.0"` | `0.0–1.0` · UI Δ `0.01` | 将符合条件的真实 Flow 边改道经过 throw/catch 桥的概率。范围：0.0..1.0 |
| `maxExceptionBridgesPerMethod` | `4` | UI `0–32` · Δ `1` | 每方法异常桥接数上限；≤0 停用。 |
| `predicateProcessorMinMainSteps` | `1` | UI `1–8` · Δ `1` | 生成不透明谓词处理器动作中的最小主算术步数 |
| `predicateProcessorMaxMainSteps` | `2` | UI `1–8` · Δ `1` | 生成不透明谓词处理器动作中的最大主算术步数 |
| `predicateProcessorMinExtraSteps` | `0` | UI `0–8` · Δ `1` | 生成不透明谓词处理器动作中的最小额外算术步数 |
| `predicateProcessorMaxExtraSteps` | `1` | UI `0–8` · Δ `1` | 生成不透明谓词处理器动作中的最大额外算术步数 |
| `predicateProcessorMinChainSteps` | `1` | UI `0–8` · Δ `1` | 构建编码不透明谓词常量时使用的最小步数 |
| `predicateProcessorMaxChainSteps` | `2` | UI `0–8` · Δ `1` | 构建编码不透明谓词常量时使用的最大步数 |
| `predicateRandomBoundChance` | `"0.15"` | `0.0–1.0` · UI Δ `0.01` | 不透明谓词 gate 使用 ThreadLocalRandom.nextInt(bound) 和轻量处理器动作的概率。 |
| `randomBoundPredicateMinMainSteps` | `1` | UI `1–8` · Δ `1` | random-bound 谓词处理器动作中的最小主算术步数 |
| `randomBoundPredicateMaxMainSteps` | `1` | UI `1–8` · Δ `1` | random-bound 谓词处理器动作中的最大主算术步数 |
| `randomBoundPredicateMinExtraSteps` | `0` | UI `0–8` · Δ `1` | random-bound 谓词处理器动作中的最小额外算术步数 |
| `randomBoundPredicateMaxExtraSteps` | `0` | UI `0–8` · Δ `1` | random-bound 谓词处理器动作中的最大额外算术步数 |
| `randomBoundPredicateMinChainSteps` | `1` | UI `0–8` · Δ `1` | random-bound 谓词处理器动作中的最小常量链步数 |
| `randomBoundPredicateMaxChainSteps` | `1` | UI `0–8` · Δ `1` | random-bound 谓词处理器动作中的最大常量链步数 |
| `predicateProcessorNativeCandidate` | `false` | `true`, `false` | 将生成的不透明谓词处理器方法标记为 Native 代码生成候选 |
| `predicateProcessorNativeCandidateRatio` | `"0.1"` | `0.0–1.0` · UI Δ `0.01` | 启用谓词 Native 候选时，生成的不透明谓词处理器方法被标记为候选的比例 |
| `maxPreludeCalls` | `2` | UI `0–8` · Δ `1` | 终止前最多插入的垃圾调用数；负值等同 0。 |
| `assignableJunkReturns` | `true` | `true`, `false` | 当类层级可证明类型可赋值时，使用 public static 方法作为 junk 返回值 |
| `naturalReferenceValues` | `true` | `true`, `false` | 使用字符串、包装类型和空数组等自然引用返回值 |
| `expandedJunkCalls` | `false` | `true`, `false` | 允许扫描库类以寻找 junk 调用候选 |
| `verifyBytecode` | `true` | `true`, `false` | 以 ASM `BasicInterpreter` 检查导出的 JVM 字节码；调校时建议保持启用。 |
| `flowAnalyzer` | `"Hierarchy"` | `"Basic"`, `"Hierarchy"` | `Basic` 使用基本 JVM 类型；`Hierarchy` 查阅类阶层以取得更精确的框架。阶层分析须提供依赖库。 |
| `ignoreFailures` | `false` | `true`, `false` | 单一方法失败时保留该方法并继续；false 报告错误。 |
| `workerBatchSize` | `16` | 32 位整数 | 每个并行工作批次的类数；引擎至少使用 1。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 字符串数组 | 跳过符合[方法规则](#filters)的方法。 |

<a id="flow-ir-round-trip"></a>

### FlowIRRoundTrip

`net.spartanb312.grunteon.obfuscator.process.transformers.controlflow.roundtrip.FlowIRRoundTrip.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/roundtrip/FlowIRRoundTrip.kt)

诊断用转换器，将方法导入 Flow IR 再导出 JVM 字节码，用来隔离导入／导出问题。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `verifyExportedMethod` | `true` | `true`, `false` | 以 ASM `BasicInterpreter` 检查导出的 JVM 字节码；调校时建议保持启用。 |
| `flowAnalyzer` | `"Hierarchy"` | `"Basic"`, `"Hierarchy"` | `Basic` 使用基本 JVM 类型；`Hierarchy` 查阅类阶层以取得更精确的框架。阶层分析须提供依赖库。 |
| `ignoreFailures` | `false` | `true`, `false` | 单一方法失败时保留该方法并继续；false 报告错误。 |

<a id="ssa-round-trip"></a>

### SSARoundTrip

`net.spartanb312.grunteon.obfuscator.process.transformers.controlflow.roundtrip.SSARoundTrip.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/roundtrip/SSARoundTrip.kt)

将方法导入 SSA IR 再导出 JVM 字节码的诊断转换器。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `verifyExportedMethod` | `true` | `true`, `false` | 以 ASM `BasicInterpreter` 检查导出的 JVM 字节码；调校时建议保持启用。 |
| `ignoreFailures` | `false` | `true`, `false` | 单一方法失败时保留该方法并继续；false 报告错误。 |

<a id="encryption"></a>

## 常量与算术

<a id="arithmetic-substitute"></a>

### ArithmeticSubstitute

`net.spartanb312.grunteon.obfuscator.process.transformers.encrypt.ArithmeticSubstitute.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/encrypt/ArithmeticSubstitute.kt)

将选定的 JVM 算术指令换成等效表达式。源代码因模式易于逆向而将此转换标为弃用。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `chance` | `"0.3"` | `0.0–1.0` · UI Δ `0.01` | 每个合适运算的基础替换概率，动态调整前使用。 |
| `maxInstructions` | `16384` | 32 位整数 | 跳过指令节点数达此值的方法，处理中达此值也不再替换。请使用正值。 |
| `dynamicStrength` | `true` | `true`, `false` | 概率乘上 `(maxInstructions - currentSize) / maxInstructions`，倍率限制在 0–1。较大的方法较少被改写。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 字符串数组 | 跳过符合[方法规则](#filters)的方法。 |

<a id="number-basic-encrypt"></a>

### NumberBasicEncrypt

`net.spartanb312.grunteon.obfuscator.process.transformers.encrypt.number.NumberBasicEncrypt.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/encrypt/number/NumberBasicEncrypt.kt)

用可重建数值的表达式取代数字字面量。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `integer` | `true` | `true`, `false` | 转换符合条件的 `int` 常量。 |
| `integerChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | int 加密概率。 |
| `long` | `true` | `true`, `false` | 转换符合条件的 `long` 常量。 |
| `longChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | long 加密概率。 |
| `float` | `true` | `true`, `false` | 转换符合条件的 `float` 常量。 |
| `floatChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | float 加密概率。 |
| `double` | `true` | `true`, `false` | 转换符合条件的 `double` 常量。 |
| `doubleChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | double 加密概率。 |
| `maxInstructions` | `16384` | 32 位整数 | 跳过指令节点数达此值的方法（含虚拟指令）。请用正值，≤0 全部跳过。 |
| `dynamicStrength` | `true` | `true`, `false` | 概率乘上 `(maxInstructions - currentSize) / maxInstructions`，倍率限制在 0–1。较大的方法较少被改写。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 字符串数组 | 跳过符合[方法规则](#filters)的方法。 |

<a id="string-arrayed-encrypt"></a>

### StringArrayedEncrypt (StringBasicEncrypt)

`net.spartanb312.grunteon.obfuscator.process.transformers.encrypt.string.StringArrayedEncrypt.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/encrypt/string/StringArrayedEncrypt.kt)

将加密字面量存入类层级的数组，并产生还原它们的 JVM 代码。注册显示名称为 StringBasicEncrypt；JSON 须用上方完整类型。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `carray` | `true` | `true`, `false` | 由字符数组组出密文，不直接加载密文字符串常量。 |
| `invokeDynamics` | `true` | `true`, `false` | 也改写支持的 `invokedynamic` 字符串串接调用点。 |
| `nativeCandidate` | `false` | `true`, `false` | 将产生的 JVM 辅助方法标为稍后[原生编译](#native-pipeline)的候选，不会单独启用原生编译。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 字符串数组 | 跳过符合[方法规则](#filters)的方法。 |

<a id="miscellaneous"></a>

## 字段、参数与额外类

<a id="declared-fields-extract"></a>

### DeclaredFieldsExtract

`net.spartanb312.grunteon.obfuscator.process.transformers.miscellaneous.DeclaredFieldsExtract.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/miscellaneous/DeclaredFieldsExtract.kt)

将合适的 static `ConstantValue` 初始值移到 `<clinit>` 并清除常量属性。跳过接口与注解类型。只有类筛选可设置。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |

<a id="parameter-obfuscate"></a>

### ParameterObfuscate

`net.spartanb312.grunteon.obfuscator.process.transformers.miscellaneous.ParameterObfuscate.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/miscellaneous/ParameterObfuscate.kt)

改写符合条件的方法描述符及调用点以隐藏参数类型。扩大范围前请测试输入之外的调用方连结。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `onlyPrivateMethod` | `true` | `true`, `false` | true 仅处理 private 方法；false 也考虑非 private 的 static 方法。 |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |

<a id="trash-class-generator"></a>

### TrashClassGenerator

`net.spartanb312.grunteon.obfuscator.process.transformers.miscellaneous.TrashClassGenerator.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/miscellaneous/TrashClassGenerator.kt)

产生额外类。以下设置以内置 genesis 供应器为准；外部供应器可有自己的解读。放在优化之后及后续混淆之前。

最小／最大值成对设置时，字段数至少 0，方法／步数至少 1；最大值低于最小值时会提高。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `provider` | `"genesis"` | 字符串 | 已注册的供应器 ID，或 `genesis`。未知 ID 会警告并退回 genesis。 |
| `providerOptions` | `[]` | 字符串数组 | 供应器专用的 `key=value` 字符串数组；内置供应器不使用。 |
| `classCount` | `32` | UI `0–4096` · Δ `1` | 额外类数；内置供应器限制在 0–4096。 |
| `packages` | `["net/spartanb312/grunteon/trash"]` | 字符串数组 | 目标包池，支持点号或斜线。有效池为空时用默认包路径。 |
| `mirrorInputPackages` | `false` | `true`, `false` | 同时使用输入类中已有的非空包。 |
| `classPrefix` | `"Trash"` | 字符串 | 产生的类名前缀，内置供应器会清理不合法字符。 |
| `memberPrefix` | `"t"` | 字符串 | 产生的字段与方法名前缀，内置供应器会清理不合法字符。 |
| `dictionary` | `"Alphabet"` | [字典](#dictionaries) | 名称来源，见[字典](#dictionaries)。 |
| `classVersion` | `0` | UI `0–65` · Δ `1` | 类档主要版本，例如 Java 8 为 52。正值直接使用；≤0 选最低输入版本（至少 49），找不到则用 52。 |
| `minFields` | `1` | UI `0–64` · Δ `1` | 每个类生成的最小 static 字段数 |
| `maxFields` | `4` | UI `0–64` · Δ `1` | 每个类生成的最大 static 字段数 |
| `minMethods` | `2` | UI `1–128` · Δ `1` | 每个类生成的最小方法数 |
| `maxMethods` | `6` | UI `1–128` · Δ `1` | 每个类生成的最大方法数 |
| `minMethodSteps` | `2` | UI `1–64` · Δ `1` | 生成的 int 方法中的最小算术操作数 |
| `maxMethodSteps` | `8` | UI `1–64` · Δ `1` | 生成的 int 方法中的最大算术操作数 |
| `stringMethodChance` | `"0.25"` | `0.0–1.0` · UI Δ `0.01` | 生成方法返回 String 而不是 int/Object 的概率 |
| `generatedMarkers` | `true` | `true`, `false` | 加入已产生类／成员标记，可由 PostProcess 清除。 |

<a id="antidebug"></a>

## 运行时 material 与分析诱饵

<a id="anti-llm"></a>

### AntiLLM

`net.spartanb312.grunteon.obfuscator.process.transformers.antidebug.AntiLLM.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/antidebug/AntiLLM.kt)

在类元数据、注解与可选资源加入供自动化分析工具读取的诱饵文字。若要让控制流垃圾代码取用内容，放在 ControlflowFlattening／ControlflowJump 前。类筛选不限制生成的资源或载体类。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `userPhrases` | `[]` | 字符串数组 | 加入自订短语；会去除首尾空白、空项及重复。 |
| `defaultPhrases` | `true` | `true`, `false` | 加入内置短语；关闭且没有自订短语时，诱饵池为空。 |
| `poolSize` | `128` | UI `0–4096` · Δ `1` | 共用诱饵池的目标大小；≤0 为空池。 |
| `maxStringLength` | `384` | UI `64–2048` · Δ `1` | 每条诱饵的字符数上限，引擎限制在 64–2048。 |
| `feedJunkCode` | `true` | `true`, `false` | 将诱饵池提供给后续 JunkCode；产生的代码可嵌入这些字符串字面量。 |
| `sourceDebug` | `true` | `true`, `false` | 向类追加 SourceDebugExtension 形式的 LLM 诱饵块 |
| `sourceDebugSize` | `1536` | UI `0–8192` · Δ `1` | 每类加入的诱饵字符上限；≤0 不加入源代码调试文字。 |
| `classAnnotations` | `true` | `true`, `false` | 为类附加不可见的 AntiLLM 注解 |
| `memberAnnotations` | `true` | `true`, `false` | 为方法和字段附加不可见的 AntiLLM 注解 |
| `maxAnnotatedMembersPerClass` | `6` | UI `0–64` · Δ `1` | 每类标注的方法数与字段数各自以上限计算；≤0 两者皆不标注。 |
| `fakeResources` | `true` | `true`, `false` | 生成fake markdown analysis resources |
| `resourceCount` | `4` | UI `0–128` · Δ `1` | 启用且诱饵池非空时产生的假资源数；≤0 不产生。 |
| `resourceSize` | `4096` | UI `256–65535` · Δ `1` | 每个假资源的字符上限；引擎至少使用 256。 |
| `carrierClasses` | `true` | `true`, `false` | 生成harmless public static carrier methods for JunkCode String arguments |
| `carrierClassCount` | `2` | UI `0–64` · Δ `1` | 启用时目标载体类数；≤0 不建立。 |
| `carrierPackage` | `"net/spartanb312/grunteon/internal/llm"` | 字符串 | 载体类的包，可用点号或斜线；空字符串采表中默认路径。 |

<a id="runtime-material"></a>

### RuntimeMaterial

`net.spartanb312.grunteon.obfuscator.process.transformers.antidebug.RuntimeMaterial.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/antidebug/RuntimeMaterial.kt)

注入可受调试器或 agent 讯号扰动的运行时衍生值。使用集成时放在重定向之后、ReferenceObfuscate 之前。请用应用程序平常的 JVM 参数及 agent 测试。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `classChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | 包含的类接收 runtime material 的概率 |
| `clinit` | `true` | `true`, `false` | 向 <clinit> 注入类级扰动 |
| `constructors` | `true` | `true`, `false` | 向构造方法注入实例路径扰动 |
| `constructorLimit` | `8` | UI `0–64` · Δ `1` | 启用时每类最多修补的建构函数数；≤0 不修补。 |
| `detectSources` | `{}` | JSON 对象 | 要检查的程序输入，见[侦测来源](#runtime-material-detect-sources)。 |
| `detectTokens` | `{}` | JSON 对象 | 触发侦测的子字符串，见[侦测词](#runtime-material-detect-tokens)。 |
| `draftMaterialMetadata` | `true` | `true`, `false` | 输出暂时元数据，让后续 ReferenceObfuscate 的密钥逻辑可使用 material。 |
| `nativeCandidate` | `false` | `true`, `false` | 将产生的 guard 标记供 Native 验证与编译。 |

<a id="runtime-material-detect-sources"></a>

#### RuntimeMaterial · detectSources

[源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/antidebug/RuntimeMaterial.kt)

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `inputArguments` | `true` | `true`, `false` | 将 JVM RuntimeMXBean 输入参数作为检测来源读取 |
| `javaToolOptionsEnv` | `true` | `true`, `false` | 将 JAVA_TOOL_OPTIONS 作为检测来源读取 |
| `jdkJavaOptionsEnv` | `true` | `true`, `false` | 将 JDK_JAVA_OPTIONS 作为检测来源读取 |
| `javaOptionsEnv` | `true` | `true`, `false` | 将 _JAVA_OPTIONS 作为检测来源读取 |
| `jmxRemoteProperty` | `false` | `true`, `false` | 属性 `com.sun.management.jmxremote` 有设置时，把属性名称加入检查文字。若希望该属性触发侦测，也请开启 JMX 侦测词。 |

<a id="runtime-material-detect-tokens"></a>

#### RuntimeMaterial · detectTokens

[源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/antidebug/RuntimeMaterial.kt)

用不区分大小写的子字符串比对检查所选来源。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `jdwp` | `true` | `true`, `false` | 检测 JDWP token |
| `xdebug` | `true` | `true`, `false` | 检测旧式 -Xdebug token |
| `xrunjdwp` | `true` | `true`, `false` | 检测旧式 -Xrunjdwp token |
| `noVerify` | `true` | `true`, `false` | 检测 -noverify 及等价的字节码验证禁用 token |
| `dtSocket` | `true` | `true`, `false` | 侦测 `transport=dt_socket`。 |
| `dtShmem` | `true` | `true`, `false` | 侦测 `transport=dt_shmem`。 |
| `genericAgentlib` | `false` | `true`, `false` | 检测通用 -agentlib token。默认关闭以避免 profiler/APM 误报 |
| `genericAgentpath` | `false` | `true`, `false` | 检测通用 -agentpath token。默认关闭以避免 profiler/APM 误报 |
| `javaAgent` | `false` | `true`, `false` | 检测通用 -javaagent token。默认关闭以避免 instrumentation 误报 |
| `jmxRemote` | `false` | `true`, `false` | 检测 JMX remote token。默认关闭，因为它并不总是调试器证据 |
| `extra` | `[]` | 字符串数组 | 额外字面子字符串；会去首尾空白、转小写、去除重复并忽略空项。 |

<a id="redirect"></a>

## 调用与字段重定向

<a id="invoke-dispatcher"></a>

### InvokeDispatcher

`net.spartanb312.grunteon.obfuscator.process.transformers.redirect.InvokeDispatcher.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/redirect/InvokeDispatcher.kt)

让符合条件的调用经过产生的分派器。合用时放在 InvokeProxy、FieldAccessProxy 前。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `chance` | `"0.3"` | `0.0–1.0` · UI Δ `0.01` | 每个符合条件调用点的处理概率。 |
| `maxParams` | `10` | 32 位整数 | 每种调用形状的分派器参数数上限，有接收者时也计入。使用非负整数；0 只允许无参数的调用形状。 |
| `maxHandles` | `10` | 32 位整数 | 每个类内同回传类型群组的候选调用数上限。分派器至少需两个调用；低于 2 不产生。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 字符串数组 | 跳过符合[方法规则](#filters)的方法。 |

<a id="invoke-proxy"></a>

### InvokeProxy

`net.spartanb312.grunteon.obfuscator.process.transformers.redirect.InvokeProxy.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/redirect/InvokeProxy.kt)

用产生的代理调用取代符合条件的直接方法调用。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `chance` | `"0.3"` | `0.0–1.0` · UI Δ `0.01` | 每个符合条件调用点的处理概率。 |
| `outer` | `true` | `true`, `false` | 目标类与方法均 public 时允许外部代理类，否则用调用方内的代理。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 字符串数组 | 跳过符合[方法规则](#filters)的方法。 |

<a id="field-access-proxy"></a>

### FieldAccessProxy

`net.spartanb312.grunteon.obfuscator.process.transformers.redirect.FieldAccessProxy.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/redirect/FieldAccessProxy.kt)

以访问方法取代符合条件的字段读写。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `chance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | 每个合适字段访问点的替换概率。 |
| `getStatic` | `true` | `true`, `false` | 将 GETSTATIC 替换为 static getter |
| `putStatic` | `true` | `true`, `false` | 将 PUTSTATIC 替换为 static setter |
| `getField` | `true` | `true`, `false` | 将 GETFIELD 替换为 getter |
| `putField` | `true` | `true`, `false` | 将 PUTFIELD 替换为 setter |
| `outer` | `true` | `true`, `false` | 目标类与字段均 public 时允许外部代理类，否则用调用方内的代理。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 字符串数组 | 跳过符合[方法规则](#filters)的方法。 |

<a id="renaming"></a>

## 重命名

<a id="class-renamer"></a>

### ClassRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.ClassRenamer.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/ClassRenamer.kt)

产生类映射。重命名后执行 PostProcess 以更新支持的入口资源；由其他系统提供的入口请用类排除。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `dictionary` | `"Alphabet"` | [字典](#dictionaries) | 名称来源，见[字典](#dictionaries)。 |
| `parent` | `"net/spartanb312/obf/"` | 字符串 | JVM 包前缀，例如 `com/acme/`。请保留末尾斜线；空字符串会放在默认包。 |
| `prefix` | `""` | 字符串 | 加在产生名称之前的字符串；空字符串不加。 |
| `reversed` | `false` | `true`, `false` | 在产生的简单类名前加入 U+202E，影响显示方向。 |
| `shuffled` | `false` | `true`, `false` | 打乱类映射生成顺序 |
| `corruptedName` | `false` | `true`, `false` | 在所选名称加入 U+0000，可能使一般加载器或工具无法使用 JAR 项目。 |
| `corruptedExclusion` | `[]` | 字符串数组 | 免加 U+0000 的类规则；这些类仍可能重命名。 |
| `corruptExPredicate` | `[]` | 衍生字段，省略 | 衍生的匹配器。手写 JSON 请省略：已保存的 `[]` 会盖掉由 `corruptedExclusion` 建立的匹配器，而写出非空匹配器可能失败。需要时直接在 JSON 编辑 `corruptedExclusion`。 |

<a id="field-renamer"></a>

### FieldRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.FieldRenamer.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/FieldRenamer.kt)

依类阶层检查名称冲突并重命名字段。Record 元件字段及排除规则可能让整组继承字段保留，以维持连结。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `dictionary` | `"Alphabet"` | [字典](#dictionaries) | 名称来源，见[字典](#dictionaries)。 |
| `prefix` | `""` | 字符串 | 加在产生名称之前的字符串；空字符串不加。 |
| `reversed` | `false` | `true`, `false` | 在产生的字段名称末尾加 U+200E。 |
| `shuffled` | `true` | `true`, `false` | 可写入设置但目前未使用；字段依实现中的类排序分配名称。 |
| `heavyOverloads` | `true` | `true`, `false` | 在安全时允许不同字段描述符共用产生的名称。 |
| `aggressiveShadowNames` | `true` | `true`, `false` | 允许时放宽私有字段的子类名称检查；继承冲突仍会检查。 |
| `excludedNames` | `["INSTANCE", "Companion"]` | 字符串数组 | 保留这些完全相同的字段名，不分所属类。 |
| `fieldExclusions` | `[]` | 字符串数组 | 依精确 `pkg/Owner.field` 或以 `**` 结尾的前缀（如 `pkg/Owner.**`）保留声明字段；不支持正则表达式。 |
| `malPrefix` | `""` | 字符串 | 衍生前缀，未明列于 JSON 时取自 `prefix`。手动修改 `prefix` 时请省略，以免旧值盖掉变更。 |

<a id="method-renamer"></a>

### MethodRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.MethodRenamer.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/MethodRenamer.kt)

在兼容的覆写群组内重命名方法。请排除外部调用的 API，并测试以名称探索成员的框架。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `dictionary` | `"Alphabet"` | [字典](#dictionaries) | 名称来源，见[字典](#dictionaries)。 |
| `enums` | `true` | `true`, `false` | 允许 enum 方法；`values`、`valueOf` 等特殊方法仍受保护。 |
| `interfaces` | `true` | `true`, `false` | 类阶层允许时重命名接口方法。 |
| `heavyOverloads` | `true` | `true`, `false` | 在兼容的不同签名之间重用产生的方法名称。 |
| `aggressiveShadowNames` | `true` | `true`, `false` | 容许在相关类中重用更多名称；false 对子类名称的检查较保守。 |
| `solveBridge` | `true` | `true`, `false` | 分配名称时尝试保持桥接方法与覆写群组一致。 |

<a id="local-var-renamer"></a>

### LocalVarRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.LocalVarRenamer.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/LocalVarRenamer.kt)

重命名局部变量的调试名称，不改槽位。亦可直接删除相关元数据。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `dictionary` | `"Alphabet"` | [字典](#dictionaries) | 名称来源，见[字典](#dictionaries)。 |
| `prefix` | `"\u202E"` | 字符串 | 局部变量名前缀；默认是以 JSON 转义写出的 U+202E。 |
| `deleteASMInfo` | `false` | `true`, `false` | 清除局部变量及方法参数的元数据，不重命名局部变量。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 字符串数组 | 跳过符合[方法规则](#filters)的方法。 |

<a id="mixin-class-renamer"></a>

### MixinClassRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.MixinClassRenamer.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/MixinClassRenamer.kt)

选择符合 `globalConfig.mixinExclusions`、且通过全局与本地类筛选的类，并更新指定的 Mixin JSON 资源。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `dictionary` | `"Alphabet"` | [字典](#dictionaries) | 名称来源，见[字典](#dictionaries)。 |
| `targetPackage` | `"net/spartanb312/obf/mixins/"` | 字符串 | 目的 JVM 包；点号或斜线表示法会正规化，并在需要时补末尾斜线。 |
| `prefix` | `""` | 字符串 | 加在产生名称之前的字符串；空字符串不加。 |
| `mixinFiles` | `["mixins.example.json"]` | 字符串数组 | 要更新的 Mixin 设置 JSON 在 JAR 内的精确路径。 |
| `refmapFiles` | `["mixins.example.refmap.json"]` | 字符串数组 | 要更新的 Mixin refmap JSON 在 JAR 内的精确路径。 |
| `shuffled` | `false` | `true`, `false` | 打乱 Mixin 类映射生成顺序 |

<a id="mixin-field-renamer"></a>

### MixinFieldRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.MixinFieldRenamer.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/MixinFieldRenamer.kt)

在与 MixinClassRenamer 相同的 Mixin 范围内重命名符合条件的字段。启用后测试 Mixin 加载器及目标绑定。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `dictionary` | `"Alphabet"` | [字典](#dictionaries) | 名称来源，见[字典](#dictionaries)。 |
| `prefix` | `""` | 字符串 | 加在产生名称之前的字符串；空字符串不加。 |
| `shuffled` | `true` | `true`, `false` | 打乱 Mixin 字段映射生成顺序 |
| `exclusion` | `["net/spartanb312/Example1", "net/spartanb312/Example2.field"]` | 字符串数组 | 对所属类名或 `owner.field` 作前缀匹配，规则可可选 `**` 结尾。空规则符合全部。 |
| `excludedNames` | `["INSTANCE", "Companion"]` | 字符串数组 | 保留这些完全相同的字段名，不分所属类。 |
| `excludedAnnotations` | `["Lorg/spongepowered/asm/mixin/Shadow;", "Lorg/spongepowered/asm/mixin/Dynamic;"]` | 字符串数组 | 保留带任一指定 JVM 注解描述符的字段，例如 `Lorg/spongepowered/asm/mixin/Shadow;`。 |

<a id="other"></a>

## 反射、引用与类元数据

<a id="reflection-support"></a>

### ReflectionSupport

`net.spartanb312.grunteon.obfuscator.process.transformers.other.ReflectionSupport.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/ReflectionSupport.kt)

辨识支持的反射字面量，让字符串混淆保留明文，并让映射阶段更新可明确解析的名称。放在优化、控制流、加密及重命名之前。外部提供或动态组成的名称仍需另外排除。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `classLiterals` | `true` | `true`, `false` | 侦测传给 `Class.forName` 或 `loadClass` 的类名字面量。 |
| `memberLiterals` | `true` | `true`, `false` | 侦测支持的 `Class.getMethod`、`getField` 及声明成员调用所用的成员名字面量。 |
| `methodHandleLiterals` | `true` | `true`, `false` | 侦测受支持的 `MethodHandles.Lookup` 调用所用名称，例如 `findVirtual`、`findGetter`。 |
| `unknownOwnerFallback` | `true` | `true`, `false` | 无法判定所属类时，若输入类池有同名成员，就保留字面量。重新映射仍需唯一结果。 |

<a id="fake-synthetic-bridge"></a>

### FakeSyntheticBridge

`net.spartanb312.grunteon.obfuscator.process.transformers.other.FakeSyntheticBridge.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/FakeSyntheticBridge.kt)

对符合条件的方法加上 synthetic 及 bridge 标志。合用时在 MethodRenamer 后、ReferenceObfuscate 前执行。部分反射框架会忽略 synthetic 方法。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |

<a id="reference-obfuscate"></a>

### ReferenceObfuscate

`net.spartanb312.grunteon.obfuscator.process.transformers.other.ReferenceObfuscate.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/ReferenceObfuscate.kt)

用 `invokedynamic` 与产生的 bootstrap 方法隐藏合适的调用目标。要使用草稿 material 元数据，先放 RuntimeMaterial。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `chance` | `"0.3"` | `0.0–1.0` · UI Δ `0.01` | 每个符合条件调用点的处理概率。 |
| `metadataClass` | `"net/spartanb312/grunteon/internal/Metadata"` | 字符串 | 承载目标元数据的运行时注解之 JVM 内部名称。请用有效的斜线分隔名称。 |
| `reobfBSM` | `true` | `true`, `false` | 再次混淆产生的 bootstrap 与辅助方法。`nativePipeline.enabled` 为 true 时忽略。 |
| `massiveString` | `true` | `true`, `false` | 使用特长的辅助方法名。`nativePipeline.enabled` 为 true 时忽略。 |
| `generatedHelperNativeCandidate` | `false` | `true`, `false` | 将产生的 bootstrap 标为原生候选，并启用对其他辅助方法的抽样。 |
| `generatedHelperNativeCandidateRatio` | `"0.1"` | `0.0–1.0` · UI Δ `0.01` | 启用标记时，每个其他辅助方法的选中概率；不影响 bootstrap。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 字符串数组 | 会序列化，但目前不会筛掉调用点。请用 `classFilter` 排除类。 |

<a id="decompiler-crasher"></a>

### DecompilerCrasher

`net.spartanb312.grunteon.obfuscator.process.transformers.other.DecompilerCrasher.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/DecompilerCrasher.kt)

以特长字符串填入空缺的类、方法及字段泛型签名。解析泛型签名的工具或程序可能无法运作。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `blankString` | `false` | `true`, `false` | true 使用大量空白字符，false 使用一般长字符串。 |

<a id="shuffle-members"></a>

### ShuffleMembers

`net.spartanb312.grunteon.obfuscator.process.transformers.other.ShuffleMembers.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/ShuffleMembers.kt)

重新排列类档的清单；依赖其顺序的使用端可能受影响。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `methods` | `true` | `true`, `false` | 打乱方法清单。 |
| `fields` | `true` | `true`, `false` | 打乱字段清单。 |
| `annotations` | `true` | `true`, `false` | 打乱类及方法的可见与不可见注解清单。 |
| `exceptions` | `true` | `true`, `false` | `methods` 启用时打乱方法声明的异常顺序，不会打乱异常处理器。 |

<a id="watermark"></a>

### Watermark

`net.spartanb312.grunteon.obfuscator.process.transformers.other.Watermark.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/Watermark.kt)

为所选类加入水印成员。任一水印启用时，名称与消息清单都应非空。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `names` | `["Grunt", "Gruntpocalypse", "Grunteon"]` | 字符串数组 | 产生成员的候选名称；请用有效的 JVM 非限定成员名。 |
| `messages` | `["PROTECTED BY GRUNTEON", "PROTECTED BY EVERETT", "PROTECTED BY YuShengJun"]` | 字符串数组 | 产生水印的文字候选。 |
| `fieldMark` | `true` | `true`, `false` | 添加字段水印 |
| `methodMark` | `true` | `true`, `false` | 添加方法水印 |

<a id="native"></a>

## 原生混淆与编译

原生流水线在 JVM 转换后扫描已标记方法、验证、产生 C++／JNI、编译函数库并连同加载器打包。自动选择 PrimitiveInt、SsaDirect 或 FullJvm，这些不是设置值。用纳入注解标记类或方法，或使用 NativeCandidate；排除注解优先。动态字节码可能需要先经 NativePreProcessor。

注解清单接受 `com.acme.Native`、`com/acme/Native` 或 `Lcom/acme/Native;` 等名称，会正规化为 JVM 注解描述符。NativeCandidate 的描述符模式使用 `*`，方法名称仍用[方法规则](#filters)。只写 `methodExclude` 的规则不启用。

安装可用的 C++ 工具链及含 JNI 标头的 JDK。交叉编译可选 `compilerMode: "Zig"`；只需要部分平台时请明列。若编辑器无法新增或修改目标数组及各目标的对应表，请用 JSON。输出 JAR 必须包含部署作业系统及架构所需的函数库。

<a id="native-pipeline"></a>

### Native 流水线设置

[源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/nativecode/NativePipelineConfig.kt)

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `enabled` | `false` | `true`, `false` | 在 JVM 转换之后、写出 JAR 之前启用 C++／JNI 产生；仅加标记不会启用。 |
| `includedAnnotationList` | `["Lnet/spartanb312/grunteon/annotation/native/NativeIncluded;"]` | 字符串数组 | 将方法或类标为候选。即使清空数组，仍会辨识内置 `NativeIncluded`。 |
| `excludedAnnotationList` | `["Lnet/spartanb312/grunteon/annotation/native/NativeExcluded;"]` | 字符串数组 | 排除带标记的类或方法。排除优先，`NativeExcluded` 永远生效。 |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `failOnValidationError` | `false` | `true`, `false` | 任一已标记候选验证失败即中止；false 跳过不合格候选。 |
| `failOnCompileError` | `false` | `true`, `false` | 原生编译失败时中止；false 记录警告并保留原生编译前的 JVM 方法本体。 |
| `cleanNativeAnnotations` | `true` | `true`, `false` | 成功回写时移除内置 Native 标记；不保证移除所有自订标记或被跳过的标记。 |
| `logSkips` | `true` | `true`, `false` | 记录每个被拒绝的候选及其原因。 |
| `backend` | `"Cpp"` | `"Cpp"`, `"Llvm"` | `Cpp` 已实现；`Llvm` 可解析，但候选无法通过 Native 验证。 |
| `loaderBaseInternalName` | `"net/spartanb312/grunteon/runtime/NativeLoader"` | 字符串 | JVM 内部类名称，以 `/` 分隔非空片段；名称冲突时追加数字后缀。 |
| `libraryBaseName` | `"grunteon_native"` | 字符串 | 不含目录或平台副文件名的文件基名；后端添加平台前缀及后缀。 |
| `libraryResourceDirectory` | `"grunteon/native"` | 字符串 | JAR 内的相对路径，以 `/` 分隔，不得有空白片段、`.` 或 `..`。 |
| `dllName` | `null` | 字符串, `null` | Windows 完整文件名，含所需副文件名。`null` 或空白时由 `libraryBaseName` 推导。 |
| `workDir` | `"build/grunteon/native"` | 字符串 | 可写入的工作目录，用来放置产生的源代码、对象档、函数库及备用 JNI 标头。 |
| `splitSourceFiles` | `true` | `true`, `false` | 合格方法数大于 `maxMethodsPerSourceFile` 时拆分 C++ 源文件。 |
| `maxMethodsPerSourceFile` | `16` | UI `1–4096` · Δ `1` | 拆分门槛和每档目标；切分大小至少为 1。同一类不拆开，因此可能超过目标。 |
| `parallelCompileJobs` | `0` | UI `0–128` · Δ `1` | 拆分源文件的并行编译工作上限；≤0 依 CPU 与记忆体自动决定，也不超过档数。 |
| `optimizationLevel` | `"O1"` | `"O0"`, `"O1"`, `"O2"`, `"O3"`, `"Os"`, `"Oz"` | `O0` 最少优化，`O1` 至 `O3` 逐步加强；`Os`／`Oz` 偏向缩小体积。MSVC 对应 `/Od`、`/O1` 或 `/O2`。 |
| `stripDebugInfo` | `false` | `true`, `false` | 要求工具链略去或移除调试信息，并过滤冲突的调试参数。 |
| `enablePrimitiveIntrinsics` | `true` | `true`, `false` | 在 FullJvm 与 SsaDirect 将支持的 JDK 基本类型调用直接降为 C++，省去 JNI 调用。 |
| `compilerMode` | `"Auto"` | `"Auto"`, `"GnuLike"`, `"Msvc"`, `"Zig"` | `Auto` 依序找 `clang++`、`g++`、`clang-cl`、`cl`；`GnuLike` 与 `Msvc` 选择相应的命令格式；`Zig` 用 `zig c++`，支持交叉编译。 |
| `targetPlatforms` | `[]` | [NativeTargetPreset](#native-targets)[] | 仅 `Zig` 模式使用。`[]` 编译全部六个默认平台；其他模式使用本机。请勿重复指定目标。 |
| `jniIncludeRoot` | `null` | 字符串, `null` | 包含 `jni.h` 的目录。未指定或不可用时寻找目前 JDK、`JAVA_HOME` 及本机 JDK。 |
| `jniHeaderPolicy` | `"AutoFallback"` | `"AutoFallback"`, `"RequireConfiguredTargetHeaders"` | `AutoFallback` 可在支持的路径产生备用平台标头；`RequireConfiguredTargetHeaders` 要求为每个交叉目标明确指定 `jni_md.h` 的目录。 |
| `targetJniIncludeDirs` | `{}` | `{ "linux-x86_64": "/path/to/include" }` | 以目标资源 ID 对应包含 `jni_md.h` 的目录；见[目标平台](#native-targets)。 |
| `compilerExecutable` | `null` | 字符串, `null` | 路径或 `PATH` 中的命令；`null` 或空白时自动侦测。Zig 仅填执行文件名称。 |
| `compilerArgs` | `[]` | 字符串数组 | 所有目标共用的工具链额外参数，每项数组元素是一个参数。 |
| `targetCompilerArgs` | `{}` | `{ "linux-x86_64": ["-DFLAG=1"] }` | 以平台资源 ID 指定额外参数，接在 `compilerArgs` 之外使用。 |

<a id="native-targets"></a>

### Zig 目标平台与资源 ID

函数库嵌入 `<libraryResourceDirectory>/<resource ID>/<library file>`。加载时产生的 JVM 加载器可选目前 OS／架构的资源。Zig 目标三元组传给 Zig；JSON 对应表用资源 ID，不用三元组。

| NativeTargetPreset | 资源 ID | Zig 目标 |
| --- | --- | --- |
| `WindowsX86_64` | `windows-x86_64` | `x86_64-windows-gnu` |
| `WindowsAarch64` | `windows-aarch64` | `aarch64-windows-gnu` |
| `LinuxX86_64` | `linux-x86_64` | `x86_64-linux-gnu` |
| `LinuxAarch64` | `linux-aarch64` | `aarch64-linux-gnu` |
| `MacosX86_64` | `macos-x86_64` | `x86_64-macos` |
| `MacosAarch64` | `macos-aarch64` | `aarch64-macos` |

<a id="native-pre-processor"></a>

### NativePreProcessor

`net.spartanb312.grunteon.obfuscator.process.transformers.nativecode.NativePreProcessor.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/nativecode/NativePreProcessor.kt)

将 JVM 动态操作移到同类的静态辅助方法，仍由 JVM 连结。辅助方法排除于原生编译。放在会加入动态指令的转换器之后、NativeCandidate 之前。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `helperPrefix` | `"__grt$indy$"` | 字符串 | `invokedynamic` 桥接方法的名称前缀。 |
| `constantDynamicHelperPrefix` | `"__grt$condy$"` | 字符串 | `ConstantDynamic` 桥接方法的名称前缀。 |
| `methodHandleHelperPrefix` | `"__grt$mh$"` | 字符串 | 签名多型 `MethodHandle` 桥接方法的名称前缀。 |
| `bridgeMethodHandleInvokes` | `true` | `true`, `false` | 通过静态辅助方法桥接 `MethodHandle.invoke` 与 `invokeExact`。 |
| `processGeneratedMethods` | `true` | `true`, `false` | 也扫描已产生的 JVM 方法是否包含动态指令。 |

<a id="native-candidate"></a>

### NativeCandidate

`net.spartanb312.grunteon.obfuscator.process.transformers.nativecode.NativeCandidate.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/nativecode/NativeCandidate.kt)

依第一条命中的有效规则标记方法。规则至少需要一个方法／描述符模式，或必备注解，才会启用。可匹配现行与原始类名／描述符；方法名称采现行名称。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `rules` | `[]` | 对象数组 · [Rule](#native-candidate-rule) | 有顺序的[规则对象](#native-candidate-rule)；`[]` 不自动标记。 |
| `annotation` | `"Lnet/spartanb312/grunteon/annotation/native/NativeIncluded;"` | 字符串 | 要加上的标记。空白停用标记；自订标记也要填入 `nativePipeline.includedAnnotationList`。 |
| `logMarkedMethods` | `true` | `true`, `false` | 在摘要列出命中方法；false 仍会输出总数。 |
| `logLimit` | `256` | UI `0–100000` · Δ `1` | 列出的方法数上限；开启详细日志时，≤0 表示全列。 |

<a id="native-candidate-rule"></a>

#### NativeCandidate · rules[]

[源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/nativecode/NativeCandidate.kt)

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `name` | `"user"` | 字符串 | 摘要中的名称，不影响匹配。 |
| `methodInclude` | `[]` | 字符串数组 | 纳入的[方法规则](#filters)；空数组不限方法名称。 |
| `methodExclude` | `[]` | 字符串数组 | 排除的[方法规则](#filters)；只对本条规则生效。 |
| `descriptorInclude` | `[]` | 字符串数组 | JVM 描述符模式；`*` 匹配任意子字符串，例如 `(*)I`。空数组不限描述符。 |
| `descriptorExclude` | `[]` | 字符串数组 | 排除符合的 JVM 描述符；通配符同 `descriptorInclude`。 |
| `requiredAnnotationList` | `[]` | 字符串数组 | 类或方法需带至少一个列出的注解；空数组无此要求。 |
| `excludedAnnotationList` | `["Lnet/spartanb312/grunteon/annotation/native/NativeExcluded;"]` | 字符串数组 | 类或方法带任一列出的注解即不符合本规则。 |
| `includeGenerated` | `true` | `true`, `false` | 允许 Grunteon 产生的方法。 |
| `includeConstructors` | `false` | `true`, `false` | 允许标记 `<init>`；Native 验证仍拒绝建构函数本体。 |
| `includeClassInitializers` | `false` | `true`, `false` | 允许标记 `<clinit>`；原生回写需走代理方法。 |
| `includeInterfaceMethods` | `false` | `true`, `false` | 允许标记接口中有方法体的方法；抽象方法仍跳过。 |

<a id="native-example"></a>

### Native 示例

若要跑一个小测试，在测试目录将下列类保存为 `ManualDemo.java`，并建立 `input.jar`。接着的设置只选择 `ManualDemo.plus(I)I`；使用自己的 JAR 时替换所属类、方法名与描述符。

```java
class ManualDemo {
    public static void main(String[] args) {
        if (plus(41) != 42) throw new AssertionError("Wrong result");
        System.out.println("manual-smoke-ok");
    }
    static int plus(int value) {
        return value + 1;
    }
}
```

```sh
javac --release 17 ManualDemo.java
jar --create --file input.jar --main-class ManualDemo ManualDemo.class
```

将下列内容保存为 `native.json`。开启失败标志，让验证或编译失败时停止测试，而不是保留 JVM 字节码继续。

```json
{
  "globalConfig": {
    "input": "input.jar",
    "output": "output-native.jar"
  },
  "transformers": [
    {
      "config": {
        "type": "net.spartanb312.grunteon.obfuscator.process.transformers.nativecode.NativePreProcessor.Config"
      }
    },
    {
      "config": {
        "type": "net.spartanb312.grunteon.obfuscator.process.transformers.nativecode.NativeCandidate.Config",
        "rules": [
          {
            "name": "One method",
            "methodInclude": ["ManualDemo.plus(I)I"]
          }
        ]
      }
    }
  ],
  "nativePipeline": {
    "enabled": true,
    "failOnValidationError": true,
    "failOnCompileError": true
  }
}
```

在含 Grunteon JAR 的测试目录执行。确认日志显示一个方法已原生化，且产物印出 `manual-smoke-ok`。

```sh
java --enable-native-access=ALL-UNNAMED -cp Grunteon-3.0.0-all.jar net.spartanb312.grunteon.obfuscator.MainKt --config native.json
java --enable-native-access=ALL-UNNAMED -jar output-native.jar
```

<a id="plugins"></a>

## 随源代码提供的扩展

从仓库根目录构建扩展 JAR，将所需文件复制到工作目录的 `plugins/`。桌面版请重启后再开启使用外挂的设置；命令行会先加载外挂再读 JSON。请用相符版本，通用桌面 JAR 本身不含这些扩展转换器。

```sh
./gradlew :grunt-yapyap:jar :grunt-glsl:jar
```

```powershell
.\gradlew.bat :grunt-yapyap:jar :grunt-glsl:jar
```

- `grunt-yapyap/build/libs/grunt-yapyap.jar`
- `grunt-glsl/build/libs/grunt-glsl.jar`

<a id="number-speck-encrypt"></a>

### NumberSPECKEncrypt

`net.spartanb312.grunt.yapyap.transformers.encrypt.number.NumberSPECKEncrypt.Config` · [源代码](../grunt-yapyap/src/main/kotlin/net/spartanb312/grunt/yapyap/transformers/encrypt/number/NumberSPECKEncrypt.kt)

Yapyap 扩展。以 SPECK 编码数字位样式并注入运行时还原辅助方法。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `integer` | `true` | `true`, `false` | 对合适的 `int` 常量使用 SPECK32/64。 |
| `long` | `true` | `true`, `false` | 对合适的 `long` 常量使用 SPECK64/128。 |
| `float` | `true` | `true`, `false` | 以 SPECK32/64 处理 `float` 的原始位。 |
| `double` | `true` | `true`, `false` | 以 SPECK64/128 处理 `double` 的原始位。 |
| `chance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | 每个合适数字字面量在动态调整前的基础概率。 |
| `maxInstructions` | `16384` | 32 位整数 | 跳过指令节点数达此值的方法（含虚拟指令）。请用正值，≤0 全部跳过。 |
| `dynamicStrength` | `true` | `true`, `false` | 概率乘上 `(maxInstructions - currentSize) / maxInstructions`，倍率限制在 0–1。较大的方法较少被改写。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 字符串数组 | 跳过符合[方法规则](#filters)的方法。 |

<a id="number-attribute-based-encrypt"></a>

### NumberAttributeBasedEncrypt

`net.spartanb312.grunt.yapyap.transformers.encrypt.number.NumberAttributeBasedEncrypt.Config` · [源代码](../grunt-yapyap/src/main/kotlin/net/spartanb312/grunt/yapyap/transformers/encrypt/number/NumberAttributeBasedEncrypt.kt)

Yapyap 扩展。将数字常量收集至各类的密文池，使用 CP-ABE（密文策略属性式加密）。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `integer` | `true` | `true`, `false` | 转换符合条件的 `int` 常量。 |
| `long` | `true` | `true`, `false` | 转换符合条件的 `long` 常量。 |
| `float` | `true` | `true`, `false` | 转换符合条件的 `float` 常量。 |
| `double` | `true` | `true`, `false` | 转换符合条件的 `double` 常量。 |
| `chance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | 每个合适的数字常量加入类池的概率。 |
| `minPoolSize` | `4` | 32 位整数 | 每个类要产生池至少需抽到的常量数量。请用正值，且不大于 `maxPoolSize`。 |
| `maxPoolSize` | `1024` | 32 位整数 | 单一类池收集的项目上限；≤0 不收集。 |
| `maxInstructions` | `16384` | 32 位整数 | 跳过指令节点数达此值的方法（含虚拟指令）。请用正值，≤0 全部跳过。 |
| `rBits` | `256` | 32 位整数 | jPBC Type A 子群阶的正整数位长度；未调整配对参数时请保留默认。 |
| `qBits` | `1536` | 32 位整数 | jPBC Type A 基域的正整数位长度；应大于 `rBits`。 |
| `useNative` | `true` | `true`, `false` | 尝试使用 jPBC 的 PBC 原生实现并包含可选 PBC／JNA 运行时依赖库；false 用 Java。 |
| `appId` | `"grunt-yapyap"` | 字符串 | 嵌入 CP-ABE 属性 `app:<appId>` 的应用程序字符串。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 字符串数组 | 跳过符合[方法规则](#filters)的方法。 |

<a id="string-attribute-based-encrypt"></a>

### StringAttributeBasedEncrypt

`net.spartanb312.grunt.yapyap.transformers.encrypt.string.StringAttributeBasedEncrypt.Config` · [源代码](../grunt-yapyap/src/main/kotlin/net/spartanb312/grunt/yapyap/transformers/encrypt/string/StringAttributeBasedEncrypt.kt)

Yapyap 扩展。将合适的非空字符串常量收集至各类的 CP-ABE 密文池。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 用[类筛选](#filters)选择本阶段处理的类。 |
| `chance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | 每个合适的字符串常量加入类池的概率。 |
| `minPoolSize` | `2` | 32 位整数 | 每个类要产生池至少需抽到的常量数量。请用正值，且不大于 `maxPoolSize`。 |
| `maxPoolSize` | `512` | 32 位整数 | 单一类池收集的项目上限；≤0 不收集。 |
| `maxInstructions` | `16384` | 32 位整数 | 跳过指令节点数达此值的方法（含虚拟指令）。请用正值，≤0 全部跳过。 |
| `rBits` | `256` | 32 位整数 | jPBC Type A 子群阶的正整数位长度；未调整配对参数时请保留默认。 |
| `qBits` | `1536` | 32 位整数 | jPBC Type A 基域的正整数位长度；应大于 `rBits`。 |
| `useNative` | `true` | `true`, `false` | 尝试使用 jPBC 的 PBC 原生实现并包含可选 PBC／JNA 运行时依赖库；false 用 Java。 |
| `appId` | `"grunt-yapyap"` | 字符串 | 嵌入 CP-ABE 属性 `app:<appId>` 的应用程序字符串。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 字符串数组 | 跳过符合[方法规则](#filters)的方法。 |

<a id="glsl-obfuscator"></a>

### GlslObfuscator

`net.spartanb312.grunt.glsl.transformers.GlslObfuscator.Config` · [源代码](../grunt-glsl/src/main/kotlin/net/spartanb312/grunt/glsl/transformers/GlslObfuscator.kt)

GLSL 扩展。处理选定的 UTF-8 着色器资源；被引入的文件也须符合资源筛选。若桌面编辑器将膨胀倍率显示为只读，请改 JSON。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `pathInclude` | `["**.glsl", "**.vert", "**.frag", "**.vsh", "**.fsh", "**.geom", "**.tesc", "**.tese", "**.comp", "**.csh"]` | 字符串数组 | JAR 资源规则：精确路径、`**` 全选、`**.frag` 匹配后缀、`shaders/**` 匹配前缀。空数组不选。 |
| `pathExclude` | `["META-INF/**"]` | 字符串数组 | 排除命中的资源路径，优先于纳入；语法同 `pathInclude`。 |
| `includeRoots` | `["", "shaders", "assets/minecraft/shaders"]` | 字符串数组 | 依顺序搜寻的资源根路径，用来解析角括号引入；`""` 是归档根目录。 |
| `preserveNames` | `["main", "gl_*"]` | 字符串数组 | 要保留的名称，支持精确匹配或单侧 `*` 前缀／后缀匹配。单独 `*` 符合所有名称。 |
| `renameLocals` | `true` | `true`, `false` | 重命名合适的局部变量及其使用处。 |
| `renameParameters` | `true` | `true`, `false` | 重命名合适的函数参数及其使用处。 |
| `renamePrivateFunctions` | `true` | `true`, `false` | 重命名合适的私有着色器函数；保留规则与外部可见名称不变。 |
| `inlineEnabled` | `true` | `true`, `false` | 在调用点展开合适的私有叶函数调用。 |
| `inlineMaxStatements` | `8` | 32 位整数 | 候选函数的叙述数上限，包含最后 return；≤0 不允许。 |
| `inlineMaxCallSitesPerFunction` | `16` | 32 位整数 | 可替换调用点超过此数时跳过函数；≤0 停用替换。 |
| `inlineMaxExpansionRatio` | `1.5` | 数值 | 函数各处修补的替换字符数与原字符数比值上限。用正的 JSON 数值；1 不允许这些修补净增长。 |
| `removeFullyInlinedPrivateFunctions` | `true` | `true`, `false` | 若侦测到的调用均可内联，移除私有函数。 |
| `failOnMissingIncludes` | `false` | `true`, `false` | 无法解析引入时中止；false 记录警告并继续。 |

<a id="postprocess"></a>

## 后处理

<a id="post-process"></a>

### PostProcess

`net.spartanb312.grunteon.obfuscator.process.transformers.PostProcess.Config` · [源代码](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/PostProcess.kt)

重命名后更新支持的 JAR 元数据，并清除内部标记与虚拟指令。请放在 JVM 流水线最后。

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [类筛选](#filters) | 只限制注解清理范围；资源改写与虚拟指令移除不受此筛选控制。 |
| `manifest` | `true` | `true`, `false` | 更新 `META-INF/MANIFEST.MF` 中指定的入口属性。 |
| `pluginMain` | `true` | `true`, `false` | 更新 Bukkit `plugin.yml` 的 `main:` 行。 |
| `bungeeMain` | `true` | `true`, `false` | 更新 `bungee.yml` 的 `main:` 行。 |
| `fabricMain` | `true` | `true`, `false` | 更新 `fabric.mod.json` 支持的入口。 |
| `velocityMain` | `true` | `true`, `false` | 更新 `velocity-plugin.json` 中的 `main`。 |
| `manifestReplace` | `["Main-Class:", "Launch-Entry:"]` | 字符串数组 | Manifest 的精确行前缀，含冒号。仅 `manifest` 为 true 时使用。 |

<a id="desktop"></a>

## 桌面应用程序设置

**Settings** 将应用程序偏好写入 `app_config.json`，最近设置路径存于 `app_state.json`。两者与 **Save Config** 的项目 JSON 分开。偏好会在编辑后短暂延迟自动保存，正常离开时也会写入。

Windows：`%APPDATA%/Grunteon`（备用 `~/AppData/Roaming/Grunteon`）。macOS：`~/Library/Application Support/Grunteon`。Linux：`$XDG_CONFIG_HOME/Grunteon`（备用 `~/.config/Grunteon`）。

<a id="app-config"></a>

### AppConfig

[源代码](../grunt-ui/src/main/kotlin/net/spartanb312/grunteon/ui/Models.kt)

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `startupAction` | `"LoadLastConfig"` | `"LoadLastConfig"`, `"NewConfig"` | `LoadLastConfig` 重开上一份设置，无法开启时改用新设置；`NewConfig` 直接开空白设置。 |
| `language` | `"English"` | `"Arabic"`, `"ChineseCN"`, `"ChineseTW"`, `"English"`, `"French"`, `"German"`, `"Japanese"`, `"Korean"`, `"Polish"`, `"Portuguese"`, `"Russian"`, `"Spanish"` | 界面语言。缺少的翻译回退到英文；与本手册的语言版本无关。 |
| `uiScale` | `"1"` | UI `0.5–4.0` · Δ `0.1` | 调整整体版面缩放；手写请用界面范围内的正值。 |
| `fontScale` | `"1"` | UI `0.5–4.0` · Δ `0.1` | 调整文字缩放；手写请用界面范围内的正值。 |
| `themeMode` | `"Auto"` | `"Auto"`, `"Dark"`, `"Light"` | `Auto` 跟随系统；`Dark` 与 `Light` 固定深色或浅色。 |
| `uiLogLevel` | `"Info"` | `"Info"`, `"Debug"` | 执行日志的最低层级。`Debug` 包含 `Info` 隐藏的诊断消息。 |

<a id="app-state"></a>

### AppState

[源代码](../grunt-ui/src/main/kotlin/net/spartanb312/grunteon/ui/Models.kt)

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `configPath` | `null` | 路径, `null` | UI 记录最近开启或保存的项目设置路径；`null` 表示没有上次的项目。 |

<a id="backend"></a>

## 可选 HTTP 后端

仓库也提供独立的 Spring Boot 服务及 Redis 任务队列。启动可连线的 Redis，再用 JDK 25 构建并执行服务。请使用可信的工作设置；每个工作都在 Java 工作进程执行。

```sh
./gradlew :grunt-backend:bootJar
```

```powershell
.\gradlew.bat :grunt-backend:bootJar
```

```sh
java --enable-native-access=ALL-UNNAMED -jar grunt-backend/build/libs/grunt-backend.jar
```

开启 `http://localhost:8080/` 使用工作表单。API 接受 multipart `POST /api/jobs` 的 `config`、`input` 和选填 `libs`。用 `GET /api/jobs/{jobId}` 查状态，以 `GET /api/jobs/{jobId}/result` 下载。工作进程以服务端上传／输出路径取代项目 input/output/libs，并打包已有的输出、映射、日志与正规化设置。

下列默认来自服务设置，以 Spring 设置指定，与项目 JSON 分开。

[源代码](../grunt-backend/src/main/resources/application.yml) · [源代码](../grunt-backend/src/main/kotlin/net/spartanb312/grunteon/backend/BackendApplication.kt)

| 设置 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `server.port` | `8080` | `1–65535` | HTTP 监听连接埠。 |
| `server.servlet.multipart.max-file-size` | `512MB` | 数据大小，例如 `512MB` | 单一 multipart 文件大小上限。 |
| `server.servlet.multipart.max-request-size` | `2048MB` | 数据大小，例如 `512MB` | 整个 multipart 请求的大小上限。 |
| `spring.data.redis.host` | `localhost` | 字符串 | Redis 主机名或 IP 位址。 |
| `spring.data.redis.port` | `6379` | `1–65535` | Redis 连线埠。 |
| `grunteon.backend.work-dir` | `work/backend-jobs` | 路径 | 保存工作及结果的可写入目录。 |
| `grunteon.backend.queue-key` | `grunteon:jobs:queue` | 字符串 | 待处理队列的 Redis 键；隔离队列请用不同键。 |
| `grunteon.backend.job-key-prefix` | `grunteon:jobs:` | 字符串 | 加在工作 ID 前，组成 Redis 元数据键。 |
| `grunteon.backend.worker-concurrency` | `2` | 32 位整数 | 工作进程槽位数；低于 1 视为 1。 |
| `grunteon.backend.java-executable` | `""` | 字符串 | Java 执行档路径或命令。空白使用服务目前的 Java 安装。 |
| `grunteon.backend.worker-java-options` | `["-Xmx4G"]` | 字符串数组 | 工作 JVM 参数；每个数组项目是一个参数。 |
| `grunteon.backend.worker-timeout-seconds` | `0` | 64 位整数 | 工作进程时限（秒）；≤0 不限。 |

<a id="troubleshooting"></a>

## 故障排查

- **JAR 无法启动：**先和原始输入对照。检查依赖库与入口资源，排除 API 或反射类，并停用最后加入的转换器。排查时关闭破坏归档及名称的选项。
- **转换器没有作用：**确认已启用，检查精确 `type`、筛选、注解排除、限制及概率。先用一个类和一个转换器测试，再扩大。
- **没有原生函数库或加载失败：**检查扫描及编译日志，核对 C++ 工具链与 JNI 标头路径，并确认输出包含运行环境 OS／架构的资源 ID。不接受退回 JVM 时请启用 Native 失败标志。
- **未知的设置类型：**确认完整类型名称正确，且必要外挂 JAR 在开启设置前已加载。

<a id="source-reference"></a>

## 源代码索引

各表上方的连结指向实现。默认值与范围依目前设置结构；功能说明亦参考设计笔记。两者不一致时，以此分支的实际行为为准。

- [ObfConfig.kt](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/ObfConfig.kt)
- [TransformerRegistry.kt](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/TransformerRegistry.kt)
- [Grunteon.kt](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/Grunteon.kt)
- [OrderCheck.kt](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/pipeline/OrderCheck.kt)
- [Exclusion.kt](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/util/filters/Exclusion.kt)
- [JarDumper.kt](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/resource/JarDumper.kt)
- [NativePipelineRunner.kt](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/nativecode/NativePipelineRunner.kt)
- [NativeCompiler.kt](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/nativecode/NativeCompiler.kt)
- [PluginManager.kt](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/plugin/PluginManager.kt)
- [UI Models.kt](../grunt-ui/src/main/kotlin/net/spartanb312/grunteon/ui/Models.kt)

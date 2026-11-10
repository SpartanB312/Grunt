# Grunteon user guide

**English** · [正體中文](USER_GUIDE.zh-TW.md) · [简体中文](USER_GUIDE.zh-CN.md) · [Deutsch](USER_GUIDE.de.md) · [Русский](USER_GUIDE.ru.md) · [日本語](USER_GUIDE.ja.md)

[Project README](../README.md)

This guide covers Grunteon 3.0.0: desktop and CLI jobs, all built-in transformers, the native pipeline, and the Yapyap and GLSL extensions provided in this repository. Configuration keys and enum values are shown exactly as they appear in JSON.

## Contents

- [Quick start](#quick-start)
- [Configuration and execution order](#configuration)
- [Global settings](#global-config)
- [Class and member filters](#filters)
- [Naming dictionaries](#dictionaries)
- [Optimization](#optimization) — [DeadCodeRemove](#dead-code-remove), [EnumOptimize](#enum-optimize), [KotlinClassShrink](#kotlin-class-shrink), [ClassShrink](#class-shrink), [SourceDebugInfoHide](#source-debug-info-hide), [StringEqualsOptimize](#string-equals-optimize), [MethodInliner](#method-inliner)
- [Control flow and IR diagnostics](#controlflow) — [ControlflowFlattening](#controlflow-flattening), [ControlflowFlatteningSSA](#controlflow-flattening-ssa), [ControlflowJump](#controlflow-jump), [FlowIRRoundTrip](#flow-ir-round-trip), [SSARoundTrip](#ssa-round-trip)
- [Constants and arithmetic](#encryption) — [ArithmeticSubstitute](#arithmetic-substitute), [NumberBasicEncrypt](#number-basic-encrypt), [StringArrayedEncrypt (StringBasicEncrypt)](#string-arrayed-encrypt)
- [Fields, parameters, and extra classes](#miscellaneous) — [DeclaredFieldsExtract](#declared-fields-extract), [ParameterObfuscate](#parameter-obfuscate), [TrashClassGenerator](#trash-class-generator)
- [Runtime material and analysis decoys](#antidebug) — [AntiLLM](#anti-llm), [RuntimeMaterial](#runtime-material)
- [Call and field redirection](#redirect) — [InvokeDispatcher](#invoke-dispatcher), [InvokeProxy](#invoke-proxy), [FieldAccessProxy](#field-access-proxy)
- [Renaming](#renaming) — [ClassRenamer](#class-renamer), [FieldRenamer](#field-renamer), [MethodRenamer](#method-renamer), [LocalVarRenamer](#local-var-renamer), [MixinClassRenamer](#mixin-class-renamer), [MixinFieldRenamer](#mixin-field-renamer)
- [Reflection, references, and class metadata](#other) — [ReflectionSupport](#reflection-support), [FakeSyntheticBridge](#fake-synthetic-bridge), [ReferenceObfuscate](#reference-obfuscate), [DecompilerCrasher](#decompiler-crasher), [ShuffleMembers](#shuffle-members), [Watermark](#watermark)
- [Native obfuscation and compilation](#native) — [NativePreProcessor](#native-pre-processor), [NativeCandidate](#native-candidate), [Native pipeline settings](#native-pipeline), [Zig targets and resource IDs](#native-targets), [Native example](#native-example)
- [Bundled source extensions](#plugins) — [NumberSPECKEncrypt](#number-speck-encrypt), [NumberAttributeBasedEncrypt](#number-attribute-based-encrypt), [StringAttributeBasedEncrypt](#string-attribute-based-encrypt), [GlslObfuscator](#glsl-obfuscator)
- [Post-processing](#postprocess) — [PostProcess](#post-process)
- [Desktop application settings](#desktop)
- [Optional HTTP backend](#backend)
- [Troubleshooting](#troubleshooting)
- [Source reference](#source-reference)

<a id="quick-start"></a>

## Quick start

<a id="install"></a>

### Get or build the application

Use JDK 25. Run `java -version` to verify the active Java. Get the `grunteon-ui-universal-jar` artifact from [Grunteon CI](https://github.com/SpartanB312/Grunt/actions/workflows/gradle.yml), or build from the repository root:

```sh
./gradlew :grunt-bootstrap:jar :grunt-index:jar :grunt-ir:jar :grunt-main:jar
./gradlew :grunt-ui:packageUniversalUberJar
```

```powershell
.\gradlew.bat :grunt-bootstrap:jar :grunt-index:jar :grunt-ir:jar :grunt-main:jar
.\gradlew.bat :grunt-ui:packageUniversalUberJar
```

The build writes `grunt-ui/build/compose/jars/Grunteon-3.0.0-all.jar`. The packaged desktop runtimes are Windows x64, Linux x64, macOS x64 and macOS arm64. These desktop platforms are independent of the [native compilation targets](#native-targets).

<a id="desktop-run"></a>

### Desktop workflow

Start the JAR from its directory. The steps below use the English UI labels.

```sh
java --enable-native-access=ALL-UNNAMED -jar Grunteon-3.0.0-all.jar
```

1. Open **General**. Set **Input**, add the dependencies under **Libraries**, and choose a separate **Output** path.
2. Open **Editor**. Add a transformer such as **DeadCodeRemove**, select it to edit settings, and arrange enabled entries from top to bottom.
3. Use **Save Config** to keep the project JSON. Click **Run Obfuscation**, check the log, and run or load the result in the same environment as the original input.

<a id="cli-run"></a>

### Command-line workflow

Put an input JAR and the Grunteon JAR in your working directory. Save this example as `config.json`. It enables one cleanup pass and leaves native compilation off.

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

Run the CLI entry point with the same JAR. Use the real path if the Grunteon JAR is elsewhere.

```sh
java --enable-native-access=ALL-UNNAMED -cp Grunteon-3.0.0-all.jar net.spartanb312.grunteon.obfuscator.MainKt --config config.json
```

The CLI accepts `--config <path>` or `--config=<path>`, defaulting to `config.json`. Without `--silent` it logs to the console and `logs/`. With `--silent` the CLI does not install that logger; the startup banner and execution time still print. The desktop launcher instead accepts `--disablePlugin` to skip plugin discovery.

Relative file paths, including input, output, dependency paths and the plugin directory, are resolved from the process working directory. They do not become relative to the JSON file. If an output already exists, the engine can replace it. For a runnable JAR, try `java -jar output.jar`; for a mod or library, use its usual host and dependencies.

<a id="configuration"></a>

## Configuration and execution order

Tables use JSON literals for defaults. A default of `{}` means the nested object uses its own defaults. An omitted key uses its default; unknown keys are ignored, so check spelling when editing JSON. Enum values and type IDs are case-sensitive. Read-only desktop fields can be set in JSON.

**UI** and **Δ** identify an editor range and step. They are not JSON validation. The effect column describes runtime limits and special values. Unqualified integer fields accept signed 32-bit integers at parse time; use the practical limits described for each setting. Write Decimal probabilities and scales as quoted decimals, such as `"0.25"`; ordinary integer or Double settings use unquoted numbers. A probability is intended to be between 0 and 1 inclusive, but method eligibility, per-stage clamps and dynamic scaling still apply.

<a id="obf-config"></a>

### ObfConfig

[Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/ObfConfig.kt)

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `globalConfig` | `{}` | JSON object | Job-wide input, output, and defaults; see [global settings](#global-config). |
| `transformers` | `[]` | Array of objects · [TransformerEntry](#transformer-entry) | Ordered list of passes. An empty list applies no JVM passes. |
| `nativePipeline` | `{}` | JSON object | Optional stage after JVM passes; see [native settings](#native-pipeline). |

<a id="transformer-entry"></a>

### TransformerEntry

[Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/ObfConfig.kt)

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `name` | `""` | String | Optional entry label. It does not choose the transformer. |
| `enabled` | `true` | `true`, `false` | Runs this entry when true. Disabled entries are still parsed and their types must be registered. |
| `config` | Required | JSON object | Settings object. Its required `type` is the fully qualified identifier shown above each transformer table. |

<a id="order"></a>

### Order and compatibility

Enabled entries run in array order. The engine rejects violated order rules rather than sorting the pipeline. Repeat entries are allowed, but later entries see earlier changes. After the last mapping-producing renamer the engine automatically inserts `MappingApplier`; it has no user settings.

A useful starting order for the passes you enable: ReflectionSupport → optimization → TrashClassGenerator → AntiLLM → control flow → constants → redirection → RuntimeMaterial → renaming → other passes → NativePreProcessor → NativeCandidate → PostProcess. Keep the native pipeline itself in its own top-level object. Follow any additional constraints in each pass's section or the engine's order error.

<a id="global-config"></a>

## Global settings

[Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/ObfConfig.kt)

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `input` | `"input.jar"` | String | Existing JAR/ZIP file or directory containing classes and resources. |
| `libs` | `[]` | String array | Dependencies for resolution, not copied to the output. Each item is an archive or a directory searched recursively for `.jar` files. |
| `output` | `"output.jar"` | String, `null` | Destination JAR path; use `null` to skip writing it. Use a different path from the input. |
| `dumpMappings` | `true` | `true`, `false` | Writes class, field and method mappings only when the caller supplies a mapping destination, e.g. the backend. Standard UI/CLI does not create a mapping file. |
| `exclusions` | `["net/example/package/**", "net/example/Class"]` | String array | Global class exclusion rules used by most passes and by the writer's frame policy. See the exceptions under [filters](#filters). |
| `mixinExclusions` | `["net/spartanb312/client/mixins/**", "net/spartanb312/common/MixinExampleClass"]` | String array | Mixin class rules. Most normal passes skip these classes; Mixin renamers use these rules as their inclusion set. |
| `controllableRandom` | `true` | `true`, `false` | Uses `baseSeed` when true; otherwise obtains random seed material. Some passes use independent randomness. |
| `baseSeed` | `"114514"` | String | Seed text, not a number; used only with `controllableRandom`. It does not guarantee byte-identical builds. |
| `customDictionary` | `"customDictionary.txt"` | String | Path to a UTF-8 file for `CustomDictionary`, one name per line. A missing file falls back to `Alphabet`; supply usable, nonempty names. |
| `customIncrementalDictionary` | `["a", "b", "c", "d", "e", "f", "g", "h", "i", "j", "k", "l", "m", "n", "o", "p", "q", "r", "s", "u", "w", "x", "y", "z"]` | String array | Nonempty list of usable name fragments for `CustomIncrementable`. A pass may concatenate them after exhausting single entries. |
| `forceComputeMax` | `false` | `true`, `false` | Prefers ASM `COMPUTE_MAXS` over `COMPUTE_FRAMES` when writing classes; does not enable verbose logs. |
| `missingCheck` | `true` | `true`, `false` | Reports unresolved classes/references during output and lets them trigger the `COMPUTE_MAXS` fallback. Disabling it does not supply dependencies. |
| `corruptHeaders` | `false` | `true`, `false` | Uses the altered ZIP header writer. Standard ZIP tools or runtimes may reject the resulting archive. |
| `corruptCRC32` | `false` | `true`, `false` | Writes deliberately incorrect CRC32 values. Readers that check CRC may reject the archive. |
| `removeTimeStamps` | `false` | `true`, `false` | Sets output entry times to zero. This alone does not make output reproducible. |
| `compressionLevel` | `9` | `-1`, `0`–`9` | Deflate level: `-1` uses the library default, `0` disables compression, `1` is fastest, `9` is strongest. |
| `archiveComment` | `""` | String | ZIP archive comment in standard output; empty omits it. Keep within 65,535 UTF-8 bytes. |
| `fileRemovePrefix` | `[]` | String array | Omits archive entries whose names start with any literal value. An empty string matches every name. |
| `fileRemoveSuffix` | `[]` | String array | Omits archive entries whose names end with any literal value, e.g. `".SF"`. An empty string matches every name. |
| `profiler` | `false` | `true`, `false` | Hidden, deprecated setting. The backend worker passes it to its file logger; it does not switch on a UI/CLI profiler. |

<a id="filters"></a>

## Class and member filters

Class rules use case-sensitive JVM internal names. `com/acme/Main` is an exact class, `com/acme/**` matches all classes under the package prefix, `com/acme/Event**` matches a name prefix, and `**` matches all. Only a trailing `**` acts as a wildcard; dots, single stars and regex syntax are not translated.

Method rules also accept a class name to match all its methods, `com/acme/Main.run` for all overloads, or `com/acme/Main.run(I)V` for one JVM descriptor. A trailing `**` does prefix matching against the full method signature. Field rules vary by renamer; see [FieldRenamer](#field-renamer) and [MixinFieldRenamer](#mixin-field-renamer).

This filter selects application classes but skips the public API package and one specific entry point:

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

Most JVM passes combine `globalConfig.exclusions` and `mixinExclusions` with their own class filter. ControlflowJump selects targets with its own filter. Mixin renamers include the Mixin scope; GLSL filters resources, not classes. An exclusion from a pass does not prevent other passes or the writer from updating references needed by renamed classes.

<a id="class-filter-config"></a>

### ClassFilterConfig

[Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/TransformerConfig.kt)

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `excludeStrategy` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Event**"]` | String array | Any matching rule rejects a class, even if included. `[]` excludes none. |
| `includeStrategy` | `["**"]` | String array | A class must match at least one rule. `[]` selects none. |

<a id="dictionaries"></a>

## Naming dictionaries

- `Alphabet`: Lowercase a–z and uppercase A–Z.
- `Numbers`: Digits 0–9; add a prefix if the target also needs a legal Java source identifier.
- `ConfuseIL`: Uses `I`, `i`, `l` and `1`.
- `Confuse0O`: Uses `O`, `o` and `0`.
- `ConfuseS5`: Uses `S`, `s`, `5` and `$`.
- `Arabic`: Uses code points U+0600–U+06FF.
- `CustomIncrementable`: Uses fragments from `globalConfig.customIncrementalDictionary`.
- `CustomDictionary`: Reads the file at `globalConfig.customDictionary`.

<a id="optimization"></a>

## Optimization

<a id="dead-code-remove"></a>

### DeadCodeRemove

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.DeadCodeRemove.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/DeadCodeRemove.kt)

Removes selected local bytecode patterns that do no useful work.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `pop` | `true` | `true`, `false` | Removes eligible single-slot loads immediately followed by `POP`. |
| `pop2` | `true` | `true`, `false` | Removes eligible two-slot loads or pairs of one-slot loads immediately followed by `POP2`. |
| `fallthrough` | `true` | `true`, `false` | Removes a redundant `GOTO` to the next position. |

<a id="enum-optimize"></a>

### EnumOptimize

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.EnumOptimize.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/EnumOptimize.kt)

Removes the array clone from eligible enum `values()` methods. The returned array can be shared, so callers that modify it can change subsequent results.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |

<a id="kotlin-class-shrink"></a>

### KotlinClassShrink

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.KotlinClassShrink.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/KotlinClassShrink.kt)

Removes Kotlin metadata and changes some Kotlin runtime checks. Test Kotlin reflection, serialization and null handling before using it.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `metaData` | `true` | `true`, `false` | Removes Kotlin metadata and debug annotations; Kotlin reflection can stop working. |
| `intrinsics` | `true` | `true`, `false` | Enables the pass over Kotlin `Intrinsics` calls, including removal of selected null checks. |
| `intrinsicsRemoval` | `["checkExpressionValueIsNotNull", "checkNotNullExpressionValue", "checkReturnedValueIsNotNull", "checkFieldIsNotNull", "checkParameterIsNotNull", "checkNotNullParameter"]` | String array | Exact names of Kotlin `Intrinsics` methods eligible for removal, subject to supported signatures. |
| `replaceLDC` | `true` | `true`, `false` | Replaces eligible literal error messages at retained `Intrinsics` calls with `REMOVED BY GRUNT`. |

<a id="class-shrink"></a>

### ClassShrink

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.ClassShrink.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/ClassShrink.kt)

Reduces class metadata and removes redundant bytecode markers.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `innerClasses` | `true` | `true`, `false` | Clears inner/outer class metadata. This can affect introspection of nested classes. |
| `unusedLabels` | `true` | `true`, `false` | Remove unused labels |
| `nopRemove` | `true` | `true`, `false` | Remove redundant NOP instructions |
| `methodSignatures` | `true` | `true`, `false` | Removes generic method signature attributes; JVM call descriptors remain. |

<a id="source-debug-info-hide"></a>

### SourceDebugInfoHide

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.SourceDebugInfoHide.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/SourceDebugInfoHide.kt)

Removes or replaces source and line metadata. Stripping it makes stack traces less informative.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `sourceFiles` | `"Remove"` | `"Off"`, `"Remove"`, `"Replace"` | `Off` leaves source file/debug fields, `Remove` clears both, `Replace` picks values from `sourceNames`. |
| `lineNumbers` | `true` | `true`, `false` | Removes method line numbers regardless of `sourceFiles`. |
| `sourceNames` | `[""]` | String array | Replacement candidates. With `Replace` use a nonempty list; `[""]` produces empty values. |

<a id="string-equals-optimize"></a>

### StringEqualsOptimize

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.StringEqualsOptimize.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/StringEqualsOptimize.kt)

Replaces equality with hash comparisons. Hash collisions can turn unequal strings into a match, and nulls can throw instead of returning false. Leave this pass out unless those changes are acceptable.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `ignoreCase` | `true` | `true`, `false` | Also rewrites `equalsIgnoreCase` using uppercase-string hashes. False still transforms eligible `equals` calls. |

<a id="method-inliner"></a>

### MethodInliner

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.MethodInliner.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/MethodInliner.kt)

Inlines small methods at eligible calls within the same class. Method exclusions apply to both callers and targets.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `maxInstructions` | `10` | UI `1–128` · Δ `1` | Maximum real instructions in a callee, including return. ≤0 leaves no eligible body. |
| `maxInlinePerMethod` | `64` | UI `1–512` · Δ `1` | Maximum successful replacements per caller; ≤0 disables replacements. |
| `inlineStatic` | `true` | `true`, `false` | Inline static methods |
| `inlinePrivate` | `true` | `true`, `false` | Inline private instance methods |
| `inlineFinal` | `true` | `true`, `false` | Allows final instance methods and methods of final classes where the call is safe to inline. |
| `preserveNullCheck` | `true` | `true`, `false` | Keeps the receiver null check for inlined instance calls. False can change whether a null receiver throws. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | String array | Skips matching methods; see [method rules](#filters). |

<a id="controlflow"></a>

## Control flow and IR diagnostics

<a id="controlflow-flattening"></a>

### ControlflowFlattening

`net.spartanb312.grunteon.obfuscator.process.transformers.controlflow.ControlflowFlattening.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/ControlflowFlattening.kt)

Rebuilds eligible Flow IR regions around dispatcher switches. Entry frames group compatible blocks. If both Flow passes are enabled, place ControlflowFlattening before ControlflowJump.

For processor step pairs, the engine floors main steps at 1 and extra/chain steps at 0, and raises a maximum below its minimum. The UI maxima are editor limits. Keep counts small to limit method growth.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `verifyBytecode` | `true` | `true`, `false` | Checks exported JVM bytecode with ASM `BasicInterpreter`. Keep on while tuning. |
| `flowAnalyzer` | `"Hierarchy"` | `"Basic"`, `"Hierarchy"` | `Basic` uses basic JVM types; `Hierarchy` consults the class hierarchy for more precise frames. Supply dependencies for hierarchy analysis. |
| `includeMethodEntry` | `true` | `true`, `false` | Include method entry block in dispatcher flattening |
| `includeExceptionBlocks` | `true` | `true`, `false` | Include blocks protected by try/catch regions and exception handlers |
| `includeConstructors` | `false` | `true`, `false` | Include JVM constructors |
| `includeSyntheticBridgeMethods` | `true` | `true`, `false` | Include synthetic or bridge methods |
| `includeDefaultHelperMethods` | `true` | `true`, `false` | Include Kotlin/JVM default helper methods |
| `includeUninitializedFrames` | `false` | `true`, `false` | Allows candidate blocks with uninitialized values in entry frames. Leave false for conservative JVM verification. |
| `minFlattenedBlocks` | `2` | 32-bit integer | Minimum eligible Flow blocks in a region; effective floor is 2. |
| `maxFlattenedBlocks` | `0` | 32-bit integer | Maximum selected Flow blocks; ≤0 leaves this limit off. |
| `maxDispatcherIslands` | `0` | 32-bit integer | Maximum groups of compatible entry frames in the region; ≤0 is unlimited. |
| `fakeCasesPerDispatcher` | `1` | 32-bit integer | Number of bogus switch cases per dispatcher group; negatives act like 0. |
| `junkCases` | `true` | `true`, `false` | Allow dispatcher fake cases to terminate through generated JunkCode |
| `junkCaseChance` | `"0.35"` | `0.0–1.0` · UI Δ `0.01` | Chance that one fake dispatcher case becomes a terminal JunkCode case. |
| `sharedFakeCaseTerminatorChance` | `"0.65"` | `0.0–1.0` · UI Δ `0.01` | Chance to reuse a Junk/Throw terminal with a compatible entry frame for a fake case. |
| `maxJunkPreludeCalls` | `2` | UI `0–8` · Δ `1` | Maximum junk calls before a terminal. Negative values act like 0. |
| `assignableJunkReturns` | `true` | `true`, `false` | Use public static methods as junk return values when hierarchy proves assignability |
| `naturalReferenceValues` | `true` | `true`, `false` | Use natural reference return values such as strings, wrappers, and empty arrays |
| `expandedJunkCalls` | `false` | `true`, `false` | Allow library classes to be scanned for junk call candidates |
| `minStateOpsPerCase` | `2` | 32-bit integer | Minimum inline state-key operations; effective floor is 1. |
| `maxStateOpsPerCase` | `5` | 32-bit integer | Maximum inline state-key operations; raised to the effective minimum if lower. |
| `stateKeyMode` | `"Mixed"` | `"Inline"`, `"Processor"`, `"Mixed"` | `Inline` computes keys at the site; `Processor` uses generated helpers; `Mixed` chooses per update using the chance below. |
| `stateKeyProcessorChance` | `"0.5"` | `0.0–1.0` · UI Δ `0.01` | Chance that one state key update uses a generated processor in Mixed mode. |
| `keyProcessorComplexity` | `"Light"` | `"Light"`, `"Balanced"`, `"Heavy"` | `Light` keeps arithmetic simple and disables constant chains. `Balanced` and `Heavy` allow progressively more complex expressions. |
| `keyProcessorMinMainSteps` | `1` | UI `1–16` · Δ `1` | Minimum main salt-mixing steps emitted inside generated state key processor actions |
| `keyProcessorMaxMainSteps` | `3` | UI `1–16` · Δ `1` | Maximum main salt-mixing steps emitted inside generated state key processor actions |
| `keyProcessorMinExtraSteps` | `0` | UI `0–16` · Δ `1` | Minimum optional extra expression steps emitted inside generated state key processor actions |
| `keyProcessorMaxExtraSteps` | `1` | UI `0–16` · Δ `1` | Maximum optional extra expression steps emitted inside generated state key processor actions |
| `keyProcessorMinChainSteps` | `0` | UI `0–16` · Δ `1` | Minimum constant-chain steps used by generated state key processor actions |
| `keyProcessorMaxChainSteps` | `0` | UI `0–16` · Δ `1` | Maximum constant-chain steps used by generated state key processor actions |
| `keyProcessorNativeCandidate` | `false` | `true`, `false` | Mark generated state key processor methods as native codegen candidates |
| `keyProcessorNativeCandidateRatio` | `"0.1"` | `0.0–1.0` · UI Δ `0.01` | Ratio of generated state key processor methods marked as native candidates when key processor native candidate is enabled |
| `shuffleRegionBlocks` | `false` | `true`, `false` | Shuffle physical layout order of Flow blocks selected into the flattened region |
| `dispatcherTrailingRealBlock` | `false` | `true`, `false` | Places an unrelated real block physically after a dispatcher switch without adding a switch edge to it. |
| `dispatcherTrailingRealBlockChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | Chance that one dispatcher switch is followed by an unrelated real block. |
| `maxExecutableInstructions` | `0` | 32-bit integer | Pre-import cap on executable instructions per method; ≤0 disables the cap. |
| `maxFlowBlocks` | `0` | 32-bit integer | Cap on imported Flow blocks per method; ≤0 disables the cap. |
| `workerBatchSize` | `16` | 32-bit integer | Classes per parallel work batch; the engine uses at least 1. |
| `logSkips` | `true` | `true`, `false` | Reports planning and budget skips in the debug log. |
| `ignoreFailures` | `false` | `true`, `false` | Continues after a failed method and leaves that method unchanged; false surfaces the failure. |

<a id="controlflow-flattening-ssa"></a>

### ControlflowFlatteningSSA

`net.spartanb312.grunteon.obfuscator.process.transformers.controlflow.exp.ControlflowFlatteningSSA.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/exp/ControlflowFlatteningSSA.kt)

Experimental SSA-based control flow reconstruction. Test it on a narrow class filter before applying it widely.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `verifyExportedMethod` | `true` | `true`, `false` | Checks exported JVM bytecode with ASM `BasicInterpreter`. Keep on while tuning. |
| `skipExceptionRegions` | `false` | `true`, `false` | Skip exception protected/handler regions |
| `skipConstructors` | `true` | `true`, `false` | Skip instance constructors because JVM uninitializedThis cannot be dispatched safely |
| `skipSyntheticBridgeMethods` | `true` | `true`, `false` | Skip synthetic and bridge methods |
| `skipDefaultMethods` | `true` | `true`, `false` | Skip methods whose names end with $default |
| `skipUninitializedObjectFlow` | `true` | `true`, `false` | Skip methods where uninitialized NEW objects cross control flow |
| `maxInstructions` | `1000` | 32-bit integer | Executable instruction cap per method; ≤0 disables it. |
| `maxBasicBlocks` | `0` | 32-bit integer | Pre-import estimated basic-block cap per method; ≤0 disables it. |
| `maxLocals` | `64` | 32-bit integer | JVM local slot cap per method; ≤0 disables it. |
| `minRegionBlocks` | `2` | 32-bit integer | Minimum basic blocks per flattened region; effective floor is 1. |
| `maxRegionBlocks` | `8` | 32-bit integer | Maximum basic blocks per region; raised to the effective minimum if lower. |
| `maxEstimatedDispatcherArgs` | `64` | 32-bit integer | Estimated dispatcher argument budget per region; ≤0 disables it. |
| `parallelBatchSize` | `16` | 32-bit integer | Classes per parallel work batch; the engine uses at least 1. |
| `logBudgetSkips` | `true` | `true`, `false` | Log methods skipped by the control-flow flattening budget |
| `ignoreFailures` | `false` | `true`, `false` | Continues after a failed method and leaves that method unchanged; false surfaces the failure. |

<a id="controlflow-jump"></a>

### ControlflowJump

`net.spartanb312.grunteon.obfuscator.process.transformers.controlflow.ControlflowJump.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/ControlflowJump.kt)

Wraps real Flow IR edges in opaque predicates and can add throw/catch bridges. Fake paths are guarded; eligible edges need compatible verifier frames. The target pass uses its own classFilter; copy any global/Mixin rules you need to exclude into this filter.

Processor step pairs follow the same floors and maximum correction as in [ControlflowFlattening](#controlflow-flattening).

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `chance` | `"0.25"` | `0.0–1.0` · UI Δ `0.01` | Chance to wrap an eligible Flow edge with an opaque junk branch. |
| `mangledIfChance` | `"0.25"` | `0.0–1.0` · UI Δ `0.01` | Chance to expand an eligible IF jump into opaque true gates with fake junk branches. |
| `maxBranchesPerMethod` | `4` | UI `1–32` · Δ `1` | Maximum ordinary junk branches per method; effective floor is 1. Use `chance: "0"` to turn ordinary insertion off. |
| `maxMangledIfsPerMethod` | `4` | UI `0–32` · Δ `1` | Cap on expanded IF instructions per method; ≤0 disables expansion. |
| `mangledFakeLoopChance` | `"0.35"` | `0.0–1.0` · UI Δ `0.01` | Chance that a mangled IF fake branch loops back to its gate instead of returning through JunkCode. |
| `sharedJunkExitChance` | `"0.65"` | `0.0–1.0` · UI Δ `0.01` | Chance that a fake junk branch emits a junk prelude and jumps to a shared terminal junk exit instead of owning its own terminator. |
| `junkTerminalThrowChance` | `"0.2"` | `0.0–1.0` · UI Δ `0.01` | Chance that a terminal junk exit throws null instead of returning a junk value. |
| `dispatcherLandingJunkChance` | `"0.0"` | `0.0–1.0` · UI Δ `0.01` | Chance to put a fake landing block next to a CFF switch via an opaque false edge; the real path still takes the true edge. |
| `maxDispatcherLandingJunkBlocksPerMethod` | `4` | UI `0–32` · Δ `1` | Cap on landing blocks; ≤0 disables them. Also bounded by the effective `maxBranchesPerMethod`. |
| `exceptionBridgeChance` | `"0.0"` | `0.0–1.0` · UI Δ `0.01` | Chance to reroute an eligible real Flow edge through a throw/catch bridge. Range: 0.0..1.0 |
| `maxExceptionBridgesPerMethod` | `4` | UI `0–32` · Δ `1` | Cap on throw/catch bridges per method; ≤0 disables them. |
| `predicateProcessorMinMainSteps` | `1` | UI `1–8` · Δ `1` | Minimum main arithmetic steps in generated opaque predicate processor actions |
| `predicateProcessorMaxMainSteps` | `2` | UI `1–8` · Δ `1` | Maximum main arithmetic steps in generated opaque predicate processor actions |
| `predicateProcessorMinExtraSteps` | `0` | UI `0–8` · Δ `1` | Minimum extra arithmetic steps in generated opaque predicate processor actions |
| `predicateProcessorMaxExtraSteps` | `1` | UI `0–8` · Δ `1` | Maximum extra arithmetic steps in generated opaque predicate processor actions |
| `predicateProcessorMinChainSteps` | `1` | UI `0–8` · Δ `1` | Minimum steps used to build encoded opaque predicate constants |
| `predicateProcessorMaxChainSteps` | `2` | UI `0–8` · Δ `1` | Maximum steps used to build encoded opaque predicate constants |
| `predicateRandomBoundChance` | `"0.15"` | `0.0–1.0` · UI Δ `0.01` | Chance that an opaque predicate gate uses ThreadLocalRandom.nextInt(bound) with lightweight processor actions. |
| `randomBoundPredicateMinMainSteps` | `1` | UI `1–8` · Δ `1` | Minimum main arithmetic steps in random-bound predicate processor actions |
| `randomBoundPredicateMaxMainSteps` | `1` | UI `1–8` · Δ `1` | Maximum main arithmetic steps in random-bound predicate processor actions |
| `randomBoundPredicateMinExtraSteps` | `0` | UI `0–8` · Δ `1` | Minimum extra arithmetic steps in random-bound predicate processor actions |
| `randomBoundPredicateMaxExtraSteps` | `0` | UI `0–8` · Δ `1` | Maximum extra arithmetic steps in random-bound predicate processor actions |
| `randomBoundPredicateMinChainSteps` | `1` | UI `0–8` · Δ `1` | Minimum constant-chain steps in random-bound predicate processor actions |
| `randomBoundPredicateMaxChainSteps` | `1` | UI `0–8` · Δ `1` | Maximum constant-chain steps in random-bound predicate processor actions |
| `predicateProcessorNativeCandidate` | `false` | `true`, `false` | Mark generated opaque predicate processor methods as native codegen candidates |
| `predicateProcessorNativeCandidateRatio` | `"0.1"` | `0.0–1.0` · UI Δ `0.01` | Ratio of generated opaque predicate processor methods marked as native candidates when predicate native candidate is enabled |
| `maxPreludeCalls` | `2` | UI `0–8` · Δ `1` | Maximum junk calls before a terminal. Negative values act like 0. |
| `assignableJunkReturns` | `true` | `true`, `false` | Use public static methods as junk return values when hierarchy proves assignability |
| `naturalReferenceValues` | `true` | `true`, `false` | Use natural reference return values such as strings, wrappers, and empty arrays |
| `expandedJunkCalls` | `false` | `true`, `false` | Allow library classes to be scanned for junk call candidates |
| `verifyBytecode` | `true` | `true`, `false` | Checks exported JVM bytecode with ASM `BasicInterpreter`. Keep on while tuning. |
| `flowAnalyzer` | `"Hierarchy"` | `"Basic"`, `"Hierarchy"` | `Basic` uses basic JVM types; `Hierarchy` consults the class hierarchy for more precise frames. Supply dependencies for hierarchy analysis. |
| `ignoreFailures` | `false` | `true`, `false` | Continues after a failed method and leaves that method unchanged; false surfaces the failure. |
| `workerBatchSize` | `16` | 32-bit integer | Classes per parallel work batch; the engine uses at least 1. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | String array | Skips matching methods; see [method rules](#filters). |

<a id="flow-ir-round-trip"></a>

### FlowIRRoundTrip

`net.spartanb312.grunteon.obfuscator.process.transformers.controlflow.roundtrip.FlowIRRoundTrip.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/roundtrip/FlowIRRoundTrip.kt)

Diagnostic pass that imports methods into Flow IR and exports them back to JVM bytecode; useful for isolating import/export issues.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `verifyExportedMethod` | `true` | `true`, `false` | Checks exported JVM bytecode with ASM `BasicInterpreter`. Keep on while tuning. |
| `flowAnalyzer` | `"Hierarchy"` | `"Basic"`, `"Hierarchy"` | `Basic` uses basic JVM types; `Hierarchy` consults the class hierarchy for more precise frames. Supply dependencies for hierarchy analysis. |
| `ignoreFailures` | `false` | `true`, `false` | Continues after a failed method and leaves that method unchanged; false surfaces the failure. |

<a id="ssa-round-trip"></a>

### SSARoundTrip

`net.spartanb312.grunteon.obfuscator.process.transformers.controlflow.roundtrip.SSARoundTrip.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/roundtrip/SSARoundTrip.kt)

Diagnostic pass that imports methods into SSA IR and exports them back to JVM bytecode.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `verifyExportedMethod` | `true` | `true`, `false` | Checks exported JVM bytecode with ASM `BasicInterpreter`. Keep on while tuning. |
| `ignoreFailures` | `false` | `true`, `false` | Continues after a failed method and leaves that method unchanged; false surfaces the failure. |

<a id="encryption"></a>

## Constants and arithmetic

<a id="arithmetic-substitute"></a>

### ArithmeticSubstitute

`net.spartanb312.grunteon.obfuscator.process.transformers.encrypt.ArithmeticSubstitute.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/encrypt/ArithmeticSubstitute.kt)

Replaces selected JVM arithmetic instructions with equivalent expressions. The source marks this pass deprecated because the patterns are easy to reverse.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `chance` | `"0.3"` | `0.0–1.0` · UI Δ `0.01` | Base probability per eligible operation, before dynamic scaling. |
| `maxInstructions` | `16384` | 32-bit integer | Skips methods at or above this instruction-node count and stops new substitutions when the current count reaches it. Use a positive value. |
| `dynamicStrength` | `true` | `true`, `false` | Scales probability by `(maxInstructions - currentSize) / maxInstructions`, limited to 0–1. Larger methods receive fewer changes. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | String array | Skips matching methods; see [method rules](#filters). |

<a id="number-basic-encrypt"></a>

### NumberBasicEncrypt

`net.spartanb312.grunteon.obfuscator.process.transformers.encrypt.number.NumberBasicEncrypt.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/encrypt/number/NumberBasicEncrypt.kt)

Replaces numeric literals with expressions that reconstruct the value.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `integer` | `true` | `true`, `false` | Transforms eligible `int` constants. |
| `integerChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | Integer encrypt rate. |
| `long` | `true` | `true`, `false` | Transforms eligible `long` constants. |
| `longChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | Long encrypt rate. |
| `float` | `true` | `true`, `false` | Transforms eligible `float` constants. |
| `floatChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | Float encrypt rate. |
| `double` | `true` | `true`, `false` | Transforms eligible `double` constants. |
| `doubleChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | Double encrypt rate. |
| `maxInstructions` | `16384` | 32-bit integer | Skips methods at or above this instruction-node count (including pseudo-instructions). Use a positive limit; ≤0 skips all. |
| `dynamicStrength` | `true` | `true`, `false` | Scales probability by `(maxInstructions - currentSize) / maxInstructions`, limited to 0–1. Larger methods receive fewer changes. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | String array | Skips matching methods; see [method rules](#filters). |

<a id="string-arrayed-encrypt"></a>

### StringArrayedEncrypt (StringBasicEncrypt)

`net.spartanb312.grunteon.obfuscator.process.transformers.encrypt.string.StringArrayedEncrypt.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/encrypt/string/StringArrayedEncrypt.kt)

Stores encrypted literals in a class-level array and generates JVM code to reconstruct them. The registry display name is StringBasicEncrypt; use the exact config type above in JSON.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `carray` | `true` | `true`, `false` | Builds ciphertext from a character array instead of loading a ciphertext string constant. |
| `invokeDynamics` | `true` | `true`, `false` | Also rewrites supported `invokedynamic` string concatenation sites. |
| `nativeCandidate` | `false` | `true`, `false` | Marks the generated JVM helpers for later [native compilation](#native-pipeline). It does not enable native compilation on its own. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | String array | Skips matching methods; see [method rules](#filters). |

<a id="miscellaneous"></a>

## Fields, parameters, and extra classes

<a id="declared-fields-extract"></a>

### DeclaredFieldsExtract

`net.spartanb312.grunteon.obfuscator.process.transformers.miscellaneous.DeclaredFieldsExtract.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/miscellaneous/DeclaredFieldsExtract.kt)

Moves eligible static `ConstantValue` initializers into `<clinit>` and clears the constant attribute. Interfaces and annotation types are skipped. The class filter is the only setting.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |

<a id="parameter-obfuscate"></a>

### ParameterObfuscate

`net.spartanb312.grunteon.obfuscator.process.transformers.miscellaneous.ParameterObfuscate.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/miscellaneous/ParameterObfuscate.kt)

Rewrites eligible method descriptors and their call sites to mask parameter types. Test linkage to callers outside the input before widening the scope.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `onlyPrivateMethod` | `true` | `true`, `false` | True limits candidates to private methods. False also considers non-private static methods. |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |

<a id="trash-class-generator"></a>

### TrashClassGenerator

`net.spartanb312.grunteon.obfuscator.process.transformers.miscellaneous.TrashClassGenerator.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/miscellaneous/TrashClassGenerator.kt)

Generates extra classes. The settings below describe the built-in genesis provider; an external provider can interpret options differently. Put it after optimization and before the later obfuscation passes.

For the min/max pairs, the engine floors field counts at 0 and method/step counts at 1, and raises a maximum below the minimum.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `provider` | `"genesis"` | String | Registered provider ID, or `genesis`. Unknown IDs fall back to genesis with a warning. |
| `providerOptions` | `[]` | String array | Provider-specific list of `key=value` strings; unused by the built-in provider. |
| `classCount` | `32` | UI `0–4096` · Δ `1` | Number of extra classes. The built-in provider clamps it to 0–4096. |
| `packages` | `["net/spartanb312/grunteon/trash"]` | String array | Destination package pool in dot or slash notation. An empty effective pool falls back to the default package path. |
| `mirrorInputPackages` | `false` | `true`, `false` | Also uses nonempty packages found in the input classes. |
| `classPrefix` | `"Trash"` | String | Prefix of generated class names, sanitized by the built-in provider. |
| `memberPrefix` | `"t"` | String | Prefix of generated field and method names, sanitized by the built-in provider. |
| `dictionary` | `"Alphabet"` | [Dictionary](#dictionaries) | Name source; see [dictionaries](#dictionaries). |
| `classVersion` | `0` | UI `0–65` · Δ `1` | Class-file major version, e.g. 52 for Java 8. A positive value is used as-is; ≤0 picks the lowest input version (at least 49), or 52 if none is found. |
| `minFields` | `1` | UI `0–64` · Δ `1` | Minimum static fields generated per class |
| `maxFields` | `4` | UI `0–64` · Δ `1` | Maximum static fields generated per class |
| `minMethods` | `2` | UI `1–128` · Δ `1` | Minimum methods generated per class |
| `maxMethods` | `6` | UI `1–128` · Δ `1` | Maximum methods generated per class |
| `minMethodSteps` | `2` | UI `1–64` · Δ `1` | Minimum arithmetic operations in generated int methods |
| `maxMethodSteps` | `8` | UI `1–64` · Δ `1` | Maximum arithmetic operations in generated int methods |
| `stringMethodChance` | `"0.25"` | `0.0–1.0` · UI Δ `0.01` | Chance that a generated method returns a String instead of int/Object |
| `generatedMarkers` | `true` | `true`, `false` | Attaches generated-class/member markers, which PostProcess can clean up. |

<a id="antidebug"></a>

## Runtime material and analysis decoys

<a id="anti-llm"></a>

### AntiLLM

`net.spartanb312.grunteon.obfuscator.process.transformers.antidebug.AntiLLM.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/antidebug/AntiLLM.kt)

Adds decoy text to class metadata, annotations and optional resources for automated analysis tools. Run before ControlflowFlattening/ControlflowJump if their junk code should see the payloads. The class filter does not limit generated resources or carrier classes.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `userPhrases` | `[]` | String array | Adds custom phrases after trimming, dropping blanks and removing duplicates. |
| `defaultPhrases` | `true` | `true`, `false` | Adds built-in phrases. If off and there are no user phrases, the payload pool is empty. |
| `poolSize` | `128` | UI `0–4096` · Δ `1` | Requested size of the shared payload pool; ≤0 makes it empty. |
| `maxStringLength` | `384` | UI `64–2048` · Δ `1` | Character limit per generated payload. The engine clamps it to 64–2048. |
| `feedJunkCode` | `true` | `true`, `false` | Publishes the pool for later JunkCode generation, where payloads can be embedded as literal strings. |
| `sourceDebug` | `true` | `true`, `false` | Append SourceDebugExtension LLM bait blocks to classes |
| `sourceDebugSize` | `1536` | UI `0–8192` · Δ `1` | Maximum added decoy characters per class; ≤0 skips adding source debug text. |
| `classAnnotations` | `true` | `true`, `false` | Attach invisible AntiLLM annotations to classes |
| `memberAnnotations` | `true` | `true`, `false` | Attach invisible AntiLLM annotations to methods and fields |
| `maxAnnotatedMembersPerClass` | `6` | UI `0–64` · Δ `1` | Maximum annotated methods and maximum annotated fields, counted separately per class. ≤0 annotates neither. |
| `fakeResources` | `true` | `true`, `false` | Generate fake markdown analysis resources |
| `resourceCount` | `4` | UI `0–128` · Δ `1` | Number of fake resources when enabled and the pool is nonempty; ≤0 writes none. |
| `resourceSize` | `4096` | UI `256–65535` · Δ `1` | Character limit per fake resource; the engine uses at least 256. |
| `carrierClasses` | `true` | `true`, `false` | Generate harmless public static carrier methods for JunkCode String arguments |
| `carrierClassCount` | `2` | UI `0–64` · Δ `1` | Requested number of carrier classes when enabled; ≤0 creates none. |
| `carrierPackage` | `"net/spartanb312/grunteon/internal/llm"` | String | Package of the carrier classes, with dots or slashes; empty uses the default package path shown. |

<a id="runtime-material"></a>

### RuntimeMaterial

`net.spartanb312.grunteon.obfuscator.process.transformers.antidebug.RuntimeMaterial.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/antidebug/RuntimeMaterial.kt)

Injects runtime-derived values that can be perturbed by debugger or agent signals. Place after redirection and before ReferenceObfuscate if using their integration. Test under the normal JVM flags and agents used by your application.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `classChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | Chance that an included class receives runtime material |
| `clinit` | `true` | `true`, `false` | Inject a class-level perturbation into <clinit> |
| `constructors` | `true` | `true`, `false` | Inject instance-path perturbations into constructors |
| `constructorLimit` | `8` | UI `0–64` · Δ `1` | Maximum patched constructors per class when enabled; ≤0 patches none. |
| `detectSources` | `{}` | JSON object | Which process inputs are checked; see [sources](#runtime-material-detect-sources). |
| `detectTokens` | `{}` | JSON object | Which substrings signal detection; see [tokens](#runtime-material-detect-tokens). |
| `draftMaterialMetadata` | `true` | `true`, `false` | Emits temporary metadata so a later ReferenceObfuscate can use material in its key logic. |
| `nativeCandidate` | `false` | `true`, `false` | Marks the generated guard for native validation and compilation. |

<a id="runtime-material-detect-sources"></a>

#### RuntimeMaterial · detectSources

[Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/antidebug/RuntimeMaterial.kt)

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `inputArguments` | `true` | `true`, `false` | Read JVM RuntimeMXBean input arguments as detection source |
| `javaToolOptionsEnv` | `true` | `true`, `false` | Read JAVA_TOOL_OPTIONS as detection source |
| `jdkJavaOptionsEnv` | `true` | `true`, `false` | Read JDK_JAVA_OPTIONS as detection source |
| `javaOptionsEnv` | `true` | `true`, `false` | Read _JAVA_OPTIONS as detection source |
| `jmxRemoteProperty` | `false` | `true`, `false` | Adds the property name `com.sun.management.jmxremote` to the checked text when set. Enable the JMX token too if you want that property to signal detection. |

<a id="runtime-material-detect-tokens"></a>

#### RuntimeMaterial · detectTokens

[Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/antidebug/RuntimeMaterial.kt)

Matching uses case-insensitive substring checks against the selected sources.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `jdwp` | `true` | `true`, `false` | Detect JDWP tokens |
| `xdebug` | `true` | `true`, `false` | Detect legacy -Xdebug tokens |
| `xrunjdwp` | `true` | `true`, `false` | Detect legacy -Xrunjdwp tokens |
| `noVerify` | `true` | `true`, `false` | Detect -noverify and equivalent bytecode verification-disable tokens |
| `dtSocket` | `true` | `true`, `false` | Detects `transport=dt_socket`. |
| `dtShmem` | `true` | `true`, `false` | Detects `transport=dt_shmem`. |
| `genericAgentlib` | `false` | `true`, `false` | Detect generic -agentlib tokens. Disabled by default to avoid profiler/APM false positives |
| `genericAgentpath` | `false` | `true`, `false` | Detect generic -agentpath tokens. Disabled by default to avoid profiler/APM false positives |
| `javaAgent` | `false` | `true`, `false` | Detect generic -javaagent tokens. Disabled by default to avoid instrumentation false positives |
| `jmxRemote` | `false` | `true`, `false` | Detect JMX remote tokens. Disabled by default because it is not always debugger evidence |
| `extra` | `[]` | String array | Additional literal substrings; trimmed, lowercased and deduplicated. Blank entries are ignored. |

<a id="redirect"></a>

## Call and field redirection

<a id="invoke-dispatcher"></a>

### InvokeDispatcher

`net.spartanb312.grunteon.obfuscator.process.transformers.redirect.InvokeDispatcher.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/redirect/InvokeDispatcher.kt)

Routes eligible calls through generated dispatchers. Run before InvokeProxy and FieldAccessProxy when combined.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `chance` | `"0.3"` | `0.0–1.0` · UI Δ `0.01` | Probability per eligible invocation. |
| `maxParams` | `10` | 32-bit integer | Maximum dispatcher argument count for a call shape, including the receiver when present. Use a nonnegative integer; 0 permits only zero-argument shapes. |
| `maxHandles` | `10` | 32-bit integer | Maximum candidate calls in each return-type group per class. A dispatcher requires at least two calls; values below 2 produce none. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | String array | Skips matching methods; see [method rules](#filters). |

<a id="invoke-proxy"></a>

### InvokeProxy

`net.spartanb312.grunteon.obfuscator.process.transformers.redirect.InvokeProxy.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/redirect/InvokeProxy.kt)

Replaces eligible direct method calls with generated proxy calls.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `chance` | `"0.3"` | `0.0–1.0` · UI Δ `0.01` | Probability per eligible invocation. |
| `outer` | `true` | `true`, `false` | Allows an external proxy class when both target class and method are public; otherwise uses a proxy in the caller. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | String array | Skips matching methods; see [method rules](#filters). |

<a id="field-access-proxy"></a>

### FieldAccessProxy

`net.spartanb312.grunteon.obfuscator.process.transformers.redirect.FieldAccessProxy.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/redirect/FieldAccessProxy.kt)

Replaces eligible field reads and writes with accessor methods.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `chance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | Probability per eligible field access. |
| `getStatic` | `true` | `true`, `false` | Replace GETSTATIC to static getter |
| `putStatic` | `true` | `true`, `false` | Replace PUTSTATIC to static setter |
| `getField` | `true` | `true`, `false` | Replace GETFIELD to getter |
| `putField` | `true` | `true`, `false` | Replace PUTFIELD to setter |
| `outer` | `true` | `true`, `false` | Allows an external proxy class when both target class and field are public; otherwise uses a proxy in the caller. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | String array | Skips matching methods; see [method rules](#filters). |

<a id="renaming"></a>

## Renaming

<a id="class-renamer"></a>

### ClassRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.ClassRenamer.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/ClassRenamer.kt)

Generates class mappings. Run PostProcess after renaming to update supported entry-point resources; use class exclusions for entry points supplied by other systems.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `dictionary` | `"Alphabet"` | [Dictionary](#dictionaries) | Name source; see [dictionaries](#dictionaries). |
| `parent` | `"net/spartanb312/obf/"` | String | Literal JVM package prefix, e.g. `com/acme/`. Include the trailing slash; empty places names in the default package. |
| `prefix` | `""` | String | Literal prefix prepended to the generated name; empty adds nothing. |
| `reversed` | `false` | `true`, `false` | Inserts U+202E before the generated simple name to affect visual direction. |
| `shuffled` | `false` | `true`, `false` | Shuffled mappings for classes |
| `corruptedName` | `false` | `true`, `false` | Inserts U+0000 into selected names. It can make JAR entries unusable for ordinary loaders or tools. |
| `corruptedExclusion` | `[]` | String array | Class patterns exempt from the U+0000 prefix; those classes can still be renamed. |
| `corruptExPredicate` | `[]` | Derived; omit | Derived matcher. Omit it in hand-written JSON: a saved `[]` overrides the matcher built from `corruptedExclusion`, and writing a nonempty derived matcher can fail. Edit `corruptedExclusion` directly in JSON if needed. |

<a id="field-renamer"></a>

### FieldRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.FieldRenamer.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/FieldRenamer.kt)

Renames fields with hierarchy-aware collision checks. Record component fields and exclusions can retain a whole inherited field group to preserve linkage.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `dictionary` | `"Alphabet"` | [Dictionary](#dictionaries) | Name source; see [dictionaries](#dictionaries). |
| `prefix` | `""` | String | Literal prefix prepended to the generated name; empty adds nothing. |
| `reversed` | `false` | `true`, `false` | Appends U+200E to the generated field name. |
| `shuffled` | `true` | `true`, `false` | Serialized but currently unused; fields are assigned in the implementation's sorted class order. |
| `heavyOverloads` | `true` | `true`, `false` | Allows different field descriptors to share a generated name if safe. |
| `aggressiveShadowNames` | `true` | `true`, `false` | Uses less conservative descendant-name checks where private fields permit it; inherited collision checks still apply. |
| `excludedNames` | `["INSTANCE", "Companion"]` | String array | Keeps these exact field names regardless of their owner. |
| `fieldExclusions` | `[]` | String array | Keeps declared fields by exact `pkg/Owner.field` or a prefix ending in `**`, e.g. `pkg/Owner.**`. No regex. |
| `malPrefix` | `""` | String | Derived prefix copied from `prefix` unless explicitly present in JSON. Omit it when editing `prefix` by hand so the saved value does not override the change. |

<a id="method-renamer"></a>

### MethodRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.MethodRenamer.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/MethodRenamer.kt)

Renames methods across compatible override groups. Exclude externally called APIs and test frameworks that discover members by name.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `dictionary` | `"Alphabet"` | [Dictionary](#dictionaries) | Name source; see [dictionaries](#dictionaries). |
| `enums` | `true` | `true`, `false` | Allows enum methods; special methods such as `values` and `valueOf` remain protected. |
| `interfaces` | `true` | `true`, `false` | Allows interface method renaming where the hierarchy permits it. |
| `heavyOverloads` | `true` | `true`, `false` | Reuses generated method names across compatible distinct signatures. |
| `aggressiveShadowNames` | `true` | `true`, `false` | Permits more reuse in related classes; false checks descendant names more conservatively. |
| `solveBridge` | `true` | `true`, `false` | Tries to keep bridge methods and their override groups consistent when assigning names. |

<a id="local-var-renamer"></a>

### LocalVarRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.LocalVarRenamer.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/LocalVarRenamer.kt)

Renames local debug names without changing slot numbers. It can also remove the metadata outright.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `dictionary` | `"Alphabet"` | [Dictionary](#dictionaries) | Name source; see [dictionaries](#dictionaries). |
| `prefix` | `"\u202E"` | String | Local name prefix; the default is U+202E, written as a JSON escape. |
| `deleteASMInfo` | `false` | `true`, `false` | Clears local variable and method parameter metadata instead of renaming locals. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | String array | Skips matching methods; see [method rules](#filters). |

<a id="mixin-class-renamer"></a>

### MixinClassRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.MixinClassRenamer.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/MixinClassRenamer.kt)

Selects classes inside `globalConfig.mixinExclusions` that also pass the global and local class filters, and updates the configured Mixin JSON resources.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `dictionary` | `"Alphabet"` | [Dictionary](#dictionaries) | Name source; see [dictionaries](#dictionaries). |
| `targetPackage` | `"net/spartanb312/obf/mixins/"` | String | Destination JVM package. Dot or slash notation is normalized and the trailing slash is added if needed. |
| `prefix` | `""` | String | Literal prefix prepended to the generated name; empty adds nothing. |
| `mixinFiles` | `["mixins.example.json"]` | String array | Exact JAR entry paths of Mixin config JSON files to update. |
| `refmapFiles` | `["mixins.example.refmap.json"]` | String array | Exact JAR entry paths of Mixin refmap JSON files to update. |
| `shuffled` | `false` | `true`, `false` | Shuffled mappings for mixin classes |

<a id="mixin-field-renamer"></a>

### MixinFieldRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.MixinFieldRenamer.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/MixinFieldRenamer.kt)

Renames eligible fields in the same Mixin class scope as MixinClassRenamer. Test the mixin loader and target bindings after enabling.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `dictionary` | `"Alphabet"` | [Dictionary](#dictionaries) | Name source; see [dictionaries](#dictionaries). |
| `prefix` | `""` | String | Literal prefix prepended to the generated name; empty adds nothing. |
| `shuffled` | `true` | `true`, `false` | Shuffled mappings for mixin fields |
| `exclusion` | `["net/spartanb312/Example1", "net/spartanb312/Example2.field"]` | String array | Prefix match on owner or `owner.field`, optionally ending the rule with `**`. An empty rule matches everything. |
| `excludedNames` | `["INSTANCE", "Companion"]` | String array | Keeps these exact field names regardless of their owner. |
| `excludedAnnotations` | `["Lorg/spongepowered/asm/mixin/Shadow;", "Lorg/spongepowered/asm/mixin/Dynamic;"]` | String array | Keeps fields with any listed JVM annotation descriptor, e.g. `Lorg/spongepowered/asm/mixin/Shadow;`. |

<a id="other"></a>

## Reflection, references, and class metadata

<a id="reflection-support"></a>

### ReflectionSupport

`net.spartanb312.grunteon.obfuscator.process.transformers.other.ReflectionSupport.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/ReflectionSupport.kt)

Detects supported reflection literals so string obfuscators can keep them readable and mapping application can update unambiguous names. Place it before optimization, control flow, encryption and renaming. Exclude externally supplied or dynamically assembled names separately.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `classLiterals` | `true` | `true`, `false` | Detects literal class names passed to `Class.forName` or `loadClass`. |
| `memberLiterals` | `true` | `true`, `false` | Detects literal member names at supported `Class.getMethod`, `getField` and declared-member calls. |
| `methodHandleLiterals` | `true` | `true`, `false` | Detects names at supported `MethodHandles.Lookup` calls, such as `findVirtual` or `findGetter`. |
| `unknownOwnerFallback` | `true` | `true`, `false` | If the owner is unresolved, retains a literal when a matching member exists in the input pool. Remapping still needs an unambiguous result. |

<a id="fake-synthetic-bridge"></a>

### FakeSyntheticBridge

`net.spartanb312.grunteon.obfuscator.process.transformers.other.FakeSyntheticBridge.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/FakeSyntheticBridge.kt)

Adds synthetic and bridge access flags to eligible methods. It runs after MethodRenamer and before ReferenceObfuscate when those passes are present. Some reflection frameworks ignore synthetic methods.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |

<a id="reference-obfuscate"></a>

### ReferenceObfuscate

`net.spartanb312.grunteon.obfuscator.process.transformers.other.ReferenceObfuscate.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/ReferenceObfuscate.kt)

Hides eligible invocation targets behind `invokedynamic` and generated bootstrap methods. Put RuntimeMaterial before it when using draft material metadata.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `chance` | `"0.3"` | `0.0–1.0` · UI Δ `0.01` | Probability per eligible invocation. |
| `metadataClass` | `"net/spartanb312/grunteon/internal/Metadata"` | String | JVM internal name of the generated runtime annotation carrying target metadata. Use a valid slash-separated name. |
| `reobfBSM` | `true` | `true`, `false` | Obfuscates generated bootstraps and helpers again. Ignored while `nativePipeline.enabled` is true. |
| `massiveString` | `true` | `true`, `false` | Uses an unusually long helper name. Ignored while `nativePipeline.enabled` is true. |
| `generatedHelperNativeCandidate` | `false` | `true`, `false` | Marks generated bootstraps as native candidates and enables sampling of auxiliary helpers. |
| `generatedHelperNativeCandidateRatio` | `"0.1"` | `0.0–1.0` · UI Δ `0.01` | Probability per auxiliary helper when marking is on. It does not affect bootstraps. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | String array | Serialized but currently does not filter invocation sites. Use `classFilter` to exclude classes from this pass. |

<a id="decompiler-crasher"></a>

### DecompilerCrasher

`net.spartanb312.grunteon.obfuscator.process.transformers.other.DecompilerCrasher.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/DecompilerCrasher.kt)

Fills missing class, method and field generic signatures with unusually large strings. This can break tools or code that parses generic signatures.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `blankString` | `false` | `true`, `false` | Selects the whitespace-filled payload at true, the ordinary large payload at false. |

<a id="shuffle-members"></a>

### ShuffleMembers

`net.spartanb312.grunteon.obfuscator.process.transformers.other.ShuffleMembers.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/ShuffleMembers.kt)

Reorders class-file lists; this can affect consumers that rely on their observed order.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `methods` | `true` | `true`, `false` | Shuffles the method list. |
| `fields` | `true` | `true`, `false` | Shuffles the field list. |
| `annotations` | `true` | `true`, `false` | Shuffles visible and invisible annotation lists on classes and methods. |
| `exceptions` | `true` | `true`, `false` | Shuffles declared exceptions when `methods` is enabled. It does not shuffle catch handlers. |

<a id="watermark"></a>

### Watermark

`net.spartanb312.grunteon.obfuscator.process.transformers.other.Watermark.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/Watermark.kt)

Adds watermark members to selected classes. Use nonempty name and message lists when enabling either mark.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `names` | `["Grunt", "Gruntpocalypse", "Grunteon"]` | String array | Candidate names for generated members. Use valid JVM unqualified member names. |
| `messages` | `["PROTECTED BY GRUNTEON", "PROTECTED BY EVERETT", "PROTECTED BY YuShengJun"]` | String array | Candidate text strings for generated marks. |
| `fieldMark` | `true` | `true`, `false` | Add field watermark |
| `methodMark` | `true` | `true`, `false` | Add method watermark |

<a id="native"></a>

## Native obfuscation and compilation

The native pipeline scans marked methods after the JVM passes, validates them, emits C++/JNI, builds the library, and packages it with a loader. It selects PrimitiveInt, SsaDirect or FullJvm automatically; these are not config values. Mark a class or method with an inclusion annotation or use NativeCandidate. An excluded annotation wins. Dynamic bytecode may need NativePreProcessor first.

Annotation lists accept names such as `com.acme.Native`, `com/acme/Native` or `Lcom/acme/Native;`. They are normalized to JVM annotation descriptors. NativeCandidate descriptor globs use `*`; its method-name patterns still use the [method rules](#filters). A rule containing only `methodExclude` is inactive.

Install a working C++ toolchain and a JDK with JNI headers. For cross compilation, choose `compilerMode: "Zig"` and set the target list explicitly if you only need a subset. Use JSON for the target list and per-target maps if the editor cannot add or edit them. The resulting JAR must contain a library for the deployment OS and architecture.

<a id="native-pipeline"></a>

### Native pipeline settings

[Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/nativecode/NativePipelineConfig.kt)

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `enabled` | `false` | `true`, `false` | Enables C++/JNI generation after JVM passes and before JAR output; marking alone does not turn it on. |
| `includedAnnotationList` | `["Lnet/spartanb312/grunteon/annotation/native/NativeIncluded;"]` | String array | Marks methods or classes as candidates. The built-in `NativeIncluded` is always recognized even if this list is empty. |
| `excludedAnnotationList` | `["Lnet/spartanb312/grunteon/annotation/native/NativeExcluded;"]` | String array | Excludes marked classes or methods; exclusion wins and `NativeExcluded` always remains active. |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `failOnValidationError` | `false` | `true`, `false` | Aborts if any marked candidate fails validation; false skips rejected candidates. |
| `failOnCompileError` | `false` | `true`, `false` | Aborts on native compiler failure; false logs a warning and keeps the JVM bodies from before native compilation. |
| `cleanNativeAnnotations` | `true` | `true`, `false` | Removes built-in native markers during a successful commit; it does not guarantee removal of every custom annotation or skipped marker. |
| `logSkips` | `true` | `true`, `false` | Logs each rejected candidate and why it was skipped. |
| `backend` | `"Cpp"` | `"Cpp"`, `"Llvm"` | `Cpp` is implemented. `Llvm` parses but is rejected by native validation. |
| `loaderBaseInternalName` | `"net/spartanb312/grunteon/runtime/NativeLoader"` | String | JVM internal class name using `/` between nonempty segments; a numeric suffix resolves a name collision. |
| `libraryBaseName` | `"grunteon_native"` | String | Plain file basename without a directory or platform extension. The backend adds the platform prefix and suffix. |
| `libraryResourceDirectory` | `"grunteon/native"` | String | Relative path inside the JAR, with `/` separators and no empty, `.` or `..` segments. |
| `dllName` | `null` | String, `null` | Exact Windows filename, including its desired extension. `null` or blank derives it from `libraryBaseName`. |
| `workDir` | `"build/grunteon/native"` | String | Writable directory for generated sources, objects, libraries and fallback JNI headers. |
| `splitSourceFiles` | `true` | `true`, `false` | Splits C++ sources when the accepted method count exceeds `maxMethodsPerSourceFile`. |
| `maxMethodsPerSourceFile` | `16` | UI `1–4096` · Δ `1` | Split trigger and per-file target, at least 1 for chunk sizing. One class stays together and can exceed the target. |
| `parallelCompileJobs` | `0` | UI `0–128` · Δ `1` | Maximum parallel jobs for split sources; ≤0 auto-sizes by CPU and memory. Also limited by source count. |
| `optimizationLevel` | `"O1"` | `"O0"`, `"O1"`, `"O2"`, `"O3"`, `"Os"`, `"Oz"` | `O0` minimizes optimization; `O1`–`O3` increase it; `Os`/`Oz` favor size. MSVC maps them to `/Od`, `/O1` or `/O2`. |
| `stripDebugInfo` | `false` | `true`, `false` | Asks the toolchain to omit or strip debug data and filters conflicting debug flags. |
| `enablePrimitiveIntrinsics` | `true` | `true`, `false` | Lowers supported primitive JDK calls directly to C++ in FullJvm and SsaDirect instead of crossing JNI. |
| `compilerMode` | `"Auto"` | `"Auto"`, `"GnuLike"`, `"Msvc"`, `"Zig"` | `Auto` probes `clang++`, `g++`, `clang-cl`, `cl` in order. `GnuLike` and `Msvc` select the corresponding command style; `Zig` uses `zig c++` and supports cross compilation. |
| `targetPlatforms` | `[]` | [NativeTargetPreset](#native-targets)[] | Used only in `Zig` mode. `[]` builds all six presets; other modes use the host. Do not repeat a target. |
| `jniIncludeRoot` | `null` | String, `null` | Directory containing `jni.h`. If not usable, detection tries the running JDK, `JAVA_HOME` and local JDKs. |
| `jniHeaderPolicy` | `"AutoFallback"` | `"AutoFallback"`, `"RequireConfiguredTargetHeaders"` | `AutoFallback` can generate a platform header on supported paths. `RequireConfiguredTargetHeaders` requires an explicit `jni_md.h` directory for each cross target. |
| `targetJniIncludeDirs` | `{}` | `{ "linux-x86_64": "/path/to/include" }` | Object mapping target resource IDs to directories containing their `jni_md.h`; see [targets](#native-targets). |
| `compilerExecutable` | `null` | String, `null` | Path or command on `PATH`; `null` or blank uses detection. For Zig use the executable name alone. |
| `compilerArgs` | `[]` | String array | Extra toolchain arguments for all targets, one array item per argument. |
| `targetCompilerArgs` | `{}` | `{ "linux-x86_64": ["-DFLAG=1"] }` | Extra arguments keyed by platform resource ID, in addition to `compilerArgs`. |

<a id="native-targets"></a>

### Zig targets and resource IDs

Libraries are embedded at `<libraryResourceDirectory>/<resource ID>/<library file>`. When loading, the generated JVM loader selects the current OS/architecture resource. Zig target triples are passed to Zig; use the resource ID, not the triple, in the JSON maps.

| NativeTargetPreset | Resource ID | Zig target |
| --- | --- | --- |
| `WindowsX86_64` | `windows-x86_64` | `x86_64-windows-gnu` |
| `WindowsAarch64` | `windows-aarch64` | `aarch64-windows-gnu` |
| `LinuxX86_64` | `linux-x86_64` | `x86_64-linux-gnu` |
| `LinuxAarch64` | `linux-aarch64` | `aarch64-linux-gnu` |
| `MacosX86_64` | `macos-x86_64` | `x86_64-macos` |
| `MacosAarch64` | `macos-aarch64` | `aarch64-macos` |

<a id="native-pre-processor"></a>

### NativePreProcessor

`net.spartanb312.grunteon.obfuscator.process.transformers.nativecode.NativePreProcessor.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/nativecode/NativePreProcessor.kt)

Bridges dynamic JVM operations to static helpers in the same class so they still link on the JVM. Helpers are excluded from native compilation. Place it before NativeCandidate and after passes that introduce dynamic instructions.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `helperPrefix` | `"__grt$indy$"` | String | Name prefix for `invokedynamic` bridge methods. |
| `constantDynamicHelperPrefix` | `"__grt$condy$"` | String | Name prefix for `ConstantDynamic` bridge methods. |
| `methodHandleHelperPrefix` | `"__grt$mh$"` | String | Name prefix for signature-polymorphic `MethodHandle` bridges. |
| `bridgeMethodHandleInvokes` | `true` | `true`, `false` | Bridges `MethodHandle.invoke` and `invokeExact` through static helpers. |
| `processGeneratedMethods` | `true` | `true`, `false` | Also scans generated JVM methods for dynamic instructions. |

<a id="native-candidate"></a>

### NativeCandidate

`net.spartanb312.grunteon.obfuscator.process.transformers.nativecode.NativeCandidate.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/nativecode/NativeCandidate.kt)

Marks methods using the first matching active rule. A rule needs at least one method/descriptor pattern or required annotation to be active. Matching considers current and original class names/descriptors, but the method name is the current one.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `rules` | `[]` | Array of objects · [Rule](#native-candidate-rule) | Ordered [rule objects](#native-candidate-rule); `[]` marks nothing automatically. |
| `annotation` | `"Lnet/spartanb312/grunteon/annotation/native/NativeIncluded;"` | String | Marker to add. A blank value disables marking. Add a custom marker to `nativePipeline.includedAnnotationList`. |
| `logMarkedMethods` | `true` | `true`, `false` | Lists matching methods in the summary; counts are still logged when false. |
| `logLimit` | `256` | UI `0–100000` · Δ `1` | Maximum listed methods; ≤0 logs all when details are enabled. |

<a id="native-candidate-rule"></a>

#### NativeCandidate · rules[]

[Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/nativecode/NativeCandidate.kt)

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `name` | `"user"` | String | Label for summaries; has no effect on matching. |
| `methodInclude` | `[]` | String array | [Method rules](#filters) to include; empty means no method-name constraint. |
| `methodExclude` | `[]` | String array | [Method rules](#filters) that reject a match; exclusion only applies to this rule. |
| `descriptorInclude` | `[]` | String array | JVM descriptor patterns; `*` matches any substring, e.g. `(*)I`. Empty allows all descriptors. |
| `descriptorExclude` | `[]` | String array | Rejects matching JVM descriptors; same wildcard syntax as `descriptorInclude`. |
| `requiredAnnotationList` | `[]` | String array | Requires at least one listed annotation on the class or method; empty imposes no condition. |
| `excludedAnnotationList` | `["Lnet/spartanb312/grunteon/annotation/native/NativeExcluded;"]` | String array | Any listed annotation on the class or method rejects it under this rule. |
| `includeGenerated` | `true` | `true`, `false` | Allows methods generated by Grunteon. |
| `includeConstructors` | `false` | `true`, `false` | Allows marking `<init>`; native validation still rejects constructor bodies. |
| `includeClassInitializers` | `false` | `true`, `false` | Allows marking `<clinit>`, which requires the native proxy path. |
| `includeInterfaceMethods` | `false` | `true`, `false` | Allows marking concrete methods declared in interfaces; abstract methods are still skipped. |

<a id="native-example"></a>

### Native example

For a small runnable test, save the Java class below as `ManualDemo.java` and create `input.jar` in a scratch directory. The next config selects only `ManualDemo.plus(I)I`. For your own JAR, substitute its owner, method name and descriptor.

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

Save this as `native.json`. The failure flags make this test stop instead of silently keeping a rejected method in JVM bytecode.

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

Run from the test directory with the Grunteon JAR present. Confirm the log reports one nativeized method and the output prints `manual-smoke-ok`.

```sh
java --enable-native-access=ALL-UNNAMED -cp Grunteon-3.0.0-all.jar net.spartanb312.grunteon.obfuscator.MainKt --config native.json
java --enable-native-access=ALL-UNNAMED -jar output-native.jar
```

<a id="plugins"></a>

## Bundled source extensions

Build the extension JARs from the repository root and copy the desired files into `plugins/` under the working directory. Restart the desktop app before opening configs that use them. The CLI loads plugins before it reads JSON. Use the matching build of each plugin; the universal desktop JAR does not include these extension transformers.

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

`net.spartanb312.grunt.yapyap.transformers.encrypt.number.NumberSPECKEncrypt.Config` · [Source](../grunt-yapyap/src/main/kotlin/net/spartanb312/grunt/yapyap/transformers/encrypt/number/NumberSPECKEncrypt.kt)

Yapyap extension. Encodes numeric bit patterns with SPECK and injects helpers that recover the values at runtime.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `integer` | `true` | `true`, `false` | Uses SPECK32/64 for eligible `int` constants. |
| `long` | `true` | `true`, `false` | Uses SPECK64/128 for eligible `long` constants. |
| `float` | `true` | `true`, `false` | Uses SPECK32/64 on the raw `float` bits. |
| `double` | `true` | `true`, `false` | Uses SPECK64/128 on the raw `double` bits. |
| `chance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | Base probability per eligible numeric literal before dynamic scaling. |
| `maxInstructions` | `16384` | 32-bit integer | Skips methods at or above this instruction-node count (including pseudo-instructions). Use a positive limit; ≤0 skips all. |
| `dynamicStrength` | `true` | `true`, `false` | Scales probability by `(maxInstructions - currentSize) / maxInstructions`, limited to 0–1. Larger methods receive fewer changes. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | String array | Skips matching methods; see [method rules](#filters). |

<a id="number-attribute-based-encrypt"></a>

### NumberAttributeBasedEncrypt

`net.spartanb312.grunt.yapyap.transformers.encrypt.number.NumberAttributeBasedEncrypt.Config` · [Source](../grunt-yapyap/src/main/kotlin/net/spartanb312/grunt/yapyap/transformers/encrypt/number/NumberAttributeBasedEncrypt.kt)

Yapyap extension. Collects numeric constants into per-class ciphertext pools protected by CP-ABE (ciphertext-policy attribute-based encryption).

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `integer` | `true` | `true`, `false` | Transforms eligible `int` constants. |
| `long` | `true` | `true`, `false` | Transforms eligible `long` constants. |
| `float` | `true` | `true`, `false` | Transforms eligible `float` constants. |
| `double` | `true` | `true`, `false` | Transforms eligible `double` constants. |
| `chance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | Probability of adding each eligible numeric constant to the class pool. |
| `minPoolSize` | `4` | 32-bit integer | Minimum sampled constants needed to emit a pool in a class. Use a positive value no greater than `maxPoolSize`. |
| `maxPoolSize` | `1024` | 32-bit integer | Maximum sampled entries in one class pool; ≤0 collects none. |
| `maxInstructions` | `16384` | 32-bit integer | Skips methods at or above this instruction-node count (including pseudo-instructions). Use a positive limit; ≤0 skips all. |
| `rBits` | `256` | 32-bit integer | Positive jPBC Type A subgroup-order bit length; keep the default unless tuning the pairing. |
| `qBits` | `1536` | 32-bit integer | Positive jPBC Type A base-field bit length; keep it larger than `rBits`. |
| `useNative` | `true` | `true`, `false` | Tries the jPBC PBC native implementation and includes optional PBC/JNA runtime dependencies; false uses Java. |
| `appId` | `"grunt-yapyap"` | String | Application string embedded in the CP-ABE attribute `app:<appId>`. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | String array | Skips matching methods; see [method rules](#filters). |

<a id="string-attribute-based-encrypt"></a>

### StringAttributeBasedEncrypt

`net.spartanb312.grunt.yapyap.transformers.encrypt.string.StringAttributeBasedEncrypt.Config` · [Source](../grunt-yapyap/src/main/kotlin/net/spartanb312/grunt/yapyap/transformers/encrypt/string/StringAttributeBasedEncrypt.kt)

Yapyap extension. Collects eligible nonempty string constants into per-class CP-ABE ciphertext pools.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Selects classes for this pass using the [class filter](#filters). |
| `chance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | Probability of adding each eligible string constant to the class pool. |
| `minPoolSize` | `2` | 32-bit integer | Minimum sampled constants needed to emit a pool in a class. Use a positive value no greater than `maxPoolSize`. |
| `maxPoolSize` | `512` | 32-bit integer | Maximum sampled entries in one class pool; ≤0 collects none. |
| `maxInstructions` | `16384` | 32-bit integer | Skips methods at or above this instruction-node count (including pseudo-instructions). Use a positive limit; ≤0 skips all. |
| `rBits` | `256` | 32-bit integer | Positive jPBC Type A subgroup-order bit length; keep the default unless tuning the pairing. |
| `qBits` | `1536` | 32-bit integer | Positive jPBC Type A base-field bit length; keep it larger than `rBits`. |
| `useNative` | `true` | `true`, `false` | Tries the jPBC PBC native implementation and includes optional PBC/JNA runtime dependencies; false uses Java. |
| `appId` | `"grunt-yapyap"` | String | Application string embedded in the CP-ABE attribute `app:<appId>`. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | String array | Skips matching methods; see [method rules](#filters). |

<a id="glsl-obfuscator"></a>

### GlslObfuscator

`net.spartanb312.grunt.glsl.transformers.GlslObfuscator.Config` · [Source](../grunt-glsl/src/main/kotlin/net/spartanb312/grunt/glsl/transformers/GlslObfuscator.kt)

GLSL extension. Processes selected UTF-8 shader resources. Include files must also match the resource filter; use JSON to edit the expansion ratio if the desktop editor shows it read-only.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `pathInclude` | `["**.glsl", "**.vert", "**.frag", "**.vsh", "**.fsh", "**.geom", "**.tesc", "**.tese", "**.comp", "**.csh"]` | String array | JAR resource rules: exact path, `**` for all, `**.frag` for a suffix, `shaders/**` for a prefix. Empty selects none. |
| `pathExclude` | `["META-INF/**"]` | String array | Matching resource paths are excluded even when included; uses the same rules as `pathInclude`. |
| `includeRoots` | `["", "shaders", "assets/minecraft/shaders"]` | String array | Ordered resource roots for resolving angle-bracket includes. `""` means the archive root. |
| `preserveNames` | `["main", "gl_*"]` | String array | Names to keep, using exact match or one edge `*` for prefix/suffix matching. `*` alone matches every name. |
| `renameLocals` | `true` | `true`, `false` | Renames eligible local variables and their uses. |
| `renameParameters` | `true` | `true`, `false` | Renames eligible function parameters and their uses. |
| `renamePrivateFunctions` | `true` | `true`, `false` | Renames eligible private shader functions; preserved and externally visible names stay intact. |
| `inlineEnabled` | `true` | `true`, `false` | Enables expansion of eligible private leaf calls at their call sites. |
| `inlineMaxStatements` | `8` | 32-bit integer | Maximum statements in an inline candidate, including its final return; ≤0 allows none. |
| `inlineMaxCallSitesPerFunction` | `16` | 32-bit integer | Rejects a function if its supported replacement sites exceed this count; ≤0 disables replacement. |
| `inlineMaxExpansionRatio` | `1.5` | Number | Maximum ratio of replacement to original character counts over a function's patches. Use a positive JSON number; 1 permits no net growth in those patches. |
| `removeFullyInlinedPrivateFunctions` | `true` | `true`, `false` | Removes a private function if all detected calls can be inlined. |
| `failOnMissingIncludes` | `false` | `true`, `false` | Aborts on unresolved includes; false reports warnings and continues. |

<a id="postprocess"></a>

## Post-processing

<a id="post-process"></a>

### PostProcess

`net.spartanb312.grunteon.obfuscator.process.transformers.PostProcess.Config` · [Source](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/PostProcess.kt)

Updates supported JAR metadata after renaming and removes internal markers and dummy instructions. Place this entry last in the JVM pipeline.

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Class filter](#filters) | Limits annotation cleanup only. Resource rewriting and removal of dummy instructions are not controlled by this filter. |
| `manifest` | `true` | `true`, `false` | Updates configured entry-point attributes in `META-INF/MANIFEST.MF`. |
| `pluginMain` | `true` | `true`, `false` | Updates Bukkit `plugin.yml` line `main:`. |
| `bungeeMain` | `true` | `true`, `false` | Updates `bungee.yml` line `main:`. |
| `fabricMain` | `true` | `true`, `false` | Updates supported entrypoints in `fabric.mod.json`. |
| `velocityMain` | `true` | `true`, `false` | Updates `main` in `velocity-plugin.json`. |
| `manifestReplace` | `["Main-Class:", "Launch-Entry:"]` | String array | Literal manifest line prefixes, including the colon. Used only when `manifest` is true. |

<a id="desktop"></a>

## Desktop application settings

**Settings** writes application preferences to `app_config.json` and stores the last config path in `app_state.json`. These are separate from the project JSON saved with **Save Config**. Preferences auto-save shortly after edits; the app also saves on exit.

Windows: `%APPDATA%/Grunteon` (fallback `~/AppData/Roaming/Grunteon`). macOS: `~/Library/Application Support/Grunteon`. Linux: `$XDG_CONFIG_HOME/Grunteon` (fallback `~/.config/Grunteon`).

<a id="app-config"></a>

### AppConfig

[Source](../grunt-ui/src/main/kotlin/net/spartanb312/grunteon/ui/Models.kt)

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `startupAction` | `"LoadLastConfig"` | `"LoadLastConfig"`, `"NewConfig"` | `LoadLastConfig` reopens the last project and recovers to a new config if it is unavailable; `NewConfig` starts empty. |
| `language` | `"English"` | `"Arabic"`, `"ChineseCN"`, `"ChineseTW"`, `"English"`, `"French"`, `"German"`, `"Japanese"`, `"Korean"`, `"Polish"`, `"Portuguese"`, `"Russian"`, `"Spanish"` | Interface language. Missing translations fall back to English; the languages of this manual are independent. |
| `uiScale` | `"1"` | UI `0.5–4.0` · Δ `0.1` | Scales the layout. Keep manual edits positive and within the UI range. |
| `fontScale` | `"1"` | UI `0.5–4.0` · Δ `0.1` | Scales text. Keep manual edits positive and within the UI range. |
| `themeMode` | `"Auto"` | `"Auto"`, `"Dark"`, `"Light"` | `Auto` follows the system; `Dark` and `Light` override it. |
| `uiLogLevel` | `"Info"` | `"Info"`, `"Debug"` | Minimum severity in the run log. `Debug` includes diagnostic messages hidden by `Info`. |

<a id="app-state"></a>

### AppState

[Source](../grunt-ui/src/main/kotlin/net/spartanb312/grunteon/ui/Models.kt)

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `configPath` | `null` | Path, `null` | Path of the last opened or saved project config, stored by the UI. `null` means no last project. |

<a id="backend"></a>

## Optional HTTP backend

The repository also contains a separate Spring Boot service with a Redis job queue. Start a reachable Redis instance, then build and run the service with JDK 25. Use it with trusted job configurations; each job runs in a Java worker process.

```sh
./gradlew :grunt-backend:bootJar
```

```powershell
.\gradlew.bat :grunt-backend:bootJar
```

```sh
java --enable-native-access=ALL-UNNAMED -jar grunt-backend/build/libs/grunt-backend.jar
```

Open `http://localhost:8080/` for the job form. The API accepts multipart `POST /api/jobs` with `config`, `input` and optional `libs`. Check `GET /api/jobs/{jobId}` and download `GET /api/jobs/{jobId}/result`. The worker substitutes uploaded paths for the project's input/output/libs and bundles available output, mapping, log and normalized config files.

These defaults are from the service configuration. They are set in Spring configuration, separate from the project JSON.

[Source](../grunt-backend/src/main/resources/application.yml) · [Source](../grunt-backend/src/main/kotlin/net/spartanb312/grunteon/backend/BackendApplication.kt)

| Setting | Default | Values | Effect |
| --- | --- | --- | --- |
| `server.port` | `8080` | `1–65535` | HTTP listening port. |
| `server.servlet.multipart.max-file-size` | `512MB` | Data size, e.g. `512MB` | Maximum size of one multipart file. |
| `server.servlet.multipart.max-request-size` | `2048MB` | Data size, e.g. `512MB` | Maximum combined multipart request size. |
| `spring.data.redis.host` | `localhost` | String | Redis host name or IP address. |
| `spring.data.redis.port` | `6379` | `1–65535` | Redis connection port. |
| `grunteon.backend.work-dir` | `work/backend-jobs` | Path | Writable directory for stored jobs and results. |
| `grunteon.backend.queue-key` | `grunteon:jobs:queue` | String | Redis key for the pending-job queue; choose a distinct key per isolated queue. |
| `grunteon.backend.job-key-prefix` | `grunteon:jobs:` | String | Prefix prepended to job IDs for metadata keys in Redis. |
| `grunteon.backend.worker-concurrency` | `2` | 32-bit integer | Number of worker slots; values below 1 are treated as 1. |
| `grunteon.backend.java-executable` | `""` | String | Java executable path or command. A blank value uses the server's Java installation. |
| `grunteon.backend.worker-java-options` | `["-Xmx4G"]` | String list | Worker JVM arguments; one list item per argument. |
| `grunteon.backend.worker-timeout-seconds` | `0` | 64-bit integer | Worker deadline in seconds; ≤0 means no deadline. |

<a id="troubleshooting"></a>

## Troubleshooting

- **JAR does not start:** compare with the unmodified input. Check dependencies and the entry-point resource, exclude API or reflected classes, and disable the last added pass. Keep corrupt archive and name options off during diagnosis.
- **A pass has no effect:** confirm that its entry is enabled, check the exact `type`, filters, annotation exclusions, limits and probability. Test one class and one pass before expanding the job.
- **No native library or load failure:** check the scan and compiler logs, validate the C++ toolchain and JNI header paths, and confirm the output contains the resource ID for the runtime OS/architecture. Enable the native failure flags when a JVM fallback is unacceptable.
- **Unknown config type:** confirm that the fully qualified type is correct and that required plugin JARs were discovered before the config was opened.

<a id="source-reference"></a>

## Source reference

The source links above each table point to the implementation. Defaults and ranges follow the running configuration schema; descriptions also take the design notes into account. Where they differ, the behavior of this branch is documented.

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

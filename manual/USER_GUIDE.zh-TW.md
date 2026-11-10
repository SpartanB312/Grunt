# Grunteon 使用者手冊

[English](USER_GUIDE.md) · **正體中文** · [简体中文](USER_GUIDE.zh-CN.md) · [Deutsch](USER_GUIDE.de.md) · [Русский](USER_GUIDE.ru.md) · [日本語](USER_GUIDE.ja.md)

[專案 README](../README.zh-TW.md)

本手冊適用於 Grunteon 3.0.0，涵蓋桌面與命令列工作、所有內建轉換器、原生流水線，以及此儲存庫提供的 Yapyap 與 GLSL 擴充。設定鍵及列舉值保留 JSON 中的原文。

## 目錄

- [快速入門](#quick-start)
- [設定檔與執行順序](#configuration)
- [全域設定](#global-config)
- [類別與成員篩選](#filters)
- [命名字典](#dictionaries)
- [最佳化](#optimization) — [DeadCodeRemove](#dead-code-remove), [EnumOptimize](#enum-optimize), [KotlinClassShrink](#kotlin-class-shrink), [ClassShrink](#class-shrink), [SourceDebugInfoHide](#source-debug-info-hide), [StringEqualsOptimize](#string-equals-optimize), [MethodInliner](#method-inliner)
- [控制流與 IR 診斷](#controlflow) — [ControlflowFlattening](#controlflow-flattening), [ControlflowFlatteningSSA](#controlflow-flattening-ssa), [ControlflowJump](#controlflow-jump), [FlowIRRoundTrip](#flow-ir-round-trip), [SSARoundTrip](#ssa-round-trip)
- [常數與算術](#encryption) — [ArithmeticSubstitute](#arithmetic-substitute), [NumberBasicEncrypt](#number-basic-encrypt), [StringArrayedEncrypt (StringBasicEncrypt)](#string-arrayed-encrypt)
- [欄位、參數與額外類別](#miscellaneous) — [DeclaredFieldsExtract](#declared-fields-extract), [ParameterObfuscate](#parameter-obfuscate), [TrashClassGenerator](#trash-class-generator)
- [執行期 material 與分析誘餌](#antidebug) — [AntiLLM](#anti-llm), [RuntimeMaterial](#runtime-material)
- [呼叫與欄位轉址](#redirect) — [InvokeDispatcher](#invoke-dispatcher), [InvokeProxy](#invoke-proxy), [FieldAccessProxy](#field-access-proxy)
- [重新命名](#renaming) — [ClassRenamer](#class-renamer), [FieldRenamer](#field-renamer), [MethodRenamer](#method-renamer), [LocalVarRenamer](#local-var-renamer), [MixinClassRenamer](#mixin-class-renamer), [MixinFieldRenamer](#mixin-field-renamer)
- [反射、引用與類別中繼資料](#other) — [ReflectionSupport](#reflection-support), [FakeSyntheticBridge](#fake-synthetic-bridge), [ReferenceObfuscate](#reference-obfuscate), [DecompilerCrasher](#decompiler-crasher), [ShuffleMembers](#shuffle-members), [Watermark](#watermark)
- [原生混淆與編譯](#native) — [NativePreProcessor](#native-pre-processor), [NativeCandidate](#native-candidate), [Native 流水線設定](#native-pipeline), [Zig 目標平台與資源 ID](#native-targets), [Native 範例](#native-example)
- [隨原始碼提供的擴充](#plugins) — [NumberSPECKEncrypt](#number-speck-encrypt), [NumberAttributeBasedEncrypt](#number-attribute-based-encrypt), [StringAttributeBasedEncrypt](#string-attribute-based-encrypt), [GlslObfuscator](#glsl-obfuscator)
- [後處理](#postprocess) — [PostProcess](#post-process)
- [桌面應用程式設定](#desktop)
- [選用 HTTP 後端](#backend)
- [疑難排解](#troubleshooting)
- [原始碼索引](#source-reference)

<a id="quick-start"></a>

## 快速入門

<a id="install"></a>

### 取得或建置應用程式

使用 JDK 25，先用 `java -version` 確認目前的 Java。從 [Grunteon CI](https://github.com/SpartanB312/Grunt/actions/workflows/gradle.yml)取得 `grunteon-ui-universal-jar` 產物，或從儲存庫根目錄建置：

```sh
./gradlew :grunt-bootstrap:jar :grunt-index:jar :grunt-ir:jar :grunt-main:jar
./gradlew :grunt-ui:packageUniversalUberJar
```

```powershell
.\gradlew.bat :grunt-bootstrap:jar :grunt-index:jar :grunt-ir:jar :grunt-main:jar
.\gradlew.bat :grunt-ui:packageUniversalUberJar
```

建置輸出 `grunt-ui/build/compose/jars/Grunteon-3.0.0-all.jar`。內含 Windows x64、Linux x64、macOS x64 與 macOS arm64 的桌面執行元件；這些平台與[原生編譯目標](#native-targets)分開。

<a id="desktop-run"></a>

### 桌面版操作

在 JAR 所在目錄啟動。以下步驟使用英文介面標籤。

```sh
java --enable-native-access=ALL-UNNAMED -jar Grunteon-3.0.0-all.jar
```

1. 開啟 **General**。設定 **Input**、在 **Libraries** 加入相依套件，並選擇不同的 **Output** 路徑。
2. 開啟 **Editor**。加入如 **DeadCodeRemove** 的轉換器，選中後編輯設定，並依由上而下的順序排列啟用項目。
3. 用 **Save Config** 儲存專案 JSON。點 **Run Obfuscation**，檢查日誌，並在與原輸入相同的環境執行或載入產物。

<a id="cli-run"></a>

### 命令列操作

將輸入 JAR 與 Grunteon JAR 放到工作目錄。把此範例儲存成 `config.json`。它只啟用一項清理轉換，原生編譯維持關閉。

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

使用同一個 JAR 執行命令列入口。若 Grunteon JAR 位於其他位置，請填實際路徑。

```sh
java --enable-native-access=ALL-UNNAMED -cp Grunteon-3.0.0-all.jar net.spartanb312.grunteon.obfuscator.MainKt --config config.json
```

命令列接受 `--config <path>` 或 `--config=<path>`，預設 `config.json`。未指定 `--silent` 時，日誌輸出到主控台及 `logs/`；指定時不啟用該日誌器，但仍印出啟動畫面與執行時間。桌面版則接受 `--disablePlugin` 略過外掛探索。

輸入、輸出、相依路徑與外掛目錄等相對路徑，均以程序工作目錄為基準，不以 JSON 位置為基準。若輸出已存在，引擎可能覆寫。可執行 JAR 可試 `java -jar output.jar`；模組或程式庫則在平常的宿主及相依套件下測試。

<a id="configuration"></a>

## 設定檔與執行順序

表中預設值以 JSON 常值表示。預設 `{}` 代表巢狀物件採自己的預設值。省略鍵會用預設；未知鍵會被忽略，手寫時請檢查拼字。列舉值與型別 ID 區分大小寫。桌面唯讀欄位可用 JSON 設定。

**UI** 與 **Δ** 分別標示編輯器範圍及步長，並非 JSON 驗證。作用欄說明執行時限制與特殊值。一般整數欄位可解析 32 位元有號整數，實際使用請依各設定限制。Decimal 機率與縮放以加引號的小數表示，例如 `"0.25"`；一般整數或 Double 不加引號。機率建議用 0 到 1（含），仍受方法資格、各階段限制及動態調整影響。

<a id="obf-config"></a>

### ObfConfig

[原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/ObfConfig.kt)

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `globalConfig` | `{}` | JSON 物件 | 工作層級的輸入、輸出及預設行為，見[全域設定](#global-config)。 |
| `transformers` | `[]` | 物件陣列 · [TransformerEntry](#transformer-entry) | 依序執行的轉換器。空陣列不執行 JVM 轉換。 |
| `nativePipeline` | `{}` | JSON 物件 | JVM 轉換後的選用階段，見 [Native 設定](#native-pipeline)。 |

<a id="transformer-entry"></a>

### TransformerEntry

[原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/ObfConfig.kt)

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `name` | `""` | 字串 | 選填的項目標籤，不決定轉換器種類。 |
| `enabled` | `true` | `true`, `false` | 為 true 才執行。停用項目仍會解析，其型別也必須已註冊。 |
| `config` | 必填 | JSON 物件 | 設定物件；必填的 `type` 是各轉換器表上方列出的完整識別名稱。 |

<a id="order"></a>

### 順序與相容性

啟用項目依陣列順序執行。違反順序規則會被拒絕，引擎不會自動重排。可重複加入，但後面的項目會看到先前的改寫。引擎會在最後一個產生映射的重新命名器之後自動插入 `MappingApplier`，它沒有使用者設定。

依所啟用的功能，可從此順序開始：ReflectionSupport → 最佳化 → TrashClassGenerator → AntiLLM → 控制流 → 常數 → 轉址 → RuntimeMaterial → 重新命名 → 其他轉換 → NativePreProcessor → NativeCandidate → PostProcess。原生流水線使用獨立的頂層物件。額外限制請看各轉換小節或引擎順序錯誤。

<a id="global-config"></a>

## 全域設定

[原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/ObfConfig.kt)

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `input` | `"input.jar"` | 字串 | 現有的 JAR／ZIP，或包含類別檔案及資源的目錄。 |
| `libs` | `[]` | 字串陣列 | 供解析用的相依套件，不複製至輸出。每項可為壓縮檔，或遞迴尋找 `.jar` 的目錄。 |
| `output` | `"output.jar"` | 字串, `null` | 輸出 JAR 路徑；`null` 略過寫檔。請使用與輸入不同的路徑。 |
| `dumpMappings` | `true` | `true`, `false` | 只有呼叫端提供映射輸出位置時才寫出類別、欄位及方法映射，例如後端服務。標準 UI／CLI 不會建立映射檔。 |
| `exclusions` | `["net/example/package/**", "net/example/Class"]` | 字串陣列 | 多數轉換器採用的全域類別排除規則，也影響輸出時的堆疊框架策略。例外見[篩選規則](#filters)。 |
| `mixinExclusions` | `["net/spartanb312/client/mixins/**", "net/spartanb312/common/MixinExampleClass"]` | 字串陣列 | Mixin 類別規則。多數一般轉換略過命中的類別；Mixin 重新命名器以此作為納入範圍。 |
| `controllableRandom` | `true` | `true`, `false` | 啟用時使用 `baseSeed`，關閉時取隨機種子。部分轉換器有獨立的隨機來源。 |
| `baseSeed` | `"114514"` | 字串 | 種子字串，不是數值；僅在 `controllableRandom` 啟用時使用。不能保證每次輸出逐位元相同。 |
| `customDictionary` | `"customDictionary.txt"` | 字串 | `CustomDictionary` 使用的 UTF-8 檔案路徑，每行一個名稱。找不到時改用 `Alphabet`；請提供可用且非空的名稱。 |
| `customIncrementalDictionary` | `["a", "b", "c", "d", "e", "f", "g", "h", "i", "j", "k", "l", "m", "n", "o", "p", "q", "r", "s", "u", "w", "x", "y", "z"]` | 字串陣列 | `CustomIncrementable` 的名稱片段，請提供非空陣列及有效名稱。單項用盡後可組合片段。 |
| `forceComputeMax` | `false` | `true`, `false` | 寫出類別時優先用 ASM `COMPUTE_MAXS` 而非 `COMPUTE_FRAMES`；與詳細日誌無關。 |
| `missingCheck` | `true` | `true`, `false` | 輸出時回報未解析的類別／引用，並允許因此退回 `COMPUTE_MAXS`；關閉不會補足相依套件。 |
| `corruptHeaders` | `false` | `true`, `false` | 改用會變更 ZIP 標頭的寫入器。一般 ZIP 工具或執行環境可能拒絕產物。 |
| `corruptCRC32` | `false` | `true`, `false` | 刻意寫入錯誤的 CRC32；會驗證 CRC 的讀取器可能拒絕產物。 |
| `removeTimeStamps` | `false` | `true`, `false` | 將輸出項目的時間設為零；單靠此項不能保證輸出可重現。 |
| `compressionLevel` | `9` | `-1`, `0`–`9` | Deflate 層級：`-1` 採程式庫預設，`0` 不壓縮，`1` 最快，`9` 壓縮最強。 |
| `archiveComment` | `""` | 字串 | 一般 ZIP 輸出的封存註解，空字串省略。請保持在 UTF-8 65,535 位元組內。 |
| `fileRemovePrefix` | `[]` | 字串陣列 | 省略名稱以任一指定字串開頭的封存項目。空字串會符合所有名稱。 |
| `fileRemoveSuffix` | `[]` | 字串陣列 | 省略名稱以任一指定字串結尾的封存項目，例如 `".SF"`。空字串會符合所有名稱。 |
| `profiler` | `false` | `true`, `false` | 隱藏且已棄用；後端工作程序會交給檔案日誌器。它不會啟用 UI／CLI 的效能分析器。 |

<a id="filters"></a>

## 類別與成員篩選

類別規則使用區分大小寫的 JVM 內部名稱。`com/acme/Main` 為精確類別，`com/acme/**` 符合套件前綴下的類別，`com/acme/Event**` 符合名稱前綴，`**` 全選。只有結尾 `**` 是萬用字元；點號、單星號及正規表示式語法不會轉換。

方法規則也可用類別名匹配其中所有方法、`com/acme/Main.run` 匹配所有多載，或用 `com/acme/Main.run(I)V` 匹配單一 JVM 描述符。末尾 `**` 對完整方法簽名作前綴匹配。欄位規則依轉換器不同，見 [FieldRenamer](#field-renamer) 與 [MixinFieldRenamer](#mixin-field-renamer)。

下列篩選選取應用程式類別，排除公開 API 套件及一個指定入口：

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

多數 JVM 轉換器將 `globalConfig.exclusions`、`mixinExclusions` 與自己的類別篩選合用。ControlflowJump 只用自己的篩選選目標；Mixin 重新命名器納入 Mixin 範圍；GLSL 篩選資源而非類別。從某項轉換排除，不會阻止其他轉換或寫入器更新重新命名所需的引用。

<a id="class-filter-config"></a>

### ClassFilterConfig

[原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/TransformerConfig.kt)

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `excludeStrategy` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Event**"]` | 字串陣列 | 任何命中的排除規則均優先於納入；`[]` 不排除任何類別。 |
| `includeStrategy` | `["**"]` | 字串陣列 | 類別須符合至少一條規則；`[]` 不選任何類別。 |

<a id="dictionaries"></a>

## 命名字典

- `Alphabet`: 小寫 a–z 與大寫 A–Z。
- `Numbers`: 數字 0–9；若目標也需是合法 Java 原始碼識別名稱，請加前綴。
- `ConfuseIL`: 使用 `I`、`i`、`l`、`1`。
- `Confuse0O`: 使用 `O`、`o`、`0`。
- `ConfuseS5`: 使用 `S`、`s`、`5`、`$`。
- `Arabic`: 使用 U+0600–U+06FF 碼位。
- `CustomIncrementable`: 使用 `globalConfig.customIncrementalDictionary` 的片段。
- `CustomDictionary`: 讀取 `globalConfig.customDictionary` 指定的檔案。

<a id="optimization"></a>

## 最佳化

<a id="dead-code-remove"></a>

### DeadCodeRemove

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.DeadCodeRemove.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/DeadCodeRemove.kt)

移除特定沒有實際作用的局部位元組碼模式。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `pop` | `true` | `true`, `false` | 移除緊接 `POP` 的合適單槽載入。 |
| `pop2` | `true` | `true`, `false` | 移除緊接 `POP2` 的合適雙槽載入，或成對單槽載入。 |
| `fallthrough` | `true` | `true`, `false` | 移除跳到下一個位置的多餘 `GOTO`。 |

<a id="enum-optimize"></a>

### EnumOptimize

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.EnumOptimize.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/EnumOptimize.kt)

移除合適的 enum `values()` 方法中的陣列複製。傳回的陣列可能共用；呼叫端修改它會影響後續結果。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |

<a id="kotlin-class-shrink"></a>

### KotlinClassShrink

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.KotlinClassShrink.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/KotlinClassShrink.kt)

移除 Kotlin 中繼資料並變更部分執行期檢查。使用前請測試 Kotlin 反射、序列化與 null 處理。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `metaData` | `true` | `true`, `false` | 移除 Kotlin 中繼資料與偵錯註解，可能使 Kotlin 反射失效。 |
| `intrinsics` | `true` | `true`, `false` | 啟用 Kotlin `Intrinsics` 呼叫處理，包含移除選定的非空檢查。 |
| `intrinsicsRemoval` | `["checkExpressionValueIsNotNull", "checkNotNullExpressionValue", "checkReturnedValueIsNotNull", "checkFieldIsNotNull", "checkParameterIsNotNull", "checkNotNullParameter"]` | 字串陣列 | 可移除的 Kotlin `Intrinsics` 方法精確名稱，仍須是支援的簽名。 |
| `replaceLDC` | `true` | `true`, `false` | 將保留的 `Intrinsics` 呼叫中符合條件的錯誤訊息換成 `REMOVED BY GRUNT`。 |

<a id="class-shrink"></a>

### ClassShrink

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.ClassShrink.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/ClassShrink.kt)

減少類別中繼資料並移除冗餘位元組碼標記。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `innerClasses` | `true` | `true`, `false` | 清除內部／外部類別中繼資料，可能影響巢狀類別的內省。 |
| `unusedLabels` | `true` | `true`, `false` | 移除unused labels |
| `nopRemove` | `true` | `true`, `false` | 移除redundant NOP instructions |
| `methodSignatures` | `true` | `true`, `false` | 移除方法的泛型簽名屬性；JVM 呼叫描述符仍保留。 |

<a id="source-debug-info-hide"></a>

### SourceDebugInfoHide

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.SourceDebugInfoHide.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/SourceDebugInfoHide.kt)

移除或取代原始檔與行號資訊。移除後堆疊追蹤可用資訊較少。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `sourceFiles` | `"Remove"` | `"Off"`, `"Remove"`, `"Replace"` | `Off` 保留原始檔／偵錯欄位，`Remove` 清除兩者，`Replace` 從 `sourceNames` 選值。 |
| `lineNumbers` | `true` | `true`, `false` | 移除方法的行號，不受 `sourceFiles` 影響。 |
| `sourceNames` | `[""]` | 字串陣列 | 替代值的候選。`Replace` 模式須用非空陣列；`[""]` 會填空字串。 |

<a id="string-equals-optimize"></a>

### StringEqualsOptimize

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.StringEqualsOptimize.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/StringEqualsOptimize.kt)

用雜湊比較取代字串相等。碰撞可能使不同字串被視為相等；null 可能拋出例外而非傳回 false。只有能接受這些改變時才啟用。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `ignoreCase` | `true` | `true`, `false` | 也用大寫字串雜湊改寫 `equalsIgnoreCase`；false 仍會改寫符合條件的 `equals`。 |

<a id="method-inliner"></a>

### MethodInliner

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.MethodInliner.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/MethodInliner.kt)

將同一類別中的小型方法內嵌至合適的呼叫點。方法排除同時適用於呼叫端與目標。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `maxInstructions` | `10` | UI `1–128` · Δ `1` | 被呼叫方法的實際指令上限，包含 return；≤0 沒有符合的方法本體。 |
| `maxInlinePerMethod` | `64` | UI `1–512` · Δ `1` | 每個呼叫端方法最多成功內嵌次數；≤0 停用置換。 |
| `inlineStatic` | `true` | `true`, `false` | 內聯 static 方法 |
| `inlinePrivate` | `true` | `true`, `false` | 內聯 private 實例方法 |
| `inlineFinal` | `true` | `true`, `false` | 允許 final 實例方法，及 final 類別中可安全內嵌的方法。 |
| `preserveNullCheck` | `true` | `true`, `false` | 保留內嵌實例呼叫的接收者 null 檢查；false 可能改變 null 接收者是否拋出例外。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 字串陣列 | 略過符合[方法規則](#filters)的方法。 |

<a id="controlflow"></a>

## 控制流與 IR 診斷

<a id="controlflow-flattening"></a>

### ControlflowFlattening

`net.spartanb312.grunteon.obfuscator.process.transformers.controlflow.ControlflowFlattening.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/ControlflowFlattening.kt)

用分派器 switch 重構符合條件的 Flow IR 區域，依入口框架將相容區塊分組。同時啟用兩項 Flow 轉換時，先放 ControlflowFlattening，再放 ControlflowJump。

處理器步數成對設定。引擎把主步數下限設為 1，額外／常數鏈步數下限設為 0；最大值若低於最小值便提高。介面上限是編輯器限制。步數宜小，以控制方法膨脹。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `verifyBytecode` | `true` | `true`, `false` | 以 ASM `BasicInterpreter` 檢查匯出的 JVM 位元組碼；調校時建議保持啟用。 |
| `flowAnalyzer` | `"Hierarchy"` | `"Basic"`, `"Hierarchy"` | `Basic` 使用基本 JVM 型別；`Hierarchy` 查閱類別階層以取得更精確的框架。階層分析須提供相依套件。 |
| `includeMethodEntry` | `true` | `true`, `false` | 在分派器平坦化中包含方法入口區塊 |
| `includeExceptionBlocks` | `true` | `true`, `false` | 包含 try/catch 保護區域和异常處理器中的區塊 |
| `includeConstructors` | `false` | `true`, `false` | 包含 JVM 建構子 |
| `includeSyntheticBridgeMethods` | `true` | `true`, `false` | 包含 synthetic 或 bridge 方法 |
| `includeDefaultHelperMethods` | `true` | `true`, `false` | 包含 Kotlin/JVM default helper 方法 |
| `includeUninitializedFrames` | `false` | `true`, `false` | 允許入口框架有未初始化值的區塊成為候選；保守設定請保持 false。 |
| `minFlattenedBlocks` | `2` | 32 位元整數 | 區域內符合條件的 Flow 區塊數下限；執行時至少為 2。 |
| `maxFlattenedBlocks` | `0` | 32 位元整數 | 選取的 Flow 區塊數上限；≤0 不限。 |
| `maxDispatcherIslands` | `0` | 32 位元整數 | 區域內相容入口框架群組的數量上限；≤0 不限。 |
| `fakeCasesPerDispatcher` | `1` | 32 位元整數 | 每個分派器群組的假 switch case 數；負值等同 0。 |
| `junkCases` | `true` | `true`, `false` | 允許分派器偽 case 通過產生的 JunkCode 结束 |
| `junkCaseChance` | `"0.35"` | `0.0–1.0` · UI Δ `0.01` | 單一偽分派 case 變為终止型 JunkCode case 的機率。 |
| `sharedFakeCaseTerminatorChance` | `"0.65"` | `0.0–1.0` · UI Δ `0.01` | 假 case 重用入口框架相容的垃圾／拋例外終止區塊的機率。 |
| `maxJunkPreludeCalls` | `2` | UI `0–8` · Δ `1` | 終止前最多插入的垃圾呼叫數；負值等同 0。 |
| `assignableJunkReturns` | `true` | `true`, `false` | 當類別層級可證明類別型可赋值時，使用 public static 方法作為 junk 返回值 |
| `naturalReferenceValues` | `true` | `true`, `false` | 使用字串、包装類別型和空陣列等自然引用返回值 |
| `expandedJunkCalls` | `false` | `true`, `false` | 允許扫描函式庫類別以寻找 junk 呼叫候選 |
| `minStateOpsPerCase` | `2` | 32 位元整數 | 行內計算狀態鍵的最少運算數；執行時至少為 1。 |
| `maxStateOpsPerCase` | `5` | 32 位元整數 | 行內計算狀態鍵的最多運算數；低於有效最小值時提高到最小值。 |
| `stateKeyMode` | `"Mixed"` | `"Inline"`, `"Processor"`, `"Mixed"` | `Inline` 就地計算；`Processor` 用產生的輔助方法；`Mixed` 依下列機率逐次選擇。 |
| `stateKeyProcessorChance` | `"0.5"` | `0.0–1.0` · UI Δ `0.01` | Mixed 模式下單次狀態鍵更新使用產生處理器的機率。 |
| `keyProcessorComplexity` | `"Light"` | `"Light"`, `"Balanced"`, `"Heavy"` | `Light` 採較簡單算術且停用常數鏈；`Balanced`、`Heavy` 容許更複雜的運算式。 |
| `keyProcessorMinMainSteps` | `1` | UI `1–16` · Δ `1` | 產生狀態鍵處理器動作中主 salt 混合流程的最小步數 |
| `keyProcessorMaxMainSteps` | `3` | UI `1–16` · Δ `1` | 產生狀態鍵處理器動作中主 salt 混合流程的最大步數 |
| `keyProcessorMinExtraSteps` | `0` | UI `0–16` · Δ `1` | 產生狀態鍵處理器動作中可選額外表达式的最小步數 |
| `keyProcessorMaxExtraSteps` | `1` | UI `0–16` · Δ `1` | 產生狀態鍵處理器動作中可選額外表达式的最大步數 |
| `keyProcessorMinChainSteps` | `0` | UI `0–16` · Δ `1` | 產生狀態鍵處理器動作使用的最小常數鏈步數 |
| `keyProcessorMaxChainSteps` | `0` | UI `0–16` · Δ `1` | 產生狀態鍵處理器動作使用的最大常數鏈步數 |
| `keyProcessorNativeCandidate` | `false` | `true`, `false` | 將產生的狀態鍵處理器方法標記為 Native 代碼產生候選 |
| `keyProcessorNativeCandidateRatio` | `"0.1"` | `0.0–1.0` · UI Δ `0.01` | 啟用狀態鍵處理器 Native 候選時，產生方法被標記為候選的比例 |
| `shuffleRegionBlocks` | `false` | `true`, `false` | 打乱被選入平坦化區域的 Flow 區塊物理布局順序 |
| `dispatcherTrailingRealBlock` | `false` | `true`, `false` | 將不相關的真實區塊放在分派器 switch 後面，但不新增指向它的 switch 邊。 |
| `dispatcherTrailingRealBlockChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | 單一分派器 switch 後跟隨無關真實區塊的機率。 |
| `maxExecutableInstructions` | `0` | 32 位元整數 | 匯入前每方法的可執行指令數上限；≤0 不限。 |
| `maxFlowBlocks` | `0` | 32 位元整數 | 匯入後每方法的 Flow 區塊數上限；≤0 不限。 |
| `workerBatchSize` | `16` | 32 位元整數 | 每個平行工作批次的類別數；引擎至少使用 1。 |
| `logSkips` | `true` | `true`, `false` | 在偵錯日誌回報因規劃或預算限制略過的方法。 |
| `ignoreFailures` | `false` | `true`, `false` | 單一方法失敗時保留該方法並繼續；false 回報錯誤。 |

<a id="controlflow-flattening-ssa"></a>

### ControlflowFlatteningSSA

`net.spartanb312.grunteon.obfuscator.process.transformers.controlflow.exp.ControlflowFlatteningSSA.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/exp/ControlflowFlatteningSSA.kt)

實驗性的 SSA 控制流重構。請先用窄的類別篩選測試，再擴大套用。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `verifyExportedMethod` | `true` | `true`, `false` | 以 ASM `BasicInterpreter` 檢查匯出的 JVM 位元組碼；調校時建議保持啟用。 |
| `skipExceptionRegions` | `false` | `true`, `false` | 略過受异常保護的區域和异常處理器區域 |
| `skipConstructors` | `true` | `true`, `false` | 略過實例建構子，因為 JVM 的 uninitializedThis 不能安全地經過分派器 |
| `skipSyntheticBridgeMethods` | `true` | `true`, `false` | 略過 synthetic 和 bridge 方法 |
| `skipDefaultMethods` | `true` | `true`, `false` | 略過名稱以 $default 结尾的方法 |
| `skipUninitializedObjectFlow` | `true` | `true`, `false` | 略過未初始化 NEW 物件跨越控制流的方法 |
| `maxInstructions` | `1000` | 32 位元整數 | 每方法的可執行指令數上限；≤0 不限。 |
| `maxBasicBlocks` | `0` | 32 位元整數 | 匯入前估算的每方法基本區塊數上限；≤0 不限。 |
| `maxLocals` | `64` | 32 位元整數 | 每方法的 JVM 區域變數槽數上限；≤0 不限。 |
| `minRegionBlocks` | `2` | 32 位元整數 | 每個平坦化區域的基本區塊數下限；執行時至少為 1。 |
| `maxRegionBlocks` | `8` | 32 位元整數 | 區域基本區塊數上限；低於有效最小值時提高。 |
| `maxEstimatedDispatcherArgs` | `64` | 32 位元整數 | 每區域的分派器參數估算預算；≤0 不限。 |
| `parallelBatchSize` | `16` | 32 位元整數 | 每個平行工作批次的類別數；引擎至少使用 1。 |
| `logBudgetSkips` | `true` | `true`, `false` | 記錄因控制流平坦化預算而略過的方法 |
| `ignoreFailures` | `false` | `true`, `false` | 單一方法失敗時保留該方法並繼續；false 回報錯誤。 |

<a id="controlflow-jump"></a>

### ControlflowJump

`net.spartanb312.grunteon.obfuscator.process.transformers.controlflow.ControlflowJump.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/ControlflowJump.kt)

用不透明述詞包裝真實 Flow IR 邊，並可加入拋出／捕捉例外的橋接。假路徑有閘門；邊的框架須相容。此轉換器用自己的 classFilter 選擇目標，請把需要排除的全域／Mixin 規則填入此篩選。

處理器步數的下限及最大值調整同 [ControlflowFlattening](#controlflow-flattening)。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `chance` | `"0.25"` | `0.0–1.0` · UI Δ `0.01` | 用不透明 junk 分支包裹符合條件的 Flow 邊的機率。 |
| `mangledIfChance` | `"0.25"` | `0.0–1.0` · UI Δ `0.01` | 將符合條件的 IF 跳轉擴展為不透明真 gate 和偽 junk 分支的機率。 |
| `maxBranchesPerMethod` | `4` | UI `1–32` · Δ `1` | 每方法的普通垃圾分支上限；執行時至少為 1。用 `chance: "0"` 關閉一般插入。 |
| `maxMangledIfsPerMethod` | `4` | UI `0–32` · Δ `1` | 每方法展開的 IF 指令數上限；≤0 停用展開。 |
| `mangledFakeLoopChance` | `"0.35"` | `0.0–1.0` · UI Δ `0.01` | 被混淆的 IF 偽分支回跳到 gate，而不是通過 JunkCode 返回的機率。 |
| `sharedJunkExitChance` | `"0.65"` | `0.0–1.0` · UI Δ `0.01` | 偽 junk 分支發出 junk 前奏並跳到共享终止 junk 出口，而不是拥有独立终止器的機率。 |
| `junkTerminalThrowChance` | `"0.2"` | `0.0–1.0` · UI Δ `0.01` | 终止型 junk 出口抛出 null 而不是返回 junk 值的機率。 |
| `dispatcherLandingJunkChance` | `"0.0"` | `0.0–1.0` · UI Δ `0.01` | 透過不透明的假邊，在 CFF switch 旁放置假落點的機率；合法路徑仍走真邊。 |
| `maxDispatcherLandingJunkBlocksPerMethod` | `4` | UI `0–32` · Δ `1` | 假落點上限；≤0 停用，且不超過有效的 `maxBranchesPerMethod`。 |
| `exceptionBridgeChance` | `"0.0"` | `0.0–1.0` · UI Δ `0.01` | 將符合條件的真實 Flow 邊改道經過 throw/catch 橋的機率。範圍：0.0..1.0 |
| `maxExceptionBridgesPerMethod` | `4` | UI `0–32` · Δ `1` | 每方法例外橋接數上限；≤0 停用。 |
| `predicateProcessorMinMainSteps` | `1` | UI `1–8` · Δ `1` | 產生不透明謂詞處理器動作中的最小主算術步數 |
| `predicateProcessorMaxMainSteps` | `2` | UI `1–8` · Δ `1` | 產生不透明謂詞處理器動作中的最大主算術步數 |
| `predicateProcessorMinExtraSteps` | `0` | UI `0–8` · Δ `1` | 產生不透明謂詞處理器動作中的最小額外算術步數 |
| `predicateProcessorMaxExtraSteps` | `1` | UI `0–8` · Δ `1` | 產生不透明謂詞處理器動作中的最大額外算術步數 |
| `predicateProcessorMinChainSteps` | `1` | UI `0–8` · Δ `1` | 構建編碼不透明謂詞常數時使用的最小步數 |
| `predicateProcessorMaxChainSteps` | `2` | UI `0–8` · Δ `1` | 構建編碼不透明謂詞常數時使用的最大步數 |
| `predicateRandomBoundChance` | `"0.15"` | `0.0–1.0` · UI Δ `0.01` | 不透明謂詞 gate 使用 ThreadLocalRandom.nextInt(bound) 和輕量處理器動作的機率。 |
| `randomBoundPredicateMinMainSteps` | `1` | UI `1–8` · Δ `1` | random-bound 謂詞處理器動作中的最小主算術步數 |
| `randomBoundPredicateMaxMainSteps` | `1` | UI `1–8` · Δ `1` | random-bound 謂詞處理器動作中的最大主算術步數 |
| `randomBoundPredicateMinExtraSteps` | `0` | UI `0–8` · Δ `1` | random-bound 謂詞處理器動作中的最小額外算術步數 |
| `randomBoundPredicateMaxExtraSteps` | `0` | UI `0–8` · Δ `1` | random-bound 謂詞處理器動作中的最大額外算術步數 |
| `randomBoundPredicateMinChainSteps` | `1` | UI `0–8` · Δ `1` | random-bound 謂詞處理器動作中的最小常數鏈步數 |
| `randomBoundPredicateMaxChainSteps` | `1` | UI `0–8` · Δ `1` | random-bound 謂詞處理器動作中的最大常數鏈步數 |
| `predicateProcessorNativeCandidate` | `false` | `true`, `false` | 將產生的不透明謂詞處理器方法標記為 Native 代碼產生候選 |
| `predicateProcessorNativeCandidateRatio` | `"0.1"` | `0.0–1.0` · UI Δ `0.01` | 啟用謂詞 Native 候選時，產生的不透明謂詞處理器方法被標記為候選的比例 |
| `maxPreludeCalls` | `2` | UI `0–8` · Δ `1` | 終止前最多插入的垃圾呼叫數；負值等同 0。 |
| `assignableJunkReturns` | `true` | `true`, `false` | 當類別層級可證明類別型可赋值時，使用 public static 方法作為 junk 返回值 |
| `naturalReferenceValues` | `true` | `true`, `false` | 使用字串、包装類別型和空陣列等自然引用返回值 |
| `expandedJunkCalls` | `false` | `true`, `false` | 允許扫描函式庫類別以寻找 junk 呼叫候選 |
| `verifyBytecode` | `true` | `true`, `false` | 以 ASM `BasicInterpreter` 檢查匯出的 JVM 位元組碼；調校時建議保持啟用。 |
| `flowAnalyzer` | `"Hierarchy"` | `"Basic"`, `"Hierarchy"` | `Basic` 使用基本 JVM 型別；`Hierarchy` 查閱類別階層以取得更精確的框架。階層分析須提供相依套件。 |
| `ignoreFailures` | `false` | `true`, `false` | 單一方法失敗時保留該方法並繼續；false 回報錯誤。 |
| `workerBatchSize` | `16` | 32 位元整數 | 每個平行工作批次的類別數；引擎至少使用 1。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 字串陣列 | 略過符合[方法規則](#filters)的方法。 |

<a id="flow-ir-round-trip"></a>

### FlowIRRoundTrip

`net.spartanb312.grunteon.obfuscator.process.transformers.controlflow.roundtrip.FlowIRRoundTrip.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/roundtrip/FlowIRRoundTrip.kt)

診斷用轉換器，將方法匯入 Flow IR 再匯出 JVM 位元組碼，用來隔離匯入／匯出問題。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `verifyExportedMethod` | `true` | `true`, `false` | 以 ASM `BasicInterpreter` 檢查匯出的 JVM 位元組碼；調校時建議保持啟用。 |
| `flowAnalyzer` | `"Hierarchy"` | `"Basic"`, `"Hierarchy"` | `Basic` 使用基本 JVM 型別；`Hierarchy` 查閱類別階層以取得更精確的框架。階層分析須提供相依套件。 |
| `ignoreFailures` | `false` | `true`, `false` | 單一方法失敗時保留該方法並繼續；false 回報錯誤。 |

<a id="ssa-round-trip"></a>

### SSARoundTrip

`net.spartanb312.grunteon.obfuscator.process.transformers.controlflow.roundtrip.SSARoundTrip.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/roundtrip/SSARoundTrip.kt)

將方法匯入 SSA IR 再匯出 JVM 位元組碼的診斷轉換器。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `verifyExportedMethod` | `true` | `true`, `false` | 以 ASM `BasicInterpreter` 檢查匯出的 JVM 位元組碼；調校時建議保持啟用。 |
| `ignoreFailures` | `false` | `true`, `false` | 單一方法失敗時保留該方法並繼續；false 回報錯誤。 |

<a id="encryption"></a>

## 常數與算術

<a id="arithmetic-substitute"></a>

### ArithmeticSubstitute

`net.spartanb312.grunteon.obfuscator.process.transformers.encrypt.ArithmeticSubstitute.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/encrypt/ArithmeticSubstitute.kt)

將選定的 JVM 算術指令換成等效運算式。原始碼因模式易於逆向而將此轉換標為棄用。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `chance` | `"0.3"` | `0.0–1.0` · UI Δ `0.01` | 每個合適運算的基礎替換機率，動態調整前使用。 |
| `maxInstructions` | `16384` | 32 位元整數 | 略過指令節點數達此值的方法，處理中達此值也不再替換。請使用正值。 |
| `dynamicStrength` | `true` | `true`, `false` | 機率乘上 `(maxInstructions - currentSize) / maxInstructions`，倍率限制在 0–1。較大的方法較少被改寫。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 字串陣列 | 略過符合[方法規則](#filters)的方法。 |

<a id="number-basic-encrypt"></a>

### NumberBasicEncrypt

`net.spartanb312.grunteon.obfuscator.process.transformers.encrypt.number.NumberBasicEncrypt.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/encrypt/number/NumberBasicEncrypt.kt)

用可重建數值的運算式取代數字常值。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `integer` | `true` | `true`, `false` | 轉換符合條件的 `int` 常數。 |
| `integerChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | int 加密機率。 |
| `long` | `true` | `true`, `false` | 轉換符合條件的 `long` 常數。 |
| `longChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | long 加密機率。 |
| `float` | `true` | `true`, `false` | 轉換符合條件的 `float` 常數。 |
| `floatChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | float 加密機率。 |
| `double` | `true` | `true`, `false` | 轉換符合條件的 `double` 常數。 |
| `doubleChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | double 加密機率。 |
| `maxInstructions` | `16384` | 32 位元整數 | 略過指令節點數達此值的方法（含虛擬指令）。請用正值，≤0 全部略過。 |
| `dynamicStrength` | `true` | `true`, `false` | 機率乘上 `(maxInstructions - currentSize) / maxInstructions`，倍率限制在 0–1。較大的方法較少被改寫。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 字串陣列 | 略過符合[方法規則](#filters)的方法。 |

<a id="string-arrayed-encrypt"></a>

### StringArrayedEncrypt (StringBasicEncrypt)

`net.spartanb312.grunteon.obfuscator.process.transformers.encrypt.string.StringArrayedEncrypt.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/encrypt/string/StringArrayedEncrypt.kt)

將加密常值存入類別層級的陣列，並產生還原它們的 JVM 程式碼。註冊顯示名稱為 StringBasicEncrypt；JSON 須用上方完整型別。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `carray` | `true` | `true`, `false` | 由字元陣列組出密文，不直接載入密文字串常數。 |
| `invokeDynamics` | `true` | `true`, `false` | 也改寫支援的 `invokedynamic` 字串串接呼叫點。 |
| `nativeCandidate` | `false` | `true`, `false` | 將產生的 JVM 輔助方法標為稍後[原生編譯](#native-pipeline)的候選，不會單獨啟用原生編譯。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 字串陣列 | 略過符合[方法規則](#filters)的方法。 |

<a id="miscellaneous"></a>

## 欄位、參數與額外類別

<a id="declared-fields-extract"></a>

### DeclaredFieldsExtract

`net.spartanb312.grunteon.obfuscator.process.transformers.miscellaneous.DeclaredFieldsExtract.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/miscellaneous/DeclaredFieldsExtract.kt)

將合適的 static `ConstantValue` 初始值移到 `<clinit>` 並清除常數屬性。略過介面與註解型別。只有類別篩選可設定。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |

<a id="parameter-obfuscate"></a>

### ParameterObfuscate

`net.spartanb312.grunteon.obfuscator.process.transformers.miscellaneous.ParameterObfuscate.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/miscellaneous/ParameterObfuscate.kt)

改寫符合條件的方法描述符及呼叫點以遮蔽參數型別。擴大範圍前請測試輸入之外的呼叫端連結。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `onlyPrivateMethod` | `true` | `true`, `false` | true 僅處理 private 方法；false 也考慮非 private 的 static 方法。 |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |

<a id="trash-class-generator"></a>

### TrashClassGenerator

`net.spartanb312.grunteon.obfuscator.process.transformers.miscellaneous.TrashClassGenerator.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/miscellaneous/TrashClassGenerator.kt)

產生額外類別。以下設定以內建 genesis 供應器為準；外部供應器可有自己的解讀。放在最佳化之後及後續混淆之前。

最小／最大值成對設定時，欄位數至少 0，方法／步數至少 1；最大值低於最小值時會提高。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `provider` | `"genesis"` | 字串 | 已註冊的供應器 ID，或 `genesis`。未知 ID 會警告並退回 genesis。 |
| `providerOptions` | `[]` | 字串陣列 | 供應器專用的 `key=value` 字串陣列；內建供應器不使用。 |
| `classCount` | `32` | UI `0–4096` · Δ `1` | 額外類別數；內建供應器限制在 0–4096。 |
| `packages` | `["net/spartanb312/grunteon/trash"]` | 字串陣列 | 目標套件池，支援點號或斜線。有效池為空時用預設套件路徑。 |
| `mirrorInputPackages` | `false` | `true`, `false` | 同時使用輸入類別中已有的非空套件。 |
| `classPrefix` | `"Trash"` | 字串 | 產生的類別名前綴，內建供應器會清理不合法字元。 |
| `memberPrefix` | `"t"` | 字串 | 產生的欄位與方法名前綴，內建供應器會清理不合法字元。 |
| `dictionary` | `"Alphabet"` | [字典](#dictionaries) | 名稱來源，見[字典](#dictionaries)。 |
| `classVersion` | `0` | UI `0–65` · Δ `1` | 類別檔主要版本，例如 Java 8 為 52。正值直接使用；≤0 選最低輸入版本（至少 49），找不到則用 52。 |
| `minFields` | `1` | UI `0–64` · Δ `1` | 每個類別產生的最小 static 欄位數 |
| `maxFields` | `4` | UI `0–64` · Δ `1` | 每個類別產生的最大 static 欄位數 |
| `minMethods` | `2` | UI `1–128` · Δ `1` | 每個類別產生的最小方法數 |
| `maxMethods` | `6` | UI `1–128` · Δ `1` | 每個類別產生的最大方法數 |
| `minMethodSteps` | `2` | UI `1–64` · Δ `1` | 產生的 int 方法中的最小算術操作數 |
| `maxMethodSteps` | `8` | UI `1–64` · Δ `1` | 產生的 int 方法中的最大算術操作數 |
| `stringMethodChance` | `"0.25"` | `0.0–1.0` · UI Δ `0.01` | 產生方法返回 String 而不是 int/Object 的機率 |
| `generatedMarkers` | `true` | `true`, `false` | 加入已產生類別／成員標記，可由 PostProcess 清除。 |

<a id="antidebug"></a>

## 執行期 material 與分析誘餌

<a id="anti-llm"></a>

### AntiLLM

`net.spartanb312.grunteon.obfuscator.process.transformers.antidebug.AntiLLM.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/antidebug/AntiLLM.kt)

在類別中繼資料、註解與選用資源加入供自動化分析工具讀取的誘餌文字。若要讓控制流垃圾程式碼取用內容，放在 ControlflowFlattening／ControlflowJump 前。類別篩選不限制生成的資源或載體類別。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `userPhrases` | `[]` | 字串陣列 | 加入自訂短語；會去除首尾空白、空項及重複。 |
| `defaultPhrases` | `true` | `true`, `false` | 加入內建短語；關閉且沒有自訂短語時，誘餌池為空。 |
| `poolSize` | `128` | UI `0–4096` · Δ `1` | 共用誘餌池的目標大小；≤0 為空池。 |
| `maxStringLength` | `384` | UI `64–2048` · Δ `1` | 每條誘餌的字元數上限，引擎限制在 64–2048。 |
| `feedJunkCode` | `true` | `true`, `false` | 將誘餌池提供給後續 JunkCode；產生的程式碼可嵌入這些字串常值。 |
| `sourceDebug` | `true` | `true`, `false` | 向類別追加 SourceDebugExtension 形式的 LLM 诱饵區塊 |
| `sourceDebugSize` | `1536` | UI `0–8192` · Δ `1` | 每類別加入的誘餌字元上限；≤0 不加入原始碼偵錯文字。 |
| `classAnnotations` | `true` | `true`, `false` | 為類別附加不可見的 AntiLLM 註解 |
| `memberAnnotations` | `true` | `true`, `false` | 為方法和欄位附加不可見的 AntiLLM 註解 |
| `maxAnnotatedMembersPerClass` | `6` | UI `0–64` · Δ `1` | 每類別標註的方法數與欄位數各自以上限計算；≤0 兩者皆不標註。 |
| `fakeResources` | `true` | `true`, `false` | 產生fake markdown analysis resources |
| `resourceCount` | `4` | UI `0–128` · Δ `1` | 啟用且誘餌池非空時產生的假資源數；≤0 不產生。 |
| `resourceSize` | `4096` | UI `256–65535` · Δ `1` | 每個假資源的字元上限；引擎至少使用 256。 |
| `carrierClasses` | `true` | `true`, `false` | 產生harmless public static carrier methods for JunkCode String arguments |
| `carrierClassCount` | `2` | UI `0–64` · Δ `1` | 啟用時目標載體類別數；≤0 不建立。 |
| `carrierPackage` | `"net/spartanb312/grunteon/internal/llm"` | 字串 | 載體類別的套件，可用點號或斜線；空字串採表中預設路徑。 |

<a id="runtime-material"></a>

### RuntimeMaterial

`net.spartanb312.grunteon.obfuscator.process.transformers.antidebug.RuntimeMaterial.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/antidebug/RuntimeMaterial.kt)

注入可受偵錯器或 agent 訊號擾動的執行期衍生值。使用整合時放在轉址之後、ReferenceObfuscate 之前。請用應用程式平常的 JVM 參數及 agent 測試。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `classChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | 包含的類別接收 runtime material 的機率 |
| `clinit` | `true` | `true`, `false` | 向 <clinit> 注入類別級擾動 |
| `constructors` | `true` | `true`, `false` | 向建構子注入實例路徑擾動 |
| `constructorLimit` | `8` | UI `0–64` · Δ `1` | 啟用時每類別最多修補的建構函式數；≤0 不修補。 |
| `detectSources` | `{}` | JSON 物件 | 要檢查的程序輸入，見[偵測來源](#runtime-material-detect-sources)。 |
| `detectTokens` | `{}` | JSON 物件 | 觸發偵測的子字串，見[偵測詞](#runtime-material-detect-tokens)。 |
| `draftMaterialMetadata` | `true` | `true`, `false` | 輸出暫時中繼資料，讓後續 ReferenceObfuscate 的金鑰邏輯可使用 material。 |
| `nativeCandidate` | `false` | `true`, `false` | 將產生的 guard 標記供 Native 驗證與編譯。 |

<a id="runtime-material-detect-sources"></a>

#### RuntimeMaterial · detectSources

[原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/antidebug/RuntimeMaterial.kt)

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `inputArguments` | `true` | `true`, `false` | 將 JVM RuntimeMXBean 輸入參數作為偵測來源讀取 |
| `javaToolOptionsEnv` | `true` | `true`, `false` | 將 JAVA_TOOL_OPTIONS 作為偵測來源讀取 |
| `jdkJavaOptionsEnv` | `true` | `true`, `false` | 將 JDK_JAVA_OPTIONS 作為偵測來源讀取 |
| `javaOptionsEnv` | `true` | `true`, `false` | 將 _JAVA_OPTIONS 作為偵測來源讀取 |
| `jmxRemoteProperty` | `false` | `true`, `false` | 屬性 `com.sun.management.jmxremote` 有設定時，把屬性名稱加入檢查文字。若希望該屬性觸發偵測，也請開啟 JMX 偵測詞。 |

<a id="runtime-material-detect-tokens"></a>

#### RuntimeMaterial · detectTokens

[原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/antidebug/RuntimeMaterial.kt)

用不區分大小寫的子字串比對檢查所選來源。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `jdwp` | `true` | `true`, `false` | 偵測 JDWP token |
| `xdebug` | `true` | `true`, `false` | 偵測旧式 -Xdebug token |
| `xrunjdwp` | `true` | `true`, `false` | 偵測旧式 -Xrunjdwp token |
| `noVerify` | `true` | `true`, `false` | 偵測 -noverify 及等价的位元組碼驗證停用 token |
| `dtSocket` | `true` | `true`, `false` | 偵測 `transport=dt_socket`。 |
| `dtShmem` | `true` | `true`, `false` | 偵測 `transport=dt_shmem`。 |
| `genericAgentlib` | `false` | `true`, `false` | 偵測通用 -agentlib token。預設關閉以避免 profiler/APM 誤報 |
| `genericAgentpath` | `false` | `true`, `false` | 偵測通用 -agentpath token。預設關閉以避免 profiler/APM 誤報 |
| `javaAgent` | `false` | `true`, `false` | 偵測通用 -javaagent token。預設關閉以避免 instrumentation 誤報 |
| `jmxRemote` | `false` | `true`, `false` | 偵測 JMX remote token。預設關閉，因為它並不總是調試器證據 |
| `extra` | `[]` | 字串陣列 | 額外字面子字串；會去首尾空白、轉小寫、去除重複並忽略空項。 |

<a id="redirect"></a>

## 呼叫與欄位轉址

<a id="invoke-dispatcher"></a>

### InvokeDispatcher

`net.spartanb312.grunteon.obfuscator.process.transformers.redirect.InvokeDispatcher.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/redirect/InvokeDispatcher.kt)

讓符合條件的呼叫經過產生的分派器。合用時放在 InvokeProxy、FieldAccessProxy 前。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `chance` | `"0.3"` | `0.0–1.0` · UI Δ `0.01` | 每個符合條件呼叫點的處理機率。 |
| `maxParams` | `10` | 32 位元整數 | 每種呼叫形狀的分派器參數數上限，有接收者時也計入。使用非負整數；0 只允許無參數的呼叫形狀。 |
| `maxHandles` | `10` | 32 位元整數 | 每個類別內同回傳型別群組的候選呼叫數上限。分派器至少需兩個呼叫；低於 2 不產生。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 字串陣列 | 略過符合[方法規則](#filters)的方法。 |

<a id="invoke-proxy"></a>

### InvokeProxy

`net.spartanb312.grunteon.obfuscator.process.transformers.redirect.InvokeProxy.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/redirect/InvokeProxy.kt)

用產生的代理呼叫取代符合條件的直接方法呼叫。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `chance` | `"0.3"` | `0.0–1.0` · UI Δ `0.01` | 每個符合條件呼叫點的處理機率。 |
| `outer` | `true` | `true`, `false` | 目標類別與方法均 public 時允許外部代理類別，否則用呼叫端內的代理。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 字串陣列 | 略過符合[方法規則](#filters)的方法。 |

<a id="field-access-proxy"></a>

### FieldAccessProxy

`net.spartanb312.grunteon.obfuscator.process.transformers.redirect.FieldAccessProxy.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/redirect/FieldAccessProxy.kt)

以存取方法取代符合條件的欄位讀寫。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `chance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | 每個合適欄位存取點的替換機率。 |
| `getStatic` | `true` | `true`, `false` | 將 GETSTATIC 替換為 static getter |
| `putStatic` | `true` | `true`, `false` | 將 PUTSTATIC 替換為 static setter |
| `getField` | `true` | `true`, `false` | 將 GETFIELD 替換為 getter |
| `putField` | `true` | `true`, `false` | 將 PUTFIELD 替換為 setter |
| `outer` | `true` | `true`, `false` | 目標類別與欄位均 public 時允許外部代理類別，否則用呼叫端內的代理。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 字串陣列 | 略過符合[方法規則](#filters)的方法。 |

<a id="renaming"></a>

## 重新命名

<a id="class-renamer"></a>

### ClassRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.ClassRenamer.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/ClassRenamer.kt)

產生類別映射。重新命名後執行 PostProcess 以更新支援的入口資源；由其他系統提供的入口請用類別排除。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `dictionary` | `"Alphabet"` | [字典](#dictionaries) | 名稱來源，見[字典](#dictionaries)。 |
| `parent` | `"net/spartanb312/obf/"` | 字串 | JVM 套件前綴，例如 `com/acme/`。請保留末尾斜線；空字串會放在預設套件。 |
| `prefix` | `""` | 字串 | 加在產生名稱之前的字串；空字串不加。 |
| `reversed` | `false` | `true`, `false` | 在產生的簡單類別名前加入 U+202E，影響顯示方向。 |
| `shuffled` | `false` | `true`, `false` | 打乱類別映射產生順序 |
| `corruptedName` | `false` | `true`, `false` | 在所選名稱加入 U+0000，可能使一般載入器或工具無法使用 JAR 項目。 |
| `corruptedExclusion` | `[]` | 字串陣列 | 免加 U+0000 的類別規則；這些類別仍可能重新命名。 |
| `corruptExPredicate` | `[]` | 衍生欄位，省略 | 衍生的匹配器。手寫 JSON 請省略：已儲存的 `[]` 會蓋掉由 `corruptedExclusion` 建立的匹配器，而寫出非空匹配器可能失敗。需要時直接在 JSON 編輯 `corruptedExclusion`。 |

<a id="field-renamer"></a>

### FieldRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.FieldRenamer.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/FieldRenamer.kt)

依類別階層檢查名稱衝突並重新命名欄位。Record 元件欄位及排除規則可能讓整組繼承欄位保留，以維持連結。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `dictionary` | `"Alphabet"` | [字典](#dictionaries) | 名稱來源，見[字典](#dictionaries)。 |
| `prefix` | `""` | 字串 | 加在產生名稱之前的字串；空字串不加。 |
| `reversed` | `false` | `true`, `false` | 在產生的欄位名稱末尾加 U+200E。 |
| `shuffled` | `true` | `true`, `false` | 可寫入設定但目前未使用；欄位依實作中的類別排序分配名稱。 |
| `heavyOverloads` | `true` | `true`, `false` | 在安全時允許不同欄位描述符共用產生的名稱。 |
| `aggressiveShadowNames` | `true` | `true`, `false` | 允許時放寬私有欄位的子類別名稱檢查；繼承衝突仍會檢查。 |
| `excludedNames` | `["INSTANCE", "Companion"]` | 字串陣列 | 保留這些完全相同的欄位名，不分所屬類別。 |
| `fieldExclusions` | `[]` | 字串陣列 | 依精確 `pkg/Owner.field` 或以 `**` 結尾的前綴（如 `pkg/Owner.**`）保留宣告欄位；不支援正規表示式。 |
| `malPrefix` | `""` | 字串 | 衍生前綴，未明列於 JSON 時取自 `prefix`。手動修改 `prefix` 時請省略，以免舊值蓋掉變更。 |

<a id="method-renamer"></a>

### MethodRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.MethodRenamer.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/MethodRenamer.kt)

在相容的覆寫群組內重新命名方法。請排除外部呼叫的 API，並測試以名稱探索成員的框架。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `dictionary` | `"Alphabet"` | [字典](#dictionaries) | 名稱來源，見[字典](#dictionaries)。 |
| `enums` | `true` | `true`, `false` | 允許 enum 方法；`values`、`valueOf` 等特殊方法仍受保護。 |
| `interfaces` | `true` | `true`, `false` | 類別階層允許時重新命名介面方法。 |
| `heavyOverloads` | `true` | `true`, `false` | 在相容的不同簽名之間重用產生的方法名稱。 |
| `aggressiveShadowNames` | `true` | `true`, `false` | 容許在相關類別中重用更多名稱；false 對子類別名稱的檢查較保守。 |
| `solveBridge` | `true` | `true`, `false` | 分配名稱時嘗試保持橋接方法與覆寫群組一致。 |

<a id="local-var-renamer"></a>

### LocalVarRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.LocalVarRenamer.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/LocalVarRenamer.kt)

重新命名區域變數的偵錯名稱，不改槽位。亦可直接刪除相關中繼資料。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `dictionary` | `"Alphabet"` | [字典](#dictionaries) | 名稱來源，見[字典](#dictionaries)。 |
| `prefix` | `"\u202E"` | 字串 | 區域變數名前綴；預設是以 JSON 跳脫寫出的 U+202E。 |
| `deleteASMInfo` | `false` | `true`, `false` | 清除區域變數及方法參數的中繼資料，不重新命名區域變數。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 字串陣列 | 略過符合[方法規則](#filters)的方法。 |

<a id="mixin-class-renamer"></a>

### MixinClassRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.MixinClassRenamer.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/MixinClassRenamer.kt)

選取符合 `globalConfig.mixinExclusions`、且通過全域與本地類別篩選的類別，並更新指定的 Mixin JSON 資源。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `dictionary` | `"Alphabet"` | [字典](#dictionaries) | 名稱來源，見[字典](#dictionaries)。 |
| `targetPackage` | `"net/spartanb312/obf/mixins/"` | 字串 | 目的 JVM 套件；點號或斜線表示法會正規化，並在需要時補末尾斜線。 |
| `prefix` | `""` | 字串 | 加在產生名稱之前的字串；空字串不加。 |
| `mixinFiles` | `["mixins.example.json"]` | 字串陣列 | 要更新的 Mixin 設定 JSON 在 JAR 內的精確路徑。 |
| `refmapFiles` | `["mixins.example.refmap.json"]` | 字串陣列 | 要更新的 Mixin refmap JSON 在 JAR 內的精確路徑。 |
| `shuffled` | `false` | `true`, `false` | 打乱 Mixin 類別映射產生順序 |

<a id="mixin-field-renamer"></a>

### MixinFieldRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.MixinFieldRenamer.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/MixinFieldRenamer.kt)

在與 MixinClassRenamer 相同的 Mixin 範圍內重新命名符合條件的欄位。啟用後測試 Mixin 載入器及目標繫結。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `dictionary` | `"Alphabet"` | [字典](#dictionaries) | 名稱來源，見[字典](#dictionaries)。 |
| `prefix` | `""` | 字串 | 加在產生名稱之前的字串；空字串不加。 |
| `shuffled` | `true` | `true`, `false` | 打乱 Mixin 欄位映射產生順序 |
| `exclusion` | `["net/spartanb312/Example1", "net/spartanb312/Example2.field"]` | 字串陣列 | 對所屬類別名或 `owner.field` 作前綴匹配，規則可選用 `**` 結尾。空規則符合全部。 |
| `excludedNames` | `["INSTANCE", "Companion"]` | 字串陣列 | 保留這些完全相同的欄位名，不分所屬類別。 |
| `excludedAnnotations` | `["Lorg/spongepowered/asm/mixin/Shadow;", "Lorg/spongepowered/asm/mixin/Dynamic;"]` | 字串陣列 | 保留帶任一指定 JVM 註解描述符的欄位，例如 `Lorg/spongepowered/asm/mixin/Shadow;`。 |

<a id="other"></a>

## 反射、引用與類別中繼資料

<a id="reflection-support"></a>

### ReflectionSupport

`net.spartanb312.grunteon.obfuscator.process.transformers.other.ReflectionSupport.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/ReflectionSupport.kt)

辨識支援的反射常值，讓字串混淆保留明文，並讓映射階段更新可明確解析的名稱。放在最佳化、控制流、加密及重新命名之前。外部提供或動態組成的名稱仍需另外排除。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `classLiterals` | `true` | `true`, `false` | 偵測傳給 `Class.forName` 或 `loadClass` 的類別名常值。 |
| `memberLiterals` | `true` | `true`, `false` | 偵測支援的 `Class.getMethod`、`getField` 及宣告成員呼叫所用的成員名常值。 |
| `methodHandleLiterals` | `true` | `true`, `false` | 偵測受支援的 `MethodHandles.Lookup` 呼叫所用名稱，例如 `findVirtual`、`findGetter`。 |
| `unknownOwnerFallback` | `true` | `true`, `false` | 無法判定所屬類別時，若輸入類別池有同名成員，就保留常值。重新映射仍需唯一結果。 |

<a id="fake-synthetic-bridge"></a>

### FakeSyntheticBridge

`net.spartanb312.grunteon.obfuscator.process.transformers.other.FakeSyntheticBridge.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/FakeSyntheticBridge.kt)

對符合條件的方法加上 synthetic 及 bridge 旗標。合用時在 MethodRenamer 後、ReferenceObfuscate 前執行。部分反射框架會忽略 synthetic 方法。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |

<a id="reference-obfuscate"></a>

### ReferenceObfuscate

`net.spartanb312.grunteon.obfuscator.process.transformers.other.ReferenceObfuscate.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/ReferenceObfuscate.kt)

用 `invokedynamic` 與產生的 bootstrap 方法遮蔽合適的呼叫目標。要使用草稿 material 中繼資料，先放 RuntimeMaterial。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `chance` | `"0.3"` | `0.0–1.0` · UI Δ `0.01` | 每個符合條件呼叫點的處理機率。 |
| `metadataClass` | `"net/spartanb312/grunteon/internal/Metadata"` | 字串 | 承載目標中繼資料的執行期註解之 JVM 內部名稱。請用有效的斜線分隔名稱。 |
| `reobfBSM` | `true` | `true`, `false` | 再次混淆產生的 bootstrap 與輔助方法。`nativePipeline.enabled` 為 true 時忽略。 |
| `massiveString` | `true` | `true`, `false` | 使用特長的輔助方法名。`nativePipeline.enabled` 為 true 時忽略。 |
| `generatedHelperNativeCandidate` | `false` | `true`, `false` | 將產生的 bootstrap 標為原生候選，並啟用對其他輔助方法的抽樣。 |
| `generatedHelperNativeCandidateRatio` | `"0.1"` | `0.0–1.0` · UI Δ `0.01` | 啟用標記時，每個其他輔助方法的選中機率；不影響 bootstrap。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 字串陣列 | 會序列化，但目前不會篩掉呼叫點。請用 `classFilter` 排除類別。 |

<a id="decompiler-crasher"></a>

### DecompilerCrasher

`net.spartanb312.grunteon.obfuscator.process.transformers.other.DecompilerCrasher.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/DecompilerCrasher.kt)

以特長字串填入空缺的類別、方法及欄位泛型簽名。解析泛型簽名的工具或程式可能無法運作。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `blankString` | `false` | `true`, `false` | true 使用大量空白字元，false 使用一般長字串。 |

<a id="shuffle-members"></a>

### ShuffleMembers

`net.spartanb312.grunteon.obfuscator.process.transformers.other.ShuffleMembers.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/ShuffleMembers.kt)

重新排列類別檔的清單；依賴其順序的使用端可能受影響。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `methods` | `true` | `true`, `false` | 打亂方法清單。 |
| `fields` | `true` | `true`, `false` | 打亂欄位清單。 |
| `annotations` | `true` | `true`, `false` | 打亂類別及方法的可見與不可見註解清單。 |
| `exceptions` | `true` | `true`, `false` | `methods` 啟用時打亂方法宣告的例外順序，不會打亂例外處理器。 |

<a id="watermark"></a>

### Watermark

`net.spartanb312.grunteon.obfuscator.process.transformers.other.Watermark.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/Watermark.kt)

為所選類別加入浮水印成員。任一浮水印啟用時，名稱與訊息清單都應非空。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `names` | `["Grunt", "Gruntpocalypse", "Grunteon"]` | 字串陣列 | 產生成員的候選名稱；請用有效的 JVM 非限定成員名。 |
| `messages` | `["PROTECTED BY GRUNTEON", "PROTECTED BY EVERETT", "PROTECTED BY YuShengJun"]` | 字串陣列 | 產生浮水印的文字候選。 |
| `fieldMark` | `true` | `true`, `false` | 添加欄位浮水印 |
| `methodMark` | `true` | `true`, `false` | 添加方法浮水印 |

<a id="native"></a>

## 原生混淆與編譯

原生流水線在 JVM 轉換後掃描已標記方法、驗證、產生 C++／JNI、編譯函式庫並連同載入器打包。自動選擇 PrimitiveInt、SsaDirect 或 FullJvm，這些不是設定值。用納入註解標記類別或方法，或使用 NativeCandidate；排除註解優先。動態位元組碼可能需要先經 NativePreProcessor。

註解清單接受 `com.acme.Native`、`com/acme/Native` 或 `Lcom/acme/Native;` 等名稱，會正規化為 JVM 註解描述符。NativeCandidate 的描述符模式使用 `*`，方法名稱仍用[方法規則](#filters)。只寫 `methodExclude` 的規則不啟用。

安裝可用的 C++ 工具鏈及含 JNI 標頭的 JDK。交叉編譯選用 `compilerMode: "Zig"`；只需要部分平台時請明列。若編輯器無法新增或修改目標陣列及各目標的對應表，請用 JSON。輸出 JAR 必須包含部署作業系統及架構所需的函式庫。

<a id="native-pipeline"></a>

### Native 流水線設定

[原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/nativecode/NativePipelineConfig.kt)

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `enabled` | `false` | `true`, `false` | 在 JVM 轉換之後、寫出 JAR 之前啟用 C++／JNI 產生；僅加標記不會啟用。 |
| `includedAnnotationList` | `["Lnet/spartanb312/grunteon/annotation/native/NativeIncluded;"]` | 字串陣列 | 將方法或類別標為候選。即使清空陣列，仍會辨識內建 `NativeIncluded`。 |
| `excludedAnnotationList` | `["Lnet/spartanb312/grunteon/annotation/native/NativeExcluded;"]` | 字串陣列 | 排除帶標記的類別或方法。排除優先，`NativeExcluded` 永遠生效。 |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `failOnValidationError` | `false` | `true`, `false` | 任一已標記候選驗證失敗即中止；false 略過不合格候選。 |
| `failOnCompileError` | `false` | `true`, `false` | 原生編譯失敗時中止；false 記錄警告並保留原生編譯前的 JVM 方法本體。 |
| `cleanNativeAnnotations` | `true` | `true`, `false` | 成功回寫時移除內建 Native 標記；不保證移除所有自訂標記或被略過的標記。 |
| `logSkips` | `true` | `true`, `false` | 記錄每個被拒絕的候選及其原因。 |
| `backend` | `"Cpp"` | `"Cpp"`, `"Llvm"` | `Cpp` 已實作；`Llvm` 可解析，但候選無法通過 Native 驗證。 |
| `loaderBaseInternalName` | `"net/spartanb312/grunteon/runtime/NativeLoader"` | 字串 | JVM 內部類別名稱，以 `/` 分隔非空片段；名稱衝突時追加數字後綴。 |
| `libraryBaseName` | `"grunteon_native"` | 字串 | 不含目錄或平台副檔名的檔案基名；後端添加平台前綴及後綴。 |
| `libraryResourceDirectory` | `"grunteon/native"` | 字串 | JAR 內的相對路徑，以 `/` 分隔，不得有空白片段、`.` 或 `..`。 |
| `dllName` | `null` | 字串, `null` | Windows 完整檔名，含所需副檔名。`null` 或空白時由 `libraryBaseName` 推導。 |
| `workDir` | `"build/grunteon/native"` | 字串 | 可寫入的工作目錄，用來放置產生的原始碼、物件檔、函式庫及備用 JNI 標頭。 |
| `splitSourceFiles` | `true` | `true`, `false` | 合格方法數大於 `maxMethodsPerSourceFile` 時拆分 C++ 原始檔。 |
| `maxMethodsPerSourceFile` | `16` | UI `1–4096` · Δ `1` | 拆分門檻和每檔目標；切分大小至少為 1。同一類別不拆開，因此可能超過目標。 |
| `parallelCompileJobs` | `0` | UI `0–128` · Δ `1` | 拆分原始檔的平行編譯工作上限；≤0 依 CPU 與記憶體自動決定，也不超過檔數。 |
| `optimizationLevel` | `"O1"` | `"O0"`, `"O1"`, `"O2"`, `"O3"`, `"Os"`, `"Oz"` | `O0` 最少最佳化，`O1` 至 `O3` 逐步加強；`Os`／`Oz` 偏向縮小體積。MSVC 對應 `/Od`、`/O1` 或 `/O2`。 |
| `stripDebugInfo` | `false` | `true`, `false` | 要求工具鏈略去或移除偵錯資訊，並過濾衝突的偵錯參數。 |
| `enablePrimitiveIntrinsics` | `true` | `true`, `false` | 在 FullJvm 與 SsaDirect 將支援的 JDK 基本型別呼叫直接降為 C++，省去 JNI 呼叫。 |
| `compilerMode` | `"Auto"` | `"Auto"`, `"GnuLike"`, `"Msvc"`, `"Zig"` | `Auto` 依序找 `clang++`、`g++`、`clang-cl`、`cl`；`GnuLike` 與 `Msvc` 選擇相應的命令格式；`Zig` 用 `zig c++`，支援交叉編譯。 |
| `targetPlatforms` | `[]` | [NativeTargetPreset](#native-targets)[] | 僅 `Zig` 模式使用。`[]` 編譯全部六個預設平台；其他模式使用本機。請勿重複指定目標。 |
| `jniIncludeRoot` | `null` | 字串, `null` | 包含 `jni.h` 的目錄。未指定或不可用時尋找目前 JDK、`JAVA_HOME` 及本機 JDK。 |
| `jniHeaderPolicy` | `"AutoFallback"` | `"AutoFallback"`, `"RequireConfiguredTargetHeaders"` | `AutoFallback` 可在支援的路徑產生備用平台標頭；`RequireConfiguredTargetHeaders` 要求為每個交叉目標明確指定 `jni_md.h` 的目錄。 |
| `targetJniIncludeDirs` | `{}` | `{ "linux-x86_64": "/path/to/include" }` | 以目標資源 ID 對應包含 `jni_md.h` 的目錄；見[目標平台](#native-targets)。 |
| `compilerExecutable` | `null` | 字串, `null` | 路徑或 `PATH` 中的命令；`null` 或空白時自動偵測。Zig 僅填執行檔名稱。 |
| `compilerArgs` | `[]` | 字串陣列 | 所有目標共用的工具鏈額外參數，每項陣列元素是一個參數。 |
| `targetCompilerArgs` | `{}` | `{ "linux-x86_64": ["-DFLAG=1"] }` | 以平台資源 ID 指定額外參數，接在 `compilerArgs` 之外使用。 |

<a id="native-targets"></a>

### Zig 目標平台與資源 ID

函式庫嵌入 `<libraryResourceDirectory>/<resource ID>/<library file>`。載入時產生的 JVM 載入器選用目前 OS／架構的資源。Zig 目標三元組傳給 Zig；JSON 對應表用資源 ID，不用三元組。

| NativeTargetPreset | 資源 ID | Zig 目標 |
| --- | --- | --- |
| `WindowsX86_64` | `windows-x86_64` | `x86_64-windows-gnu` |
| `WindowsAarch64` | `windows-aarch64` | `aarch64-windows-gnu` |
| `LinuxX86_64` | `linux-x86_64` | `x86_64-linux-gnu` |
| `LinuxAarch64` | `linux-aarch64` | `aarch64-linux-gnu` |
| `MacosX86_64` | `macos-x86_64` | `x86_64-macos` |
| `MacosAarch64` | `macos-aarch64` | `aarch64-macos` |

<a id="native-pre-processor"></a>

### NativePreProcessor

`net.spartanb312.grunteon.obfuscator.process.transformers.nativecode.NativePreProcessor.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/nativecode/NativePreProcessor.kt)

將 JVM 動態操作移到同類別的靜態輔助方法，仍由 JVM 連結。輔助方法排除於原生編譯。放在會加入動態指令的轉換器之後、NativeCandidate 之前。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `helperPrefix` | `"__grt$indy$"` | 字串 | `invokedynamic` 橋接方法的名稱前綴。 |
| `constantDynamicHelperPrefix` | `"__grt$condy$"` | 字串 | `ConstantDynamic` 橋接方法的名稱前綴。 |
| `methodHandleHelperPrefix` | `"__grt$mh$"` | 字串 | 簽名多型 `MethodHandle` 橋接方法的名稱前綴。 |
| `bridgeMethodHandleInvokes` | `true` | `true`, `false` | 透過靜態輔助方法橋接 `MethodHandle.invoke` 與 `invokeExact`。 |
| `processGeneratedMethods` | `true` | `true`, `false` | 也掃描已產生的 JVM 方法是否包含動態指令。 |

<a id="native-candidate"></a>

### NativeCandidate

`net.spartanb312.grunteon.obfuscator.process.transformers.nativecode.NativeCandidate.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/nativecode/NativeCandidate.kt)

依第一條命中的有效規則標記方法。規則至少需要一個方法／描述符模式，或必備註解，才會啟用。可匹配現行與原始類別名／描述符；方法名稱採現行名稱。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `rules` | `[]` | 物件陣列 · [Rule](#native-candidate-rule) | 有順序的[規則物件](#native-candidate-rule)；`[]` 不自動標記。 |
| `annotation` | `"Lnet/spartanb312/grunteon/annotation/native/NativeIncluded;"` | 字串 | 要加上的標記。空白停用標記；自訂標記也要填入 `nativePipeline.includedAnnotationList`。 |
| `logMarkedMethods` | `true` | `true`, `false` | 在摘要列出命中方法；false 仍會輸出總數。 |
| `logLimit` | `256` | UI `0–100000` · Δ `1` | 列出的方法數上限；開啟詳細日誌時，≤0 表示全列。 |

<a id="native-candidate-rule"></a>

#### NativeCandidate · rules[]

[原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/nativecode/NativeCandidate.kt)

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `name` | `"user"` | 字串 | 摘要中的名稱，不影響匹配。 |
| `methodInclude` | `[]` | 字串陣列 | 納入的[方法規則](#filters)；空陣列不限方法名稱。 |
| `methodExclude` | `[]` | 字串陣列 | 排除的[方法規則](#filters)；只對本條規則生效。 |
| `descriptorInclude` | `[]` | 字串陣列 | JVM 描述符模式；`*` 匹配任意子字串，例如 `(*)I`。空陣列不限描述符。 |
| `descriptorExclude` | `[]` | 字串陣列 | 排除符合的 JVM 描述符；萬用字元同 `descriptorInclude`。 |
| `requiredAnnotationList` | `[]` | 字串陣列 | 類別或方法需帶至少一個列出的註解；空陣列無此要求。 |
| `excludedAnnotationList` | `["Lnet/spartanb312/grunteon/annotation/native/NativeExcluded;"]` | 字串陣列 | 類別或方法帶任一列出的註解即不符合本規則。 |
| `includeGenerated` | `true` | `true`, `false` | 允許 Grunteon 產生的方法。 |
| `includeConstructors` | `false` | `true`, `false` | 允許標記 `<init>`；Native 驗證仍拒絕建構函式本體。 |
| `includeClassInitializers` | `false` | `true`, `false` | 允許標記 `<clinit>`；原生回寫需走代理方法。 |
| `includeInterfaceMethods` | `false` | `true`, `false` | 允許標記介面中有本體的方法；抽象方法仍略過。 |

<a id="native-example"></a>

### Native 範例

若要跑一個小測試，在測試目錄將下列類別儲存為 `ManualDemo.java`，並建立 `input.jar`。接著的設定只選取 `ManualDemo.plus(I)I`；使用自己的 JAR 時替換所屬類別、方法名與描述符。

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

將下列內容儲存為 `native.json`。開啟失敗旗標，讓驗證或編譯失敗時停止測試，而不是保留 JVM 位元組碼繼續。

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

在含 Grunteon JAR 的測試目錄執行。確認日誌顯示一個方法已原生化，且產物印出 `manual-smoke-ok`。

```sh
java --enable-native-access=ALL-UNNAMED -cp Grunteon-3.0.0-all.jar net.spartanb312.grunteon.obfuscator.MainKt --config native.json
java --enable-native-access=ALL-UNNAMED -jar output-native.jar
```

<a id="plugins"></a>

## 隨原始碼提供的擴充

從儲存庫根目錄建置擴充 JAR，將所需檔案複製到工作目錄的 `plugins/`。桌面版請重啟後再開啟使用外掛的設定；命令列會先載入外掛再讀 JSON。請用相符版本，通用桌面 JAR 本身不含這些擴充轉換器。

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

`net.spartanb312.grunt.yapyap.transformers.encrypt.number.NumberSPECKEncrypt.Config` · [原始碼](../grunt-yapyap/src/main/kotlin/net/spartanb312/grunt/yapyap/transformers/encrypt/number/NumberSPECKEncrypt.kt)

Yapyap 擴充。以 SPECK 編碼數字位元樣式並注入執行期還原輔助方法。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `integer` | `true` | `true`, `false` | 對合適的 `int` 常數使用 SPECK32/64。 |
| `long` | `true` | `true`, `false` | 對合適的 `long` 常數使用 SPECK64/128。 |
| `float` | `true` | `true`, `false` | 以 SPECK32/64 處理 `float` 的原始位元。 |
| `double` | `true` | `true`, `false` | 以 SPECK64/128 處理 `double` 的原始位元。 |
| `chance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | 每個合適數字常值在動態調整前的基礎機率。 |
| `maxInstructions` | `16384` | 32 位元整數 | 略過指令節點數達此值的方法（含虛擬指令）。請用正值，≤0 全部略過。 |
| `dynamicStrength` | `true` | `true`, `false` | 機率乘上 `(maxInstructions - currentSize) / maxInstructions`，倍率限制在 0–1。較大的方法較少被改寫。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 字串陣列 | 略過符合[方法規則](#filters)的方法。 |

<a id="number-attribute-based-encrypt"></a>

### NumberAttributeBasedEncrypt

`net.spartanb312.grunt.yapyap.transformers.encrypt.number.NumberAttributeBasedEncrypt.Config` · [原始碼](../grunt-yapyap/src/main/kotlin/net/spartanb312/grunt/yapyap/transformers/encrypt/number/NumberAttributeBasedEncrypt.kt)

Yapyap 擴充。將數字常數收集至各類別的密文池，使用 CP-ABE（密文策略屬性式加密）。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `integer` | `true` | `true`, `false` | 轉換符合條件的 `int` 常數。 |
| `long` | `true` | `true`, `false` | 轉換符合條件的 `long` 常數。 |
| `float` | `true` | `true`, `false` | 轉換符合條件的 `float` 常數。 |
| `double` | `true` | `true`, `false` | 轉換符合條件的 `double` 常數。 |
| `chance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | 每個合適的數字常數加入類別池的機率。 |
| `minPoolSize` | `4` | 32 位元整數 | 每個類別要產生池至少需抽到的常數數量。請用正值，且不大於 `maxPoolSize`。 |
| `maxPoolSize` | `1024` | 32 位元整數 | 單一類別池收集的項目上限；≤0 不收集。 |
| `maxInstructions` | `16384` | 32 位元整數 | 略過指令節點數達此值的方法（含虛擬指令）。請用正值，≤0 全部略過。 |
| `rBits` | `256` | 32 位元整數 | jPBC Type A 子群階的正整數位元長度；未調整配對參數時請保留預設。 |
| `qBits` | `1536` | 32 位元整數 | jPBC Type A 基域的正整數位元長度；應大於 `rBits`。 |
| `useNative` | `true` | `true`, `false` | 嘗試使用 jPBC 的 PBC 原生實作並包含選用 PBC／JNA 執行期相依套件；false 用 Java。 |
| `appId` | `"grunt-yapyap"` | 字串 | 嵌入 CP-ABE 屬性 `app:<appId>` 的應用程式字串。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 字串陣列 | 略過符合[方法規則](#filters)的方法。 |

<a id="string-attribute-based-encrypt"></a>

### StringAttributeBasedEncrypt

`net.spartanb312.grunt.yapyap.transformers.encrypt.string.StringAttributeBasedEncrypt.Config` · [原始碼](../grunt-yapyap/src/main/kotlin/net/spartanb312/grunt/yapyap/transformers/encrypt/string/StringAttributeBasedEncrypt.kt)

Yapyap 擴充。將合適的非空字串常數收集至各類別的 CP-ABE 密文池。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 用[類別篩選](#filters)選擇本階段處理的類別。 |
| `chance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | 每個合適的字串常數加入類別池的機率。 |
| `minPoolSize` | `2` | 32 位元整數 | 每個類別要產生池至少需抽到的常數數量。請用正值，且不大於 `maxPoolSize`。 |
| `maxPoolSize` | `512` | 32 位元整數 | 單一類別池收集的項目上限；≤0 不收集。 |
| `maxInstructions` | `16384` | 32 位元整數 | 略過指令節點數達此值的方法（含虛擬指令）。請用正值，≤0 全部略過。 |
| `rBits` | `256` | 32 位元整數 | jPBC Type A 子群階的正整數位元長度；未調整配對參數時請保留預設。 |
| `qBits` | `1536` | 32 位元整數 | jPBC Type A 基域的正整數位元長度；應大於 `rBits`。 |
| `useNative` | `true` | `true`, `false` | 嘗試使用 jPBC 的 PBC 原生實作並包含選用 PBC／JNA 執行期相依套件；false 用 Java。 |
| `appId` | `"grunt-yapyap"` | 字串 | 嵌入 CP-ABE 屬性 `app:<appId>` 的應用程式字串。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 字串陣列 | 略過符合[方法規則](#filters)的方法。 |

<a id="glsl-obfuscator"></a>

### GlslObfuscator

`net.spartanb312.grunt.glsl.transformers.GlslObfuscator.Config` · [原始碼](../grunt-glsl/src/main/kotlin/net/spartanb312/grunt/glsl/transformers/GlslObfuscator.kt)

GLSL 擴充。處理選定的 UTF-8 著色器資源；被引入的檔案也須符合資源篩選。若桌面編輯器將膨脹倍率顯示為唯讀，請改 JSON。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `pathInclude` | `["**.glsl", "**.vert", "**.frag", "**.vsh", "**.fsh", "**.geom", "**.tesc", "**.tese", "**.comp", "**.csh"]` | 字串陣列 | JAR 資源規則：精確路徑、`**` 全選、`**.frag` 匹配後綴、`shaders/**` 匹配前綴。空陣列不選。 |
| `pathExclude` | `["META-INF/**"]` | 字串陣列 | 排除命中的資源路徑，優先於納入；語法同 `pathInclude`。 |
| `includeRoots` | `["", "shaders", "assets/minecraft/shaders"]` | 字串陣列 | 依順序搜尋的資源根路徑，用來解析角括號引入；`""` 是封存根目錄。 |
| `preserveNames` | `["main", "gl_*"]` | 字串陣列 | 要保留的名稱，支援精確匹配或單側 `*` 前綴／後綴匹配。單獨 `*` 符合所有名稱。 |
| `renameLocals` | `true` | `true`, `false` | 重新命名合適的區域變數及其使用處。 |
| `renameParameters` | `true` | `true`, `false` | 重新命名合適的函式參數及其使用處。 |
| `renamePrivateFunctions` | `true` | `true`, `false` | 重新命名合適的私有著色器函式；保留規則與外部可見名稱不變。 |
| `inlineEnabled` | `true` | `true`, `false` | 在呼叫點展開合適的私有葉函式呼叫。 |
| `inlineMaxStatements` | `8` | 32 位元整數 | 候選函式的敘述數上限，包含最後 return；≤0 不允許。 |
| `inlineMaxCallSitesPerFunction` | `16` | 32 位元整數 | 可替換呼叫點超過此數時略過函式；≤0 停用替換。 |
| `inlineMaxExpansionRatio` | `1.5` | 數值 | 函式各處修補的替換字元數與原字元數比值上限。用正的 JSON 數值；1 不允許這些修補淨增長。 |
| `removeFullyInlinedPrivateFunctions` | `true` | `true`, `false` | 若偵測到的呼叫均可內嵌，移除私有函式。 |
| `failOnMissingIncludes` | `false` | `true`, `false` | 無法解析引入時中止；false 記錄警告並繼續。 |

<a id="postprocess"></a>

## 後處理

<a id="post-process"></a>

### PostProcess

`net.spartanb312.grunteon.obfuscator.process.transformers.PostProcess.Config` · [原始碼](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/PostProcess.kt)

重新命名後更新支援的 JAR 中繼資料，並清除內部標記與虛擬指令。請放在 JVM 流水線最後。

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [類別篩選](#filters) | 只限制註解清理範圍；資源改寫與虛擬指令移除不受此篩選控制。 |
| `manifest` | `true` | `true`, `false` | 更新 `META-INF/MANIFEST.MF` 中指定的入口屬性。 |
| `pluginMain` | `true` | `true`, `false` | 更新 Bukkit `plugin.yml` 的 `main:` 行。 |
| `bungeeMain` | `true` | `true`, `false` | 更新 `bungee.yml` 的 `main:` 行。 |
| `fabricMain` | `true` | `true`, `false` | 更新 `fabric.mod.json` 支援的入口。 |
| `velocityMain` | `true` | `true`, `false` | 更新 `velocity-plugin.json` 中的 `main`。 |
| `manifestReplace` | `["Main-Class:", "Launch-Entry:"]` | 字串陣列 | Manifest 的精確行前綴，含冒號。僅 `manifest` 為 true 時使用。 |

<a id="desktop"></a>

## 桌面應用程式設定

**Settings** 將應用程式偏好寫入 `app_config.json`，最近設定路徑存於 `app_state.json`。兩者與 **Save Config** 的專案 JSON 分開。偏好會在編輯後短暫延遲自動儲存，正常離開時也會寫入。

Windows：`%APPDATA%/Grunteon`（備用 `~/AppData/Roaming/Grunteon`）。macOS：`~/Library/Application Support/Grunteon`。Linux：`$XDG_CONFIG_HOME/Grunteon`（備用 `~/.config/Grunteon`）。

<a id="app-config"></a>

### AppConfig

[原始碼](../grunt-ui/src/main/kotlin/net/spartanb312/grunteon/ui/Models.kt)

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `startupAction` | `"LoadLastConfig"` | `"LoadLastConfig"`, `"NewConfig"` | `LoadLastConfig` 重開上一份設定，無法開啟時改用新設定；`NewConfig` 直接開空白設定。 |
| `language` | `"English"` | `"Arabic"`, `"ChineseCN"`, `"ChineseTW"`, `"English"`, `"French"`, `"German"`, `"Japanese"`, `"Korean"`, `"Polish"`, `"Portuguese"`, `"Russian"`, `"Spanish"` | 介面語言。缺少的翻譯回退到英文；與本手冊的語言版本無關。 |
| `uiScale` | `"1"` | UI `0.5–4.0` · Δ `0.1` | 調整整體版面縮放；手寫請用介面範圍內的正值。 |
| `fontScale` | `"1"` | UI `0.5–4.0` · Δ `0.1` | 調整文字縮放；手寫請用介面範圍內的正值。 |
| `themeMode` | `"Auto"` | `"Auto"`, `"Dark"`, `"Light"` | `Auto` 跟隨系統；`Dark` 與 `Light` 固定深色或淺色。 |
| `uiLogLevel` | `"Info"` | `"Info"`, `"Debug"` | 執行日誌的最低層級。`Debug` 包含 `Info` 隱藏的診斷訊息。 |

<a id="app-state"></a>

### AppState

[原始碼](../grunt-ui/src/main/kotlin/net/spartanb312/grunteon/ui/Models.kt)

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `configPath` | `null` | 路徑, `null` | UI 記錄最近開啟或儲存的專案設定路徑；`null` 表示沒有上次的專案。 |

<a id="backend"></a>

## 選用 HTTP 後端

儲存庫也提供獨立的 Spring Boot 服務及 Redis 工作佇列。啟動可連線的 Redis，再用 JDK 25 建置並執行服務。請使用可信的工作設定；每個工作都在 Java 工作程序執行。

```sh
./gradlew :grunt-backend:bootJar
```

```powershell
.\gradlew.bat :grunt-backend:bootJar
```

```sh
java --enable-native-access=ALL-UNNAMED -jar grunt-backend/build/libs/grunt-backend.jar
```

開啟 `http://localhost:8080/` 使用工作表單。API 接受 multipart `POST /api/jobs` 的 `config`、`input` 和選填 `libs`。用 `GET /api/jobs/{jobId}` 查狀態，以 `GET /api/jobs/{jobId}/result` 下載。工作程序以服務端上傳／輸出路徑取代專案 input/output/libs，並打包已有的輸出、映射、日誌與正規化設定。

下列預設來自服務設定，以 Spring 設定指定，與專案 JSON 分開。

[原始碼](../grunt-backend/src/main/resources/application.yml) · [原始碼](../grunt-backend/src/main/kotlin/net/spartanb312/grunteon/backend/BackendApplication.kt)

| 設定 | 預設值 | 範圍 | 作用 |
| --- | --- | --- | --- |
| `server.port` | `8080` | `1–65535` | HTTP 監聽連接埠。 |
| `server.servlet.multipart.max-file-size` | `512MB` | 資料大小，例如 `512MB` | 單一 multipart 檔案大小上限。 |
| `server.servlet.multipart.max-request-size` | `2048MB` | 資料大小，例如 `512MB` | 整個 multipart 請求的大小上限。 |
| `spring.data.redis.host` | `localhost` | 字串 | Redis 主機名或 IP 位址。 |
| `spring.data.redis.port` | `6379` | `1–65535` | Redis 連線埠。 |
| `grunteon.backend.work-dir` | `work/backend-jobs` | 路徑 | 保存工作及結果的可寫入目錄。 |
| `grunteon.backend.queue-key` | `grunteon:jobs:queue` | 字串 | 待處理佇列的 Redis 鍵；隔離佇列請用不同鍵。 |
| `grunteon.backend.job-key-prefix` | `grunteon:jobs:` | 字串 | 加在工作 ID 前，組成 Redis 中繼資料鍵。 |
| `grunteon.backend.worker-concurrency` | `2` | 32 位元整數 | 工作程序槽位數；低於 1 視為 1。 |
| `grunteon.backend.java-executable` | `""` | 字串 | Java 執行檔路徑或命令。空白使用服務目前的 Java 安裝。 |
| `grunteon.backend.worker-java-options` | `["-Xmx4G"]` | 字串陣列 | 工作 JVM 參數；每個陣列項目是一個參數。 |
| `grunteon.backend.worker-timeout-seconds` | `0` | 64 位元整數 | 工作程序時限（秒）；≤0 不限。 |

<a id="troubleshooting"></a>

## 疑難排解

- **JAR 無法啟動：**先和原始輸入對照。檢查相依套件與入口資源，排除 API 或反射類別，並停用最後加入的轉換器。排查時關閉破壞封存及名稱的選項。
- **轉換器沒有作用：**確認已啟用，檢查精確 `type`、篩選、註解排除、限制及機率。先用一個類別和一個轉換器測試，再擴大。
- **沒有原生函式庫或載入失敗：**檢查掃描及編譯日誌，核對 C++ 工具鏈與 JNI 標頭路徑，並確認輸出包含執行環境 OS／架構的資源 ID。不接受退回 JVM 時請啟用 Native 失敗旗標。
- **未知的設定型別：**確認完整型別名稱正確，且必要外掛 JAR 在開啟設定前已載入。

<a id="source-reference"></a>

## 原始碼索引

各表上方的連結指向實作。預設值與範圍依目前設定結構；功能說明亦參考設計筆記。兩者不一致時，以此分支的實際行為為準。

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

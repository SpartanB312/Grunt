# Grunteon

[English](README.md) · **正體中文** · [简体中文](README.zh-CN.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [日本語](README.ja.md)

**以 Kotlin 編寫的 JVM 位元組碼混淆器與轉換框架，也是 [Grunt](https://github.com/SpartanB312/Grunt) 的第三代。**

Grunteon 結合平行轉換流水線、Flow IR、SSA IR，以及整合的 C++／JNI 原生編譯流程。它可以重構 JVM 控制流、加密常數、隱藏引用、重新命名類別與成員，並將指定方法編譯成原生程式庫，封裝到輸出 JAR 中。Compose 桌面編輯器與 JSON 命令列入口共用同一套引擎；另提供以佇列處理工作的 HTTP 後端。

Grunteon 3.0.0 仍在開發中，這一代的開發始於 2025 年 11 月。實驗功能與未完成項目請見[開發狀態](#status)。

## 目錄

- [功能總覽](#features)
- [控制流與中間表示](#controlflow)
- [原生混淆](#native)
- [執行流程](#pipeline)
- [快速入門](#quick-start)
- [插件擴充](#extensions)
- [儲存庫結構](#repository)
- [開發狀態](#status)
- [文件索引](#documentation)
- [社群](#community)
- [授權](#license)
- [Stargazers · Star 數量變化](#stargazers)

<a id="features"></a>

## 功能總覽

[內建註冊表](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/TransformerRegistry.kt)包含 **38 個轉換器**，其中也包含診斷工具與後處理。Yapyap 和 GLSL 另提供 **4 個選用轉換器**。每個項目都有獨立設定，並可指定在流水線中的執行位置。

| 類別 | 轉換器 | 功能 |
| --- | --- | --- |
| [控制流](manual/USER_GUIDE.zh-TW.md#controlflow) | `ControlflowFlattening`, `ControlflowJump`, `ControlflowFlatteningSSA` | 以 dispatcher 進行平坦化，加入不透明分支、假路徑，以及實驗性的 SSA 區域平坦化。 |
| [IR 診斷](manual/USER_GUIDE.zh-TW.md#flow-ir-round-trip) | `FlowIRRoundTrip`, `SSARoundTrip` | 將方法匯入 IR 再匯出，檢查轉換與驗證行為。 |
| [常數與算術](manual/USER_GUIDE.zh-TW.md#encryption) | `NumberBasicEncrypt`, `StringArrayedEncrypt`, `ArithmeticSubstitute` | 替換數字常數與算術運算式；把字串移入加密池並產生解碼程式。`StringArrayedEncrypt` 在介面中顯示為 **StringBasicEncrypt**。 |
| [呼叫重導向](manual/USER_GUIDE.zh-TW.md#redirect) | `InvokeProxy`, `FieldAccessProxy`, `InvokeDispatcher` | 為方法與欄位存取建立代理，或透過 dispatcher 集中分派呼叫。 |
| [重新命名](manual/USER_GUIDE.zh-TW.md#renaming) | `ClassRenamer`, `FieldRenamer`, `MethodRenamer`, `LocalVarRenamer`, `MixinClassRenamer`, `MixinFieldRenamer` | 依可設定字典重新命名類別與成員，結合方法繼承關係分析，並提供 Mixin 專用處理。 |
| [執行期材料與分析誘餌](manual/USER_GUIDE.zh-TW.md#antidebug) | `RuntimeMaterial`, `AntiLLM` | 產生會受執行環境影響的金鑰材料，供引用混淆使用；或注入干擾分析的字串、註解與資源。 |
| [最佳化與清理](manual/USER_GUIDE.zh-TW.md#optimization) | `ClassShrink`, `DeadCodeRemove`, `EnumOptimize`, `KotlinClassShrink`, `MethodInliner`, `SourceDebugInfoHide`, `StringEqualsOptimize` | 移除指定中繼資料與冗餘指令、內聯符合條件的方法，以及套用列舉與字串的特定改寫。 |
| [欄位、參數與額外類別](manual/USER_GUIDE.zh-TW.md#miscellaneous) | `DeclaredFieldsExtract`, `ParameterObfuscate`, `TrashClassGenerator` | 將符合條件的靜態常數初始化移入 `<clinit>`、隱藏參數型別，並產生額外類別。 |
| [反射與類別結構](manual/USER_GUIDE.zh-TW.md#other) | `ReflectionSupport`, `ReferenceObfuscate`, `DecompilerCrasher`, `FakeSyntheticBridge`, `ShuffleMembers`, `Watermark` | 保留並重映射能辨識的反射字串常值；透過 `invokedynamic` 隱藏方法引用；改動中繼資料、旗標與成員順序，以及加入浮水印。 |
| [原生編譯準備](manual/USER_GUIDE.zh-TW.md#native) | `NativePreProcessor`, `NativeCandidate` | 透過 Java 輔助方法橋接 JVM 動態操作，並標記要進行原生編譯的方法。 |
| [資源後處理](manual/USER_GUIDE.zh-TW.md#post-process) | `PostProcess` | 更新 manifest、`plugin.yml`、`bungee.yml`、`fabric.mod.json`、`velocity-plugin.json` 中的入口映射，並清除內部轉換標記。 |

類別／成員篩選器與命名字典控制處理範圍及產生的名稱。桌面編輯器依註冊的設定型別顯示參數，包含插件參數，並以 JSON 儲存工作。[使用者手冊](manual/USER_GUIDE.zh-TW.md)說明每個設定的意義、預設值、可用值與實際限制。

<a id="controlflow"></a>

## 控制流與中間表示

**Flow IR** 保留 JVM 指令、運算元堆疊與區域變數的 frame、控制流邊和例外區域。`ControlflowFlattening` 選取區域後，依相容的入口 frame 將區塊分成多個 dispatcher island，再以狀態橋接區塊把進入邊導向 dispatcher。可設定的機制包含：由產生的 processor 方法計算狀態鍵、假 switch case、共用垃圾路徑終點、區塊排列打亂，以及在 dispatcher switch 下方放置無關區塊。

`ControlflowJump` 加入不透明分支、改寫後的條件跳轉、假迴圈、dispatcher 落點垃圾區塊，以及選用的例外橋接。謂詞 processor 可使用執行期隨機界限，仍維持預先確定的分支結果。產生的狀態鍵與謂詞輔助方法也能標記為後續原生編譯的候選。

**SSA IR** 明確表示值與區塊參數，用於實驗性的區域平坦化，以及原生後端的純量直接轉譯。Flow／SSA round-trip 轉換器用於診斷；控制流轉換器也提供位元組碼驗證及方法大小或複雜度限制。

實作入口：[Flow 圖](grunt-ir/src/main/kotlin/net/spartanb312/grunt/ir/flow/core/FlowGraph.kt) · [Flow 平坦化器](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/process/FlowControlFlowFlattener.kt) · [Jump 轉換器](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/ControlflowJump.kt) · [SSA 表示](grunt-ir/src/main/kotlin/net/spartanb312/grunt/ir/ssa/core/SSAFunction.kt)

<a id="native"></a>

## 原生混淆

原生流程在 JVM 轉換之後執行。`NativePreProcessor` 將 `invokedynamic`、`ConstantDynamic` 及指定的 `MethodHandle` 呼叫移入 Java 橋接方法；`NativeCandidate` 規則或包含註解選定方法，再由掃描器與驗證器判定可轉譯的範圍。

C++ 後端提供三條轉譯路徑：

| 路徑 | 適用範圍 | 產生的實作 |
| --- | --- | --- |
| `PrimitiveInt` | 支援範圍較窄的靜態 `int` 方法 | 直接產生整數運算式，所需的執行期支援較少。 |
| `SsaDirect` | 具有 SSA 表示且符合條件的靜態基本型別純量方法 | 將 SSA 值、分支與區塊參數轉成 C++ 變數及控制流。 |
| `FullJvm` | 支援範圍內的實例／靜態方法、引用、欄位、呼叫、陣列、例外與 monitor | 以 JNI 輔助程式將 JVM 指令轉成 C++，並為介面方法與類別初始化器建立代理。 |

執行期支援包含類別／成員 handle 快取、區域引用追蹤、例外分派、monitor 處理與基本型別 intrinsic。產生的 C++ 可拆成多個原始檔。編譯器模式涵蓋 GNU 風格、MSVC 風格與 Zig；Zig 提供 Windows、Linux、macOS 的 x86-64 與 AArch64 目標預設。

編譯成功後，Grunteon 將原生程式庫嵌入 JAR、注入依平台選擇程式庫的載入器，並回寫通過驗證的方法。原生編譯預設關閉；預設會略過不支援的方法，編譯失敗則保留 JVM 位元組碼，也可設定遇到失敗就中止工作。候選規則、工具鏈與目標設定請見[原生設定與範例](manual/USER_GUIDE.zh-TW.md#native)。

實作入口：[驗證器](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/nativecode/NativeValidator.kt) · [C++ 後端](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/nativecode/NativeCppBackend.kt) · [編譯器](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/nativecode/NativeCompiler.kt) · [原生流程執行器](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/nativecode/NativePipelineRunner.kt)

<a id="pipeline"></a>

## 執行流程

```mermaid
flowchart LR
    WorkResources --> JvmObfuscation
    JvmObfuscation --> NativeObfuscation
    NativeObfuscation --> FinalOutput
```

1. **載入輸入與相依套件。** 輸入類別和資源形成待輸出的工作資料；相依類別提供引用解析及繼承關係資訊，相依 JAR 不會複製到輸出中。
2. **建立 JVM 流水線。** 啟用的項目保留設定中的順序，引擎檢查順序規則並拒絕不合法的組合。相鄰的平行類別操作合併成批次執行，循序操作與 barrier 負責同步。
3. **套用映射與跨轉換器處理。** 重新命名器收集映射，引擎在最後一個產生映射的重新命名器之後插入 `MappingApplier`。`ReflectionSupport` 事先記錄能辨識的字串常值，供套用映射時更新；`RuntimeMaterial` 為 `ReferenceObfuscate` 提供金鑰材料；`PostProcess` 更新支援的資源入口。
4. **執行選用的原生階段並寫出 JAR。** 原生編譯處理已轉換的類別；輸出器納入產生的類別與資源，並套用封存設定。

實作入口：[引擎](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/Grunteon.kt) · [平行排程](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/PipelineBuilder.kt) · [執行階段](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/pipeline/InternalStages.kt)

<a id="quick-start"></a>

## 快速入門

### 環境需求與建置

使用 **JDK 25** 建置與執行此版本。通用桌面 JAR 包含 **Windows x64、Linux x64、macOS x64、macOS arm64** 的 Compose 執行元件。原生輸出的目標平台另行設定。

從成功的 [Grunteon CI 執行](https://github.com/SpartanB312/Grunt/actions/workflows/gradle.yml)下載 `grunteon-ui-universal-jar` 產物，或在儲存庫根目錄建置。以下兩個命令請分開執行，確保封裝時使用剛建置好的核心 JAR。

```sh
./gradlew :grunt-bootstrap:jar :grunt-index:jar :grunt-ir:jar :grunt-main:jar
./gradlew :grunt-ui:packageUniversalUberJar
```

Windows PowerShell：

```powershell
.\gradlew.bat :grunt-bootstrap:jar :grunt-index:jar :grunt-ir:jar :grunt-main:jar
.\gradlew.bat :grunt-ui:packageUniversalUberJar
```

輸出位置：`grunt-ui/build/compose/jars/Grunteon-3.0.0-all.jar`。

### 桌面編輯器

在 JAR 所在目錄執行：

```sh
java --enable-native-access=ALL-UNNAMED -jar Grunteon-3.0.0-all.jar
```

1. 在 **General** 選擇輸入 JAR，於 **Libraries** 加入相依套件，並指定另一個輸出路徑。
2. 在 **Editor** 加入轉換器、調整設定與執行順序。從需要的功能開始加入；預設工作沒有轉換器。
3. 若需要原生編譯，在 **Native** 設定，再使用 **Save Config** 與 **Run Obfuscation**。查看日誌，並在程式原本的執行環境或宿主應用程式中測試輸出。

### 命令列

同一個 JAR 也包含命令列入口。將 `input.jar` 放在旁邊，並把以下範例存成 `config.json`。此範例執行數字／字串常數加密與資源後處理；如有相依套件，請在 `libs` 填入實際路徑。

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

支援 `--config <path>` 與 `--config=<path>`，預設讀取 `config.json`。相對路徑以程序工作目錄為基準。較複雜的工作可先在編輯器儲存設定，再將 JSON 交給命令列入口執行。組合更多轉換器前，請閱讀[設定格式與順序規則](manual/USER_GUIDE.zh-TW.md#configuration)。

<a id="extensions"></a>

## 插件擴充

| 插件 | 轉換器 | 處理範圍 |
| --- | --- | --- |
| [Yapyap](manual/USER_GUIDE.zh-TW.md#plugins) | `NumberSPECKEncrypt`, `NumberAttributeBasedEncrypt`, `StringAttributeBasedEncrypt` | SPECK 數字加密，以及配有執行期輔助程式的屬性式數字／字串加密池。 |
| [GLSL](manual/USER_GUIDE.zh-TW.md#glsl-obfuscator) | `GlslObfuscator` | 處理著色器資源：解析 include、重新命名區域變數／參數／私有函式，並內聯符合條件的函式。目前標為開發中。 |

插件 JAR 需另外建置：

```sh
./gradlew :grunt-yapyap:jar :grunt-glsl:jar
```

```powershell
.\gradlew.bat :grunt-yapyap:jar :grunt-glsl:jar
```

將需要的 JAR 從各模組的 `build/libs/` 複製到應用程式工作目錄下的 `plugins/`，再重新啟動。探索插件時會檢查 manifest 中繼資料、API 版本與相依關係，再註冊轉換器。包含插件型別的設定必須在插件載入後才能解析。這些插件實作未封裝在核心 UI JAR 中。

開發自訂擴充可從 [GruntPlugin](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/plugin/GruntPlugin.kt)、[PluginContext](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/plugin/PluginContext.kt) 與 [GLSL 入口](grunt-glsl/src/main/kotlin/net/spartanb312/grunt/glsl/GlslPlugin.kt)開始。

<a id="repository"></a>

## 儲存庫結構

| 模組 | 職責 | 入口 |
| --- | --- | --- |
| `grunt-main` | 引擎、設定、轉換器、繼承關係分析與原生流程 | [Grunteon.kt](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/Grunteon.kt) |
| `grunt-ir` | Flow／SSA IR、JVM 匯入匯出、驗證器與 IR 工具 | [模組建置](grunt-ir/build.gradle.kts) |
| `grunt-index` | 類別／成員中繼資料索引與 `.gi` 序列化 | [索引入口](grunt-index/src/main/kotlin/net/spartanb312/grunteon/index/Main.kt) |
| `grunt-bootstrap` | 啟動與插件所用的外部類別載入機制 | [ExternalClassLoader](grunt-bootstrap/src/main/java/net/spartanb312/everett/bootstrap/ExternalClassLoader.java) |
| `grunt-ui` | Compose Fluent 桌面應用程式與設定編輯器 | [App.kt](grunt-ui/src/main/kotlin/net/spartanb312/grunteon/ui/App.kt) |
| `grunt-backend` | Spring Boot HTTP API、Redis 佇列、獨立 JVM worker 與結果下載 | [後端手冊](manual/USER_GUIDE.zh-TW.md#backend) |
| `grunt-yapyap` | 選用的加密擴充套件 | [Yapyap.kt](grunt-yapyap/src/main/kotlin/net/spartanb312/grunt/yapyap/Yapyap.kt) |
| `grunt-glsl` | 著色器解析、分析、重新命名與內聯 | [GlslProcessor.kt](grunt-glsl/src/main/kotlin/net/spartanb312/grunt/glsl/shader/GlslProcessor.kt) |
| `grunt-testcase` | 供轉換器測試使用的 Java 測試程式 | [模組建置](grunt-testcase/build.gradle.kts) |

<a id="status"></a>

## 開發狀態

- `ControlflowFlatteningSSA` 在一般轉換器清單中隱藏，並標為 **Experimental（實驗性）**。Flow／SSA round-trip 轉換器屬於診斷工具。
- `NativePreProcessor`、`NativeCandidate` 與 `GlslObfuscator` 在原始碼中標為 **Developing（開發中）**。原生支援逐方法驗證；選為候選不代表一定能轉換。
- `Cpp` 是已實作的原生後端；`Llvm` 只是預留的設定值，尚未實作。
- 常數池提取與 HardwareID 驗證仍是專案路線圖中的未完成項目。

功能選擇會影響體積、執行成本與相容性。反射支援處理能辨識的字串常值，無法涵蓋任意計算出的名稱。`EnumOptimize` 移除 `values()` 的陣列複製，`StringEqualsOptimize` 改用雜湊比較；這些轉換存在可觀察的語意差異，手冊會在對應設定旁說明。

<a id="documentation"></a>

## 文件索引

每種語言各有一份完整使用者手冊，涵蓋安裝、設定格式、所有轉換器設定、原生流程、插件、桌面偏好設定、後端與疑難排解。

| 語言 | README | 使用者手冊 |
| --- | --- | --- |
| English | [README](README.md) | [User guide](manual/USER_GUIDE.md) |
| 正體中文 | [README](README.zh-TW.md) | [使用者手冊](manual/USER_GUIDE.zh-TW.md) |
| 简体中文 | [README](README.zh-CN.md) | [用户手册](manual/USER_GUIDE.zh-CN.md) |
| Deutsch | [README](README.de.md) | [Benutzerhandbuch](manual/USER_GUIDE.de.md) |
| Русский | [README](README.ru.md) | [Руководство пользователя](manual/USER_GUIDE.ru.md) |
| 日本語 | [README](README.ja.md) | [ユーザーガイド](manual/USER_GUIDE.ja.md) |

常用入口：[全域設定](manual/USER_GUIDE.zh-TW.md#global-config) · [篩選器](manual/USER_GUIDE.zh-TW.md#filters) · [字典](manual/USER_GUIDE.zh-TW.md#dictionaries) · [原生設定](manual/USER_GUIDE.zh-TW.md#native-pipeline) · [疑難排解](manual/USER_GUIDE.zh-TW.md#troubleshooting)。

<a id="community"></a>

## 社群

問題與建議可到 [Discord](https://discord.gg/ysB2fMfeYW) 或 QQ 群 `554702632`。可重現的問題請透過 [GitHub Issues](https://github.com/SpartanB312/Grunt/issues)回報，盡可能附上相關設定、日誌與最小輸入範例。

<a id="license"></a>

## 授權

| 元件 | 授權 | 授權全文 |
| --- | --- | --- |
| 核心儲存庫 | Apache License 2.0 | [LICENSE.md](LICENSE.md) |
| Yapyap 擴充 | PolyForm Strict License 1.0.0 | [Yapyap 授權](grunt-yapyap/LICENSE.md) |
| 原生程式碼實作 | PolyForm Strict License 1.0.0 | [原生程式碼授權](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/nativecode/LICENSE.md) |

<a id="stargazers"></a>

## Stargazers · Star 數量變化

[![Star 數量變化](https://starchart.cc/SpartanB312/Grunt.svg?variant=adaptive)](https://starchart.cc/SpartanB312/Grunt)

![儲存庫活動](https://repobeats.axiom.co/api/embed/ea2d273dbb7a9cb21f070102f01e31234afc2627.svg)

# Grunteon

[English](README.md) · [正體中文](README.zh-TW.md) · [简体中文](README.zh-CN.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · **日本語**

**Kotlin 製の JVM バイトコード難読化ツール／変換フレームワーク。[Grunt](https://github.com/SpartanB312/Grunt) の第 3 世代です。**

Grunteon は、並列変換パイプライン、Flow IR、SSA IR、C++／JNI によるネイティブ変換を組み合わせています。JVM の制御フロー変更、定数の暗号化、参照の隠蔽、クラスやメンバーの名前変更に加え、選択したメソッドをネイティブライブラリへコンパイルし、出力 JAR に格納できます。Compose のデスクトップエディターと JSON 設定を使う CLI は同じエンジンを利用します。ジョブをキューで処理する HTTP バックエンドも用意されています。

Grunteon 3.0.0 は開発中です。この世代の開発は 2025 年 11 月に始まりました。実験的な機能や未完成の項目は[開発状況](#status)を参照してください。

## 目次

- [機能一覧](#features)
- [制御フローと中間表現](#controlflow)
- [ネイティブ難読化](#native)
- [処理の流れ](#pipeline)
- [クイックスタート](#quick-start)
- [拡張プラグイン](#extensions)
- [リポジトリ構成](#repository)
- [開発状況](#status)
- [ドキュメント](#documentation)
- [コミュニティ](#community)
- [ライセンス](#license)
- [Stargazers · GitHub スター数の推移](#stargazers)

<a id="features"></a>

## 機能一覧

[組み込みレジストリ](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/TransformerRegistry.kt)には、診断と後処理を含む **38 個のトランスフォーマー**があります。Yapyap と GLSL により、さらに **4 個のオプショントランスフォーマー**を追加できます。各項目には個別の設定とパイプライン内の実行位置があります。

| 分野 | トランスフォーマー | 機能 |
| --- | --- | --- |
| [制御フロー](manual/USER_GUIDE.ja.md#controlflow) | `ControlflowFlattening`, `ControlflowJump`, `ControlflowFlatteningSSA` | ディスパッチャーによる平坦化、不透明な分岐、偽の経路、実験的な SSA 領域平坦化。 |
| [IR 診断](manual/USER_GUIDE.ja.md#flow-ir-round-trip) | `FlowIRRoundTrip`, `SSARoundTrip` | メソッドを IR にインポートして再出力し、変換と検証の挙動を確認。 |
| [定数と算術](manual/USER_GUIDE.ja.md#encryption) | `NumberBasicEncrypt`, `StringArrayedEncrypt`, `ArithmeticSubstitute` | 数値定数や算術式を置換し、文字列を暗号化プールへ移して復号コードを生成。`StringArrayedEncrypt` は **StringBasicEncrypt** と表示されます。 |
| [呼び出しのリダイレクト](manual/USER_GUIDE.ja.md#redirect) | `InvokeProxy`, `FieldAccessProxy`, `InvokeDispatcher` | メソッド呼び出しやフィールドアクセスにプロキシを追加し、複数の呼び出しをディスパッチャーへ集約。 |
| [名前変更](manual/USER_GUIDE.ja.md#renaming) | `ClassRenamer`, `FieldRenamer`, `MethodRenamer`, `LocalVarRenamer`, `MixinClassRenamer`, `MixinFieldRenamer` | 設定可能な辞書とメソッド階層の解析を使ってクラスやメンバーを改名。Mixin 専用の処理も提供。 |
| [実行時素材と解析用のおとり](manual/USER_GUIDE.ja.md#antidebug) | `RuntimeMaterial`, `AntiLLM` | 参照難読化に使う環境依存の鍵素材を生成、または解析を惑わせる文字列・アノテーション・リソースを挿入。 |
| [最適化と整理](manual/USER_GUIDE.ja.md#optimization) | `ClassShrink`, `DeadCodeRemove`, `EnumOptimize`, `KotlinClassShrink`, `MethodInliner`, `SourceDebugInfoHide`, `StringEqualsOptimize` | 指定したメタデータや冗長命令の削除、適格なメソッドのインライン化、enum／文字列の個別書き換え。 |
| [フィールド・引数・追加クラス](manual/USER_GUIDE.ja.md#miscellaneous) | `DeclaredFieldsExtract`, `ParameterObfuscate`, `TrashClassGenerator` | 対象となる静的定数の初期化を `<clinit>` に移動し、引数型を隠蔽して追加クラスを生成。 |
| [リフレクションとクラス構造](manual/USER_GUIDE.ja.md#other) | `ReflectionSupport`, `ReferenceObfuscate`, `DecompilerCrasher`, `FakeSyntheticBridge`, `ShuffleMembers`, `Watermark` | 認識できるリフレクション用リテラルの保持と再マッピング、`invokedynamic` によるメソッド参照の隠蔽、メタデータ・フラグ・メンバー順序の変更、透かしの追加。 |
| [ネイティブ変換の準備](manual/USER_GUIDE.ja.md#native) | `NativePreProcessor`, `NativeCandidate` | JVM の動的操作を Java ヘルパーで橋渡しし、ネイティブコンパイル対象のメソッドを指定。 |
| [リソースの後処理](manual/USER_GUIDE.ja.md#post-process) | `PostProcess` | manifest、`plugin.yml`、`bungee.yml`、`fabric.mod.json`、`velocity-plugin.json` のエントリーポイントを改名結果に合わせて更新し、内部の変換マーカーを削除。 |

クラス／メンバーフィルターと命名辞書で、変換範囲や生成する名前を調整できます。デスクトップエディターはプラグインを含む登録済みの設定型を表示し、ジョブを JSON に保存します。[ユーザーガイド](manual/USER_GUIDE.ja.md)では各設定の意味、初期値、指定可能な値、実際の制約を説明しています。

<a id="controlflow"></a>

## 制御フローと中間表現

**Flow IR** は JVM 命令、スタックとローカル変数のフレーム、制御フローの辺、例外領域を保持します。`ControlflowFlattening` は領域を選択し、互換性のある入口フレームごとにブロックをディスパッチャーの島へ分けます。状態を設定するブリッジを介して、流入する辺をディスパッチャーへ向け直します。生成したプロセッサーメソッドによる状態キー計算、偽の switch ケース、偽経路の終端共有、ブロック順序の変更、ディスパッチャーの switch 直後への無関係なブロックの配置などを設定できます。

`ControlflowJump` は、不透明な分岐、変形した条件ジャンプ、偽ループ、ディスパッチャー着地点のジャンクブロック、任意の例外ブリッジを追加します。述語プロセッサーは実行時に範囲を限定した乱数を使いながら、既知の分岐結果を保てます。生成した状態キーや述語のヘルパーは、後続のネイティブ段階の候補にも指定できます。

**SSA IR** は値とブロック引数を明示的に表現します。実験的な領域平坦化と、ネイティブバックエンドのスカラー直接変換に使われます。Flow／SSA の round-trip パスは診断用です。制御フローパスにはバイトコード検証やメソッドのサイズ・複雑さの制限もあります。

実装：[Flow グラフ](grunt-ir/src/main/kotlin/net/spartanb312/grunt/ir/flow/core/FlowGraph.kt) · [Flow 平坦化](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/process/FlowControlFlowFlattener.kt) · [Jump トランスフォーマー](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/ControlflowJump.kt) · [SSA 表現](grunt-ir/src/main/kotlin/net/spartanb312/grunt/ir/ssa/core/SSAFunction.kt)

<a id="native"></a>

## ネイティブ難読化

ネイティブパイプラインは JVM 変換の後に実行されます。`NativePreProcessor` は `invokedynamic`、`ConstantDynamic`、対象の `MethodHandle` 呼び出しを Java のブリッジヘルパーへ移します。`NativeCandidate` の規則や包含アノテーションでメソッドを選び、スキャナーと検証器が変換可能か判断します。

C++ バックエンドには 3 つの変換経路があります。

| 経路 | 対象範囲 | 生成する実装 |
| --- | --- | --- |
| `PrimitiveInt` | 制限された範囲の静的 `int` メソッド | 実行時依存の少ない、直接的な整数式。 |
| `SsaDirect` | SSA を持つ、条件を満たした静的なプリミティブスカラーメソッド | SSA の値・分岐・ブロック引数から C++ の変数と制御フローを生成。 |
| `FullJvm` | サポート範囲内のインスタンス／静的メソッド、参照、フィールド、呼び出し、配列、例外、モニター | JNI ヘルパーを使って JVM 命令を C++ に変換し、インターフェースメソッドやクラス初期化子にプロキシを用意。 |

ランタイムにはクラス／メンバーハンドルのキャッシュ、ローカル参照の追跡、例外の振り分け、モニター処理、プリミティブ演算の intrinsic があります。生成 C++ は複数のソースファイルに分割できます。コンパイラーモードは GNU 系、MSVC 系、Zig に対応し、Zig には Windows・Linux・macOS の x86-64／AArch64 用プリセットがあります。

コンパイル成功後にライブラリを埋め込み、プラットフォームを選択するローダーを追加して、受理されたメソッドを書き換えます。ネイティブコンパイルは初期状態では無効です。既定では非対応メソッドをスキップし、コンパイラーが失敗した場合は JVM バイトコードを保持します。失敗時にジョブを中断する設定もあります。選択規則、ツールチェーン、対象プラットフォームは[ネイティブ設定と例](manual/USER_GUIDE.ja.md#native)を参照してください。

実装：[検証器](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/nativecode/NativeValidator.kt) · [C++ バックエンド](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/nativecode/NativeCppBackend.kt) · [コンパイラー](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/nativecode/NativeCompiler.kt) · [ネイティブ処理の実行器](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/nativecode/NativePipelineRunner.kt)

<a id="pipeline"></a>

## 処理の流れ

```mermaid
flowchart LR
    WorkResources --> JvmObfuscation
    JvmObfuscation --> NativeObfuscation
    NativeObfuscation --> FinalOutput
```

1. **入力と依存ライブラリを読み込みます。** 入力クラスとリソースが出力用の作業データになります。ライブラリクラスは参照解決と階層情報を提供し、依存 JAR 自体は出力にコピーされません。
2. **JVM パイプラインを構築します。** 有効な項目は設定順を保ちます。エンジンが順序規則を検査し、不正な組み合わせを拒否します。隣接する並列クラス操作はまとめて処理され、逐次操作とバリアで同期します。
3. **マッピングとパス間の連携を適用します。** 名前変更パスがマッピングを収集し、最後のマッピング生成パスの後にエンジンが `MappingApplier` を挿入します。`ReflectionSupport` は変換前に認識したリテラルを記録し、マッピング適用時に更新できるようにします。`RuntimeMaterial` は `ReferenceObfuscate` に鍵素材を供給し、`PostProcess` は対応するリソースのエントリーポイントを更新します。
4. **任意のネイティブ段階を実行し、JAR を出力します。** ネイティブコンパイルは変換済みクラスを処理します。出力には生成クラスとリソースが含まれ、アーカイブ設定が適用されます。

実装：[エンジン](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/Grunteon.kt) · [並列スケジューリング](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/PipelineBuilder.kt) · [実行段階](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/pipeline/InternalStages.kt)

<a id="quick-start"></a>

## クイックスタート

### 必要環境とビルド

このソースツリーのビルドと実行には **JDK 25** を使用します。汎用デスクトップ JAR には **Windows x64、Linux x64、macOS x64、macOS arm64** 用の Compose ランタイムが含まれます。ネイティブ出力の対象は別に設定します。

成功した [Grunteon CI の実行](https://github.com/SpartanB312/Grunt/actions/workflows/gradle.yml)から `grunteon-ui-universal-jar` を取得するか、リポジトリのルートからビルドします。パッケージ作成に新しいコア JAR が使われるよう、2 つのコマンドは別々に実行してください。

```sh
./gradlew :grunt-bootstrap:jar :grunt-index:jar :grunt-ir:jar :grunt-main:jar
./gradlew :grunt-ui:packageUniversalUberJar
```

Windows PowerShell：

```powershell
.\gradlew.bat :grunt-bootstrap:jar :grunt-index:jar :grunt-ir:jar :grunt-main:jar
.\gradlew.bat :grunt-ui:packageUniversalUberJar
```

出力先：`grunt-ui/build/compose/jars/Grunteon-3.0.0-all.jar`。

### デスクトップエディター

JAR のあるディレクトリで実行します。

```sh
java --enable-native-access=ALL-UNNAMED -jar Grunteon-3.0.0-all.jar
```

1. **General** で入力 JAR を選び、**Libraries** に依存ライブラリを追加して、入力とは別の出力パスを指定します。
2. **Editor** でトランスフォーマーを追加し、設定と実行順を調整します。必要な機能から追加してください。初期状態のジョブにはトランスフォーマーがありません。
3. ネイティブコンパイルが必要なら **Native** を設定し、**Save Config** と **Run Obfuscation** を実行します。ログを確認し、本来の実行環境やホストアプリケーションで出力をテストしてください。

### コマンドライン

同じ JAR に CLI も含まれます。隣に `input.jar` を置き、次の例を `config.json` として保存します。数値・文字列定数を暗号化し、リソースの後処理を実行する例です。依存ライブラリが必要なら、実際のパスを `libs` に追加してください。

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

`--config <path>` と `--config=<path>` に対応し、既定では `config.json` を読み込みます。相対パスはプロセスの作業ディレクトリが基準です。複雑なジョブはエディターで設定を保存し、その JSON を CLI に渡せます。ほかのパスを組み合わせる前に[設定形式と順序規則](manual/USER_GUIDE.ja.md#configuration)を確認してください。

<a id="extensions"></a>

## 拡張プラグイン

| プラグイン | トランスフォーマー | 対象 |
| --- | --- | --- |
| [Yapyap](manual/USER_GUIDE.ja.md#plugins) | `NumberSPECKEncrypt`, `NumberAttributeBasedEncrypt`, `StringAttributeBasedEncrypt` | SPECK による数値暗号化と、実行時ヘルパーを生成する属性ベースの数値・文字列プール。 |
| [GLSL](manual/USER_GUIDE.ja.md#glsl-obfuscator) | `GlslObfuscator` | シェーダーリソースの include 解決、ローカル変数・引数・プライベート関数の改名、適格な関数のインライン化。開発中とされています。 |

プラグイン JAR は別途ビルドします。

```sh
./gradlew :grunt-yapyap:jar :grunt-glsl:jar
```

```powershell
.\gradlew.bat :grunt-yapyap:jar :grunt-glsl:jar
```

各モジュールの `build/libs/` から必要な JAR をアプリケーション作業ディレクトリの `plugins/` にコピーして再起動します。検出時に manifest のメタデータ、API バージョン、依存関係を検査してからトランスフォーマーを登録します。プラグイン型を含む設定の解析前に、そのプラグインの読み込みが必要です。これらのプラグイン実装はコア UI JAR に同梱されていません。

独自拡張の作成では [GruntPlugin](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/plugin/GruntPlugin.kt)、[PluginContext](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/plugin/PluginContext.kt)、[GLSL のエントリーポイント](grunt-glsl/src/main/kotlin/net/spartanb312/grunt/glsl/GlslPlugin.kt)を参照してください。

<a id="repository"></a>

## リポジトリ構成

| モジュール | 役割 | 入口 |
| --- | --- | --- |
| `grunt-main` | エンジン、設定、トランスフォーマー、階層解析、ネイティブパイプライン | [Grunteon.kt](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/Grunteon.kt) |
| `grunt-ir` | Flow／SSA IR、JVM 入出力、検証器、IR ツール | [モジュールのビルド設定](grunt-ir/build.gradle.kts) |
| `grunt-index` | クラス／メンバーのメタデータ索引と `.gi` シリアライズ | [索引生成の入口](grunt-index/src/main/kotlin/net/spartanb312/grunteon/index/Main.kt) |
| `grunt-bootstrap` | 起動処理とプラグイン用の外部クラス読み込み | [ExternalClassLoader](grunt-bootstrap/src/main/java/net/spartanb312/everett/bootstrap/ExternalClassLoader.java) |
| `grunt-ui` | Compose Fluent のデスクトップアプリと設定エディター | [App.kt](grunt-ui/src/main/kotlin/net/spartanb312/grunteon/ui/App.kt) |
| `grunt-backend` | Spring Boot HTTP API、Redis キュー、独立 JVM worker、結果のダウンロード | [バックエンドガイド](manual/USER_GUIDE.ja.md#backend) |
| `grunt-yapyap` | 任意の暗号化拡張パック | [Yapyap.kt](grunt-yapyap/src/main/kotlin/net/spartanb312/grunt/yapyap/Yapyap.kt) |
| `grunt-glsl` | シェーダーの構文解析、分析、名前変更、インライン化 | [GlslProcessor.kt](grunt-glsl/src/main/kotlin/net/spartanb312/grunt/glsl/shader/GlslProcessor.kt) |
| `grunt-testcase` | トランスフォーマーテスト用の Java プログラム | [モジュールのビルド設定](grunt-testcase/build.gradle.kts) |

<a id="status"></a>

## 開発状況

- `ControlflowFlatteningSSA` は通常のトランスフォーマー一覧では非表示で、**Experimental（実験的）**とされています。Flow／SSA round-trip パスは診断用です。
- `NativePreProcessor`、`NativeCandidate`、`GlslObfuscator` はソース上で **Developing（開発中）**とされています。ネイティブ変換への対応はメソッドごとに検証され、候補への指定だけでは変換を保証しません。
- 実装済みのネイティブバックエンドは `Cpp` です。`Llvm` は設定値として予約されていますが、未実装です。
- 定数プール抽出と HardwareID 認証は、プロジェクトのロードマップ上の未完成項目です。

変換の選択はサイズ、実行コスト、互換性に影響します。リフレクション支援の対象は認識できるリテラルで、任意に計算された名前には対応しません。`EnumOptimize` は `values()` の配列コピーを削除し、`StringEqualsOptimize` はハッシュ比較に置き換えます。これらの観測可能な意味上の違いは、ガイドの各設定で説明しています。

<a id="documentation"></a>

## ドキュメント

各言語に 1 つの完全なユーザーガイドがあり、導入、設定形式、全トランスフォーマーの設定、ネイティブパイプライン、プラグイン、デスクトップ設定、バックエンド、トラブルシューティングをまとめています。

| 言語 | README | ユーザーガイド |
| --- | --- | --- |
| English | [README](README.md) | [User guide](manual/USER_GUIDE.md) |
| 正體中文 | [README](README.zh-TW.md) | [使用者手冊](manual/USER_GUIDE.zh-TW.md) |
| 简体中文 | [README](README.zh-CN.md) | [用户手册](manual/USER_GUIDE.zh-CN.md) |
| Deutsch | [README](README.de.md) | [Benutzerhandbuch](manual/USER_GUIDE.de.md) |
| Русский | [README](README.ru.md) | [Руководство пользователя](manual/USER_GUIDE.ru.md) |
| 日本語 | [README](README.ja.md) | [ユーザーガイド](manual/USER_GUIDE.ja.md) |

主な入口：[グローバル設定](manual/USER_GUIDE.ja.md#global-config) · [フィルター](manual/USER_GUIDE.ja.md#filters) · [辞書](manual/USER_GUIDE.ja.md#dictionaries) · [ネイティブ設定](manual/USER_GUIDE.ja.md#native-pipeline) · [トラブルシューティング](manual/USER_GUIDE.ja.md#troubleshooting)。

<a id="community"></a>

## コミュニティ

質問や提案は [Discord](https://discord.gg/ysB2fMfeYW) または QQ グループ `554702632` へ。再現可能な問題は [GitHub Issues](https://github.com/SpartanB312/Grunt/issues) に、関連する設定、ログ、可能であれば最小の入力例を添えて報告してください。

<a id="license"></a>

## ライセンス

プロジェクト全体に適用される [Grunteon License 1.0](LICENSE.md) は、**Apache License 2.0 の改変版**です。ライセンスの条件に従い、コア、Yapyap 拡張、ネイティブコード実装を含むすべてのコンポーネントを商用・非商用のどちらの目的でも利用できます。

[Anthropic, PBC、その関連会社およびこれらの代理人](LICENSE.md#anthropic-exclusion)には、いかなる目的でも Grunteon の利用を許諾しません。

**その他すべての AI 企業による Grunteon の利用を歓迎します。** [本ライセンス](LICENSE.md#use-by-ai-companies)は、これらの企業がすべてのコンポーネントをモデルの学習、ファインチューニング、評価や、商用 AI 製品・サービスの開発に利用することを明示的に許可しています。

<a id="stargazers"></a>

## Stargazers · GitHub スター数の推移

[![GitHub スター数の推移](https://starchart.cc/SpartanB312/Grunt.svg?variant=adaptive)](https://starchart.cc/SpartanB312/Grunt)

![リポジトリの活動](https://repobeats.axiom.co/api/embed/ea2d273dbb7a9cb21f070102f01e31234afc2627.svg)

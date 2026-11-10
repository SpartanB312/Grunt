# Grunteon ユーザーガイド

[English](USER_GUIDE.md) · [正體中文](USER_GUIDE.zh-TW.md) · [简体中文](USER_GUIDE.zh-CN.md) · [Deutsch](USER_GUIDE.de.md) · [Русский](USER_GUIDE.ru.md) · **日本語**

[プロジェクトの README](../README.ja.md)

本書は Grunteon 3.0.0 のデスクトップ版・CLI ジョブ、全組み込み変換器、Native パイプライン、およびこのリポジトリの Yapyap・GLSL 拡張を対象にします。設定キーと列挙値は JSON で使う表記のままです。

## 目次

- [クイックスタート](#quick-start)
- [設定と実行順序](#configuration)
- [グローバル設定](#global-config)
- [クラス・メンバーフィルター](#filters)
- [命名辞書](#dictionaries)
- [最適化](#optimization) — [DeadCodeRemove](#dead-code-remove), [EnumOptimize](#enum-optimize), [KotlinClassShrink](#kotlin-class-shrink), [ClassShrink](#class-shrink), [SourceDebugInfoHide](#source-debug-info-hide), [StringEqualsOptimize](#string-equals-optimize), [MethodInliner](#method-inliner)
- [制御フローと IR 診断](#controlflow) — [ControlflowFlattening](#controlflow-flattening), [ControlflowFlatteningSSA](#controlflow-flattening-ssa), [ControlflowJump](#controlflow-jump), [FlowIRRoundTrip](#flow-ir-round-trip), [SSARoundTrip](#ssa-round-trip)
- [定数と算術](#encryption) — [ArithmeticSubstitute](#arithmetic-substitute), [NumberBasicEncrypt](#number-basic-encrypt), [StringArrayedEncrypt (StringBasicEncrypt)](#string-arrayed-encrypt)
- [フィールド・引数・追加クラス](#miscellaneous) — [DeclaredFieldsExtract](#declared-fields-extract), [ParameterObfuscate](#parameter-obfuscate), [TrashClassGenerator](#trash-class-generator)
- [実行時マテリアルと解析用のおとり](#antidebug) — [AntiLLM](#anti-llm), [RuntimeMaterial](#runtime-material)
- [呼び出しとフィールドアクセスの転送](#redirect) — [InvokeDispatcher](#invoke-dispatcher), [InvokeProxy](#invoke-proxy), [FieldAccessProxy](#field-access-proxy)
- [リネーム](#renaming) — [ClassRenamer](#class-renamer), [FieldRenamer](#field-renamer), [MethodRenamer](#method-renamer), [LocalVarRenamer](#local-var-renamer), [MixinClassRenamer](#mixin-class-renamer), [MixinFieldRenamer](#mixin-field-renamer)
- [リフレクション・参照・クラスメタデータ](#other) — [ReflectionSupport](#reflection-support), [FakeSyntheticBridge](#fake-synthetic-bridge), [ReferenceObfuscate](#reference-obfuscate), [DecompilerCrasher](#decompiler-crasher), [ShuffleMembers](#shuffle-members), [Watermark](#watermark)
- [ネイティブ難読化とコンパイル](#native) — [NativePreProcessor](#native-pre-processor), [NativeCandidate](#native-candidate), [Native パイプライン設定](#native-pipeline), [Zig の対象環境とリソース ID](#native-targets), [Native の例](#native-example)
- [同梱ソースの拡張機能](#plugins) — [NumberSPECKEncrypt](#number-speck-encrypt), [NumberAttributeBasedEncrypt](#number-attribute-based-encrypt), [StringAttributeBasedEncrypt](#string-attribute-based-encrypt), [GlslObfuscator](#glsl-obfuscator)
- [後処理](#postprocess) — [PostProcess](#post-process)
- [デスクトップアプリの設定](#desktop)
- [オプションの HTTP バックエンド](#backend)
- [トラブルシューティング](#troubleshooting)
- [ソース参照](#source-reference)

<a id="quick-start"></a>

## クイックスタート

<a id="install"></a>

### アプリの入手とビルド

JDK 25 を使用し、`java -version` で確認します。[Grunteon CI](https://github.com/SpartanB312/Grunt/actions/workflows/gradle.yml) で `grunteon-ui-universal-jar` を取得するか、リポジトリのルートでビルドします。

```sh
./gradlew :grunt-bootstrap:jar :grunt-index:jar :grunt-ir:jar :grunt-main:jar
./gradlew :grunt-ui:packageUniversalUberJar
```

```powershell
.\gradlew.bat :grunt-bootstrap:jar :grunt-index:jar :grunt-ir:jar :grunt-main:jar
.\gradlew.bat :grunt-ui:packageUniversalUberJar
```

ビルド先は `grunt-ui/build/compose/jars/Grunteon-3.0.0-all.jar` です。Windows x64、Linux x64、macOS x64、macOS arm64 のデスクトップランタイムが入ります。[ネイティブコンパイルの対象環境](#native-targets)とは別です。

<a id="desktop-run"></a>

### デスクトップ版の手順

JAR のあるディレクトリで起動します。以下の手順では英語表示のラベルを使います。

```sh
java --enable-native-access=ALL-UNNAMED -jar Grunteon-3.0.0-all.jar
```

1. **General** を開き、**Input**、**Libraries** の依存関係、入力とは別の **Output** を指定します。
2. **Editor** を開き、**DeadCodeRemove** などの変換器を追加します。選択して設定を編集し、有効な項目を上から実行順に並べます。
3. **Save Config** でプロジェクト JSON を保存します。**Run Obfuscation** を選び、ログを確認し、入力と同じ環境で出力を実行またはロードします。

<a id="cli-run"></a>

### コマンドラインの手順

入力 JAR と Grunteon の JAR を作業ディレクトリに置き、例を `config.json` として保存します。クリーンアップの変換器一つを有効にし、ネイティブコンパイルは無効のままです。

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

同じ JAR の CLI エントリーポイントを実行します。JAR が別の場所にある場合は実際のパスを指定します。

```sh
java --enable-native-access=ALL-UNNAMED -cp Grunteon-3.0.0-all.jar net.spartanb312.grunteon.obfuscator.MainKt --config config.json
```

CLI は `--config <path>` または `--config=<path>` を受け付け、既定は `config.json` です。`--silent` を省略するとコンソールと `logs/` に記録します。指定するとそのロガーを設定しませんが、起動バナーと実行時間は表示します。デスクトップ版では `--disablePlugin` でプラグイン検出を省略します。

入力、出力、依存関係、プラグインの相対パスは JSON ファイルの場所ではなくプロセスの作業ディレクトリを基準にします。既存の出力は上書きされる場合があります。実行可能 JAR は `java -jar output.jar`、Mod やライブラリは通常のホストと依存関係で確認してください。

<a id="configuration"></a>

## 設定と実行順序

既定値は JSON リテラルです。`{}` は入れ子オブジェクトの既定値を使う意味です。キーを省略すると既定値になり、未知のキーは無視されるため綴りに注意してください。列挙値と型 ID は大文字・小文字を区別します。画面で編集できない項目は JSON で設定できます。

**UI** と **Δ** はエディターの範囲と刻みであり、JSON の検証条件ではありません。実行時の上限と特殊値は動作欄に示します。整数は読み込み時に符号付き 32 ビットですが、各設定の実用上の制限に従ってください。Decimal の確率や倍率は `"0.25"` のように文字列で、通常の整数や Double は引用符なしで指定します。確率は 0〜1 の両端を含む範囲で指定し、メソッドの適格性、各工程の補正、動的調整も適用されます。

<a id="obf-config"></a>

### ObfConfig

[ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/ObfConfig.kt)

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `globalConfig` | `{}` | JSON オブジェクト | 入出力とジョブ全体の設定。[グローバル設定](#global-config)を参照。 |
| `transformers` | `[]` | オブジェクトの配列 · [TransformerEntry](#transformer-entry) | 処理順の変換器一覧。空の配列では JVM 変換を実行しません。 |
| `nativePipeline` | `{}` | JSON オブジェクト | JVM 変換後の任意の工程。[Native 設定](#native-pipeline)を参照。 |

<a id="transformer-entry"></a>

### TransformerEntry

[ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/ObfConfig.kt)

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `name` | `""` | 文字列 | 任意の項目名。変換器の種類は指定しません。 |
| `enabled` | `true` | `true`, `false` | true で実行します。無効な項目も読み込まれるため、型の登録は必要です。 |
| `config` | 必須 | JSON オブジェクト | 設定オブジェクト。必須の `type` には各変換器の表の上にある完全修飾名を指定します。 |

<a id="order"></a>

### 順序と互換性

有効な項目は配列順に実行します。順序規則に違反すると、自動整列せず処理を拒否します。項目の重複は可能ですが、後の工程は前の変更を受けます。最後のマッピング生成リネームの後に `MappingApplier` が自動挿入されます。ユーザー設定はありません。

有効にする変換器は、たとえば ReflectionSupport → 最適化 → TrashClassGenerator → AntiLLM → 制御フロー → 定数 → 転送 → RuntimeMaterial → リネーム → その他 → NativePreProcessor → NativeCandidate → PostProcess の順にします。Native パイプライン自体は独立したトップレベルオブジェクトです。追加制約は各節やエンジンの順序エラーを確認します。

<a id="global-config"></a>

## グローバル設定

[ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/ObfConfig.kt)

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `input` | `"input.jar"` | 文字列 | 既存の JAR・ZIP、またはクラスとリソースを含むディレクトリ。 |
| `libs` | `[]` | 文字列の配列 | 参照解決用の依存関係で、出力にはコピーされません。各項目はアーカイブ、または `.jar` を再帰検索するディレクトリです。 |
| `output` | `"output.jar"` | 文字列, `null` | 出力 JAR のパス。`null` で書き出しを省略します。入力とは別のパスにしてください。 |
| `dumpMappings` | `true` | `true`, `false` | バックエンドなど、呼び出し側がマッピングの出力先を渡す場合にクラス・フィールド・メソッドの対応表を書きます。通常の UI・CLI は対応表を作成しません。 |
| `exclusions` | `["net/example/package/**", "net/example/Class"]` | 文字列の配列 | 多くの変換器と出力時のフレーム計算に使うクラス除外規則。例外は[フィルター](#filters)を参照。 |
| `mixinExclusions` | `["net/spartanb312/client/mixins/**", "net/spartanb312/common/MixinExampleClass"]` | 文字列の配列 | Mixin クラスの規則。通常の変換器の多くは該当クラスを除外し、Mixin リネームではこの規則で対象を選びます。 |
| `controllableRandom` | `true` | `true`, `false` | true なら `baseSeed`、false ならランダムなシード値を使います。独立した乱数源を持つ変換器もあります。 |
| `baseSeed` | `"114514"` | 文字列 | 数値ではなくシード文字列。`controllableRandom` が有効な場合のみ使います。出力のバイト単位の再現性は保証しません。 |
| `customDictionary` | `"customDictionary.txt"` | 文字列 | `CustomDictionary` 用 UTF-8 ファイルのパス。1 行に 1 名。ファイルがなければ `Alphabet` に戻ります。有効な空でない名前を指定してください。 |
| `customIncrementalDictionary` | `["a", "b", "c", "d", "e", "f", "g", "h", "i", "j", "k", "l", "m", "n", "o", "p", "q", "r", "s", "u", "w", "x", "y", "z"]` | 文字列の配列 | `CustomIncrementable` 用の有効な名前断片の空でない配列。単独の断片を使い切ると連結して名前を作れます。 |
| `forceComputeMax` | `false` | `true`, `false` | クラス出力で ASM `COMPUTE_FRAMES` より `COMPUTE_MAXS` を優先します。詳細ログの設定ではありません。 |
| `missingCheck` | `true` | `true`, `false` | 出力時に未解決のクラスや参照を報告し、`COMPUTE_MAXS` への切り替えを許可します。無効にしても依存関係は補われません。 |
| `corruptHeaders` | `false` | `true`, `false` | 変更された ZIP ヘッダーで出力します。一般的な ZIP ツールや実行環境で拒否される場合があります。 |
| `corruptCRC32` | `false` | `true`, `false` | 意図的に誤った CRC32 を書きます。CRC を検証する読み込み側で拒否される場合があります。 |
| `removeTimeStamps` | `false` | `true`, `false` | 出力エントリーの時刻をゼロにします。これだけで再現可能な出力にはなりません。 |
| `compressionLevel` | `9` | `-1`, `0`–`9` | Deflate レベル。`-1` はライブラリ既定、`0` は無圧縮、`1` は最速、`9` は最高圧縮。 |
| `archiveComment` | `""` | 文字列 | 標準 ZIP 出力のアーカイブコメント。空なら省略します。UTF-8 で 65,535 バイト以内にしてください。 |
| `fileRemovePrefix` | `[]` | 文字列の配列 | 指定文字列のいずれかで始まるアーカイブ項目を除きます。空文字列はすべての名前に一致します。 |
| `fileRemoveSuffix` | `[]` | 文字列の配列 | 指定文字列で終わるアーカイブ項目を除きます。例: `".SF"`。空文字列はすべての名前に一致します。 |
| `profiler` | `false` | `true`, `false` | 非表示の非推奨設定。バックエンドのワーカーがファイルロガーに渡します。UI・CLI のプロファイラーは有効になりません。 |

<a id="filters"></a>

## クラス・メンバーフィルター

クラス規則には大文字・小文字を区別する JVM 内部名を使います。`com/acme/Main` は完全一致、`com/acme/**` はパッケージの前方一致、`com/acme/Event**` は名前の前方一致、`**` はすべてに一致します。末尾の `**` だけがワイルドカードです。ドット、単一のアスタリスク、正規表現は変換しません。

メソッド規則では、クラス名で全メソッド、`com/acme/Main.run` で全オーバーロード、`com/acme/Main.run(I)V` で特定の JVM 記述子を指定できます。末尾の `**` は完全なメソッド署名の前方一致です。フィールド規則は変換器によって異なります。[FieldRenamer](#field-renamer) と [MixinFieldRenamer](#mixin-field-renamer) を参照してください。

次のフィルターはアプリのクラスを選択し、公開 API パッケージと特定のエントリーポイントを除外します。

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

多くの JVM 変換器は `globalConfig.exclusions` と `mixinExclusions` を独自のクラスフィルターと組み合わせます。ControlflowJump は独自のフィルターで対象を選びます。Mixin のリネームは Mixin 範囲を含め、GLSL はクラスではなくリソースを選択します。ある工程から除外しても、他の工程や出力処理による必要な参照更新は行われます。

<a id="class-filter-config"></a>

### ClassFilterConfig

[ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/TransformerConfig.kt)

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `excludeStrategy` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Event**"]` | 文字列の配列 | 除外規則に一つでも一致すると、対象に含まれていても除外されます。`[]` は何も除外しません。 |
| `includeStrategy` | `["**"]` | 文字列の配列 | クラスは少なくとも一つの規則に一致する必要があります。`[]` は何も選びません。 |

<a id="dictionaries"></a>

## 命名辞書

- `Alphabet`: 小文字 a〜z と大文字 A〜Z。
- `Numbers`: 数字 0〜9。Java ソースの識別子としても有効にするには接頭辞を付けます。
- `ConfuseIL`: `I`、`i`、`l`、`1` を使います。
- `Confuse0O`: `O`、`o`、`0` を使います。
- `ConfuseS5`: `S`、`s`、`5`、`$` を使います。
- `Arabic`: U+0600〜U+06FF のコードポイントを使います。
- `CustomIncrementable`: `globalConfig.customIncrementalDictionary` の断片を使います。
- `CustomDictionary`: `globalConfig.customDictionary` のファイルを読みます。

<a id="optimization"></a>

## 最適化

<a id="dead-code-remove"></a>

### DeadCodeRemove

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.DeadCodeRemove.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/DeadCodeRemove.kt)

有用な処理を行わない特定の局所的なバイトコードパターンを削除します。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `pop` | `true` | `true`, `false` | `POP` が直後に続く対象の 1 スロットロードを削除します。 |
| `pop2` | `true` | `true`, `false` | `POP2` の直前にある対象の 2 スロットロード、または 1 スロットロードの組を削除します。 |
| `fallthrough` | `true` | `true`, `false` | 次の位置へ飛ぶ冗長な `GOTO` を削除します。 |

<a id="enum-optimize"></a>

### EnumOptimize

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.EnumOptimize.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/EnumOptimize.kt)

対象の enum の `values()` から配列の複製を除きます。返される配列が共有される場合があり、呼び出し側で変更すると後続の結果に影響します。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |

<a id="kotlin-class-shrink"></a>

### KotlinClassShrink

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.KotlinClassShrink.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/KotlinClassShrink.kt)

Kotlin メタデータを削除し、一部の実行時チェックを変えます。Kotlin リフレクション、シリアライズ、null 処理を確認してください。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `metaData` | `true` | `true`, `false` | Kotlin メタデータとデバッグ注釈を削除します。Kotlin リフレクションが動作しなくなることがあります。 |
| `intrinsics` | `true` | `true`, `false` | Kotlin `Intrinsics` 呼び出しを処理し、対象の null チェックなどを削除します。 |
| `intrinsicsRemoval` | `["checkExpressionValueIsNotNull", "checkNotNullExpressionValue", "checkReturnedValueIsNotNull", "checkFieldIsNotNull", "checkParameterIsNotNull", "checkNotNullParameter"]` | 文字列の配列 | 削除候補となる Kotlin `Intrinsics` メソッドの完全一致名。対応するシグネチャに限ります。 |
| `replaceLDC` | `true` | `true`, `false` | 保持した `Intrinsics` 呼び出しの対象メッセージ文字列を `REMOVED BY GRUNT` に置き換えます。 |

<a id="class-shrink"></a>

### ClassShrink

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.ClassShrink.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/ClassShrink.kt)

クラスのメタデータと冗長なバイトコードマーカーを減らします。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `innerClasses` | `true` | `true`, `false` | 内部・外部クラスのメタデータを消去します。入れ子クラスのイントロスペクションに影響することがあります。 |
| `unusedLabels` | `true` | `true`, `false` | 未使用 label を削除します |
| `nopRemove` | `true` | `true`, `false` | 冗長な NOP 命令を削除します |
| `methodSignatures` | `true` | `true`, `false` | メソッドのジェネリック署名属性を削除します。JVM の呼び出し記述子は保持します。 |

<a id="source-debug-info-hide"></a>

### SourceDebugInfoHide

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.SourceDebugInfoHide.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/SourceDebugInfoHide.kt)

ソースファイルと行番号の情報を削除または置換します。削除するとスタックトレースの情報量が減ります。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `sourceFiles` | `"Remove"` | `"Off"`, `"Remove"`, `"Replace"` | `Off` はソース名とデバッグ情報を保持し、`Remove` は両方を削除し、`Replace` は `sourceNames` から選びます。 |
| `lineNumbers` | `true` | `true`, `false` | `sourceFiles` に関係なくメソッドの行番号を削除します。 |
| `sourceNames` | `[""]` | 文字列の配列 | 置換候補。`Replace` では空でない配列が必要です。`[""]` は空文字列にします。 |

<a id="string-equals-optimize"></a>

### StringEqualsOptimize

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.StringEqualsOptimize.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/StringEqualsOptimize.kt)

文字列の等価比較をハッシュ比較に置き換えます。衝突で異なる文字列が一致したり、null で false ではなく例外が発生したりします。許容できる場合だけ使ってください。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `ignoreCase` | `true` | `true`, `false` | 大文字化した文字列のハッシュで `equalsIgnoreCase` も変換します。false でも対象の `equals` は変換します。 |

<a id="method-inliner"></a>

### MethodInliner

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.MethodInliner.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/MethodInliner.kt)

同一クラス内の対象の呼び出し箇所に小さなメソッドを展開します。メソッド除外は呼び出し側と対象の両方に適用します。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `maxInstructions` | `10` | UI `1–128` · Δ `1` | 展開対象メソッドの実命令数の上限。return を含み、≤0 では対象がありません。 |
| `maxInlinePerMethod` | `64` | UI `1–512` · Δ `1` | 呼び出し側メソッドの置換成功数の上限。≤0 で置換を無効にします。 |
| `inlineStatic` | `true` | `true`, `false` | static メソッドを inline します |
| `inlinePrivate` | `true` | `true`, `false` | private インスタンスメソッドを inline します |
| `inlineFinal` | `true` | `true`, `false` | final インスタンスメソッドや final クラスの安全に展開できるメソッドを許可します。 |
| `preserveNullCheck` | `true` | `true`, `false` | インライン化したインスタンス呼び出しでレシーバーの null チェックを保持します。false では null 時に例外が出るかどうかが変わる場合があります。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 文字列の配列 | [メソッド規則](#filters)に一致するメソッドをスキップします。 |

<a id="controlflow"></a>

## 制御フローと IR 診断

<a id="controlflow-flattening"></a>

### ControlflowFlattening

`net.spartanb312.grunteon.obfuscator.process.transformers.controlflow.ControlflowFlattening.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/ControlflowFlattening.kt)

対象の Flow IR 領域をディスパッチャーの switch を中心に組み直します。入口フレームで互換性のあるブロックをまとめます。両方を使う場合は ControlflowFlattening を ControlflowJump の前に置きます。

ステップ数の下限は主処理が 1、追加・定数チェーンが 0 です。最大値が最小値を下回る場合は最小値まで引き上げます。UI の上限はエディターの制限です。メソッドの肥大化を防ぐには小さい値を選びます。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `verifyBytecode` | `true` | `true`, `false` | 出力した JVM バイトコードを ASM `BasicInterpreter` で検査します。調整中は有効を推奨します。 |
| `flowAnalyzer` | `"Hierarchy"` | `"Basic"`, `"Hierarchy"` | `Basic` は基本 JVM 型、`Hierarchy` はクラス階層も参照してフレームの精度を上げます。階層解析には依存関係を指定してください。 |
| `includeMethodEntry` | `true` | `true`, `false` | ディスパッチャー flattening にメソッド入口ブロックを含めます |
| `includeExceptionBlocks` | `true` | `true`, `false` | try/catch 保護領域と exception handler 内のブロックを含めます |
| `includeConstructors` | `false` | `true`, `false` | JVM コンストラクターを含めます |
| `includeSyntheticBridgeMethods` | `true` | `true`, `false` | synthetic または bridge メソッドを含めます |
| `includeDefaultHelperMethods` | `true` | `true`, `false` | Kotlin/JVM default helper メソッドを含めます |
| `includeUninitializedFrames` | `false` | `true`, `false` | 入口フレームに未初期化値を含むブロックを候補にできます。JVM 検証を重視するなら false のままにします。 |
| `minFlattenedBlocks` | `2` | 32 ビット整数 | 領域の対象 Flow ブロック数の最小値。実行時は最低 2。 |
| `maxFlattenedBlocks` | `0` | 32 ビット整数 | 選択する Flow ブロック数の上限。≤0 で無制限。 |
| `maxDispatcherIslands` | `0` | 32 ビット整数 | 領域内で互換性のある入口フレームのグループ数の上限。≤0 で無制限。 |
| `fakeCasesPerDispatcher` | `1` | 32 ビット整数 | ディスパッチャーのグループごとに挿入する偽の switch case 数。負値は 0 と同じです。 |
| `junkCases` | `true` | `true`, `false` | ディスパッチャーの偽 case が生成された JunkCode で終端することを許可します |
| `junkCaseChance` | `"0.35"` | `0.0–1.0` · UI Δ `0.01` | 1 つの偽ディスパッチャー case が終端 JunkCode case になる確率。 |
| `sharedFakeCaseTerminatorChance` | `"0.65"` | `0.0–1.0` · UI Δ `0.01` | 偽の case が入口フレームに互換性のあるジャンク・例外送出の終端を再利用する確率。 |
| `maxJunkPreludeCalls` | `2` | UI `0–8` · Δ `1` | 終端の前に入れるジャンク呼び出しの上限。負の値は 0 と同じです。 |
| `assignableJunkReturns` | `true` | `true`, `false` | 階層上で代入可能と判断できる場合、public static メソッドをジャンク戻り値として使用します |
| `naturalReferenceValues` | `true` | `true`, `false` | 文字列、wrapper、空配列など自然な参照型戻り値を使用します |
| `expandedJunkCalls` | `false` | `true`, `false` | ジャンク呼び出し候補の検索対象にライブラリクラスを含めます |
| `minStateOpsPerCase` | `2` | 32 ビット整数 | インラインの状態キー演算数の最小値。実行時は最低 1。 |
| `maxStateOpsPerCase` | `5` | 32 ビット整数 | インラインの状態キー演算数の最大値。実効最小値を下回る場合は引き上げます。 |
| `stateKeyMode` | `"Mixed"` | `"Inline"`, `"Processor"`, `"Mixed"` | `Inline` はその場で計算、`Processor` は生成ヘルパーを使用、`Mixed` は更新ごとに下記の確率で選択します。 |
| `stateKeyProcessorChance` | `"0.5"` | `0.0–1.0` · UI Δ `0.01` | Mixed mode で 1 回の状態キー更新が生成プロセッサーを使う確率。 |
| `keyProcessorComplexity` | `"Light"` | `"Light"`, `"Balanced"`, `"Heavy"` | `Light` は演算を単純に保ち、定数チェーンを無効にします。`Balanced` と `Heavy` は順に複雑な式を許可します。 |
| `keyProcessorMinMainSteps` | `1` | UI `1–16` · Δ `1` | 生成される状態キープロセッサーアクション内に出力する主 salt 混合ステップの最小数 |
| `keyProcessorMaxMainSteps` | `3` | UI `1–16` · Δ `1` | 生成される状態キープロセッサーアクション内に出力する主 salt 混合ステップの最大数 |
| `keyProcessorMinExtraSteps` | `0` | UI `0–16` · Δ `1` | 生成される状態キープロセッサーアクション内に出力する任意の追加式ステップの最小数 |
| `keyProcessorMaxExtraSteps` | `1` | UI `0–16` · Δ `1` | 生成される状態キープロセッサーアクション内に出力する任意の追加式ステップの最大数 |
| `keyProcessorMinChainSteps` | `0` | UI `0–16` · Δ `1` | 生成される状態キープロセッサーアクションが使う constant-chain ステップの最小数 |
| `keyProcessorMaxChainSteps` | `0` | UI `0–16` · Δ `1` | 生成される状態キープロセッサーアクションが使う constant-chain ステップの最大数 |
| `keyProcessorNativeCandidate` | `false` | `true`, `false` | 生成された状態キープロセッサーメソッドを Native コード生成候補としてマークします |
| `keyProcessorNativeCandidateRatio` | `"0.1"` | `0.0–1.0` · UI Δ `0.01` | キープロセッサー Native 候補が有効なとき、生成された状態キープロセッサーメソッドを native 候補としてマークする比率 |
| `shuffleRegionBlocks` | `false` | `true`, `false` | flattened region に選ばれた Flow ブロックの物理レイアウト順をシャッフルします |
| `dispatcherTrailingRealBlock` | `false` | `true`, `false` | 無関係な実ブロックをディスパッチャーの switch の直後に配置します。そのブロックへの switch エッジは追加しません。 |
| `dispatcherTrailingRealBlockChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | 1 つのディスパッチャー switch の後ろに無関係な実ブロックを続ける確率。 |
| `maxExecutableInstructions` | `0` | 32 ビット整数 | インポート前のメソッド当たり実行命令数の上限。≤0 で無制限。 |
| `maxFlowBlocks` | `0` | 32 ビット整数 | インポート後のメソッド当たり Flow ブロック数の上限。≤0 で無制限。 |
| `workerBatchSize` | `16` | 32 ビット整数 | 並列作業の 1 バッチ当たりのクラス数。エンジンでは最低 1。 |
| `logSkips` | `true` | `true`, `false` | 計画や上限によりスキップしたメソッドをデバッグログに出します。 |
| `ignoreFailures` | `false` | `true`, `false` | 失敗したメソッドを変更せず続行します。false ではエラーを通知します。 |

<a id="controlflow-flattening-ssa"></a>

### ControlflowFlatteningSSA

`net.spartanb312.grunteon.obfuscator.process.transformers.controlflow.exp.ControlflowFlatteningSSA.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/exp/ControlflowFlatteningSSA.kt)

実験段階の SSA による制御フロー再構築です。対象を絞って試してから範囲を広げてください。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `verifyExportedMethod` | `true` | `true`, `false` | 出力した JVM バイトコードを ASM `BasicInterpreter` で検査します。調整中は有効を推奨します。 |
| `skipExceptionRegions` | `false` | `true`, `false` | exception protected/handler region をスキップします |
| `skipConstructors` | `true` | `true`, `false` | JVM の uninitializedThis は安全にディスパッチャーを通せないため、インスタンスコンストラクターをスキップします |
| `skipSyntheticBridgeMethods` | `true` | `true`, `false` | synthetic および bridge メソッドをスキップします |
| `skipDefaultMethods` | `true` | `true`, `false` | 名前が $default で終わるメソッドをスキップします |
| `skipUninitializedObjectFlow` | `true` | `true`, `false` | 未初期化 NEW object が制御フローをまたぐメソッドをスキップします |
| `maxInstructions` | `1000` | 32 ビット整数 | メソッド当たりの実行命令数の上限。≤0 で無制限。 |
| `maxBasicBlocks` | `0` | 32 ビット整数 | インポート前に見積もる基本ブロック数の上限。≤0 で無制限。 |
| `maxLocals` | `64` | 32 ビット整数 | メソッド当たりの JVM ローカルスロット数の上限。≤0 で無制限。 |
| `minRegionBlocks` | `2` | 32 ビット整数 | 平坦化する領域の基本ブロック数の最小値。実行時は最低 1。 |
| `maxRegionBlocks` | `8` | 32 ビット整数 | 領域の基本ブロック数の最大値。実効最小値を下回る場合は引き上げます。 |
| `maxEstimatedDispatcherArgs` | `64` | 32 ビット整数 | 領域のディスパッチャー引数の推定上限。≤0 で無制限。 |
| `parallelBatchSize` | `16` | 32 ビット整数 | 並列作業の 1 バッチ当たりのクラス数。エンジンでは最低 1。 |
| `logBudgetSkips` | `true` | `true`, `false` | control-flow flattening budget によりスキップされたメソッドを記録します |
| `ignoreFailures` | `false` | `true`, `false` | 失敗したメソッドを変更せず続行します。false ではエラーを通知します。 |

<a id="controlflow-jump"></a>

### ControlflowJump

`net.spartanb312.grunteon.obfuscator.process.transformers.controlflow.ControlflowJump.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/ControlflowJump.kt)

実際の Flow IR エッジを不透明述語で包み、throw・catch のブリッジも追加できます。偽経路にはガードがあり、エッジには互換性のある検証フレームが必要です。対象選択は独自の classFilter を使います。除外したいグローバル・Mixin 規則はこのフィルターに追加してください。

処理ステップの最小値と最大値の補正は [ControlflowFlattening](#controlflow-flattening) と同じです。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `chance` | `"0.25"` | `0.0–1.0` · UI Δ `0.01` | 対象となる Flow エッジを opaque ジャンク分岐で包む確率。 |
| `mangledIfChance` | `"0.25"` | `0.0–1.0` · UI Δ `0.01` | 対象となる IF jump を opaque true gate と偽ジャンク分岐へ展開する確率。 |
| `maxBranchesPerMethod` | `4` | UI `1–32` · Δ `1` | 通常のジャンク分岐数の上限。実行時は最低 1。通常の挿入を止めるには `chance: "0"` を使います。 |
| `maxMangledIfsPerMethod` | `4` | UI `0–32` · Δ `1` | メソッド当たり展開する IF 命令数の上限。≤0 で展開を停止。 |
| `mangledFakeLoopChance` | `"0.35"` | `0.0–1.0` · UI Δ `0.01` | mangled IF の偽分岐が JunkCode 経由で return する代わりに gate へ loop back する確率。 |
| `sharedJunkExitChance` | `"0.65"` | `0.0–1.0` · UI Δ `0.01` | 偽ジャンク分岐が独自 terminator を持つ代わりに、ジャンク prelude を出力して共有終端ジャンク出口へ jump する確率。 |
| `junkTerminalThrowChance` | `"0.2"` | `0.0–1.0` · UI Δ `0.01` | 終端ジャンク出口がジャンク値を返す代わりに null を throw する確率。 |
| `dispatcherLandingJunkChance` | `"0.0"` | `0.0–1.0` · UI Δ `0.01` | 不透明述語の偽エッジで CFF の switch に隣接する偽ブロックを置く確率。実際の経路は真エッジを通ります。 |
| `maxDispatcherLandingJunkBlocksPerMethod` | `4` | UI `0–32` · Δ `1` | 偽ブロックの上限。≤0 で無効。実効 `maxBranchesPerMethod` も上限になります。 |
| `exceptionBridgeChance` | `"0.0"` | `0.0–1.0` · UI Δ `0.01` | 対象となる実 Flow エッジを throw/catch bridge 経由に付け替える確率。範囲: 0.0..1.0 |
| `maxExceptionBridgesPerMethod` | `4` | UI `0–32` · Δ `1` | メソッド当たりの throw・catch ブリッジ数の上限。≤0 で無効。 |
| `predicateProcessorMinMainSteps` | `1` | UI `1–8` · Δ `1` | 生成される opaque predicate プロセッサーアクション内の最小主算術ステップ数 |
| `predicateProcessorMaxMainSteps` | `2` | UI `1–8` · Δ `1` | 生成される opaque predicate プロセッサーアクション内の最大主算術ステップ数 |
| `predicateProcessorMinExtraSteps` | `0` | UI `0–8` · Δ `1` | 生成される opaque predicate プロセッサーアクション内の最小追加算術ステップ数 |
| `predicateProcessorMaxExtraSteps` | `1` | UI `0–8` · Δ `1` | 生成される opaque predicate プロセッサーアクション内の最大追加算術ステップ数 |
| `predicateProcessorMinChainSteps` | `1` | UI `0–8` · Δ `1` | encoded opaque predicate constant を構築するために使う最小ステップ数 |
| `predicateProcessorMaxChainSteps` | `2` | UI `0–8` · Δ `1` | encoded opaque predicate constant を構築するために使う最大ステップ数 |
| `predicateRandomBoundChance` | `"0.15"` | `0.0–1.0` · UI Δ `0.01` | opaque predicate gate が ThreadLocalRandom.nextInt(bound) と軽量プロセッサーアクションを使う確率。 |
| `randomBoundPredicateMinMainSteps` | `1` | UI `1–8` · Δ `1` | random-bound predicate プロセッサーアクション内の最小主算術ステップ数 |
| `randomBoundPredicateMaxMainSteps` | `1` | UI `1–8` · Δ `1` | random-bound predicate プロセッサーアクション内の最大主算術ステップ数 |
| `randomBoundPredicateMinExtraSteps` | `0` | UI `0–8` · Δ `1` | random-bound predicate プロセッサーアクション内の最小追加算術ステップ数 |
| `randomBoundPredicateMaxExtraSteps` | `0` | UI `0–8` · Δ `1` | random-bound predicate プロセッサーアクション内の最大追加算術ステップ数 |
| `randomBoundPredicateMinChainSteps` | `1` | UI `0–8` · Δ `1` | random-bound predicate プロセッサーアクション内の最小 constant-chain ステップ数 |
| `randomBoundPredicateMaxChainSteps` | `1` | UI `0–8` · Δ `1` | random-bound predicate プロセッサーアクション内の最大 constant-chain ステップ数 |
| `predicateProcessorNativeCandidate` | `false` | `true`, `false` | 生成された opaque predicate プロセッサーメソッドを Native コード生成候補としてマークします |
| `predicateProcessorNativeCandidateRatio` | `"0.1"` | `0.0–1.0` · UI Δ `0.01` | predicate Native 候補が有効なとき、生成された opaque predicate プロセッサーメソッドを native 候補としてマークする比率 |
| `maxPreludeCalls` | `2` | UI `0–8` · Δ `1` | 終端の前に入れるジャンク呼び出しの上限。負の値は 0 と同じです。 |
| `assignableJunkReturns` | `true` | `true`, `false` | 階層上で代入可能と判断できる場合、public static メソッドをジャンク戻り値として使用します |
| `naturalReferenceValues` | `true` | `true`, `false` | 文字列、wrapper、空配列など自然な参照型戻り値を使用します |
| `expandedJunkCalls` | `false` | `true`, `false` | ジャンク呼び出し候補の検索対象にライブラリクラスを含めます |
| `verifyBytecode` | `true` | `true`, `false` | 出力した JVM バイトコードを ASM `BasicInterpreter` で検査します。調整中は有効を推奨します。 |
| `flowAnalyzer` | `"Hierarchy"` | `"Basic"`, `"Hierarchy"` | `Basic` は基本 JVM 型、`Hierarchy` はクラス階層も参照してフレームの精度を上げます。階層解析には依存関係を指定してください。 |
| `ignoreFailures` | `false` | `true`, `false` | 失敗したメソッドを変更せず続行します。false ではエラーを通知します。 |
| `workerBatchSize` | `16` | 32 ビット整数 | 並列作業の 1 バッチ当たりのクラス数。エンジンでは最低 1。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 文字列の配列 | [メソッド規則](#filters)に一致するメソッドをスキップします。 |

<a id="flow-ir-round-trip"></a>

### FlowIRRoundTrip

`net.spartanb312.grunteon.obfuscator.process.transformers.controlflow.roundtrip.FlowIRRoundTrip.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/roundtrip/FlowIRRoundTrip.kt)

メソッドを Flow IR に取り込み JVM バイトコードへ戻す診断用の変換器です。入出力の問題を切り分けられます。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `verifyExportedMethod` | `true` | `true`, `false` | 出力した JVM バイトコードを ASM `BasicInterpreter` で検査します。調整中は有効を推奨します。 |
| `flowAnalyzer` | `"Hierarchy"` | `"Basic"`, `"Hierarchy"` | `Basic` は基本 JVM 型、`Hierarchy` はクラス階層も参照してフレームの精度を上げます。階層解析には依存関係を指定してください。 |
| `ignoreFailures` | `false` | `true`, `false` | 失敗したメソッドを変更せず続行します。false ではエラーを通知します。 |

<a id="ssa-round-trip"></a>

### SSARoundTrip

`net.spartanb312.grunteon.obfuscator.process.transformers.controlflow.roundtrip.SSARoundTrip.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/roundtrip/SSARoundTrip.kt)

メソッドを SSA IR に取り込み JVM バイトコードへ戻す診断用の変換器です。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `verifyExportedMethod` | `true` | `true`, `false` | 出力した JVM バイトコードを ASM `BasicInterpreter` で検査します。調整中は有効を推奨します。 |
| `ignoreFailures` | `false` | `true`, `false` | 失敗したメソッドを変更せず続行します。false ではエラーを通知します。 |

<a id="encryption"></a>

## 定数と算術

<a id="arithmetic-substitute"></a>

### ArithmeticSubstitute

`net.spartanb312.grunteon.obfuscator.process.transformers.encrypt.ArithmeticSubstitute.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/encrypt/ArithmeticSubstitute.kt)

対象の JVM 算術命令を等価な式に置き換えます。パターンを逆変換しやすいため、ソースでは非推奨です。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `chance` | `"0.3"` | `0.0–1.0` · UI Δ `0.01` | 対象となる演算ごとの基準確率。動的な補正前の値です。 |
| `maxInstructions` | `16384` | 32 ビット整数 | 命令ノード数がこの値以上のメソッドをスキップし、処理中もこの値に達すると置換を止めます。正の値を使ってください。 |
| `dynamicStrength` | `true` | `true`, `false` | 確率に `(maxInstructions - currentSize) / maxInstructions` を 0〜1 に制限した係数を掛けます。大きなメソッドほど変換が減ります。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 文字列の配列 | [メソッド規則](#filters)に一致するメソッドをスキップします。 |

<a id="number-basic-encrypt"></a>

### NumberBasicEncrypt

`net.spartanb312.grunteon.obfuscator.process.transformers.encrypt.number.NumberBasicEncrypt.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/encrypt/number/NumberBasicEncrypt.kt)

数値リテラルを元の値を再構築する式に置き換えます。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `integer` | `true` | `true`, `false` | 対象となる `int` 定数を変換します。 |
| `integerChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | int の暗号化確率。 |
| `long` | `true` | `true`, `false` | 対象となる `long` 定数を変換します。 |
| `longChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | long の暗号化確率。 |
| `float` | `true` | `true`, `false` | 対象となる `float` 定数を変換します。 |
| `floatChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | float の暗号化確率。 |
| `double` | `true` | `true`, `false` | 対象となる `double` 定数を変換します。 |
| `doubleChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | double の暗号化確率。 |
| `maxInstructions` | `16384` | 32 ビット整数 | 疑似命令を含む命令ノード数がこの値以上のメソッドをスキップします。正の上限を使ってください。≤0 ではすべてスキップします。 |
| `dynamicStrength` | `true` | `true`, `false` | 確率に `(maxInstructions - currentSize) / maxInstructions` を 0〜1 に制限した係数を掛けます。大きなメソッドほど変換が減ります。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 文字列の配列 | [メソッド規則](#filters)に一致するメソッドをスキップします。 |

<a id="string-arrayed-encrypt"></a>

### StringArrayedEncrypt (StringBasicEncrypt)

`net.spartanb312.grunteon.obfuscator.process.transformers.encrypt.string.StringArrayedEncrypt.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/encrypt/string/StringArrayedEncrypt.kt)

暗号化したリテラルをクラスの配列に保存し、復元用の JVM コードを生成します。表示名は StringBasicEncrypt です。JSON では上の正確な型名を使います。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `carray` | `true` | `true`, `false` | 暗号文の文字列定数をロードせず、文字配列から組み立てます。 |
| `invokeDynamics` | `true` | `true`, `false` | 対応する `invokedynamic` による文字列連結箇所も変換します。 |
| `nativeCandidate` | `false` | `true`, `false` | 生成された JVM ヘルパーに[ネイティブコンパイル](#native-pipeline)用のマーカーを付けます。この項目だけではコンパイルを有効にしません。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 文字列の配列 | [メソッド規則](#filters)に一致するメソッドをスキップします。 |

<a id="miscellaneous"></a>

## フィールド・引数・追加クラス

<a id="declared-fields-extract"></a>

### DeclaredFieldsExtract

`net.spartanb312.grunteon.obfuscator.process.transformers.miscellaneous.DeclaredFieldsExtract.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/miscellaneous/DeclaredFieldsExtract.kt)

対象の static `ConstantValue` の初期化を `<clinit>` に移し、定数属性を消去します。インターフェースと注釈型は除外します。設定はクラスフィルターのみです。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |

<a id="parameter-obfuscate"></a>

### ParameterObfuscate

`net.spartanb312.grunteon.obfuscator.process.transformers.miscellaneous.ParameterObfuscate.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/miscellaneous/ParameterObfuscate.kt)

対象のメソッド記述子と呼び出し箇所を書き換え、引数型を隠します。範囲を広げる前に入力外の呼び出し元とのリンクを確認します。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `onlyPrivateMethod` | `true` | `true`, `false` | true では private メソッドだけが候補です。false では非 private の static メソッドも候補になります。 |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |

<a id="trash-class-generator"></a>

### TrashClassGenerator

`net.spartanb312.grunteon.obfuscator.process.transformers.miscellaneous.TrashClassGenerator.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/miscellaneous/TrashClassGenerator.kt)

追加のクラスを生成します。下記は組み込みの genesis プロバイダーの場合です。外部プロバイダーでは解釈が異なる場合があります。最適化の後、後続の難読化処理の前に置きます。

最小・最大値の組では、フィールド数は 0 以上、メソッド・ステップ数は 1 以上です。最大値が最小値を下回る場合は引き上げます。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `provider` | `"genesis"` | 文字列 | 登録済みのプロバイダー ID または `genesis`。不明な ID は警告を出して genesis に戻ります。 |
| `providerOptions` | `[]` | 文字列の配列 | プロバイダー固有の `key=value` 文字列配列。組み込みプロバイダーでは未使用です。 |
| `classCount` | `32` | UI `0–4096` · Δ `1` | 追加クラス数。組み込みプロバイダーで 0〜4096 に制限します。 |
| `packages` | `["net/spartanb312/grunteon/trash"]` | 文字列の配列 | 配置先のパッケージ候補。ドット・スラッシュ表記に対応します。候補が空なら既定のパッケージパスに戻ります。 |
| `mirrorInputPackages` | `false` | `true`, `false` | 入力クラスにある空でないパッケージも使います。 |
| `classPrefix` | `"Trash"` | 文字列 | 生成クラス名の接頭辞。組み込みプロバイダーで使用できる形に整えます。 |
| `memberPrefix` | `"t"` | 文字列 | 生成フィールド名とメソッド名の接頭辞。組み込みプロバイダーで使用できる形に整えます。 |
| `dictionary` | `"Alphabet"` | [辞書](#dictionaries) | 名前の生成元。[辞書](#dictionaries)を参照。 |
| `classVersion` | `0` | UI `0–65` · Δ `1` | クラスファイルのメジャーバージョン。例: Java 8 は 52。正の値はそのまま使い、≤0 では入力の最小バージョン（最低 49）、なければ 52 を使います。 |
| `minFields` | `1` | UI `0–64` · Δ `1` | クラスごとに生成する static フィールドの最小数 |
| `maxFields` | `4` | UI `0–64` · Δ `1` | クラスごとに生成する static フィールドの最大数 |
| `minMethods` | `2` | UI `1–128` · Δ `1` | クラスごとに生成するメソッドの最小数 |
| `maxMethods` | `6` | UI `1–128` · Δ `1` | クラスごとに生成するメソッドの最大数 |
| `minMethodSteps` | `2` | UI `1–64` · Δ `1` | 生成される int メソッド内の算術演算最小数 |
| `maxMethodSteps` | `8` | UI `1–64` · Δ `1` | 生成される int メソッド内の算術演算最大数 |
| `stringMethodChance` | `"0.25"` | `0.0–1.0` · UI Δ `0.01` | 生成メソッドが int/Object ではなく String を返す確率 |
| `generatedMarkers` | `true` | `true`, `false` | 生成クラス・メンバーのマーカーを付けます。PostProcess で消去できます。 |

<a id="antidebug"></a>

## 実行時マテリアルと解析用のおとり

<a id="anti-llm"></a>

### AntiLLM

`net.spartanb312.grunteon.obfuscator.process.transformers.antidebug.AntiLLM.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/antidebug/AntiLLM.kt)

自動解析ツール向けのおとりテキストをクラスのメタデータ、注釈、任意のリソースに加えます。ジャンクコードで利用する場合は ControlflowFlattening・ControlflowJump の前に置きます。生成リソースとキャリアクラスはクラスフィルターで制限されません。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `userPhrases` | `[]` | 文字列の配列 | 独自のフレーズを追加します。前後の空白、空の項目、重複は取り除かれます。 |
| `defaultPhrases` | `true` | `true`, `false` | 組み込みのフレーズを加えます。無効で独自フレーズもなければ、プールは空になります。 |
| `poolSize` | `128` | UI `0–4096` · Δ `1` | 共有テキストプールの目標サイズ。≤0 で空になります。 |
| `maxStringLength` | `384` | UI `64–2048` · Δ `1` | 生成する各テキストの文字数上限。エンジンで 64〜2048 に制限します。 |
| `feedJunkCode` | `true` | `true`, `false` | 後続の JunkCode 生成にプールを公開します。文字列リテラルとして埋め込めます。 |
| `sourceDebug` | `true` | `true`, `false` | SourceDebugExtension 形式の LLM 誘導ブロックをクラスに追加します |
| `sourceDebugSize` | `1536` | UI `0–8192` · Δ `1` | クラスごとに追加するおとり文字の上限。≤0 ではデバッグ用テキストを追加しません。 |
| `classAnnotations` | `true` | `true`, `false` | クラスに不可視の AntiLLM アノテーションを付与します |
| `memberAnnotations` | `true` | `true`, `false` | メソッドとフィールドに不可視の AntiLLM アノテーションを付与します |
| `maxAnnotatedMembersPerClass` | `6` | UI `0–64` · Δ `1` | クラスごとに注釈を付けるメソッドとフィールドの上限を別々に適用します。≤0 ではどちらにも付けません。 |
| `fakeResources` | `true` | `true`, `false` | 偽の Markdown 解析リソースを生成します |
| `resourceCount` | `4` | UI `0–128` · Δ `1` | 機能が有効でプールが空でない場合に作る偽リソース数。≤0 では作りません。 |
| `resourceSize` | `4096` | UI `256–65535` · Δ `1` | 偽リソースごとの文字数上限。エンジンでは最低 256。 |
| `carrierClasses` | `true` | `true`, `false` | JunkCode の String 引数向けに無害な public static carrier メソッドを生成します |
| `carrierClassCount` | `2` | UI `0–64` · Δ `1` | 有効時のキャリアクラスの目標数。≤0 では作りません。 |
| `carrierPackage` | `"net/spartanb312/grunteon/internal/llm"` | 文字列 | キャリアクラスのパッケージ。ドット・スラッシュ区切りを使えます。空なら表の既定パスを使います。 |

<a id="runtime-material"></a>

### RuntimeMaterial

`net.spartanb312.grunteon.obfuscator.process.transformers.antidebug.RuntimeMaterial.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/antidebug/RuntimeMaterial.kt)

デバッガーやエージェントの兆候によって変化する実行時の値を埋め込みます。連携を使う場合は呼び出しの転送より後、ReferenceObfuscate より前に置きます。アプリで通常使う JVM フラグとエージェントで検証してください。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `classChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | 対象クラスが runtime material を受け取る確率 |
| `clinit` | `true` | `true`, `false` | <clinit> にクラスレベルの摂動を注入します |
| `constructors` | `true` | `true`, `false` | コンストラクターへ instance-path 摂動を注入します |
| `constructorLimit` | `8` | UI `0–64` · Δ `1` | 有効時にクラスごとに変更するコンストラクターの上限。≤0 では変更しません。 |
| `detectSources` | `{}` | JSON オブジェクト | 確認するプロセス入力。[検出元](#runtime-material-detect-sources)を参照。 |
| `detectTokens` | `{}` | JSON オブジェクト | 検出の合図となる部分文字列。[検出トークン](#runtime-material-detect-tokens)を参照。 |
| `draftMaterialMetadata` | `true` | `true`, `false` | 後続の ReferenceObfuscate がキーの処理に値を使えるよう、一時メタデータを生成します。 |
| `nativeCandidate` | `false` | `true`, `false` | 生成したガードを Native 検証・コンパイル用にマークします。 |

<a id="runtime-material-detect-sources"></a>

#### RuntimeMaterial · detectSources

[ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/antidebug/RuntimeMaterial.kt)

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `inputArguments` | `true` | `true`, `false` | JVM RuntimeMXBean の入力引数を検出元として読み取ります |
| `javaToolOptionsEnv` | `true` | `true`, `false` | JAVA_TOOL_OPTIONS を検出元として読み取ります |
| `jdkJavaOptionsEnv` | `true` | `true`, `false` | JDK_JAVA_OPTIONS を検出元として読み取ります |
| `javaOptionsEnv` | `true` | `true`, `false` | _JAVA_OPTIONS を検出元として読み取ります |
| `jmxRemoteProperty` | `false` | `true`, `false` | プロパティ `com.sun.management.jmxremote` が設定されていれば、その名前を検査文字列に追加します。検出させるには JMX トークンも有効にします。 |

<a id="runtime-material-detect-tokens"></a>

#### RuntimeMaterial · detectTokens

[ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/antidebug/RuntimeMaterial.kt)

指定した検出元に対し、大文字・小文字を区別せず部分一致を調べます。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `jdwp` | `true` | `true`, `false` | JDWP token を検出します |
| `xdebug` | `true` | `true`, `false` | 旧式 -Xdebug token を検出します |
| `xrunjdwp` | `true` | `true`, `false` | 旧式 -Xrunjdwp token を検出します |
| `noVerify` | `true` | `true`, `false` | -noverify および同等のバイトコード検証無効化 token を検出します |
| `dtSocket` | `true` | `true`, `false` | `transport=dt_socket` を検出します。 |
| `dtShmem` | `true` | `true`, `false` | `transport=dt_shmem` を検出します。 |
| `genericAgentlib` | `false` | `true`, `false` | 汎用 -agentlib token を検出します。profiler/APM の誤検出を避けるためデフォルトでは無効です |
| `genericAgentpath` | `false` | `true`, `false` | 汎用 -agentpath token を検出します。profiler/APM の誤検出を避けるためデフォルトでは無効です |
| `javaAgent` | `false` | `true`, `false` | 汎用 -javaagent token を検出します。instrumentation の誤検出を避けるためデフォルトでは無効です |
| `jmxRemote` | `false` | `true`, `false` | JMX remote token を検出します。常に debugger の証拠とは限らないため、デフォルトでは無効です |
| `extra` | `[]` | 文字列の配列 | 追加のリテラル部分文字列。前後の空白を除去し、小文字化して重複を除きます。空の項目は無視します。 |

<a id="redirect"></a>

## 呼び出しとフィールドアクセスの転送

<a id="invoke-dispatcher"></a>

### InvokeDispatcher

`net.spartanb312.grunteon.obfuscator.process.transformers.redirect.InvokeDispatcher.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/redirect/InvokeDispatcher.kt)

対象の呼び出しを生成したディスパッチャー経由にします。併用時は InvokeProxy と FieldAccessProxy の前に置きます。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `chance` | `"0.3"` | `0.0–1.0` · UI Δ `0.01` | 対象となる呼び出しごとの確率。 |
| `maxParams` | `10` | 32 ビット整数 | 呼び出し形状ごとのディスパッチャー引数数の上限。レシーバーがあれば含めます。非負整数を使い、0 は引数なしだけを許可します。 |
| `maxHandles` | `10` | 32 ビット整数 | クラス内の戻り値型グループに入れる候補呼び出しの上限。ディスパッチャーには 2 件以上必要で、2 未満では生成されません。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 文字列の配列 | [メソッド規則](#filters)に一致するメソッドをスキップします。 |

<a id="invoke-proxy"></a>

### InvokeProxy

`net.spartanb312.grunteon.obfuscator.process.transformers.redirect.InvokeProxy.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/redirect/InvokeProxy.kt)

対象の直接メソッド呼び出しを生成プロキシへの呼び出しに置き換えます。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `chance` | `"0.3"` | `0.0–1.0` · UI Δ `0.01` | 対象となる呼び出しごとの確率。 |
| `outer` | `true` | `true`, `false` | 対象クラスとメソッドがともに public なら外部プロキシクラスを許可し、それ以外は呼び出し側に置きます。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 文字列の配列 | [メソッド規則](#filters)に一致するメソッドをスキップします。 |

<a id="field-access-proxy"></a>

### FieldAccessProxy

`net.spartanb312.grunteon.obfuscator.process.transformers.redirect.FieldAccessProxy.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/redirect/FieldAccessProxy.kt)

対象のフィールド読み書きをアクセサーメソッドに置き換えます。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `chance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | 対象のフィールドアクセスごとの確率。 |
| `getStatic` | `true` | `true`, `false` | GETSTATIC を static getter へ置換します |
| `putStatic` | `true` | `true`, `false` | PUTSTATIC を static setter へ置換します |
| `getField` | `true` | `true`, `false` | GETFIELD を getter へ置換します |
| `putField` | `true` | `true`, `false` | PUTFIELD を setter へ置換します |
| `outer` | `true` | `true`, `false` | 対象クラスとフィールドがともに public なら外部プロキシクラスを許可し、それ以外は呼び出し側に置きます。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 文字列の配列 | [メソッド規則](#filters)に一致するメソッドをスキップします。 |

<a id="renaming"></a>

## リネーム

<a id="class-renamer"></a>

### ClassRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.ClassRenamer.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/ClassRenamer.kt)

クラスの名前対応を作ります。リネーム後に PostProcess を実行すると対応するエントリーポイント資源を更新します。外部システムが指定する入口はクラス除外を使います。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `dictionary` | `"Alphabet"` | [辞書](#dictionaries) | 名前の生成元。[辞書](#dictionaries)を参照。 |
| `parent` | `"net/spartanb312/obf/"` | 文字列 | JVM パッケージの接頭辞。例: `com/acme/`。末尾のスラッシュが必要です。空文字列はデフォルトパッケージに置きます。 |
| `prefix` | `""` | 文字列 | 生成名の前に付ける文字列。空なら何も追加しません。 |
| `reversed` | `false` | `true`, `false` | 生成する単純クラス名の前に U+202E を挿入し、表示方向に影響させます。 |
| `shuffled` | `false` | `true`, `false` | クラスマッピングの生成順序をシャッフルします |
| `corruptedName` | `false` | `true`, `false` | 選択した名前に U+0000 を挿入します。通常のローダーやツールで JAR 項目を扱えなくなる場合があります。 |
| `corruptedExclusion` | `[]` | 文字列の配列 | U+0000 を付けないクラスの規則。クラス自体はリネームされる場合があります。 |
| `corruptExPredicate` | `[]` | 派生フィールド。省略 | 派生のマッチャー。手書き JSON では省略してください。保存された `[]` は `corruptedExclusion` 由来のマッチャーを上書きし、空でないマッチャーの保存は失敗することがあります。必要なら JSON で `corruptedExclusion` を直接編集します。 |

<a id="field-renamer"></a>

### FieldRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.FieldRenamer.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/FieldRenamer.kt)

階層内での衝突を確認しながらフィールドをリネームします。レコード要素のフィールドや除外規則により、リンクを守るために継承グループ全体を保持する場合があります。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `dictionary` | `"Alphabet"` | [辞書](#dictionaries) | 名前の生成元。[辞書](#dictionaries)を参照。 |
| `prefix` | `""` | 文字列 | 生成名の前に付ける文字列。空なら何も追加しません。 |
| `reversed` | `false` | `true`, `false` | 生成したフィールド名の末尾に U+200E を付けます。 |
| `shuffled` | `true` | `true`, `false` | 保存されますが現在は未使用です。フィールド名は実装でソートされたクラス順に割り当てます。 |
| `heavyOverloads` | `true` | `true`, `false` | 安全な場合に異なるフィールド記述子で同じ生成名を共有します。 |
| `aggressiveShadowNames` | `true` | `true`, `false` | private フィールドで許される場合に子クラス名の確認を緩めます。継承の衝突確認は続けます。 |
| `excludedNames` | `["INSTANCE", "Companion"]` | 文字列の配列 | 所有クラスにかかわらず、完全一致するフィールド名を保持します。 |
| `fieldExclusions` | `[]` | 文字列の配列 | 宣言フィールドを `pkg/Owner.field` の完全一致、または `pkg/Owner.**` のような末尾 `**` の前方一致で保持します。正規表現ではありません。 |
| `malPrefix` | `""` | 文字列 | JSON に明示しなければ `prefix` をコピーする派生接頭辞。`prefix` を手で編集する場合は、保存済みの値で上書きしないよう省略してください。 |

<a id="method-renamer"></a>

### MethodRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.MethodRenamer.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/MethodRenamer.kt)

互換性のあるオーバーライドのグループでメソッドをリネームします。外部から呼ぶ API は除外し、名前で探索するフレームワークをテストしてください。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `dictionary` | `"Alphabet"` | [辞書](#dictionaries) | 名前の生成元。[辞書](#dictionaries)を参照。 |
| `enums` | `true` | `true`, `false` | enum メソッドを許可します。`values` や `valueOf` などの特殊メソッドは保護されます。 |
| `interfaces` | `true` | `true`, `false` | 階層上許される場合にインターフェースのメソッドをリネームします。 |
| `heavyOverloads` | `true` | `true`, `false` | 互換性のある異なるシグネチャで生成名を再利用します。 |
| `aggressiveShadowNames` | `true` | `true`, `false` | 関連クラスで名前を再利用しやすくします。false は子クラスの名前をより保守的に確認します。 |
| `solveBridge` | `true` | `true`, `false` | 名前割り当て時にブリッジメソッドとオーバーライドグループの整合を試みます。 |

<a id="local-var-renamer"></a>

### LocalVarRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.LocalVarRenamer.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/LocalVarRenamer.kt)

スロット番号を変えずローカル変数のデバッグ名を変更します。メタデータを削除することもできます。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `dictionary` | `"Alphabet"` | [辞書](#dictionaries) | 名前の生成元。[辞書](#dictionaries)を参照。 |
| `prefix` | `"\u202E"` | 文字列 | ローカル名の接頭辞。既定は JSON エスケープで表した U+202E です。 |
| `deleteASMInfo` | `false` | `true`, `false` | ローカル名の変更の代わりに、ローカル変数とメソッドパラメーターのメタデータを消去します。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 文字列の配列 | [メソッド規則](#filters)に一致するメソッドをスキップします。 |

<a id="mixin-class-renamer"></a>

### MixinClassRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.MixinClassRenamer.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/MixinClassRenamer.kt)

`globalConfig.mixinExclusions` に一致し、グローバルとローカルのフィルターを通るクラスを選び、指定の Mixin JSON リソースを更新します。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `dictionary` | `"Alphabet"` | [辞書](#dictionaries) | 名前の生成元。[辞書](#dictionaries)を参照。 |
| `targetPackage` | `"net/spartanb312/obf/mixins/"` | 文字列 | 移動先の JVM パッケージ。ドット・スラッシュ表記は正規化され、必要なら末尾にスラッシュが付きます。 |
| `prefix` | `""` | 文字列 | 生成名の前に付ける文字列。空なら何も追加しません。 |
| `mixinFiles` | `["mixins.example.json"]` | 文字列の配列 | 更新する Mixin 設定 JSON の JAR 内の正確なパス。 |
| `refmapFiles` | `["mixins.example.refmap.json"]` | 文字列の配列 | 更新する Mixin refmap JSON の JAR 内の正確なパス。 |
| `shuffled` | `false` | `true`, `false` | Mixin クラスマッピングの生成順序をシャッフルします |

<a id="mixin-field-renamer"></a>

### MixinFieldRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.MixinFieldRenamer.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/MixinFieldRenamer.kt)

MixinClassRenamer と同じ Mixin クラス範囲でフィールドをリネームします。有効化後は Mixin ローダーと対象バインドを確認してください。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `dictionary` | `"Alphabet"` | [辞書](#dictionaries) | 名前の生成元。[辞書](#dictionaries)を参照。 |
| `prefix` | `""` | 文字列 | 生成名の前に付ける文字列。空なら何も追加しません。 |
| `shuffled` | `true` | `true`, `false` | Mixin フィールドマッピングの生成順序をシャッフルします |
| `exclusion` | `["net/spartanb312/Example1", "net/spartanb312/Example2.field"]` | 文字列の配列 | 所有クラス名または `owner.field` の前方一致。規則末尾の `**` は任意です。空の規則はすべてに一致します。 |
| `excludedNames` | `["INSTANCE", "Companion"]` | 文字列の配列 | 所有クラスにかかわらず、完全一致するフィールド名を保持します。 |
| `excludedAnnotations` | `["Lorg/spongepowered/asm/mixin/Shadow;", "Lorg/spongepowered/asm/mixin/Dynamic;"]` | 文字列の配列 | 指定の JVM 注釈記述子を持つフィールドを保持します。例: `Lorg/spongepowered/asm/mixin/Shadow;`。 |

<a id="other"></a>

## リフレクション・参照・クラスメタデータ

<a id="reflection-support"></a>

### ReflectionSupport

`net.spartanb312.grunteon.obfuscator.process.transformers.other.ReflectionSupport.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/ReflectionSupport.kt)

対応するリフレクションのリテラルを検出し、文字列難読化で平文を保持し、マッピング適用時に曖昧でない名前を更新できるようにします。最適化、制御フロー、暗号化、リネームより前に置きます。外部指定や動的生成の名前は別途除外します。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `classLiterals` | `true` | `true`, `false` | `Class.forName` や `loadClass` に渡すクラス名リテラルを検出します。 |
| `memberLiterals` | `true` | `true`, `false` | 対応する `Class.getMethod`、`getField` と宣言済みメンバー用の呼び出しでメンバー名リテラルを検出します。 |
| `methodHandleLiterals` | `true` | `true`, `false` | `findVirtual` や `findGetter` など、対応する `MethodHandles.Lookup` の呼び出しで名前を検出します。 |
| `unknownOwnerFallback` | `true` | `true`, `false` | 所有クラスが不明でも、入力内に同名メンバーがあればリテラルを保持します。置換には一意な対応が必要です。 |

<a id="fake-synthetic-bridge"></a>

### FakeSyntheticBridge

`net.spartanb312.grunteon.obfuscator.process.transformers.other.FakeSyntheticBridge.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/FakeSyntheticBridge.kt)

対象メソッドに synthetic・bridge フラグを付けます。併用時は MethodRenamer の後、ReferenceObfuscate の前に置きます。synthetic メソッドを無視するリフレクションフレームワークもあります。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |

<a id="reference-obfuscate"></a>

### ReferenceObfuscate

`net.spartanb312.grunteon.obfuscator.process.transformers.other.ReferenceObfuscate.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/ReferenceObfuscate.kt)

対象呼び出し先を `invokedynamic` と生成ブートストラップメソッドで隠します。ドラフトメタデータを使う場合は RuntimeMaterial を前に置きます。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `chance` | `"0.3"` | `0.0–1.0` · UI Δ `0.01` | 対象となる呼び出しごとの確率。 |
| `metadataClass` | `"net/spartanb312/grunteon/internal/Metadata"` | 文字列 | 呼び出し先メタデータを持つ生成ランタイム注釈の JVM 内部名。有効なスラッシュ区切り名を使います。 |
| `reobfBSM` | `true` | `true`, `false` | 生成したブートストラップとヘルパーを再度難読化します。`nativePipeline.enabled` が true の間は無視されます。 |
| `massiveString` | `true` | `true`, `false` | 非常に長いヘルパー名を使います。`nativePipeline.enabled` が true の間は無視されます。 |
| `generatedHelperNativeCandidate` | `false` | `true`, `false` | 生成ブートストラップにネイティブ候補マーカーを付け、補助ヘルパーの抽出を有効にします。 |
| `generatedHelperNativeCandidateRatio` | `"0.1"` | `0.0–1.0` · UI Δ `0.01` | マーキングが有効な場合の補助ヘルパーごとの確率。ブートストラップには影響しません。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 文字列の配列 | 保存されますが、現在は呼び出し箇所を絞り込みません。クラスの除外には `classFilter` を使います。 |

<a id="decompiler-crasher"></a>

### DecompilerCrasher

`net.spartanb312.grunteon.obfuscator.process.transformers.other.DecompilerCrasher.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/DecompilerCrasher.kt)

欠けているクラス・メソッド・フィールドのジェネリックシグネチャに非常に長い文字列を入れます。シグネチャを解析するツールやコードが動かなくなる場合があります。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `blankString` | `false` | `true`, `false` | true は空白で埋めた長い文字列、false は通常の長い文字列を使います。 |

<a id="shuffle-members"></a>

### ShuffleMembers

`net.spartanb312.grunteon.obfuscator.process.transformers.other.ShuffleMembers.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/ShuffleMembers.kt)

クラスファイル内の配列順を入れ替えます。観測された順序に依存する利用側に影響する場合があります。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `methods` | `true` | `true`, `false` | メソッド一覧を並べ替えます。 |
| `fields` | `true` | `true`, `false` | フィールド一覧を並べ替えます。 |
| `annotations` | `true` | `true`, `false` | クラスとメソッドの可視・不可視注釈の順序を入れ替えます。 |
| `exceptions` | `true` | `true`, `false` | `methods` が有効なとき、宣言例外を並べ替えます。catch ハンドラーの順序は変えません。 |

<a id="watermark"></a>

### Watermark

`net.spartanb312.grunteon.obfuscator.process.transformers.other.Watermark.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/Watermark.kt)

選択クラスに透かし用メンバーを追加します。どちらかの透かしを有効にする場合、名前とメッセージの配列は空にしないでください。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `names` | `["Grunt", "Gruntpocalypse", "Grunteon"]` | 文字列の配列 | 生成メンバー名の候補。有効な JVM の非修飾メンバー名を指定します。 |
| `messages` | `["PROTECTED BY GRUNTEON", "PROTECTED BY EVERETT", "PROTECTED BY YuShengJun"]` | 文字列の配列 | 透かしに使う文字列の候補。 |
| `fieldMark` | `true` | `true`, `false` | フィールドウォーターマークを追加します |
| `methodMark` | `true` | `true`, `false` | メソッドウォーターマークを追加します |

<a id="native"></a>

## ネイティブ難読化とコンパイル

Native パイプラインは JVM 変換後にマーク済みメソッドを探して検証し、C++・JNI を生成し、ライブラリをビルドしてローダーと同梱します。PrimitiveInt、SsaDirect、FullJvm は自動で選ばれ、設定値ではありません。クラスやメソッドに対象注釈を付けるか NativeCandidate を使います。除外注釈が優先されます。動的バイトコードには先に NativePreProcessor が必要な場合があります。

注釈の一覧には `com.acme.Native`、`com/acme/Native`、`Lcom/acme/Native;` などを指定でき、JVM 注釈記述子へ正規化されます。NativeCandidate の記述子には `*`、メソッド名には[メソッド規則](#filters)を使います。`methodExclude` だけの規則は無効です。

動作する C++ ツールチェーンと JNI ヘッダーのある JDK を用意します。クロスコンパイルは `compilerMode: "Zig"` を選び、一部だけなら対象を明示します。エディターで対象リストやマップを編集できない場合は JSON を使います。出力 JAR には配備先 OS とアーキテクチャーのライブラリが必要です。

<a id="native-pipeline"></a>

### Native パイプライン設定

[ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/nativecode/NativePipelineConfig.kt)

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `enabled` | `false` | `true`, `false` | JVM 変換後、JAR 出力前に C++・JNI の生成を有効にします。マーカーを付けるだけでは有効になりません。 |
| `includedAnnotationList` | `["Lnet/spartanb312/grunteon/annotation/native/NativeIncluded;"]` | 文字列の配列 | クラスやメソッドを候補にします。空の配列でも組み込みの `NativeIncluded` は認識されます。 |
| `excludedAnnotationList` | `["Lnet/spartanb312/grunteon/annotation/native/NativeExcluded;"]` | 文字列の配列 | マーカーの付いたクラスやメソッドを除外します。除外が優先され、`NativeExcluded` は常に有効です。 |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `failOnValidationError` | `false` | `true`, `false` | 候補が一つでも検証に失敗すると中止します。false では不適格な候補をスキップします。 |
| `failOnCompileError` | `false` | `true`, `false` | ネイティブコンパイルの失敗で中止します。false では警告を出し、コンパイル前の JVM メソッド本体を保持します。 |
| `cleanNativeAnnotations` | `true` | `true`, `false` | 正常な書き戻し時に組み込み Native マーカーを削除します。独自の注釈やスキップされたマーカーが残る場合があります。 |
| `logSkips` | `true` | `true`, `false` | 除外した候補とその理由をログに出します。 |
| `backend` | `"Cpp"` | `"Cpp"`, `"Llvm"` | 実装済みは `Cpp`。`Llvm` は読み込めますが Native 検証で拒否されます。 |
| `loaderBaseInternalName` | `"net/spartanb312/grunteon/runtime/NativeLoader"` | 文字列 | 空でない区間を `/` で区切った JVM 内部クラス名。衝突時は番号付きの接尾辞が付きます。 |
| `libraryBaseName` | `"grunteon_native"` | 文字列 | ディレクトリとプラットフォームの拡張子を含まないファイル基底名。接頭辞と拡張子は自動で付きます。 |
| `libraryResourceDirectory` | `"grunteon/native"` | 文字列 | JAR 内の相対パス。区切りは `/`。空の区間、`.`、`..` は使えません。 |
| `dllName` | `null` | 文字列, `null` | 拡張子を含む Windows 用ファイル名。`null` または空白なら `libraryBaseName` から生成します。 |
| `workDir` | `"build/grunteon/native"` | 文字列 | 生成ソース、オブジェクトファイル、ライブラリ、代替 JNI ヘッダーを置く書き込み可能なディレクトリ。 |
| `splitSourceFiles` | `true` | `true`, `false` | 採用されたメソッド数が `maxMethodsPerSourceFile` を超えると C++ ソースを分割します。 |
| `maxMethodsPerSourceFile` | `16` | UI `1–4096` · Δ `1` | 分割開始のしきい値とファイルごとの目標。分割単位の計算では最低 1。同じクラスは分割しないため目標を超える場合があります。 |
| `parallelCompileJobs` | `0` | UI `0–128` · Δ `1` | 分割ソースの最大並列コンパイル数。≤0 なら CPU とメモリーから自動決定し、ソース数も上限になります。 |
| `optimizationLevel` | `"O1"` | `"O0"`, `"O1"`, `"O2"`, `"O3"`, `"Os"`, `"Oz"` | `O0` は最小限、`O1`〜`O3` は最適化を強め、`Os`・`Oz` はサイズを優先します。MSVC では `/Od`、`/O1`、`/O2` に対応します。 |
| `stripDebugInfo` | `false` | `true`, `false` | デバッグ情報の生成を抑制または除去し、競合するデバッグ用フラグを除きます。 |
| `enablePrimitiveIntrinsics` | `true` | `true`, `false` | FullJvm と SsaDirect で対応する JDK のプリミティブ操作を C++ に直接変換し、JNI 呼び出しを省きます。 |
| `compilerMode` | `"Auto"` | `"Auto"`, `"GnuLike"`, `"Msvc"`, `"Zig"` | `Auto` は `clang++`、`g++`、`clang-cl`、`cl` の順に探します。`GnuLike` と `Msvc` は各コマンド形式、`Zig` はクロスコンパイル可能な `zig c++` を使います。 |
| `targetPlatforms` | `[]` | [NativeTargetPreset](#native-targets)[] | `Zig` モード専用。`[]` は 6 種すべてをビルドし、他のモードはホストを対象にします。対象の重複は避けてください。 |
| `jniIncludeRoot` | `null` | 文字列, `null` | `jni.h` を含むディレクトリ。使えない場合は実行中の JDK、`JAVA_HOME`、ローカル JDK を探します。 |
| `jniHeaderPolicy` | `"AutoFallback"` | `"AutoFallback"`, `"RequireConfiguredTargetHeaders"` | `AutoFallback` は対応する処理経路でプラットフォームヘッダーを生成できます。`RequireConfiguredTargetHeaders` は各クロス対象の `jni_md.h` ディレクトリを明示する必要があります。 |
| `targetJniIncludeDirs` | `{}` | `{ "linux-x86_64": "/path/to/include" }` | 対象のリソース ID を `jni_md.h` のあるディレクトリに対応付けるオブジェクト。[対象環境](#native-targets)を参照。 |
| `compilerExecutable` | `null` | 文字列, `null` | 実行ファイルのパスまたは `PATH` 上のコマンド。`null`・空白なら自動検出。Zig では実行ファイルだけを指定します。 |
| `compilerArgs` | `[]` | 文字列の配列 | 全対象共通の追加引数。配列の各要素に引数を一つ指定します。 |
| `targetCompilerArgs` | `{}` | `{ "linux-x86_64": ["-DFLAG=1"] }` | リソース ID ごとの追加引数。`compilerArgs` に加えて渡します。 |

<a id="native-targets"></a>

### Zig の対象環境とリソース ID

ライブラリは `<libraryResourceDirectory>/<resource ID>/<library file>` に格納します。生成した JVM ローダーが現在の OS・アーキテクチャーのリソースを選びます。ターゲットトリプルは Zig に渡し、JSON のマップにはリソース ID を使います。

| NativeTargetPreset | リソース ID | Zig ターゲット |
| --- | --- | --- |
| `WindowsX86_64` | `windows-x86_64` | `x86_64-windows-gnu` |
| `WindowsAarch64` | `windows-aarch64` | `aarch64-windows-gnu` |
| `LinuxX86_64` | `linux-x86_64` | `x86_64-linux-gnu` |
| `LinuxAarch64` | `linux-aarch64` | `aarch64-linux-gnu` |
| `MacosX86_64` | `macos-x86_64` | `x86_64-macos` |
| `MacosAarch64` | `macos-aarch64` | `aarch64-macos` |

<a id="native-pre-processor"></a>

### NativePreProcessor

`net.spartanb312.grunteon.obfuscator.process.transformers.nativecode.NativePreProcessor.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/nativecode/NativePreProcessor.kt)

動的 JVM 操作を同じクラス内の静的ヘルパーへ移し、JVM にリンクを任せます。ヘルパーはネイティブ化の対象外です。動的命令を追加する処理より後、NativeCandidate より前に置きます。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `helperPrefix` | `"__grt$indy$"` | 文字列 | `invokedynamic` ブリッジメソッドの名前の接頭辞。 |
| `constantDynamicHelperPrefix` | `"__grt$condy$"` | 文字列 | `ConstantDynamic` ブリッジメソッドの名前の接頭辞。 |
| `methodHandleHelperPrefix` | `"__grt$mh$"` | 文字列 | シグネチャ多相の `MethodHandle` ブリッジ名の接頭辞。 |
| `bridgeMethodHandleInvokes` | `true` | `true`, `false` | `MethodHandle.invoke`・`invokeExact` を静的ヘルパー経由にします。 |
| `processGeneratedMethods` | `true` | `true`, `false` | 生成済みの JVM メソッドの動的命令も対象にします。 |

<a id="native-candidate"></a>

### NativeCandidate

`net.spartanb312.grunteon.obfuscator.process.transformers.nativecode.NativeCandidate.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/nativecode/NativeCandidate.kt)

一致する最初の有効な規則でメソッドにマーカーを付けます。メソッド・記述子のパターンまたは必須注釈が必要です。クラス名と記述子は変更前後を照合しますが、メソッド名は現在の名前を使います。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `rules` | `[]` | オブジェクトの配列 · [Rule](#native-candidate-rule) | 順序付きの[規則オブジェクト](#native-candidate-rule)。`[]` では自動でマーカーを付けません。 |
| `annotation` | `"Lnet/spartanb312/grunteon/annotation/native/NativeIncluded;"` | 文字列 | 付与するマーカー。空白なら付けません。独自マーカーは `nativePipeline.includedAnnotationList` にも追加してください。 |
| `logMarkedMethods` | `true` | `true`, `false` | 概要に一致したメソッドを列挙します。false でも件数は表示されます。 |
| `logLimit` | `256` | UI `0–100000` · Δ `1` | 表示するメソッド数の上限。詳細表示が有効なら ≤0 ですべてを出します。 |

<a id="native-candidate-rule"></a>

#### NativeCandidate · rules[]

[ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/nativecode/NativeCandidate.kt)

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `name` | `"user"` | 文字列 | 概要の表示名。照合には影響しません。 |
| `methodInclude` | `[]` | 文字列の配列 | 対象に含める[メソッド規則](#filters)。空ならメソッド名を制限しません。 |
| `methodExclude` | `[]` | 文字列の配列 | 対象から除外する[メソッド規則](#filters)。除外はこの規則にだけ適用されます。 |
| `descriptorInclude` | `[]` | 文字列の配列 | JVM 記述子のパターン。`*` は任意の文字列に一致します。例: `(*)I`。空ならすべて許可します。 |
| `descriptorExclude` | `[]` | 文字列の配列 | 一致する JVM 記述子を除外します。ワイルドカードは `descriptorInclude` と同じです。 |
| `requiredAnnotationList` | `[]` | 文字列の配列 | クラスかメソッドに指定注釈が一つ以上必要です。空なら条件を課しません。 |
| `excludedAnnotationList` | `["Lnet/spartanb312/grunteon/annotation/native/NativeExcluded;"]` | 文字列の配列 | クラスかメソッドに指定注釈が一つでもあれば、この規則から除外します。 |
| `includeGenerated` | `true` | `true`, `false` | Grunteon が生成したメソッドを許可します。 |
| `includeConstructors` | `false` | `true`, `false` | `<init>` へのマーキングを許可します。Native 検証ではコンストラクター本体は拒否されます。 |
| `includeClassInitializers` | `false` | `true`, `false` | `<clinit>` を候補にできます。ネイティブのプロキシ経路が必要です。 |
| `includeInterfaceMethods` | `false` | `true`, `false` | インターフェースに実装のあるメソッドを許可します。抽象メソッドは引き続き除外されます。 |

<a id="native-example"></a>

### Native の例

小さな実行テストとして、次のクラスを `ManualDemo.java` に保存し、作業用ディレクトリで `input.jar` を作ります。次の設定は `ManualDemo.plus(I)I` だけを選びます。手元の JAR では所有クラス、メソッド名、記述子を差し替えてください。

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

次を `native.json` として保存します。失敗時のフラグを有効にし、検証やコンパイルに失敗したら JVM バイトコードを残して続行せず、テストを中止します。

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

Grunteon の JAR を置いたテストディレクトリで実行します。ログのネイティブ化件数が 1 で、出力が `manual-smoke-ok` になることを確認します。

```sh
java --enable-native-access=ALL-UNNAMED -cp Grunteon-3.0.0-all.jar net.spartanb312.grunteon.obfuscator.MainKt --config native.json
java --enable-native-access=ALL-UNNAMED -jar output-native.jar
```

<a id="plugins"></a>

## 同梱ソースの拡張機能

リポジトリのルートで拡張 JAR をビルドし、必要なものを作業ディレクトリの `plugins/` にコピーします。拡張を使う設定を開く前にデスクトップ版を再起動してください。CLI は JSON より先にプラグインをロードします。対応するビルドを使ってください。共通デスクトップ JAR にはこれらの変換器は入りません。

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

`net.spartanb312.grunt.yapyap.transformers.encrypt.number.NumberSPECKEncrypt.Config` · [ソース](../grunt-yapyap/src/main/kotlin/net/spartanb312/grunt/yapyap/transformers/encrypt/number/NumberSPECKEncrypt.kt)

Yapyap 拡張です。数値のビットパターンを SPECK で符号化し、実行時に復元するヘルパーを挿入します。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `integer` | `true` | `true`, `false` | 対象の `int` 定数に SPECK32/64 を使います。 |
| `long` | `true` | `true`, `false` | 対象の `long` 定数に SPECK64/128 を使います。 |
| `float` | `true` | `true`, `false` | `float` の生のビット列に SPECK32/64 を使います。 |
| `double` | `true` | `true`, `false` | `double` の生のビット列に SPECK64/128 を使います。 |
| `chance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | 対象の数値リテラルごとの基準確率。動的な補正前の値です。 |
| `maxInstructions` | `16384` | 32 ビット整数 | 疑似命令を含む命令ノード数がこの値以上のメソッドをスキップします。正の上限を使ってください。≤0 ではすべてスキップします。 |
| `dynamicStrength` | `true` | `true`, `false` | 確率に `(maxInstructions - currentSize) / maxInstructions` を 0〜1 に制限した係数を掛けます。大きなメソッドほど変換が減ります。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 文字列の配列 | [メソッド規則](#filters)に一致するメソッドをスキップします。 |

<a id="number-attribute-based-encrypt"></a>

### NumberAttributeBasedEncrypt

`net.spartanb312.grunt.yapyap.transformers.encrypt.number.NumberAttributeBasedEncrypt.Config` · [ソース](../grunt-yapyap/src/main/kotlin/net/spartanb312/grunt/yapyap/transformers/encrypt/number/NumberAttributeBasedEncrypt.kt)

Yapyap 拡張です。数値定数をクラス単位の暗号文プールに集め、CP-ABE（暗号文ポリシー属性ベース暗号）で保護します。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `integer` | `true` | `true`, `false` | 対象となる `int` 定数を変換します。 |
| `long` | `true` | `true`, `false` | 対象となる `long` 定数を変換します。 |
| `float` | `true` | `true`, `false` | 対象となる `float` 定数を変換します。 |
| `double` | `true` | `true`, `false` | 対象となる `double` 定数を変換します。 |
| `chance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | 対象の数値定数をクラスのプールに追加する確率。 |
| `minPoolSize` | `4` | 32 ビット整数 | クラスにプールを生成するために必要な定数の最小数。正の値で `maxPoolSize` 以下にしてください。 |
| `maxPoolSize` | `1024` | 32 ビット整数 | クラスのプールに収集する項目数の上限。≤0 では収集しません。 |
| `maxInstructions` | `16384` | 32 ビット整数 | 疑似命令を含む命令ノード数がこの値以上のメソッドをスキップします。正の上限を使ってください。≤0 ではすべてスキップします。 |
| `rBits` | `256` | 32 ビット整数 | jPBC Type A の部分群の位数を表す正のビット長。ペアリングを調整しない場合は既定値を使います。 |
| `qBits` | `1536` | 32 ビット整数 | jPBC Type A の基礎体を表す正のビット長。`rBits` より大きくしてください。 |
| `useNative` | `true` | `true`, `false` | jPBC のネイティブ PBC 実装を試し、任意の PBC・JNA 実行時依存関係を含めます。false は Java を使います。 |
| `appId` | `"grunt-yapyap"` | 文字列 | CP-ABE 属性 `app:<appId>` に埋め込むアプリケーション文字列。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 文字列の配列 | [メソッド規則](#filters)に一致するメソッドをスキップします。 |

<a id="string-attribute-based-encrypt"></a>

### StringAttributeBasedEncrypt

`net.spartanb312.grunt.yapyap.transformers.encrypt.string.StringAttributeBasedEncrypt.Config` · [ソース](../grunt-yapyap/src/main/kotlin/net/spartanb312/grunt/yapyap/transformers/encrypt/string/StringAttributeBasedEncrypt.kt)

Yapyap 拡張です。対象となる空でない文字列定数をクラスごとの CP-ABE 暗号文プールに集めます。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | [クラスフィルター](#filters)で処理対象のクラスを選びます。 |
| `chance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | 対象の文字列定数をクラスのプールに追加する確率。 |
| `minPoolSize` | `2` | 32 ビット整数 | クラスにプールを生成するために必要な定数の最小数。正の値で `maxPoolSize` 以下にしてください。 |
| `maxPoolSize` | `512` | 32 ビット整数 | クラスのプールに収集する項目数の上限。≤0 では収集しません。 |
| `maxInstructions` | `16384` | 32 ビット整数 | 疑似命令を含む命令ノード数がこの値以上のメソッドをスキップします。正の上限を使ってください。≤0 ではすべてスキップします。 |
| `rBits` | `256` | 32 ビット整数 | jPBC Type A の部分群の位数を表す正のビット長。ペアリングを調整しない場合は既定値を使います。 |
| `qBits` | `1536` | 32 ビット整数 | jPBC Type A の基礎体を表す正のビット長。`rBits` より大きくしてください。 |
| `useNative` | `true` | `true`, `false` | jPBC のネイティブ PBC 実装を試し、任意の PBC・JNA 実行時依存関係を含めます。false は Java を使います。 |
| `appId` | `"grunt-yapyap"` | 文字列 | CP-ABE 属性 `app:<appId>` に埋め込むアプリケーション文字列。 |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | 文字列の配列 | [メソッド規則](#filters)に一致するメソッドをスキップします。 |

<a id="glsl-obfuscator"></a>

### GlslObfuscator

`net.spartanb312.grunt.glsl.transformers.GlslObfuscator.Config` · [ソース](../grunt-glsl/src/main/kotlin/net/spartanb312/grunt/glsl/transformers/GlslObfuscator.kt)

GLSL 拡張です。選択した UTF-8 シェーダーリソースを処理します。インクルード先もリソースフィルターに一致する必要があります。展開率がデスクトップで読み取り専用なら JSON を編集してください。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `pathInclude` | `["**.glsl", "**.vert", "**.frag", "**.vsh", "**.fsh", "**.geom", "**.tesc", "**.tese", "**.comp", "**.csh"]` | 文字列の配列 | JAR リソースの規則。完全一致、すべての `**`、後方一致の `**.frag`、前方一致の `shaders/**`。空なら対象なし。 |
| `pathExclude` | `["META-INF/**"]` | 文字列の配列 | 一致するパスを対象に含まれていても除外します。構文は `pathInclude` と同じです。 |
| `includeRoots` | `["", "shaders", "assets/minecraft/shaders"]` | 文字列の配列 | 山括弧インクルードを解決するリソースのルートを順番に指定します。`""` はアーカイブのルートです。 |
| `preserveNames` | `["main", "gl_*"]` | 文字列の配列 | 保持する名前。完全一致、または片端の `*` による前方・後方一致。`*` だけなら全名に一致します。 |
| `renameLocals` | `true` | `true`, `false` | 対象のローカル変数と参照をリネームします。 |
| `renameParameters` | `true` | `true`, `false` | 対象の関数パラメーターと参照をリネームします。 |
| `renamePrivateFunctions` | `true` | `true`, `false` | 対象の内部シェーダー関数をリネームします。保持対象と外部公開名は維持します。 |
| `inlineEnabled` | `true` | `true`, `false` | 対象の内部末端関数の呼び出しをその場に展開します。 |
| `inlineMaxStatements` | `8` | 32 ビット整数 | インライン化候補の文の上限。最後の return を含み、≤0 では候補なし。 |
| `inlineMaxCallSitesPerFunction` | `16` | 32 ビット整数 | 置換可能な呼び出し箇所がこの数を超える関数は対象外です。≤0 で置換を無効にします。 |
| `inlineMaxExpansionRatio` | `1.5` | 数値 | 関数に対する差分の置換後文字数と元の文字数の比の上限。正の JSON 数値を使います。1 は差分全体で増加なしです。 |
| `removeFullyInlinedPrivateFunctions` | `true` | `true`, `false` | 検出したすべての呼び出しをインライン化できる内部関数を削除します。 |
| `failOnMissingIncludes` | `false` | `true`, `false` | インクルード先を解決できなければ中止します。false では警告して続行します。 |

<a id="postprocess"></a>

## 後処理

<a id="post-process"></a>

### PostProcess

`net.spartanb312.grunteon.obfuscator.process.transformers.PostProcess.Config` · [ソース](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/PostProcess.kt)

リネーム後に対応する JAR メタデータを更新し、内部マーカーとダミー命令を削除します。JVM パイプラインの最後に置いてください。

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [クラスフィルター](#filters) | 注釈の消去範囲だけを絞ります。リソース更新やダミー命令の削除には影響しません。 |
| `manifest` | `true` | `true`, `false` | `META-INF/MANIFEST.MF` の指定エントリーポイント属性を更新します。 |
| `pluginMain` | `true` | `true`, `false` | Bukkit の `plugin.yml` の `main:` 行を更新します。 |
| `bungeeMain` | `true` | `true`, `false` | `bungee.yml` の `main:` 行を更新します。 |
| `fabricMain` | `true` | `true`, `false` | `fabric.mod.json` の対応エントリーポイントを更新します。 |
| `velocityMain` | `true` | `true`, `false` | `velocity-plugin.json` の `main` を更新します。 |
| `manifestReplace` | `["Main-Class:", "Launch-Entry:"]` | 文字列の配列 | コロンを含むマニフェスト行の接頭辞。`manifest` が true の場合のみ使います。 |

<a id="desktop"></a>

## デスクトップアプリの設定

**Settings** のアプリ設定は `app_config.json`、最後の設定パスは `app_state.json` に保存します。**Save Config** のプロジェクト JSON とは別です。設定は編集後まもなく自動保存され、終了時にも保存されます。

Windows: `%APPDATA%/Grunteon`（なければ `~/AppData/Roaming/Grunteon`）。macOS: `~/Library/Application Support/Grunteon`。Linux: `$XDG_CONFIG_HOME/Grunteon`（なければ `~/.config/Grunteon`）。

<a id="app-config"></a>

### AppConfig

[ソース](../grunt-ui/src/main/kotlin/net/spartanb312/grunteon/ui/Models.kt)

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `startupAction` | `"LoadLastConfig"` | `"LoadLastConfig"`, `"NewConfig"` | `LoadLastConfig` は最後の設定を開き、失敗時は新規設定に戻ります。`NewConfig` は空の設定で開始します。 |
| `language` | `"English"` | `"Arabic"`, `"ChineseCN"`, `"ChineseTW"`, `"English"`, `"French"`, `"German"`, `"Japanese"`, `"Korean"`, `"Polish"`, `"Portuguese"`, `"Russian"`, `"Spanish"` | 画面の表示言語。翻訳がない項目は英語に戻ります。このマニュアルの対応言語とは別です。 |
| `uiScale` | `"1"` | UI `0.5–4.0` · Δ `0.1` | レイアウト全体の倍率。手入力では UI 範囲内の正の値を使ってください。 |
| `fontScale` | `"1"` | UI `0.5–4.0` · Δ `0.1` | 文字の倍率。手入力では UI 範囲内の正の値を使ってください。 |
| `themeMode` | `"Auto"` | `"Auto"`, `"Dark"`, `"Light"` | `Auto` はシステム設定に従い、`Dark`・`Light` は固定します。 |
| `uiLogLevel` | `"Info"` | `"Info"`, `"Debug"` | 実行ログの最低レベル。`Debug` は `Info` で隠れる診断メッセージも表示します。 |

<a id="app-state"></a>

### AppState

[ソース](../grunt-ui/src/main/kotlin/net/spartanb312/grunteon/ui/Models.kt)

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `configPath` | `null` | パス, `null` | 最後に開いた、または保存したプロジェクト設定のパス。`null` は前回のプロジェクトなし。 |

<a id="backend"></a>

## オプションの HTTP バックエンド

別の Spring Boot サービスと Redis のジョブキューもあります。接続できる Redis を起動し、JDK 25 でサービスをビルドして実行します。信頼できるジョブ設定を使ってください。各ジョブは Java ワーカープロセスで実行されます。

```sh
./gradlew :grunt-backend:bootJar
```

```powershell
.\gradlew.bat :grunt-backend:bootJar
```

```sh
java --enable-native-access=ALL-UNNAMED -jar grunt-backend/build/libs/grunt-backend.jar
```

ジョブフォームは `http://localhost:8080/` にあります。API は `config`、`input`、任意の `libs` を multipart の `POST /api/jobs` で受け付けます。`GET /api/jobs/{jobId}` で状況を確認し、`GET /api/jobs/{jobId}/result` で取得します。ワーカーは input/output/libs をサーバー側のパスに置き換え、存在する出力・マッピング・ログ・正規化設定をまとめます。

下表の既定値はサービス設定のものです。プロジェクト JSON ではなく Spring の設定で指定します。

[ソース](../grunt-backend/src/main/resources/application.yml) · [ソース](../grunt-backend/src/main/kotlin/net/spartanb312/grunteon/backend/BackendApplication.kt)

| 設定 | 既定値 | 指定できる値 | 動作 |
| --- | --- | --- | --- |
| `server.port` | `8080` | `1–65535` | HTTP の待ち受けポート。 |
| `server.servlet.multipart.max-file-size` | `512MB` | データサイズ。例: `512MB` | multipart のファイル一つのサイズ上限。 |
| `server.servlet.multipart.max-request-size` | `2048MB` | データサイズ。例: `512MB` | multipart リクエスト全体のサイズ上限。 |
| `spring.data.redis.host` | `localhost` | 文字列 | Redis のホスト名または IP アドレス。 |
| `spring.data.redis.port` | `6379` | `1–65535` | Redis の接続ポート。 |
| `grunteon.backend.work-dir` | `work/backend-jobs` | パス | ジョブと結果を保存する書き込み可能なディレクトリ。 |
| `grunteon.backend.queue-key` | `grunteon:jobs:queue` | 文字列 | 待機ジョブキューの Redis キー。分けたいキューには別のキーを使います。 |
| `grunteon.backend.job-key-prefix` | `grunteon:jobs:` | 文字列 | ジョブ ID の前に付ける Redis メタデータキーの接頭辞。 |
| `grunteon.backend.worker-concurrency` | `2` | 32 ビット整数 | ワーカーの並列枠数。1 未満は 1 として扱います。 |
| `grunteon.backend.java-executable` | `""` | 文字列 | Java 実行ファイルのパスまたはコマンド。空白ならサーバーの Java を使います。 |
| `grunteon.backend.worker-java-options` | `["-Xmx4G"]` | 文字列の配列 | ワーカー JVM の引数。配列の各要素に一つ指定します。 |
| `grunteon.backend.worker-timeout-seconds` | `0` | 64 ビット整数 | ワーカーの制限時間（秒）。≤0 で無制限。 |

<a id="troubleshooting"></a>

## トラブルシューティング

- **JAR が起動しない:** 未変更の入力と比較します。依存関係とエントリーポイントを確認し、API やリフレクション対象を除外し、最後に追加した変換器を無効にします。診断中はアーカイブや名前を壊す設定を無効にします。
- **変換の効果がない:** 項目が有効かを確認し、`type`、フィルター、注釈除外、上限、確率を見直します。対象を広げる前に、クラス一つと変換器一つで試します。
- **ネイティブライブラリがない、またはロードできない:** スキャン・コンパイルのログ、C++ ツールチェーン、JNI ヘッダーのパスを確認し、実行環境の OS・アーキテクチャーに合うリソース ID があるか調べます。JVM へのフォールバックを許容できない場合は失敗時のフラグを有効にします。
- **設定型が不明:** 完全修飾型名が正しく、設定を開く前に必要なプラグイン JAR が検出されたか確認します。

<a id="source-reference"></a>

## ソース参照

各表の上に実装へのリンクがあります。既定値と範囲は現在の設定スキーマに従い、説明には設計メモも反映しています。異なる場合はこのブランチの実際の動作を記載しています。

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

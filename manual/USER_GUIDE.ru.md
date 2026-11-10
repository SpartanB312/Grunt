# Руководство пользователя Grunteon

[English](USER_GUIDE.md) · [正體中文](USER_GUIDE.zh-TW.md) · [简体中文](USER_GUIDE.zh-CN.md) · [Deutsch](USER_GUIDE.de.md) · **Русский** · [日本語](USER_GUIDE.ja.md)

[README проекта](../README.ru.md)

Руководство для Grunteon 3.0.0 охватывает задания в настольном приложении и CLI, все встроенные преобразователи, нативный конвейер, а также расширения Yapyap и GLSL из этого репозитория. Ключи и значения перечислений приведены точно в формате JSON.

## Содержание

- [Быстрый старт](#quick-start)
- [Конфигурация и порядок выполнения](#configuration)
- [Глобальные настройки](#global-config)
- [Фильтры классов и членов](#filters)
- [Словари имён](#dictionaries)
- [Оптимизация](#optimization) — [DeadCodeRemove](#dead-code-remove), [EnumOptimize](#enum-optimize), [KotlinClassShrink](#kotlin-class-shrink), [ClassShrink](#class-shrink), [SourceDebugInfoHide](#source-debug-info-hide), [StringEqualsOptimize](#string-equals-optimize), [MethodInliner](#method-inliner)
- [Поток управления и диагностика IR](#controlflow) — [ControlflowFlattening](#controlflow-flattening), [ControlflowFlatteningSSA](#controlflow-flattening-ssa), [ControlflowJump](#controlflow-jump), [FlowIRRoundTrip](#flow-ir-round-trip), [SSARoundTrip](#ssa-round-trip)
- [Константы и арифметика](#encryption) — [ArithmeticSubstitute](#arithmetic-substitute), [NumberBasicEncrypt](#number-basic-encrypt), [StringArrayedEncrypt (StringBasicEncrypt)](#string-arrayed-encrypt)
- [Поля, параметры и дополнительные классы](#miscellaneous) — [DeclaredFieldsExtract](#declared-fields-extract), [ParameterObfuscate](#parameter-obfuscate), [TrashClassGenerator](#trash-class-generator)
- [Материал времени выполнения и приманки для анализа](#antidebug) — [AntiLLM](#anti-llm), [RuntimeMaterial](#runtime-material)
- [Перенаправление вызовов и доступа к полям](#redirect) — [InvokeDispatcher](#invoke-dispatcher), [InvokeProxy](#invoke-proxy), [FieldAccessProxy](#field-access-proxy)
- [Переименование](#renaming) — [ClassRenamer](#class-renamer), [FieldRenamer](#field-renamer), [MethodRenamer](#method-renamer), [LocalVarRenamer](#local-var-renamer), [MixinClassRenamer](#mixin-class-renamer), [MixinFieldRenamer](#mixin-field-renamer)
- [Рефлексия, ссылки и метаданные классов](#other) — [ReflectionSupport](#reflection-support), [FakeSyntheticBridge](#fake-synthetic-bridge), [ReferenceObfuscate](#reference-obfuscate), [DecompilerCrasher](#decompiler-crasher), [ShuffleMembers](#shuffle-members), [Watermark](#watermark)
- [Нативная обфускация и компиляция](#native) — [NativePreProcessor](#native-pre-processor), [NativeCandidate](#native-candidate), [Настройки нативного конвейера](#native-pipeline), [Цели Zig и ID ресурсов](#native-targets), [Пример Native](#native-example)
- [Расширения в репозитории](#plugins) — [NumberSPECKEncrypt](#number-speck-encrypt), [NumberAttributeBasedEncrypt](#number-attribute-based-encrypt), [StringAttributeBasedEncrypt](#string-attribute-based-encrypt), [GlslObfuscator](#glsl-obfuscator)
- [Постобработка](#postprocess) — [PostProcess](#post-process)
- [Настройки настольного приложения](#desktop)
- [Необязательный HTTP-сервер](#backend)
- [Устранение неполадок](#troubleshooting)
- [Указатель исходного кода](#source-reference)

<a id="quick-start"></a>

## Быстрый старт

<a id="install"></a>

### Получение или сборка приложения

Используйте JDK 25 и проверьте активную Java через `java -version`. Возьмите артефакт `grunteon-ui-universal-jar` в [Grunteon CI](https://github.com/SpartanB312/Grunt/actions/workflows/gradle.yml) или соберите его из корня репозитория:

```sh
./gradlew :grunt-bootstrap:jar :grunt-index:jar :grunt-ir:jar :grunt-main:jar
./gradlew :grunt-ui:packageUniversalUberJar
```

```powershell
.\gradlew.bat :grunt-bootstrap:jar :grunt-index:jar :grunt-ir:jar :grunt-main:jar
.\gradlew.bat :grunt-ui:packageUniversalUberJar
```

Сборка создаёт `grunt-ui/build/compose/jars/Grunteon-3.0.0-all.jar` со средами настольного приложения для Windows x64, Linux x64, macOS x64 и macOS arm64. Этот список не зависит от [целей нативной компиляции](#native-targets).

<a id="desktop-run"></a>

### Работа в настольном приложении

Запустите JAR из его каталога. В шагах ниже используются английские подписи интерфейса.

```sh
java --enable-native-access=ALL-UNNAMED -jar Grunteon-3.0.0-all.jar
```

1. Откройте **General**. Задайте **Input**, добавьте зависимости в **Libraries** и укажите отдельный путь **Output**.
2. Откройте **Editor**. Добавьте преобразователь, например **DeadCodeRemove**, выберите его для настройки и расположите активные элементы в порядке сверху вниз.
3. Сохраните JSON проекта через **Save Config**. Нажмите **Run Obfuscation**, проверьте журнал и запустите или загрузите результат в той же среде, что и оригинал.

<a id="cli-run"></a>

### Работа из командной строки

Поместите входной JAR и JAR Grunteon в рабочий каталог. Сохраните пример как `config.json`. Он включает один проход очистки, оставляя нативную компиляцию выключенной.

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

Запустите CLI из того же JAR. Если JAR Grunteon лежит в другом месте, подставьте его фактический путь.

```sh
java --enable-native-access=ALL-UNNAMED -cp Grunteon-3.0.0-all.jar net.spartanb312.grunteon.obfuscator.MainKt --config config.json
```

CLI принимает `--config <path>` или `--config=<path>`, по умолчанию `config.json`. Без `--silent` журнал выводится в консоль и `logs/`. С `--silent` этот журнал не настраивается, но заставка и время выполнения остаются. В настольном приложении `--disablePlugin` отключает поиск плагинов.

Относительные пути входа, выхода, зависимостей и плагинов считаются от рабочего каталога процесса, а не от JSON. Существующий выходной файл может быть перезаписан. Исполняемый JAR проверьте через `java -jar output.jar`, мод или библиотеку — в обычном хосте с зависимостями.

<a id="configuration"></a>

## Конфигурация и порядок выполнения

Значения по умолчанию показаны как литералы JSON. `{}` означает собственные значения вложенного объекта. Пропущенные ключи получают значения по умолчанию; неизвестные игнорируются, поэтому проверяйте написание. Регистр значим в перечислениях и ID типов. Недоступные для правки поля интерфейса задаются в JSON.

**UI** и **Δ** обозначают диапазон и шаг редактора, а не проверку JSON. Ограничения движка и особые значения приведены в столбце действия. Целые поля разбираются как знаковые 32-битные числа; учитывайте практические пределы параметра. Вероятности и масштабы Decimal пишутся строками, например `"0.25"`, обычные Int и Double — без кавычек. Вероятность задают от 0 до 1 включительно; учитываются также пригодность методов, ограничения прохода и динамическая поправка.

<a id="obf-config"></a>

### ObfConfig

[Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/ObfConfig.kt)

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `globalConfig` | `{}` | Объект JSON | Ввод, вывод и общие параметры задания; см. [глобальные настройки](#global-config). |
| `transformers` | `[]` | Массив объектов · [TransformerEntry](#transformer-entry) | Упорядоченный список проходов. Пустой массив не запускает JVM-преобразования. |
| `nativePipeline` | `{}` | Объект JSON | Необязательный этап после JVM-проходов; см. [настройки Native](#native-pipeline). |

<a id="transformer-entry"></a>

### TransformerEntry

[Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/ObfConfig.kt)

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `name` | `""` | Строка | Необязательная метка; она не определяет тип преобразователя. |
| `enabled` | `true` | `true`, `false` | При true запускает проход. Даже отключённый элемент разбирается, и его тип должен быть зарегистрирован. |
| `config` | Обязательно | Объект JSON | Объект настроек. Обязательное поле `type` содержит полное имя над таблицей соответствующего преобразователя. |

<a id="order"></a>

### Порядок и совместимость

Активные элементы выполняются в порядке массива. Движок отклоняет нарушение порядка, а не переставляет проходы. Повторы допустимы; последующие проходы видят предыдущие изменения. После последнего переименователя, создающего отображение, автоматически вставляется `MappingApplier` без пользовательских настроек.

Пример порядка для выбранных проходов: ReflectionSupport → оптимизация → TrashClassGenerator → AntiLLM → поток управления → константы → перенаправление → RuntimeMaterial → переименование → прочие проходы → NativePreProcessor → NativeCandidate → PostProcess. Сам нативный конвейер задаётся отдельным объектом верхнего уровня. Учитывайте правила разделов и ошибки движка.

<a id="global-config"></a>

## Глобальные настройки

[Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/ObfConfig.kt)

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `input` | `"input.jar"` | Строка | Существующий JAR/ZIP или каталог с классами и ресурсами. |
| `libs` | `[]` | Массив строк | Зависимости для разрешения ссылок; они не копируются в результат. Элемент — архив или каталог для рекурсивного поиска `.jar`. |
| `output` | `"output.jar"` | Строка, `null` | Путь выходного JAR; `null` отключает его запись. Выбирайте путь, отличный от входного. |
| `dumpMappings` | `true` | `true`, `false` | Записывает соответствия классов, полей и методов только при заданном вызывающей стороной пути, например в сервере. Обычные UI и CLI файл не создают. |
| `exclusions` | `["net/example/package/**", "net/example/Class"]` | Массив строк | Глобальные исключения классов для большинства проходов; также влияют на расчёт фреймов при записи. Исключения описаны в разделе [фильтров](#filters). |
| `mixinExclusions` | `["net/spartanb312/client/mixins/**", "net/spartanb312/common/MixinExampleClass"]` | Массив строк | Правила для Mixin-классов. Большинство обычных проходов их пропускает, а Mixin-переименователи выбирают по этим правилам. |
| `controllableRandom` | `true` | `true`, `false` | При true используется `baseSeed`, иначе берётся случайный материал для seed. Некоторые проходы используют отдельные источники случайности. |
| `baseSeed` | `"114514"` | Строка | Текст seed, не число; используется только с `controllableRandom`. Не гарантирует побайтовую воспроизводимость. |
| `customDictionary` | `"customDictionary.txt"` | Строка | Путь к файлу UTF-8 для `CustomDictionary`, по имени на строку. При отсутствии файла используется `Alphabet`; указывайте допустимые непустые имена. |
| `customIncrementalDictionary` | `["a", "b", "c", "d", "e", "f", "g", "h", "i", "j", "k", "l", "m", "n", "o", "p", "q", "r", "s", "u", "w", "x", "y", "z"]` | Массив строк | Непустой список допустимых фрагментов имён для `CustomIncrementable`. После исчерпания одиночных элементов они могут объединяться. |
| `forceComputeMax` | `false` | `true`, `false` | При записи классов предпочитает ASM `COMPUTE_MAXS` вместо `COMPUTE_FRAMES`. Не включает подробный журнал. |
| `missingCheck` | `true` | `true`, `false` | Сообщает о неразрешённых классах и ссылках при записи и позволяет перейти к `COMPUTE_MAXS`. Отключение не заменяет зависимости. |
| `corruptHeaders` | `false` | `true`, `false` | Использует запись с изменёнными заголовками ZIP. Обычные архиваторы или среды выполнения могут отвергнуть архив. |
| `corruptCRC32` | `false` | `true`, `false` | Преднамеренно записывает неверные CRC32. Читатели с проверкой CRC могут отвергнуть архив. |
| `removeTimeStamps` | `false` | `true`, `false` | Устанавливает время записей в ноль. Этого недостаточно для воспроизводимости. |
| `compressionLevel` | `9` | `-1`, `0`–`9` | Уровень Deflate: `-1` — стандарт библиотеки, `0` — без сжатия, `1` — быстрее всего, `9` — наибольшее сжатие. |
| `archiveComment` | `""` | Строка | Комментарий обычного ZIP. Пустая строка его опускает. Не превышайте 65 535 байт UTF-8. |
| `fileRemovePrefix` | `[]` | Массив строк | Исключает записи, чьё имя начинается с указанной строки. Пустая строка совпадает с любым именем. |
| `fileRemoveSuffix` | `[]` | Массив строк | Исключает записи, чьё имя заканчивается на указанную строку, например `".SF"`. Пустая строка совпадает с любым именем. |
| `profiler` | `false` | `true`, `false` | Скрытый устаревший параметр. Серверный процесс передаёт его файловому журналу; он не включает профилировщик UI или CLI. |

<a id="filters"></a>

## Фильтры классов и членов

Правила классов используют регистрозависимые внутренние имена JVM. `com/acme/Main` — точное имя, `com/acme/**` — классы с префиксом пакета, `com/acme/Event**` — префикс имени, `**` — все классы. Только конечное `**` является шаблоном; точки, одиночные звёздочки и регулярные выражения не преобразуются.

Правила методов также принимают имя класса для всех его методов, `com/acme/Main.run` для всех перегрузок или `com/acme/Main.run(I)V` для одного дескриптора JVM. Конечное `**` сопоставляет префикс полной сигнатуры. Правила полей различаются; см. [FieldRenamer](#field-renamer) и [MixinFieldRenamer](#mixin-field-renamer).

Этот фильтр выбирает классы приложения, пропуская пакет публичного API и одну точку входа:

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

Большинство JVM-проходов объединяют `globalConfig.exclusions` и `mixinExclusions` со своим фильтром. ControlflowJump выбирает цели собственным фильтром. Mixin-переименователи включают область Mixin, а GLSL фильтрует ресурсы. Исключение из прохода не мешает другим проходам или записи обновлять ссылки на переименованные классы.

<a id="class-filter-config"></a>

### ClassFilterConfig

[Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/TransformerConfig.kt)

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `excludeStrategy` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Event**"]` | Массив строк | Совпадение с любым исключением имеет приоритет. `[]` ничего не исключает. |
| `includeStrategy` | `["**"]` | Массив строк | Класс должен совпасть хотя бы с одним правилом. `[]` не выбирает ничего. |

<a id="dictionaries"></a>

## Словари имён

- `Alphabet`: Строчные a–z и прописные A–Z.
- `Numbers`: Цифры 0–9; добавьте префикс, если также нужен допустимый идентификатор Java в исходнике.
- `ConfuseIL`: Использует `I`, `i`, `l` и `1`.
- `Confuse0O`: Использует `O`, `o` и `0`.
- `ConfuseS5`: Использует `S`, `s`, `5` и `$`.
- `Arabic`: Использует кодовые точки U+0600–U+06FF.
- `CustomIncrementable`: Использует фрагменты из `globalConfig.customIncrementalDictionary`.
- `CustomDictionary`: Читает файл по пути `globalConfig.customDictionary`.

<a id="optimization"></a>

## Оптимизация

<a id="dead-code-remove"></a>

### DeadCodeRemove

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.DeadCodeRemove.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/DeadCodeRemove.kt)

Удаляет выбранные локальные шаблоны байткода без полезного действия.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `pop` | `true` | `true`, `false` | Удаляет подходящие загрузки одного слота непосредственно перед `POP`. |
| `pop2` | `true` | `true`, `false` | Удаляет подходящую загрузку двух слотов или пару однослотовых загрузок перед `POP2`. |
| `fallthrough` | `true` | `true`, `false` | Удаляет лишний `GOTO` на следующую позицию. |

<a id="enum-optimize"></a>

### EnumOptimize

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.EnumOptimize.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/EnumOptimize.kt)

Удаляет копирование массива в подходящих методах enum `values()`. Массив может быть общим, и его изменение повлияет на последующие результаты.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |

<a id="kotlin-class-shrink"></a>

### KotlinClassShrink

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.KotlinClassShrink.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/KotlinClassShrink.kt)

Удаляет метаданные Kotlin и меняет часть проверок во время выполнения. Сначала проверьте рефлексию Kotlin, сериализацию и обработку null.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `metaData` | `true` | `true`, `false` | Удаляет метаданные и отладочные аннотации Kotlin; рефлексия Kotlin может перестать работать. |
| `intrinsics` | `true` | `true`, `false` | Обрабатывает вызовы Kotlin `Intrinsics`, в том числе удаляет отдельные проверки на null. |
| `intrinsicsRemoval` | `["checkExpressionValueIsNotNull", "checkNotNullExpressionValue", "checkReturnedValueIsNotNull", "checkFieldIsNotNull", "checkParameterIsNotNull", "checkNotNullParameter"]` | Массив строк | Точные имена удаляемых методов Kotlin `Intrinsics`; сигнатура должна поддерживаться. |
| `replaceLDC` | `true` | `true`, `false` | Заменяет подходящие литералы сообщений в оставшихся вызовах `Intrinsics` на `REMOVED BY GRUNT`. |

<a id="class-shrink"></a>

### ClassShrink

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.ClassShrink.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/ClassShrink.kt)

Уменьшает объём метаданных класса и удаляет лишние маркеры байткода.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `innerClasses` | `true` | `true`, `false` | Удаляет метаданные внутренних и внешних классов. Может повлиять на интроспекцию вложенных классов. |
| `unusedLabels` | `true` | `true`, `false` | Удаляет метки байткода, на которые нет ссылок. |
| `nopRemove` | `true` | `true`, `false` | Удаляет лишние инструкции `NOP`. |
| `methodSignatures` | `true` | `true`, `false` | Удаляет атрибуты обобщённых сигнатур методов. Дескрипторы вызова JVM сохраняются. |

<a id="source-debug-info-hide"></a>

### SourceDebugInfoHide

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.SourceDebugInfoHide.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/SourceDebugInfoHide.kt)

Удаляет или заменяет сведения об исходниках и строках. Без них трассировки менее информативны.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `sourceFiles` | `"Remove"` | `"Off"`, `"Remove"`, `"Replace"` | `Off` сохраняет поля исходника и отладки, `Remove` очищает оба, `Replace` выбирает значения из `sourceNames`. |
| `lineNumbers` | `true` | `true`, `false` | Удаляет номера строк методов независимо от `sourceFiles`. |
| `sourceNames` | `[""]` | Массив строк | Варианты замены. Для `Replace` нужен непустой список; `[""]` подставляет пустые строки. |

<a id="string-equals-optimize"></a>

### StringEqualsOptimize

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.StringEqualsOptimize.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/StringEqualsOptimize.kt)

Заменяет сравнение строк сравнением хешей. Коллизии могут сделать разные строки равными, а null — вызвать исключение вместо false. Используйте только если эти изменения допустимы.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `ignoreCase` | `true` | `true`, `false` | Также переписывает `equalsIgnoreCase` на хеши строк в верхнем регистре. При false подходящие вызовы `equals` всё равно меняются. |

<a id="method-inliner"></a>

### MethodInliner

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.MethodInliner.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/MethodInliner.kt)

Встраивает небольшие методы в подходящие места вызова внутри одного класса. Исключения действуют и для вызывающего метода, и для цели.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `maxInstructions` | `10` | UI `1–128` · Δ `1` | Максимум реальных инструкций в цели, включая возврат. ≤0 не допускает ни одного тела. |
| `maxInlinePerMethod` | `64` | UI `1–512` · Δ `1` | Максимум успешных подстановок в вызывающем методе; ≤0 отключает подстановки. |
| `inlineStatic` | `true` | `true`, `false` | Разрешает встраивать статические методы. |
| `inlinePrivate` | `true` | `true`, `false` | Разрешает встраивать закрытые методы экземпляра. |
| `inlineFinal` | `true` | `true`, `false` | Разрешает встраивать финальные методы экземпляра и безопасные вызовы методов финальных классов. |
| `preserveNullCheck` | `true` | `true`, `false` | Сохраняет проверку получателя на null при встраивании вызова экземпляра. False может изменить, будет ли исключение при null. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | Массив строк | Пропускает совпавшие методы; см. [правила для методов](#filters). |

<a id="controlflow"></a>

## Поток управления и диагностика IR

<a id="controlflow-flattening"></a>

### ControlflowFlattening

`net.spartanb312.grunteon.obfuscator.process.transformers.controlflow.ControlflowFlattening.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/ControlflowFlattening.kt)

Перестраивает подходящие области Flow IR вокруг switch-диспетчеров. Совместимые блоки группируются по входным фреймам. При использовании обоих проходов ставьте ControlflowFlattening перед ControlflowJump.

Для пар числа шагов движок использует минимум 1 основной и 0 дополнительных шагов или шагов цепочки; слишком низкий максимум поднимается до минимума. Верхние пределы относятся к редактору. Небольшие числа сдерживают рост методов.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `verifyBytecode` | `true` | `true`, `false` | Проверяет выгруженный байткод JVM через ASM `BasicInterpreter`. При настройке лучше оставить включённым. |
| `flowAnalyzer` | `"Hierarchy"` | `"Basic"`, `"Hierarchy"` | `Basic` использует базовые типы JVM; `Hierarchy` уточняет фреймы по иерархии классов. Для анализа иерархии добавьте зависимости. |
| `includeMethodEntry` | `true` | `true`, `false` | Включает входной блок метода в диспетчер. |
| `includeExceptionBlocks` | `true` | `true`, `false` | Допускает защищённые блоки try/catch и обработчики в области. |
| `includeConstructors` | `false` | `true`, `false` | Включает подходящие конструкторы JVM. |
| `includeSyntheticBridgeMethods` | `true` | `true`, `false` | Включает синтетические и мостовые методы. |
| `includeDefaultHelperMethods` | `true` | `true`, `false` | Включает помощники Kotlin/JVM с суффиксом `$default`. |
| `includeUninitializedFrames` | `false` | `true`, `false` | Допускает блоки с неинициализированными значениями во входных фреймах. Для осторожной проверки JVM оставьте false. |
| `minFlattenedBlocks` | `2` | 32-битное целое | Минимум подходящих Flow-блоков в области; фактический минимум — 2. |
| `maxFlattenedBlocks` | `0` | 32-битное целое | Максимум выбранных Flow-блоков; ≤0 снимает ограничение. |
| `maxDispatcherIslands` | `0` | 32-битное целое | Максимум групп совместимых входных фреймов в области; ≤0 без ограничения. |
| `fakeCasesPerDispatcher` | `1` | 32-битное целое | Число ложных ветвей switch на группу диспетчера. Отрицательные значения действуют как 0. |
| `junkCases` | `true` | `true`, `false` | Разрешает ложным ветвям switch завершаться мусорным кодом. |
| `junkCaseChance` | `"0.35"` | `0.0–1.0` · UI Δ `0.01` | Вероятность мусорного завершения для ложной ветви при включённом `junkCases`. |
| `sharedFakeCaseTerminatorChance` | `"0.65"` | `0.0–1.0` · UI Δ `0.01` | Вероятность повторного использования ложной ветвью мусорного или бросающего исключение выхода с совместимым входным фреймом. |
| `maxJunkPreludeCalls` | `2` | UI `0–8` · Δ `1` | Максимум мусорных вызовов перед выходом. Отрицательные значения действуют как 0. |
| `assignableJunkReturns` | `true` | `true`, `false` | Использует результат открытого статического метода для мусорного возврата, если тип совместим по иерархии. |
| `naturalReferenceValues` | `true` | `true`, `false` | Разрешает естественные ссылочные значения: строки, обёртки и пустые массивы. |
| `expandedJunkCalls` | `false` | `true`, `false` | Ищет кандидатов для мусорных вызовов и в классах библиотек. |
| `minStateOpsPerCase` | `2` | 32-битное целое | Минимум встроенных операций над ключом состояния; фактически не меньше 1. |
| `maxStateOpsPerCase` | `5` | 32-битное целое | Максимум встроенных операций над ключом состояния; повышается до фактического минимума при необходимости. |
| `stateKeyMode` | `"Mixed"` | `"Inline"`, `"Processor"`, `"Mixed"` | `Inline` вычисляет ключ на месте, `Processor` использует сгенерированные методы, `Mixed` выбирает при каждом обновлении по вероятности ниже. |
| `stateKeyProcessorChance` | `"0.5"` | `0.0–1.0` · UI Δ `0.01` | Вероятность выбора сгенерированного обработчика при обновлении в режиме `Mixed`. |
| `keyProcessorComplexity` | `"Light"` | `"Light"`, `"Balanced"`, `"Heavy"` | `Light` упрощает арифметику и отключает цепочки констант. `Balanced` и `Heavy` допускают всё более сложные выражения. |
| `keyProcessorMinMainSteps` | `1` | UI `1–16` · Δ `1` | Минимум основных шагов смешивания соли в обработчике. |
| `keyProcessorMaxMainSteps` | `3` | UI `1–16` · Δ `1` | Максимум основных шагов смешивания соли в обработчике. |
| `keyProcessorMinExtraSteps` | `0` | UI `0–16` · Δ `1` | Минимум дополнительных вычислительных шагов в обработчике. |
| `keyProcessorMaxExtraSteps` | `1` | UI `0–16` · Δ `1` | Максимум дополнительных вычислительных шагов в обработчике. |
| `keyProcessorMinChainSteps` | `0` | UI `0–16` · Δ `1` | Минимум шагов цепочки констант в обработчике. |
| `keyProcessorMaxChainSteps` | `0` | UI `0–16` · Δ `1` | Максимум шагов цепочки констант в обработчике. |
| `keyProcessorNativeCandidate` | `false` | `true`, `false` | Помечает сгенерированные обработчики состояния для Native-компиляции. |
| `keyProcessorNativeCandidateRatio` | `"0.1"` | `0.0–1.0` · UI Δ `0.01` | Доля помеченных обработчиков состояния при включённом `keyProcessorNativeCandidate`. |
| `shuffleRegionBlocks` | `false` | `true`, `false` | Перемешивает физический порядок выбранных блоков. |
| `dispatcherTrailingRealBlock` | `false` | `true`, `false` | Физически ставит посторонний реальный блок после switch диспетчера, не добавляя к нему ребро switch. |
| `dispatcherTrailingRealBlockChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | Вероятность для каждого switch при включённом `dispatcherTrailingRealBlock`. |
| `maxExecutableInstructions` | `0` | 32-битное целое | Предел исполняемых инструкций метода до импорта; ≤0 отключает предел. |
| `maxFlowBlocks` | `0` | 32-битное целое | Предел импортированных Flow-блоков метода; ≤0 отключает предел. |
| `workerBatchSize` | `16` | 32-битное целое | Число классов в параллельной порции; движок использует минимум 1. |
| `logSkips` | `true` | `true`, `false` | Сообщает в отладочном журнале о пропусках при планировании и проверке лимитов. |
| `ignoreFailures` | `false` | `true`, `false` | Продолжает после сбоя метода, оставляя его без изменений; false выдаёт ошибку. |

<a id="controlflow-flattening-ssa"></a>

### ControlflowFlatteningSSA

`net.spartanb312.grunteon.obfuscator.process.transformers.controlflow.exp.ControlflowFlatteningSSA.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/exp/ControlflowFlatteningSSA.kt)

Экспериментальная реконструкция потока управления на SSA. Сначала проверьте её на узком фильтре классов.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `verifyExportedMethod` | `true` | `true`, `false` | Проверяет выгруженный байткод JVM через ASM `BasicInterpreter`. При настройке лучше оставить включённым. |
| `skipExceptionRegions` | `false` | `true`, `false` | Исключает из областей защищённые блоки и обработчики исключений. |
| `skipConstructors` | `true` | `true`, `false` | Пропускает конструкторы экземпляров с `uninitializedThis`. |
| `skipSyntheticBridgeMethods` | `true` | `true`, `false` | Пропускает синтетические и мостовые методы. |
| `skipDefaultMethods` | `true` | `true`, `false` | Пропускает помощники Kotlin с суффиксом `$default`. |
| `skipUninitializedObjectFlow` | `true` | `true`, `false` | Пропускает методы, где неинициализированные объекты пересекают рёбра потока управления. |
| `maxInstructions` | `1000` | 32-битное целое | Предел исполняемых инструкций метода; ≤0 отключает его. |
| `maxBasicBlocks` | `0` | 32-битное целое | Предел оценочного числа базовых блоков до импорта; ≤0 отключает его. |
| `maxLocals` | `64` | 32-битное целое | Предел локальных слотов JVM в методе; ≤0 отключает его. |
| `minRegionBlocks` | `2` | 32-битное целое | Минимум базовых блоков в области выравнивания; фактический минимум — 1. |
| `maxRegionBlocks` | `8` | 32-битное целое | Максимум базовых блоков в области; при необходимости повышается до фактического минимума. |
| `maxEstimatedDispatcherArgs` | `64` | 32-битное целое | Лимит оценочного числа аргументов диспетчера в области; ≤0 отключает его. |
| `parallelBatchSize` | `16` | 32-битное целое | Число классов в параллельной порции; движок использует минимум 1. |
| `logBudgetSkips` | `true` | `true`, `false` | Записывает методы, пропущенные из-за лимитов. |
| `ignoreFailures` | `false` | `true`, `false` | Продолжает после сбоя метода, оставляя его без изменений; false выдаёт ошибку. |

<a id="controlflow-jump"></a>

### ControlflowJump

`net.spartanb312.grunteon.obfuscator.process.transformers.controlflow.ControlflowJump.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/ControlflowJump.kt)

Оборачивает реальные рёбра Flow IR непрозрачными предикатами и может добавлять мосты throw/catch. Ложные пути защищены; нужны совместимые фреймы верификатора. Цели выбираются собственным classFilter. Перенесите туда нужные глобальные и Mixin-исключения.

Для пар шагов действуют те же минимумы и коррекция максимума, что в [ControlflowFlattening](#controlflow-flattening).

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `chance` | `"0.25"` | `0.0–1.0` · UI Δ `0.01` | Вероятность обернуть подходящее реальное ребро непрозрачной ветвью с мусорным кодом. |
| `mangledIfChance` | `"0.25"` | `0.0–1.0` · UI Δ `0.01` | Вероятность разложить подходящий IF на непрозрачные переходы с ложными ветвями. |
| `maxBranchesPerMethod` | `4` | UI `1–32` · Δ `1` | Максимум обычных мусорных ветвей на метод; фактически не меньше 1. `chance: "0"` отключает обычную вставку. |
| `maxMangledIfsPerMethod` | `4` | UI `0–32` · Δ `1` | Предел преобразованных IF на метод; ≤0 отключает преобразование. |
| `mangledFakeLoopChance` | `"0.35"` | `0.0–1.0` · UI Δ `0.01` | Вероятность возврата ложной ветви IF к условию вместо выхода через мусорный код. |
| `sharedJunkExitChance` | `"0.65"` | `0.0–1.0` · UI Δ `0.01` | Вероятность перехода ложной ветви после мусорной прелюдии к общему выходу. |
| `junkTerminalThrowChance` | `"0.2"` | `0.0–1.0` · UI Δ `0.01` | Вероятность выбросить `null` вместо возврата мусорного значения. |
| `dispatcherLandingJunkChance` | `"0.0"` | `0.0–1.0` · UI Δ `0.01` | Вероятность поместить ложный блок рядом со switch CFF через непрозрачное ложное ребро. Реальный путь остаётся на истинном ребре. |
| `maxDispatcherLandingJunkBlocksPerMethod` | `4` | UI `0–32` · Δ `1` | Предел ложных блоков приземления; ≤0 отключает их. Также ограничивается фактическим `maxBranchesPerMethod`. |
| `exceptionBridgeChance` | `"0.0"` | `0.0–1.0` · UI Δ `0.01` | Вероятность перенаправить подходящее реальное ребро через мост throw/catch. |
| `maxExceptionBridgesPerMethod` | `4` | UI `0–32` · Δ `1` | Предел мостов throw/catch на метод; ≤0 отключает их. |
| `predicateProcessorMinMainSteps` | `1` | UI `1–8` · Δ `1` | Минимум основных арифметических шагов обычного обработчика предиката. |
| `predicateProcessorMaxMainSteps` | `2` | UI `1–8` · Δ `1` | Максимум основных арифметических шагов обычного обработчика предиката. |
| `predicateProcessorMinExtraSteps` | `0` | UI `0–8` · Δ `1` | Минимум дополнительных шагов обычного обработчика предиката. |
| `predicateProcessorMaxExtraSteps` | `1` | UI `0–8` · Δ `1` | Максимум дополнительных шагов обычного обработчика предиката. |
| `predicateProcessorMinChainSteps` | `1` | UI `0–8` · Δ `1` | Минимум шагов кодирования констант предиката. |
| `predicateProcessorMaxChainSteps` | `2` | UI `0–8` · Δ `1` | Максимум шагов кодирования констант предиката. |
| `predicateRandomBoundChance` | `"0.15"` | `0.0–1.0` · UI Δ `0.01` | Вероятность использования в условии `ThreadLocalRandom.nextInt(bound)` с лёгким обработчиком. |
| `randomBoundPredicateMinMainSteps` | `1` | UI `1–8` · Δ `1` | Минимум основных шагов обработчика со случайным значением в пределах границы. |
| `randomBoundPredicateMaxMainSteps` | `1` | UI `1–8` · Δ `1` | Максимум основных шагов обработчика со случайным значением в пределах границы. |
| `randomBoundPredicateMinExtraSteps` | `0` | UI `0–8` · Δ `1` | Минимум дополнительных шагов обработчика со случайным значением в пределах границы. |
| `randomBoundPredicateMaxExtraSteps` | `0` | UI `0–8` · Δ `1` | Максимум дополнительных шагов обработчика со случайным значением в пределах границы. |
| `randomBoundPredicateMinChainSteps` | `1` | UI `0–8` · Δ `1` | Минимум шагов цепочки констант обработчика со случайным значением в пределах границы. |
| `randomBoundPredicateMaxChainSteps` | `1` | UI `0–8` · Δ `1` | Максимум шагов цепочки констант обработчика со случайным значением в пределах границы. |
| `predicateProcessorNativeCandidate` | `false` | `true`, `false` | Помечает сгенерированные обработчики предикатов для Native-компиляции. |
| `predicateProcessorNativeCandidateRatio` | `"0.1"` | `0.0–1.0` · UI Δ `0.01` | Доля помеченных обработчиков при включённом `predicateProcessorNativeCandidate`. |
| `maxPreludeCalls` | `2` | UI `0–8` · Δ `1` | Максимум мусорных вызовов перед выходом. Отрицательные значения действуют как 0. |
| `assignableJunkReturns` | `true` | `true`, `false` | Использует результат открытого статического метода для мусорного возврата, если тип совместим по иерархии. |
| `naturalReferenceValues` | `true` | `true`, `false` | Разрешает естественные ссылочные значения: строки, обёртки и пустые массивы. |
| `expandedJunkCalls` | `false` | `true`, `false` | Ищет кандидатов для мусорных вызовов и в классах библиотек. |
| `verifyBytecode` | `true` | `true`, `false` | Проверяет выгруженный байткод JVM через ASM `BasicInterpreter`. При настройке лучше оставить включённым. |
| `flowAnalyzer` | `"Hierarchy"` | `"Basic"`, `"Hierarchy"` | `Basic` использует базовые типы JVM; `Hierarchy` уточняет фреймы по иерархии классов. Для анализа иерархии добавьте зависимости. |
| `ignoreFailures` | `false` | `true`, `false` | Продолжает после сбоя метода, оставляя его без изменений; false выдаёт ошибку. |
| `workerBatchSize` | `16` | 32-битное целое | Число классов в параллельной порции; движок использует минимум 1. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | Массив строк | Пропускает совпавшие методы; см. [правила для методов](#filters). |

<a id="flow-ir-round-trip"></a>

### FlowIRRoundTrip

`net.spartanb312.grunteon.obfuscator.process.transformers.controlflow.roundtrip.FlowIRRoundTrip.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/roundtrip/FlowIRRoundTrip.kt)

Диагностический проход: импорт методов в Flow IR и обратный экспорт в байткод JVM. Помогает изолировать сбои импорта и экспорта.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `verifyExportedMethod` | `true` | `true`, `false` | Проверяет выгруженный байткод JVM через ASM `BasicInterpreter`. При настройке лучше оставить включённым. |
| `flowAnalyzer` | `"Hierarchy"` | `"Basic"`, `"Hierarchy"` | `Basic` использует базовые типы JVM; `Hierarchy` уточняет фреймы по иерархии классов. Для анализа иерархии добавьте зависимости. |
| `ignoreFailures` | `false` | `true`, `false` | Продолжает после сбоя метода, оставляя его без изменений; false выдаёт ошибку. |

<a id="ssa-round-trip"></a>

### SSARoundTrip

`net.spartanb312.grunteon.obfuscator.process.transformers.controlflow.roundtrip.SSARoundTrip.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/roundtrip/SSARoundTrip.kt)

Диагностический проход с импортом методов в SSA IR и обратным экспортом в байткод JVM.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `verifyExportedMethod` | `true` | `true`, `false` | Проверяет выгруженный байткод JVM через ASM `BasicInterpreter`. При настройке лучше оставить включённым. |
| `ignoreFailures` | `false` | `true`, `false` | Продолжает после сбоя метода, оставляя его без изменений; false выдаёт ошибку. |

<a id="encryption"></a>

## Константы и арифметика

<a id="arithmetic-substitute"></a>

### ArithmeticSubstitute

`net.spartanb312.grunteon.obfuscator.process.transformers.encrypt.ArithmeticSubstitute.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/encrypt/ArithmeticSubstitute.kt)

Заменяет выбранные арифметические инструкции JVM эквивалентными выражениями. Проход устарел, поскольку шаблоны легко обратить.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `chance` | `"0.3"` | `0.0–1.0` · UI Δ `0.01` | Базовая вероятность для каждой подходящей операции до динамической поправки. |
| `maxInstructions` | `16384` | 32-битное целое | Пропускает методы, достигшие этого числа узлов инструкций, и прекращает замены при достижении предела. Используйте положительное число. |
| `dynamicStrength` | `true` | `true`, `false` | Умножает вероятность на `(maxInstructions - currentSize) / maxInstructions` с ограничением 0–1. Большие методы меняются реже. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | Массив строк | Пропускает совпавшие методы; см. [правила для методов](#filters). |

<a id="number-basic-encrypt"></a>

### NumberBasicEncrypt

`net.spartanb312.grunteon.obfuscator.process.transformers.encrypt.number.NumberBasicEncrypt.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/encrypt/number/NumberBasicEncrypt.kt)

Заменяет числовые литералы выражениями, восстанавливающими значение.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `integer` | `true` | `true`, `false` | Преобразует подходящие константы `int`. |
| `integerChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | Базовая вероятность для подходящего литерала `int` при включённом `integer`. |
| `long` | `true` | `true`, `false` | Преобразует подходящие константы `long`. |
| `longChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | Базовая вероятность для подходящего литерала `long` при включённом `long`. |
| `float` | `true` | `true`, `false` | Преобразует подходящие константы `float`. |
| `floatChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | Базовая вероятность для подходящего литерала `float` при включённом `float`. |
| `double` | `true` | `true`, `false` | Преобразует подходящие константы `double`. |
| `doubleChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | Базовая вероятность для подходящего литерала `double` при включённом `double`. |
| `maxInstructions` | `16384` | 32-битное целое | Пропускает методы с таким числом узлов инструкций и выше, включая псевдоинструкции. Используйте положительный предел; ≤0 пропускает все. |
| `dynamicStrength` | `true` | `true`, `false` | Умножает вероятность на `(maxInstructions - currentSize) / maxInstructions` с ограничением 0–1. Большие методы меняются реже. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | Массив строк | Пропускает совпавшие методы; см. [правила для методов](#filters). |

<a id="string-arrayed-encrypt"></a>

### StringArrayedEncrypt (StringBasicEncrypt)

`net.spartanb312.grunteon.obfuscator.process.transformers.encrypt.string.StringArrayedEncrypt.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/encrypt/string/StringArrayedEncrypt.kt)

Хранит зашифрованные литералы в массиве класса и создаёт код JVM для их восстановления. Отображаемое имя — StringBasicEncrypt; в JSON используйте полный тип выше.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `carray` | `true` | `true`, `false` | Собирает шифротекст из массива символов вместо загрузки строкового литерала. |
| `invokeDynamics` | `true` | `true`, `false` | Также переписывает поддерживаемые места конкатенации строк через `invokedynamic`. |
| `nativeCandidate` | `false` | `true`, `false` | Помечает сгенерированные помощники JVM для последующей [Native-компиляции](#native-pipeline). Сам по себе этап не включает. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | Массив строк | Пропускает совпавшие методы; см. [правила для методов](#filters). |

<a id="miscellaneous"></a>

## Поля, параметры и дополнительные классы

<a id="declared-fields-extract"></a>

### DeclaredFieldsExtract

`net.spartanb312.grunteon.obfuscator.process.transformers.miscellaneous.DeclaredFieldsExtract.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/miscellaneous/DeclaredFieldsExtract.kt)

Переносит подходящие статические инициализаторы `ConstantValue` в `<clinit>` и очищает атрибут константы. Интерфейсы и типы аннотаций пропускаются. Настраивается только фильтр классов.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |

<a id="parameter-obfuscate"></a>

### ParameterObfuscate

`net.spartanb312.grunteon.obfuscator.process.transformers.miscellaneous.ParameterObfuscate.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/miscellaneous/ParameterObfuscate.kt)

Меняет подходящие дескрипторы и места вызова, чтобы скрыть типы параметров. Перед расширением охвата проверьте связывание с внешними вызывающими классами.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `onlyPrivateMethod` | `true` | `true`, `false` | True ограничивает выбор закрытыми методами. False рассматривает также незакрытые статические методы. |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |

<a id="trash-class-generator"></a>

### TrashClassGenerator

`net.spartanb312.grunteon.obfuscator.process.transformers.miscellaneous.TrashClassGenerator.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/miscellaneous/TrashClassGenerator.kt)

Создаёт дополнительные классы. Ниже описан встроенный поставщик genesis; внешние могут трактовать параметры иначе. Ставьте после оптимизации и перед последующими проходами обфускации.

В парах минимумов и максимумов число полей не ниже 0, а методов и шагов — не ниже 1. Максимум ниже минимума повышается.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `provider` | `"genesis"` | Строка | ID зарегистрированного поставщика или `genesis`. Неизвестный ID вызывает предупреждение и выбор genesis. |
| `providerOptions` | `[]` | Массив строк | Список строк `key=value` для внешнего поставщика. Встроенный его не использует. |
| `classCount` | `32` | UI `0–4096` · Δ `1` | Число дополнительных классов. Встроенный поставщик ограничивает его диапазоном 0–4096. |
| `packages` | `["net/spartanb312/grunteon/trash"]` | Массив строк | Набор целевых пакетов через точки или косые черты. Если итоговый набор пуст, используется путь пакета по умолчанию. |
| `mirrorInputPackages` | `false` | `true`, `false` | Использует также непустые пакеты входных классов. |
| `classPrefix` | `"Trash"` | Строка | Префикс имён созданных классов; встроенный поставщик очищает его. |
| `memberPrefix` | `"t"` | Строка | Префикс имён созданных полей и методов; встроенный поставщик очищает его. |
| `dictionary` | `"Alphabet"` | [Словарь](#dictionaries) | Источник имён; см. [словари](#dictionaries). |
| `classVersion` | `0` | UI `0–65` · Δ `1` | Основная версия class-файла, например 52 для Java 8. Положительное число используется напрямую. При ≤0 берётся минимальная входная версия (не ниже 49) или 52, если версий нет. |
| `minFields` | `1` | UI `0–64` · Δ `1` | Минимум статических полей на класс. |
| `maxFields` | `4` | UI `0–64` · Δ `1` | Максимум статических полей на класс. |
| `minMethods` | `2` | UI `1–128` · Δ `1` | Минимум сгенерированных методов на класс. |
| `maxMethods` | `6` | UI `1–128` · Δ `1` | Максимум сгенерированных методов на класс. |
| `minMethodSteps` | `2` | UI `1–64` · Δ `1` | Минимум арифметических шагов в сгенерированном int-методе. |
| `maxMethodSteps` | `8` | UI `1–64` · Δ `1` | Максимум арифметических шагов в сгенерированном int-методе. |
| `stringMethodChance` | `"0.25"` | `0.0–1.0` · UI Δ `0.01` | Вероятность возврата строки вместо int или Object. Движок ограничивает её диапазоном 0–1. |
| `generatedMarkers` | `true` | `true`, `false` | Ставит метки созданных классов и членов, которые может удалить PostProcess. |

<a id="antidebug"></a>

## Материал времени выполнения и приманки для анализа

<a id="anti-llm"></a>

### AntiLLM

`net.spartanb312.grunteon.obfuscator.process.transformers.antidebug.AntiLLM.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/antidebug/AntiLLM.kt)

Добавляет текст-приманку в метаданные, аннотации и необязательные ресурсы для средств автоматического анализа. Ставьте перед ControlflowFlattening/ControlflowJump, чтобы их мусорный код видел эти строки. Фильтр классов не ограничивает созданные ресурсы и классы-носители.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `userPhrases` | `[]` | Массив строк | Добавляет свои фразы, удаляя пробелы по краям, пустые строки и дубликаты. |
| `defaultPhrases` | `true` | `true`, `false` | Добавляет встроенные фразы. Если выключить и не задать свои, пул останется пустым. |
| `poolSize` | `128` | UI `0–4096` · Δ `1` | Запрошенный размер общего пула строк; ≤0 оставляет пул пустым. |
| `maxStringLength` | `384` | UI `64–2048` · Δ `1` | Предел символов в одной строке. Движок ограничивает его диапазоном 64–2048. |
| `feedJunkCode` | `true` | `true`, `false` | Публикует пул для последующей генерации мусорного кода, куда строки можно встроить как литералы. |
| `sourceDebug` | `true` | `true`, `false` | Добавляет текст-приманку в `SourceDebugExtension` выбранных классов. |
| `sourceDebugSize` | `1536` | UI `0–8192` · Δ `1` | Максимум добавленных символов на класс. При ≤0 отладочный текст не добавляется. |
| `classAnnotations` | `true` | `true`, `false` | Добавляет выбранным классам невидимые во время выполнения аннотации. |
| `memberAnnotations` | `true` | `true`, `false` | Добавляет методам и полям невидимые во время выполнения аннотации. |
| `maxAnnotatedMembersPerClass` | `6` | UI `0–64` · Δ `1` | Максимум аннотированных методов и отдельно полей на класс. При ≤0 не аннотируется ни то ни другое. |
| `fakeResources` | `true` | `true`, `false` | Создаёт ресурсы-приманки Markdown из непустого пула. |
| `resourceCount` | `4` | UI `0–128` · Δ `1` | Число ресурсов-приманок при включённой функции и непустом пуле; ≤0 не пишет их. |
| `resourceSize` | `4096` | UI `256–65535` · Δ `1` | Предел символов на ресурс-приманку; движок использует минимум 256. |
| `carrierClasses` | `true` | `true`, `false` | Создаёт классы-носители с открытыми статическими методами для строковых аргументов мусорного кода. |
| `carrierClassCount` | `2` | UI `0–64` · Δ `1` | Запрошенное число классов-носителей при включённой функции; ≤0 не создаёт их. |
| `carrierPackage` | `"net/spartanb312/grunteon/internal/llm"` | Строка | Пакет классов-носителей через точки или косые черты. Пустая строка использует указанный стандартный путь. |

<a id="runtime-material"></a>

### RuntimeMaterial

`net.spartanb312.grunteon.obfuscator.process.transformers.antidebug.RuntimeMaterial.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/antidebug/RuntimeMaterial.kt)

Внедряет значения времени выполнения, которые могут изменяться под влиянием признаков отладчика или агента. Для интеграции ставьте после перенаправления и перед ReferenceObfuscate. Проверяйте с обычными флагами JVM и агентами приложения.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `classChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | Вероятность внедрения для каждого выбранного класса. |
| `clinit` | `true` | `true`, `false` | Вставляет возмущение уровня класса в `<clinit>`. |
| `constructors` | `true` | `true`, `false` | Вставляет возмущение в конструкторы экземпляров. |
| `constructorLimit` | `8` | UI `0–64` · Δ `1` | Максимум изменённых конструкторов на класс; ≤0 не меняет их. |
| `detectSources` | `{}` | Объект JSON | Проверяемые источники процесса; см. [источники](#runtime-material-detect-sources). |
| `detectTokens` | `{}` | Объект JSON | Подстроки, вызывающие обнаружение; см. [токены](#runtime-material-detect-tokens). |
| `draftMaterialMetadata` | `true` | `true`, `false` | Создаёт временные метаданные, чтобы следующий ReferenceObfuscate мог использовать материал в логике ключей. |
| `nativeCandidate` | `false` | `true`, `false` | Помечает сгенерированную проверку для Native-валидации и компиляции. |

<a id="runtime-material-detect-sources"></a>

#### RuntimeMaterial · detectSources

[Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/antidebug/RuntimeMaterial.kt)

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `inputArguments` | `true` | `true`, `false` | Читает аргументы JVM через `RuntimeMXBean`. |
| `javaToolOptionsEnv` | `true` | `true`, `false` | Проверяет переменную окружения `JAVA_TOOL_OPTIONS`. |
| `jdkJavaOptionsEnv` | `true` | `true`, `false` | Проверяет переменную окружения `JDK_JAVA_OPTIONS`. |
| `javaOptionsEnv` | `true` | `true`, `false` | Проверяет переменную окружения `_JAVA_OPTIONS`. |
| `jmxRemoteProperty` | `false` | `true`, `false` | Если свойство `com.sun.management.jmxremote` задано, добавляет его имя в проверяемый текст. Для обнаружения включите также JMX-токен. |

<a id="runtime-material-detect-tokens"></a>

#### RuntimeMaterial · detectTokens

[Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/antidebug/RuntimeMaterial.kt)

Ищет подстроки в выбранных источниках без учёта регистра.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `jdwp` | `true` | `true`, `false` | Обнаруживает `jdwp`. |
| `xdebug` | `true` | `true`, `false` | Обнаруживает `-Xdebug`. |
| `xrunjdwp` | `true` | `true`, `false` | Обнаруживает `-Xrunjdwp`. |
| `noVerify` | `true` | `true`, `false` | Обнаруживает `-noverify`, `-Xverify:none` и флаги отключения локальной или удалённой проверки байткода. |
| `dtSocket` | `true` | `true`, `false` | Обнаруживает `transport=dt_socket`. |
| `dtShmem` | `true` | `true`, `false` | Обнаруживает `transport=dt_shmem`. |
| `genericAgentlib` | `false` | `true`, `false` | Обнаруживает общие аргументы `-agentlib`. Профилировщик или APM могут дать ложное срабатывание. |
| `genericAgentpath` | `false` | `true`, `false` | Обнаруживает общие аргументы `-agentpath`. Профилировщик или APM могут дать ложное срабатывание. |
| `javaAgent` | `false` | `true`, `false` | Обнаруживает `-javaagent`, в том числе штатную инструментацию. |
| `jmxRemote` | `false` | `true`, `false` | Обнаруживает `jmxremote`, в том числе при обычном мониторинге JMX. |
| `extra` | `[]` | Массив строк | Дополнительные буквальные подстроки. Пробелы по краям, пустые элементы и дубликаты удаляются; регистр приводится к нижнему. |

<a id="redirect"></a>

## Перенаправление вызовов и доступа к полям

<a id="invoke-dispatcher"></a>

### InvokeDispatcher

`net.spartanb312.grunteon.obfuscator.process.transformers.redirect.InvokeDispatcher.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/redirect/InvokeDispatcher.kt)

Направляет подходящие вызовы через сгенерированные диспетчеры. При совместном использовании ставьте перед InvokeProxy и FieldAccessProxy.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `chance` | `"0.3"` | `0.0–1.0` · UI Δ `0.01` | Вероятность для каждого подходящего вызова. |
| `maxParams` | `10` | 32-битное целое | Максимум аргументов диспетчера для формы вызова, включая получателя при его наличии. Неотрицательное целое; 0 допускает только формы без аргументов. |
| `maxHandles` | `10` | 32-битное целое | Максимум вызовов-кандидатов в группе по типу возврата на класс. Для диспетчера нужно не менее двух вызовов; при значении меньше 2 он не создаётся. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | Массив строк | Пропускает совпавшие методы; см. [правила для методов](#filters). |

<a id="invoke-proxy"></a>

### InvokeProxy

`net.spartanb312.grunteon.obfuscator.process.transformers.redirect.InvokeProxy.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/redirect/InvokeProxy.kt)

Заменяет подходящие прямые вызовы методов вызовами сгенерированных прокси.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `chance` | `"0.3"` | `0.0–1.0` · UI Δ `0.01` | Вероятность для каждого подходящего вызова. |
| `outer` | `true` | `true`, `false` | Разрешает внешний класс-прокси, если класс и метод цели открыты; иначе прокси размещается у вызывающей стороны. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | Массив строк | Пропускает совпавшие методы; см. [правила для методов](#filters). |

<a id="field-access-proxy"></a>

### FieldAccessProxy

`net.spartanb312.grunteon.obfuscator.process.transformers.redirect.FieldAccessProxy.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/redirect/FieldAccessProxy.kt)

Заменяет подходящие чтения и записи полей методами доступа.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `chance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | Вероятность для каждого подходящего доступа к полю. |
| `getStatic` | `true` | `true`, `false` | Заменяет чтение статических полей (`GETSTATIC`) геттерами. |
| `putStatic` | `true` | `true`, `false` | Заменяет запись статических полей (`PUTSTATIC`) сеттерами. |
| `getField` | `true` | `true`, `false` | Заменяет чтение полей экземпляра (`GETFIELD`) геттерами. |
| `putField` | `true` | `true`, `false` | Заменяет запись полей экземпляра (`PUTFIELD`) сеттерами. |
| `outer` | `true` | `true`, `false` | Разрешает внешний класс-прокси, если класс и поле цели открыты; иначе прокси размещается у вызывающей стороны. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | Массив строк | Пропускает совпавшие методы; см. [правила для методов](#filters). |

<a id="renaming"></a>

## Переименование

<a id="class-renamer"></a>

### ClassRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.ClassRenamer.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/ClassRenamer.kt)

Создаёт соответствия имён классов. После переименования PostProcess обновляет поддерживаемые ресурсы точек входа. Точки входа, заданные другими системами, исключайте по классам.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `dictionary` | `"Alphabet"` | [Словарь](#dictionaries) | Источник имён; см. [словари](#dictionaries). |
| `parent` | `"net/spartanb312/obf/"` | Строка | Префикс пакета JVM, например `com/acme/`. Указывайте конечную косую черту; пустая строка выбирает пакет по умолчанию. |
| `prefix` | `""` | Строка | Префикс перед сгенерированным именем. Пустая строка ничего не добавляет. |
| `reversed` | `false` | `true`, `false` | Вставляет U+202E перед простым именем, влияя на направление отображения. |
| `shuffled` | `false` | `true`, `false` | Перемешивает порядок назначения имён классам. |
| `corruptedName` | `false` | `true`, `false` | Добавляет U+0000 в выбранные имена. Обычные загрузчики или инструменты могут не принять такие записи JAR. |
| `corruptedExclusion` | `[]` | Массив строк | Шаблоны классов без префикса U+0000. Их имена всё равно могут измениться. |
| `corruptExPredicate` | `[]` | Вычисляемое; опускайте | Вычисляемый фильтр. Опускайте при ручном редактировании: сохранённый `[]` перекрывает фильтр из `corruptedExclusion`, а запись непустого фильтра может завершиться ошибкой. При необходимости правьте `corruptedExclusion` в JSON. |

<a id="field-renamer"></a>

### FieldRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.FieldRenamer.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/FieldRenamer.kt)

Переименовывает поля с проверкой коллизий по иерархии. Поля компонентов record и исключения могут сохранять всю наследуемую группу ради корректного связывания.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `dictionary` | `"Alphabet"` | [Словарь](#dictionaries) | Источник имён; см. [словари](#dictionaries). |
| `prefix` | `""` | Строка | Префикс перед сгенерированным именем. Пустая строка ничего не добавляет. |
| `reversed` | `false` | `true`, `false` | Добавляет U+200E в конец сгенерированного имени поля. |
| `shuffled` | `true` | `true`, `false` | Сохраняется, но сейчас не используется: имена назначаются в отсортированном порядке классов. |
| `heavyOverloads` | `true` | `true`, `false` | Разрешает разным дескрипторам поля получить одно имя, если это безопасно. |
| `aggressiveShadowNames` | `true` | `true`, `false` | Ослабляет проверку имён в потомках там, где это позволяют закрытые поля; коллизии наследования всё равно проверяются. |
| `excludedNames` | `["INSTANCE", "Companion"]` | Массив строк | Сохраняет эти точные имена полей независимо от класса-владельца. |
| `fieldExclusions` | `[]` | Массив строк | Сохраняет объявленные поля по точному `pkg/Owner.field` или префиксу с `**`, например `pkg/Owner.**`. Не регулярное выражение. |
| `malPrefix` | `""` | Строка | Префикс берётся из `prefix`, если явно не задан в JSON. При ручной правке `prefix` удалите это поле, чтобы старое значение не перекрыло новое. |

<a id="method-renamer"></a>

### MethodRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.MethodRenamer.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/MethodRenamer.kt)

Переименовывает методы в совместимых группах переопределения. Исключайте внешние API и проверяйте фреймворки, ищущие члены по имени.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `dictionary` | `"Alphabet"` | [Словарь](#dictionaries) | Источник имён; см. [словари](#dictionaries). |
| `enums` | `true` | `true`, `false` | Разрешает методы enum; специальные методы вроде `values` и `valueOf` защищены. |
| `interfaces` | `true` | `true`, `false` | Разрешает переименовывать методы интерфейсов, если позволяет иерархия. |
| `heavyOverloads` | `true` | `true`, `false` | Повторно использует имена методов для разных совместимых сигнатур. |
| `aggressiveShadowNames` | `true` | `true`, `false` | Допускает больше повторов в родственных классах; false проверяет имена потомков строже. |
| `solveBridge` | `true` | `true`, `false` | Согласует имена мостовых методов с их группами переопределения. |

<a id="local-var-renamer"></a>

### LocalVarRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.LocalVarRenamer.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/LocalVarRenamer.kt)

Меняет отладочные имена локальных переменных без изменения слотов. Может также удалить метаданные.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `dictionary` | `"Alphabet"` | [Словарь](#dictionaries) | Источник имён; см. [словари](#dictionaries). |
| `prefix` | `"\u202E"` | Строка | Префикс локального имени; по умолчанию U+202E в JSON-экранировании. |
| `deleteASMInfo` | `false` | `true`, `false` | Удаляет метаданные локальных переменных и параметров метода вместо переименования. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | Массив строк | Пропускает совпавшие методы; см. [правила для методов](#filters). |

<a id="mixin-class-renamer"></a>

### MixinClassRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.MixinClassRenamer.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/MixinClassRenamer.kt)

Выбирает классы из `globalConfig.mixinExclusions`, прошедшие глобальный и локальный фильтры, и обновляет указанные ресурсы Mixin JSON.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `dictionary` | `"Alphabet"` | [Словарь](#dictionaries) | Источник имён; см. [словари](#dictionaries). |
| `targetPackage` | `"net/spartanb312/obf/mixins/"` | Строка | Целевой пакет JVM. Запись через точки или косые черты нормализуется, недостающая конечная черта добавляется. |
| `prefix` | `""` | Строка | Префикс перед сгенерированным именем. Пустая строка ничего не добавляет. |
| `mixinFiles` | `["mixins.example.json"]` | Массив строк | Точные пути записей JAR к JSON-конфигурациям Mixin для обновления. |
| `refmapFiles` | `["mixins.example.refmap.json"]` | Массив строк | Точные пути записей JAR к файлам Mixin refmap для обновления. |
| `shuffled` | `false` | `true`, `false` | Перемешивает порядок назначения имён Mixin-классам. |

<a id="mixin-field-renamer"></a>

### MixinFieldRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.MixinFieldRenamer.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/MixinFieldRenamer.kt)

Переименовывает подходящие поля в той же области Mixin-классов, что и MixinClassRenamer. После включения проверьте загрузчик и привязки целей.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `dictionary` | `"Alphabet"` | [Словарь](#dictionaries) | Источник имён; см. [словари](#dictionaries). |
| `prefix` | `""` | Строка | Префикс перед сгенерированным именем. Пустая строка ничего не добавляет. |
| `shuffled` | `true` | `true`, `false` | Перемешивает поля Mixin перед назначением имён. |
| `exclusion` | `["net/spartanb312/Example1", "net/spartanb312/Example2.field"]` | Массив строк | Сопоставление по префиксу класса-владельца или `owner.field`; `**` в конце необязательны. Пустое правило совпадает со всем. |
| `excludedNames` | `["INSTANCE", "Companion"]` | Массив строк | Сохраняет эти точные имена полей независимо от класса-владельца. |
| `excludedAnnotations` | `["Lorg/spongepowered/asm/mixin/Shadow;", "Lorg/spongepowered/asm/mixin/Dynamic;"]` | Массив строк | Сохраняет поля с любым указанным дескриптором аннотации JVM, например `Lorg/spongepowered/asm/mixin/Shadow;`. |

<a id="other"></a>

## Рефлексия, ссылки и метаданные классов

<a id="reflection-support"></a>

### ReflectionSupport

`net.spartanb312.grunteon.obfuscator.process.transformers.other.ReflectionSupport.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/ReflectionSupport.kt)

Распознаёт поддерживаемые литералы рефлексии, чтобы обфускаторы строк оставили их читаемыми, а применение отображений обновило однозначные имена. Ставьте перед оптимизацией, изменением потока, шифрованием и переименованием. Внешние и динамически построенные имена исключайте отдельно.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `classLiterals` | `true` | `true`, `false` | Распознаёт литералы имён классов для `Class.forName` или `loadClass`. |
| `memberLiterals` | `true` | `true`, `false` | Распознаёт литералы имён членов в поддерживаемых вызовах `Class.getMethod`, `getField` и их вариантах для объявленных членов. |
| `methodHandleLiterals` | `true` | `true`, `false` | Распознаёт имена в поддерживаемых вызовах `MethodHandles.Lookup`, например `findVirtual` и `findGetter`. |
| `unknownOwnerFallback` | `true` | `true`, `false` | Если владелец не определён, сохраняет литерал при наличии одноимённого члена во входных классах. Для замены всё равно нужно однозначное соответствие. |

<a id="fake-synthetic-bridge"></a>

### FakeSyntheticBridge

`net.spartanb312.grunteon.obfuscator.process.transformers.other.FakeSyntheticBridge.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/FakeSyntheticBridge.kt)

Добавляет флаги synthetic и bridge к подходящим методам. При наличии этих проходов ставьте после MethodRenamer и перед ReferenceObfuscate. Некоторые фреймворки рефлексии игнорируют synthetic-методы.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |

<a id="reference-obfuscate"></a>

### ReferenceObfuscate

`net.spartanb312.grunteon.obfuscator.process.transformers.other.ReferenceObfuscate.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/ReferenceObfuscate.kt)

Скрывает подходящие цели вызовов за `invokedynamic` и сгенерированными bootstrap-методами. Для черновых метаданных ставьте RuntimeMaterial раньше.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `chance` | `"0.3"` | `0.0–1.0` · UI Δ `0.01` | Вероятность для каждого подходящего вызова. |
| `metadataClass` | `"net/spartanb312/grunteon/internal/Metadata"` | Строка | Внутреннее имя JVM сгенерированной аннотации с метаданными цели. Используйте допустимое имя через косую черту. |
| `reobfBSM` | `true` | `true`, `false` | Повторно обфусцирует сгенерированные bootstrap-методы и помощники. Игнорируется при включённом `nativePipeline.enabled`. |
| `massiveString` | `true` | `true`, `false` | Использует необычно длинное имя помощника. Игнорируется при включённом `nativePipeline.enabled`. |
| `generatedHelperNativeCandidate` | `false` | `true`, `false` | Помечает сгенерированные bootstrap-методы как Native-кандидатов и включает выборку вспомогательных методов. |
| `generatedHelperNativeCandidateRatio` | `"0.1"` | `0.0–1.0` · UI Δ `0.01` | Вероятность для каждого вспомогательного метода при включённой маркировке. Bootstrap-методы от неё не зависят. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | Массив строк | Сохраняется, но сейчас не фильтрует места вызова. Исключайте классы через `classFilter`. |

<a id="decompiler-crasher"></a>

### DecompilerCrasher

`net.spartanb312.grunteon.obfuscator.process.transformers.other.DecompilerCrasher.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/DecompilerCrasher.kt)

Заполняет отсутствующие обобщённые сигнатуры классов, методов и полей очень длинными строками. Разбирающие сигнатуры инструменты или код могут перестать работать.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `blankString` | `false` | `true`, `false` | True использует длинную строку из пробельных символов, false — обычную длинную строку. |

<a id="shuffle-members"></a>

### ShuffleMembers

`net.spartanb312.grunteon.obfuscator.process.transformers.other.ShuffleMembers.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/ShuffleMembers.kt)

Меняет порядок списков в class-файле. Это может затронуть потребителей, полагающихся на наблюдаемый порядок.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `methods` | `true` | `true`, `false` | Перемешивает список методов. |
| `fields` | `true` | `true`, `false` | Перемешивает список полей. |
| `annotations` | `true` | `true`, `false` | Перемешивает списки видимых и невидимых аннотаций классов и методов. |
| `exceptions` | `true` | `true`, `false` | Перемешивает объявленные исключения при включённом `methods`. Обработчики catch не перемешиваются. |

<a id="watermark"></a>

### Watermark

`net.spartanb312.grunteon.obfuscator.process.transformers.other.Watermark.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/Watermark.kt)

Добавляет члены с водяным знаком в выбранные классы. При включении любой метки списки имён и сообщений должны быть непустыми.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `names` | `["Grunt", "Gruntpocalypse", "Grunteon"]` | Массив строк | Варианты имён сгенерированных членов. Используйте допустимые неквалифицированные имена JVM. |
| `messages` | `["PROTECTED BY GRUNTEON", "PROTECTED BY EVERETT", "PROTECTED BY YuShengJun"]` | Массив строк | Текстовые варианты водяных знаков. |
| `fieldMark` | `true` | `true`, `false` | Добавляет поле с водяным знаком. |
| `methodMark` | `true` | `true`, `false` | Добавляет метод с водяным знаком. |

<a id="native"></a>

## Нативная обфускация и компиляция

После JVM-проходов нативный конвейер сканирует помеченные методы, проверяет их, генерирует C++/JNI, собирает библиотеку и упаковывает её с загрузчиком. PrimitiveInt, SsaDirect или FullJvm выбираются автоматически; это не значения настройки. Пометьте класс или метод аннотацией включения либо через NativeCandidate. Аннотация исключения имеет приоритет. Для динамического байткода может понадобиться NativePreProcessor.

В списках аннотаций допустимы `com.acme.Native`, `com/acme/Native` и `Lcom/acme/Native;`; они приводятся к дескрипторам JVM. В шаблонах дескрипторов NativeCandidate использует `*`, а имена проверяются по [правилам методов](#filters). Одного `methodExclude` недостаточно, чтобы активировать правило.

Установите рабочий инструментарий C++ и JDK с заголовками JNI. Для кросс-компиляции задайте `compilerMode: "Zig"` и перечислите цели, если нужны не все. Если редактор не позволяет изменить список или соответствия для целей, используйте JSON. Выходной JAR должен содержать библиотеку для ОС и архитектуры развёртывания.

<a id="native-pipeline"></a>

### Настройки нативного конвейера

[Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/nativecode/NativePipelineConfig.kt)

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `enabled` | `false` | `true`, `false` | Включает генерацию C++/JNI после JVM-проходов и перед записью JAR. Одних меток недостаточно. |
| `includedAnnotationList` | `["Lnet/spartanb312/grunteon/annotation/native/NativeIncluded;"]` | Массив строк | Помечает методы или классы как кандидатов. Встроенная метка `NativeIncluded` распознаётся даже при пустом списке. |
| `excludedAnnotationList` | `["Lnet/spartanb312/grunteon/annotation/native/NativeExcluded;"]` | Массив строк | Исключает помеченные классы или методы. Исключение имеет приоритет, `NativeExcluded` действует всегда. |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `failOnValidationError` | `false` | `true`, `false` | Прерывает задание, если хотя бы один кандидат не прошёл проверку; false пропускает отклонённых кандидатов. |
| `failOnCompileError` | `false` | `true`, `false` | Прерывает задание при ошибке компилятора; false пишет предупреждение и сохраняет тела JVM-методов до Native-этапа. |
| `cleanNativeAnnotations` | `true` | `true`, `false` | Удаляет встроенные Native-метки при успешной записи. Пользовательские и пропущенные метки могут остаться. |
| `logSkips` | `true` | `true`, `false` | Записывает каждого отклонённого кандидата и причину пропуска. |
| `backend` | `"Cpp"` | `"Cpp"`, `"Llvm"` | Реализован `Cpp`. Значение `Llvm` разбирается, но отклоняется при Native-проверке. |
| `loaderBaseInternalName` | `"net/spartanb312/grunteon/runtime/NativeLoader"` | Строка | Внутреннее имя класса JVM с `/` между непустыми сегментами. При конфликте добавляется числовой суффикс. |
| `libraryBaseName` | `"grunteon_native"` | Строка | Базовое имя файла без каталога и платформенного расширения; префикс и расширение добавляет генератор. |
| `libraryResourceDirectory` | `"grunteon/native"` | Строка | Относительный путь в JAR с разделителем `/`, без пустых сегментов, `.` и `..`. |
| `dllName` | `null` | Строка, `null` | Точное имя файла для Windows, включая расширение. `null` или пустое значение берёт имя из `libraryBaseName`. |
| `workDir` | `"build/grunteon/native"` | Строка | Доступный для записи каталог исходников, объектных файлов, библиотек и запасных заголовков JNI. |
| `splitSourceFiles` | `true` | `true`, `false` | Разбивает исходники C++, когда число принятых методов превышает `maxMethodsPerSourceFile`. |
| `maxMethodsPerSourceFile` | `16` | UI `1–4096` · Δ `1` | Порог разбиения и целевой размер файла, при группировке минимум 1. Класс не делится и может превышать цель. |
| `parallelCompileJobs` | `0` | UI `0–128` · Δ `1` | Параллельные задачи компиляции при разбиении. ≤0 подбирает число по CPU и памяти. Число исходников также ограничивает значение. |
| `optimizationLevel` | `"O1"` | `"O0"`, `"O1"`, `"O2"`, `"O3"`, `"Os"`, `"Oz"` | `O0` минимизирует оптимизацию, `O1`–`O3` усиливают её, `Os`/`Oz` уменьшают размер. MSVC использует `/Od`, `/O1` или `/O2`. |
| `stripDebugInfo` | `false` | `true`, `false` | Просит инструменты опустить или удалить отладочные данные и фильтрует конфликтующие флаги. |
| `enablePrimitiveIntrinsics` | `true` | `true`, `false` | Преобразует поддерживаемые вызовы примитивных операций JDK в FullJvm и SsaDirect непосредственно в C++ без перехода через JNI. |
| `compilerMode` | `"Auto"` | `"Auto"`, `"GnuLike"`, `"Msvc"`, `"Zig"` | `Auto` ищет по очереди `clang++`, `g++`, `clang-cl`, `cl`. `GnuLike` и `Msvc` выбирают соответствующий стиль команд; `Zig` использует `zig c++` с кросс-компиляцией. |
| `targetPlatforms` | `[]` | [NativeTargetPreset](#native-targets)[] | Только для `Zig`. `[]` собирает для всех шести целей; остальные режимы используют хост. Не повторяйте цели. |
| `jniIncludeRoot` | `null` | Строка, `null` | Каталог с `jni.h`. Если он недоступен, проверяются текущий JDK, `JAVA_HOME` и локальные JDK. |
| `jniHeaderPolicy` | `"AutoFallback"` | `"AutoFallback"`, `"RequireConfiguredTargetHeaders"` | `AutoFallback` может сгенерировать платформенный заголовок при поддерживаемом способе сборки. `RequireConfiguredTargetHeaders` требует явно задать каталог `jni_md.h` для каждой кросс-цели. |
| `targetJniIncludeDirs` | `{}` | `{ "linux-x86_64": "/path/to/include" }` | Объект соответствий ID целей каталогам с их `jni_md.h`; см. [цели](#native-targets). |
| `compilerExecutable` | `null` | Строка, `null` | Путь или команда из `PATH`; `null` или пустая строка включает поиск. Для Zig указывайте только исполняемый файл. |
| `compilerArgs` | `[]` | Массив строк | Дополнительные аргументы для всех целей, по одному аргументу на элемент массива. |
| `targetCompilerArgs` | `{}` | `{ "linux-x86_64": ["-DFLAG=1"] }` | Дополнительные аргументы по ID платформы в дополнение к `compilerArgs`. |

<a id="native-targets"></a>

### Цели Zig и ID ресурсов

Библиотеки встраиваются по пути `<libraryResourceDirectory>/<resource ID>/<library file>`. Загрузчик JVM выбирает ресурс по текущим ОС и архитектуре. Целевой триплет передаётся Zig; в объектах JSON используйте ID ресурса.

| NativeTargetPreset | ID ресурса | Цель Zig |
| --- | --- | --- |
| `WindowsX86_64` | `windows-x86_64` | `x86_64-windows-gnu` |
| `WindowsAarch64` | `windows-aarch64` | `aarch64-windows-gnu` |
| `LinuxX86_64` | `linux-x86_64` | `x86_64-linux-gnu` |
| `LinuxAarch64` | `linux-aarch64` | `aarch64-linux-gnu` |
| `MacosX86_64` | `macos-x86_64` | `x86_64-macos` |
| `MacosAarch64` | `macos-aarch64` | `aarch64-macos` |

<a id="native-pre-processor"></a>

### NativePreProcessor

`net.spartanb312.grunteon.obfuscator.process.transformers.nativecode.NativePreProcessor.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/nativecode/NativePreProcessor.kt)

Переносит динамические операции в статические помощники того же класса, где их по-прежнему связывает JVM. Помощники исключены из Native. Ставьте после проходов с динамическими инструкциями и перед NativeCandidate.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `helperPrefix` | `"__grt$indy$"` | Строка | Префикс имён мостов `invokedynamic`. |
| `constantDynamicHelperPrefix` | `"__grt$condy$"` | Строка | Префикс имён мостов `ConstantDynamic`. |
| `methodHandleHelperPrefix` | `"__grt$mh$"` | Строка | Префикс имён мостов полиморфных вызовов `MethodHandle`. |
| `bridgeMethodHandleInvokes` | `true` | `true`, `false` | Перенаправляет `MethodHandle.invoke` и `invokeExact` через статические помощники. |
| `processGeneratedMethods` | `true` | `true`, `false` | Ищет динамические инструкции и в сгенерированных методах JVM. |

<a id="native-candidate"></a>

### NativeCandidate

`net.spartanb312.grunteon.obfuscator.process.transformers.nativecode.NativeCandidate.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/nativecode/NativeCandidate.kt)

Помечает методы по первому совпавшему активному правилу. Для активации нужен шаблон метода, дескриптора или требуемая аннотация. Проверяются текущие и исходные имена классов и дескрипторы; имя метода берётся текущее.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `rules` | `[]` | Массив объектов · [Rule](#native-candidate-rule) | Упорядоченные [объекты правил](#native-candidate-rule); `[]` ничего не помечает автоматически. |
| `annotation` | `"Lnet/spartanb312/grunteon/annotation/native/NativeIncluded;"` | Строка | Добавляемая метка. Пустая строка отключает маркировку. Добавьте свою метку и в `nativePipeline.includedAnnotationList`. |
| `logMarkedMethods` | `true` | `true`, `false` | Перечисляет совпавшие методы в сводке. При false число методов всё равно записывается. |
| `logLimit` | `256` | UI `0–100000` · Δ `1` | Максимум методов в списке. При включённых подробностях ≤0 выводит все. |

<a id="native-candidate-rule"></a>

#### NativeCandidate · rules[]

[Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/nativecode/NativeCandidate.kt)

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `name` | `"user"` | Строка | Имя для сводки, не влияет на совпадение. |
| `methodInclude` | `[]` | Массив строк | [Правила для методов](#filters); пустой массив не ограничивает имена. |
| `methodExclude` | `[]` | Массив строк | [Правила для методов](#filters), отменяющие совпадение; действуют только в этом правиле. |
| `descriptorInclude` | `[]` | Массив строк | Шаблоны дескрипторов JVM; `*` совпадает с любой подстрокой, например `(*)I`. Пустой массив допускает все дескрипторы. |
| `descriptorExclude` | `[]` | Массив строк | Исключает совпавшие дескрипторы JVM. Синтаксис такой же, как у `descriptorInclude`. |
| `requiredAnnotationList` | `[]` | Массив строк | Требует хотя бы одну указанную аннотацию на классе или методе. Пустой массив не ограничивает выбор. |
| `excludedAnnotationList` | `["Lnet/spartanb312/grunteon/annotation/native/NativeExcluded;"]` | Массив строк | Любая указанная аннотация на классе или методе исключает его в этом правиле. |
| `includeGenerated` | `true` | `true`, `false` | Разрешает методы, созданные Grunteon. |
| `includeConstructors` | `false` | `true`, `false` | Разрешает пометить `<init>`; Native-проверка всё равно отклоняет тела конструкторов. |
| `includeClassInitializers` | `false` | `true`, `false` | Разрешает пометить `<clinit>`, которому нужен Native-прокси. |
| `includeInterfaceMethods` | `false` | `true`, `false` | Разрешает методы с телом в интерфейсах. Абстрактные методы по-прежнему пропускаются. |

<a id="native-example"></a>

### Пример Native

Для небольшого теста сохраните класс ниже как `ManualDemo.java` и соберите `input.jar` в тестовом каталоге. Следующая конфигурация выбирает только `ManualDemo.plus(I)I`. Для своего JAR замените владельца, имя метода и дескриптор.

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

Сохраните как `native.json`. Флаги ошибок прерывают тест вместо продолжения с байткодом JVM при отказе проверки или компиляции.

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

Запустите из тестового каталога с JAR Grunteon. В журнале должен быть один метод, переведённый в нативный код, а программа должна вывести `manual-smoke-ok`.

```sh
java --enable-native-access=ALL-UNNAMED -cp Grunteon-3.0.0-all.jar net.spartanb312.grunteon.obfuscator.MainKt --config native.json
java --enable-native-access=ALL-UNNAMED -jar output-native.jar
```

<a id="plugins"></a>

## Расширения в репозитории

Соберите JAR расширений из корня репозитория и скопируйте нужные файлы в `plugins/` рабочего каталога. Перезапустите настольное приложение перед открытием таких конфигураций. CLI загружает плагины до чтения JSON. Используйте совместимые сборки: универсальный JAR не содержит этих преобразователей.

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

`net.spartanb312.grunt.yapyap.transformers.encrypt.number.NumberSPECKEncrypt.Config` · [Исходный код](../grunt-yapyap/src/main/kotlin/net/spartanb312/grunt/yapyap/transformers/encrypt/number/NumberSPECKEncrypt.kt)

Расширение Yapyap. Кодирует числовые битовые представления через SPECK и внедряет методы восстановления во время выполнения.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `integer` | `true` | `true`, `false` | Использует SPECK32/64 для подходящих констант `int`. |
| `long` | `true` | `true`, `false` | Использует SPECK64/128 для подходящих констант `long`. |
| `float` | `true` | `true`, `false` | Применяет SPECK32/64 к исходным битам `float`. |
| `double` | `true` | `true`, `false` | Применяет SPECK64/128 к исходным битам `double`. |
| `chance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | Базовая вероятность для каждого подходящего числового литерала до динамической поправки. |
| `maxInstructions` | `16384` | 32-битное целое | Пропускает методы с таким числом узлов инструкций и выше, включая псевдоинструкции. Используйте положительный предел; ≤0 пропускает все. |
| `dynamicStrength` | `true` | `true`, `false` | Умножает вероятность на `(maxInstructions - currentSize) / maxInstructions` с ограничением 0–1. Большие методы меняются реже. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | Массив строк | Пропускает совпавшие методы; см. [правила для методов](#filters). |

<a id="number-attribute-based-encrypt"></a>

### NumberAttributeBasedEncrypt

`net.spartanb312.grunt.yapyap.transformers.encrypt.number.NumberAttributeBasedEncrypt.Config` · [Исходный код](../grunt-yapyap/src/main/kotlin/net/spartanb312/grunt/yapyap/transformers/encrypt/number/NumberAttributeBasedEncrypt.kt)

Расширение Yapyap. Собирает числовые константы в пулы класса и защищает их CP-ABE, шифрованием по атрибутам с политикой в шифротексте.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `integer` | `true` | `true`, `false` | Преобразует подходящие константы `int`. |
| `long` | `true` | `true`, `false` | Преобразует подходящие константы `long`. |
| `float` | `true` | `true`, `false` | Преобразует подходящие константы `float`. |
| `double` | `true` | `true`, `false` | Преобразует подходящие константы `double`. |
| `chance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | Вероятность добавить подходящую числовую константу в пул класса. |
| `minPoolSize` | `4` | 32-битное целое | Минимум выбранных констант для пула в классе. Указывайте положительное число не больше `maxPoolSize`. |
| `maxPoolSize` | `1024` | 32-битное целое | Максимум элементов в пуле класса; ≤0 ничего не собирает. |
| `maxInstructions` | `16384` | 32-битное целое | Пропускает методы с таким числом узлов инструкций и выше, включая псевдоинструкции. Используйте положительный предел; ≤0 пропускает все. |
| `rBits` | `256` | 32-битное целое | Положительная битовая длина порядка подгруппы jPBC типа A; без настройки спаривания оставьте значение по умолчанию. |
| `qBits` | `1536` | 32-битное целое | Положительная битовая длина базового поля jPBC типа A. Используйте значение больше `rBits`. |
| `useNative` | `true` | `true`, `false` | Пробует реализацию jPBC с нативным PBC и добавляет необязательные зависимости PBC/JNA; false использует Java. |
| `appId` | `"grunt-yapyap"` | Строка | Строка приложения в атрибуте CP-ABE `app:<appId>`. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | Массив строк | Пропускает совпавшие методы; см. [правила для методов](#filters). |

<a id="string-attribute-based-encrypt"></a>

### StringAttributeBasedEncrypt

`net.spartanb312.grunt.yapyap.transformers.encrypt.string.StringAttributeBasedEncrypt.Config` · [Исходный код](../grunt-yapyap/src/main/kotlin/net/spartanb312/grunt/yapyap/transformers/encrypt/string/StringAttributeBasedEncrypt.kt)

Расширение Yapyap. Собирает подходящие непустые строковые константы в пулы шифротекста CP-ABE по классам.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Выбирает классы для этого прохода с помощью [фильтра классов](#filters). |
| `chance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | Вероятность добавить подходящую строковую константу в пул класса. |
| `minPoolSize` | `2` | 32-битное целое | Минимум выбранных констант для пула в классе. Указывайте положительное число не больше `maxPoolSize`. |
| `maxPoolSize` | `512` | 32-битное целое | Максимум элементов в пуле класса; ≤0 ничего не собирает. |
| `maxInstructions` | `16384` | 32-битное целое | Пропускает методы с таким числом узлов инструкций и выше, включая псевдоинструкции. Используйте положительный предел; ≤0 пропускает все. |
| `rBits` | `256` | 32-битное целое | Положительная битовая длина порядка подгруппы jPBC типа A; без настройки спаривания оставьте значение по умолчанию. |
| `qBits` | `1536` | 32-битное целое | Положительная битовая длина базового поля jPBC типа A. Используйте значение больше `rBits`. |
| `useNative` | `true` | `true`, `false` | Пробует реализацию jPBC с нативным PBC и добавляет необязательные зависимости PBC/JNA; false использует Java. |
| `appId` | `"grunt-yapyap"` | Строка | Строка приложения в атрибуте CP-ABE `app:<appId>`. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | Массив строк | Пропускает совпавшие методы; см. [правила для методов](#filters). |

<a id="glsl-obfuscator"></a>

### GlslObfuscator

`net.spartanb312.grunt.glsl.transformers.GlslObfuscator.Config` · [Исходный код](../grunt-glsl/src/main/kotlin/net/spartanb312/grunt/glsl/transformers/GlslObfuscator.kt)

Расширение GLSL для выбранных ресурсов шейдеров UTF-8. Подключаемые файлы тоже должны проходить фильтр ресурсов. Если коэффициент доступен только для чтения в редакторе, меняйте его в JSON.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `pathInclude` | `["**.glsl", "**.vert", "**.frag", "**.vsh", "**.fsh", "**.geom", "**.tesc", "**.tese", "**.comp", "**.csh"]` | Массив строк | Правила ресурсов JAR: точный путь, `**` для всех, `**.frag` для суффикса, `shaders/**` для префикса. Пустой массив ничего не выбирает. |
| `pathExclude` | `["META-INF/**"]` | Массив строк | Совпавшие ресурсы исключаются даже при включении. Синтаксис как у `pathInclude`. |
| `includeRoots` | `["", "shaders", "assets/minecraft/shaders"]` | Массив строк | Упорядоченные корни ресурсов для поиска включений в угловых скобках. `""` — корень архива. |
| `preserveNames` | `["main", "gl_*"]` | Массив строк | Сохраняемые имена: точное совпадение или `*` с одного края для префикса либо суффикса. Один `*` подходит ко всем. |
| `renameLocals` | `true` | `true`, `false` | Переименовывает подходящие локальные переменные и их использования. |
| `renameParameters` | `true` | `true`, `false` | Переименовывает подходящие параметры функций и их использования. |
| `renamePrivateFunctions` | `true` | `true`, `false` | Переименовывает подходящие закрытые функции шейдеров. Сохраняемые и внешне видимые имена не меняются. |
| `inlineEnabled` | `true` | `true`, `false` | Включает встраивание подходящих закрытых листовых функций в места вызова. |
| `inlineMaxStatements` | `8` | 32-битное целое | Максимум операторов в кандидате на встраивание, включая конечный return; ≤0 не допускает ни одного. |
| `inlineMaxCallSitesPerFunction` | `16` | 32-битное целое | Отклоняет функцию, если число заменяемых мест превышает предел; ≤0 отключает замены. |
| `inlineMaxExpansionRatio` | `1.5` | Число | Максимальное отношение числа символов замены к исходному в исправлениях функции. Используйте положительное число JSON; 1 не допускает чистого роста. |
| `removeFullyInlinedPrivateFunctions` | `true` | `true`, `false` | Удаляет закрытую функцию, если все обнаруженные вызовы можно встроить. |
| `failOnMissingIncludes` | `false` | `true`, `false` | Прерывает работу при неразрешённом включении; false предупреждает и продолжает. |

<a id="postprocess"></a>

## Постобработка

<a id="post-process"></a>

### PostProcess

`net.spartanb312.grunteon.obfuscator.process.transformers.PostProcess.Config` · [Исходный код](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/PostProcess.kt)

Обновляет поддерживаемые метаданные JAR после переименования и удаляет внутренние метки и фиктивные инструкции. Ставьте последним в цепочке JVM.

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Фильтр классов](#filters) | Ограничивает только очистку аннотаций. Перезапись ресурсов и удаление фиктивных инструкций не зависят от фильтра. |
| `manifest` | `true` | `true`, `false` | Обновляет заданные атрибуты точек входа в `META-INF/MANIFEST.MF`. |
| `pluginMain` | `true` | `true`, `false` | Обновляет строку `main:` в Bukkit `plugin.yml`. |
| `bungeeMain` | `true` | `true`, `false` | Обновляет строку `main:` в `bungee.yml`. |
| `fabricMain` | `true` | `true`, `false` | Обновляет поддерживаемые точки входа в `fabric.mod.json`. |
| `velocityMain` | `true` | `true`, `false` | Обновляет `main` в `velocity-plugin.json`. |
| `manifestReplace` | `["Main-Class:", "Launch-Entry:"]` | Массив строк | Точные префиксы строк манифеста с двоеточием. Используются только при включённом `manifest`. |

<a id="desktop"></a>

## Настройки настольного приложения

**Settings** записывает параметры приложения в `app_config.json`, а последний путь — в `app_state.json`. Это отдельные файлы от JSON проекта из **Save Config**. Параметры сохраняются вскоре после изменения и при выходе.

Windows: `%APPDATA%/Grunteon` (запасной путь `~/AppData/Roaming/Grunteon`). macOS: `~/Library/Application Support/Grunteon`. Linux: `$XDG_CONFIG_HOME/Grunteon` (запасной путь `~/.config/Grunteon`).

<a id="app-config"></a>

### AppConfig

[Исходный код](../grunt-ui/src/main/kotlin/net/spartanb312/grunteon/ui/Models.kt)

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `startupAction` | `"LoadLastConfig"` | `"LoadLastConfig"`, `"NewConfig"` | `LoadLastConfig` открывает последнюю конфигурацию, а при ошибке создаёт новую; `NewConfig` начинает с пустой. |
| `language` | `"English"` | `"Arabic"`, `"ChineseCN"`, `"ChineseTW"`, `"English"`, `"French"`, `"German"`, `"Japanese"`, `"Korean"`, `"Polish"`, `"Portuguese"`, `"Russian"`, `"Spanish"` | Язык интерфейса. Отсутствующие переводы заменяются английскими; языки руководства от этого не зависят. |
| `uiScale` | `"1"` | UI `0.5–4.0` · Δ `0.1` | Масштаб всей компоновки. При ручном редактировании используйте положительные значения в диапазоне интерфейса. |
| `fontScale` | `"1"` | UI `0.5–4.0` · Δ `0.1` | Масштаб текста. При ручном редактировании используйте положительные значения в диапазоне интерфейса. |
| `themeMode` | `"Auto"` | `"Auto"`, `"Dark"`, `"Light"` | `Auto` следует системной теме; `Dark` и `Light` задают её явно. |
| `uiLogLevel` | `"Info"` | `"Info"`, `"Debug"` | Минимальный уровень журнала запуска. `Debug` показывает диагностические сообщения, скрытые при `Info`. |

<a id="app-state"></a>

### AppState

[Исходный код](../grunt-ui/src/main/kotlin/net/spartanb312/grunteon/ui/Models.kt)

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `configPath` | `null` | Путь, `null` | Путь к последней открытой или сохранённой конфигурации проекта. `null` означает, что последнего проекта нет. |

<a id="backend"></a>

## Необязательный HTTP-сервер

В репозитории есть отдельный сервис Spring Boot с очередью Redis. Запустите доступный Redis, затем соберите и запустите сервис на JDK 25. Используйте доверенные конфигурации: каждое задание выполняется в отдельном Java-процессе.

```sh
./gradlew :grunt-backend:bootJar
```

```powershell
.\gradlew.bat :grunt-backend:bootJar
```

```sh
java --enable-native-access=ALL-UNNAMED -jar grunt-backend/build/libs/grunt-backend.jar
```

Форма задания доступна на `http://localhost:8080/`. API принимает multipart-запрос `POST /api/jobs` с `config`, `input` и необязательным `libs`. Статус — `GET /api/jobs/{jobId}`, результат — `GET /api/jobs/{jobId}/result`. Рабочий процесс подставляет серверные пути вместо input/output/libs и упаковывает имеющиеся выходные файлы, отображения, журнал и нормализованную конфигурацию.

Ниже указаны значения конфигурации сервиса. Они задаются в Spring отдельно от JSON проекта.

[Исходный код](../grunt-backend/src/main/resources/application.yml) · [Исходный код](../grunt-backend/src/main/kotlin/net/spartanb312/grunteon/backend/BackendApplication.kt)

| Параметр | По умолчанию | Значения | Действие |
| --- | --- | --- | --- |
| `server.port` | `8080` | `1–65535` | Порт приёма HTTP. |
| `server.servlet.multipart.max-file-size` | `512MB` | Размер данных, например `512MB` | Максимальный размер одного файла multipart. |
| `server.servlet.multipart.max-request-size` | `2048MB` | Размер данных, например `512MB` | Максимальный общий размер multipart-запроса. |
| `spring.data.redis.host` | `localhost` | Строка | Имя хоста или IP-адрес Redis. |
| `spring.data.redis.port` | `6379` | `1–65535` | Порт подключения к Redis. |
| `grunteon.backend.work-dir` | `work/backend-jobs` | Путь | Доступный для записи каталог заданий и результатов. |
| `grunteon.backend.queue-key` | `grunteon:jobs:queue` | Строка | Ключ Redis для ожидающих заданий; используйте разные ключи для отдельных очередей. |
| `grunteon.backend.job-key-prefix` | `grunteon:jobs:` | Строка | Префикс перед ID задания в ключах метаданных Redis. |
| `grunteon.backend.worker-concurrency` | `2` | 32-битное целое | Число слотов рабочих процессов; значения меньше 1 считаются равными 1. |
| `grunteon.backend.java-executable` | `""` | Строка | Путь или команда Java. Пустое значение использует Java, на которой запущен сервер. |
| `grunteon.backend.worker-java-options` | `["-Xmx4G"]` | Список строк | Аргументы JVM рабочего процесса, по одному на элемент списка. |
| `grunteon.backend.worker-timeout-seconds` | `0` | 64-битное целое | Лимит времени рабочего процесса в секундах; ≤0 означает без ограничения. |

<a id="troubleshooting"></a>

## Устранение неполадок

- **JAR не запускается:** сравните с неизменённым входом. Проверьте зависимости и ресурс точки входа, исключите API или классы, используемые рефлексией, и отключите последний добавленный проход. На время диагностики не искажайте архив и имена.
- **Проход ничего не меняет:** проверьте, что он включён, а также точный `type`, фильтры, исключения по аннотациям, пределы и вероятность. Начните с одного класса и одного прохода.
- **Нет нативной библиотеки или она не загружается:** проверьте журналы сканирования и компиляции, инструментарий C++, пути заголовков JNI и ресурс для нужной ОС и архитектуры. Включите флаги ошибок, если возврат к JVM недопустим.
- **Неизвестный тип конфигурации:** проверьте полное имя типа и убедитесь, что нужные JAR плагинов были найдены до открытия настроек.

<a id="source-reference"></a>

## Указатель исходного кода

Ссылки над таблицами ведут к реализации. Значения по умолчанию и диапазоны соответствуют текущей схеме; при описании также учитывались проектные документы. При расхождении приведено поведение этой ветки.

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

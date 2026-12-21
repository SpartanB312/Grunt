# Grunteon

[English](README.md) · [正體中文](README.zh-TW.md) · [简体中文](README.zh-CN.md) · [Deutsch](README.de.md) · **Русский** · [日本語](README.ja.md)

**Обфускатор JVM-байткода и платформа преобразований на Kotlin — третье поколение [Grunt](https://github.com/SpartanB312/Grunt).**

Grunteon объединяет параллельный конвейер преобразований, Flow IR, SSA IR и встроенный конвейер C++/JNI. Он меняет поток управления JVM, шифрует константы, скрывает ссылки, переименовывает классы и члены и компилирует выбранные методы в нативные библиотеки, упакованные в выходной JAR. Настольный редактор на Compose и CLI с конфигурацией JSON используют один движок; дополнительный HTTP-бэкенд обрабатывает задания через очередь.

Grunteon 3.0.0 находится в разработке. Работа над этим поколением началась в ноябре 2025 года. Экспериментальные возможности и незавершённые задачи перечислены в разделе [состояние разработки](#status).

## Содержание

- [Возможности](#features)
- [Поток управления и IR](#controlflow)
- [Нативная обфускация](#native)
- [Конвейер обработки](#pipeline)
- [Быстрый старт](#quick-start)
- [Расширения](#extensions)
- [Структура репозитория](#repository)
- [Состояние разработки](#status)
- [Документация](#documentation)
- [Сообщество](#community)
- [Лицензия](#license)
- [Stargazers · История звёзд GitHub](#stargazers)

<a id="features"></a>

## Возможности

[Встроенный реестр](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/TransformerRegistry.kt) содержит **38 трансформеров**, включая диагностику и постобработку. Yapyap и GLSL добавляют **4 необязательных трансформера**. У каждого элемента своя конфигурация и позиция в конвейере.

| Область | Трансформеры | Назначение |
| --- | --- | --- |
| [Поток управления](manual/USER_GUIDE.ru.md#controlflow) | `ControlflowFlattening`, `ControlflowJump`, `ControlflowFlatteningSSA` | Уплощение через диспетчеры, непрозрачные ветвления, ложные пути и экспериментальное уплощение областей SSA. |
| [Диагностика IR](manual/USER_GUIDE.ru.md#flow-ir-round-trip) | `FlowIRRoundTrip`, `SSARoundTrip` | Импорт и экспорт методов через IR для проверки преобразования и верификации. |
| [Константы и арифметика](manual/USER_GUIDE.ru.md#encryption) | `NumberBasicEncrypt`, `StringArrayedEncrypt`, `ArithmeticSubstitute` | Замена числовых констант и арифметических выражений; перенос строк в зашифрованные пулы с генерируемым кодом декодирования. `StringArrayedEncrypt` отображается как **StringBasicEncrypt**. |
| [Перенаправление вызовов](manual/USER_GUIDE.ru.md#redirect) | `InvokeProxy`, `FieldAccessProxy`, `InvokeDispatcher` | Создание прокси для методов и доступа к полям, объединение вызовов через диспетчеры. |
| [Переименование](manual/USER_GUIDE.ru.md#renaming) | `ClassRenamer`, `FieldRenamer`, `MethodRenamer`, `LocalVarRenamer`, `MixinClassRenamer`, `MixinFieldRenamer` | Переименование классов и членов с настраиваемыми словарями, анализом иерархии методов и отдельной обработкой Mixin. |
| [Материал времени выполнения и приманки](manual/USER_GUIDE.ru.md#antidebug) | `RuntimeMaterial`, `AntiLLM` | Создание зависимого от среды ключевого материала для обфускации ссылок либо внедрение строк, аннотаций и ресурсов, отвлекающих анализ. |
| [Оптимизация и очистка](manual/USER_GUIDE.ru.md#optimization) | `ClassShrink`, `DeadCodeRemove`, `EnumOptimize`, `KotlinClassShrink`, `MethodInliner`, `SourceDebugInfoHide`, `StringEqualsOptimize` | Удаление выбранных метаданных и избыточных инструкций, встраивание подходящих методов и специальные преобразования enum и строк. |
| [Поля, параметры и дополнительные классы](manual/USER_GUIDE.ru.md#miscellaneous) | `DeclaredFieldsExtract`, `ParameterObfuscate`, `TrashClassGenerator` | Перенос подходящих инициализаторов статических констант в `<clinit>`, скрытие типов параметров и создание дополнительных классов. |
| [Рефлексия и структура классов](manual/USER_GUIDE.ru.md#other) | `ReflectionSupport`, `ReferenceObfuscate`, `DecompilerCrasher`, `FakeSyntheticBridge`, `ShuffleMembers`, `Watermark` | Сохранение и обновление распознанных литералов рефлексии; скрытие ссылок на методы через `invokedynamic`; изменение метаданных, флагов и порядка членов; добавление водяных знаков. |
| [Подготовка нативного кода](manual/USER_GUIDE.ru.md#native) | `NativePreProcessor`, `NativeCandidate` | Перенос динамических операций JVM в Java-мосты и маркировка методов для нативной компиляции. |
| [Постобработка ресурсов](manual/USER_GUIDE.ru.md#post-process) | `PostProcess` | Обновление точек входа в манифесте, `plugin.yml`, `bungee.yml`, `fabric.mod.json` и `velocity-plugin.json` с учётом переименования; удаление внутренних маркеров преобразований. |

Фильтры классов и членов, а также словари имён определяют область преобразований и создаваемые имена. Настольный редактор показывает зарегистрированные типы конфигурации, включая настройки плагинов, и сохраняет задания в JSON. [Руководство пользователя](manual/USER_GUIDE.ru.md) объясняет смысл каждой настройки, значение по умолчанию, допустимые значения и практические ограничения.

<a id="controlflow"></a>

## Поток управления и IR

**Flow IR** сохраняет инструкции JVM, фреймы стека и локальных переменных, рёбра потока управления и области исключений. `ControlflowFlattening` выбирает область и группирует блоки с совместимыми входными фреймами в острова диспетчеризации. Мосты состояния перенаправляют входящие рёбра через диспетчеры. Настройки охватывают вычисление ключей состояния в генерируемых методах-процессорах, ложные ветви switch, общие завершающие блоки ложных путей, перемешивание блоков и посторонние блоки под switch диспетчера.

`ControlflowJump` добавляет непрозрачные ветвления, изменённые условные переходы, ложные циклы, мусорные блоки у точек входа в диспетчер и необязательные мосты через исключения. Процессоры предикатов могут использовать случайные значения с заданными границами во время выполнения, сохраняя известный результат ветвления. Сгенерированные вспомогательные методы ключей состояния и предикатов можно пометить для нативного этапа.

**SSA IR** явно моделирует значения и аргументы блоков. Она используется для экспериментального уплощения областей и прямой трансляции скалярных операций в нативном бэкенде. Проходы Flow/SSA round-trip служат для диагностики; преобразования потока управления также предлагают проверку байткода и ограничения размера или сложности методов.

Реализация: [граф Flow](grunt-ir/src/main/kotlin/net/spartanb312/grunt/ir/flow/core/FlowGraph.kt) · [уплощение Flow](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/process/FlowControlFlowFlattener.kt) · [трансформер Jump](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/ControlflowJump.kt) · [представление SSA](grunt-ir/src/main/kotlin/net/spartanb312/grunt/ir/ssa/core/SSAFunction.kt)

<a id="native"></a>

## Нативная обфускация

Нативный конвейер выполняется после JVM-преобразований. `NativePreProcessor` переносит `invokedynamic`, `ConstantDynamic` и выбранные вызовы `MethodHandle` во вспомогательные Java-мосты. Правила `NativeCandidate` или включающие аннотации выбирают методы; сканер и валидатор определяют, какие из них можно транслировать.

У C++-бэкенда три пути трансляции:

| Путь | Область применения | Генерируемая реализация |
| --- | --- | --- |
| `PrimitiveInt` | Ограниченное подмножество статических методов с `int` | Прямые целочисленные выражения с небольшим числом зависимостей времени выполнения. |
| `SsaDirect` | Подходящие статические методы с примитивными скалярными значениями и SSA | Переменные и поток управления C++ из значений SSA, ветвлений и аргументов блоков. |
| `FullJvm` | Поддерживаемые экземплярные/статические методы, ссылки, поля, вызовы, массивы, исключения и мониторы | Перевод инструкций JVM в C++ с JNI-помощниками; прокси для методов интерфейсов и инициализаторов классов. |

Поддержка времени выполнения включает кэши дескрипторов классов и членов, отслеживание локальных ссылок, диспетчеризацию исключений, работу с мониторами и интринсики примитивных операций. Генерируемый C++ можно разделить на несколько исходных файлов. Режимы компиляции охватывают компиляторы со стилем GNU, MSVC и Zig; для Zig есть целевые профили Windows, Linux и macOS на x86-64 и AArch64.

После успешной компиляции Grunteon встраивает библиотеки, добавляет загрузчик с выбором платформы и переписывает принятые методы. Нативная компиляция по умолчанию выключена. Неподдерживаемые методы по умолчанию пропускаются; при ошибке компилятора методы сохраняются в виде JVM-байткода. Настройки ошибок позволяют вместо этого прервать задание. Правила выбора, инструменты и цели описаны в разделе [нативная конфигурация и пример](manual/USER_GUIDE.ru.md#native).

Реализация: [валидатор](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/nativecode/NativeValidator.kt) · [C++-бэкенд](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/nativecode/NativeCppBackend.kt) · [компилятор](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/nativecode/NativeCompiler.kt) · [исполнитель нативного конвейера](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/nativecode/NativePipelineRunner.kt)

<a id="pipeline"></a>

## Конвейер обработки

```mermaid
flowchart LR
    WorkResources --> JvmObfuscation
    JvmObfuscation --> NativeObfuscation
    NativeObfuscation --> FinalOutput
```

1. **Загрузка входных данных и зависимостей.** Входные классы и ресурсы образуют рабочий набор для результата. Библиотечные классы предоставляют сведения для разрешения ссылок и анализа иерархий; JAR-файлы зависимостей не копируются в результат.
2. **Построение JVM-конвейера.** Включённые элементы сохраняют заданный порядок. Движок проверяет правила порядка и отклоняет недопустимые сочетания. Соседние параллельные операции над классами объединяются в пакеты; последовательные операции и барьеры синхронизируют работу.
3. **Применение сопоставлений и взаимодействующих проходов.** Трансформеры переименования собирают сопоставления; после последнего такого трансформера движок вставляет `MappingApplier`. `ReflectionSupport` заранее записывает распознанные литералы, чтобы обновить их при применении сопоставлений. `RuntimeMaterial` передаёт ключевой материал в `ReferenceObfuscate`; `PostProcess` обновляет поддерживаемые точки входа в ресурсах.
4. **Необязательный нативный этап и запись JAR.** Нативная компиляция получает уже преобразованные классы. Выходной архив включает сгенерированные классы и ресурсы и учитывает настройки упаковки.

Реализация: [движок](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/Grunteon.kt) · [параллельное планирование](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/PipelineBuilder.kt) · [этапы выполнения](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/pipeline/InternalStages.kt)

<a id="quick-start"></a>

## Быстрый старт

### Требования и сборка

Для сборки и запуска этой версии используйте **JDK 25**. Универсальный настольный JAR включает компоненты Compose для **Windows x64, Linux x64, macOS x64 и macOS arm64**. Цели нативного вывода настраиваются отдельно.

Загрузите артефакт `grunteon-ui-universal-jar` из успешного [запуска Grunteon CI](https://github.com/SpartanB312/Grunt/actions/workflows/gradle.yml) или соберите его из корня репозитория. Выполняйте две команды отдельно, чтобы упаковка использовала свежие JAR-файлы основных модулей.

```sh
./gradlew :grunt-bootstrap:jar :grunt-index:jar :grunt-ir:jar :grunt-main:jar
./gradlew :grunt-ui:packageUniversalUberJar
```

Windows PowerShell:

```powershell
.\gradlew.bat :grunt-bootstrap:jar :grunt-index:jar :grunt-ir:jar :grunt-main:jar
.\gradlew.bat :grunt-ui:packageUniversalUberJar
```

Результат: `grunt-ui/build/compose/jars/Grunteon-3.0.0-all.jar`.

### Настольный редактор

Запустите из каталога с JAR:

```sh
java --enable-native-access=ALL-UNNAMED -jar Grunteon-3.0.0-all.jar
```

1. В **General** выберите входной JAR, добавьте зависимости в **Libraries** и укажите отдельный путь для результата.
2. В **Editor** добавьте трансформеры, измените настройки и задайте порядок. Начните с нужных возможностей; по умолчанию задание не содержит трансформеров.
3. Если нужна нативная компиляция, настройте **Native**, затем используйте **Save Config** и **Run Obfuscation**. Проверьте журнал и запустите результат в его обычной среде или приложении-хосте.

### Командная строка

Тот же JAR содержит CLI. Поместите рядом `input.jar` и сохраните пример как `config.json`. Он шифрует числовые и строковые константы и выполняет постобработку ресурсов. При необходимости внесите реальные пути зависимостей в `libs`.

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

Поддерживаются `--config <path>` и `--config=<path>`; по умолчанию читается `config.json`. Относительные пути отсчитываются от рабочего каталога процесса. Для более сложного задания сохраните конфигурацию в редакторе и передайте этот JSON в CLI. Перед добавлением других проходов прочитайте раздел [конфигурация и правила порядка](manual/USER_GUIDE.ru.md#configuration).

<a id="extensions"></a>

## Расширения

| Плагин | Трансформеры | Назначение |
| --- | --- | --- |
| [Yapyap](manual/USER_GUIDE.ru.md#plugins) | `NumberSPECKEncrypt`, `NumberAttributeBasedEncrypt`, `StringAttributeBasedEncrypt` | Шифрование чисел SPECK и атрибутные числовые/строковые пулы с генерируемыми помощниками времени выполнения. |
| [GLSL](manual/USER_GUIDE.ru.md#glsl-obfuscator) | `GlslObfuscator` | Обработка ресурсов шейдеров: разрешение include, переименование локальных переменных, параметров и приватных функций, встраивание подходящих функций. Помечен как находящийся в разработке. |

Соберите JAR-файлы плагинов отдельно:

```sh
./gradlew :grunt-yapyap:jar :grunt-glsl:jar
```

```powershell
.\gradlew.bat :grunt-yapyap:jar :grunt-glsl:jar
```

Скопируйте нужные JAR из `build/libs/` соответствующих модулей в `plugins/` рабочего каталога приложения и перезапустите его. При обнаружении проверяются метаданные манифеста, версия API и зависимости, затем регистрируются трансформеры. Плагины должны загрузиться до разбора конфигурации с их типами. Эти реализации плагинов не входят в основной UI JAR.

Для собственных расширений начните с [GruntPlugin](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/plugin/GruntPlugin.kt), [PluginContext](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/plugin/PluginContext.kt) и [точки входа GLSL](grunt-glsl/src/main/kotlin/net/spartanb312/grunt/glsl/GlslPlugin.kt).

<a id="repository"></a>

## Структура репозитория

| Модуль | Ответственность | Точка входа |
| --- | --- | --- |
| `grunt-main` | Движок, конфигурация, трансформеры, анализ иерархий и нативный конвейер | [Grunteon.kt](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/Grunteon.kt) |
| `grunt-ir` | Flow/SSA IR, импорт/экспорт JVM, верификаторы и инструменты IR | [Сборка модуля](grunt-ir/build.gradle.kts) |
| `grunt-index` | Индексация метаданных классов и членов, сериализация `.gi` | [Точка входа индексатора](grunt-index/src/main/kotlin/net/spartanb312/grunteon/index/Main.kt) |
| `grunt-bootstrap` | Начальная загрузка и загрузка внешних классов для плагинов | [ExternalClassLoader](grunt-bootstrap/src/main/java/net/spartanb312/everett/bootstrap/ExternalClassLoader.java) |
| `grunt-ui` | Настольное приложение Compose Fluent и редактор конфигурации | [App.kt](grunt-ui/src/main/kotlin/net/spartanb312/grunteon/ui/App.kt) |
| `grunt-backend` | HTTP API на Spring Boot, очередь Redis, отдельные JVM-воркеры и загрузка результатов | [Руководство по бэкенду](manual/USER_GUIDE.ru.md#backend) |
| `grunt-yapyap` | Необязательный пакет расширений шифрования | [Yapyap.kt](grunt-yapyap/src/main/kotlin/net/spartanb312/grunt/yapyap/Yapyap.kt) |
| `grunt-glsl` | Разбор, анализ, переименование и встраивание в шейдерах | [GlslProcessor.kt](grunt-glsl/src/main/kotlin/net/spartanb312/grunt/glsl/shader/GlslProcessor.kt) |
| `grunt-testcase` | Java-программы для тестирования трансформеров | [Сборка модуля](grunt-testcase/build.gradle.kts) |

<a id="status"></a>

## Состояние разработки

- `ControlflowFlatteningSSA` скрыт из обычного списка трансформеров и помечен **Experimental**. Проходы Flow/SSA round-trip служат для диагностики.
- `NativePreProcessor`, `NativeCandidate` и `GlslObfuscator` помечены в исходниках **Developing**. Возможность нативной трансляции проверяется для каждого метода; выбор кандидата не гарантирует преобразования.
- `Cpp` — реализованный нативный бэкенд. `Llvm` — зарезервированное значение конфигурации без реализации.
- Извлечение пула констант и аутентификация HardwareID остаются незавершёнными пунктами плана проекта.

Выбор преобразований влияет на размер, стоимость выполнения и совместимость. Поддержка рефлексии работает с распознанными литералами, а не с произвольно вычисляемыми именами. `EnumOptimize` удаляет копирование массива в `values()`; `StringEqualsOptimize` заменяет сравнения сравнением хешей. Наблюдаемые семантические отличия описаны рядом с настройками этих проходов в руководстве.

<a id="documentation"></a>

## Документация

Для каждого языка есть одно полное руководство: установка, синтаксис конфигурации, настройки всех трансформеров, нативный конвейер, плагины, параметры интерфейса, бэкенд и устранение неполадок.

| Язык | README | Руководство пользователя |
| --- | --- | --- |
| English | [README](README.md) | [User guide](manual/USER_GUIDE.md) |
| 正體中文 | [README](README.zh-TW.md) | [使用者手冊](manual/USER_GUIDE.zh-TW.md) |
| 简体中文 | [README](README.zh-CN.md) | [用户手册](manual/USER_GUIDE.zh-CN.md) |
| Deutsch | [README](README.de.md) | [Benutzerhandbuch](manual/USER_GUIDE.de.md) |
| Русский | [README](README.ru.md) | [Руководство пользователя](manual/USER_GUIDE.ru.md) |
| 日本語 | [README](README.ja.md) | [ユーザーガイド](manual/USER_GUIDE.ja.md) |

Быстрые ссылки: [глобальные настройки](manual/USER_GUIDE.ru.md#global-config) · [фильтры](manual/USER_GUIDE.ru.md#filters) · [словари](manual/USER_GUIDE.ru.md#dictionaries) · [нативная конфигурация](manual/USER_GUIDE.ru.md#native-pipeline) · [устранение неполадок](manual/USER_GUIDE.ru.md#troubleshooting).

<a id="community"></a>

## Сообщество

Вопросы и предложения: [Discord](https://discord.gg/ysB2fMfeYW) или группа QQ `554702632`. О воспроизводимых проблемах сообщайте через [GitHub Issues](https://github.com/SpartanB312/Grunt/issues), по возможности приложив конфигурацию, журнал и минимальный входной пример.

<a id="license"></a>

## Лицензия

[Grunteon License 1.0](LICENSE.md) — **модифицированная версия Apache License 2.0**. Она разрешает коммерческое и некоммерческое использование всего проекта, включая ядро, расширение Yapyap и реализацию нативного кода.

[Anthropic, PBC, её аффилированные лица и те, кто действует от их имени](LICENSE.md#anthropic-exclusion), не получают лицензии на использование Grunteon в каких-либо целях.

**Мы приветствуем использование Grunteon всеми остальными ИИ-компаниями.** [Лицензия](LICENSE.md#use-by-ai-companies) прямо разрешает им использовать все компоненты для обучения, дообучения и оценки моделей, а также для разработки коммерческих продуктов и сервисов на основе ИИ.

<a id="stargazers"></a>

## Stargazers · История звёзд GitHub

[![История звёзд GitHub](https://starchart.cc/SpartanB312/Grunt.svg?variant=adaptive)](https://starchart.cc/SpartanB312/Grunt)

![Активность репозитория](https://repobeats.axiom.co/api/embed/ea2d273dbb7a9cb21f070102f01e31234afc2627.svg)

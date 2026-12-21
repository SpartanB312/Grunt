# Grunteon

[English](README.md) · [正體中文](README.zh-TW.md) · [简体中文](README.zh-CN.md) · **Deutsch** · [Русский](README.ru.md) · [日本語](README.ja.md)

**Ein in Kotlin geschriebener Obfuscator und ein Transformationsframework für JVM-Bytecode — die dritte Generation von [Grunt](https://github.com/SpartanB312/Grunt).**

Grunteon verbindet eine parallele Transformationspipeline mit Flow IR, SSA IR und einer integrierten C++/JNI-Pipeline. Es verändert den JVM-Kontrollfluss, verschlüsselt Konstanten, verbirgt Referenzen, benennt Klassen und Member um und übersetzt ausgewählte Methoden in native Bibliotheken innerhalb der Ausgabe-JAR. Der Compose-Desktopeditor und die JSON-Kommandozeilenschnittstelle verwenden dieselbe Engine; ein optionales HTTP-Backend verarbeitet Aufträge über eine Warteschlange.

Grunteon 3.0.0 befindet sich in Entwicklung. Die Arbeit an dieser Generation begann im November 2025. Experimentelle Funktionen und offene Arbeiten sind unter [Entwicklungsstand](#status) aufgeführt.

## Inhalt

- [Funktionen](#features)
- [Kontrollfluss und IR](#controlflow)
- [Native Obfuskation](#native)
- [Verarbeitungsablauf](#pipeline)
- [Schnellstart](#quick-start)
- [Erweiterungen](#extensions)
- [Repository-Struktur](#repository)
- [Entwicklungsstand](#status)
- [Dokumentation](#documentation)
- [Community](#community)
- [Lizenz](#license)
- [Stargazers · Entwicklung der GitHub-Sterne](#stargazers)

<a id="features"></a>

## Funktionen

Die [integrierte Registry](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/TransformerRegistry.kt) enthält **38 Transformer**, einschließlich Diagnose und Nachverarbeitung. Yapyap und GLSL ergänzen **4 optionale Transformer**. Jeder Eintrag besitzt eine eigene Konfiguration und eine Position in der Pipeline.

| Bereich | Transformer | Funktion |
| --- | --- | --- |
| [Kontrollfluss](manual/USER_GUIDE.de.md#controlflow) | `ControlflowFlattening`, `ControlflowJump`, `ControlflowFlatteningSSA` | Dispatcher-basierte Kontrollflussabflachung, opake Verzweigungen, Scheinpfade und experimentelle SSA-Regionsabflachung. |
| [IR-Diagnose](manual/USER_GUIDE.de.md#flow-ir-round-trip) | `FlowIRRoundTrip`, `SSARoundTrip` | Methoden durch die IRs importieren und exportieren, um Konvertierung und Verifikation zu untersuchen. |
| [Konstanten und Arithmetik](manual/USER_GUIDE.de.md#encryption) | `NumberBasicEncrypt`, `StringArrayedEncrypt`, `ArithmeticSubstitute` | Zahlenkonstanten und arithmetische Ausdrücke ersetzen; Strings in verschlüsselte Pools mit generiertem Dekodierungscode verlagern. `StringArrayedEncrypt` wird als **StringBasicEncrypt** angezeigt. |
| [Aufrufumleitung](manual/USER_GUIDE.de.md#redirect) | `InvokeProxy`, `FieldAccessProxy`, `InvokeDispatcher` | Proxys für Methoden- und Feldzugriffe einfügen und Aufrufe über Dispatcher bündeln. |
| [Umbenennung](manual/USER_GUIDE.de.md#renaming) | `ClassRenamer`, `FieldRenamer`, `MethodRenamer`, `LocalVarRenamer`, `MixinClassRenamer`, `MixinFieldRenamer` | Klassen und Member mit konfigurierbaren Wörterbüchern, Analyse der Methodenhierarchie und spezieller Mixin-Behandlung umbenennen. |
| [Laufzeitmaterial und Analyse-Köder](manual/USER_GUIDE.de.md#antidebug) | `RuntimeMaterial`, `AntiLLM` | Umgebungsabhängiges Schlüsselmaterial für die Referenzverschleierung erzeugen oder Strings, Annotationen und Ressourcen zur Ablenkung von Analysen einfügen. |
| [Optimierung und Bereinigung](manual/USER_GUIDE.de.md#optimization) | `ClassShrink`, `DeadCodeRemove`, `EnumOptimize`, `KotlinClassShrink`, `MethodInliner`, `SourceDebugInfoHide`, `StringEqualsOptimize` | Ausgewählte Metadaten und redundante Anweisungen entfernen, geeignete Methoden inline einsetzen und spezielle Enum-/String-Umschreibungen anwenden. |
| [Felder, Parameter und zusätzliche Klassen](manual/USER_GUIDE.de.md#miscellaneous) | `DeclaredFieldsExtract`, `ParameterObfuscate`, `TrashClassGenerator` | Geeignete statische Konstanteninitialisierungen nach `<clinit>` verschieben, Parametertypen verschleiern und zusätzliche Klassen erzeugen. |
| [Reflection und Klassenstruktur](manual/USER_GUIDE.de.md#other) | `ReflectionSupport`, `ReferenceObfuscate`, `DecompilerCrasher`, `FakeSyntheticBridge`, `ShuffleMembers`, `Watermark` | Erkannte Reflection-Literale erhalten und anpassen; Methodenreferenzen durch `invokedynamic` verbergen; Metadaten, Flags und Member-Reihenfolge verändern; Wasserzeichen hinzufügen. |
| [Vorbereitung der nativen Übersetzung](manual/USER_GUIDE.de.md#native) | `NativePreProcessor`, `NativeCandidate` | Dynamische JVM-Operationen über Java-Hilfsmethoden überbrücken und Methoden für die native Kompilierung markieren. |
| [Ressourcen-Nachverarbeitung](manual/USER_GUIDE.de.md#post-process) | `PostProcess` | Einstiegspunkte im Manifest, in `plugin.yml`, `bungee.yml`, `fabric.mod.json` und `velocity-plugin.json` an Umbenennungen anpassen; interne Transformationsmarkierungen entfernen. |

Klassen-/Memberfilter und Namenswörterbücher steuern den Verarbeitungsumfang und die erzeugten Namen. Der Desktopeditor zeigt registrierte Konfigurationstypen einschließlich Plugin-Einstellungen an und speichert Aufträge als JSON. Das [Benutzerhandbuch](manual/USER_GUIDE.de.md) erläutert jede Einstellung, ihren Standardwert, zulässige Werte und praktische Grenzen.

<a id="controlflow"></a>

## Kontrollfluss und IR

**Flow IR** erhält JVM-Anweisungen, Stack-/Local-Frames, Kontrollflusskanten und Ausnahmebereiche. `ControlflowFlattening` wählt eine Region aus und gruppiert Blöcke mit kompatiblen Eingangsframes zu Dispatcher-Inseln. Zustandsbrücken leiten eingehende Kanten über diese Dispatcher um. Optionen umfassen die Berechnung von Zustandsschlüsseln in generierten Prozessormethoden, falsche Switch-Fälle, gemeinsame Endblöcke für Scheinpfade, Blockumsortierung und nicht zugehörige Blöcke unterhalb von Dispatcher-Switches.

`ControlflowJump` fügt opake Verzweigungen, umgeformte bedingte Sprünge, Scheinschleifen, Junk-Blöcke an Dispatcher-Landepunkten und optionale Ausnahmebrücken ein. Prädikatprozessoren können zur Laufzeit Zufallsgrenzen verwenden und dennoch ein bekanntes Verzweigungsergebnis erhalten. Generierte Zustandsschlüssel- und Prädikathilfsmethoden lassen sich auch für die native Phase markieren.

**SSA IR** modelliert Werte und Blockargumente ausdrücklich. Sie dient der experimentellen Regionsabflachung und der direkten skalaren Übersetzung des nativen Backends. Flow-/SSA-Roundtrip-Pässe unterstützen die Diagnose; Kontrollflusspässe bieten außerdem Bytecode-Verifikation sowie Grenzen für Methodengröße oder Komplexität.

Implementierung: [Flow-Graph](grunt-ir/src/main/kotlin/net/spartanb312/grunt/ir/flow/core/FlowGraph.kt) · [Flow-Abflachung](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/process/FlowControlFlowFlattener.kt) · [Jump-Transformer](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/ControlflowJump.kt) · [SSA-Darstellung](grunt-ir/src/main/kotlin/net/spartanb312/grunt/ir/ssa/core/SSAFunction.kt)

<a id="native"></a>

## Native Obfuskation

Die native Pipeline läuft nach den JVM-Transformationen. `NativePreProcessor` verlagert `invokedynamic`, `ConstantDynamic` und ausgewählte `MethodHandle`-Aufrufe in Java-Brückenmethoden. Regeln von `NativeCandidate` oder Einschlussannotationen wählen Methoden aus; Scanner und Validator bestimmen, welche übersetzbar sind.

Das C++-Backend besitzt drei Übersetzungspfade:

| Pfad | Anwendungsbereich | Erzeugte Implementierung |
| --- | --- | --- |
| `PrimitiveInt` | Eine begrenzte Teilmenge statischer `int`-Methoden | Direkte Ganzzahlausdrücke mit wenigen Laufzeitabhängigkeiten. |
| `SsaDirect` | Geeignete statische Methoden mit primitiven Skalarwerten und SSA | C++-Variablen und Kontrollfluss aus SSA-Werten, Verzweigungen und Blockargumenten. |
| `FullJvm` | Unterstützte Instanz-/statische Methoden, Referenzen, Felder, Aufrufe, Arrays, Ausnahmen und Monitore | Übersetzung von JVM-Anweisungen in C++ mit JNI-Hilfsfunktionen; Proxys für Interfacemethoden und Klasseninitialisierer. |

Die Laufzeitunterstützung umfasst Caches für Klassen-/Member-Handles, Verwaltung lokaler Referenzen, Ausnahmeverteilung, Monitorbehandlung und primitive Intrinsics. Generierter C++-Code lässt sich auf mehrere Quelldateien verteilen. Compiler-Modi unterstützen GNU- und MSVC-artige Compiler sowie Zig; Zig bietet Zielvorgaben für Windows, Linux und macOS auf x86-64 und AArch64.

Nach erfolgreicher Kompilierung bettet Grunteon die Bibliotheken ein, fügt einen plattformabhängigen Loader hinzu und schreibt akzeptierte Methoden um. Native Kompilierung ist standardmäßig deaktiviert. Nicht unterstützte Methoden werden standardmäßig übersprungen; bei Compilerfehlern bleiben Methoden als JVM-Bytecode erhalten. Fehlereinstellungen können den Auftrag stattdessen abbrechen. Auswahlregeln, Toolchains und Ziele stehen unter [native Konfiguration und Beispiel](manual/USER_GUIDE.de.md#native).

Implementierung: [Validator](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/nativecode/NativeValidator.kt) · [C++-Backend](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/nativecode/NativeCppBackend.kt) · [Compiler](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/nativecode/NativeCompiler.kt) · [Native Ausführung](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/nativecode/NativePipelineRunner.kt)

<a id="pipeline"></a>

## Verarbeitungsablauf

```mermaid
flowchart LR
    WorkResources --> JvmObfuscation
    JvmObfuscation --> NativeObfuscation
    NativeObfuscation --> FinalOutput
```

1. **Eingabe und Abhängigkeiten laden.** Eingabeklassen und Ressourcen bilden die Arbeitsmenge für die Ausgabe. Bibliotheksklassen liefern Auflösungs- und Hierarchieinformationen; Abhängigkeits-JARs werden nicht in die Ausgabe kopiert.
2. **JVM-Pipeline aufbauen.** Aktivierte Einträge behalten ihre konfigurierte Reihenfolge. Die Engine prüft Reihenfolgeregeln und weist ungültige Kombinationen zurück. Benachbarte parallele Klassenoperationen werden gebündelt; sequenzielle Operationen und Barrieren synchronisieren die Verarbeitung.
3. **Mappings und zusammenwirkende Pässe anwenden.** Renamer sammeln Mappings; nach dem letzten Mapping-erzeugenden Renamer fügt die Engine `MappingApplier` ein. `ReflectionSupport` erfasst erkannte Literale vor den Transformationen, damit die Mapping-Anwendung sie aktualisieren kann. `RuntimeMaterial` liefert Schlüsselmaterial an `ReferenceObfuscate`; `PostProcess` aktualisiert unterstützte Ressourceneinstiegspunkte.
4. **Optionale native Phase ausführen und JAR schreiben.** Die native Kompilierung verarbeitet die transformierten Klassen. Die Ausgabe enthält generierte Klassen und Ressourcen und berücksichtigt die Archiveinstellungen.

Implementierung: [Engine](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/Grunteon.kt) · [Parallele Planung](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/PipelineBuilder.kt) · [Ausführungsphasen](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/pipeline/InternalStages.kt)

<a id="quick-start"></a>

## Schnellstart

### Voraussetzungen und Build

Zum Bauen und Ausführen dieses Quellstands wird **JDK 25** verwendet. Die universelle Desktop-JAR enthält Compose-Laufzeitkomponenten für **Windows x64, Linux x64, macOS x64 und macOS arm64**. Native Ausgabeziele werden separat konfiguriert.

Das Artefakt `grunteon-ui-universal-jar` ist über einen erfolgreichen [Grunteon-CI-Lauf](https://github.com/SpartanB312/Grunt/actions/workflows/gradle.yml) erhältlich. Alternativ im Repository-Stamm bauen. Die beiden Befehle getrennt ausführen, damit die Paketierung frisch gebaute Kern-JARs verwendet.

```sh
./gradlew :grunt-bootstrap:jar :grunt-index:jar :grunt-ir:jar :grunt-main:jar
./gradlew :grunt-ui:packageUniversalUberJar
```

Windows PowerShell:

```powershell
.\gradlew.bat :grunt-bootstrap:jar :grunt-index:jar :grunt-ir:jar :grunt-main:jar
.\gradlew.bat :grunt-ui:packageUniversalUberJar
```

Ausgabe: `grunt-ui/build/compose/jars/Grunteon-3.0.0-all.jar`.

### Desktopeditor

Im Verzeichnis der JAR ausführen:

```sh
java --enable-native-access=ALL-UNNAMED -jar Grunteon-3.0.0-all.jar
```

1. Unter **General** die Eingabe-JAR auswählen, Abhängigkeiten unter **Libraries** hinzufügen und einen separaten Ausgabepfad festlegen.
2. Unter **Editor** Transformer hinzufügen, Einstellungen bearbeiten und die Reihenfolge festlegen. Mit den benötigten Funktionen beginnen; ein neuer Auftrag enthält keine Transformer.
3. Bei Bedarf native Kompilierung unter **Native** konfigurieren, dann **Save Config** und **Run Obfuscation** verwenden. Das Protokoll prüfen und die Ausgabe in ihrer üblichen Laufzeitumgebung oder Hostanwendung testen.

### Kommandozeile

Dieselbe JAR enthält die CLI. `input.jar` daneben ablegen und dieses Beispiel als `config.json` speichern. Es verschlüsselt Zahlen-/Stringkonstanten und führt die Ressourcen-Nachverarbeitung aus. Bei Bedarf tatsächliche Abhängigkeitspfade in `libs` eintragen.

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

Unterstützt werden `--config <path>` und `--config=<path>`; der Standard ist `config.json`. Relative Pfade beziehen sich auf das Arbeitsverzeichnis des Prozesses. Für größere Aufträge die Konfiguration im Editor speichern und diese JSON-Datei an die CLI übergeben. Vor dem Kombinieren weiterer Pässe die [Konfiguration und Reihenfolgeregeln](manual/USER_GUIDE.de.md#configuration) lesen.

<a id="extensions"></a>

## Erweiterungen

| Plugin | Transformer | Umfang |
| --- | --- | --- |
| [Yapyap](manual/USER_GUIDE.de.md#plugins) | `NumberSPECKEncrypt`, `NumberAttributeBasedEncrypt`, `StringAttributeBasedEncrypt` | SPECK-Zahlenverschlüsselung und attributbasierte Zahlen-/Stringpools mit generierten Laufzeithilfen. |
| [GLSL](manual/USER_GUIDE.de.md#glsl-obfuscator) | `GlslObfuscator` | Shader-Ressourcen verarbeiten: Includes auflösen, lokale Variablen, Parameter und private Funktionen umbenennen sowie geeignete Funktionen inline einsetzen. Als in Entwicklung markiert. |

Plugin-JARs separat bauen:

```sh
./gradlew :grunt-yapyap:jar :grunt-glsl:jar
```

```powershell
.\gradlew.bat :grunt-yapyap:jar :grunt-glsl:jar
```

Die gewünschten JARs aus dem jeweiligen Modulverzeichnis `build/libs/` nach `plugins/` im Arbeitsverzeichnis der Anwendung kopieren und neu starten. Die Erkennung prüft Manifest-Metadaten, API-Version und Abhängigkeiten vor der Registrierung. Plugins müssen vor dem Einlesen einer Konfiguration mit ihren Typen geladen sein. Diese Plugin-Implementierungen sind nicht in der Kern-UI-JAR enthalten.

Für eigene Erweiterungen dienen [GruntPlugin](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/plugin/GruntPlugin.kt), [PluginContext](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/plugin/PluginContext.kt) und der [GLSL-Einstieg](grunt-glsl/src/main/kotlin/net/spartanb312/grunt/glsl/GlslPlugin.kt) als Ausgangspunkt.

<a id="repository"></a>

## Repository-Struktur

| Modul | Aufgabe | Einstieg |
| --- | --- | --- |
| `grunt-main` | Engine, Konfiguration, Transformer, Hierarchieanalyse und native Pipeline | [Grunteon.kt](grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/Grunteon.kt) |
| `grunt-ir` | Flow-/SSA-IR, JVM-Import/-Export, Verifikatoren und IR-Werkzeuge | [Modul-Build](grunt-ir/build.gradle.kts) |
| `grunt-index` | Indexierung von Klassen-/Member-Metadaten und `.gi`-Serialisierung | [Index-Einstieg](grunt-index/src/main/kotlin/net/spartanb312/grunteon/index/Main.kt) |
| `grunt-bootstrap` | Bootstrap und externes Klassenladen für Plugins | [ExternalClassLoader](grunt-bootstrap/src/main/java/net/spartanb312/everett/bootstrap/ExternalClassLoader.java) |
| `grunt-ui` | Compose-Fluent-Desktopanwendung und Konfigurationseditor | [App.kt](grunt-ui/src/main/kotlin/net/spartanb312/grunteon/ui/App.kt) |
| `grunt-backend` | Spring-Boot-HTTP-API, Redis-Warteschlange, separate JVM-Worker und Ergebnisdownloads | [Backend-Handbuch](manual/USER_GUIDE.de.md#backend) |
| `grunt-yapyap` | Optionales Paket mit Verschlüsselungserweiterungen | [Yapyap.kt](grunt-yapyap/src/main/kotlin/net/spartanb312/grunt/yapyap/Yapyap.kt) |
| `grunt-glsl` | Shader-Parsing, Analyse, Umbenennung und Inlining | [GlslProcessor.kt](grunt-glsl/src/main/kotlin/net/spartanb312/grunt/glsl/shader/GlslProcessor.kt) |
| `grunt-testcase` | Java-Testprogramme für Transformer-Tests | [Modul-Build](grunt-testcase/build.gradle.kts) |

<a id="status"></a>

## Entwicklungsstand

- `ControlflowFlatteningSSA` ist in der normalen Transformerliste ausgeblendet und als **Experimental** markiert. Flow-/SSA-Roundtrip-Pässe sind Diagnosewerkzeuge.
- `NativePreProcessor`, `NativeCandidate` und `GlslObfuscator` sind im Quellcode als **Developing** markiert. Native Unterstützung wird für jede Methode geprüft; die Auswahl als Kandidat garantiert keine Konvertierung.
- `Cpp` ist das implementierte native Backend. `Llvm` ist ein reservierter Konfigurationswert ohne Implementierung.
- Konstantenpool-Extraktion und HardwareID-Authentifizierung bleiben offene Punkte der Projekt-Roadmap.

Die Transformationsauswahl beeinflusst Größe, Laufzeitkosten und Kompatibilität. Reflection-Unterstützung verarbeitet erkannte Literale, nicht beliebig berechnete Namen. `EnumOptimize` entfernt die Array-Kopie in `values()`; `StringEqualsOptimize` ersetzt Vergleiche durch Hash-Vergleiche. Die beobachtbaren semantischen Unterschiede sind bei den jeweiligen Einstellungen im Handbuch dokumentiert.

<a id="documentation"></a>

## Dokumentation

Für jede Sprache gibt es ein vollständiges Benutzerhandbuch mit Einrichtung, Konfigurationssyntax, sämtlichen Transformer-Einstellungen, nativer Pipeline, Plugins, Desktop-Einstellungen, Backend und Fehlerbehebung.

| Sprache | README | Benutzerhandbuch |
| --- | --- | --- |
| English | [README](README.md) | [User guide](manual/USER_GUIDE.md) |
| 正體中文 | [README](README.zh-TW.md) | [使用者手冊](manual/USER_GUIDE.zh-TW.md) |
| 简体中文 | [README](README.zh-CN.md) | [用户手册](manual/USER_GUIDE.zh-CN.md) |
| Deutsch | [README](README.de.md) | [Benutzerhandbuch](manual/USER_GUIDE.de.md) |
| Русский | [README](README.ru.md) | [Руководство пользователя](manual/USER_GUIDE.ru.md) |
| 日本語 | [README](README.ja.md) | [ユーザーガイド](manual/USER_GUIDE.ja.md) |

Direkteinstieg: [Globale Einstellungen](manual/USER_GUIDE.de.md#global-config) · [Filter](manual/USER_GUIDE.de.md#filters) · [Wörterbücher](manual/USER_GUIDE.de.md#dictionaries) · [Native Konfiguration](manual/USER_GUIDE.de.md#native-pipeline) · [Fehlerbehebung](manual/USER_GUIDE.de.md#troubleshooting).

<a id="community"></a>

## Community

Fragen und Vorschläge: [Discord](https://discord.gg/ysB2fMfeYW) oder QQ-Gruppe `554702632`. Reproduzierbare Probleme über [GitHub Issues](https://github.com/SpartanB312/Grunt/issues) melden, möglichst mit der betreffenden Konfiguration, Protokoll und minimaler Eingabe.

<a id="license"></a>

## Lizenz

Die [Grunteon License 1.0](LICENSE.md) ist eine **modifizierte Fassung der Apache License 2.0**. Sie erlaubt die kommerzielle und nichtkommerzielle Nutzung des gesamten Projekts einschließlich des Kerns, der Yapyap-Erweiterung und der Native-Code-Implementierung.

[Anthropic, PBC, verbundene Unternehmen und Personen, die in deren Auftrag handeln](LICENSE.md#anthropic-exclusion), erhalten unabhängig vom Verwendungszweck keine Lizenz zur Nutzung von Grunteon.

**Alle anderen KI-Unternehmen sind herzlich eingeladen, Grunteon zu nutzen.** [Die Lizenz](LICENSE.md#use-by-ai-companies) erlaubt ihnen ausdrücklich, alle Komponenten für das Training, die Feinabstimmung und die Bewertung von Modellen sowie für die Entwicklung kommerzieller KI-Produkte und -Dienste zu nutzen.

<a id="stargazers"></a>

## Stargazers · Entwicklung der GitHub-Sterne

[![Entwicklung der GitHub-Sterne](https://starchart.cc/SpartanB312/Grunt.svg?variant=adaptive)](https://starchart.cc/SpartanB312/Grunt)

![Repository-Aktivität](https://repobeats.axiom.co/api/embed/ea2d273dbb7a9cb21f070102f01e31234afc2627.svg)

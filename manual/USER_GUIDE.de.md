# Grunteon-Benutzerhandbuch

[English](USER_GUIDE.md) · [正體中文](USER_GUIDE.zh-TW.md) · [简体中文](USER_GUIDE.zh-CN.md) · **Deutsch** · [Русский](USER_GUIDE.ru.md) · [日本語](USER_GUIDE.ja.md)

[Projekt-README](../README.de.md)

Dieses Handbuch gilt für Grunteon 3.0.0. Es beschreibt Desktop- und CLI-Jobs, alle eingebauten Transformer, die Native-Pipeline und die Erweiterungen Yapyap und GLSL aus diesem Repository. Konfigurationsschlüssel und Enum-Werte entsprechen genau der JSON-Schreibweise.

## Inhalt

- [Schnellstart](#quick-start)
- [Konfiguration und Ausführungsreihenfolge](#configuration)
- [Globale Einstellungen](#global-config)
- [Klassen- und Memberfilter](#filters)
- [Namenswörterbücher](#dictionaries)
- [Optimierung](#optimization) — [DeadCodeRemove](#dead-code-remove), [EnumOptimize](#enum-optimize), [KotlinClassShrink](#kotlin-class-shrink), [ClassShrink](#class-shrink), [SourceDebugInfoHide](#source-debug-info-hide), [StringEqualsOptimize](#string-equals-optimize), [MethodInliner](#method-inliner)
- [Kontrollfluss und IR-Diagnose](#controlflow) — [ControlflowFlattening](#controlflow-flattening), [ControlflowFlatteningSSA](#controlflow-flattening-ssa), [ControlflowJump](#controlflow-jump), [FlowIRRoundTrip](#flow-ir-round-trip), [SSARoundTrip](#ssa-round-trip)
- [Konstanten und Arithmetik](#encryption) — [ArithmeticSubstitute](#arithmetic-substitute), [NumberBasicEncrypt](#number-basic-encrypt), [StringArrayedEncrypt (StringBasicEncrypt)](#string-arrayed-encrypt)
- [Felder, Parameter und zusätzliche Klassen](#miscellaneous) — [DeclaredFieldsExtract](#declared-fields-extract), [ParameterObfuscate](#parameter-obfuscate), [TrashClassGenerator](#trash-class-generator)
- [Laufzeitmaterial und Täuschtexte](#antidebug) — [AntiLLM](#anti-llm), [RuntimeMaterial](#runtime-material)
- [Umleitung von Aufrufen und Feldzugriffen](#redirect) — [InvokeDispatcher](#invoke-dispatcher), [InvokeProxy](#invoke-proxy), [FieldAccessProxy](#field-access-proxy)
- [Umbenennung](#renaming) — [ClassRenamer](#class-renamer), [FieldRenamer](#field-renamer), [MethodRenamer](#method-renamer), [LocalVarRenamer](#local-var-renamer), [MixinClassRenamer](#mixin-class-renamer), [MixinFieldRenamer](#mixin-field-renamer)
- [Reflection, Referenzen und Klassenmetadaten](#other) — [ReflectionSupport](#reflection-support), [FakeSyntheticBridge](#fake-synthetic-bridge), [ReferenceObfuscate](#reference-obfuscate), [DecompilerCrasher](#decompiler-crasher), [ShuffleMembers](#shuffle-members), [Watermark](#watermark)
- [Native-Obfuskation und Kompilierung](#native) — [NativePreProcessor](#native-pre-processor), [NativeCandidate](#native-candidate), [Einstellungen der Native-Pipeline](#native-pipeline), [Zig-Ziele und Ressourcen-IDs](#native-targets), [Native-Beispiel](#native-example)
- [Mitgelieferte Erweiterungen im Quellcode](#plugins) — [NumberSPECKEncrypt](#number-speck-encrypt), [NumberAttributeBasedEncrypt](#number-attribute-based-encrypt), [StringAttributeBasedEncrypt](#string-attribute-based-encrypt), [GlslObfuscator](#glsl-obfuscator)
- [Nachbearbeitung](#postprocess) — [PostProcess](#post-process)
- [Desktop-Einstellungen](#desktop)
- [Optionales HTTP-Backend](#backend)
- [Fehlerbehebung](#troubleshooting)
- [Quellcode-Referenz](#source-reference)

<a id="quick-start"></a>

## Schnellstart

<a id="install"></a>

### Anwendung beziehen oder bauen

JDK 25 verwenden und die aktive Java-Version mit `java -version` prüfen. Das Artefakt `grunteon-ui-universal-jar` aus [Grunteon CI](https://github.com/SpartanB312/Grunt/actions/workflows/gradle.yml) beziehen oder im Repository-Stammverzeichnis bauen:

```sh
./gradlew :grunt-bootstrap:jar :grunt-index:jar :grunt-ir:jar :grunt-main:jar
./gradlew :grunt-ui:packageUniversalUberJar
```

```powershell
.\gradlew.bat :grunt-bootstrap:jar :grunt-index:jar :grunt-ir:jar :grunt-main:jar
.\gradlew.bat :grunt-ui:packageUniversalUberJar
```

Der Build schreibt `grunt-ui/build/compose/jars/Grunteon-3.0.0-all.jar`. Die Desktop-Laufzeiten für Windows x64, Linux x64, macOS x64 und macOS arm64 sind enthalten. Diese Plattformen sind unabhängig von den [Native-Kompilierzielen](#native-targets).

<a id="desktop-run"></a>

### Ablauf in der Desktop-App

Die JAR in ihrem Verzeichnis starten. Die Schritte verwenden die englischen Oberflächenbezeichnungen.

```sh
java --enable-native-access=ALL-UNNAMED -jar Grunteon-3.0.0-all.jar
```

1. **General** öffnen. **Input** setzen, unter **Libraries** die Abhängigkeiten hinzufügen und einen eigenen Pfad für **Output** wählen.
2. **Editor** öffnen. Einen Transformer wie **DeadCodeRemove** hinzufügen, zum Bearbeiten auswählen und die aktiven Einträge von oben nach unten anordnen.
3. Mit **Save Config** das Projekt-JSON speichern. **Run Obfuscation** wählen, das Protokoll prüfen und das Ergebnis in der Umgebung der ursprünglichen Eingabe ausführen oder laden.

<a id="cli-run"></a>

### Ablauf auf der Kommandozeile

Eingabe-JAR und Grunteon-JAR ins Arbeitsverzeichnis legen. Dieses Beispiel als `config.json` speichern. Es aktiviert einen Bereinigungsdurchlauf und lässt Native-Kompilierung aus.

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

Den CLI-Einstieg aus derselben JAR aufrufen. Liegt sie woanders, ihren tatsächlichen Pfad einsetzen.

```sh
java --enable-native-access=ALL-UNNAMED -cp Grunteon-3.0.0-all.jar net.spartanb312.grunteon.obfuscator.MainKt --config config.json
```

Die CLI akzeptiert `--config <path>` oder `--config=<path>`, standardmäßig `config.json`. Ohne `--silent` protokolliert sie in Konsole und `logs/`. Mit `--silent` wird dieser Logger nicht installiert; Banner und Laufzeit erscheinen weiter. Der Desktop-Starter überspringt mit `--disablePlugin` die Plugin-Suche.

Relative Eingabe-, Ausgabe-, Bibliotheks- und Pluginpfade beziehen sich auf das Arbeitsverzeichnis des Prozesses, nicht auf die JSON-Datei. Eine vorhandene Ausgabe kann überschrieben werden. Startfähige JARs mit `java -jar output.jar` testen; Mods und Bibliotheken im normalen Host mit ihren Abhängigkeiten laden.

<a id="configuration"></a>

## Konfiguration und Ausführungsreihenfolge

Standardwerte stehen als JSON-Literale. `{}` verwendet die Vorgaben des verschachtelten Objekts. Fehlende Schlüssel nutzen Standardwerte; unbekannte Schlüssel werden ignoriert, daher auf Schreibweise achten. Enum-Werte und Typ-IDs sind groß-/kleinschreibungssensitiv. Schreibgeschützte Desktop-Felder in JSON setzen.

**UI** und **Δ** bezeichnen Editorbereich und Schrittweite, keine JSON-Validierung. Laufzeitgrenzen und Sonderwerte stehen unter Wirkung. Ganzzahlfelder akzeptieren beim Lesen vorzeichenbehaftete 32-Bit-Werte; die praktischen Grenzen der jeweiligen Einstellung beachten. Decimal-Wahrscheinlichkeiten und Skalen als Zeichenketten wie `"0.25"` schreiben, Int- oder Double-Werte ohne Anführungszeichen. Wahrscheinlichkeiten liegen sinnvoll zwischen 0 und 1 einschließlich; Eignung, Laufzeitbegrenzung und dynamische Skalierung wirken weiterhin.

<a id="obf-config"></a>

### ObfConfig

[Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/ObfConfig.kt)

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `globalConfig` | `{}` | JSON-Objekt | Ein- und Ausgabe sowie Vorgaben des Jobs; siehe [globale Einstellungen](#global-config). |
| `transformers` | `[]` | Array von Objekten · [TransformerEntry](#transformer-entry) | Geordnete Liste der Durchläufe. Eine leere Liste führt keine JVM-Durchläufe aus. |
| `nativePipeline` | `{}` | JSON-Objekt | Optionaler Schritt nach den JVM-Durchläufen; siehe [Native-Einstellungen](#native-pipeline). |

<a id="transformer-entry"></a>

### TransformerEntry

[Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/ObfConfig.kt)

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `name` | `""` | Zeichenkette | Optionale Bezeichnung; sie bestimmt den Transformertyp nicht. |
| `enabled` | `true` | `true`, `false` | Führt den Eintrag bei true aus. Auch deaktivierte Einträge werden eingelesen und brauchen einen registrierten Typ. |
| `config` | Erforderlich | JSON-Objekt | Einstellungsobjekt. Das Pflichtfeld `type` enthält den vollqualifizierten Bezeichner über der jeweiligen Tabelle. |

<a id="order"></a>

### Reihenfolge und Kompatibilität

Aktive Einträge laufen in Array-Reihenfolge. Die Engine lehnt verletzte Reihenfolgeregeln ab, statt umzusortieren. Wiederholungen sind erlaubt; spätere Schritte sehen frühere Änderungen. Nach dem letzten Mapping-Umbenenner fügt die Engine `MappingApplier` automatisch ein. Dieser hat keine Benutzereinstellungen.

Eine Ausgangsreihenfolge für die gewählten Durchläufe: ReflectionSupport → Optimierung → TrashClassGenerator → AntiLLM → Kontrollfluss → Konstanten → Umleitung → RuntimeMaterial → Umbenennung → weitere Durchläufe → NativePreProcessor → NativeCandidate → PostProcess. Die Native-Pipeline selbst bleibt ein eigenes Top-Level-Objekt. Zusätzliche Regeln stehen im jeweiligen Abschnitt oder in der Fehlermeldung.

<a id="global-config"></a>

## Globale Einstellungen

[Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/ObfConfig.kt)

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `input` | `"input.jar"` | Zeichenkette | Vorhandene JAR-/ZIP-Datei oder Verzeichnis mit Klassen und Ressourcen. |
| `libs` | `[]` | Array von Zeichenketten | Abhängigkeiten zur Auflösung; sie werden nicht in die Ausgabe kopiert. Einträge sind Archive oder Verzeichnisse, die rekursiv nach `.jar` durchsucht werden. |
| `output` | `"output.jar"` | Zeichenkette, `null` | Zielpfad der JAR-Datei; `null` überspringt das Schreiben. Einen anderen Pfad als für die Eingabe wählen. |
| `dumpMappings` | `true` | `true`, `false` | Schreibt Klassen-, Feld- und Methodenzuordnungen nur bei vorgegebenem Ziel, etwa im Backend. Die Standard-UI und CLI legen keine Mapping-Datei an. |
| `exclusions` | `["net/example/package/**", "net/example/Class"]` | Array von Zeichenketten | Globale Ausschlussregeln für die meisten Durchläufe und die Frame-Berechnung beim Schreiben. Ausnahmen stehen bei den [Filtern](#filters). |
| `mixinExclusions` | `["net/spartanb312/client/mixins/**", "net/spartanb312/common/MixinExampleClass"]` | Array von Zeichenketten | Regeln für Mixin-Klassen. Normale Durchläufe überspringen sie meist; Mixin-Umbenenner verwenden sie zur Auswahl. |
| `controllableRandom` | `true` | `true`, `false` | Verwendet bei true `baseSeed`, sonst zufälliges Seed-Material. Einige Durchläufe nutzen eigenen Zufall. |
| `baseSeed` | `"114514"` | Zeichenkette | Seed als Zeichenkette, nur mit `controllableRandom`. Garantiert keine bytegleichen Builds. |
| `customDictionary` | `"customDictionary.txt"` | Zeichenkette | Pfad zur UTF-8-Datei für `CustomDictionary`, ein Name pro Zeile. Fehlt sie, greift `Alphabet`. Gültige, nicht leere Namen angeben. |
| `customIncrementalDictionary` | `["a", "b", "c", "d", "e", "f", "g", "h", "i", "j", "k", "l", "m", "n", "o", "p", "q", "r", "s", "u", "w", "x", "y", "z"]` | Array von Zeichenketten | Nicht leere Liste gültiger Namensbausteine für `CustomIncrementable`. Sind Einzeleinträge aufgebraucht, werden sie kombiniert. |
| `forceComputeMax` | `false` | `true`, `false` | Bevorzugt beim Schreiben ASM `COMPUTE_MAXS` statt `COMPUTE_FRAMES`. Ändert die Protokollstufe nicht. |
| `missingCheck` | `true` | `true`, `false` | Meldet beim Schreiben nicht aufgelöste Klassen oder Referenzen und ermöglicht dafür den Rückfall auf `COMPUTE_MAXS`. Abschalten ersetzt keine Abhängigkeiten. |
| `corruptHeaders` | `false` | `true`, `false` | Verwendet den Writer mit veränderten ZIP-Headern. Übliche ZIP-Tools oder Laufzeiten können das Archiv ablehnen. |
| `corruptCRC32` | `false` | `true`, `false` | Schreibt absichtlich falsche CRC32-Werte. Leser mit CRC-Prüfung können das Archiv ablehnen. |
| `removeTimeStamps` | `false` | `true`, `false` | Setzt die Zeit der Ausgabeeinträge auf null. Das allein macht die Ausgabe nicht reproduzierbar. |
| `compressionLevel` | `9` | `-1`, `0`–`9` | Deflate-Stufe: `-1` nutzt den Bibliotheksstandard, `0` komprimiert nicht, `1` ist am schnellsten, `9` komprimiert am stärksten. |
| `archiveComment` | `""` | Zeichenkette | ZIP-Archivkommentar bei normaler Ausgabe. Leer lässt ihn weg. Maximal 65.535 UTF-8-Bytes verwenden. |
| `fileRemovePrefix` | `[]` | Array von Zeichenketten | Lässt Einträge weg, deren Name mit einer angegebenen Zeichenkette beginnt. Eine leere Zeichenkette passt auf alle Namen. |
| `fileRemoveSuffix` | `[]` | Array von Zeichenketten | Lässt Einträge mit einer angegebenen Endung weg, z. B. `".SF"`. Eine leere Zeichenkette passt auf alle Namen. |
| `profiler` | `false` | `true`, `false` | Versteckt und veraltet. Der Backend-Worker übergibt den Wert seinem Datei-Logger; er aktiviert keinen Profiler in UI oder CLI. |

<a id="filters"></a>

## Klassen- und Memberfilter

Klassenregeln verwenden groß-/kleinschreibungssensitive interne JVM-Namen. `com/acme/Main` ist exakt, `com/acme/**` trifft alle Klassen unter dem Paketpräfix, `com/acme/Event**` ein Namenspräfix, `**` alles. Nur ein abschließendes `**` ist ein Platzhalter; Punkte, einzelne Sternchen und Regex werden nicht umgesetzt.

Methodenregeln akzeptieren auch einen Klassennamen für alle ihre Methoden, `com/acme/Main.run` für alle Überladungen oder `com/acme/Main.run(I)V` für einen JVM-Deskriptor. Abschließendes `**` prüft das Präfix der vollständigen Methodensignatur. Feldregeln unterscheiden sich; siehe [FieldRenamer](#field-renamer) und [MixinFieldRenamer](#mixin-field-renamer).

Dieser Filter wählt Anwendungsklassen und überspringt das öffentliche API-Paket sowie einen bestimmten Einstiegspunkt:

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

Die meisten JVM-Durchläufe kombinieren `globalConfig.exclusions` und `mixinExclusions` mit ihrem Klassenfilter. ControlflowJump wählt Ziele mit eigenem Filter. Mixin-Umbenenner schließen den Mixin-Bereich ein; GLSL filtert Ressourcen. Der Ausschluss aus einem Durchlauf verhindert keine notwendigen Referenzanpassungen anderer Schritte oder des Writers.

<a id="class-filter-config"></a>

### ClassFilterConfig

[Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/TransformerConfig.kt)

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `excludeStrategy` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Event**"]` | Array von Zeichenketten | Jede passende Ausschlussregel hat Vorrang vor der Auswahl. `[]` schließt nichts aus. |
| `includeStrategy` | `["**"]` | Array von Zeichenketten | Eine Klasse muss mindestens eine Regel erfüllen. `[]` wählt keine aus. |

<a id="dictionaries"></a>

## Namenswörterbücher

- `Alphabet`: Kleinbuchstaben a–z und Großbuchstaben A–Z.
- `Numbers`: Ziffern 0–9. Ein Präfix ergänzen, wenn ein gültiger Java-Quellbezeichner nötig ist.
- `ConfuseIL`: Verwendet `I`, `i`, `l` und `1`.
- `Confuse0O`: Verwendet `O`, `o` und `0`.
- `ConfuseS5`: Verwendet `S`, `s`, `5` und `$`.
- `Arabic`: Verwendet Codepunkte U+0600–U+06FF.
- `CustomIncrementable`: Nutzt Bausteine aus `globalConfig.customIncrementalDictionary`.
- `CustomDictionary`: Liest die Datei unter `globalConfig.customDictionary`.

<a id="optimization"></a>

## Optimierung

<a id="dead-code-remove"></a>

### DeadCodeRemove

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.DeadCodeRemove.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/DeadCodeRemove.kt)

Entfernt ausgewählte lokale Bytecode-Muster ohne Nutzwirkung.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `pop` | `true` | `true`, `false` | Entfernt geeignete Ein-Slot-Ladevorgänge direkt vor `POP`. |
| `pop2` | `true` | `true`, `false` | Entfernt geeignete Zwei-Slot-Ladevorgänge oder Paare von Ein-Slot-Ladevorgängen direkt vor `POP2`. |
| `fallthrough` | `true` | `true`, `false` | Entfernt ein überflüssiges `GOTO` zur nächsten Position. |

<a id="enum-optimize"></a>

### EnumOptimize

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.EnumOptimize.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/EnumOptimize.kt)

Entfernt die Array-Kopie aus geeigneten Enum-Methoden `values()`. Das zurückgegebene Array kann geteilt sein; Änderungen durch Aufrufer können spätere Ergebnisse beeinflussen.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |

<a id="kotlin-class-shrink"></a>

### KotlinClassShrink

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.KotlinClassShrink.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/KotlinClassShrink.kt)

Entfernt Kotlin-Metadaten und ändert einige Laufzeitprüfungen. Kotlin-Reflection, Serialisierung und Null-Verhalten vorher testen.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `metaData` | `true` | `true`, `false` | Entfernt Kotlin-Metadaten und Debug-Annotationen. Kotlin-Reflection kann dadurch ausfallen. |
| `intrinsics` | `true` | `true`, `false` | Bearbeitet Kotlin-`Intrinsics`-Aufrufe und entfernt unter anderem ausgewählte Null-Prüfungen. |
| `intrinsicsRemoval` | `["checkExpressionValueIsNotNull", "checkNotNullExpressionValue", "checkReturnedValueIsNotNull", "checkFieldIsNotNull", "checkParameterIsNotNull", "checkNotNullParameter"]` | Array von Zeichenketten | Exakte Namen entfernbarer Kotlin-`Intrinsics`-Methoden, sofern ihre Signatur unterstützt wird. |
| `replaceLDC` | `true` | `true`, `false` | Ersetzt geeignete Meldungsliterale an beibehaltenen `Intrinsics`-Aufrufen durch `REMOVED BY GRUNT`. |

<a id="class-shrink"></a>

### ClassShrink

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.ClassShrink.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/ClassShrink.kt)

Reduziert Klassenmetadaten und entfernt überflüssige Bytecode-Marker.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `innerClasses` | `true` | `true`, `false` | Löscht Metadaten zu inneren und äußeren Klassen. Das kann die Introspektion verschachtelter Klassen beeinflussen. |
| `unusedLabels` | `true` | `true`, `false` | Entfernt nicht referenzierte Bytecode-Labels. |
| `nopRemove` | `true` | `true`, `false` | Entfernt überflüssige `NOP`-Instruktionen. |
| `methodSignatures` | `true` | `true`, `false` | Entfernt generische Methodensignaturen. JVM-Aufrufdeskriptoren bleiben erhalten. |

<a id="source-debug-info-hide"></a>

### SourceDebugInfoHide

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.SourceDebugInfoHide.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/SourceDebugInfoHide.kt)

Entfernt oder ersetzt Quell- und Zeilenangaben. Ohne sie sind Stacktraces weniger aussagekräftig.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `sourceFiles` | `"Remove"` | `"Off"`, `"Remove"`, `"Replace"` | `Off` belässt Dateiname und Debug-Feld, `Remove` löscht beide, `Replace` wählt Werte aus `sourceNames`. |
| `lineNumbers` | `true` | `true`, `false` | Entfernt Zeilennummern der Methoden unabhängig von `sourceFiles`. |
| `sourceNames` | `[""]` | Array von Zeichenketten | Ersatzwerte. Mit `Replace` eine nicht leere Liste verwenden; `[""]` erzeugt leere Werte. |

<a id="string-equals-optimize"></a>

### StringEqualsOptimize

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.StringEqualsOptimize.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/StringEqualsOptimize.kt)

Ersetzt Gleichheit durch Hashvergleiche. Kollisionen können ungleiche Strings gleich erscheinen lassen; null kann eine Ausnahme auslösen statt false zu liefern. Nur einsetzen, wenn das akzeptabel ist.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `ignoreCase` | `true` | `true`, `false` | Ersetzt auch `equalsIgnoreCase` durch Hashes großgeschriebener Strings. False verarbeitet weiterhin geeignete `equals`-Aufrufe. |

<a id="method-inliner"></a>

### MethodInliner

`net.spartanb312.grunteon.obfuscator.process.transformers.optimize.MethodInliner.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/optimize/MethodInliner.kt)

Bettet kleine Methoden an geeigneten Aufrufstellen derselben Klasse ein. Methodenausschlüsse gelten für Aufrufer und Ziele.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `maxInstructions` | `10` | UI `1–128` · Δ `1` | Maximale echte Instruktionen der Zielmethode, einschließlich Return. ≤0 lässt keine Methode zu. |
| `maxInlinePerMethod` | `64` | UI `1–512` · Δ `1` | Maximale erfolgreiche Ersetzungen je Aufrufermethode. ≤0 deaktiviert Ersetzungen. |
| `inlineStatic` | `true` | `true`, `false` | Erlaubt das Inlining statischer Methoden. |
| `inlinePrivate` | `true` | `true`, `false` | Erlaubt das Inlining privater Instanzmethoden. |
| `inlineFinal` | `true` | `true`, `false` | Erlaubt finale Instanzmethoden und sicher einbettbare Aufrufe in finalen Klassen. |
| `preserveNullCheck` | `true` | `true`, `false` | Behält die Null-Prüfung des Empfängers bei eingebetteten Instanzaufrufen bei. False kann ändern, ob ein Null-Empfänger eine Ausnahme auslöst. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | Array von Zeichenketten | Überspringt passende Methoden; siehe [Methodenregeln](#filters). |

<a id="controlflow"></a>

## Kontrollfluss und IR-Diagnose

<a id="controlflow-flattening"></a>

### ControlflowFlattening

`net.spartanb312.grunteon.obfuscator.process.transformers.controlflow.ControlflowFlattening.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/ControlflowFlattening.kt)

Baut geeignete Flow-IR-Regionen um Dispatcher-Switches um. Eingangsframes gruppieren kompatible Blöcke. Bei beiden Flow-Durchläufen ControlflowFlattening vor ControlflowJump setzen.

Bei Schrittpaaren nutzt die Engine mindestens 1 Hauptschritt bzw. 0 Zusatz- oder Kettenschritte und hebt ein zu kleines Maximum an. Die UI-Obergrenzen gelten für den Editor. Kleine Werte begrenzen das Methodenwachstum.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `verifyBytecode` | `true` | `true`, `false` | Prüft exportierten JVM-Bytecode mit ASM `BasicInterpreter`. Beim Abstimmen eingeschaltet lassen. |
| `flowAnalyzer` | `"Hierarchy"` | `"Basic"`, `"Hierarchy"` | `Basic` nutzt grundlegende JVM-Typen; `Hierarchy` nutzt die Klassenhierarchie für genauere Frames. Dazu die Abhängigkeiten angeben. |
| `includeMethodEntry` | `true` | `true`, `false` | Nimmt den Methodeneingangsblock in den Dispatcher auf. |
| `includeExceptionBlocks` | `true` | `true`, `false` | Erlaubt geschützte Try/Catch-Blöcke und Handler in der Region. |
| `includeConstructors` | `false` | `true`, `false` | Nimmt geeignete JVM-Konstruktoren auf. |
| `includeSyntheticBridgeMethods` | `true` | `true`, `false` | Nimmt synthetische Methoden und Brückenmethoden auf. |
| `includeDefaultHelperMethods` | `true` | `true`, `false` | Nimmt Kotlin/JVM-Helfer mit Suffix `$default` auf. |
| `includeUninitializedFrames` | `false` | `true`, `false` | Erlaubt Kandidatenblöcke mit uninitialisierten Werten im Eingangsframe. Für konservative JVM-Prüfung false lassen. |
| `minFlattenedBlocks` | `2` | 32-Bit-Ganzzahl | Mindestanzahl geeigneter Flow-Blöcke je Region; effektiv mindestens 2. |
| `maxFlattenedBlocks` | `0` | 32-Bit-Ganzzahl | Maximale Anzahl ausgewählter Flow-Blöcke; ≤0 hebt das Limit auf. |
| `maxDispatcherIslands` | `0` | 32-Bit-Ganzzahl | Maximale Gruppen kompatibler Eingangsframes je Region; ≤0 ist unbegrenzt. |
| `fakeCasesPerDispatcher` | `1` | 32-Bit-Ganzzahl | Anzahl falscher Switch-Fälle pro Dispatcher-Gruppe. Negative Werte wirken wie 0. |
| `junkCases` | `true` | `true`, `false` | Erlaubt falschen Switch-Fällen einen generierten Junk-Abschluss. |
| `junkCaseChance` | `"0.35"` | `0.0–1.0` · UI Δ `0.01` | Wahrscheinlichkeit eines Junk-Abschlusses je falschem Fall, wenn `junkCases` aktiv ist. |
| `sharedFakeCaseTerminatorChance` | `"0.65"` | `0.0–1.0` · UI Δ `0.01` | Wahrscheinlichkeit, dass ein falscher Fall einen Junk-/Throw-Abschluss mit kompatiblem Eingangsframe wiederverwendet. |
| `maxJunkPreludeCalls` | `2` | UI `0–8` · Δ `1` | Maximale Anzahl an Junk-Aufrufen vor dem Abschluss. Negative Werte wirken wie 0. |
| `assignableJunkReturns` | `true` | `true`, `false` | Verwendet öffentliche statische Methoden als Junk-Rückgabewerte, wenn der Typ nachweislich zuweisbar ist. |
| `naturalReferenceValues` | `true` | `true`, `false` | Erlaubt natürliche Referenzwerte wie Strings, Wrapper und leere Arrays. |
| `expandedJunkCalls` | `false` | `true`, `false` | Sucht auch in Bibliotheksklassen nach Junk-Aufrufen. |
| `minStateOpsPerCase` | `2` | 32-Bit-Ganzzahl | Mindestzahl direkter Operationen am Zustandsschlüssel; effektiv mindestens 1. |
| `maxStateOpsPerCase` | `5` | 32-Bit-Ganzzahl | Höchstzahl direkter Operationen am Zustandsschlüssel; wird mindestens auf das effektive Minimum gesetzt. |
| `stateKeyMode` | `"Mixed"` | `"Inline"`, `"Processor"`, `"Mixed"` | `Inline` berechnet Schlüssel direkt, `Processor` verwendet generierte Helfer, `Mixed` wählt je Aktualisierung nach der folgenden Wahrscheinlichkeit. |
| `stateKeyProcessorChance` | `"0.5"` | `0.0–1.0` · UI Δ `0.01` | Wahrscheinlichkeit eines generierten Prozessors je Zustandsupdate im Modus `Mixed`. |
| `keyProcessorComplexity` | `"Light"` | `"Light"`, `"Balanced"`, `"Heavy"` | `Light` hält die Arithmetik einfach und deaktiviert Konstantenketten. `Balanced` und `Heavy` erlauben zunehmend komplexere Ausdrücke. |
| `keyProcessorMinMainSteps` | `1` | UI `1–16` · Δ `1` | Mindestzahl der Hauptschritte zur Salt-Mischung je Prozessoraktion. |
| `keyProcessorMaxMainSteps` | `3` | UI `1–16` · Δ `1` | Höchstzahl der Hauptschritte zur Salt-Mischung je Prozessoraktion. |
| `keyProcessorMinExtraSteps` | `0` | UI `0–16` · Δ `1` | Mindestzahl zusätzlicher Rechenschritte je Prozessoraktion. |
| `keyProcessorMaxExtraSteps` | `1` | UI `0–16` · Δ `1` | Höchstzahl zusätzlicher Rechenschritte je Prozessoraktion. |
| `keyProcessorMinChainSteps` | `0` | UI `0–16` · Δ `1` | Mindestzahl der Schritte in einer Konstantenkette des Prozessors. |
| `keyProcessorMaxChainSteps` | `0` | UI `0–16` · Δ `1` | Höchstzahl der Schritte in einer Konstantenkette des Prozessors. |
| `keyProcessorNativeCandidate` | `false` | `true`, `false` | Markiert generierte Zustandsprozessoren für die Native-Kompilierung. |
| `keyProcessorNativeCandidateRatio` | `"0.1"` | `0.0–1.0` · UI Δ `0.01` | Anteil markierter Zustandsprozessoren, wenn `keyProcessorNativeCandidate` aktiv ist. |
| `shuffleRegionBlocks` | `false` | `true`, `false` | Mischt die physische Anordnung der ausgewählten Blöcke. |
| `dispatcherTrailingRealBlock` | `false` | `true`, `false` | Platziert einen unbeteiligten echten Block physisch nach dem Dispatcher-Switch, ohne eine Switch-Kante dorthin anzulegen. |
| `dispatcherTrailingRealBlockChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | Wahrscheinlichkeit je Switch, wenn `dispatcherTrailingRealBlock` aktiv ist. |
| `maxExecutableInstructions` | `0` | 32-Bit-Ganzzahl | Obergrenze ausführbarer Instruktionen vor dem Import; ≤0 schaltet sie aus. |
| `maxFlowBlocks` | `0` | 32-Bit-Ganzzahl | Obergrenze importierter Flow-Blöcke je Methode; ≤0 schaltet sie aus. |
| `workerBatchSize` | `16` | 32-Bit-Ganzzahl | Klassen pro parallelem Arbeitspaket; die Engine nutzt mindestens 1. |
| `logSkips` | `true` | `true`, `false` | Meldet übersprungene Methoden aus Planung und Budgetprüfung im Debug-Protokoll. |
| `ignoreFailures` | `false` | `true`, `false` | Fährt nach einem Methodenfehler fort und lässt die Methode unverändert. Bei false wird der Fehler gemeldet. |

<a id="controlflow-flattening-ssa"></a>

### ControlflowFlatteningSSA

`net.spartanb312.grunteon.obfuscator.process.transformers.controlflow.exp.ControlflowFlatteningSSA.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/exp/ControlflowFlatteningSSA.kt)

Experimentelle SSA-basierte Kontrollflussrekonstruktion. Zunächst mit einem engen Klassenfilter testen.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `verifyExportedMethod` | `true` | `true`, `false` | Prüft exportierten JVM-Bytecode mit ASM `BasicInterpreter`. Beim Abstimmen eingeschaltet lassen. |
| `skipExceptionRegions` | `false` | `true`, `false` | Schließt Try/Catch-geschützte Blöcke und Handler aus den Regionen aus. |
| `skipConstructors` | `true` | `true`, `false` | Überspringt Instanzkonstruktoren mit `uninitializedThis`. |
| `skipSyntheticBridgeMethods` | `true` | `true`, `false` | Überspringt synthetische Methoden und Brückenmethoden. |
| `skipDefaultMethods` | `true` | `true`, `false` | Überspringt Kotlin-Helfer mit Namenssuffix `$default`. |
| `skipUninitializedObjectFlow` | `true` | `true`, `false` | Überspringt Methoden, in denen uninitialisierte Objekte Kontrollflusskanten überqueren. |
| `maxInstructions` | `1000` | 32-Bit-Ganzzahl | Obergrenze ausführbarer Instruktionen je Methode; ≤0 schaltet sie aus. |
| `maxBasicBlocks` | `0` | 32-Bit-Ganzzahl | Obergrenze geschätzter Basisblöcke vor dem Import; ≤0 schaltet sie aus. |
| `maxLocals` | `64` | 32-Bit-Ganzzahl | Obergrenze lokaler JVM-Slots je Methode; ≤0 schaltet sie aus. |
| `minRegionBlocks` | `2` | 32-Bit-Ganzzahl | Mindestzahl der Basisblöcke pro Region; effektiv mindestens 1. |
| `maxRegionBlocks` | `8` | 32-Bit-Ganzzahl | Maximale Basisblöcke je Region; wird bei Bedarf auf das effektive Minimum erhöht. |
| `maxEstimatedDispatcherArgs` | `64` | 32-Bit-Ganzzahl | Budget für geschätzte Dispatcher-Argumente je Region; ≤0 schaltet es aus. |
| `parallelBatchSize` | `16` | 32-Bit-Ganzzahl | Klassen pro parallelem Arbeitspaket; die Engine nutzt mindestens 1. |
| `logBudgetSkips` | `true` | `true`, `false` | Protokolliert Methoden, die wegen eines Limits übersprungen werden. |
| `ignoreFailures` | `false` | `true`, `false` | Fährt nach einem Methodenfehler fort und lässt die Methode unverändert. Bei false wird der Fehler gemeldet. |

<a id="controlflow-jump"></a>

### ControlflowJump

`net.spartanb312.grunteon.obfuscator.process.transformers.controlflow.ControlflowJump.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/ControlflowJump.kt)

Umschließt echte Flow-IR-Kanten mit opaken Prädikaten und kann Throw/Catch-Brücken einbauen. Falsche Pfade sind abgesichert; geeignete Kanten brauchen kompatible Verifier-Frames. Dieser Durchlauf wählt Ziele mit seinem eigenen classFilter. Benötigte globale und Mixin-Ausschlüsse dorthin kopieren.

Für Schrittpaare gelten dieselben Untergrenzen und dieselbe Maximumkorrektur wie bei [ControlflowFlattening](#controlflow-flattening).

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `chance` | `"0.25"` | `0.0–1.0` · UI Δ `0.01` | Wahrscheinlichkeit, eine geeignete echte Kante mit einem opaken Junk-Zweig zu umgeben. |
| `mangledIfChance` | `"0.25"` | `0.0–1.0` · UI Δ `0.01` | Wahrscheinlichkeit, ein geeignetes IF in opake Gatter mit falschen Zweigen zu zerlegen. |
| `maxBranchesPerMethod` | `4` | UI `1–32` · Δ `1` | Maximale gewöhnliche Junk-Zweige je Methode; effektiv mindestens 1. `chance: "0"` schaltet das normale Einfügen aus. |
| `maxMangledIfsPerMethod` | `4` | UI `0–32` · Δ `1` | Obergrenze für umgeformte IFs je Methode; ≤0 schaltet die Umformung aus. |
| `mangledFakeLoopChance` | `"0.35"` | `0.0–1.0` · UI Δ `0.01` | Wahrscheinlichkeit, dass ein falscher IF-Zweig zum Gatter zurückführt statt in einem Junk-Abschluss zu enden. |
| `sharedJunkExitChance` | `"0.65"` | `0.0–1.0` · UI Δ `0.01` | Wahrscheinlichkeit, dass ein falscher Zweig nach seinem Junk-Vorlauf einen gemeinsamen Ausgang nutzt. |
| `junkTerminalThrowChance` | `"0.2"` | `0.0–1.0` · UI Δ `0.01` | Wahrscheinlichkeit, dass der Junk-Abschluss `null` wirft statt einen Wert zurückzugeben. |
| `dispatcherLandingJunkChance` | `"0.0"` | `0.0–1.0` · UI Δ `0.01` | Wahrscheinlichkeit eines falschen Landeblocks neben einem CFF-Switch über die opake falsche Kante. Der reale Pfad bleibt auf der wahren Kante. |
| `maxDispatcherLandingJunkBlocksPerMethod` | `4` | UI `0–32` · Δ `1` | Obergrenze für Landeblöcke; ≤0 deaktiviert sie. Das effektive `maxBranchesPerMethod` begrenzt sie zusätzlich. |
| `exceptionBridgeChance` | `"0.0"` | `0.0–1.0` · UI Δ `0.01` | Wahrscheinlichkeit, eine geeignete echte Kante über eine Throw/Catch-Brücke umzuleiten. |
| `maxExceptionBridgesPerMethod` | `4` | UI `0–32` · Δ `1` | Obergrenze für Throw/Catch-Brücken je Methode; ≤0 deaktiviert sie. |
| `predicateProcessorMinMainSteps` | `1` | UI `1–8` · Δ `1` | Mindestzahl arithmetischer Hauptschritte im normalen Prädikatprozessor. |
| `predicateProcessorMaxMainSteps` | `2` | UI `1–8` · Δ `1` | Höchstzahl arithmetischer Hauptschritte im normalen Prädikatprozessor. |
| `predicateProcessorMinExtraSteps` | `0` | UI `0–8` · Δ `1` | Mindestzahl zusätzlicher Rechenschritte im normalen Prädikatprozessor. |
| `predicateProcessorMaxExtraSteps` | `1` | UI `0–8` · Δ `1` | Höchstzahl zusätzlicher Rechenschritte im normalen Prädikatprozessor. |
| `predicateProcessorMinChainSteps` | `1` | UI `0–8` · Δ `1` | Mindestzahl der Schritte zur Kodierung der Prädikatkonstanten. |
| `predicateProcessorMaxChainSteps` | `2` | UI `0–8` · Δ `1` | Höchstzahl der Schritte zur Kodierung der Prädikatkonstanten. |
| `predicateRandomBoundChance` | `"0.15"` | `0.0–1.0` · UI Δ `0.01` | Wahrscheinlichkeit, dass ein Gatter `ThreadLocalRandom.nextInt(bound)` mit leichten Prozessoraktionen nutzt. |
| `randomBoundPredicateMinMainSteps` | `1` | UI `1–8` · Δ `1` | Mindestzahl der Hauptschritte für den Prozessor mit Zufallsgrenze. |
| `randomBoundPredicateMaxMainSteps` | `1` | UI `1–8` · Δ `1` | Höchstzahl der Hauptschritte für den Prozessor mit Zufallsgrenze. |
| `randomBoundPredicateMinExtraSteps` | `0` | UI `0–8` · Δ `1` | Mindestzahl der Zusatzschritte für den Prozessor mit Zufallsgrenze. |
| `randomBoundPredicateMaxExtraSteps` | `0` | UI `0–8` · Δ `1` | Höchstzahl der Zusatzschritte für den Prozessor mit Zufallsgrenze. |
| `randomBoundPredicateMinChainSteps` | `1` | UI `0–8` · Δ `1` | Mindestzahl der Konstantenkettenschritte für den Prozessor mit Zufallsgrenze. |
| `randomBoundPredicateMaxChainSteps` | `1` | UI `0–8` · Δ `1` | Höchstzahl der Konstantenkettenschritte für den Prozessor mit Zufallsgrenze. |
| `predicateProcessorNativeCandidate` | `false` | `true`, `false` | Markiert generierte Prädikatprozessoren für die Native-Kompilierung. |
| `predicateProcessorNativeCandidateRatio` | `"0.1"` | `0.0–1.0` · UI Δ `0.01` | Anteil markierter Prozessoren, wenn `predicateProcessorNativeCandidate` aktiv ist. |
| `maxPreludeCalls` | `2` | UI `0–8` · Δ `1` | Maximale Anzahl an Junk-Aufrufen vor dem Abschluss. Negative Werte wirken wie 0. |
| `assignableJunkReturns` | `true` | `true`, `false` | Verwendet öffentliche statische Methoden als Junk-Rückgabewerte, wenn der Typ nachweislich zuweisbar ist. |
| `naturalReferenceValues` | `true` | `true`, `false` | Erlaubt natürliche Referenzwerte wie Strings, Wrapper und leere Arrays. |
| `expandedJunkCalls` | `false` | `true`, `false` | Sucht auch in Bibliotheksklassen nach Junk-Aufrufen. |
| `verifyBytecode` | `true` | `true`, `false` | Prüft exportierten JVM-Bytecode mit ASM `BasicInterpreter`. Beim Abstimmen eingeschaltet lassen. |
| `flowAnalyzer` | `"Hierarchy"` | `"Basic"`, `"Hierarchy"` | `Basic` nutzt grundlegende JVM-Typen; `Hierarchy` nutzt die Klassenhierarchie für genauere Frames. Dazu die Abhängigkeiten angeben. |
| `ignoreFailures` | `false` | `true`, `false` | Fährt nach einem Methodenfehler fort und lässt die Methode unverändert. Bei false wird der Fehler gemeldet. |
| `workerBatchSize` | `16` | 32-Bit-Ganzzahl | Klassen pro parallelem Arbeitspaket; die Engine nutzt mindestens 1. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | Array von Zeichenketten | Überspringt passende Methoden; siehe [Methodenregeln](#filters). |

<a id="flow-ir-round-trip"></a>

### FlowIRRoundTrip

`net.spartanb312.grunteon.obfuscator.process.transformers.controlflow.roundtrip.FlowIRRoundTrip.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/roundtrip/FlowIRRoundTrip.kt)

Diagnosedurchlauf zum Import von Methoden in Flow IR und Rückexport in JVM-Bytecode. Hilft, Import- und Exportfehler einzugrenzen.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `verifyExportedMethod` | `true` | `true`, `false` | Prüft exportierten JVM-Bytecode mit ASM `BasicInterpreter`. Beim Abstimmen eingeschaltet lassen. |
| `flowAnalyzer` | `"Hierarchy"` | `"Basic"`, `"Hierarchy"` | `Basic` nutzt grundlegende JVM-Typen; `Hierarchy` nutzt die Klassenhierarchie für genauere Frames. Dazu die Abhängigkeiten angeben. |
| `ignoreFailures` | `false` | `true`, `false` | Fährt nach einem Methodenfehler fort und lässt die Methode unverändert. Bei false wird der Fehler gemeldet. |

<a id="ssa-round-trip"></a>

### SSARoundTrip

`net.spartanb312.grunteon.obfuscator.process.transformers.controlflow.roundtrip.SSARoundTrip.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/controlflow/roundtrip/SSARoundTrip.kt)

Diagnosedurchlauf zum Import von Methoden in SSA-IR und Rückexport in JVM-Bytecode.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `verifyExportedMethod` | `true` | `true`, `false` | Prüft exportierten JVM-Bytecode mit ASM `BasicInterpreter`. Beim Abstimmen eingeschaltet lassen. |
| `ignoreFailures` | `false` | `true`, `false` | Fährt nach einem Methodenfehler fort und lässt die Methode unverändert. Bei false wird der Fehler gemeldet. |

<a id="encryption"></a>

## Konstanten und Arithmetik

<a id="arithmetic-substitute"></a>

### ArithmeticSubstitute

`net.spartanb312.grunteon.obfuscator.process.transformers.encrypt.ArithmeticSubstitute.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/encrypt/ArithmeticSubstitute.kt)

Ersetzt ausgewählte JVM-Arithmetikinstruktionen durch äquivalente Ausdrücke. Der Durchlauf ist als veraltet markiert, da die Muster leicht umkehrbar sind.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `chance` | `"0.3"` | `0.0–1.0` · UI Δ `0.01` | Basiswahrscheinlichkeit je geeigneter Operation vor dynamischer Skalierung. |
| `maxInstructions` | `16384` | 32-Bit-Ganzzahl | Überspringt Methoden ab dieser Knotenzahl und stoppt weitere Ersetzungen, wenn sie erreicht wird. Positiven Wert wählen. |
| `dynamicStrength` | `true` | `true`, `false` | Multipliziert die Wahrscheinlichkeit mit `(maxInstructions - currentSize) / maxInstructions`, begrenzt auf 0–1. Größere Methoden werden seltener verändert. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | Array von Zeichenketten | Überspringt passende Methoden; siehe [Methodenregeln](#filters). |

<a id="number-basic-encrypt"></a>

### NumberBasicEncrypt

`net.spartanb312.grunteon.obfuscator.process.transformers.encrypt.number.NumberBasicEncrypt.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/encrypt/number/NumberBasicEncrypt.kt)

Ersetzt Zahlenliterale durch Ausdrücke, die den Wert rekonstruieren.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `integer` | `true` | `true`, `false` | Verarbeitet geeignete `int`-Konstanten. |
| `integerChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | Basiswahrscheinlichkeit je geeignetem `int`-Literal, wenn `integer` aktiv ist. |
| `long` | `true` | `true`, `false` | Verarbeitet geeignete `long`-Konstanten. |
| `longChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | Basiswahrscheinlichkeit je geeignetem `long`-Literal, wenn `long` aktiv ist. |
| `float` | `true` | `true`, `false` | Verarbeitet geeignete `float`-Konstanten. |
| `floatChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | Basiswahrscheinlichkeit je geeignetem `float`-Literal, wenn `float` aktiv ist. |
| `double` | `true` | `true`, `false` | Verarbeitet geeignete `double`-Konstanten. |
| `doubleChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | Basiswahrscheinlichkeit je geeignetem `double`-Literal, wenn `double` aktiv ist. |
| `maxInstructions` | `16384` | 32-Bit-Ganzzahl | Überspringt Methoden ab dieser Anzahl von Instruktionsknoten einschließlich Pseudoinstruktionen. Positiven Grenzwert wählen; ≤0 überspringt alle. |
| `dynamicStrength` | `true` | `true`, `false` | Multipliziert die Wahrscheinlichkeit mit `(maxInstructions - currentSize) / maxInstructions`, begrenzt auf 0–1. Größere Methoden werden seltener verändert. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | Array von Zeichenketten | Überspringt passende Methoden; siehe [Methodenregeln](#filters). |

<a id="string-arrayed-encrypt"></a>

### StringArrayedEncrypt (StringBasicEncrypt)

`net.spartanb312.grunteon.obfuscator.process.transformers.encrypt.string.StringArrayedEncrypt.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/encrypt/string/StringArrayedEncrypt.kt)

Speichert verschlüsselte Literale in einem Klassenarray und erzeugt JVM-Code zur Rekonstruktion. Der Anzeigename lautet StringBasicEncrypt; in JSON den genauen Typ oben verwenden.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `carray` | `true` | `true`, `false` | Baut den verschlüsselten Text aus einem Zeichenarray auf, statt ein Stringliteral zu laden. |
| `invokeDynamics` | `true` | `true`, `false` | Bearbeitet auch unterstützte `invokedynamic`-Stellen zur String-Verkettung. |
| `nativeCandidate` | `false` | `true`, `false` | Markiert erzeugte JVM-Helfer für die spätere [Native-Kompilierung](#native-pipeline). Schaltet sie nicht selbst ein. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | Array von Zeichenketten | Überspringt passende Methoden; siehe [Methodenregeln](#filters). |

<a id="miscellaneous"></a>

## Felder, Parameter und zusätzliche Klassen

<a id="declared-fields-extract"></a>

### DeclaredFieldsExtract

`net.spartanb312.grunteon.obfuscator.process.transformers.miscellaneous.DeclaredFieldsExtract.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/miscellaneous/DeclaredFieldsExtract.kt)

Verschiebt geeignete statische `ConstantValue`-Initialisierungen nach `<clinit>` und löscht das Konstantenattribut. Interfaces und Annotationstypen werden übersprungen. Nur der Klassenfilter ist einstellbar.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |

<a id="parameter-obfuscate"></a>

### ParameterObfuscate

`net.spartanb312.grunteon.obfuscator.process.transformers.miscellaneous.ParameterObfuscate.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/miscellaneous/ParameterObfuscate.kt)

Ändert geeignete Methodendeskriptoren und Aufrufstellen, um Parametertypen zu verschleiern. Vor größerem Umfang die Verknüpfung mit externen Aufrufern testen.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `onlyPrivateMethod` | `true` | `true`, `false` | True beschränkt Kandidaten auf private Methoden. False berücksichtigt auch nicht private statische Methoden. |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |

<a id="trash-class-generator"></a>

### TrashClassGenerator

`net.spartanb312.grunteon.obfuscator.process.transformers.miscellaneous.TrashClassGenerator.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/miscellaneous/TrashClassGenerator.kt)

Erzeugt zusätzliche Klassen. Die folgenden Einstellungen gelten für den eingebauten Provider genesis; externe Provider können sie anders auslegen. Nach der Optimierung und vor den späteren Obfuskationsschritten platzieren.

Bei Min-/Max-Paaren sind Felder mindestens 0, Methoden und Schritte mindestens 1. Ein Maximum unter dem Minimum wird angehoben.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `provider` | `"genesis"` | Zeichenkette | Registrierte Provider-ID oder `genesis`. Unbekannte IDs fallen mit Warnung auf genesis zurück. |
| `providerOptions` | `[]` | Array von Zeichenketten | Providerspezifische Liste mit `key=value`-Zeichenketten; beim eingebauten Provider ungenutzt. |
| `classCount` | `32` | UI `0–4096` · Δ `1` | Anzahl zusätzlicher Klassen. Der eingebaute Provider begrenzt sie auf 0–4096. |
| `packages` | `["net/spartanb312/grunteon/trash"]` | Array von Zeichenketten | Zielpakete in Punkt- oder Schrägstrichnotation. Ein leerer effektiver Pool fällt auf den Standardpaketpfad zurück. |
| `mirrorInputPackages` | `false` | `true`, `false` | Nutzt zusätzlich nicht leere Pakete der Eingabeklassen. |
| `classPrefix` | `"Trash"` | Zeichenkette | Präfix für erzeugte Klassennamen, vom eingebauten Provider bereinigt. |
| `memberPrefix` | `"t"` | Zeichenkette | Präfix für erzeugte Feld- und Methodennamen, vom eingebauten Provider bereinigt. |
| `dictionary` | `"Alphabet"` | [Wörterbuch](#dictionaries) | Quelle der Namen; siehe [Wörterbücher](#dictionaries). |
| `classVersion` | `0` | UI `0–65` · Δ `1` | Major-Version der Klassendatei, etwa 52 für Java 8. Positive Werte gelten direkt. ≤0 wählt die niedrigste Eingabeversion (mindestens 49) oder ersatzweise 52. |
| `minFields` | `1` | UI `0–64` · Δ `1` | Minimale Anzahl statischer Felder pro Klasse. |
| `maxFields` | `4` | UI `0–64` · Δ `1` | Maximale Anzahl statischer Felder pro Klasse. |
| `minMethods` | `2` | UI `1–128` · Δ `1` | Minimale Anzahl erzeugter Methoden pro Klasse. |
| `maxMethods` | `6` | UI `1–128` · Δ `1` | Maximale Anzahl erzeugter Methoden pro Klasse. |
| `minMethodSteps` | `2` | UI `1–64` · Δ `1` | Minimale Anzahl arithmetischer Schritte pro erzeugter int-Methode. |
| `maxMethodSteps` | `8` | UI `1–64` · Δ `1` | Maximale Anzahl arithmetischer Schritte pro erzeugter int-Methode. |
| `stringMethodChance` | `"0.25"` | `0.0–1.0` · UI Δ `0.01` | Wahrscheinlichkeit einer String-Rückgabe statt int oder Object. Die Engine begrenzt sie auf 0–1. |
| `generatedMarkers` | `true` | `true`, `false` | Setzt Marker für erzeugte Klassen und Member, die PostProcess entfernen kann. |

<a id="antidebug"></a>

## Laufzeitmaterial und Täuschtexte

<a id="anti-llm"></a>

### AntiLLM

`net.spartanb312.grunteon.obfuscator.process.transformers.antidebug.AntiLLM.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/antidebug/AntiLLM.kt)

Fügt Täuschtexte für automatisierte Analyse in Klassenmetadaten, Annotationen und optionale Ressourcen ein. Vor ControlflowFlattening/ControlflowJump ausführen, wenn deren Junk-Code diese Texte nutzen soll. Der Klassenfilter begrenzt keine erzeugten Ressourcen oder Trägerklassen.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `userPhrases` | `[]` | Array von Zeichenketten | Ergänzt eigene Phrasen; Leerraum am Rand, leere und doppelte Einträge werden entfernt. |
| `defaultPhrases` | `true` | `true`, `false` | Ergänzt eingebaute Phrasen. Ist es aus und fehlen eigene Phrasen, bleibt der Pool leer. |
| `poolSize` | `128` | UI `0–4096` · Δ `1` | Gewünschte Größe des gemeinsamen Textpools; ≤0 leert ihn. |
| `maxStringLength` | `384` | UI `64–2048` · Δ `1` | Zeichenlimit je erzeugtem Text. Die Engine begrenzt es auf 64–2048. |
| `feedJunkCode` | `true` | `true`, `false` | Stellt den Pool späterem Junk-Code zur Verfügung, der die Texte als Stringliterale einbetten kann. |
| `sourceDebug` | `true` | `true`, `false` | Hängt Ködertexte an die `SourceDebugExtension` der ausgewählten Klassen an. |
| `sourceDebugSize` | `1536` | UI `0–8192` · Δ `1` | Maximale zusätzliche Köderzeichen je Klasse. ≤0 fügt keinen Debug-Text an. |
| `classAnnotations` | `true` | `true`, `false` | Fügt ausgewählten Klassen zur Laufzeit unsichtbare Annotationen hinzu. |
| `memberAnnotations` | `true` | `true`, `false` | Fügt Methoden und Feldern zur Laufzeit unsichtbare Annotationen hinzu. |
| `maxAnnotatedMembersPerClass` | `6` | UI `0–64` · Δ `1` | Maximalzahl annotierter Methoden und maximaler Felder, getrennt je Klasse. ≤0 annotiert keine. |
| `fakeResources` | `true` | `true`, `false` | Erzeugt Markdown-Köderressourcen aus dem Pool, wenn er nicht leer ist. |
| `resourceCount` | `4` | UI `0–128` · Δ `1` | Anzahl der Köderressourcen bei aktiver Funktion und nicht leerem Pool. ≤0 schreibt keine. |
| `resourceSize` | `4096` | UI `256–65535` · Δ `1` | Zeichenlimit je Köderressource; die Engine nutzt mindestens 256. |
| `carrierClasses` | `true` | `true`, `false` | Erzeugt Trägerklassen mit öffentlichen statischen Methoden für String-Argumente des Junk-Codes. |
| `carrierClassCount` | `2` | UI `0–64` · Δ `1` | Gewünschte Trägerklassenanzahl, wenn aktiv. ≤0 erzeugt keine. |
| `carrierPackage` | `"net/spartanb312/grunteon/internal/llm"` | Zeichenkette | Paket der Trägerklassen, mit Punkten oder Schrägstrichen. Leer nutzt den gezeigten Standardpfad. |

<a id="runtime-material"></a>

### RuntimeMaterial

`net.spartanb312.grunteon.obfuscator.process.transformers.antidebug.RuntimeMaterial.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/antidebug/RuntimeMaterial.kt)

Fügt Laufzeitwerte ein, die durch Debugger- oder Agent-Signale verändert werden können. Für die Integration nach Umleitungen und vor ReferenceObfuscate ausführen. Mit den normalen JVM-Flags und Agenten der Anwendung testen.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `classChance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | Wahrscheinlichkeit der Injektion je ausgewählter Klasse. |
| `clinit` | `true` | `true`, `false` | Fügt die klassenweite Veränderung in `<clinit>` ein. |
| `constructors` | `true` | `true`, `false` | Fügt Veränderungen in Instanzkonstruktoren ein. |
| `constructorLimit` | `8` | UI `0–64` · Δ `1` | Maximale geänderte Konstruktoren je Klasse. ≤0 ändert keine. |
| `detectSources` | `{}` | JSON-Objekt | Zu prüfende Prozesseingaben; siehe [Quellen](#runtime-material-detect-sources). |
| `detectTokens` | `{}` | JSON-Objekt | Teilzeichenketten für die Erkennung; siehe [Suchbegriffe](#runtime-material-detect-tokens). |
| `draftMaterialMetadata` | `true` | `true`, `false` | Erzeugt temporäre Metadaten, damit späteres ReferenceObfuscate die Werte für seine Schlüssel nutzen kann. |
| `nativeCandidate` | `false` | `true`, `false` | Markiert den erzeugten Guard zur Native-Validierung und Kompilierung. |

<a id="runtime-material-detect-sources"></a>

#### RuntimeMaterial · detectSources

[Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/antidebug/RuntimeMaterial.kt)

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `inputArguments` | `true` | `true`, `false` | Liest JVM-Startargumente über `RuntimeMXBean`. |
| `javaToolOptionsEnv` | `true` | `true`, `false` | Prüft die Umgebungsvariable `JAVA_TOOL_OPTIONS`. |
| `jdkJavaOptionsEnv` | `true` | `true`, `false` | Prüft die Umgebungsvariable `JDK_JAVA_OPTIONS`. |
| `javaOptionsEnv` | `true` | `true`, `false` | Prüft die Umgebungsvariable `_JAVA_OPTIONS`. |
| `jmxRemoteProperty` | `false` | `true`, `false` | Nimmt den Namen der Property `com.sun.management.jmxremote` in den Prüftext auf, wenn sie gesetzt ist. Für die Erkennung auch den JMX-Suchbegriff aktivieren. |

<a id="runtime-material-detect-tokens"></a>

#### RuntimeMaterial · detectTokens

[Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/antidebug/RuntimeMaterial.kt)

Sucht in den ausgewählten Quellen nach Teilzeichenketten ohne Beachtung der Groß-/Kleinschreibung.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `jdwp` | `true` | `true`, `false` | Erkennt `jdwp`. |
| `xdebug` | `true` | `true`, `false` | Erkennt `-Xdebug`. |
| `xrunjdwp` | `true` | `true`, `false` | Erkennt `-Xrunjdwp`. |
| `noVerify` | `true` | `true`, `false` | Erkennt `-noverify`, `-Xverify:none` und deaktivierte lokale oder entfernte Bytecode-Verifikation. |
| `dtSocket` | `true` | `true`, `false` | Erkennt `transport=dt_socket`. |
| `dtShmem` | `true` | `true`, `false` | Erkennt `transport=dt_shmem`. |
| `genericAgentlib` | `false` | `true`, `false` | Erkennt allgemeine `-agentlib`-Argumente. Profiler oder APM können Fehlalarme auslösen. |
| `genericAgentpath` | `false` | `true`, `false` | Erkennt allgemeine `-agentpath`-Argumente. Profiler oder APM können Fehlalarme auslösen. |
| `javaAgent` | `false` | `true`, `false` | Erkennt `-javaagent`, auch bei legitimer Instrumentierung. |
| `jmxRemote` | `false` | `true`, `false` | Erkennt `jmxremote`, auch bei normalem JMX-Monitoring. |
| `extra` | `[]` | Array von Zeichenketten | Zusätzliche wörtliche Teilzeichenketten. Rand-Leerraum, leere und doppelte Einträge werden entfernt; die Suche nutzt Kleinschreibung. |

<a id="redirect"></a>

## Umleitung von Aufrufen und Feldzugriffen

<a id="invoke-dispatcher"></a>

### InvokeDispatcher

`net.spartanb312.grunteon.obfuscator.process.transformers.redirect.InvokeDispatcher.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/redirect/InvokeDispatcher.kt)

Leitet geeignete Aufrufe über generierte Dispatcher. Bei gemeinsamer Nutzung vor InvokeProxy und FieldAccessProxy ausführen.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `chance` | `"0.3"` | `0.0–1.0` · UI Δ `0.01` | Wahrscheinlichkeit je geeignetem Aufruf. |
| `maxParams` | `10` | 32-Bit-Ganzzahl | Maximale Dispatcher-Argumentzahl einer Aufrufform, gegebenenfalls mit Empfänger. Nicht negativ wählen; 0 erlaubt nur Formen ohne Argumente. |
| `maxHandles` | `10` | 32-Bit-Ganzzahl | Maximale Kandidatenaufrufe je Rückgabetypgruppe und Klasse. Ein Dispatcher braucht mindestens zwei Aufrufe; unter 2 entsteht keiner. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | Array von Zeichenketten | Überspringt passende Methoden; siehe [Methodenregeln](#filters). |

<a id="invoke-proxy"></a>

### InvokeProxy

`net.spartanb312.grunteon.obfuscator.process.transformers.redirect.InvokeProxy.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/redirect/InvokeProxy.kt)

Ersetzt geeignete direkte Methodenaufrufe durch generierte Proxy-Aufrufe.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `chance` | `"0.3"` | `0.0–1.0` · UI Δ `0.01` | Wahrscheinlichkeit je geeignetem Aufruf. |
| `outer` | `true` | `true`, `false` | Erlaubt eine externe Proxy-Klasse, wenn Zielklasse und Methode öffentlich sind; sonst sitzt der Proxy beim Aufrufer. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | Array von Zeichenketten | Überspringt passende Methoden; siehe [Methodenregeln](#filters). |

<a id="field-access-proxy"></a>

### FieldAccessProxy

`net.spartanb312.grunteon.obfuscator.process.transformers.redirect.FieldAccessProxy.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/redirect/FieldAccessProxy.kt)

Ersetzt geeignete Feldzugriffe durch Zugriffsmethoden.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `chance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | Wahrscheinlichkeit je geeignetem Feldzugriff. |
| `getStatic` | `true` | `true`, `false` | Ersetzt statische Lesezugriffe (`GETSTATIC`) durch Getter. |
| `putStatic` | `true` | `true`, `false` | Ersetzt statische Schreibzugriffe (`PUTSTATIC`) durch Setter. |
| `getField` | `true` | `true`, `false` | Ersetzt Lesezugriffe auf Instanzfelder (`GETFIELD`) durch Getter. |
| `putField` | `true` | `true`, `false` | Ersetzt Schreibzugriffe auf Instanzfelder (`PUTFIELD`) durch Setter. |
| `outer` | `true` | `true`, `false` | Erlaubt eine externe Proxy-Klasse, wenn Zielklasse und Feld öffentlich sind; sonst sitzt der Proxy beim Aufrufer. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | Array von Zeichenketten | Überspringt passende Methoden; siehe [Methodenregeln](#filters). |

<a id="renaming"></a>

## Umbenennung

<a id="class-renamer"></a>

### ClassRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.ClassRenamer.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/ClassRenamer.kt)

Erzeugt Klassenzuordnungen. Nach der Umbenennung aktualisiert PostProcess unterstützte Einstiegspunkt-Ressourcen. Einstiegspunkte externer Systeme per Klassenregel ausschließen.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `dictionary` | `"Alphabet"` | [Wörterbuch](#dictionaries) | Quelle der Namen; siehe [Wörterbücher](#dictionaries). |
| `parent` | `"net/spartanb312/obf/"` | Zeichenkette | Wörtliches JVM-Paketpräfix, z. B. `com/acme/`. Mit Schrägstrich abschließen; leer legt Namen ins Standardpaket. |
| `prefix` | `""` | Zeichenkette | Zeichenkette vor dem erzeugten Namen. Leer fügt nichts hinzu. |
| `reversed` | `false` | `true`, `false` | Fügt vor dem erzeugten einfachen Namen U+202E ein, um die Schreibrichtung zu beeinflussen. |
| `shuffled` | `false` | `true`, `false` | Mischt die Reihenfolge der Klassenzuordnungen. |
| `corruptedName` | `false` | `true`, `false` | Fügt U+0000 in ausgewählte Namen ein. Normale Loader oder Tools können die JAR-Einträge dann eventuell nicht lesen. |
| `corruptedExclusion` | `[]` | Array von Zeichenketten | Klassenmuster, die U+0000 ausschließen. Die Klassen können weiterhin umbenannt werden. |
| `corruptExPredicate` | `[]` | Abgeleitet; weglassen | Abgeleiteter Filter. In handgeschriebenem JSON weglassen: gespeichertes `[]` überschreibt den Filter aus `corruptedExclusion`, und das Schreiben eines nicht leeren Filters kann scheitern. Bei Bedarf `corruptedExclusion` direkt in JSON ändern. |

<a id="field-renamer"></a>

### FieldRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.FieldRenamer.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/FieldRenamer.kt)

Benennt Felder mit Kollisionsprüfung entlang der Hierarchie um. Record-Komponenten und Ausschlüsse können eine ganze vererbte Feldgruppe erhalten, damit Referenzen weiter funktionieren.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `dictionary` | `"Alphabet"` | [Wörterbuch](#dictionaries) | Quelle der Namen; siehe [Wörterbücher](#dictionaries). |
| `prefix` | `""` | Zeichenkette | Zeichenkette vor dem erzeugten Namen. Leer fügt nichts hinzu. |
| `reversed` | `false` | `true`, `false` | Hängt U+200E an den erzeugten Feldnamen an. |
| `shuffled` | `true` | `true`, `false` | Wird gespeichert, hat derzeit aber keine Wirkung. Die Zuordnung folgt der sortierten Klassenreihenfolge. |
| `heavyOverloads` | `true` | `true`, `false` | Erlaubt unterschiedlichen Felddeskriptoren denselben erzeugten Namen, sofern zulässig. |
| `aggressiveShadowNames` | `true` | `true`, `false` | Lockert Namensprüfungen bei Nachfahren, soweit private Felder es erlauben. Prüfungen vererbter Kollisionen bleiben bestehen. |
| `excludedNames` | `["INSTANCE", "Companion"]` | Array von Zeichenketten | Behält diese exakten Feldnamen unabhängig von ihrer Klasse. |
| `fieldExclusions` | `[]` | Array von Zeichenketten | Behält deklarierte Felder per exaktem `pkg/Owner.field` oder Präfix mit `**`, etwa `pkg/Owner.**`. Keine regulären Ausdrücke. |
| `malPrefix` | `""` | Zeichenkette | Abgeleitetes Präfix aus `prefix`, sofern JSON es nicht explizit setzt. Beim manuellen Ändern von `prefix` weglassen, damit kein alter Wert die Änderung überschreibt. |

<a id="method-renamer"></a>

### MethodRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.MethodRenamer.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/MethodRenamer.kt)

Benennt Methoden in kompatiblen Überschreibungsgruppen um. Extern aufgerufene APIs ausschließen und Frameworks mit Namenssuche testen.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `dictionary` | `"Alphabet"` | [Wörterbuch](#dictionaries) | Quelle der Namen; siehe [Wörterbücher](#dictionaries). |
| `enums` | `true` | `true`, `false` | Erlaubt Enum-Methoden. Sondermethoden wie `values` und `valueOf` bleiben geschützt. |
| `interfaces` | `true` | `true`, `false` | Erlaubt das Umbenennen von Interface-Methoden, wenn die Hierarchie es zulässt. |
| `heavyOverloads` | `true` | `true`, `false` | Verwendet erzeugte Methodennamen für verschiedene kompatible Signaturen wieder. |
| `aggressiveShadowNames` | `true` | `true`, `false` | Erlaubt mehr Wiederverwendung in verwandten Klassen. False prüft Namen in Nachfahren konservativer. |
| `solveBridge` | `true` | `true`, `false` | Versucht, Brückenmethoden und Überschreibungsgruppen bei der Namensvergabe konsistent zu halten. |

<a id="local-var-renamer"></a>

### LocalVarRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.LocalVarRenamer.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/LocalVarRenamer.kt)

Benennt lokale Debug-Namen um, ohne Slots zu ändern. Kann die Metadaten auch entfernen.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `dictionary` | `"Alphabet"` | [Wörterbuch](#dictionaries) | Quelle der Namen; siehe [Wörterbücher](#dictionaries). |
| `prefix` | `"\u202E"` | Zeichenkette | Präfix lokaler Namen; der Standard ist U+202E als JSON-Escape. |
| `deleteASMInfo` | `false` | `true`, `false` | Löscht Metadaten lokaler Variablen und Methodenparameter, statt lokale Namen zu ändern. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | Array von Zeichenketten | Überspringt passende Methoden; siehe [Methodenregeln](#filters). |

<a id="mixin-class-renamer"></a>

### MixinClassRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.MixinClassRenamer.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/MixinClassRenamer.kt)

Wählt Klassen aus `globalConfig.mixinExclusions`, die auch den globalen und lokalen Filter passieren, und aktualisiert die angegebenen Mixin-JSON-Ressourcen.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `dictionary` | `"Alphabet"` | [Wörterbuch](#dictionaries) | Quelle der Namen; siehe [Wörterbücher](#dictionaries). |
| `targetPackage` | `"net/spartanb312/obf/mixins/"` | Zeichenkette | JVM-Zielpaket. Punkt- oder Schrägstrichnotation wird normalisiert und der abschließende Schrägstrich bei Bedarf ergänzt. |
| `prefix` | `""` | Zeichenkette | Zeichenkette vor dem erzeugten Namen. Leer fügt nichts hinzu. |
| `mixinFiles` | `["mixins.example.json"]` | Array von Zeichenketten | Exakte JAR-Eintragspfade der zu aktualisierenden Mixin-Konfigurationen. |
| `refmapFiles` | `["mixins.example.refmap.json"]` | Array von Zeichenketten | Exakte JAR-Eintragspfade der zu aktualisierenden Mixin-Refmap-Dateien. |
| `shuffled` | `false` | `true`, `false` | Mischt die Vergabereihenfolge für Mixin-Klassennamen. |

<a id="mixin-field-renamer"></a>

### MixinFieldRenamer

`net.spartanb312.grunteon.obfuscator.process.transformers.rename.MixinFieldRenamer.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/rename/MixinFieldRenamer.kt)

Benennt geeignete Felder im selben Mixin-Klassenbereich wie MixinClassRenamer um. Danach Mixin-Loader und Zielbindungen testen.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `dictionary` | `"Alphabet"` | [Wörterbuch](#dictionaries) | Quelle der Namen; siehe [Wörterbücher](#dictionaries). |
| `prefix` | `""` | Zeichenkette | Zeichenkette vor dem erzeugten Namen. Leer fügt nichts hinzu. |
| `shuffled` | `true` | `true`, `false` | Mischt die Reihenfolge der Mixin-Felder vor der Namensvergabe. |
| `exclusion` | `["net/spartanb312/Example1", "net/spartanb312/Example2.field"]` | Array von Zeichenketten | Präfixabgleich auf Besitzer oder `owner.field`; die Regel kann auf `**` enden. Eine leere Regel trifft auf alles zu. |
| `excludedNames` | `["INSTANCE", "Companion"]` | Array von Zeichenketten | Behält diese exakten Feldnamen unabhängig von ihrer Klasse. |
| `excludedAnnotations` | `["Lorg/spongepowered/asm/mixin/Shadow;", "Lorg/spongepowered/asm/mixin/Dynamic;"]` | Array von Zeichenketten | Behält Felder mit einem der JVM-Annotationsdeskriptoren, etwa `Lorg/spongepowered/asm/mixin/Shadow;`. |

<a id="other"></a>

## Reflection, Referenzen und Klassenmetadaten

<a id="reflection-support"></a>

### ReflectionSupport

`net.spartanb312.grunteon.obfuscator.process.transformers.other.ReflectionSupport.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/ReflectionSupport.kt)

Erkennt unterstützte Reflection-Literale, damit String-Obfuskatoren sie lesbar lassen und das Mapping eindeutige Namen aktualisieren kann. Vor Optimierung, Kontrollfluss, Verschlüsselung und Umbenennung ausführen. Extern gelieferte oder dynamisch gebildete Namen gesondert ausschließen.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `classLiterals` | `true` | `true`, `false` | Erkennt literale Klassennamen für `Class.forName` oder `loadClass`. |
| `memberLiterals` | `true` | `true`, `false` | Erkennt literale Member-Namen bei unterstützten Aufrufen wie `Class.getMethod`, `getField` und deren Declared-Varianten. |
| `methodHandleLiterals` | `true` | `true`, `false` | Erkennt Namen bei unterstützten `MethodHandles.Lookup`-Aufrufen wie `findVirtual` oder `findGetter`. |
| `unknownOwnerFallback` | `true` | `true`, `false` | Behält bei unbekannter Besitzerklasse ein Literal, wenn die Eingabe einen passenden Member enthält. Die Umbenennung braucht weiterhin ein eindeutiges Ergebnis. |

<a id="fake-synthetic-bridge"></a>

### FakeSyntheticBridge

`net.spartanb312.grunteon.obfuscator.process.transformers.other.FakeSyntheticBridge.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/FakeSyntheticBridge.kt)

Setzt Synthetic- und Bridge-Flags an geeigneten Methoden. Wenn vorhanden, nach MethodRenamer und vor ReferenceObfuscate ausführen. Manche Reflection-Frameworks ignorieren synthetische Methoden.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |

<a id="reference-obfuscate"></a>

### ReferenceObfuscate

`net.spartanb312.grunteon.obfuscator.process.transformers.other.ReferenceObfuscate.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/ReferenceObfuscate.kt)

Verbirgt geeignete Aufrufziele hinter `invokedynamic` und generierten Bootstrap-Methoden. Für Entwurfsmetadaten RuntimeMaterial davor platzieren.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `chance` | `"0.3"` | `0.0–1.0` · UI Δ `0.01` | Wahrscheinlichkeit je geeignetem Aufruf. |
| `metadataClass` | `"net/spartanb312/grunteon/internal/Metadata"` | Zeichenkette | Interner JVM-Name der generierten Laufzeitannotation für Zielmetadaten. Einen gültigen Namen mit Schrägstrichen verwenden. |
| `reobfBSM` | `true` | `true`, `false` | Obfuskiert erzeugte Bootstraps und Helfer erneut. Bei `nativePipeline.enabled` wird es ignoriert. |
| `massiveString` | `true` | `true`, `false` | Verwendet einen ungewöhnlich langen Helfernamen. Bei `nativePipeline.enabled` wird es ignoriert. |
| `generatedHelperNativeCandidate` | `false` | `true`, `false` | Markiert alle generierten Bootstraps als Native-Kandidaten und aktiviert eine Stichprobe für weitere Helfer. |
| `generatedHelperNativeCandidateRatio` | `"0.1"` | `0.0–1.0` · UI Δ `0.01` | Wahrscheinlichkeit je zusätzlichem Helfer bei aktiver Markierung. Bootstraps sind davon unabhängig. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | Array von Zeichenketten | Wird gespeichert, filtert derzeit jedoch keine Aufrufstellen. Klassen über `classFilter` ausschließen. |

<a id="decompiler-crasher"></a>

### DecompilerCrasher

`net.spartanb312.grunteon.obfuscator.process.transformers.other.DecompilerCrasher.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/DecompilerCrasher.kt)

Füllt fehlende generische Klassen-, Methoden- und Feldsignaturen mit sehr langen Zeichenketten. Tools oder Code, die solche Signaturen parsen, können scheitern.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `blankString` | `false` | `true`, `false` | True verwendet die lange Leerraumfolge, false die normale große Zeichenkette. |

<a id="shuffle-members"></a>

### ShuffleMembers

`net.spartanb312.grunteon.obfuscator.process.transformers.other.ShuffleMembers.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/ShuffleMembers.kt)

Ordnet Listen der Klassendatei neu. Das kann Verbraucher betreffen, die sich auf die beobachtete Reihenfolge verlassen.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `methods` | `true` | `true`, `false` | Mischt die Methodenliste. |
| `fields` | `true` | `true`, `false` | Mischt die Feldliste. |
| `annotations` | `true` | `true`, `false` | Mischt sichtbare und unsichtbare Annotationslisten an Klassen und Methoden. |
| `exceptions` | `true` | `true`, `false` | Mischt deklarierte Ausnahmen, wenn `methods` aktiv ist. Catch-Handler bleiben in ihrer Reihenfolge. |

<a id="watermark"></a>

### Watermark

`net.spartanb312.grunteon.obfuscator.process.transformers.other.Watermark.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/other/Watermark.kt)

Fügt ausgewählten Klassen Wasserzeichen-Member hinzu. Bei einem aktiven Marker dürfen Namens- und Nachrichtenlisten nicht leer sein.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `names` | `["Grunt", "Gruntpocalypse", "Grunteon"]` | Array von Zeichenketten | Namenskandidaten für erzeugte Member. Gültige unqualifizierte JVM-Membernamen verwenden. |
| `messages` | `["PROTECTED BY GRUNTEON", "PROTECTED BY EVERETT", "PROTECTED BY YuShengJun"]` | Array von Zeichenketten | Textkandidaten für die Wasserzeichen. |
| `fieldMark` | `true` | `true`, `false` | Fügt ein Wasserzeichenfeld hinzu. |
| `methodMark` | `true` | `true`, `false` | Fügt eine Wasserzeichenmethode hinzu. |

<a id="native"></a>

## Native-Obfuskation und Kompilierung

Die Native-Pipeline sucht nach den JVM-Durchläufen markierte Methoden, prüft sie, erzeugt C++/JNI und verpackt die kompilierte Bibliothek mit einem Loader. PrimitiveInt, SsaDirect oder FullJvm wählt sie automatisch; das sind keine Einstellwerte. Eine Klasse oder Methode per Inklusionsannotation oder NativeCandidate markieren. Ausschlussannotationen haben Vorrang. Dynamischer Bytecode kann NativePreProcessor benötigen.

Annotationslisten akzeptieren `com.acme.Native`, `com/acme/Native` oder `Lcom/acme/Native;` und normalisieren sie zu JVM-Deskriptoren. NativeCandidate verwendet `*` für Deskriptormuster; für Methodennamen gelten die [Methodenregeln](#filters). Nur `methodExclude` reicht nicht zum Aktivieren einer Regel.

Eine funktionierende C++-Toolchain und ein JDK mit JNI-Headern installieren. Für Cross-Kompilierung `compilerMode: "Zig"` wählen und bei Bedarf die Zielmenge explizit einschränken. Wenn der Editor Zielliste oder Zuordnungen nicht bearbeiten kann, JSON verwenden. Die Ausgabe braucht eine Bibliothek für Zielbetriebssystem und Architektur.

<a id="native-pipeline"></a>

### Einstellungen der Native-Pipeline

[Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/nativecode/NativePipelineConfig.kt)

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `enabled` | `false` | `true`, `false` | Aktiviert die C++-/JNI-Erzeugung nach den JVM-Durchläufen und vor der JAR-Ausgabe. Markierungen allein schalten sie nicht ein. |
| `includedAnnotationList` | `["Lnet/spartanb312/grunteon/annotation/native/NativeIncluded;"]` | Array von Zeichenketten | Markiert Methoden oder Klassen als Kandidaten. Das eingebaute `NativeIncluded` bleibt auch bei leerer Liste wirksam. |
| `excludedAnnotationList` | `["Lnet/spartanb312/grunteon/annotation/native/NativeExcluded;"]` | Array von Zeichenketten | Schließt markierte Klassen oder Methoden aus. Ausschluss hat Vorrang; `NativeExcluded` bleibt immer aktiv. |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `failOnValidationError` | `false` | `true`, `false` | Bricht ab, sobald ein markierter Kandidat die Validierung nicht besteht. Bei false werden abgelehnte Kandidaten übersprungen. |
| `failOnCompileError` | `false` | `true`, `false` | Bricht bei Compilerfehlern ab. Bei false folgt eine Warnung und die JVM-Methodenrümpfe bleiben erhalten. |
| `cleanNativeAnnotations` | `true` | `true`, `false` | Entfernt eingebaute Native-Marker bei erfolgreicher Übernahme. Eigene oder übersprungene Marker können erhalten bleiben. |
| `logSkips` | `true` | `true`, `false` | Protokolliert jeden abgelehnten Kandidaten samt Grund. |
| `backend` | `"Cpp"` | `"Cpp"`, `"Llvm"` | `Cpp` ist implementiert. `Llvm` lässt sich einlesen, wird aber von der Native-Validierung abgelehnt. |
| `loaderBaseInternalName` | `"net/spartanb312/grunteon/runtime/NativeLoader"` | Zeichenkette | Interner JVM-Klassenname mit `/` zwischen nicht leeren Segmenten. Bei Kollision wird ein Zahlensuffix angehängt. |
| `libraryBaseName` | `"grunteon_native"` | Zeichenkette | Einfacher Dateibasisname ohne Verzeichnis oder Plattformendung. Das Backend ergänzt Präfix und Endung. |
| `libraryResourceDirectory` | `"grunteon/native"` | Zeichenkette | Relativer Pfad in der JAR mit `/` als Trenner; keine leeren Segmente, `.` oder `..`. |
| `dllName` | `null` | Zeichenkette, `null` | Genauer Windows-Dateiname einschließlich gewünschter Endung. `null` oder leer leitet ihn aus `libraryBaseName` ab. |
| `workDir` | `"build/grunteon/native"` | Zeichenkette | Beschreibbares Verzeichnis für Quelltext, Objektdateien, Bibliotheken und Ersatz-JNI-Header. |
| `splitSourceFiles` | `true` | `true`, `false` | Teilt C++-Quellen auf, wenn die Anzahl akzeptierter Methoden `maxMethodsPerSourceFile` überschreitet. |
| `maxMethodsPerSourceFile` | `16` | UI `1–4096` · Δ `1` | Schwelle und Zielgröße je Datei, bei der Gruppierung mindestens 1. Eine Klasse bleibt zusammen und kann das Ziel überschreiten. |
| `parallelCompileJobs` | `0` | UI `0–128` · Δ `1` | Parallele Compilerjobs für geteilte Quellen. ≤0 wählt nach CPU und Speicher. Die Dateianzahl begrenzt den Wert zusätzlich. |
| `optimizationLevel` | `"O1"` | `"O0"`, `"O1"`, `"O2"`, `"O3"`, `"Os"`, `"Oz"` | `O0` minimiert die Optimierung, `O1`–`O3` steigern sie, `Os`/`Oz` bevorzugen kleine Dateien. MSVC nutzt `/Od`, `/O1` oder `/O2`. |
| `stripDebugInfo` | `false` | `true`, `false` | Lässt die Toolchain Debug-Informationen weglassen oder entfernen und filtert widersprechende Flags. |
| `enablePrimitiveIntrinsics` | `true` | `true`, `false` | Übersetzt unterstützte primitive JDK-Aufrufe in FullJvm und SsaDirect direkt nach C++ und spart den JNI-Übergang. |
| `compilerMode` | `"Auto"` | `"Auto"`, `"GnuLike"`, `"Msvc"`, `"Zig"` | `Auto` sucht nacheinander `clang++`, `g++`, `clang-cl`, `cl`. `GnuLike` und `Msvc` wählen den jeweiligen Befehlsstil; `Zig` nutzt `zig c++` für Cross-Kompilierung. |
| `targetPlatforms` | `[]` | [NativeTargetPreset](#native-targets)[] | Nur im Modus `Zig`. `[]` baut alle sechs Vorgaben, andere Modi nur für den Host. Ziele nicht doppelt angeben. |
| `jniIncludeRoot` | `null` | Zeichenkette, `null` | Verzeichnis mit `jni.h`. Wenn es nicht nutzbar ist, werden das laufende JDK, `JAVA_HOME` und lokale JDKs geprüft. |
| `jniHeaderPolicy` | `"AutoFallback"` | `"AutoFallback"`, `"RequireConfiguredTargetHeaders"` | `AutoFallback` kann auf unterstützten Pfaden einen Plattform-Header erzeugen. `RequireConfiguredTargetHeaders` verlangt für jedes Cross-Ziel ein explizites Verzeichnis mit `jni_md.h`. |
| `targetJniIncludeDirs` | `{}` | `{ "linux-x86_64": "/path/to/include" }` | Objekt mit Ziel-IDs und Verzeichnissen für das jeweilige `jni_md.h`; siehe [Ziele](#native-targets). |
| `compilerExecutable` | `null` | Zeichenkette, `null` | Pfad oder Befehl in `PATH`. `null` oder leer nutzt die Erkennung. Bei Zig nur das Programm selbst angeben. |
| `compilerArgs` | `[]` | Array von Zeichenketten | Zusätzliche Toolchain-Argumente für alle Ziele, ein Argument pro Array-Eintrag. |
| `targetCompilerArgs` | `{}` | `{ "linux-x86_64": ["-DFLAG=1"] }` | Zusätzliche Argumente je Plattform-ID, ergänzend zu `compilerArgs`. |

<a id="native-targets"></a>

### Zig-Ziele und Ressourcen-IDs

Bibliotheken liegen unter `<libraryResourceDirectory>/<resource ID>/<library file>`. Beim Laden wählt der generierte JVM-Loader die Ressource für OS und Architektur. Zieltripel gehen an Zig; in JSON-Zuordnungen stehen Ressourcen-IDs.

| NativeTargetPreset | Ressourcen-ID | Zig-Ziel |
| --- | --- | --- |
| `WindowsX86_64` | `windows-x86_64` | `x86_64-windows-gnu` |
| `WindowsAarch64` | `windows-aarch64` | `aarch64-windows-gnu` |
| `LinuxX86_64` | `linux-x86_64` | `x86_64-linux-gnu` |
| `LinuxAarch64` | `linux-aarch64` | `aarch64-linux-gnu` |
| `MacosX86_64` | `macos-x86_64` | `x86_64-macos` |
| `MacosAarch64` | `macos-aarch64` | `aarch64-macos` |

<a id="native-pre-processor"></a>

### NativePreProcessor

`net.spartanb312.grunteon.obfuscator.process.transformers.nativecode.NativePreProcessor.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/nativecode/NativePreProcessor.kt)

Verlagert dynamische JVM-Operationen in statische Helfer derselben Klasse. Die JVM löst sie weiterhin auf; die Helfer bleiben von Native ausgeschlossen. Nach Durchläufen mit dynamischen Instruktionen und vor NativeCandidate platzieren.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `helperPrefix` | `"__grt$indy$"` | Zeichenkette | Namenspräfix der `invokedynamic`-Brücken. |
| `constantDynamicHelperPrefix` | `"__grt$condy$"` | Zeichenkette | Namenspräfix der `ConstantDynamic`-Brücken. |
| `methodHandleHelperPrefix` | `"__grt$mh$"` | Zeichenkette | Namenspräfix der signaturpolymorphen `MethodHandle`-Brücken. |
| `bridgeMethodHandleInvokes` | `true` | `true`, `false` | Leitet `MethodHandle.invoke` und `invokeExact` über statische Helfer um. |
| `processGeneratedMethods` | `true` | `true`, `false` | Durchsucht auch erzeugte JVM-Methoden nach dynamischen Instruktionen. |

<a id="native-candidate"></a>

### NativeCandidate

`net.spartanb312.grunteon.obfuscator.process.transformers.nativecode.NativeCandidate.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/nativecode/NativeCandidate.kt)

Markiert Methoden nach der ersten passenden aktiven Regel. Eine Regel braucht ein Methoden- oder Deskriptormuster oder eine Pflichtannotation. Aktuelle und ursprüngliche Klassennamen und Deskriptoren werden geprüft; der Methodenname ist der aktuelle.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `rules` | `[]` | Array von Objekten · [Rule](#native-candidate-rule) | Geordnete [Regelobjekte](#native-candidate-rule). `[]` markiert nichts automatisch. |
| `annotation` | `"Lnet/spartanb312/grunteon/annotation/native/NativeIncluded;"` | Zeichenkette | Hinzuzufügender Marker. Leer deaktiviert die Markierung. Eigene Marker auch in `nativePipeline.includedAnnotationList` eintragen. |
| `logMarkedMethods` | `true` | `true`, `false` | Listet passende Methoden in der Zusammenfassung. Die Anzahl wird auch bei false protokolliert. |
| `logLimit` | `256` | UI `0–100000` · Δ `1` | Maximale Anzahl gelisteter Methoden. Bei aktivierten Details zeigt ≤0 alle an. |

<a id="native-candidate-rule"></a>

#### NativeCandidate · rules[]

[Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/nativecode/NativeCandidate.kt)

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `name` | `"user"` | Zeichenkette | Name in der Zusammenfassung ohne Einfluss auf die Auswahl. |
| `methodInclude` | `[]` | Array von Zeichenketten | [Methodenregeln](#filters) für die Auswahl. Leer bedeutet keine Namensbeschränkung. |
| `methodExclude` | `[]` | Array von Zeichenketten | [Methodenregeln](#filters) zum Ausschließen. Der Ausschluss gilt für diese Regel. |
| `descriptorInclude` | `[]` | Array von Zeichenketten | JVM-Deskriptormuster; `*` passt auf jede Teilzeichenkette, etwa `(*)I`. Leer erlaubt alle Deskriptoren. |
| `descriptorExclude` | `[]` | Array von Zeichenketten | Schließt passende JVM-Deskriptoren aus. Gleiche Platzhaltersyntax wie bei `descriptorInclude`. |
| `requiredAnnotationList` | `[]` | Array von Zeichenketten | Klasse oder Methode braucht mindestens eine der Annotationen. Leer setzt keine Bedingung. |
| `excludedAnnotationList` | `["Lnet/spartanb312/grunteon/annotation/native/NativeExcluded;"]` | Array von Zeichenketten | Jede der Annotationen an Klasse oder Methode schließt sie in dieser Regel aus. |
| `includeGenerated` | `true` | `true`, `false` | Erlaubt von Grunteon erzeugte Methoden. |
| `includeConstructors` | `false` | `true`, `false` | Erlaubt das Markieren von `<init>`. Die Native-Validierung lehnt Konstruktorrümpfe weiterhin ab. |
| `includeClassInitializers` | `false` | `true`, `false` | Erlaubt `<clinit>` als Kandidaten, der einen Native-Proxy benötigt. |
| `includeInterfaceMethods` | `false` | `true`, `false` | Erlaubt konkrete Methoden in Interfaces. Abstrakte Methoden bleiben ausgeschlossen. |

<a id="native-example"></a>

### Native-Beispiel

Für einen kleinen Test die folgende Klasse als `ManualDemo.java` speichern und in einem Testverzeichnis `input.jar` erstellen. Die anschließende Konfiguration wählt nur `ManualDemo.plus(I)I`. Für die eigene JAR Klasse, Methodenname und Deskriptor ersetzen.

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

Als `native.json` speichern. Die Fehlerflags lassen den Test abbrechen, statt abgelehnten Code als JVM-Bytecode beizubehalten.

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

Im Testverzeichnis mit der Grunteon-JAR ausführen. Das Protokoll soll eine Native-Methode melden und die Ausgabe `manual-smoke-ok` lauten.

```sh
java --enable-native-access=ALL-UNNAMED -cp Grunteon-3.0.0-all.jar net.spartanb312.grunteon.obfuscator.MainKt --config native.json
java --enable-native-access=ALL-UNNAMED -jar output-native.jar
```

<a id="plugins"></a>

## Mitgelieferte Erweiterungen im Quellcode

Erweiterungs-JARs im Repository-Stamm bauen und die benötigten Dateien in `plugins/` im Arbeitsverzeichnis kopieren. Die Desktop-App vor dem Öffnen solcher Konfigurationen neu starten. Die CLI lädt Plugins vor dem JSON. Passende Plugin-Builds verwenden; die universelle JAR enthält diese Transformer nicht.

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

`net.spartanb312.grunt.yapyap.transformers.encrypt.number.NumberSPECKEncrypt.Config` · [Quellcode](../grunt-yapyap/src/main/kotlin/net/spartanb312/grunt/yapyap/transformers/encrypt/number/NumberSPECKEncrypt.kt)

Yapyap-Erweiterung. Kodiert numerische Bitmuster mit SPECK und fügt Helfer für die Wiederherstellung zur Laufzeit ein.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `integer` | `true` | `true`, `false` | Nutzt SPECK32/64 für geeignete `int`-Konstanten. |
| `long` | `true` | `true`, `false` | Nutzt SPECK64/128 für geeignete `long`-Konstanten. |
| `float` | `true` | `true`, `false` | Nutzt SPECK32/64 auf den rohen `float`-Bits. |
| `double` | `true` | `true`, `false` | Nutzt SPECK64/128 auf den rohen `double`-Bits. |
| `chance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | Basiswahrscheinlichkeit je geeignetem Zahlenliteral vor dynamischer Skalierung. |
| `maxInstructions` | `16384` | 32-Bit-Ganzzahl | Überspringt Methoden ab dieser Anzahl von Instruktionsknoten einschließlich Pseudoinstruktionen. Positiven Grenzwert wählen; ≤0 überspringt alle. |
| `dynamicStrength` | `true` | `true`, `false` | Multipliziert die Wahrscheinlichkeit mit `(maxInstructions - currentSize) / maxInstructions`, begrenzt auf 0–1. Größere Methoden werden seltener verändert. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | Array von Zeichenketten | Überspringt passende Methoden; siehe [Methodenregeln](#filters). |

<a id="number-attribute-based-encrypt"></a>

### NumberAttributeBasedEncrypt

`net.spartanb312.grunt.yapyap.transformers.encrypt.number.NumberAttributeBasedEncrypt.Config` · [Quellcode](../grunt-yapyap/src/main/kotlin/net/spartanb312/grunt/yapyap/transformers/encrypt/number/NumberAttributeBasedEncrypt.kt)

Yapyap-Erweiterung. Sammelt Zahlenkonstanten in Klassenpools, die durch CP-ABE (attributbasierte Verschlüsselung mit Richtlinie im Chiffrat) geschützt werden.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `integer` | `true` | `true`, `false` | Verarbeitet geeignete `int`-Konstanten. |
| `long` | `true` | `true`, `false` | Verarbeitet geeignete `long`-Konstanten. |
| `float` | `true` | `true`, `false` | Verarbeitet geeignete `float`-Konstanten. |
| `double` | `true` | `true`, `false` | Verarbeitet geeignete `double`-Konstanten. |
| `chance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | Wahrscheinlichkeit, eine geeignete Zahlenkonstante in den Klassenpool aufzunehmen. |
| `minPoolSize` | `4` | 32-Bit-Ganzzahl | Mindestanzahl ausgewählter Konstanten für einen Pool je Klasse. Positiv und höchstens `maxPoolSize` wählen. |
| `maxPoolSize` | `1024` | 32-Bit-Ganzzahl | Maximale Einträge je Klassenpool; ≤0 sammelt keine. |
| `maxInstructions` | `16384` | 32-Bit-Ganzzahl | Überspringt Methoden ab dieser Anzahl von Instruktionsknoten einschließlich Pseudoinstruktionen. Positiven Grenzwert wählen; ≤0 überspringt alle. |
| `rBits` | `256` | 32-Bit-Ganzzahl | Positive Bitlänge der Untergruppenordnung für jPBC Typ A. Ohne gezielte Pairing-Abstimmung beim Standard bleiben. |
| `qBits` | `1536` | 32-Bit-Ganzzahl | Positive Bitlänge des Grundkörpers für jPBC Typ A. Größer als `rBits` wählen. |
| `useNative` | `true` | `true`, `false` | Versucht die native PBC-Implementierung von jPBC und legt optionale PBC-/JNA-Abhängigkeiten bei; false nutzt Java. |
| `appId` | `"grunt-yapyap"` | Zeichenkette | Anwendungskennung im CP-ABE-Attribut `app:<appId>`. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | Array von Zeichenketten | Überspringt passende Methoden; siehe [Methodenregeln](#filters). |

<a id="string-attribute-based-encrypt"></a>

### StringAttributeBasedEncrypt

`net.spartanb312.grunt.yapyap.transformers.encrypt.string.StringAttributeBasedEncrypt.Config` · [Quellcode](../grunt-yapyap/src/main/kotlin/net/spartanb312/grunt/yapyap/transformers/encrypt/string/StringAttributeBasedEncrypt.kt)

Yapyap-Erweiterung. Sammelt geeignete nicht leere Stringkonstanten in CP-ABE-Chiffratpools je Klasse.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Wählt Klassen für diesen Schritt über den [Klassenfilter](#filters) aus. |
| `chance` | `"1.0"` | `0.0–1.0` · UI Δ `0.01` | Wahrscheinlichkeit, eine geeignete Stringkonstante in den Klassenpool aufzunehmen. |
| `minPoolSize` | `2` | 32-Bit-Ganzzahl | Mindestanzahl ausgewählter Konstanten für einen Pool je Klasse. Positiv und höchstens `maxPoolSize` wählen. |
| `maxPoolSize` | `512` | 32-Bit-Ganzzahl | Maximale Einträge je Klassenpool; ≤0 sammelt keine. |
| `maxInstructions` | `16384` | 32-Bit-Ganzzahl | Überspringt Methoden ab dieser Anzahl von Instruktionsknoten einschließlich Pseudoinstruktionen. Positiven Grenzwert wählen; ≤0 überspringt alle. |
| `rBits` | `256` | 32-Bit-Ganzzahl | Positive Bitlänge der Untergruppenordnung für jPBC Typ A. Ohne gezielte Pairing-Abstimmung beim Standard bleiben. |
| `qBits` | `1536` | 32-Bit-Ganzzahl | Positive Bitlänge des Grundkörpers für jPBC Typ A. Größer als `rBits` wählen. |
| `useNative` | `true` | `true`, `false` | Versucht die native PBC-Implementierung von jPBC und legt optionale PBC-/JNA-Abhängigkeiten bei; false nutzt Java. |
| `appId` | `"grunt-yapyap"` | Zeichenkette | Anwendungskennung im CP-ABE-Attribut `app:<appId>`. |
| `exclusion` | `["net/dummy/**", "net/dummy/Class", "net/dummy/Class.method", "net/dummy/Class.method()V"]` | Array von Zeichenketten | Überspringt passende Methoden; siehe [Methodenregeln](#filters). |

<a id="glsl-obfuscator"></a>

### GlslObfuscator

`net.spartanb312.grunt.glsl.transformers.GlslObfuscator.Config` · [Quellcode](../grunt-glsl/src/main/kotlin/net/spartanb312/grunt/glsl/transformers/GlslObfuscator.kt)

GLSL-Erweiterung für ausgewählte UTF-8-Shader-Ressourcen. Include-Dateien müssen den Ressourcenfilter ebenfalls erfüllen. Das Expansionsverhältnis bei schreibgeschützter Anzeige in JSON ändern.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `pathInclude` | `["**.glsl", "**.vert", "**.frag", "**.vsh", "**.fsh", "**.geom", "**.tesc", "**.tese", "**.comp", "**.csh"]` | Array von Zeichenketten | Regeln für JAR-Ressourcen: exakter Pfad, `**` für alle, `**.frag` für Suffix, `shaders/**` für Präfix. Leer wählt keine. |
| `pathExclude` | `["META-INF/**"]` | Array von Zeichenketten | Passende Pfade werden auch bei Auswahl ausgeschlossen. Syntax wie `pathInclude`. |
| `includeRoots` | `["", "shaders", "assets/minecraft/shaders"]` | Array von Zeichenketten | Geordnete Ressourcenwurzeln zum Auflösen von Includes in spitzen Klammern. `""` bezeichnet die Archivwurzel. |
| `preserveNames` | `["main", "gl_*"]` | Array von Zeichenketten | Zu bewahrende Namen, exakt oder mit einem `*` am Rand für Präfix/Suffix. `*` allein passt auf alle Namen. |
| `renameLocals` | `true` | `true`, `false` | Benennt geeignete lokale Variablen und ihre Verwendungen um. |
| `renameParameters` | `true` | `true`, `false` | Benennt geeignete Funktionsparameter und ihre Verwendungen um. |
| `renamePrivateFunctions` | `true` | `true`, `false` | Benennt geeignete private Shader-Funktionen um. Geschützte und extern sichtbare Namen bleiben erhalten. |
| `inlineEnabled` | `true` | `true`, `false` | Erlaubt das Einbetten geeigneter privater Blattfunktionen an ihren Aufrufstellen. |
| `inlineMaxStatements` | `8` | 32-Bit-Ganzzahl | Maximale Anweisungen in einem Inline-Kandidaten einschließlich abschließendem Return. ≤0 lässt keinen zu. |
| `inlineMaxCallSitesPerFunction` | `16` | 32-Bit-Ganzzahl | Lehnt eine Funktion ab, wenn ihre ersetzbaren Aufrufstellen den Wert überschreiten. ≤0 deaktiviert Ersetzungen. |
| `inlineMaxExpansionRatio` | `1.5` | Zahl | Maximales Verhältnis von Ersatz- zu Originalzeichen über die Patches einer Funktion. Positive JSON-Zahl verwenden; 1 erlaubt dort kein Nettowachstum. |
| `removeFullyInlinedPrivateFunctions` | `true` | `true`, `false` | Entfernt eine private Funktion, wenn alle erkannten Aufrufe eingebettet werden können. |
| `failOnMissingIncludes` | `false` | `true`, `false` | Bricht bei nicht aufgelösten Includes ab. False meldet Warnungen und fährt fort. |

<a id="postprocess"></a>

## Nachbearbeitung

<a id="post-process"></a>

### PostProcess

`net.spartanb312.grunteon.obfuscator.process.transformers.PostProcess.Config` · [Quellcode](../grunt-main/src/main/kotlin/net/spartanb312/grunteon/obfuscator/process/transformers/PostProcess.kt)

Aktualisiert unterstützte JAR-Metadaten nach dem Umbenennen und entfernt interne Marker und Dummy-Instruktionen. Als letzten JVM-Durchlauf eintragen.

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `classFilter` | `{}` | [Klassenfilter](#filters) | Begrenzt nur die Annotationsbereinigung. Ressourcen und Dummy-Instruktionen sind von diesem Filter unabhängig. |
| `manifest` | `true` | `true`, `false` | Aktualisiert konfigurierte Einstiegspunkte in `META-INF/MANIFEST.MF`. |
| `pluginMain` | `true` | `true`, `false` | Aktualisiert `main:` in Bukkit-`plugin.yml`. |
| `bungeeMain` | `true` | `true`, `false` | Aktualisiert `main:` in `bungee.yml`. |
| `fabricMain` | `true` | `true`, `false` | Aktualisiert unterstützte Einstiegspunkte in `fabric.mod.json`. |
| `velocityMain` | `true` | `true`, `false` | Aktualisiert `main` in `velocity-plugin.json`. |
| `manifestReplace` | `["Main-Class:", "Launch-Entry:"]` | Array von Zeichenketten | Wörtliche Manifest-Zeilenpräfixe mit Doppelpunkt. Nur bei aktivem `manifest` verwendet. |

<a id="desktop"></a>

## Desktop-Einstellungen

**Settings** speichert Programmeinstellungen in `app_config.json` und den letzten Konfigurationspfad in `app_state.json`. Beide sind vom Projekt-JSON aus **Save Config** getrennt. Einstellungen werden kurz nach Änderungen und beim Beenden gespeichert.

Windows: `%APPDATA%/Grunteon` (ersatzweise `~/AppData/Roaming/Grunteon`). macOS: `~/Library/Application Support/Grunteon`. Linux: `$XDG_CONFIG_HOME/Grunteon` (ersatzweise `~/.config/Grunteon`).

<a id="app-config"></a>

### AppConfig

[Quellcode](../grunt-ui/src/main/kotlin/net/spartanb312/grunteon/ui/Models.kt)

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `startupAction` | `"LoadLastConfig"` | `"LoadLastConfig"`, `"NewConfig"` | `LoadLastConfig` öffnet die letzte Konfiguration und fällt bei Fehlern auf eine neue zurück; `NewConfig` startet leer. |
| `language` | `"English"` | `"Arabic"`, `"ChineseCN"`, `"ChineseTW"`, `"English"`, `"French"`, `"German"`, `"Japanese"`, `"Korean"`, `"Polish"`, `"Portuguese"`, `"Russian"`, `"Spanish"` | Sprache der Oberfläche. Fehlende Übersetzungen fallen auf Englisch zurück. Die Sprachen dieses Handbuchs sind unabhängig davon. |
| `uiScale` | `"1"` | UI `0.5–4.0` · Δ `0.1` | Skaliert das Layout. Bei manueller Bearbeitung positive Werte im UI-Bereich wählen. |
| `fontScale` | `"1"` | UI `0.5–4.0` · Δ `0.1` | Skaliert den Text. Bei manueller Bearbeitung positive Werte im UI-Bereich wählen. |
| `themeMode` | `"Auto"` | `"Auto"`, `"Dark"`, `"Light"` | `Auto` folgt dem System; `Dark` und `Light` überschreiben es. |
| `uiLogLevel` | `"Info"` | `"Info"`, `"Debug"` | Mindeststufe im Laufprotokoll. `Debug` zeigt auch Diagnosemeldungen, die `Info` ausblendet. |

<a id="app-state"></a>

### AppState

[Quellcode](../grunt-ui/src/main/kotlin/net/spartanb312/grunteon/ui/Models.kt)

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `configPath` | `null` | Pfad, `null` | Von der UI gespeicherter Pfad der letzten geöffneten oder gespeicherten Projektkonfiguration. `null` bedeutet: kein letztes Projekt. |

<a id="backend"></a>

## Optionales HTTP-Backend

Das Repository enthält auch einen separaten Spring-Boot-Dienst mit Redis-Jobwarteschlange. Eine erreichbare Redis-Instanz starten und den Dienst mit JDK 25 bauen und ausführen. Nur vertrauenswürdige Job-Konfigurationen verwenden; jeder Job läuft in einem Java-Worker.

```sh
./gradlew :grunt-backend:bootJar
```

```powershell
.\gradlew.bat :grunt-backend:bootJar
```

```sh
java --enable-native-access=ALL-UNNAMED -jar grunt-backend/build/libs/grunt-backend.jar
```

Unter `http://localhost:8080/` befindet sich das Job-Formular. Die API akzeptiert Multipart-`POST /api/jobs` mit `config`, `input` und optional `libs`. Status über `GET /api/jobs/{jobId}`, Download über `GET /api/jobs/{jobId}/result`. Der Worker setzt serverseitige Ein- und Ausgabepfade ein und packt vorhandene Ausgabe-, Mapping-, Protokoll- und normalisierte Konfigurationsdateien zusammen.

Die Vorgaben stammen aus der Dienstkonfiguration. Sie werden in der Spring-Konfiguration getrennt vom Projekt-JSON gesetzt.

[Quellcode](../grunt-backend/src/main/resources/application.yml) · [Quellcode](../grunt-backend/src/main/kotlin/net/spartanb312/grunteon/backend/BackendApplication.kt)

| Einstellung | Standard | Werte | Wirkung |
| --- | --- | --- | --- |
| `server.port` | `8080` | `1–65535` | HTTP-Listen-Port. |
| `server.servlet.multipart.max-file-size` | `512MB` | Datengröße, etwa `512MB` | Maximale Größe einer Multipart-Datei. |
| `server.servlet.multipart.max-request-size` | `2048MB` | Datengröße, etwa `512MB` | Maximale Gesamtgröße der Multipart-Anfrage. |
| `spring.data.redis.host` | `localhost` | Zeichenkette | Hostname oder IP-Adresse von Redis. |
| `spring.data.redis.port` | `6379` | `1–65535` | Port der Redis-Verbindung. |
| `grunteon.backend.work-dir` | `work/backend-jobs` | Pfad | Beschreibbares Verzeichnis für Jobs und Ergebnisse. |
| `grunteon.backend.queue-key` | `grunteon:jobs:queue` | Zeichenkette | Redis-Schlüssel für wartende Jobs; je getrennter Warteschlange einen eigenen Schlüssel verwenden. |
| `grunteon.backend.job-key-prefix` | `grunteon:jobs:` | Zeichenkette | Präfix vor der Job-ID für Metadatenschlüssel in Redis. |
| `grunteon.backend.worker-concurrency` | `2` | 32-Bit-Ganzzahl | Anzahl der Worker-Slots; Werte unter 1 gelten als 1. |
| `grunteon.backend.java-executable` | `""` | Zeichenkette | Pfad oder Befehl für Java. Leer verwendet die Java-Installation des Servers. |
| `grunteon.backend.worker-java-options` | `["-Xmx4G"]` | Liste von Zeichenketten | JVM-Argumente des Workers, eines pro Listeneintrag. |
| `grunteon.backend.worker-timeout-seconds` | `0` | 64-Bit-Ganzzahl | Zeitlimit des Workers in Sekunden; ≤0 bedeutet ohne Limit. |

<a id="troubleshooting"></a>

## Fehlerbehebung

- **JAR startet nicht:** Mit der unveränderten Eingabe vergleichen. Abhängigkeiten und Einstiegspunkt prüfen, API- oder reflektierte Klassen ausschließen und den zuletzt hinzugefügten Schritt deaktivieren. Archiv- und Namensverfälschung bei der Diagnose ausgeschaltet lassen.
- **Ein Durchlauf ändert nichts:** Eintrag, genauen `type`, Filter, Annotationsausschlüsse, Grenzen und Wahrscheinlichkeit prüfen. Vor der Ausweitung mit einer Klasse und einem Durchlauf testen.
- **Native-Bibliothek fehlt oder lässt sich nicht laden:** Scan- und Compilerprotokolle, C++-Toolchain und JNI-Headerpfade prüfen. Die Ausgabe muss die Ressourcen-ID der Laufzeitplattform enthalten. Wenn ein JVM-Rückfall nicht akzeptabel ist, Native-Fehlerflags einschalten.
- **Unbekannter Konfigurationstyp:** Vollqualifizierten Typnamen prüfen und sicherstellen, dass benötigte Plugin-JARs vor dem Öffnen erkannt wurden.

<a id="source-reference"></a>

## Quellcode-Referenz

Die Links über den Tabellen führen zur Implementierung. Standardwerte und Bereiche folgen dem aktuellen Konfigurationsschema; die Beschreibungen berücksichtigen auch die Entwurfsnotizen. Bei Abweichungen gilt das Verhalten dieses Branches.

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

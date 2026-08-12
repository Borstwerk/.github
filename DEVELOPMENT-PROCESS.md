# BorstWerk – Entwicklungsprozess

## Zweck

Dieser Prozess gilt als gemeinsame Leitlinie für BorstWerk-Projekte. Er soll sicherstellen, dass auch bei KI-gestützter Entwicklung nachvollziehbar bleibt, warum eine Änderung existiert, welche Anforderung dahintersteht und wodurch ihre korrekte Umsetzung belegt wird.

Der Prozess soll bewusst klein bleiben. BorstWerk braucht keine Prozessbürokratie, sondern eine dauerhafte Verbindung zwischen Anforderung, Entscheidung, Code und Nachweis.

## Grundprinzip

Relevante Änderungen durchlaufen fünf Gates:

```text
Anforderung
    ↓
Planung
    ↓
Umsetzung
    ↓
Review und Nachweis
    ↓
Freigabe
```

Eine größere Änderung beginnt nicht unmittelbar mit Code.

## Gate 1 – Anforderung

Vor der Umsetzung wird beschrieben:

- welches Problem besteht,
- warum eine Änderung notwendig ist,
- welches Verhalten danach gelten soll,
- welche Grenzen eingehalten werden müssen,
- woran die Umsetzung später als erfolgreich gilt.

Für Anforderungen wird eine kurze stabile ID verwendet.

Schema:

```text
<Projekt>-<Version>-<Bereich>-<Nummer>
```

Beispiele:

```text
ER-020-INS-01
ER-020-LOG-01
GD-010-DB-01
```

Die ID dient ausschließlich der Rückverfolgbarkeit und soll nicht zu einem komplizierten Nummernsystem ausgebaut werden.

### Mindestinhalt einer Anforderung

```markdown
## ER-020-INS-01 – Bestehende Installation aktualisieren

### Problem / Grund

Warum existiert diese Anforderung?

### Anforderung

Welches Verhalten wird gefordert?

### Akzeptanzkriterien

Welche konkret überprüfbaren Bedingungen müssen erfüllt sein?

### Nachweis

Welche automatisierten oder manuellen Prüfungen belegen die Erfüllung?
```

Der Abschnitt „Nachweis“ darf zu Beginn noch offen sein und wird spätestens beim Review vervollständigt.

## Wann eine eigene Anforderung nötig ist

Eine eigene Requirement-ID ist sinnvoll bei:

- neuen Funktionen,
- fachlichem Verhalten,
- Änderungen an Datenverarbeitung,
- Sicherheitsverhalten,
- Installer- oder Upgradeverhalten,
- Änderungen an Dateiformaten oder Standards,
- größeren Fehlerkorrekturen,
- Architekturänderungen,
- Änderungen mit eigenen Regressionstests.

Keine eigene Requirement-ID ist normalerweise nötig bei Rechtschreibkorrekturen, Screenshot-Austausch, kleinen README-Korrekturen oder rein kosmetischen Änderungen ohne Verhaltensänderung.

Faustregel:

> Wenn eine Änderung einen eigenen fachlichen oder technischen Regressionstest verdient, sollte geprüft werden, ob sie auch eine eigene Anforderung verdient.

## Gate 2 – Planung

Nach Festlegung der Anforderung wird zunächst ein Umsetzungsplan erstellt. Der Programmer oder KI-Agent implementiert in dieser Phase noch nichts.

Der Plan muss enthalten:

- betroffene Requirement-ID,
- relevante bestehende Architektur,
- voraussichtlich betroffene Dateien und Komponenten,
- geplante technische Lösung,
- bestehende Entscheidungen, die beachtet werden müssen,
- mögliche Risiken,
- geplante Tests,
- notwendige manuelle Prüfungen,
- mögliche Auswirkungen auf Dokumentation und Installer.

### Standardauftrag für die Planungsphase

> Lies zuerst die zugehörige Anforderung, die relevante Architektur- und Testdokumentation sowie den bestehenden Code.
>
> Erstelle anschließend einen konkreten Umsetzungsplan.
>
> Nenne betroffene Komponenten, Risiken, bestehende Architekturentscheidungen und geplante Nachweise.
>
> Implementiere noch nichts.
>
> Bestehende Architekturentscheidungen dürfen nicht stillschweigend ersetzt werden.

Erst nach Prüfung und Freigabe des Plans beginnt die Umsetzung.

## Gate 3 – Umsetzung

Die Umsetzung folgt dem freigegebenen Plan.

Dabei gelten insbesondere:

- Root-Cause-Fixes statt Symptombehandlung,
- KISS vor Architekturspielerei,
- keine unnötigen neuen Abhängigkeiten,
- bestehender stabiler Code wird nicht ohne konkreten Grund umgebaut,
- öffentliche Schnittstellen und persistierte Daten werden nicht beiläufig verändert,
- Sicherheits- und Validierungsregeln werden nicht aufgeweicht, nur damit ein Test grün wird,
- manuelle Benutzereingaben werden nicht ohne ausdrückliche Anforderung überschrieben,
- bei Fehlerkorrekturen wird möglichst ein Regressionstest ergänzt.

### Traceability

Relevante Commits oder Pull Requests sollen die Requirement-ID enthalten.

Beispiele:

```text
ER-020-INS-01 Installer-Upgrade absichern
ER-020-BUY-02 Käufer-USt-ID aus sicherem Kontext erkennen
```

Damit bleibt später nachvollziehbar:

```text
Anforderung
→ Änderung
→ Code
→ Tests
```

## Branch- und Pull-Request-Regel

Größere Verhaltensänderungen werden bevorzugt nicht direkt auf `main` entwickelt.

Ablauf:

```text
Requirement
→ Feature-Branch
→ Planung
→ Umsetzung
→ Tests
→ Review
→ Pull Request
→ Merge nach main
```

Direkte kleine Änderungen auf `main` bleiben für unkomplizierte Dokumentations- oder Darstellungsänderungen zulässig.

## Gate 4 – Review und Nachweis

Nach der Umsetzung reicht die Aussage „Tests sind grün“ nicht aus.

Für jedes Akzeptanzkriterium muss angegeben werden, wodurch es nachgewiesen wird.

Beispiel:

```markdown
### Nachweis

- Genau eine Installation nach Upgrade
  → manueller Windows-Test W-INS-01

- Einstellungen bleiben erhalten
  → automatisierter Test SettingsRemainAfterUpgrade
  → Windows-Abnahme W-INS-02

- Downgrade wird verhindert
  → Installer-Konfiguration
  → Windows-Abnahme W-INS-03
```

Das Review umfasst:

- Vergleich mit der ursprünglichen Anforderung,
- Prüfung des tatsächlichen Diffs,
- Prüfung auf unnötige Architekturänderungen,
- Prüfung auf neue Abhängigkeiten,
- Prüfung der Tests,
- Prüfung der Fehler- und Randfälle,
- Prüfung, ob Dokumentation angepasst werden muss.

Bei sicherheitskritischen, standardrelevanten oder datenverändernden Funktionen reicht ein Review des vom Programmer gelieferten Abschlussberichts nicht aus. Der tatsächliche Code beziehungsweise Diff wird geprüft.

## Gate 5 – Freigabe

Eine Anforderung gilt erst als erfüllt, wenn:

- alle Akzeptanzkriterien erfüllt sind,
- die vorgesehenen automatisierten Tests grün sind,
- notwendige manuelle Tests bestanden wurden,
- die Dokumentation dem tatsächlichen Verhalten entspricht.

Die Meldung „fertig“ durch einen Programmer oder KI-Agenten ist allein kein Freigabenachweis.

## Release-Freigabe

Ein Release ist mehr als die Summe grüner Unit-Tests. Je nach Projekt gehören dazu beispielsweise:

- erfüllte Anforderungen,
- vollständige CI,
- externe Validatoren,
- manuelle Abnahme,
- Installer- und Upgradeprüfung,
- Release-Artefakte,
- Checksummen,
- Dokumentation,
- Release Notes.

Der konkrete Releaseprozess wird im jeweiligen Projekt dokumentiert.

## Architekturentscheidungen

Nicht offensichtliche oder langfristig wichtige Entscheidungen müssen ihren Grund im Repository behalten. Dafür kann pro Projekt `docs/DECISIONS.md` verwendet werden.

Eine Entscheidung gehört dort hinein, wenn ein späterer Entwickler berechtigterweise fragen könnte:

> Warum wurde das nicht einfacher beziehungsweise anders gelöst?

Beispiele:

- warum eine automatische Erkennung bewusst konservativ bleibt,
- warum ein bestimmtes Datenformat erhalten bleibt,
- warum eine externe Abhängigkeit nicht in die Laufzeit aufgenommen wird,
- warum ein UpgradeCode stabil bleiben muss,
- warum eine Datei oder ein Datenpfad trotz Rebranding nicht umbenannt wird.

Nicht jede Implementierungsentscheidung benötigt einen eigenen Eintrag.

### Aufbau

```markdown
## DEC-001 – Titel

**Status:** gültig

### Kontext

Welches Problem oder welche Wahl bestand?

### Entscheidung

Was wurde entschieden?

### Grund

Warum wurde diese Variante gewählt?

### Konsequenzen

Welche Folgen hat die Entscheidung für spätere Änderungen?
```

Bestehende Architekturbegründungen müssen nicht rückwirkend aus anderen Dokumenten in `DECISIONS.md` kopiert werden. Die Datei dient vor allem dazu, neue wichtige Entscheidungen dauerhaft festzuhalten.

## Rollen der Dokumente

| Dokument | Zweck |
|---|---|
| `BACKLOG.md` | mögliche oder noch offene Arbeit |
| `REQUIREMENTS-x.y.z.md` | verbindliche Anforderungen einer konkreten Version |
| `DECISIONS.md` | Gründe für wichtige nicht offensichtliche Entscheidungen |
| `ARCHITECTURE.md` | aktueller technischer Aufbau |
| `TESTING.md` | Prüfstrategie und Nachweise |
| `DEVELOPMENT.md` | technische Mitarbeit am Projekt |
| `DEVELOPMENT-PROCESS.md` | produktübergreifender BorstWerk-Prozess |

Der Backlog ist keine Anforderungsspezifikation. Eine Idee wird erst dann verbindlich, wenn sie für eine konkrete Version in die Requirements übernommen wurde.

## Einsatz generativer KI

Generative KI darf für Planung, Implementierung, Review, Tests und Dokumentation eingesetzt werden. Sie ersetzt jedoch nicht die Verantwortung für die veröffentlichte Software.

Für KI-Agenten gelten deshalb insbesondere:

- vorhandene Dokumentation zuerst lesen,
- relevante Anforderungen identifizieren,
- nicht ohne Plan größere Änderungen beginnen,
- bestehende Entscheidungen nicht stillschweigend ersetzen,
- keine grünen Tests durch Aufweichen bestehender Prüfungen erzwingen,
- nach Umsetzung jedes Akzeptanzkriterium einem Nachweis zuordnen,
- Unsicherheiten ausdrücklich benennen statt Annahmen als Tatsachen zu behandeln.

Der Zweck dieses Prozesses ist gerade, dass eine neue KI-Session nicht auf das Gedächtnis einer früheren Session angewiesen ist.

## Leitgedanke

BorstWerk soll nicht möglichst viel Prozess besitzen. Der Prozess soll lediglich verhindern, dass nach mehreren Entwicklungszyklen nur noch bekannt ist:

> Der Code läuft.

Stattdessen soll auch später noch nachvollziehbar sein:

> Warum läuft er genau so?

# BorstWerk – Agent Skills

## Zweck

BorstWerk verwendet kleine, wiederverwendbare Agent-Skills als Arbeitsdisziplin für KI-gestützte Entwicklung.

Die Skills **ersetzen den BorstWerk-Entwicklungsprozess nicht**. Die fünf Gates aus `DEVELOPMENT-PROCESS.md` bleiben verbindlich und haben Vorrang:

```text
Anforderung
→ Planung
→ Umsetzung
→ Review und Nachweis
→ Freigabe
```

Ein Skill darf insbesondere niemals Gate 2 umgehen und eigenmächtig mit einer größeren Implementierung beginnen.

## Kanonische Skills

Die kanonischen BorstWerk-Fassungen liegen unter `.agents/skills/`:

- `borstwerk-tdd` – testgetriebene Umsetzung in kleinen fachlichen Schnitten
- `borstwerk-diagnose` – reproduzierbare Fehlerdiagnose vor dem Fix
- `borstwerk-code-review` – getrennte Prüfung gegen Anforderung und Repository-Standards
- `borstwerk-domain-modeling` – Begriffe, Fachobjekte und Grenzen gegen Anforderungen und Code schärfen

## Verhältnis zu den Gates

| Skill | Typischer Einsatz |
|---|---|
| `borstwerk-domain-modeling` | Gate 1/2, wenn Begriffe, Fachobjekte oder Grenzen unklar sind |
| `borstwerk-tdd` | Gate 3 nach freigegebenem Plan |
| `borstwerk-diagnose` | Gate 2/3 bei Fehlerkorrekturen und schwer reproduzierbaren Problemen |
| `borstwerk-code-review` | Gate 4 gegen festen Ausgangspunkt und freigegebene Anforderung |

## Verteilung in Produktrepos

`Borstwerk/.github` ist die kanonische Quelle. Coding-Agenten arbeiten jedoch im jeweiligen Produktrepository und lesen Organisationsdateien nicht automatisch als Repo-Instruktionen.

Darum werden die vier Skills zusätzlich als repo-lokale Kopien unter

```text
.agents/skills/<skill>/SKILL.md
```

in jedes aktiv entwickelte BorstWerk-Produkt übernommen.

Zusätzlich erhält jedes Produktrepo ein kurzes `AGENTS.md`, das auf seine lokalen Requirements, Architektur-, Entscheidungs- und Testdokumente sowie auf die Skills verweist.

Bei Änderungen an einem kanonischen Skill müssen die Produktkopien bewusst nachgezogen werden. Es gibt absichtlich keinen automatischen Cross-Repository-Schreibzugriff.

## Leitplanken

- Repository-Dokumentation bleibt System of Record.
- `REQUIREMENTS-*` beschreibt das verbindliche Verhalten.
- `DECISIONS.md` hält wichtige Gründe fest.
- `ARCHITECTURE.md` beschreibt den aktuellen Aufbau.
- `TESTING.md` beschreibt Prüfstrategie und Nachweise.
- Skills dürfen keine zweite Spec-, Ticket- oder ADR-Welt eröffnen.
- Keine Implementierung nur deshalb, weil ein Skill sie vorschlägt.
- Grüne Tests sind ein Signal, kein Freigabenachweis.
- Brechproben beziehungsweise Mutationstests sind sinnvoll, wenn sie beweisen, dass ein Test tatsächlich die geforderte Eigenschaft schützt.

## Herkunft

Die Arbeitsweisen sind unter anderem von Matt Pococks öffentlichem Repository `mattpocock/skills` inspiriert, insbesondere von dessen TDD-, Debugging-, Code-Review- und Domain-Modeling-Skills. Die BorstWerk-Fassungen wurden für den eigenen Fünf-Gate-Prozess neu formuliert und sind keine unveränderten Kopien.

Lizenzhinweise stehen in `THIRD-PARTY-NOTICES.md`.

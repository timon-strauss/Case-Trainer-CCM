# Case Trainer CCM

Der Case Trainer des Case Club Mannheim (CCM): Lerne, wie Case Interviews in der Beratung funktionieren, und übe mit 65 Cases. Claude ist dein Interviewer und gibt dir danach konkretes Feedback.

## Die zwei Skills

| Skill | Wofür | Beispiele |
|---|---|---|
| `lernen` | Casen verstehen: Ablauf, Lösungsweg, Frameworks, Market Sizing, Formeln | „Was ist ein Case?“, „Wie baue ich einen Gewinnbaum auf?“ |
| `ueben` | Case Interview mit Claude als Interviewer, danach Bewertung | „Gib mir einen Case“, „Lass uns casen“ |

Einfach im Chat losschreiben, der passende Skill wird automatisch genutzt.

## Installation

Das Plugin liegt auf GitHub: [timon-strauss/Case-Trainer-CCM](https://github.com/timon-strauss/Case-Trainer-CCM)

**Claude Code:** Diesen Befehl im Terminal ausführen:

```bash
claude plugin install case-trainer --marketplace timon-strauss/Case-Trainer-CCM
```

Benötigt Claude Code ab Version 2.1.275 (Update mit `claude update`).

**Claude App (Web oder Desktop):** Unter **Plugins → Add → Add marketplace** `timon-strauss/Case-Trainer-CCM` eintragen und dann „Case Trainer CCM“ hinzufügen.

Danach einen neuen Chat starten.

## So läuft ein Case ab

1. **Auswahl:** Ohne Vorgabe bekommst du einen zufälligen Case.
2. **Interview:** Du stellst Fragen, strukturierst, rechnest und gibst am Ende eine Empfehlung ab. Claude bleibt dabei in der Rolle des Interviewers.
3. **Bewertung:** Du bekommst einen Gesamtwert von 0 bis 10 und Feedback in bis zu fünf Kategorien: Verstehen, Struktur, Analyse, Ideen und Empfehlung.
4. **Weiter:** Auf Wunsch siehst du die Musterlösung, vertiefst ein Übungsfeld oder startest den nächsten Case.

### Case selbst eingrenzen

Alles ist optional und frei kombinierbar:

| Merkmal | Auswahl |
|---|---|
| Schwierigkeit | 1 bis 3 |
| Rechenanteil | 1 bis 3 |
| Format | candidate-led (Standard) oder interviewer-led |
| Bereich | siehe unten |

**Bereiche:** Investition und M&A, Kosten und Effizienz, Market Sizing und Schätzung, Markteintritt, Neues Produkt, Organisation und Sonderfälle, Pricing, Profitabilität und Geschäftsmodell, Standort und Verlagerung, Wachstum

Beispiel: „Gib mir einen Pricing-Case, Schwierigkeit 2, interviewer-led.“

## Aufbau

```
Case-Trainer-CCM/
├── .claude-plugin/
│   ├── marketplace.json
│   └── plugin.json
├── CCM_Logo.svg
├── LICENSE
├── README.md
└── skills/
    ├── lernen/
    │   ├── SKILL.md
    │   └── references/grundlagen.md
    └── ueben/
        ├── SKILL.md
        ├── cases/                  → Index.md und 65 Cases
        └── references/
            ├── bewertung.md
            └── bilder/
```

## Kontakt

Entwickelt von Timon Strauß beim Case Club Mannheim. Bei Fragen ist er immer für einen Kaffee zu haben :)

Lizenz: siehe [LICENSE](LICENSE)

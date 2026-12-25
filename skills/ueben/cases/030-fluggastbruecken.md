---
id: 30
titel: Fluggastbrücken
bereich: Market Sizing und Schätzung
schwierigkeit: 3
rechnen: 3
quelle: BCG_NG, S. 83-85
---

# Fluggastbrücken

## Aufgabe

- Unser Klient erstellt weltweit Statistiken über Flughäfen und deren Betriebsbestandteile. Um eine erste Einschätzung für die Größenordnung bei Fluggastbrücken an Flughäfen zu entwickeln, sollen wir in Kooperation mit unserem Klienten ermitteln, wie viele Fluggastbrücken an Flughäfen weltweit existieren?
- Wie viele Fluggastbrücken gibt es weltweit?

## Infos auf Nachfrage

**Mögliche Fragen des Bewerbers**
1. Liegen Informationen über die Anzahl von Fluggastbrücken an irgendeinem Flughafen vor, sodass ich darauf aufbauend weitere Annahmen treffen kann?
2. Fokussieren wir uns auf moderne, technisch versierte Fluggastbrücken, die das Flugzeug mit dem Terminal verbinden oder fallen hierunter auch die Treppen, die auf der Startbahn das Einsteigen in ein Flugzeug ermöglichen?

**Informationen des Interviewers**
1. Es stehen keine Informationen zur Verfügung. Nehmen Sie an, Sie sitzen gerade im Flugzeug und haben keinen Zugang zu externen Informationen. Nach Ihrer Landung steht jedoch bereits der Termin mit Ihrem Klienten bevor. Sie müssen die Abschätzung also während des Fluges ohne jegliche Absprache mit Kollegen oder Internetzugang vornehmen.
2. Unter Fluggastbrücke ist eine Passagierbrücke gemeint, die über einen Rüssel das Terminal mit der Kabinentür des Flugzeuges verbindet. Keine Treppe.

## Daten

*Es stehen keine Daten zur Verfügung. Der Bewerber soll alle Werte selbst herleiten. Zur Orientierung bei groben Fehlschätzungen dienen die Annahmen in der Lösung.*

## Lösung

**Case Ziel**
- Berechnung der weltweiten Anzahl der an Flughäfen befindlichen Fluggastbrücken.

**Herangehensweise / Struktur**
```
Anz. Fluggastbrücken (weltweit)
= Industrieländer + Schwellenländer + Entwicklungsländer
  je Ländergruppe:
  ├── Anz. Internationale Flughäfen  →  Anz. Fluggastbrücken
  └── Anz. Nationale Flughäfen       →  Anz. Fluggastbrücken
```

**Annahmen und Herleitungen zur Segmentierung**

1. Industrieländer:

- In Deutschland gibt es sechs internat. Flughäfen: FRA, HAM, MUC, DUS, CGN, BER.
- Anz. Flughäfen in GER = Anz. Bundesländer x ø Anz. Flughäfen / Bundesland = 16 x 2 = 32 → Somit verbleiben 32 – 6 = 26 nationale Flughäfen.
- FRA wickelt bei Vollauslastung und über drei Terminals ca. 100 Flugbewegungen / Stunde ab (Landungen und Abflüge).
- Wenn über eine Fluggastbrücke eine Landung und ein Abflug pro Stunde abgewickelt werden kann, so sind 50 Fluggastbrücken pro Internationaler Flughafen für 3 Terminals notwendig.
- Zudem kommt ein Zuschlag von 20 % hinzu, falls einige in Wartung sein sollten: 50 x 1,2 = 60 Fluggastbrücken pro internationaler Flughafen mit 3 Terminals → Das entspricht 20 Fluggastbrücken pro Terminal (für internationale Flughäfen)
- Annahme für nationale Flughäfen: 12 Fluggastbrücken (Anteil an internationale Flughäfen: 20 % → 60 x 20 % = 12)

2. Schwellenländer:

- Annahme: Drei internationale Flughäfen, gleiches Verkehrsaufkommen, ein Terminal.
- Annahme: Anz. Nationaler Flughäfen beträgt 25 % von der Anzahl in Industrieländern, sowie Anz. Fluggastbrücken beträgt 50 % von der Anzahl in Industrieländern.

3. Entwicklungsländer (es werden keine nationalen Flughäfen berücksichtigt):

- Annahme: Ein internationaler Flughafen, gleiches Verkehrsaufkommen, ein Terminal.

**Berechnung** (200 Länder weltweit)

| | Industrieländer | Schwellenländer | Entwicklungsländer |
|---|---|---|---|
| Anteil | 10 % = 20 Länder | 30 % = 60 Länder | 60 % = 120 Länder |
| Repräsentant | Deutschland | Spanien | Äthiopien |
| Internationale Flughäfen / Land | 6 x 60 = 360 Fluggastbrücken | 3 x 20 = 60 Fluggastbrücken | 1 x 20 = 20 Fluggastbrücken |
| Nationale Flughäfen / Land | 26 x 12 = 312 Fluggastbrücken | 6 x 6 = 36 Fluggastbrücken | N/A |
| Anz. Fluggastbrücken / Land | 360 + 312 = 672 | 60 + 36 = 96 | 20 |
| Anz. weltweit | 672 x 20 Länder = 13.440 | 96 x 60 Länder = 5.760 | 20 x 120 Länder = 2.400 |

- Anz. Fluggastbrücken = 13.440 + 5.760 + 2.400 = **21.600 Fluggastbrücken** *(Korrigiert. Quelle: 21.120; dort 32 – 6 = 24 statt 26 nationale Flughäfen)*

## Empfehlung

- Eine erste Analyse hat ergeben, dass an Flughäfen weltweit ca. 21.600 Fluggastbrücken existieren.
- Bei einer Weltbevölkerung von ca. 7,5 Mrd. kommt eine Flugbrücke auf ca. 347.000 Menschen. Wenn man berücksichtigt, dass der Großteil der Weltbevölkerung in ihrem Leben noch nie geflogen ist, erscheint das Ergebnis durchaus plausibel.

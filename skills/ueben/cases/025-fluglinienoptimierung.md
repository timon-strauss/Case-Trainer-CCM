---
id: 25
titel: Fluglinienoptimierung
bereich: Wachstum
schwierigkeit: 1
rechnen: 2
quelle: BCG_NG, S. 71-72
---

# Fluglinienoptimierung

## Aufgabe

- Eine Airline operiert von Chicago nach dem Hub and Spoke Prinzip. Es wird diskutiert, ob ein Flugzeug, welches bis dato von Chicago nach Peru geflogen ist, nun von Chicago nach Washington fliegen soll.
- Der Klient hat uns nun gebeten zu überprüfen, ob eine Umstellung von „Chicago → Peru“ zu „Chicago → Washington“ wirtschaftlich sinnvoller ist.

## Infos auf Nachfrage

**Mögliche Fragen des Bewerbers**
1. Was ist das Hub and Spoke Prinzip?
2. Was bedeutet wirtschaftlich sinnvoll? Betrachten wir hierbei den Umsatz oder Gewinn?
3. Wie lange besteht bereits die Strecke?
4. Wie viele Sitze hat das Flugzeug?
5. Wie oft fliegt das Flugzeug von Chicago nach Peru und wie oft von Chicago nach Washington am Tag?
6. Wie hoch ist die Auslastung für die Strecke Chicago → Peru und für die Strecke Chicago → Washington?
7. Wie teuer ist ein Return Ticket für beide Strecken?

**Informationen des Interviewers**
1. Die Hubs stellen die Zentralknoten dar, von denen aus die Routen in alle Richtungen zu den Endknoten laufen.
2. Wir betrachten nur den Umsatz.
3. Seit 3 Jahren, jedoch ist diese Information nicht von Relevanz für die weitere Betrachtung.
4. Siehe Daten: Plätze / Flugzeug
5. Siehe Daten: Anz. Flüge
6. Siehe Daten: Auslastung
7. Siehe Daten: Preis / Round Trip

## Daten

- 180 Plätze / Flugzeug
- Preis / Round Trip unabhängig von der Strecke: $450

| | Chicago → Peru | Chicago → Washington |
|---|---|---|
| Round Trips / Tag (je Flugzeug) | 2 | 3 |
| Flugzeuge auf der Strecke | 1 | 4 (bis dato) |
| Auslastung | 90 % | 80 % bei 4 Flugzeugen, 60 % bei 5 Flugzeugen |

## Lösung

**Case Ziel**
- Überprüfung einer möglichen Umstellung der Strecke von „Chicago → Peru“ zu „Chicago → Washington“ aus einer wirtschaftlichen Perspektive

**Herangehensweise / Struktur**
```
Umsatzvergleich zweier Flugstrecken
Chicago → Peru: 1 Flugzeug
      vs.
Chicago → Washington: 4 Flugzeuge vs. 5 Flugzeuge  =  Mehrumsatz durch einen zusätzlichen Flieger
```

**Umsatzvergleich**

Chicago → Peru (1 Flugzeug):
- Umsatz / Tag = Anz. Passagiere x Auslastung = Anz. tatsächliche Passagiere x Anz. Round Trips x Preis / Round Trip = 180 x 90 % = 162 x 2 x $450 = $145.800 / Tag

Chicago → Washington, 4 Flugzeuge:
- Umsatz / Tag = 180 x 4 x 80 % = 576 x 3 x $450 = $777.600 / Tag

Chicago → Washington, 5 Flugzeuge:
- Umsatz / Tag = Anz. Passagiere x Anz. Flugzeuge x Auslastung = Anz. Tatsächliche Passagiere x Anz. Round Trips x Preis / Round Trip = 180 x 5 x 60 % = 540 x 3 x $450 = $729.000 / Tag
- $729.000 / Tag < $777.600 / Tag

## Empfehlung

- Mit vier Flugzeugen wird ein höherer Umsatz als mit fünf Flugzeugen auf der Strecke Chicago → Washington erzielt. Allein darauf basierend ist die diskutierte Umstellung nicht sinnvoll. (Beachte: Eine Umsatzbetrachtung wäre gar nicht erforderlich, da der Preis für alle Flüge identisch ist. Somit wäre eine Betrachtung der Auslastung und Kapazität ausreichend. Hiermit könntest du nochmal extra punkten.)

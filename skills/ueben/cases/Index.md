# Case-Index

Übersicht aller Cases mit ihren Merkmalen. Jeder Case liegt als eigene Datei in diesem Ordner.

## Merkmale

| Merkmal | Werte |
|---|---|
| ID | fortlaufende Nummer |
| Titel | kurz und neutral |
| Bereich | genau einer der zehn Bereiche unten |
| Schwierigkeit | 1 = klarer Lösungsweg, 2 = mehrere Teilschritte, 3 = verknüpft oder unklar |
| Rechnen | 1 = kaum, 2 = mittel, 3 = Schwerpunkt |
| Quelle | `BCG_TP`, `BCG_NG` oder `Darden`, mit Seiten |
| Datei | `ID-titel.md`, ID dreistellig |

**Bereiche**
- Profitabilität und Geschäftsmodell
- Markteintritt
- Wachstum
- Investition und M&A
- Pricing
- Neues Produkt
- Kosten und Effizienz
- Standort und Verlagerung
- Market Sizing und Schätzung
- Organisation und Sonderfälle

## Aufbau der Case-Dateien

Jede Case-Datei beginnt mit diesem Frontmatter:

```yaml
---
id: 1
titel: Bayrische Brauerei
bereich: Kosten und Effizienz
schwierigkeit: 2
rechnen: 3
quelle: BCG_NG, S. 13-15
---
```

Danach folgen diese Abschnitte in fester Reihenfolge. Der Inhalt folgt eng der Quelle. Cases aus `Darden` sind ins Deutsche übersetzt. Fehler der Quelle sind korrigiert und mit *(Korrigiert. …)* gekennzeichnet, Vereinfachungen mit *(Anmerkung: …)*.

| Abschnitt | Inhalt | Wann zeigen |
|---|---|---|
| `## Aufgabe` | Ausgangslage und Fragestellung | sofort |
| `## Infos auf Nachfrage` | Rückfragen und ihre Antworten | nur wenn gefragt |
| `## Daten` | Zahlen und Grafiken, Grafiken als Tabelle, teils zusätzlich als Bild aus `references/bilder/` | bei der Analyse |
| `## Zwischenfragen` | Zusatzfragen des Interviewers, nur falls vorhanden | im Verlauf |
| `## Lösung` | Struktur, Rechenweg und Ergebnis | nie vorab |
| `## Empfehlung` | Empfehlung oder Interpretation | nie vorab |

## Cases

| ID | Titel | Bereich | Schwierigkeit | Rechnen | Quelle | Datei |
|---|---|---|---|---|---|---|
| 1 | Bayrische Brauerei | Kosten und Effizienz | 2 | 3 | BCG_NG, S. 13-15 | 001-bayrische-brauerei.md |
| 2 | Autovermietung | Pricing | 1 | 2 | BCG_NG, S. 1-2 | 002-autovermietung.md |
| 3 | Innovationsreifen | Pricing | 2 | 2 | BCG_NG, S. 3-4 | 003-innovationsreifen.md |
| 4 | Allzweckreifen | Markteintritt | 2 | 3 | BCG_NG, S. 5-7 | 004-allzweckreifen.md |
| 5 | Futtermittel für Milchkühe | Markteintritt | 3 | 3 | BCG_NG, S. 8-10 | 005-futtermittel-fuer-milchkuehe.md |
| 6 | Kölner Schokoladenfabrik | Kosten und Effizienz | 2 | 2 | BCG_NG, S. 11-12 | 006-koelner-schokoladenfabrik.md |
| 7 | Standortwahl von Versicherungsfilialen | Standort und Verlagerung | 2 | 3 | BCG_NG, S. 16-18 | 007-standortwahl-von-versicherungsfilialen.md |
| 8 | Taxiunternehmen in Hamburg | Profitabilität und Geschäftsmodell | 3 | 3 | BCG_NG, S. 19-21 | 008-taxiunternehmen-in-hamburg.md |
| 9 | Online Kreditportal | Profitabilität und Geschäftsmodell | 2 | 2 | BCG_NG, S. 22-23 | 009-online-kreditportal.md |
| 10 | Knieimplantate Hersteller | Markteintritt | 2 | 3 | BCG_NG, S. 24-26 | 010-knieimplantate-hersteller.md |
| 11 | Europäischer Auspuffhersteller | Standort und Verlagerung | 1 | 2 | BCG_NG, S. 27-28 | 011-europaeischer-auspuffhersteller.md |
| 12 | Logistikunternehmen in Simbabwe | Investition und M&A | 2 | 2 | BCG_NG, S. 29-30 | 012-logistikunternehmen-in-simbabwe.md |
| 13 | Leuchtmittelmarkt in 2019 | Market Sizing und Schätzung | 2 | 2 | BCG_NG, S. 31-34 | 013-leuchtmittelmarkt-in-2019.md |
| 14 | Kaffeeproduzent in Deutschland | Neues Produkt | 3 | 3 | BCG_NG, S. 35-38 | 014-kaffeeproduzent-in-deutschland.md |
| 15 | Frachtfluggesellschaft | Pricing | 3 | 2 | BCG_NG, S. 39-40 | 015-frachtfluggesellschaft.md |
| 16 | LKW Transporter für Minenarbeiter | Markteintritt | 3 | 3 | BCG_NG, S. 41-44 | 016-lkw-transporter-fuer-minenarbeiter.md |
| 17 | Elektroroller Sharing Dienst | Profitabilität und Geschäftsmodell | 2 | 3 | BCG_NG, S. 45-47 | 017-elektroroller-sharing-dienst.md |
| 18 | Whisky Produzent | Wachstum | 3 | 2 | BCG_NG, S. 48-51 | 018-whisky-produzent.md |
| 19 | Weingut in Südfrankreich | Profitabilität und Geschäftsmodell | 2 | 2 | BCG_NG, S. 52-54 | 019-weingut-in-suedfrankreich.md |
| 20 | Geldscheinproduzent aus Irland | Markteintritt | 2 | 2 | BCG_NG, S. 55-57 | 020-geldscheinproduzent-aus-irland.md |
| 21 | DriveNow | Profitabilität und Geschäftsmodell | 3 | 3 | BCG_NG, S. 58-61 | 021-drivenow.md |
| 22 | Central Park Zoo | Investition und M&A | 2 | 2 | BCG_NG, S. 62-64 | 022-central-park-zoo.md |
| 23 | Tour de France in Aachen | Investition und M&A | 3 | 3 | BCG_NG, S. 65-67 | 023-tour-de-france-in-aachen.md |
| 24 | Innovationsschaum | Neues Produkt | 2 | 2 | BCG_NG, S. 68-70 | 024-innovationsschaum.md |
| 25 | Fluglinienoptimierung | Wachstum | 1 | 2 | BCG_NG, S. 71-72 | 025-fluglinienoptimierung.md |
| 26 | London Green Park | Profitabilität und Geschäftsmodell | 2 | 2 | BCG_NG, S. 73-75 | 026-london-green-park.md |
| 27 | Fähre an der Ostsee | Wachstum | 2 | 3 | BCG_NG, S. 76-78 | 027-faehre-an-der-ostsee.md |
| 28 | After Sale Services für LKW | Market Sizing und Schätzung | 2 | 1 | BCG_NG, S. 79-80 | 028-after-sale-services-fuer-lkw.md |
| 29 | Produktionsverlagerung nach China | Standort und Verlagerung | 1 | 1 | BCG_NG, S. 81-82 | 029-produktionsverlagerung-nach-china.md |
| 30 | Fluggastbrücken | Market Sizing und Schätzung | 3 | 3 | BCG_NG, S. 83-85 | 030-fluggastbruecken.md |
| 31 | Honorar für Rechtsberatung | Kosten und Effizienz | 2 | 2 | BCG_NG, S. 86-87 | 031-honorar-fuer-rechtsberatung.md |
| 32 | Fleischwarenhersteller | Wachstum | 3 | 2 | BCG_NG, S. 88-90 | 032-fleischwarenhersteller.md |
| 33 | Produktionsverlagerung nach Brasilien | Standort und Verlagerung | 2 | 2 | BCG_NG, S. 91-93 | 033-produktionsverlagerung-nach-brasilien.md |
| 34 | Fraud Detection System | Organisation und Sonderfälle | 2 | 3 | BCG_NG, S. 94-96 | 034-fraud-detection-system.md |
| 35 | Sprengstoffhersteller | Profitabilität und Geschäftsmodell | 3 | 2 | BCG_NG, S. 97-99 | 035-sprengstoffhersteller.md |
| 36 | Stadtwerke München | Wachstum | 3 | 2 | BCG_NG, S. 100-102 | 036-stadtwerke-muenchen.md |
| 37 | Opern Bau in Dubai | Investition und M&A | 2 | 2 | BCG_NG, S. 103-105 | 037-opern-bau-in-dubai.md |
| 38 | Mobile Gaming Industry | Profitabilität und Geschäftsmodell | 3 | 3 | BCG_NG, S. 106-108 | 038-mobile-gaming-industry.md |
| 39 | Landesgesellschaft Luxemburg | Market Sizing und Schätzung | 2 | 2 | BCG_NG, S. 109-111 | 039-landesgesellschaft-luxemburg.md |
| 40 | Einführung eines CRM Tool | Organisation und Sonderfälle | 1 | 1 | BCG_NG, S. 112-114 | 040-einfuehrung-eines-crm-tool.md |
| 41 | Herzstillstand Stabilisator in der Airline Industrie | Pricing | 3 | 3 | BCG_TP, S. 1 | 041-herzstillstand-stabilisator-in-der-airline-industrie.md |
| 42 | Taxi will nicht zum JFK fahren | Organisation und Sonderfälle | 2 | 2 | BCG_TP, S. 2 | 042-taxi-will-nicht-zum-jfk-fahren.md |
| 43 | Profitabilitätseinsturz bei Metro | Profitabilität und Geschäftsmodell | 2 | 2 | BCG_TP, S. 3-4 | 043-profitabilitaetseinsturz-bei-metro.md |
| 44 | Pharma will Profit erhöhen | Kosten und Effizienz | 2 | 2 | BCG_TP, S. 5 | 044-pharma-will-profit-erhoehen.md |
| 45 | Toiletten-Sensor einer Medizintechnik Firma | Neues Produkt | 2 | 2 | BCG_TP, S. 6 | 045-toiletten-sensor-einer-medizintechnik-firma.md |
| 46 | Gelddruckerei nach Deutschland | Markteintritt | 2 | 3 | BCG_TP, S. 7 | 046-gelddruckerei-nach-deutschland.md |
| 47 | Facility Management will Brandschutz anbieten | Neues Produkt | 2 | 2 | BCG_TP, S. 8 | 047-facility-management-will-brandschutz-anbieten.md |
| 48 | Dachziegelhersteller geht online | Neues Produkt | 3 | 3 | BCG_TP, S. 9 | 048-dachziegelhersteller-geht-online.md |
| 49 | Smarte Schiffsmotoren | Neues Produkt | 3 | 3 | BCG_TP, S. 10 | 049-smarte-schiffsmotoren.md |
| 50 | Frauen in Saudi-Arabien dürfen Auto fahren | Market Sizing und Schätzung | 3 | 2 | BCG_TP, S. 11 | 050-frauen-in-saudi-arabien-duerfen-auto-fahren.md |
| 51 | Stadionauslastung für Leichtathletik | Wachstum | 2 | 1 | BCG_TP, S. 12 | 051-stadionauslastung-fuer-leichtathletik.md |
| 52 | Fluglinie wird von Start-up angesprochen | Investition und M&A | 3 | 3 | BCG_TP, S. 13 | 052-fluglinie-wird-von-start-up-angesprochen.md |
| 53 | Ausgleich der Mitarbeiterfluktuation | Organisation und Sonderfälle | 2 | 2 | BCG_TP, S. 14 | 053-ausgleich-der-mitarbeiterfluktuation.md |
| 54 | Sticky Surfactants | Profitabilität und Geschäftsmodell | 1 | 1 | Darden, S. 33-40 | 054-sticky-surfactants.md |
| 55 | NFL in Mexiko | Investition und M&A | 2 | 2 | Darden, S. 42-51 | 055-nfl-in-mexiko.md |
| 56 | Ein goldenes Ticket | Profitabilität und Geschäftsmodell | 1 | 1 | Darden, S. 53-63 | 056-ein-goldenes-ticket.md |
| 57 | MOOC Madness | Wachstum | 3 | 2 | Darden, S. 65-73 | 057-mooc-madness.md |
| 58 | Sourcing the Sauce | Standort und Verlagerung | 3 | 3 | Darden, S. 75-81 | 058-sourcing-the-sauce.md |
| 59 | Formula for Success | Markteintritt | 2 | 3 | Darden, S. 83-91 | 059-formula-for-success.md |
| 60 | Seven Flags | Pricing | 1 | 2 | Darden, S. 93-101 | 060-seven-flags.md |
| 61 | Maxicure | Standort und Verlagerung | 2 | 3 | Darden, S. 103-110 | 061-maxicure.md |
| 62 | Shisha in Saudi-Arabien | Markteintritt | 2 | 2 | Darden, S. 112-120 | 062-shisha-in-saudi-arabien.md |
| 63 | Digging for Gold | Investition und M&A | 2 | 2 | Darden, S. 122-128 | 063-digging-for-gold.md |
| 64 | Canyon Capital Partners | Profitabilität und Geschäftsmodell | 3 | 3 | Darden, S. 130-137 | 064-canyon-capital-partners.md |
| 65 | PharmaCo | Investition und M&A | 2 | 2 | Darden, S. 139-145 | 065-pharmaco.md |

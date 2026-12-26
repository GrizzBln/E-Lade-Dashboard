# Ladelog

Ladelog ist ein persönliches Logbuch für das Laden eines Elektroautos. Die Seite hält jede Ladung fest, vergleicht die Kosten mit einem Benziner und zeigt eine Ladekarte für Deutschland. Sie läuft als einzelne Datei über GitHub Pages und lässt sich auf dem iPhone als App auf den Homescreen legen.

**Aktuelle Version: 2.6.4 vom 26.12.2026**

## Versionsverlauf

### 2.6 · Wer zahlt?

| Version | Datum | Änderung |
|---|---|---|
| 2.6.4 | 26.12.2026 | Akku vorher und nachher sind wieder freiwillig. Ohne die Werte wird für die angrenzenden Strecken kein Verbrauch berechnet |
| 2.6.3 | 11.12.2026 | Strom statt Konfetti: Beim Speichern schlagen Blitze ein, kleine Blitze sprühen aus der Mitte, dazu Schockwelle und Leuchten am Rand. Alle Effekte laufen jetzt auf der Grafikkarte und ruckeln nicht mehr, auch bei Trophäen und Wrapped |
| 2.6.2 | 07.12.2026 | Akku vorher und nachher sind beim Erfassen einer neuen Ladung Pflicht. Ältere Ladungen lassen sich weiter ohne speichern. Hinweis bei möglichem Zahlendreher, wenn der Akku vor der Ladung voller ist als nach der Ladung davor |
| 2.6.1 | 07.12.2026 | Verbrauch pro Ladung korrigiert: Statt kWh der Ladung geteilt durch Kilometer seit der letzten Ladung zählt jetzt der Akku, der zwischen zwei Ladungen verbraucht wurde. Neue Felder „Akku vorher/nachher in %“, Angaben wie „von 54% auf 97%“ in alten Notizen werden erkannt. Gilt auch für Gesamtverbrauch, Winter-Malus und Hall of Fame |
| 2.6.0 | 02.12.2026 | Beim Erfassen einer Ladung wählst du, ob Flo oder Steffen bezahlt hat, oder trägst unter „Andere“ etwas eigenes ein, zum Beispiel eine Guthabenkarte. Unter dem Reaktor zeigt „Wer zahlt?“, wer wie viel bezahlt hat (gesamt, dieses Jahr, dieser Monat), mit Ausgleich bei halbe-halbe. Der Zahler steht auch im Ladeverlauf, in der CSV-Datei und als Reaktor-Einheit |

### 2.5 · Screenshot auslesen

| Version | Datum | Änderung |
|---|---|---|
| 2.5.0 | 27.11.2026 | Screenshot auslesen: Datum, kWh, Kosten, Ladeart, Anbieter, Ort und Ladedauer werden aus einem Screenshot der Lade-App ins Formular übernommen. Die Texterkennung läuft nur auf dem Gerät. Am PC und Mac auch per Einfügen oder Hineinziehen |

### 2.4 · Ladekarte mit amtlichen Daten

| Version | Datum | Änderung |
|---|---|---|
| 2.4.5 | 26.11.2026 | Benzinpreis kommt dreimal täglich über die GitHub Action „Benzinpreis aktualisieren“, ohne Konto. Tankerkönig-Ersatzquelle entfernt |
| 2.4.4 | 18.11.2026 | Diagramme „kWh pro Monat“ und „Winter-Malus“: Balkenhöhen stimmen jetzt mit den Werten überein |
| 2.4.3 | 16.11.2026 | Aktualisieren-Symbol erscheint erst beim Runterziehen, Hinweise bleiben oben. Ladekarte mit größeren Punkten und stabilen Popups. kWh mit drei Nachkommastellen. PS5-Einheit auf 75 Zoll in 4K HDR korrigiert |
| 2.4.2 | 15.11.2026 | Versionsnummer in der Fußzeile und Versionsverlauf in der Seite |
| 2.4.1 | 15.11.2026 | Neue Reaktor-Einheiten: Stunden PlayStation 5 und Kilometer mit der Berliner S-Bahn |
| 2.4.0 | 14.11.2026 | Ladekarte nutzt das amtliche Ladesäulenregister der Bundesnetzagentur, abgeglichen mit OpenStreetMap |

### 2.3 · Trophäen

| Version | Datum | Änderung |
|---|---|---|
| 2.3.2 | 13.11.2026 | Ladekarte: mehrere Quellen, tägliche Daten aus diesem Repo und Quellenanzeige |
| 2.3.1 | 13.11.2026 | Ladekarte: stabileres Laden und Anzeige des Datenstands |
| 2.3.0 | 13.11.2026 | 54 Trophäen mit Detailansicht und Fortschritt |

### 2.2 · Ladekarte und Automatik

| Version | Datum | Änderung |
|---|---|---|
| 2.2.1 | 13.11.2026 | Ladekarte: eigener Standort, AC/DC und Filter für passende Anschlüsse |
| 2.2.0 | 13.11.2026 | Ladekarte, automatischer Benzinpreis, Runterziehen zum Aktualisieren, Kilometer nach Kilometerstand, Duell-Balken nach Kosten |

### 2.1 · Auswertungen

| Version | Datum | Änderung |
|---|---|---|
| 2.1.1 | 12.11.2026 | Zielflagge im Duell entfernt |
| 2.1.0 | 12.11.2026 | Winter-Malus, Ladetyp, Hall of Fame, Wrapped, neue Reaktor-Einheiten, Vollbild-Layout |

### 2.0 · Reaktor

| Version | Datum | Änderung |
|---|---|---|
| 2.0.1 | 12.11.2026 | App-Icon für den Homescreen |
| 2.0.0 | 12.11.2026 | Neues Reaktor-Design, CO₂-Bilanz, Historie und GitHub-Sync aus Version 1 übernommen |

### 1.0 · Erste Version

| Version | Datum | Änderung |
|---|---|---|
| 1.0 | November 2026 | Ladungen erfassen, Kostenvergleich mit dem Benziner, Sicherung und Abgleich über ein privates Repository |

## So wird gezählt

| Stelle | Wird erhöht bei |
|---|---|
| Erste Zahl | neuem Design oder einem Bruch mit alten Daten |
| Zweite Zahl | größeren neuen Funktionen |
| Dritte Zahl | kleinen Ergänzungen und Korrekturen |

Im Kopf der Seite stehen die ersten zwei Stellen, in der Fußzeile die volle Nummer mit Datum. Ein Tipp auf die Nummer in der Fußzeile öffnet den Versionsverlauf auch in der Seite.

## Dateien in diesem Repo

| Datei oder Ordner | Zweck |
|---|---|
| `index.html` | Die komplette Seite |
| `apple-touch-icon.png`, `icon-192.png` | App-Icons für Homescreen und Browser-Tab |
| `.github/workflows/ladekarte.yml` | Automat, der jede Nacht die Daten für die Ladekarte baut |
| `.github/workflows/benzinpreis.yml` | Automat, der dreimal täglich den bundesweiten E10-Durchschnitt holt |
| `benzinpreis.json` | Vom Automaten erzeugter Benzinpreis, den die Seite einliest |
| `ladepunkte/` | Vom Automaten erzeugte Kartendaten. Die Dateien mit Unterstrich am Anfang sind Zwischenspeicher und bleiben liegen |
| `README.md` | Diese Übersicht |

Die eigenen Ladedaten liegen nicht in diesem Repo. Sie bleiben im Browser und, wenn der Abgleich eingerichtet ist, in einem separaten privaten Repository.

## Datenquellen

- Ladesäulenregister: Bundesnetzagentur.de, Lizenz CC BY 4.0
- Kartenbild und Ladestationen: © OpenStreetMap-Mitwirkende, Lizenz ODbL
- Preisangaben: Open Charge Map
- Benzinpreis: bundesweiter Durchschnitt von benzinpreis-aktuell.de, abgerufen über die GitHub Action
- Texterkennung für Screenshots: Tesseract.js (Apache-2.0), geladen über jsDelivr. Das Bild wird nur im Browser gelesen und nirgends hochgeladen

---

Copyright by GrizzBln

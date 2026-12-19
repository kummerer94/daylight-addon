# Dachprognose

Die App berechnet den erwarteten PV-Ertrag für heute, den Rest des Tages und morgen.
Sie läuft unabhängig von Daylight. Forecast.Solar kann parallel weiterlaufen.
Die App schaltet keine Geräte und ändert keine bestehenden Sensoren.

## Installation und Updates

1. Verwende Home Assistant OS mit Supervisor, einem vom Supervisor bereitgestellten
   MQTT-Broker (z. B. Mosquitto) und der MQTT-Integration mit aktivierter Erkennung
   unter dem Standardpräfix `homeassistant`.
2. Wenn Daylight bereits aus diesem Repository läuft, aktualisiere die Liste im App-Store.
   Andernfalls hinterlege im App-Store unter **Registries** für `ghcr.io` ein Konto mit
   Leserecht für das private Paket `roof-forecast` und ein klassisches GitHub-Token mit
   `read:packages`. Füge unter **Repositories** `https://github.com/kummerer94/daylight-addon` hinzu.
3. Installiere **Dachprognose**. Unter **Konfiguration** musst du vor dem ersten Start
   die Dachflächen und fünf Eingabesensoren eintragen. Prüfe auch die Verluste und das
   Intervall. Updates der beiden Apps erscheinen unabhängig voneinander im App-Store.
4. Starte die App. Nach spätestens zwei erfolgreichen Messzyklen sollte das MQTT-Gerät
   **Dachprognose** Werte anzeigen. Die Erkennung erfolgt beim Start und danach täglich.
   Beim Entfernen der App bleiben die MQTT-Erkennungseinträge erhalten.
5. Beobachte die Prognosen zunächst parallel zu deiner bisherigen Vorhersage. Nutze sie erst nach
   einem Vergleich mehrerer Wochen für Automatisierungen.

### Wechsel von einer lokalen Installation

Home Assistant führt die Repository-Version als separate App. Sichere die bisherigen
Optionen und übertrage sie in die neue App. Deaktiviere den automatischen Start der
lokalen App und stoppe sie, bevor du die neue App startest. Beide nutzen dieselben
MQTT-Themen und Sensor-IDs. Betreibe immer nur eine Instanz. Für einen Rückwechsel
stoppe zuerst die neue App und stelle den bisherigen Autostart wieder her.

## Eingaben und Datenschutz

- `first_azimuth` ist die Ausrichtung der ersten Fläche im Uhrzeigersinn ab Norden.
  Die App berechnet die gegenüberliegende Fläche des Satteldachs automatisch mit 180° Versatz.
  Bei 135° für Südost ergibt das 315° für Nordwest. Wenn du den ersten Winkel anhand eines
  Belegungsplans korrigierst, folgt der zweite. Der frühere Wert `second_azimuth` entfällt
  ab Version 0.1.1. Neigung und Leistung bleiben je Fläche getrennt einstellbar.
- `first_tilt` und `second_tilt` geben die Neigung zur Horizontalen in Grad an.
  `first_wp` und `second_wp` sind die Modulleistungen je Fläche in Watt peak.
  Die Zuordnung beider MPPT-Eingänge sollte stabil bleiben.
- `losses_percent` schätzt pauschale Systemverluste zusätzlich zur Temperaturkorrektur.
  `interval_minutes` stellt den lokalen Aktualisierungsabstand zwischen 5 und 10 Minuten ein.

Die Sensoren müssen im Recorder mit Statistik erfasst sein. Setze `energy` auf den
PV-Gesamtertragszähler in kWh. Netzbezug, Einspeisung und Batterieentladung sind ungeeignet.
`mppt1_w` und `mppt2_w` liefern die Leistungen der beiden Eingänge in Watt.
`forecast_kwh` und `forecast_w` sind die bisherigen Prognosen für den gesamten Tag in kWh
und für die momentane Leistung in Watt, jeweils über beide Dachflächen summiert.
Verwende dafür keine Ausgänge der App, um eine Rückkopplung zu vermeiden.

Die App liest Standort und Zeitzone aus Home Assistant und ruft die Statistiken über den
Supervisor ab. Der Supervisor stellt die Zugangsdaten für MQTT und Home Assistant im
laufenden Prozess bereit. Die App öffnet keinen Netzwerkport. Sie sendet nur auf eigenen
MQTT-Themen unter `roof_forecast/` und `homeassistant/sensor/roof_forecast_…/config`.

Pro Stunde gehen zwei Anfragen an [Open-Meteo](https://open-meteo.com/en/docs), je eine
pro Fläche. Übermittelt werden die auf zwei Nachkommastellen gerundeten Koordinaten,
Neigung und Ausrichtung sowie die Wetterparameter. Die Messwerte, Anlagenleistung und
genauen Koordinaten bleiben lokal. Wetterdaten von [Open-Meteo](https://open-meteo.com/),
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), umgerechnet in PV-Prognosen.
Die App nutzt die [kostenlose API für private Nutzung](https://open-meteo.com/en/pricing).

## Sensoren und Modell

| Sensor | Bedeutung |
| --- | --- |
| `sensor.roof_forecast_today` | Prognose für den gesamten heutigen Tag in kWh |
| `sensor.roof_forecast_remaining` | Ab dem angegebenen Datenstand noch erwartete kWh |
| `sensor.roof_forecast_tomorrow` | Open-Meteo-Prognose für den nächsten lokalen Kalendertag in kWh |
| `sensor.roof_forecast_local` | Heute laut bisheriger Prognose mit lokaler Korrektur |
| `sensor.roof_forecast_meteo` | Heute laut Open-Meteo mit Messwertkorrektur, sofern verfügbar |
| `sensor.roof_forecast_history` | Verfügbare Trainingstage zur aktuellen Stunde |
| `sensor.roof_forecast_source` | Aktive Datenquelle |
| `sensor.roof_forecast_through` | Ende des letzten verwendeten Messintervalls, sonst Rechenzeitpunkt |

Beim Start und nachts lernt die lokale Korrektur aus bis zu 60 abgeschlossenen Tagen.
Sie nutzt den Sonnenstand, beide Dachflächen, den bisherigen Ertrag und den Leistungsmittelwert
der letzten Stunde. Bis 09:00 Uhr und bei weniger als 14 Trainingstagen pro Stunde bleibt die
bisherige Vorhersage maßgeblich für diesen Teil. Die App berechnet das Modell nach einem
Neustart neu und speichert dafür keine eigene Kopie der Messdaten.

Open-Meteo liefert Einstrahlung auf die geneigten Flächen und Lufttemperatur in
15-Minuten-Intervallen. Die App schätzt daraus die Leistung und integriert sie über die
verbleibende Zeit. Das Verhältnis von gemessener und erwarteter Leistung korrigiert die
nächste Stunde begrenzt. Für morgen entfällt die kurzfristige Korrektur.

Bei `combined` erhalten beide Prognosen für heute vorläufig gleiches Gewicht.
Bei `local` fehlt das Wetter. Ein vollständiges Wetterpaar bleibt bei Fehlern bis zu drei
Stunden verwendbar. Bei `open_meteo` fehlt die lokale Prognose. Falls zusätzlich Messwerte
fehlen oder älter als 15 Minuten sind, basiert die Prognose allein auf Wetterdaten.
In der ersten Stunde nach Mitternacht ist das normal. Bei `unavailable` fehlt beides.
Fehlende Energiewerte erscheinen als unbekannt. Nach 25 Minuten ohne Aktualisierung melden
die Sensoren sich als nicht verfügbar.

[English](#english) · [Deutsch](#deutsch)

## English

All key figures of a tab are shown together in one card. Tabs without matching sensors are hidden.

The top bar with the tabs stays visible while scrolling and is a single row (it scrolls sideways on narrow screens). **Now** starts with a strip of key figures: solar, home, grid, storage and autarky.

**Range picker:** every tab with data you can select (Power, Plants, Analysis, History, Balance, Storage, Forecast, Economics) has the same compact picker: the unit **Day · Week · Month · Year · Total**, arrows to page through the periods, the date in the middle (click it for a small calendar: days with week numbers, months or years; the first month with data and today limit it) and a **quick ranges** list (Today, Yesterday, Last 7 / 30 / 90 days, Last 12 months). Click the active unit again to jump to the current period. Total covers everything recorded (the first start reads the long-term statistics once); the tabs that load hourly values (Plants, Analysis) load at most the last 5 years for Total and say so. In the Economics tab day, week, month and the last n days use daily values, year, 12 months and Total monthly values. The yearly overview has its own year selection.

**Font:** the panel uses the font Outfit (SIL Open Font License), which ships with the integration in `frontend/fonts/`. It looks the same on every device and needs no internet connection.

**Phone:** the panel adapts to narrow screens. The tab bar scrolls sideways, the energy flow redraws at the available width (the plants wrap into several rows), the key figures sit in two columns and wide tables scroll inside their card.

<a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/mobile/en/01-now.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/mobile/en/01-now.png" alt="Now" width="220"></a> <a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/mobile/en/03-plants.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/mobile/en/03-plants.png" alt="Plants" width="220"></a> <a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/mobile/en/06-balance.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/mobile/en/06-balance.png" alt="Balance" width="220"></a>

### Now
<a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/en/01-now.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/en/01-now.png" alt="Now" width="720"></a>

An **energy flow** diagram on top shows the current power flows between solar, home, grid and storage as animated lines (direct use, feed-in, grid import, charging, discharging) with the current values and the battery level. It needs power sensors; grid and storage appear only if configured.

Below it cards for all configured sensors (energy and power) with current values and sums, plus the forecast sensors.

### Power
<a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/en/02-power.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/en/02-power.png" alt="Power" width="720"></a>

Current power per string as a bar relative to the highest measured power (or the entered peak) and the effective power of the **whole plant** in percent. Below it a chart with the power curve per string and for the whole plant (today, yesterday, 7 days).

### Plants
<a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/en/03-plants.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/en/03-plants.png" alt="Plants" width="720"></a>

A plant is an inverter with all its strings (see [[Settings]]).
- Table of all plants: strings, peak, inverter power, yield, kWh/kWp and share
- Typical day: average power of every plant by time of day
- Power duration curve: the hourly power values sorted by size, with the inverter limit as a line; a flat piece at the limit shows clipping
- Yield by time of day against the plant's own clear-sky curve in percent; dips at certain times of day point to shading (needs location and orientation)
- Yield per plant and month in kWh/kWp
- Heat map month × hour of the typical day, for the whole system or one plant

### Analysis
<a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/en/04-analysis.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/en/04-analysis.png" alt="Analysis" width="720"></a>

- Plant comparison in kWh/kWp (sum per inverter), corrected for orientation and tilt, with a hint and a **suggestion** for weak plants; a plant with several sensors lists its strings indented below it, each with its yield and compared with the best string of the plant
- A hint if a plant is clearly below the others in some months (the monthly chart is on the Plants tab)
- **Sudden drop**: a hint when a plant has delivered clearly less than usual compared with the others over the last 3 days (snow, leaves, dirt, new shading, a failed string; needs peaks and at least 10 days) and the **orientation potential**: how much more a plant with a poor orientation would yield in the best case
- Estimated energy lost at the inverter limit (kWh and share, needs the plant location) and **possible shading**: hours of the day in which a plant stays clearly below its own clear-sky curve on many days, with the direction of the sun
- Heat map hour × day (weekly from 90 days on)
- Best and weakest days (with year; days below 0.1 kWh are ignored)
- Hint on power plateaus (inverter limiting, from 3 days)
- Performance ratio (with irradiance sensor)
- Production comes from the energy counters (like the Energy dashboard); a hint appears if it differs from the power sum by 3 % or more.

### History
<a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/en/05-history.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/en/05-history.png" alt="History" width="720"></a>

In the year ranges the power charts show daily means and the energy chart shows monthly groups.
- Key figures: production, feed-in, storage, direct consumption, grid import, house consumption, autarky, self-consumption rate, shifting potential, savings, feed-in revenue, CO₂; with price sensors that have long-term statistics also the average import price and feed-in tariff weighted by the energy, compared with the plain average price
- Charts: power, effective power of the strings in %, energy
- Mouseover splits sources (for example the individual strings); every chart is also available as a table.

### Balance
<a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/en/06-balance.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/en/06-balance.png" alt="Balance" width="720"></a>

Needs production energy sensors and at least one of feed-in, grid import or storage.
- Day profile as stacked areas per hour (kWh): used directly, from storage, from the grid, into the storage, fed in, with the production and the house consumption (dashed) as lines. For a single day it shows that day, for longer ranges the average day of the last 30 days of the range
- Use of the PV production as stacked bars: used directly, into the storage, fed in
- Coverage of the consumption as stacked bars: PV used directly, from the storage, from the grid
- Self-sufficiency and self-consumption rate per day or month
- Key figures of the range (production, direct use, feed-in, charging, discharging, grid import, rates); the direct use assumes that the storage is charged from PV

### Consumption
<a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/en/07-consumption.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/en/07-consumption.png" alt="Consumption" width="480"></a>

Needs a house consumption sensor (energy or power), or production, feed-in and grid import as energy sensors (the consumption is then calculated from the energy balance).
- Key figures: consumption, average per day, **base load** (the lowest hourly value between 0 and 6 o'clock, median over the days) and its share of the consumption, peak consumption of an hour, **highest grid import**, weekend compared with working days
- A hint when the base load is more than a quarter of the consumption (standby, pumps, routers, fridges), with the energy per year
- Course of the day on working days and weekends (average kWh per hour)
- Heat map of the consumption by time of day (one row per day or month) and the consumption per day or month
- Grid import by time of day

### Storage
<a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/en/08-storage.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/en/08-storage.png" alt="Storage" width="720"></a>

Only visible with storage sensors or a battery level.
- Key figures: level now, charged, discharged, efficiency, **storage benefit** and **storage losses** in kWh and € (with prices), cycles (with storage capacity), maximum charge and discharge power, level min–max, average level; a hint appears if the efficiency fell clearly over the months
- Charts: level, storage power (from storage +, into storage −, per device), charged and discharged energy; in long ranges also benefit and losses per month in € and the efficiency per month; the distribution of the level (share of the time per 10 % band)
- Cycles per month (long ranges) and the **level by time of day** as a heat map (when is the storage empty in the evening; one row per day or month)
- **Health of the storage**: the state of health (SoH) of the manufacturer with its change per year and a forecast for 80 % (optional sensor in step 4 of the setup), the **capacity estimated from the hourly values** (hours with charging only or discharging only, divided by the change of the level; median per month; a year of data) with its share of the nominal capacity and against the first month, the loss in idle per day, and a chart of the aging (change of both against the first month). Hints when the SoH falls fast, the capacity drops by 10 % or more, sensor and estimate differ, the idle loss is high, the highest power falls or the level no longer reaches the full state. The estimate is a guide value; the sensor of the manufacturer is more reliable

### Forecast
<a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/en/09-forecast.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/en/09-forecast.png" alt="Forecast" width="720"></a>

Only visible with forecast sensors.
- Forecast today, tomorrow, rest of today, produced so far, share of forecast reached
- Forecast vs actual and deviation per day (per month from 90 days on), average deviation, hit rate (±20 %). The forecast of past days comes from three sources, the newest wins: the log of the integration (the last forecast of every day since the forecast sensors were set up, up to 800 days), the recorder history of the sensor (as far back as Home Assistant keeps states, see `purge_keep_days`) and the long-term statistics of the sensor (only if it has a state class; many forecast sensors have none). The tab says where the history starts when the chosen range asks for more.
- **Best 3-hour window** for tomorrow and for the rest of today (typical daily curve of the last 14 days combined with the forecast) as a guide for large consumers
- Forecast quality by forecast size: weak, medium and strong forecast days with their average deviation, as a chart and a table (from 9 days on)
- Chart of the expected production tomorrow per hour with the best window highlighted
- **Correction factor** of the last 30 days (produced energy per forecast kWh) and the **corrected forecast for tomorrow** (with the factor of the matching size group when there are enough days)

### Economics
<a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/en/10-economics.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/en/10-economics.png" alt="Economics" width="720"></a>

Only visible with production and feed-in energy sensors and prices (settings or price sensors).
- Benefit per month as stacked bars: savings from self-consumption and feed-in revenue
- Cumulative benefit since the first recorded month against the plant cost, with the extrapolation to the payback date (average of the last 12 months, up to 40 years)
- Storage benefit per month with storage sensors
- Key figures: benefit in the range, average per month, share paid back, expected payback month, storage benefit
- All months are calculated with the current prices
- A hint whether self-consumption is worth more than feeding in (value per kWh, what half of the fed-in energy would bring per year), the **average price by time of day** of the last 90 days with the cheapest and the most expensive three hours (with price sensors that have statistics, for a dynamic tariff) and a button for the **monthly report as CSV** (all recorded months: production, feed-in, grid import, consumption, storage, direct use, rates, savings, revenue, benefit; `;` as separator, dot as decimal separator, opens in a spreadsheet)

### Yearly overview
<a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/en/11-yearly.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/en/11-yearly.png" alt="Yearly overview" width="720"></a>

Monthly production of the selected year next to the monthly average, deviation in percent, year forecast, comparison of all years, change against the previous year (same months), benefit, payback and trend of the yearly total; production of the last 12 months as a rolling sum; with a steady loss of more than 0.7 % per year a hint on possible degradation (not weather-corrected).

### Scenarios
<a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/en/12-scenarios.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/en/12-scenarios.png" alt="Scenarios" width="480"></a>

Needs production and the house consumption (or grid import and feed-in) as energy sensors; a storage is not required. It uses the hourly values of the range (at most the last 12 months, at least 7 days), scaled to a year. The tab explains itself: at the top three folding boxes describe how the calculator works, answer typical questions and explain every number; every input field has a hint.
- **Your plant as it is** comes from the measurements and the settings and is shown above the fields (usable storage size, measured efficiency and power, PV in kWp): nothing to enter or to convert. **Only what is new is entered:**
  - **New storage** (added to yours): usable capacity of the new storage alone, its round-trip efficiency (for example 84 %), power and price per kWh. The existing storage keeps its measured values; the surplus charges it first, then the new one, discharging is in the same order.
  - **New PV**: additional kWp (or, when the peaks of the strings are missing in the settings, percent more production) and the price per kWp; the yield is assumed to be that of the existing PV.
  - **New consumer** such as a wallbox or a heat pump: kWh per day over a time window of the day. The tab shows how much of it PV and storage cover, what it costs per year and per kWh.
- Results: self-sufficiency, self-consumption rate, grid import and feed-in per year, the **extra benefit against today** (what the new things bring per year compared with your plant as it is), the extra benefit of the last kWh, the investment (only the new) and the payback.
- A **recommendation** compares, starting from your plant today, steps for an additional storage (+2.5, +5, +10 kWh) and for PV (+10, +25, +50 %) and names the extension with the shortest payback (what takes longer than 25 years does not count); without entered prices it assumes 600 € per kWh and 1,200 € per kWp and says so.
- Charts over the size of the new storage (self-sufficiency, extra benefit, extra benefit per further kWh; ◆ = the size in the calculator) and a **matrix** of self-sufficiency and extra benefit for the new storage against more PV.
- A **check**: with your current storage the grid import is simulated and compared with the measured one (a deviation over 15 % means rough guide values).
- Up to 5 **scenarios can be saved** (in the browser) and compared side by side; **Reset to my plant** clears all inputs. A guide value, not an offer.

### Settings
<a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/en/13-settings.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/en/13-settings.png" alt="Settings" width="720"></a>

See [[Settings]].

---

## Deutsch

Alle Kennzahlen eines Tabs stehen gemeinsam in einer Karte. Tabs ohne passende Sensoren werden ausgeblendet.

Die Kopfleiste mit den Tabs bleibt beim Scrollen sichtbar und ist einzeilig (auf schmalen Bildschirmen seitlich scrollbar). **Aktuell** beginnt mit einer Kennzahlen-Leiste: PV, Haus, Netz, Speicher und Autarkie.

**Zeitraum-Wähler:** Jeder Tab mit auswählbaren Daten (Leistung, Anlagen, Analyse, Verlauf, Energiebilanz, Speicher, Prognose, Wirtschaft) hat denselben kompakten Wähler: die Einheit **Tag · Woche · Monat · Jahr · Gesamt**, Pfeile zum Blättern durch die Zeiträume, in der Mitte das Datum (ein Klick darauf öffnet einen kleinen Kalender: Tage mit Kalenderwochen, Monate oder Jahre; der erste Monat mit Daten und heute begrenzen ihn) und eine **Schnellwahl** (Heute, Gestern, Letzte 7 / 30 / 90 Tage, Letzte 12 Monate). Ein Klick auf die aktive Einheit springt zum aktuellen Zeitraum. Gesamt umfasst alles Aufgezeichnete (beim ersten Mal werden einmalig die Langzeitstatistiken gelesen); die Tabs, die Stundenwerte laden (Anlagen, Analyse), laden bei Gesamt höchstens die letzten 5 Jahre und weisen darauf hin. In der Wirtschaft nutzen Tag, Woche, Monat und die letzten n Tage Tageswerte, Jahr, 12 Monate und Gesamt Monatswerte. Die Jahresübersicht hat ihre eigene Jahresauswahl.

**Schriftart:** Das Panel nutzt die Schriftart Outfit (SIL Open Font License), die mit der Integration in `frontend/fonts/` ausgeliefert wird. Sie sieht auf jedem Gerät gleich aus und braucht keine Internetverbindung.

**Handy:** Das Panel passt sich schmalen Bildschirmen an. Die Tab-Leiste scrollt seitlich, der Energiefluss wird in der verfügbaren Breite neu gezeichnet (die Anlagen laufen in mehrere Zeilen um), die Kennzahlen stehen in zwei Spalten, und breite Tabellen scrollen innerhalb ihrer Karte.

<a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/mobile/de/01-now.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/mobile/de/01-now.png" alt="Now" width="220"></a> <a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/mobile/de/03-plants.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/mobile/de/03-plants.png" alt="Plants" width="220"></a> <a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/mobile/de/06-balance.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/mobile/de/06-balance.png" alt="Balance" width="220"></a>

### Aktuell
<a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/de/01-now.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/de/01-now.png" alt="Aktuell" width="720"></a>

Oben ein **Energiefluss**-Diagramm: die aktuellen Leistungsflüsse zwischen PV, Haus, Netz und Speicher als animierte Linien (Direktverbrauch, Einspeisung, Netzbezug, Laden, Entladen) mit den aktuellen Werten und dem Ladestand. Es braucht Leistungssensoren; Netz und Speicher erscheinen nur, wenn sie konfiguriert sind.

Darunter Karten für alle konfigurierten Sensoren (Energie und Leistung) mit aktuellen Werten und Summen, dazu die Prognose-Sensoren.

### Leistung
<a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/de/02-power.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/de/02-power.png" alt="Leistung" width="720"></a>

Aktuelle Leistung je String als Balken im Verhältnis zur höchsten gemessenen Leistung (oder dem eingetragenen Peak) und die effektive Leistung der **Gesamtanlage** in Prozent. Darunter ein Diagramm mit dem Leistungsverlauf je String und der Gesamtanlage (Heute, Gestern, 7 Tage).

### Anlagen
<a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/de/03-plants.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/de/03-plants.png" alt="Anlagen" width="720"></a>

Eine Anlage ist ein Wechselrichter mit allen seinen Strings (siehe [[Einstellungen|Settings]]).
- Tabelle aller Anlagen: Strings, Peak, Wechselrichter-Leistung, Ertrag, kWh/kWp und Anteil
- Typischer Tag: durchschnittliche Leistung jeder Anlage nach Uhrzeit
- Leistungsdauerlinie: die Stundenwerte der Leistung nach Größe sortiert, mit der Wechselrichter-Grenze als Linie; ein flaches Stück an der Grenze zeigt Begrenzung
- Ertrag nach Uhrzeit im Vergleich zur eigenen Kurve bei klarem Himmel in Prozent; Einbrüche zu bestimmten Uhrzeiten deuten auf Verschattung hin (braucht Standort und Ausrichtung)
- Ertrag je Anlage und Monat in kWh/kWp
- Heatmap Monat × Stunde des typischen Tages, für die Gesamtanlage oder eine Anlage

### Analyse
<a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/de/04-analysis.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/de/04-analysis.png" alt="Analyse" width="720"></a>

- Anlagen-Vergleich in kWh/kWp (Summe je Wechselrichter), bereinigt um Ausrichtung und Neigung, mit Hinweis und **Vorschlag** bei schwachen Anlagen; eine Anlage mit mehreren Sensoren zeigt ihre Strings eingerückt darunter, je mit Ertrag und im Vergleich zum besten String der Anlage
- Hinweis, wenn eine Anlage in einzelnen Monaten deutlich unter den anderen liegt (das Monatsdiagramm steht im Tab „Anlagen“)
- **Plötzlicher Einbruch**: ein Hinweis, wenn eine Anlage in den letzten 3 Tagen deutlich weniger geliefert hat als sonst im Vergleich zu den anderen (Schnee, Laub, Schmutz, neue Verschattung, ausgefallener String; braucht Peaks und mindestens 10 Tage) und das **Ausrichtungs-Potenzial**: wie viel mehr eine Anlage mit schlechter Ausrichtung im besten Fall bringen würde
- Geschätzte Energie, die an der Wechselrichter-Grenze verloren ging (kWh und Anteil, braucht den Anlagenstandort) und **mögliche Verschattung**: Tagesstunden, in denen eine Anlage an vielen Tagen deutlich unter ihrer eigenen Kurve bei klarem Himmel bleibt, mit der Richtung der Sonne
- Heatmap Stunde × Tag (ab 90 Tagen wochenweise)
- Beste und schwächste Tage (mit Jahr; Tage unter 0,1 kWh zählen nicht)
- Hinweis auf Leistungs-Plateaus (Wechselrichter-Begrenzung, ab 3 Tagen)
- Performance Ratio (mit Einstrahlungssensor)
- Die Erzeugung stammt aus den Energiezählern (wie im Energy-Dashboard); ab 3 % Abweichung zur Leistungssumme erscheint ein Hinweis.

### Verlauf
<a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/de/05-history.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/de/05-history.png" alt="Verlauf" width="720"></a>

Bei den Jahreszeiträumen zeigen Leistungsdiagramme Tagesmittel und das Energiediagramm Monatsgruppen.
- Kennzahlen: Erzeugung, Einspeisung, Speicher, Direktverbrauch, Netzbezug, Hausverbrauch, Autarkie, Eigenverbrauchsquote, Verschiebepotenzial, Ersparnis, Einspeiseerlös, CO₂; mit Preis-Sensoren, die Langzeitstatistiken haben, außerdem der mit der Energie gewichtete Ø Bezugspreis und die gewichtete Einspeisevergütung im Vergleich zum einfachen Durchschnittspreis
- Diagramme: Leistung, effektive Leistung der Strings in %, Energie
- Mouseover teilt Quellen auf (z. B. die einzelnen Strings); jedes Diagramm gibt es auch als Tabelle.

### Energiebilanz
<a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/de/06-balance.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/de/06-balance.png" alt="Energiebilanz" width="720"></a>

Braucht Erzeugungs-Energiesensoren und mindestens einen von Einspeisung, Netzbezug oder Speicher.
- Tagesprofil als gestapelte Flächen je Stunde (kWh): direkt verbraucht, aus Speicher, aus dem Netz, in den Speicher, eingespeist, dazu Erzeugung und Hausverbrauch (gestrichelt) als Linien. Für einen Tag wird dieser Tag gezeigt, für längere Zeiträume der Durchschnittstag der letzten 30 Tage des Zeitraums
- Verwendung der PV-Erzeugung als gestapelte Balken: direkt verbraucht, in den Speicher, eingespeist
- Deckung des Verbrauchs als gestapelte Balken: direkt genutzte PV, aus dem Speicher, aus dem Netz
- Autarkie und Eigenverbrauchsquote je Tag oder Monat
- Kennzahlen des Zeitraums (Erzeugung, Direktverbrauch, Einspeisung, Laden, Entladen, Netzbezug, Quoten); der Direktverbrauch nimmt an, dass der Speicher aus PV geladen wird

### Verbrauch
<a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/de/07-consumption.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/de/07-consumption.png" alt="Verbrauch" width="480"></a>

Braucht einen Hausverbrauchssensor (Energie oder Leistung) oder Erzeugung, Einspeisung und Netzbezug als Energiesensoren (der Verbrauch wird dann aus der Energiebilanz berechnet).
- Kennzahlen: Verbrauch, Durchschnitt je Tag, **Grundlast** (der niedrigste Stundenwert zwischen 0 und 6 Uhr, Median über die Tage) und ihr Anteil am Verbrauch, Spitzenverbrauch einer Stunde, **höchster Netzbezug**, Wochenende gegenüber Werktagen
- Ein Hinweis, wenn die Grundlast mehr als ein Viertel des Verbrauchs ausmacht (Standby, Pumpen, Router, Kühlgeräte), mit der Energie pro Jahr
- Tagesverlauf an Werktagen und am Wochenende (Ø kWh je Stunde)
- Heatmap des Verbrauchs nach Uhrzeit (eine Zeile je Tag oder Monat) und der Verbrauch je Tag oder Monat
- Netzbezug nach Uhrzeit

### Speicher
<a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/de/08-storage.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/de/08-storage.png" alt="Speicher" width="720"></a>

Nur sichtbar mit Speichersensoren oder Ladestand.
- Kennzahlen: Ladestand jetzt, geladen, entladen, Wirkungsgrad, **Speicher-Nutzen** und **Speicherverluste** in kWh und € (mit Preisen), Zyklen (mit Speicherkapazität), maximale Lade- und Entladeleistung, Ladestand min–max, Ø Ladestand; ein Hinweis erscheint, wenn der Wirkungsgrad über die Monate deutlich gesunken ist
- Diagramme: Ladestand, Speicherleistung (aus Speicher +, in Speicher −, je Gerät), geladene und entladene Energie; in langen Zeiträumen außerdem Nutzen und Verluste je Monat in € und der Wirkungsgrad je Monat; die Verteilung des Ladestands (Anteil der Zeit je 10-%-Stufe)
- Zyklen je Monat (lange Zeiträume) und der **Ladestand nach Uhrzeit** als Heatmap (wann ist der Speicher abends leer; eine Zeile je Tag oder Monat)
- **Gesundheit des Speichers**: der Gesundheitszustand (SoH) des Herstellers mit seiner Veränderung pro Jahr und einer Prognose bis 80 % (optionaler Sensor in Schritt 4 der Einrichtung), die **aus den Stundenwerten geschätzte Kapazität** (Stunden mit nur Laden oder nur Entladen, geteilt durch die Änderung des Ladestands; Median je Monat; ein Jahr Daten) mit ihrem Anteil an der Nennkapazität und gegenüber dem ersten Monat, der Verlust im Leerlauf pro Tag und ein Diagramm der Alterung (Veränderung beider gegenüber dem ersten Monat). Hinweise, wenn der SoH schnell sinkt, die Kapazität um 10 % oder mehr fällt, Sensor und Schätzung auseinanderliegen, der Leerlauf-Verlust hoch ist, die höchste Leistung sinkt oder der Ladestand die volle Ladung nicht mehr erreicht. Die Schätzung ist ein Richtwert; der Sensor des Herstellers ist verlässlicher

### Prognose
<a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/de/09-forecast.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/de/09-forecast.png" alt="Prognose" width="720"></a>

Nur sichtbar mit Prognose-Sensoren.
- Prognose heute, morgen, Rest heute, bisher erzeugt, von Prognose erreicht
- Prognose gegen Ist und Abweichung je Tag (ab 90 Tagen je Monat), Ø Abweichung, Trefferquote (±20 %). Die Prognose vergangener Tage kommt aus drei Quellen, die neueste gewinnt: dem Protokoll der Integration (die letzte Prognose jedes Tages, seit die Prognose-Sensoren eingerichtet sind, bis zu 800 Tage), dem Recorder-Verlauf des Sensors (so weit zurück, wie Home Assistant Zustände behält, siehe `purge_keep_days`) und den Langzeitstatistiken des Sensors (nur mit State Class; viele Prognose-Sensoren haben keine). Der Tab nennt den Beginn des Verlaufs, wenn der gewählte Zeitraum mehr verlangt.
- **Bestes 3-Stunden-Fenster** für morgen und für den Rest von heute (typischer Tagesverlauf der letzten 14 Tage zusammen mit der Prognose) als Richtwert für Großverbraucher
- Prognose-Güte nach Größe der Prognose: schwache, mittlere und starke Prognosetage mit ihrer durchschnittlichen Abweichung, als Diagramm und Tabelle (ab 9 Tagen)
- Diagramm der erwarteten Erzeugung morgen je Stunde, das beste Fenster hervorgehoben
- **Korrekturfaktor** der letzten 30 Tage (erzeugte Energie je Prognose-kWh) und die **korrigierte Prognose für morgen** (mit dem Faktor der passenden Größengruppe, wenn genug Tage da sind)

### Wirtschaft
<a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/de/10-economics.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/de/10-economics.png" alt="Wirtschaft" width="720"></a>

Nur sichtbar mit Erzeugungs- und Einspeise-Energiesensoren und Preisen (Einstellungen oder Preis-Sensoren).
- Nutzen je Monat als gestapelte Balken: Ersparnis durch Eigenverbrauch und Einspeisevergütung
- Kumulierter Nutzen seit dem ersten aufgezeichneten Monat gegen die Anlagenkosten, mit der Fortschreibung bis zur Amortisation (Durchschnitt der letzten 12 Monate, bis 40 Jahre)
- Speicher-Nutzen je Monat mit Speichersensoren
- Kennzahlen: Nutzen im Zeitraum, Durchschnitt je Monat, amortisierter Anteil, voraussichtlicher Amortisationsmonat, Speicher-Nutzen
- Alle Monate werden mit den aktuellen Preisen gerechnet
- Ein Hinweis, ob Eigenverbrauch mehr wert ist als Einspeisen (Wert je kWh, was die Hälfte der eingespeisten Energie pro Jahr brächte), der **Ø Preis nach Uhrzeit** der letzten 90 Tage mit den günstigsten und teuersten drei Stunden (mit Preis-Sensoren, die Statistiken haben, für einen dynamischen Tarif) und ein Knopf für den **Monatsbericht als CSV** (alle aufgezeichneten Monate: Erzeugung, Einspeisung, Netzbezug, Verbrauch, Speicher, direkter Verbrauch, Quoten, Ersparnis, Erlös, Nutzen; `;` als Trennzeichen, Punkt als Dezimaltrennzeichen, öffnet sich in einer Tabellenkalkulation)

### Jahresübersicht
<a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/de/11-yearly.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/de/11-yearly.png" alt="Jahresübersicht" width="720"></a>

Monatserzeugung des gewählten Jahres neben dem Monatsschnitt, Abweichung in Prozent, Jahresprognose, Jahresvergleich über alle Jahre, Veränderung gegenüber dem Vorjahr (gleiche Monate), Nutzen, Amortisation und Trend der Jahressumme; Erzeugung der letzten 12 Monate als gleitende Summe; bei einem stetigen Verlust von mehr als 0,7 % pro Jahr ein Hinweis auf mögliche Degradation (nicht wetterbereinigt).

### Szenarien
<a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/de/12-scenarios.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/de/12-scenarios.png" alt="Szenarien" width="480"></a>

Braucht Erzeugung und Hausverbrauch (oder Netzbezug und Einspeisung) als Energiesensoren; ein Speicher ist nicht nötig. Gerechnet wird mit den Stundenwerten des Zeitraums (höchstens die letzten 12 Monate, mindestens 7 Tage), auf ein Jahr hochgerechnet. Der Tab erklärt sich selbst: Oben beschreiben drei aufklappbare Kästen, wie der Rechner funktioniert, beantworten typische Fragen und erklären jede Zahl; jedes Eingabefeld hat einen Hinweis.
- **Deine Anlage, wie sie ist**, kommt aus den Messwerten und den Einstellungen und steht über den Feldern (nutzbare Speichergröße, gemessener Wirkungsgrad und Leistung, PV in kWp): Da ist nichts einzutragen oder umzurechnen. **Eingetragen wird nur, was neu dazukommt:**
  - **Neuer Speicher** (kommt zu deinem dazu): nutzbare Kapazität des neuen Speichers allein, sein Roundtrip-Wirkungsgrad (zum Beispiel 84 %), Leistung und Preis je kWh. Der bestehende Speicher behält seine gemessenen Werte; der Überschuss lädt ihn zuerst, dann den neuen, entladen wird in derselben Reihenfolge.
  - **Neue PV**: zusätzliche kWp (oder, wenn die Peaks der Strings in den Einstellungen fehlen, Prozent mehr Erzeugung) und der Preis je kWp; der Ertrag wird wie bei der bestehenden PV angenommen.
  - **Neuer Verbraucher** wie Wallbox oder Wärmepumpe: kWh pro Tag über ein Zeitfenster des Tages. Der Tab zeigt, wie viel davon PV und Speicher decken, was er pro Jahr und je kWh kostet.
- Ergebnisse: Autarkie, Eigenverbrauchsquote, Netzbezug und Einspeisung pro Jahr, der **Zusatznutzen gegenüber heute** (was das Neue pro Jahr gegenüber deiner Anlage, wie sie ist, bringt), der Zusatznutzen der letzten kWh, die Investition (nur das Neue) und die Amortisation.
- Eine **Empfehlung** vergleicht von deiner heutigen Anlage aus Schritte für einen zusätzlichen Speicher (+2,5, +5, +10 kWh) und für PV (+10, +25, +50 %) und nennt die Erweiterung mit der kürzesten Amortisation (was länger als 25 Jahre braucht, zählt nicht); ohne eingetragene Preise nimmt sie 600 € je kWh und 1.200 € je kWp an und sagt das.
- Diagramme über der Größe des neuen Speichers (Autarkie, Zusatznutzen, Zusatznutzen je weitere kWh; ◆ = die Größe im Rechner) und eine **Matrix** aus Autarkie und Zusatznutzen für den neuen Speicher gegen mehr PV.
- Eine **Prüfung**: Mit deinem heutigen Speicher wird der Netzbezug simuliert und mit dem gemessenen verglichen (über 15 % Abweichung bedeuten grobe Richtwerte).
- Bis zu 5 **Szenarien lassen sich speichern** (im Browser) und nebeneinander vergleichen; **Auf meine Anlage zurücksetzen** löscht alle Eingaben. Ein Richtwert, kein Angebot.

### Einstellungen
<a href="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/de/13-settings.png"><img src="https://raw.githubusercontent.com/weskona/pv-assistant/main/docs/screenshots/de/13-settings.png" alt="Einstellungen" width="720"></a>

Siehe [[Einstellungen|Settings]].

# Coming Home to Agrigento: The Christmas Exodus Burden

**Live map:** https://francescad99.github.io/agrigento-christmas-exodus/

An interactive map of what it takes for Sicilians living elsewhere in Europe to get home to Agrigento for Christmas
(out 21 December 2026, back 4 January 2027): the flight, the wait at the airport and the bus or train across Sicily,
measured in hours door to door and as a share of a month's net pay where each community lives.

Available in English and Italian, with a light and a dark mode.

![Preview of the map](preview.png)

## What it shows

- **9 origin cities**: Brussels, Zurich, London, Paris, Madrid, Barcelona, Milan, Turin and Rome.
- **Two flight choices**: the cheapest fare, and the cheapest fare with no layover.
- **Door-to-door time each way** = 2 h at the departure airport + flight including layovers + 45 min to reach the
  bus/train + bus/train from Palermo or Catania airport to Agrigento. The return is assumed to take as long.
- **Burden** = total cost there and back as a share of a month's net pay for an average worker where the community lives.
- **Price jump** = Christmas fare compared with a late-January trip (26 January – 2 February 2027).
- **Without flying**: the fastest overland option for each city, for comparison.

## Data sources

- **Diaspora**: ISTAT AIRE, Sicilians registered abroad on 1 January 2025, by country; for Italian cities,
  estimated 2025 moves from Agrigento to that region (ISTAT internal migration).
- **Flights**: Google Flights, round trip, 1 adult, economy, in euros, captured on 11 December 2026,
  including the 62-day fare history Google shows for each search. Prices change daily.
- **Bus/train in Sicily and overland routes**: Rome2Rio timetables and route summaries.
- **Net pay**: OECD Taxing Wages 2025 (single person, no children, average wage, after tax);
  Swiss francs and pounds converted at ECB 2025 average rates. Italian cities use the Italian national average.
- **Basemap**: © OpenStreetMap contributors © CARTO.

The page is a single self-contained `index.html`: all data is embedded, and it loads MapLibre GL JS and Chart.js
from public CDNs.

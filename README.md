# KL Price Skyline

**High-rise home sales in Kuala Lumpur in 3D, 2021 to 2026, seen from the rules for foreign buyers.**

26,353 recorded high-rise home sales in the Federal Territory of Kuala Lumpur, and a 3D map with 660 places and 33 new projects. The map opens at the Petronas Twin Towers. Buildings are coloured by price band, and a click shows prices, whether a home is available to foreigners by price, the completion year where known and the walk to rail.

- **3D map:** https://likrentai.github.io/klpriceskyline/
- **Case study:** https://likrentai.github.io/klpriceskyline/case-study.html ([PDF](docs/case-study.pdf))

![Central Kuala Lumpur in 3D, looking north, with high-rise homes in the colours of their price band and new projects as diamonds](docs/images/cslead.jpg)

## What I found

- **Most new projects ask more than recent sales nearby.** 8 of 9 projects start above the median of recorded sales nearby, with a median difference of 40% (from 8% below to 88% above). Against homes of a similar size, 5 of 7 ask more.
- **New projects equal about three years of sales.** About 20,900 homes are announced in 29 projects (a rough figure), against about 6,500 recorded high-rise sales a year.
- **Seven in ten sales were below the minimum for foreigners.** 70% of the high-rise sales were below RM1m. Ten areas hold 93% of the sales of RM1m or more that are on the map.
- **RM1m buys 70% more space in Mont Kiara than at KLCC.** The median home sold for about RM1m had 1,561 sq ft in Mont Kiara and 920 sq ft around KLCC.
- **Prices of the same buildings barely moved.** Near the Twin Towers the median of all sales was up 19.7% in 2024, but the same buildings only 4.5%. One new tower made 62% of the jump. Across Kuala Lumpur the same developments stayed within 1% of 2021.
- **The building sets the price, not the walk to rail.** Like for like, a tallest building that is 100 m taller goes with a price per sq ft that is 64% higher. A walk to rail that is 10 minutes longer has no clear effect.

The sales are recorded transfers, from developers and between owners: the data does not say which. Details and limits are in the case study.

## How it is built

| Notebook | What it does |
|---|---|
| 00feasibilitycheck | Reads the sales files, checks what they hold and tests the idea on the area around KLCC. |
| 01buildingsandprices | Places the schemes within 2 km of the Twin Towers on their buildings. |
| 02walktorail | Measures the walk from each KLCC development to the nearest station or station entrance. |
| 03viewcheck | Works out who can see the Twin Towers, and what a view is worth. |
| 04timeandwebdata | Measures prices over time near the Twin Towers, comparing each building with itself. |
| 05kldownloads | Downloads the map of all Kuala Lumpur in tiles of 3 km, the rail lines and the building heights. |
| 06klschemes | Places every high-rise scheme on its buildings and works out prices and areas. |
| 07klwalk | Measures the walk from every development in Kuala Lumpur to rail. |
| 08klwebdata | Prepares surroundings, walking routes and prices over time for the map. |
| 09casestudy | Works out the findings on existing homes: prices over time, buildings and places. |
| 10rm1mshortlist | Finds developments with many sales around RM1m close to rail. |
| 11labels | Gives every place the same labels, such as Available to foreigners. |
| 12newprojects | Compares the starting prices of new projects with recorded sales nearby. |
| 13webfiles | Writes the files for the map. |
| 14casestudy | Draws the charts in the case study. |

The map (docs/index.html) uses deck.gl 9.4.1 with no basemap. Other buildings are loaded in tiles of 3 km (docs/data/tiles) as the view comes near them.

To run the notebooks: create a Python 3 virtual environment and `pip install -r requirements.txt`. The sales are not in this repository: download NAPIC's Open Transaction Data for Kuala Lumpur (residential and commercial) into data/raw. The OpenStreetMap and Overture downloads are made by the notebooks and stored in data/. The tables data/newprojects.csv and data/completionyears.csv were made by hand, with their sources.

To view the pages on your own computer, run `python -m http.server 8000` inside docs and open http://localhost:8000/.

## Updates

The sales run to September 2026. The map will be refreshed from time to time with newer NAPIC data.

## Data and credits

- **Sales:** National Property Information Centre (NAPIC), Valuation and Property Services Department (JPPH), Ministry of Finance Malaysia, Open Transaction Data, January 2021 to September 2026.
- **Buildings, rail, streets, parks, water and boundary:** OpenStreetMap contributors (ODbL), via Overpass and Nominatim.
- **Building heights:** Overture Maps Foundation.
- **New projects:** developers' pages, announcements and listings, press reports and property sites. Each project has its link on the map.
- **Rules (as at December 2026):** the federal guideline of the Ministry of Economy, the Ministry of Tourism, Arts and Culture (MOTAC), and property guides.
- **Unsold homes:** NAPIC, Property Market Report First Half 2026, as quoted by property agencies.

This is an independent project, not affiliated with or endorsed by any of the sources or developers, and not financial or legal advice.

A sister project covers [Johor Bahru](https://github.com/likrentai/jbpriceskyline).

## Licence

Code (notebooks and the HTML pages): MIT, see LICENSE. The processed data in docs/data are derived from the sources above and remain under their terms (OpenStreetMap data under the ODbL). Fonts in docs/fonts and data/fonts (Bricolage Grotesque, Newsreader): SIL Open Font License.

Lik Ren Tai, December 2026

# KL Price Skyline

**High-rise sales across Kuala Lumpur in 3D, 2021 to 2026.**

17,556 condominium and serviced apartment sales, each placed on the building it was sold in and drawn on a 3D map of Kuala Lumpur. The map opens at the Petronas Twin Towers; drag to reach the rest of the city. Buildings are coloured by four price bands (below RM1m, RM1m to 1.5m, RM1.5m to 2m, RM2m or more), and a button morphs the city into a price skyline where each priced building rises by its price per sq ft.

- **3D map:** https://likrentai.github.io/klpriceskyline/
- **Case study:** https://likrentai.github.io/klpriceskyline/case-study.html ([PDF](docs/case-study.pdf))

![Central Kuala Lumpur in 3D, looking north, with the developments of RM1m or more in colour](docs/images/cs_lead.jpg)

## What we found

- **Like-for-like prices barely moved.** Within 2 km of the Twin Towers the same buildings were up 2.7% from 2021 to 2026 (never more than about 5%); across Kuala Lumpur the same developments stayed within 1% of 2021 every year.
- **Headline jumps come from which buildings sold.** The median of all sales near the Twin Towers was up 25% in 2024 against +4.8% for the same buildings; one new tower, Agile Bukit Bintang, made about half of that jump.
- **The building sets the price.** Like for like, a development whose tallest building is 100 m taller sells about 63% higher per sq ft, and a serviced apartment about 23% higher; near KLCC, developments with a view of the Twin Towers sell about 31% higher.
- **Being near rail adds nothing clear.** Developments near stations look dearer, but compared like for like a 10-minute longer walk changes the price by +3.4% (95% range -1.6% to +8.7%).
- **The RM1m+ market sits in a few places.** 30% of KL's high-rise sales were at RM1m or more; ten areas hold 92% of them, led by KLCC, Mont Kiara, Desa ParkCity and Bangsar South.
- **RM1m buys very different homes.** The median home sold for about RM1m was 926 sq ft around KLCC and 1,561 sq ft in Mont Kiara.

The sales are recorded transfers, from developers and between owners: the data does not say which. Details and limits are in the case study.

## How it is built

| Notebook | What it does |
|---|---|
| 00feasibilitycheck | Reads the NAPIC files, checks what they hold, and tests the idea on the area around KLCC. |
| 01buildingsandprices | Places the schemes within 2 km of the Twin Towers on their buildings, with heights and prices per year. |
| 02walktorail | The walk from each KLCC development to the nearest station or station entrance. |
| 03viewcheck | From which floor each KLCC development can see the Twin Towers, and what a view is worth. |
| 04timeandwebdata | The first price index for KLCC, comparing each building with itself. |
| 05kldownloads | Downloads OpenStreetMap for all of Kuala Lumpur in 3 km tiles, the rail lines and Overture heights. |
| 06klschemes | Places every high-rise scheme in KL on its buildings, fills in heights, and works out prices, bands, years, the developer flag and the RM1m+ areas. |
| 07klwalk | Joins the walking networks of all of KL and measures the walk from every development to rail. |
| 08klwebdata | Writes the files for the map and the price index. |
| 09casestudy | Draws the case study charts. |

The map (docs/index.html, also docs/pricemap.html) uses deck.gl 9.4.1 with no basemap. Ordinary buildings are loaded in 3 km tiles (docs/data/kl/tiles) as the view comes near them.

To run the notebooks: create a Python 3 virtual environment and `pip install -r requirements.txt`. The inputs are not in this repository: download NAPIC's Open Transaction Data for WP Kuala Lumpur (residential) into data/raw; the OpenStreetMap, Overture and walking-network downloads are made by the notebooks and cached in data/. To view the pages locally, run `python -m http.server 8000` inside docs and open http://localhost:8000/.

## Updates

The sales run to September 2026. The newest developments appear only once their transfers are recorded, so the map will be refreshed from time to time with newer NAPIC data (rerun 06 to 09).

## Data and credits

- **Sales:** National Property Information Centre (NAPIC), Valuation and Property Services Department (JPPH), Ministry of Finance Malaysia, Open Transaction Data.
- **Buildings, rail, streets, parks, water and boundaries:** OpenStreetMap contributors (ODbL), via Overpass and Nominatim.
- **Building heights:** Overture Maps Foundation.
- **MM2H rules (case study):** iProperty, IMI Daily, Asia Lifestyle Magazine, as at December 2026.

This is an independent project, not affiliated with or endorsed by any of the sources, and not financial or legal advice.

## Licence

Code (notebooks and the HTML pages): MIT, see LICENSE. The processed data in docs/data are derived from the sources above and remain under their terms (OpenStreetMap data under the ODbL). Fonts in docs/fonts (Bricolage Grotesque, Newsreader): SIL Open Font License.

Lik Ren Tai, December 2026

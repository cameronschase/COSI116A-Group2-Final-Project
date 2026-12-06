# COSI 116A Group 2 Final Project: Poverty and Education Progress in the UN SDGs

Group Members: Cameron Chase, Zahira Ramirez Caceres, Gianna Crisha Saludo, Ashenaffi Yacob-Haliso

## Hosting the Project

Our project is hosted publicly at [https://cameronchase.net/COSI116A-Group2-Final-Project/](https://cameronchase.net/COSI116A-Group2-Final-Project/).

## Setup

**Under no circumstances should you be editing files via the GitHub user interface.** Do all your edits locally after cloning the repository.

1. Clone this repository to your local machine. E.g., in your terminal / command prompt `CD` to where you want this the folder for this activity to be. Then run `git clone <YOUR_REPO_URL>`

1. `CD` or open a terminal / command prompt window into the cloned folder.

1. Start a simple python webserver. E.g., one of these commands:
    * `python -m http.server 8000`
    * `python3 -m http.server 8000`
    * `py -m http.server 8000`
    If you are using Python 2 you will need to use `python -m SimpleHTTPServer 8000` instead, but please switch to Python 3 as [Python 2 was sunset on 2020.01.01](https://www.python.org/doc/sunset-python-2/).

1. Wait for the output: `Serving HTTP on 0.0.0.0 port 8000 (http://0.0.0.0:8000/)`

1. Now open your web browser (Firefox or Chrome) and navigate to the URL: http://localhost:8000

Opening `index.html` directly from disk (a `file://` URL) does not work, because the page loads `data/sdg.json`, `data/world.geojson` and `data/regions.csv` with `d3.json` / `d3.csv`, which browsers block outside a web server. No build step or package install is needed to view the page: D3 is bundled in `lib/`, and the processed data is already committed in `data/`.

## Using the Visualization

The page has three linked views (a quadrant scatterplot, a choropleth world map and a trajectory panel) plus shared controls above them. Each country's trend is the least-squares slope through its survey points from 2000 to 2025, in percentage points per year (pp/yr), and needs at least 3 surveys. Positive means improvement on both axes: extreme poverty fell, or upper-secondary completion rose.

* **Select countries:** drag a box on the scatterplot, or click a point or a country on the map. Shift + Click adds to the selection. The selection is highlighted in every view and its survey history appears in the trajectory panel.
* **Keyboard:** Tab into the scatterplot, move between countries with the arrow keys, press Enter or Space to select and Escape to clear. Legend entries can also be focused and toggled with Enter.
* **Threshold sliders:** set how fast a country must improve (pp/yr) to count as improving on each goal. Both default to +1 pp/yr. Moving a slider moves its dashed line in the scatterplot, recolors countries in both views, and updates the legend counts live.
* **Legend:** click a group to dim it in every view. The "Trend from only 3 surveys" and "Notable country/outlier (numbered)" entries start off; turning one on shows only the matching countries.
* **Region and sub-region menus:** filter the views to one UN M49 region or sub-region.
* **Map:** scroll or use the +/- buttons to zoom, drag to pan. Gray means no trend is available, hatching marks trends fit to only 3 surveys, and numbered markers match the scatterplot's notable-country labels.
* **Tooltips:** hover a point or country for its group, slopes, survey years and survey counts.
* **Where does your country fit?:** choose a country to select it in every view and compare its progress with other countries and its sub-region, with links to organizations working on the goal it lags on.
* **Reset:** clears the selection, restores the default thresholds and shows every legend group again.

The demo video (`files/demo.mp4`) is embedded on the page, and the presentation slides are linked from the page's Demo Video section (Google Slides).

## File Structure

```
.
├── index.html               Main page: writeup, the three linked views, legend and controls
├── style.css                Styles for the page and every view
├── README.md                This file
├── LICENSE                  Source code license
├── data/
│   ├── sdg.json             Per-country poverty and completion series and slopes (from scripts/export_json.py)
│   ├── world.geojson        Simplified country boundaries keyed by UN M49 code (from scripts/build_map.py)
│   └── regions.csv          UN M49 region and sub-region of every country, for the region menus (from scripts/build_regions.py)
├── js/
│   ├── constants.js         Shared groups, palette, thresholds, formatters, notable-country rule, 3-survey flag
│   ├── scatterplot.js       V1: quadrant scatterplot with brushing and notable-country labels
│   ├── map.js               V2: choropleth world map with zoom buttons, markers and 3-survey hatching
│   ├── trajectoryPanel.js   V3: survey points and trend lines for the selected countries
│   ├── legend.js            V4: clickable legend with live group counts
│   └── visualization.js     Loads the data, builds and links the views, and wires up the sliders, region menus,
│                            Reset, tooltip and "Where does your country fit?" panel
├── scripts/                 Python preprocessing (run locally; not loaded by the page)
│   ├── build.py             Reshapes the UN SDG Goal 1 and Goal 4 exports and fits per-country slopes
│   ├── export_json.py       Turns build.py's output into data/sdg.json
│   ├── build_map.py         Joins simplified Natural Earth boundaries to the SDG data as data/world.geojson
│   └── build_regions.py     Builds data/regions.csv from the ISO 3166 / UN M49 regional codes table
├── lib/
│   └── d3.v7/               D3 v7 (d3.v7.min.js and its LICENSE)
├── images/                  Screenshots and design sketches used on the page
├── files/                   Demo video (MP4)
└── favicons/                Course favicons; do not change
```

Each of `data`, `js`, `lib`, `images`, `files` and `favicons` also has its own `README.md`.

The raw UN SDG exports (`Goal1-data.csv`, `Goal4-data.csv`, `CodeDescriptions.csv`) live in a local `og_dataset/` folder that is listed in `.gitignore` and is not in the repository.

### Rebuilding the data

Only needed if you change the preprocessing; the outputs are already in `data/`. Requirements: Python 3 with `pandas` and `numpy` (`pip install pandas numpy`), and Node.js (`npx`) for the one-time map simplification.

Inputs:

* `og_dataset/`: the full Goal 1 and Goal 4 exports and `CodeDescriptions.csv` from the [UN SDG Global Database](https://unstats.un.org/sdgs/dataportal).
* A simplified Natural Earth 1:50m countries GeoJSON, made with the `world-atlas` and `mapshaper` command in the header of `scripts/build_map.py`.
* `all/all.csv` from [lukes/ISO-3166-Countries-with-Regional-Codes](https://github.com/lukes/ISO-3166-Countries-with-Regional-Codes).

```
python scripts/build.py og_dataset <out dir>      # writes sdg_long.csv, country_year.csv, country_summary.csv
python scripts/export_json.py <out dir> data/sdg.json
python scripts/build_map.py <simplified countries GeoJSON> data/sdg.json data/world.geojson
python scripts/build_regions.py <all.csv> data/regions.csv
```

`build.py` fits each slope with `np.polyfit` (degree 1, at least 3 survey points). `export_json.py` flips the poverty slope's sign so positive means poverty fell; group membership is computed in the browser because it depends on the sliders. `build_map.py` prints any shapes that still fail to join to the SDG data.

### Script load order

`index.html` loads `lib/d3.v7/d3.v7.min.js`, then `js/constants.js`, the three view files, `js/legend.js`, and `js/visualization.js` last. Each view is a [Reusable Chart](https://bost.ocks.org/mike/chart/), and `visualization.js` links them through one shared `d3.dispatch`.

## Workflow

Since Cameron is the team leader and he owns this GitHub repository, he is designated the project manager and he will deal with merging any pull requests when group members work on their own branches.

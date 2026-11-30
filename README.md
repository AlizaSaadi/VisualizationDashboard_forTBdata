# TB Data Visualization Dashboard

An interactive, browser-based dashboard built with **D3.js** for exploring global tuberculosis (TB) data over time. It combines five linked visualizations — a world map, treemap, sunburst chart, time-series chart, and force-directed layout — into a single grid-based dashboard, all driven by one shared dataset.

## How It Works

Each visualization is a self-contained D3 page that loads the shared CSV dataset and renders independently. The main dashboard page embeds all five as `iframe`s in a responsive grid layout.

```mermaid
flowchart LR
    CSV[sampled_tb_data.csv] --> MAP[map.html<br/>World map]
    CSV --> TREE[treemap.html<br/>Treemap]
    CSV --> SUN[sunburst.html<br/>Sunburst]
    CSV --> TS[time_series.html<br/>Time series]
    CSV --> FDL[fdl.html<br/>Force-directed layout]

    MAP --> DASH[dashboard.html<br/>Grid layout]
    TREE --> DASH
    SUN --> DASH
    TS --> DASH
    FDL --> DASH

    DASH --> USER[Browser]
```

## Dataset

`sampled_tb_data.csv` contains country-level TB incidence (`c_newinc`), population (`e_pop_num`), and cause-of-death statistics (`ghecause`, `dths*`) by year, joined with country metadata (`iso2`/`iso3`, `country`) and WHO reporting frequency/coverage fields.

## Tech Stack

- **D3.js** — v7 (`map.html`, `treemap.html`, `sunburst.html`, `fdl.html`) and v6 (`time_series.html`), loaded via CDN (`d3js.org`)
- Plain HTML/CSS/JS — no build step or backend required

## Installation

No dependencies to install — everything runs client-side via CDN-loaded D3.

```bash
git clone https://github.com/AlizaSaadi/VisualizationDashboard_forTBdata.git
cd VisualizationDashboard_forTBdata
```

## Usage

Because the pages load `sampled_tb_data.csv` via `fetch`/`d3.csv`, open them through a local web server rather than directly as `file://` (browsers block local file reads otherwise):

```bash
python3 -m http.server 8000
```

Then open:

- `http://localhost:8000/dashboard.html` — full combined dashboard
- or any individual view, e.g. `http://localhost:8000/map.html`

## Project Structure

```
.
├── dashboard.html      # Grid layout combining all views via iframes
├── map.html            # Choropleth world map of TB metrics
├── treemap.html        # Treemap breakdown by country/cause
├── sunburst.html       # Hierarchical sunburst chart
├── time_series.html    # TB trends over time
├── fdl.html            # Force-directed layout / network view
└── sampled_tb_data.csv # Shared source dataset
```

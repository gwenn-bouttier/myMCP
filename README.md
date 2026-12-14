# myMCP

A personal MCP (Model Context Protocol) server written in Python with [FastMCP](https://gofastmcp.com) and deployed on Prefect Horizon. I use it with Claude to answer one practical question: **where should I go skiing this weekend?**

Ask Claude something like *"Where should I ski this weekend, leaving from Massy, max 6 hours of driving?"* and it calls the server's tools, which fetch live forecasts and driving times, score each resort and return a ranked shortlist with the details behind each score.

<!-- Add a screenshot of Claude calling the tool here, for example:
![Claude ranking ski resorts with myMCP](docs/demo.png) -->

## Tools

| Tool | What it does |
|---|---|
| `meilleures_stations_ski(depart, date_samedi?, top=3, stations?, trajet_max_h?)` | Ranks ski resorts for a weekend (about 25 French resorts by default) and returns the top N with a score out of 100 and its breakdown |
| `meteo_station_ski(station, date_samedi?)` | Weekend analysis for one resort: fresh snow, snow depth, sunshine, wind gusts, temperatures, freezing level |
| `statut()` | Health check |

Tool names and outputs are in French: this is a server I use day to day.

## How the ranking works

Each criterion is normalised to 0..1, then weighted (total 100):

| Criterion | Weight | Rule |
|---|---|---|
| Fresh snow | 35 | Snowfall over the 3 days before + 50 % of weekend snowfall; 40 cm = full score |
| Weather | 25 | Per day: 60 % sunshine (8 h = full) + 40 % wind (gusts 40 km/h = full, 80 km/h = zero, lifts may close) |
| Travel time | 15 | 3 h or less = full, 10 h or more = zero |
| Snow depth | 15 | Saturday morning; 150 cm = full |
| Cold | 10 | Average max temperature; 6 °C = zero, -2 °C = full |

The full rules and weights are returned with every result, so Claude can explain why a resort ranks where it does.

## Under the hood

- **Data sources, no API key needed:** [Open-Meteo](https://open-meteo.com) for geocoding and 16-day forecasts (with 3 days of history for fresh snow), and the public [OSRM](https://project-osrm.org) server for driving times.
- **Async and parallel:** geocoding and forecast calls run concurrently with `httpx` and `asyncio`, capped by a semaphore to stay polite with the public APIs.
- **One routing call:** all driving times come from a single OSRM `table` request. If OSRM is unavailable, the server falls back to a straight-line estimate and flags it as such.
- **Small details that matter:** geocoding results are cached, ambiguous resort names resolve to the highest-altitude match, and resorts that cannot be found or forecast are listed instead of silently dropped.
- **Docstrings as documentation for the model:** each tool's docstring is what Claude reads to decide when and how to call it.

## Running locally

```bash
pip install -r requirements.txt
python main.py
```

## Deploying on Prefect Horizon

1. Sign in to horizon.prefect.io with GitHub and select this repository.
2. Entry point: `main.py:mcp`
3. Dependencies are read from `requirements.txt`.
4. Every push to `main` triggers an automatic redeploy.

The deployed server requires authentication.

## Adding a tool

```python
@mcp.tool
def my_tool(param: str) -> str:
    """Description read by Claude."""
    return param
```

## Disclaimer

Snow depth from Open-Meteo is modelled, not measured. For off-piste skiing, always check the avalanche bulletin (BERA, Météo-France) before you go.

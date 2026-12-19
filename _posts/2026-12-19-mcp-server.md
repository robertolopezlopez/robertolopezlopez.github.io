---
layout: post
title: "Building an MCP server"
date: 2026-12-19
author: Roberto
tags: [MCP, AI, Python]
---

During the previous weeks I have been working on different personal projects and PoC. One of them is a small MCP server which uses the [Open-Meteo API](https://open-meteo.com/en/docs).

## Getting ready

To start with, my local setup is quite simple: Manjaro Linux, Python v3.14.10. Any recent Python version should suffice. 

On top of that, I will be using [uv](https://docs.astral.sh/uv/) but any package manager should just do the work.

We need to bootstrap the project.

```bash
$ uv init --python 3.14  # as mentioned before, you will be fine with any recent Python
Initialized project `mcp-weather`
$ tree --du -laht
[ 75K]  .
├── [ 63K]  .git
# ... irrelevant info ...
├── [ 109]  .gitignore
├── [ 396]  pyproject.toml
├── [   5]  .python-version
├── [   0]  README.md
└── [8.1K]  src
    └── [4.1K]  mcp_weather
        └── [  64]  __init__.py

  75K used in 12 directories, 23 files
```

As you can see, this gives us a pretty decent baseline. We will continue with adding some extra dependencies.

```bash
$ uv add mcp>=2.3 httpx
Using CPython 3.14.10 interpreter at: /usr/bin/python3.14
Creating virtual environment at: .venv
Resolved 34 packages in 582ms
      Built mcp-weather @ file:///home/roberto/workspace/mcp-weather
Prepared 21 packages in 1.45s
Installed 32 packages in 39ms
# ... irrelevant information ...
$
```


## Hands on coding

We need two things: geolocation and weather reporting. Both are offered by Open-Meteo.

### Geo coordinates

The first tool will get the geographical coordinates.

```python
# this helper will be reused in both tools
async def _get(url: str, params: dict) -> dict:
    async with httpx.AsyncClient(timeout=10) as client:
        response = await client.get(url, params=params)
        response.raise_for_status()
        return response.json()


@mcp.tool()
async def geocode_search(name: str) -> dict:
    if not name.strip():
        raise ToolError("place is required")
    try:
        data = await _get(
            "https://geocoding-api.open-meteo.com/v1/search",
            {"name": name.strip(), "count": 1},
        )
    except (httpx.HTTPError, ValueError):
        raise ToolError("geocoding failed")

    results = data.get("results") or []
    if not results:
        raise ToolError("not found")
    place = results[0]
    return {
        "latitude": place["latitude"],
        "longitude": place["longitude"],
        "name": place.get("name"),
        "country": place.get("country"),
    }
```

As you may have spotted already, we are using `asyncio` to handle asynchronous HTTP calls. `httpx` gives good `asyncio` support with `httpx.AsyncClient`. This is not a hard requirement, you may use `httpx.Client` or any other HTTP client library.

This tool gives the AI agent the precise coordinates of a given place. They are needed for the weather report itself.

Leaving the optional `asyncio` logic aside, the logic is quite simple:

1. Validate input
2. GET request to Open-Meteo [geocoding API](https://open-meteo.com/en/docs/geocoding-api)
3. Handle possible errors and results.

### What's the weather?

Likewise, getting a weather report is fairly simple.

```python
@mcp.tool()
async def get_weather(city: str) -> dict:
    place = await geocode_search(city)
    try:
        data = await _get(
            "https://api.open-meteo.com/v1/forecast",
            {
                "latitude": place["latitude"],
                "longitude": place["longitude"],
                "current": "temperature_2m,weather_code,wind_speed_10m",
                "temperature_unit": "celsius",
                "wind_speed_unit": "kmh",
            },
        )
        current = data["current"]
    except (httpx.HTTPError, ValueError):
        raise ToolError("weather lookup failed")

    return {
        "temp_c": current["temperature_2m"],
        "wind_kmh": current["wind_speed_10m"],
        "condition": WMO_CODES.get(current["weather_code"], "Unknown"),
        "time": current["time"],
    }
```

The logic is similar to geolocation:

1. Use geolocation.
2. Get forecast for the given coordinates. I just care about temperature, weather and wind speed.
3. Handle errors.
4. Return relevant data.

Those `WMO_CODES` are part of [the docs](https://open-meteo.com/en/docs#weather_variable_documentation) and I will not repeat them here.

## Integration

After this, the only thing we have left is to plug our MCP into the agent. In my case, I use OpenCode but [you can choose other](https://github.com/robertolopezlopez/mcp-weather#registering-the-mcp).

In `~/.config/opencode/opencode.json`

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "weather": {
      "type": "local",
      "command": [
        "/absolute/path/to/mcp-weather/.venv/bin/python",
        "/absolute/path/to/mcp-weather/server.py"
      ],
      "enabled": true
    }
  }
}
```

You should point to the MCP virtual environment in order to make use of `httpx` and `mcp` packages.

## Usage

```
  ┃                                                                                             Kraków coordinates question
  ┃  which are the coordinates in kraków
  ┃                                                                                             Context
                                                                                                12,737 tokens
     − 1 command, 2 thoughts, 1 tool                                                            1% used
                                                                                                95% cached
     + Thought · 1.6s
                                                                                                MCP
     → Explored: 1 search                                                                       • weather                   Connected
     ✱ Grep "(?i)krak|latitude|longitude|coordinates" (13 matches)                              

     + Thought · 966ms

  ┃
  ┃  $ curl -s 'https://geocoding-api.open-meteo.com/v1/search?name=Krak%C3%B3w&count=1&la
  ┃  nguage=en&format=json'
  ┃
  ┃  {"results":[{"id":3094802,"name":"Krakow","latitude":50.06143,"longitude":19.93658,
  ┃  "elevation":219.0,"feature_code":"PPLA","country_code":"PL","admin1_id":858786,
  ┃  "admin2_id":6690154,"admin3_id":7531791,"timezone":"Europe/Warsaw","population":
  ┃  816614,"country_id":798544,"country":"Poland","admin1":"Lesser Poland","admin2":
  ┃  "Kraków","admin3":"Kraków"}],"generationtime_ms":0.099451}
  ┃

     Build · DeepSeek V4.1 Flash 1214 · 15.0s · 108.2 tok/s

  ┃
  ┃  Which is the weather in Kraków
  ┃

     − 1 command, 1 thought

     + Thought · 1.6s

  ┃
  ┃  $ curl -s 'https://api.open-meteo.com/v1/forecast?latitude=50.06143&longitude=19.9365
  ┃  8&current=temperature_2m,relative_humidity_2m,apparent_temperature,weather_codweather_code,
  ┃  wind_speed_10m&daily=temperature_2m_max,temperature_2m_min,
  ┃  precipitation_probability_max&timezone=Europe%2FWarsaw&forecast_days=3'
  ┃
  ┃  (1 earlier line)
  ┃  ent_units":{"time":"iso8601","interval":"seconds","temperature_2m":"°C",
  ┃  "relative_humidity_2m":"%","apparent_temperature":"°C","weather_code":"wmo code",
  ┃  "wind_speed_10m":"km/h"},"current":{"time":"2026-12-19T17:00","interval":900,
  ┃  "temperature_2m":7.6,"relative_humidity_2m":82,"apparent_temperature":4.7,
  ┃  "weather_code":"wmo code","wind_speed_10m":"km/h"},"current":{"time":"2026-12-19T17:
  ┃  00","interval":900,"temperature_2m":7.6,"relative_humidity_2m":82,
  ┃  "apparent_temperature":4.7,"weather_code":2,"wind_speed_10m":11.2},"daily_units":{
  ┃  "time":"iso8601","temperature_2m_max":"°C","temperature_2m_min":"°C",
  ┃  "precipitation_probability_max":"%"},"daily":{"time":["2026-12-19","2026-12-20",
  ┃  "2026-12-21"],"temperature_2m_max":[10.1,9.5,7.4],"temperature_2m_min":[3.7,2.2,4.9],
  ┃  "precipitation_probability_max":[12,27,67]}}
  ┃

     Kraków now: 7.6°C (feels 4.7°C), partly cloudy, humidity 82%, wind 11.2 km/h.

     Next days:

     - Sat: 3.7–10.1°C, 12% rain
     - Sun: 2.2–9.5°C, 27% rain
     - Mon: 4.9–7.4°C, 67% rain

     Source: Open-Meteo (17:00 local).

     Build · DeepSeek V4.1 Flash 1214 · 6.6s · 112.8 tok/s
```

You can see the different API calls which our MCP server performs in the background.

It seems I will need a coat this weekend :-/

[Full code](https://github.com/robertolopezlopez/mcp-weather)

# Weather Analyser

A Python exploratory data analysis (EDA) project using `pandas` and `matplotlib` that analyzes **398 days** of daily weather records for **Delhi, India** (`weather.csv`, **January 1, 2013 – February 2, 2014**), prints descriptive and seasonal statistics, and generates presentation-ready charts.

## Dataset (`weather.csv`)
Contains **398 daily records** across 5 columns:
- `date` — Record date (`DD-MM-YYYY`)
- `temperature` — Daily average temperature (°C)
- `humidity` — Daily relative humidity (%)
- `wind_speed` — Daily wind speed (km/h)
- `meanpressure` — Mean atmospheric pressure (hPa)

## What `WeatherAnalyser.py` Produces
1. **Terminal Statistics & Highlights:**
   - Summary statistics (`mean`, `std`, `min`, `max`, quartiles)
   - Extreme weather callouts (hottest, coldest, most humid, windiest, highest/lowest pressure, heatwave days > 35°C, and calm days)
   - Monthly averages, **Indian meteorological seasonal averages** (Winter, Summer, Monsoon, Post-Monsoon), and a **Jan 2013 vs. Jan 2014** comparison
   - Pearson correlation between temperature and humidity (r = -0.56)
2. **Generated Charts (saved as PNGs):**
   - `weather_dashboard.png`: Temperature trend with 7-day moving average & peak/low callouts, humidity trend, temperature histogram, and temperature vs. humidity scatter plot
   - `monthly_and_wind.png`: Monthly average temperature bar chart and wind speed histogram with max-gust annotation
   - `pressure_and_seasons.png`: Atmospheric pressure trend (`hPa`) with 7-day moving average and grouped seasonal temperature vs. humidity bar chart

## How to Run in VS Code
Open the VS Code terminal (``Ctrl + ` ``) and run:
```powershell
.\.venv\Scripts\python.exe .\WeatherAnalyser.py
```

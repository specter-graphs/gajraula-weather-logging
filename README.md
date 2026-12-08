# 🌦️ Weather & AQI Logger

Automated Weather Logger. Logs Temperature,Humidity,Wind speed, Pressure and Air Quality Every Hour.

- **Data source:** [Open-Meteo](https://open-meteo.com/)
- **Update frequency:** every hour, via .[cron-job](https://cron-job.org/)
- **Raw data:** [`data/weather_log.csv`](data/weather_log.csv)

## 📊 Current Conditions

<!-- DATA-START -->
**Last updated:** `2026-12-08 22:30:37 UTC`

| Metric | Value |
|---|---|
| 🌡️ Temperature | 13.5 °C |
| 💧 Humidity | 68 % |
| 🌧️ Rain (last hr) | 0.0 mm |
| 💨 Wind Speed | 11.3 km/h |
| 🧭 Wind Direction | 317° |
| 🔵 Pressure | 988.1 hPa |
| 🌫️ AQI (US) | 111 — Unhealthy for Sensitive Groups 🟠 |
| PM2.5 | 40.0 µg/m³ |
| PM10 | 40.7 µg/m³ |

<details><summary>Last 24 readings</summary>

| Time (UTC) | Temp °C | Rain mm | AQI | Wind km/h | Humidity % |
|---|---|---|---|---|---|
| 2026-12-08 22:30:37 | 13.5 | 0.0 | 111 | 11.3 | 68 |
| 2026-12-08 20:30:35 | 14.1 | 0.0 | 118 | 10.8 | 67 |
| 2026-12-08 19:30:41 | 14.3 | 0.0 | 117 | 10.4 | 67 |
| 2026-12-08 18:30:42 | 13.8 | 0.0 | 117 | 8.9 | 67 |
| 2026-12-08 17:30:46 | 14.3 | 0.0 | 116 | 8.2 | 64 |
| 2026-12-08 16:30:43 | 15.5 | 0.0 | 114 | 7.6 | 59 |
| 2026-12-08 15:30:35 | 16.8 | 0.0 | 113 | 7.9 | 54 |
| 2026-12-08 14:30:37 | 16.9 | 0.0 | 112 | 8.7 | 53 |
| 2026-12-08 13:30:40 | 16.8 | 0.0 | 110 | 10.0 | 53 |
| 2026-12-08 12:30:37 | 18.3 | 0.0 | 109 | 11.0 | 50 |
| 2026-12-08 11:30:37 | 18.9 | 0.0 | 110 | 10.9 | 51 |
| 2026-12-08 10:30:44 | 20.5 | 0.0 | 111 | 12.5 | 45 |
| 2026-12-08 09:30:36 | 21.3 | 0.0 | 113 | 13.6 | 41 |
| 2026-12-08 08:30:35 | 21.4 | 0.0 | 115 | 14.1 | 41 |
| 2026-12-08 07:30:40 | 21.0 | 0.0 | 118 | 13.8 | 42 |
| 2026-12-08 06:30:37 | 20.4 | 0.0 | 121 | 12.2 | 43 |
| 2026-12-08 05:30:38 | 18.8 | 0.0 | 124 | 11.8 | 48 |
| 2026-12-08 04:30:35 | 17.0 | 0.0 | 127 | 11.6 | 53 |
| 2026-12-08 03:30:39 | 15.0 | 0.0 | 130 | 11.4 | 59 |
| 2026-12-08 02:30:40 | 13.2 | 0.0 | 133 | 11.5 | 62 |
| 2026-12-08 01:30:34 | 12.5 | 0.0 | 136 | 11.9 | 61 |
| 2026-12-08 00:30:35 | 13.0 | 0.0 | 139 | 12.1 | 56 |
| 2026-12-07 23:30:40 | 13.3 | 0.0 | 142 | 13.3 | 57 |
| 2026-12-07 22:30:34 | 13.5 | 0.0 | 145 | 13.5 | 59 |

</details>
<!-- DATA-END -->

## 📈 Full-Day Trend

Every logged metric for yesterday (the last fully completed day, midnight-to-midnight IST), normalized to its own range so temperature, AQI, humidity, and the rest can be compared by shape on one chart. Only changes once a day, when a new day rolls over.

![Full-day trend chart](data/day_chart.png)

## 🗂️ Chart History

Every day's full-day trend chart, newest first. No retention limit — this grows forever.

<!-- HISTORY-START -->
<details><summary>Last 124 day(s)</summary>

**2026-12-08**
![2026-12-08 trend](data/chart-history/2026-12-08.png)

**2026-12-07**
![2026-12-07 trend](data/chart-history/2026-12-07.png)

**2026-12-06**
![2026-12-06 trend](data/chart-history/2026-12-06.png)

**2026-12-05**
![2026-12-05 trend](data/chart-history/2026-12-05.png)

**2026-12-04**
![2026-12-04 trend](data/chart-history/2026-12-04.png)

**2026-12-03**
![2026-12-03 trend](data/chart-history/2026-12-03.png)

**2026-12-02**
![2026-12-02 trend](data/chart-history/2026-12-02.png)

**2026-12-01**
![2026-12-01 trend](data/chart-history/2026-12-01.png)

**2026-11-30**
![2026-11-30 trend](data/chart-history/2026-11-30.png)

**2026-11-29**
![2026-11-29 trend](data/chart-history/2026-11-29.png)

**2026-11-28**
![2026-11-28 trend](data/chart-history/2026-11-28.png)

**2026-11-27**
![2026-11-27 trend](data/chart-history/2026-11-27.png)

**2026-11-26**
![2026-11-26 trend](data/chart-history/2026-11-26.png)

**2026-11-25**
![2026-11-25 trend](data/chart-history/2026-11-25.png)

**2026-11-24**
![2026-11-24 trend](data/chart-history/2026-11-24.png)

**2026-11-23**
![2026-11-23 trend](data/chart-history/2026-11-23.png)

**2026-11-22**
![2026-11-22 trend](data/chart-history/2026-11-22.png)

**2026-11-21**
![2026-11-21 trend](data/chart-history/2026-11-21.png)

**2026-11-20**
![2026-11-20 trend](data/chart-history/2026-11-20.png)

**2026-11-19**
![2026-11-19 trend](data/chart-history/2026-11-19.png)

**2026-11-18**
![2026-11-18 trend](data/chart-history/2026-11-18.png)

**2026-11-17**
![2026-11-17 trend](data/chart-history/2026-11-17.png)

**2026-11-16**
![2026-11-16 trend](data/chart-history/2026-11-16.png)

**2026-11-15**
![2026-11-15 trend](data/chart-history/2026-11-15.png)

**2026-11-14**
![2026-11-14 trend](data/chart-history/2026-11-14.png)

**2026-11-13**
![2026-11-13 trend](data/chart-history/2026-11-13.png)

**2026-11-12**
![2026-11-12 trend](data/chart-history/2026-11-12.png)

**2026-11-11**
![2026-11-11 trend](data/chart-history/2026-11-11.png)

**2026-11-10**
![2026-11-10 trend](data/chart-history/2026-11-10.png)

**2026-11-09**
![2026-11-09 trend](data/chart-history/2026-11-09.png)

**2026-11-08**
![2026-11-08 trend](data/chart-history/2026-11-08.png)

**2026-11-07**
![2026-11-07 trend](data/chart-history/2026-11-07.png)

**2026-11-06**
![2026-11-06 trend](data/chart-history/2026-11-06.png)

**2026-11-05**
![2026-11-05 trend](data/chart-history/2026-11-05.png)

**2026-11-04**
![2026-11-04 trend](data/chart-history/2026-11-04.png)

**2026-11-03**
![2026-11-03 trend](data/chart-history/2026-11-03.png)

**2026-11-02**
![2026-11-02 trend](data/chart-history/2026-11-02.png)

**2026-11-01**
![2026-11-01 trend](data/chart-history/2026-11-01.png)

**2026-10-31**
![2026-10-31 trend](data/chart-history/2026-10-31.png)

**2026-10-30**
![2026-10-30 trend](data/chart-history/2026-10-30.png)

**2026-10-29**
![2026-10-29 trend](data/chart-history/2026-10-29.png)

**2026-10-28**
![2026-10-28 trend](data/chart-history/2026-10-28.png)

**2026-10-27**
![2026-10-27 trend](data/chart-history/2026-10-27.png)

**2026-10-26**
![2026-10-26 trend](data/chart-history/2026-10-26.png)

**2026-10-25**
![2026-10-25 trend](data/chart-history/2026-10-25.png)

**2026-10-24**
![2026-10-24 trend](data/chart-history/2026-10-24.png)

**2026-10-23**
![2026-10-23 trend](data/chart-history/2026-10-23.png)

**2026-10-22**
![2026-10-22 trend](data/chart-history/2026-10-22.png)

**2026-10-21**
![2026-10-21 trend](data/chart-history/2026-10-21.png)

**2026-10-20**
![2026-10-20 trend](data/chart-history/2026-10-20.png)

**2026-10-19**
![2026-10-19 trend](data/chart-history/2026-10-19.png)

**2026-10-18**
![2026-10-18 trend](data/chart-history/2026-10-18.png)

**2026-10-17**
![2026-10-17 trend](data/chart-history/2026-10-17.png)

**2026-10-16**
![2026-10-16 trend](data/chart-history/2026-10-16.png)

**2026-10-15**
![2026-10-15 trend](data/chart-history/2026-10-15.png)

**2026-10-14**
![2026-10-14 trend](data/chart-history/2026-10-14.png)

**2026-10-13**
![2026-10-13 trend](data/chart-history/2026-10-13.png)

**2026-10-12**
![2026-10-12 trend](data/chart-history/2026-10-12.png)

**2026-10-11**
![2026-10-11 trend](data/chart-history/2026-10-11.png)

**2026-10-10**
![2026-10-10 trend](data/chart-history/2026-10-10.png)

**2026-10-09**
![2026-10-09 trend](data/chart-history/2026-10-09.png)

**2026-10-08**
![2026-10-08 trend](data/chart-history/2026-10-08.png)

**2026-10-07**
![2026-10-07 trend](data/chart-history/2026-10-07.png)

**2026-10-06**
![2026-10-06 trend](data/chart-history/2026-10-06.png)

**2026-10-05**
![2026-10-05 trend](data/chart-history/2026-10-05.png)

**2026-10-04**
![2026-10-04 trend](data/chart-history/2026-10-04.png)

**2026-10-03**
![2026-10-03 trend](data/chart-history/2026-10-03.png)

**2026-10-02**
![2026-10-02 trend](data/chart-history/2026-10-02.png)

**2026-10-01**
![2026-10-01 trend](data/chart-history/2026-10-01.png)

**2026-09-30**
![2026-09-30 trend](data/chart-history/2026-09-30.png)

**2026-09-29**
![2026-09-29 trend](data/chart-history/2026-09-29.png)

**2026-09-28**
![2026-09-28 trend](data/chart-history/2026-09-28.png)

**2026-09-27**
![2026-09-27 trend](data/chart-history/2026-09-27.png)

**2026-09-26**
![2026-09-26 trend](data/chart-history/2026-09-26.png)

**2026-09-25**
![2026-09-25 trend](data/chart-history/2026-09-25.png)

**2026-09-24**
![2026-09-24 trend](data/chart-history/2026-09-24.png)

**2026-09-23**
![2026-09-23 trend](data/chart-history/2026-09-23.png)

**2026-09-22**
![2026-09-22 trend](data/chart-history/2026-09-22.png)

**2026-09-21**
![2026-09-21 trend](data/chart-history/2026-09-21.png)

**2026-09-20**
![2026-09-20 trend](data/chart-history/2026-09-20.png)

**2026-09-19**
![2026-09-19 trend](data/chart-history/2026-09-19.png)

**2026-09-18**
![2026-09-18 trend](data/chart-history/2026-09-18.png)

**2026-09-17**
![2026-09-17 trend](data/chart-history/2026-09-17.png)

**2026-09-16**
![2026-09-16 trend](data/chart-history/2026-09-16.png)

**2026-09-15**
![2026-09-15 trend](data/chart-history/2026-09-15.png)

**2026-09-14**
![2026-09-14 trend](data/chart-history/2026-09-14.png)

**2026-09-13**
![2026-09-13 trend](data/chart-history/2026-09-13.png)

**2026-09-12**
![2026-09-12 trend](data/chart-history/2026-09-12.png)

**2026-09-11**
![2026-09-11 trend](data/chart-history/2026-09-11.png)

**2026-09-10**
![2026-09-10 trend](data/chart-history/2026-09-10.png)

**2026-09-09**
![2026-09-09 trend](data/chart-history/2026-09-09.png)

**2026-09-08**
![2026-09-08 trend](data/chart-history/2026-09-08.png)

**2026-09-07**
![2026-09-07 trend](data/chart-history/2026-09-07.png)

**2026-09-06**
![2026-09-06 trend](data/chart-history/2026-09-06.png)

**2026-09-05**
![2026-09-05 trend](data/chart-history/2026-09-05.png)

**2026-09-04**
![2026-09-04 trend](data/chart-history/2026-09-04.png)

**2026-09-03**
![2026-09-03 trend](data/chart-history/2026-09-03.png)

**2026-09-02**
![2026-09-02 trend](data/chart-history/2026-09-02.png)

**2026-09-01**
![2026-09-01 trend](data/chart-history/2026-09-01.png)

**2026-08-31**
![2026-08-31 trend](data/chart-history/2026-08-31.png)

**2026-08-30**
![2026-08-30 trend](data/chart-history/2026-08-30.png)

**2026-08-29**
![2026-08-29 trend](data/chart-history/2026-08-29.png)

**2026-08-28**
![2026-08-28 trend](data/chart-history/2026-08-28.png)

**2026-08-27**
![2026-08-27 trend](data/chart-history/2026-08-27.png)

**2026-08-26**
![2026-08-26 trend](data/chart-history/2026-08-26.png)

**2026-08-25**
![2026-08-25 trend](data/chart-history/2026-08-25.png)

**2026-08-24**
![2026-08-24 trend](data/chart-history/2026-08-24.png)

**2026-08-23**
![2026-08-23 trend](data/chart-history/2026-08-23.png)

**2026-08-22**
![2026-08-22 trend](data/chart-history/2026-08-22.png)

**2026-08-21**
![2026-08-21 trend](data/chart-history/2026-08-21.png)

**2026-08-20**
![2026-08-20 trend](data/chart-history/2026-08-20.png)

**2026-08-19**
![2026-08-19 trend](data/chart-history/2026-08-19.png)

**2026-08-18**
![2026-08-18 trend](data/chart-history/2026-08-18.png)

**2026-08-17**
![2026-08-17 trend](data/chart-history/2026-08-17.png)

**2026-08-16**
![2026-08-16 trend](data/chart-history/2026-08-16.png)

**2026-08-15**
![2026-08-15 trend](data/chart-history/2026-08-15.png)

**2026-08-14**
![2026-08-14 trend](data/chart-history/2026-08-14.png)

**2026-08-13**
![2026-08-13 trend](data/chart-history/2026-08-13.png)

**2026-08-12**
![2026-08-12 trend](data/chart-history/2026-08-12.png)

**2026-08-11**
![2026-08-11 trend](data/chart-history/2026-08-11.png)

**2026-08-10**
![2026-08-10 trend](data/chart-history/2026-08-10.png)

**2026-08-09**
![2026-08-09 trend](data/chart-history/2026-08-09.png)

**2026-08-08**
![2026-08-08 trend](data/chart-history/2026-08-08.png)

**2026-08-07**
![2026-08-07 trend](data/chart-history/2026-08-07.png)

</details>
<!-- HISTORY-END -->

## 📁 Repo structure

```
weather-logger/
├── .github/workflows/update-weather.yml
├── data/weather_log.csv
├── data/day_chart.png
├── data/chart-history/        # every day, unlimited, e.g. 2026-08-08.png
├── scripts/fetch_weather.py
├── scripts/update_readme.py
├── scripts/generate_chart.py
├── scripts/backfill_chart_history.py
├── README.md
└── requirements.txt
```

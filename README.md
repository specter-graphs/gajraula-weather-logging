# 🌦️ Weather & AQI Logger

Automated Weather Logger. Logs Temperature,Humidity,Wind speed, Pressure and Air Quality Every Hour.

- **Data source:** [Open-Meteo](https://open-meteo.com/)
- **Update frequency:** every hour, via .[cron-job](https://cron-job.org/)
- **Raw data:** [`data/weather_log.csv`](data/weather_log.csv)

## 📊 Current Conditions

<!-- DATA-START -->
**Last updated:** `2026-12-23 20:30:34 UTC`

| Metric | Value |
|---|---|
| 🌡️ Temperature | 13.1 °C |
| 💧 Humidity | 96 % |
| 🌧️ Rain (last hr) | 0.0 mm |
| 💨 Wind Speed | 5.6 km/h |
| 🧭 Wind Direction | 65° |
| 🔵 Pressure | 992.2 hPa |
| 🌫️ AQI (US) | 294 — Very Unhealthy 🟣 |
| PM2.5 | 247.7 µg/m³ |
| PM10 | 265.4 µg/m³ |

<details><summary>Last 24 readings</summary>

| Time (UTC) | Temp °C | Rain mm | AQI | Wind km/h | Humidity % |
|---|---|---|---|---|---|
| 2026-12-23 20:30:34 | 13.1 | 0.0 | 294 | 5.6 | 96 |
| 2026-12-23 19:30:29 | 13.1 | 0.0 | 295 | 6.1 | 96 |
| 2026-12-23 18:30:29 | 13.4 | 0.0 | 296 | 6.4 | 95 |
| 2026-12-23 17:30:29 | 13.9 | 0.0 | 295 | 6.6 | 94 |
| 2026-12-23 16:30:34 | 14.3 | 0.0 | 294 | 6.4 | 93 |
| 2026-12-23 15:30:35 | 14.5 | 0.0 | 294 | 6.0 | 93 |
| 2026-12-23 14:30:51 | 15.0 | 0.0 | 294 | 5.5 | 92 |
| 2026-12-23 13:30:41 | 15.8 | 0.0 | 294 | 4.2 | 91 |
| 2026-12-23 12:30:38 | 17.0 | 0.0 | 294 | 1.9 | 86 |
| 2026-12-23 11:30:34 | 18.9 | 0.0 | 293 | 2.2 | 83 |
| 2026-12-23 10:30:47 | 20.8 | 0.0 | 292 | 3.3 | 73 |
| 2026-12-23 09:30:34 | 21.5 | 0.0 | 291 | 4.5 | 65 |
| 2026-12-23 08:30:36 | 21.3 | 0.0 | 290 | 5.3 | 67 |
| 2026-12-23 07:30:47 | 20.5 | 0.0 | 289 | 5.8 | 71 |
| 2026-12-23 06:30:34 | 19.6 | 0.0 | 289 | 6.8 | 75 |
| 2026-12-23 05:30:31 | 17.6 | 0.0 | 289 | 6.5 | 83 |
| 2026-12-23 04:30:33 | 15.4 | 0.0 | 290 | 7.0 | 90 |
| 2026-12-23 03:30:33 | 13.7 | 0.0 | 289 | 6.6 | 95 |
| 2026-12-23 02:30:36 | 12.2 | 0.0 | 289 | 6.5 | 98 |
| 2026-12-23 01:30:36 | 11.5 | 0.0 | 288 | 6.4 | 99 |
| 2026-12-23 00:30:33 | 11.3 | 0.0 | 287 | 5.0 | 100 |
| 2026-12-22 23:30:35 | 11.5 | 0.0 | 287 | 5.0 | 100 |
| 2026-12-22 22:30:36 | 11.8 | 0.0 | 286 | 4.9 | 100 |
| 2026-12-22 21:30:37 | 11.5 | 0.0 | 270 | 5.2 | 100 |

</details>
<!-- DATA-END -->

## 📈 Full-Day Trend

Every logged metric for yesterday (the last fully completed day, midnight-to-midnight IST), normalized to its own range so temperature, AQI, humidity, and the rest can be compared by shape on one chart. Only changes once a day, when a new day rolls over.

![Full-day trend chart](data/day_chart.png)

## 🗂️ Chart History

Every day's full-day trend chart, newest first. No retention limit — this grows forever.

<!-- HISTORY-START -->
<details><summary>Last 139 day(s)</summary>

**2026-12-23**
![2026-12-23 trend](data/chart-history/2026-12-23.png)

**2026-12-22**
![2026-12-22 trend](data/chart-history/2026-12-22.png)

**2026-12-21**
![2026-12-21 trend](data/chart-history/2026-12-21.png)

**2026-12-20**
![2026-12-20 trend](data/chart-history/2026-12-20.png)

**2026-12-19**
![2026-12-19 trend](data/chart-history/2026-12-19.png)

**2026-12-18**
![2026-12-18 trend](data/chart-history/2026-12-18.png)

**2026-12-17**
![2026-12-17 trend](data/chart-history/2026-12-17.png)

**2026-12-16**
![2026-12-16 trend](data/chart-history/2026-12-16.png)

**2026-12-15**
![2026-12-15 trend](data/chart-history/2026-12-15.png)

**2026-12-14**
![2026-12-14 trend](data/chart-history/2026-12-14.png)

**2026-12-13**
![2026-12-13 trend](data/chart-history/2026-12-13.png)

**2026-12-12**
![2026-12-12 trend](data/chart-history/2026-12-12.png)

**2026-12-11**
![2026-12-11 trend](data/chart-history/2026-12-11.png)

**2026-12-10**
![2026-12-10 trend](data/chart-history/2026-12-10.png)

**2026-12-09**
![2026-12-09 trend](data/chart-history/2026-12-09.png)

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

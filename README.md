# 🌦️ Weather & AQI Logger

Automated Weather Logger. Logs Temperature,Humidity,Wind speed, Pressure and Air Quality Every Hour.

- **Data source:** [Open-Meteo](https://open-meteo.com/)
- **Update frequency:** every hour, via .[cron-job](https://cron-job.org/)
- **Raw data:** [`data/weather_log.csv`](data/weather_log.csv)

## 📊 Current Conditions

<!-- DATA-START -->
**Last updated:** `2027-01-01 18:30:27 UTC`

| Metric | Value |
|---|---|
| 🌡️ Temperature | 10.3 °C |
| 💧 Humidity | 91 % |
| 🌧️ Rain (last hr) | 0.0 mm |
| 💨 Wind Speed | 10.1 km/h |
| 🧭 Wind Direction | 301° |
| 🔵 Pressure | 992.9 hPa |
| 🌫️ AQI (US) | 166 — Unhealthy 🔴 |
| PM2.5 | 83.4 µg/m³ |
| PM10 | 83.8 µg/m³ |

<details><summary>Last 24 readings</summary>

| Time (UTC) | Temp °C | Rain mm | AQI | Wind km/h | Humidity % |
|---|---|---|---|---|---|
| 2027-01-01 18:30:27 | 10.3 | 0.0 | 166 | 10.1 | 91 |
| 2027-01-01 17:30:26 | 10.8 | 0.0 | 166 | 10.4 | 88 |
| 2027-01-01 16:30:27 | 11.4 | 0.0 | 166 | 11.0 | 84 |
| 2027-01-01 15:30:39 | 11.9 | 0.0 | 166 | 11.5 | 81 |
| 2027-01-01 14:30:30 | 12.6 | 0.0 | 166 | 11.6 | 76 |
| 2027-01-01 13:30:25 | 13.5 | 0.0 | 166 | 11.8 | 72 |
| 2027-01-01 12:30:46 | 14.0 | 0.0 | 166 | 10.5 | 68 |
| 2027-01-01 11:30:30 | 15.9 | 0.0 | 167 | 10.5 | 63 |
| 2027-01-01 10:30:33 | 18.0 | 0.0 | 167 | 12.4 | 56 |
| 2027-01-01 09:30:49 | 18.8 | 0.0 | 167 | 13.7 | 52 |
| 2027-01-01 08:30:27 | 18.7 | 0.0 | 168 | 12.4 | 53 |
| 2027-01-01 07:30:30 | 17.8 | 0.0 | 168 | 11.8 | 55 |
| 2027-01-01 06:30:31 | 16.6 | 0.0 | 167 | 11.9 | 59 |
| 2027-01-01 05:30:27 | 14.7 | 0.0 | 167 | 11.3 | 65 |
| 2027-01-01 04:30:27 | 12.5 | 0.0 | 167 | 10.8 | 71 |
| 2027-01-01 03:30:29 | 10.2 | 0.0 | 167 | 11.8 | 79 |
| 2027-01-01 02:30:31 | 8.3 | 0.0 | 166 | 12.8 | 87 |
| 2027-01-01 01:30:36 | 7.6 | 0.0 | 166 | 11.6 | 91 |
| 2027-01-01 00:30:28 | 7.8 | 0.0 | 166 | 11.5 | 91 |
| 2026-12-31 23:30:43 | 8.3 | 0.0 | 165 | 11.8 | 90 |
| 2026-12-31 21:30:29 | 8.6 | 0.0 | 166 | 10.5 | 90 |
| 2026-12-31 20:30:28 | 8.9 | 0.0 | 165 | 10.2 | 89 |
| 2026-12-31 19:30:30 | 9.3 | 0.0 | 165 | 10.1 | 87 |
| 2026-12-31 18:30:33 | 9.9 | 0.0 | 164 | 9.4 | 88 |

</details>
<!-- DATA-END -->

## 📈 Full-Day Trend

Every logged metric for yesterday (the last fully completed day, midnight-to-midnight IST), normalized to its own range so temperature, AQI, humidity, and the rest can be compared by shape on one chart. Only changes once a day, when a new day rolls over.

![Full-day trend chart](data/day_chart.png)

## 🗂️ Chart History

Every day's full-day trend chart, newest first. No retention limit — this grows forever.

<!-- HISTORY-START -->
<details><summary>Last 148 day(s)</summary>

**2027-01-01**
![2027-01-01 trend](data/chart-history/2027-01-01.png)

**2026-12-31**
![2026-12-31 trend](data/chart-history/2026-12-31.png)

**2026-12-30**
![2026-12-30 trend](data/chart-history/2026-12-30.png)

**2026-12-29**
![2026-12-29 trend](data/chart-history/2026-12-29.png)

**2026-12-28**
![2026-12-28 trend](data/chart-history/2026-12-28.png)

**2026-12-27**
![2026-12-27 trend](data/chart-history/2026-12-27.png)

**2026-12-26**
![2026-12-26 trend](data/chart-history/2026-12-26.png)

**2026-12-25**
![2026-12-25 trend](data/chart-history/2026-12-25.png)

**2026-12-24**
![2026-12-24 trend](data/chart-history/2026-12-24.png)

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

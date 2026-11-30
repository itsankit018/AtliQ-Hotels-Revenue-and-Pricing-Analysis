# StayWise-Hospitality-Analytics-PowerBI

## Business Problem

A hotel chain operating 25 properties across Mumbai, Bangalore, Hyderabad, and Delhi was facing declining revenue and uneven occupancy across its hotels. Management lacked clear visibility into whether the revenue drop was caused by empty rooms, low room pricing, poor guest ratings, or weak booking channels—and needed a clear view of which properties, room categories, and days of the week required immediate action.

<hr> 

## Project Background

This project analyzes hotel revenue and occupancy performance across 25 properties by looking at key factors across cities, room categories, booking platforms, and day types (weekdays vs. weekends). The analysis helps pinpoint why certain properties are losing revenue and supports practical pricing and occupancy recovery strategies.

Insights and recommendations are provided on the following key areas:

- **City & Property Performance:** Evaluated revenue, occupancy, ADR, and guest ratings across 4 cities and 25 hotels to identify top performers and underperforming properties.

- **Booking & Day-Type Trends:** Analyzed weekly occupancy patterns and weekday vs. weekend behavior to uncover mid-month slumps and per-room revenue gaps.

- **Room Category & Platform Analysis:** Examined booking share and revenue across room types (`RT1`–`RT4`) and booking channels to spot pricing opportunities and reduce third-party OTA dependency.

<hr>

### Data Modeling & Table Relationships

![image alt](https://github.com/itsankit018/StayWise-Hospitality-Analytics-PowerBI/blob/8fd271b526d390bcfafe221954e981ef3691f5db/Data%20Modeling.png)

<hr>

### Home: 

![image alt](https://github.com/itsankit018/StayWise-Hospitality-Analytics-PowerBI/blob/ba106b42ff418fd15cba0ee16359dfc7c4672cdf/Home.png)

<hr>

### Dashboard:
![image alt](https://github.com/itsankit018/StayWise-Hospitality-Analytics-PowerBI/blob/eba6796db3422bf9100e368896c1feed873d7417/Chart08.png)

<hr>

### Chart 1: City-Level Performance (Revenue, Occupancy % & Rating)

![image alt](https://github.com/itsankit018/StayWise-Hospitality-Analytics-PowerBI/blob/0db0527fb9f12db52c689c4ed21b8bb2a5a9a84d/Chart01.png)

**What we found:**

**May:** Mumbai and Bangalore led total revenue, while Hyderabad (`0.11bn`) and Delhi (`0.10bn`) stayed at the bottom. Even with the lowest revenue, Delhi recorded the highest occupancy (`61.02%`) and best average rating (`3.8`), whereas Bangalore had the lowest rating (`3.4`). Across booking channels, Mumbai led on every platform—especially MakeYourTrip (`134M`) and Others (`0.27bn`)—while Delhi ranked last across all of them, including Direct Offline (`15M`).

**July:** City rankings stayed almost unchanged, with Mumbai (`0.22bn`) and Bangalore (`0.14bn`) leading, and Hyderabad (`0.11bn`) and Delhi (`0.10bn`) trailing[city: 5]. Delhi again topped occupancy (`60.13%`) ahead of Hyderabad (`57.57%`), Mumbai (`57.55%`), and Bangalore (`55.33%`), while overall occupancy dipped by roughly `1%` to `57.45%`[city: 5, 6].

#### **Custom Tooltip Deep-Dive (Brand Performance Across Cities)**

**Atliq Bay:** Led strongly in **Bangalore** (`66.73%` occupancy, `949K` RevPAR) while **Hyderabad** maintained high occupancy (`65%–66%`) but posted low RevPAR due to a low ADR (`8.6K–9.4K`), with **Mumbai** (`[Occupancy%]`, `[ADR]`, `[RevPAR]`) and **Delhi** (`[Occupancy%]`, `[ADR]`, `[RevPAR]`) rounding out the brand's footprint.

**Atliq Blu:** Performed strongest in **Mumbai** (`66.28%` occupancy, `14K` ADR, `945.25K` RevPAR) and **Delhi** (`65.78%` occupancy, `13K` ADR, `862.62K` RevPAR). **Hyderabad** matched their occupancy (`65.60%`) but posted the lowest RevPAR (`569.29K`) due to a `9K` ADR, while **Bangalore** held a `13K` ADR but lagged in RevPAR (`677.85K`) because occupancy fell to `53.29%`[cite: 1].

**Atliq City:** **Bangalore** led with `898.95K` RevPAR (`65.65%` occupancy, `14K` ADR), ahead of **Mumbai** (`777.63K` RevPAR), where low occupancy (`53.14%`) held back a strong `15K` ADR. **Delhi** (`628.51K` RevPAR, `53.70%` occupancy, `12K` ADR) and **Hyderabad** (`608.37K` RevPAR, `66.19%` occupancy, `9K` ADR) trailed behind.

**Atliq Exotica:** Dominated in **Mumbai** with `1.04M` RevPAR (`66.00%` occupancy, `16K` ADR), while **Bangalore** dropped to `698.77K` RevPAR due to weak occupancy (`53.83%` at `13K` ADR) and **Hyderabad** hit a low of `406.28K` RevPAR from both poor occupancy (`44.63%`) and a `9K` ADR.

**Atliq Grands:** **Mumbai** (`796.36K` RevPAR, `53.67%` occupancy, `15K` ADR) and **Delhi** (`753.79K` RevPAR, `65.91%` occupancy, `11K` ADR) led the brand, with clear upside if Mumbai lifts occupancy and Delhi nudges up ADR. **Bangalore** (`553.58K` RevPAR, `44.40%` occupancy, `12K` ADR) and **Hyderabad** (`552.40K` RevPAR, `53.45%` occupancy, `10K` ADR) underperformed on both fronts.

**Atliq Palace:** Achieved its highest return in **Mumbai** (`1.06M` RevPAR, `66.23%` occupancy, `16K` ADR), followed by **Delhi** (`828.09K` RevPAR), where strong occupancy (`66.40%`) was capped by a `12K` ADR. **Bangalore** (`667.83K` RevPAR, `53.49%` occupancy, `13K` ADR) suffered from low occupancy, and **Hyderabad** (`502.45K` RevPAR, `52.98%` occupancy, `9K` ADR) lagged on both occupancy and pricing.

**Atliq Seasons:** Operating exclusively in **Mumbai**, it carried the highest ADR across all properties (`17K`), yet generated only `740.98K` RevPAR because occupancy sat at `44.62%`—making occupancy recovery its single biggest growth lever.

**Why it matters:**
Delhi consistently fills the most rooms and keeps guests happiest in both months, yet brings in the least revenue on every platform—showing that its low revenue comes from lower room rates (ADR) rather than weak demand.

<hr>

### Chart 2: Occupancy % by Week No and Day Type (Weekday vs. Weekend)

![image alt](https://github.com/itsankit018/StayWise-Hospitality-Analytics-PowerBI/blob/eba6796db3422bf9100e368896c1feed873d7417/Chart02.png)

**What we found:**

**May:** Weekends consistently beat weekdays across every week. In Week 19, weekend occupancy hit `67.01%` while weekdays trailed at `59.94%`. Occupancy dropped sharply in Week 21 (`55.36%` on weekends and `49.39%` on weekdays), bounced back in Week 22 (`67.19%` weekends, `59.63%` weekdays), and dipped again on weekdays in Week 23 (`52.52%`).

**July:** A similar mid-month slump appeared in Weeks 30 and 31, where weekend occupancy fell to around `55%` and weekday occupancy dropped to `49%`[cite: 4, 5]. Performance recovered strongly in Week 32, climbing back to `65.31%`[cite: 4, 5].

**Why it matters:**
Weekdays lag behind weekends by `7%–11%` every week, and mid-month weeks (Weeks 21, 30, and 31) consistently pull weekday occupancy below `50%`[cite: 4, 5]—highlighting a clear opportunity for targeted mid-week and corporate booking offers.

<hr>

### Chart 3: Weekday vs. Weekend Performance (Occupancy, ADR, Realisation, Revenue & RevPAR)

![image alt](https://github.com/itsankit018/StayWise-Hospitality-Analytics-PowerBI/blob/eba6796db3422bf9100e368896c1feed873d7417/Chart03.png)

**What we found:**

**May:** Weekends outperformed weekdays across every per-room metric—occupancy jumped from `56.63%` to `64.07%`, ADR edged up from `12.68K` to `12.70K`, and Realisation rose from `69.8%` to `70.0%`, lifting weekend **RevPAR by `13.38%`** (`813.75K` vs. `717.80K` on weekdays). Weekday total revenue (`417M`) looks higher than weekend revenue (`165M`) only because a week has 5 weekdays compared to just 2 weekend days.

**July:** After a dip across all metrics in June, July showed a steady recovery—especially on weekends, where total revenue jumped **`+22.42%`** compared to May (`202M` vs. `165M`), ADR rose to `12.78K`, and Realisation improved to `71.3%` (with occupancy at `62.42%` and RevPAR at `798.07K`). On weekdays, revenue (`371M` vs. `417M` in May) and occupancy (`55.09%`) dipped slightly, though ADR (`12.69K`) and Realisation (`70.2%`) held steady.

**Why it matters:**
Higher occupancy, ADR, and Realisation directly drive higher RevPAR, and weekends consistently deliver stronger per-room returns without needing price cuts—showing that lifting weekday occupancy (`55%–56%`) is the biggest lever to grow overall revenue.

<hr>

### Chart 4: Hotel Performance Summary (25 Properties Across 4 Cities)

![image alt](https://github.com/itsankit018/StayWise-Hospitality-Analytics-PowerBI/blob/eba6796db3422bf9100e368896c1feed873d7417/Chart04.png)
![image alt](https://github.com/itsankit018/StayWise-Hospitality-Analytics-PowerBI/blob/eba6796db3422bf9100e368896c1feed873d7417/Chart07.png)
**What we found:**

**Overall (`All Months`):** Out of 25 hotels, only 4 properties reached the **Excellent** performance tier—three in Mumbai led by **Atliq Exotica (`16559`)** (`118M` revenue, `1,064K` RevPAR, `4.32` rating) and **Atliq Palace (`17563`)** (`102M` revenue), along with one in Bangalore, **Atliq Bay (`19562`)** (`82M` revenue, `933K` RevPAR, `4.28` rating). Meanwhile, **Needs Attention** properties split into two distinct issues: Hyderabad hotels like **Atliq Bay (`18562`)** and **Atliq City (`18560`)** maintained strong occupancy (`65%–66%`) and high guest ratings (`4.25+`) but earned low revenue due to low room rates (ADR `8.6K–9.4K`), whereas properties like **Atliq Seasons (`17564`, Mumbai)** and **Atliq Exotica (`18559`, Hyderabad)** suffered from poor ratings (`2.29–2.36`) and occupancy below `45%`.

**City Filter (`Bangalore — May vs. July`):** Filtering specifically for Bangalore showed **Atliq Bay (`19562`)** leading the city in May (`28M` revenue, `949K` RevPAR, `66.73%` occupancy, `4.31` rating) and staying on top in July, while **Atliq Blu (`19561`)** held steady in the middle (`25M` in May, `24M` in July) and **Atliq Grands (`19558`)** lagged due to low ratings (`2.31`) and weak occupancy (`44%–45%`).

**Why it matters:**
Low-performing hotels do not share a single problem—high-occupancy, well-rated hotels in Hyderabad need gradual room rate (ADR) increases, while poorly rated properties like Atliq Seasons (`17564`) and Atliq Grands (`19558`) need immediate service and guest-experience fixes before raising prices.

<hr>

### Chart 5: Revenue and Occupancy % by Room ID (`RT1`–`RT4`)

![image alt](https://github.com/itsankit018/StayWise-Hospitality-Analytics-PowerBI/blob/eba6796db3422bf9100e368896c1feed873d7417/Chart05.png)

**What we found:**

**May:** `RT2` generated the highest revenue (`191M`) despite mid-level occupancy (`58.35%`), followed by `RT3` (`157M` revenue, `58.26%` occupancy). On the other hand, `RT4` had the highest occupancy (`59.88%`) but earned lower revenue (`128M`), while `RT1` brought in the least revenue (`105M`) at `58.48%` occupancy.

**July:** All four room categories saw roughly a `1%` drop in occupancy and a slight dip in revenue compared to May—`RT2` (`188M`, `57.12%`), `RT3` (`155M`, `57.28%`), `RT4` (`126M`, `58.82%`), and `RT1` (`104M`, `57.46%`). After the June dip, most categories recovered slightly in July, with `RT3` nudging just ahead of `RT2` in occupancy (`+0.16%`).

**Why it matters:**
`RT4` fills up fastest because of lower room rates, whereas `RT2` is our biggest revenue driver due to higher pricing (ADR)—so boosting occupancy in `RT2` and `RT3` will grow total revenue much faster than discounting `RT4`.

<hr>

### Chart 6: Booking % by Platform

![image alt](https://github.com/itsankit018/StayWise-Hospitality-Analytics-PowerBI/blob/eba6796db3422bf9100e368896c1feed873d7417/Chart06.png)

**What we found:**

**May & June:** Across all three months, booking shares barely shifted (moving by less than `0.3%`–`0.5%` between months). In May, **Others (`41.01%`)** and **MakeYourTrip (`19.97%`)** brought in over `60%` of all bookings, followed by **Logtrip (`10.97%`)**, **Direct Online (`9.83%`)**, **Tripster (`7.15%`)**, **Journey (`6.00%`)**, and **Direct Offline (`5.07%`)**. June followed the exact same pattern, with MakeYourTrip peaking slightly at `20.23%` and Others at `40.72%`.

**July:** Platform distribution stayed almost identical—**Others (`41.00%`)**, **MakeYourTrip (`19.77%`)**, **Logtrip (`10.99%`)**, **Direct Online (`10.17%`)**, **Tripster (`7.08%`)**, **Journey (`6.07%`)**, and **Direct Offline (`4.92%`)**.

**Why it matters:**
Over `60%` of bookings depend on third-party OTAs (Others and MakeYourTrip), while Direct Online (`~10%`) and Direct Offline (`~5%`) contribute the least—meaning there is a big opportunity to grow direct bookings through targeted offers (first-time guest discounts, festive deals, and loyalty perks) and reduce OTA commission costs.

<hr>

### Recommedation








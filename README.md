# AtliQ Hotels Revenue & Occupancy Analytics

## Business Problem

AtliQ Hotels runs 25 properties across Mumbai, Bangalore, Hyderabad, and Delhi, and its revenue and occupancy were slipping unevenly from hotel to hotel. The leadership team could not clearly tell what was driving the drop—empty rooms, low room rates, poor guest ratings, or heavy reliance on third-party booking sites—so they needed a simple way to see which hotels, room types, and days of the week needed attention first.

<hr>

## Project Background
This project looks at revenue and occupancy for all 25 properties, broken down by city, room category, booking platform and day type (weekday vs. weekend). The goal is to find out why some hotels are losing revenue and what can be done about it.

The analysis covers three areas:

1. **City and property performance:** revenue, occupancy, ADR and guest ratings across 4 cities and 25 hotels, to see who is doing well and who        isn't.
 
2. **Booking and day-type trends:** weekly occupancy and weekday vs. weekend behaviour, including the mid-month slump and the gap in per-room          revenue.
 
3. **Room category and platform analysis:** booking share and revenue across room types (RT1 to RT4) and booking channels, to spot pricing             opportunities and see how much the business depends on third-party OTAs.

<hr>

## 🛠️ Tech Stack

The dashboard was built using the following tools and technologies:
- 📊 **Power BI Desktop** – Main data visualization platform used for interactive revenue and pricing report creation.
- 📂 **Power Query** – Data transformation and cleaning layer used for reshaping raw hospitality booking and property datasets.
- 🧠 **DAX (Data Analysis Expressions)** – Used for hospitality KPI measures (`RevPAR`, `ADR`, `Occupancy %`, `Realisation %`, `Average LOS`), dynamic visuals, and conditional formatting logic.
- 📝 **Data Modeling (Star Schema)** – Established relationships across booking fact tables and property, room, city, and date dimension tables to enable cross-filtering and aggregation.

<hr>

### Data Modeling & Table Relationships

![image alt](https://github.com/itsankit018/StayWise-Hospitality-Analytics-PowerBI/blob/8fd271b526d390bcfafe221954e981ef3691f5db/Data%20Modeling.png)

<hr>

### Home

![image alt](https://github.com/itsankit018/StayWise-Hospitality-Analytics-PowerBI/blob/ba106b42ff418fd15cba0ee16359dfc7c4672cdf/Home.png)

<hr>

### Dashboard

![image alt](https://github.com/itsankit018/StayWise-Hospitality-Analytics-PowerBI/blob/eba6796db3422bf9100e368896c1feed873d7417/Chart08.png)

<hr>

### Chart 1: City-Level Performance (Revenue, Occupancy % and Rating)

![image alt](https://github.com/itsankit018/StayWise-Hospitality-Analytics-PowerBI/blob/0db0527fb9f12db52c689c4ed21b8bb2a5a9a84d/Chart01.png)

#### May
Mumbai and Bangalore brought in the most revenue, while Hyderabad (0.11bn) and Delhi (0.10bn) were at the bottom. Delhi is the interesting one: lowest revenue, but the highest occupancy (61.02%) and the best average rating (3.8). Bangalore had the lowest rating (3.4). Mumbai led on every booking platform, especially MakeYourTrip (134M) and Others (0.27bn), and Delhi was last on all of them, including Direct Offline (15M).

#### July
The ranking barely changed. Mumbai (0.22bn) and Bangalore (0.14bn) stayed on top, with Hyderabad (0.11bn) and Delhi (0.10bn) behind them. Delhi again had the highest occupancy (60.13%), followed by Hyderabad (57.57%), Mumbai (57.55%) and Bangalore (55.33%). Overall occupancy slipped by about 1% to 57.45%.

#### **Custom Tooltip Deep-Dive (Brand Performance Across Cities)**
  1. **Atliq Bay:** Strongest in Bangalore (66.73% occupancy, 949K RevPAR). Hyderabad had good occupancy (65-66%) but low RevPAR, because ADR was only   8.6K-9.4K.
  
  2. **Atliq Blu:** Best in Mumbai (66.28% occupancy, 14K ADR, 945.25K RevPAR) and Delhi (65.78%, 13K ADR, 862.62K RevPAR). Hyderabad matched          the occupancy (65.60%) but RevPAR was just 569.29K on a 9K ADR. Bangalore had a 13K ADR but occupancy of only 53.29%, so RevPAR stayed          at 677.85K.
  
  3. **Atliq City:** Bangalore led with 898.95K RevPAR (65.65% occupancy, 14K ADR). Mumbai had a strong 15K ADR but only 53.14% occupancy,             giving 777.63K. Delhi (628.51K, 53.70%, 12K ADR) and Hyderabad (608.37K, 66.19%, 9K ADR) were behind.
  
  4. **Atliq Exotica:** Best in Mumbai at 1.04M RevPAR (66.00% occupancy, 16K ADR). Bangalore dropped to 698.77K (53.83%, 13K ADR). Hyderabad          was the weakest at 406.28K, with low occupancy (44.63%) and a 9K ADR.
  
   5. **Atliq Grands:** Mumbai (796.36K RevPAR, 53.67% occupancy, 15K ADR) and Delhi (753.79K, 65.91%, 11K ADR) did best. Mumbai could gain             from higher occupancy and Delhi from a slightly higher ADR. Bangalore (553.58K, 44.40%, 12K ADR) and Hyderabad (552.40K, 53.45%, 10K            ADR) were weak on both occupancy and pricing.
  
   6. **Atliq Palace:** Highest in Mumbai at 1.06M RevPAR (66.23%, 16K ADR), then Delhi at 828.09K, where good occupancy (66.40%) is held back          by a 12K ADR. Bangalore (667.83K, 53.49%, 13K ADR) lost out on occupancy. Hyderabad (502.45K, 52.98%, 9K ADR) was low on both.
  
   7. **Atliq Seasons:** Only in Mumbai. It has the highest ADR of all properties (17K), but occupancy is just 44.62%, so RevPAR is 740.98K.            Filling more rooms is its biggest opportunity.

#### Takeaway

Delhi fills the most rooms and has the happiest guests in both months, yet it earns the least on every platform. So its problem is room rates, not demand.

<hr>

### Chart 2: Occupancy % by Week No and Day Type (Weekday vs. Weekend)

![image alt](https://github.com/itsankit018/StayWise-Hospitality-Analytics-PowerBI/blob/eba6796db3422bf9100e368896c1feed873d7417/Chart02.png)

#### May
Weekends beat weekdays in every week. In Week 19, weekend occupancy was 67.01% against 59.94% on weekdays. Week 21 saw a sharp drop (55.36% weekends, 49.39% weekdays). Week 22 bounced back (67.19% and 59.63%), and weekdays fell again in Week 23 to 52.52%.

#### July
The same mid-month slump showed up in Weeks 30 and 31, with weekends around 55% and weekdays around 49%. Week 32 recovered strongly, climbing back to 65.31%.

#### Takeaway

Weekdays trail weekends in every week, and in the slow weeks (21, 30 and 31) weekday occupancy drops below 50%. That is the clearest gap to go after with mid-week and corporate offers.

<hr>

### Chart 3: Weekday vs. Weekend Performance (Occupancy, ADR, Realisation, Revenue and RevPAR)

![image alt](https://github.com/itsankit018/StayWise-Hospitality-Analytics-PowerBI/blob/eba6796db3422bf9100e368896c1feed873d7417/Chart03.png)

#### May
Weekends did better on every per-room metric. Occupancy went from 56.63% to 64.07%, ADR from 12.68K to 12.70K, and Realisation from 69.8% to 70.0%. That makes weekend RevPAR 13.38% higher (813.75K vs. 717.80K). Weekday total revenue (417M) looks bigger than weekend revenue (165M), but that's only because there are 5 weekdays in a week and 2 weekend days.

#### July
After a dip in June, July was a steady recovery, mostly on weekends. Weekend revenue rose 22.42% over May (202M vs. 165M), with ADR at 12.78K, Realisation at 71.3%, occupancy at 62.42% and RevPAR at 798.07K. Weekdays slipped a little: revenue 371M (417M in May) and occupancy 55.09%, while ADR (12.69K) and Realisation (70.2%) stayed steady.

#### Takeaway

Weekends already earn more per room without any price cuts. The bigger opportunity is weekday occupancy, which sits at only 55-56%.

<hr>

### Chart 4: Hotel Performance Summary (25 Properties Across 4 Cities)

![image alt](https://github.com/itsankit018/StayWise-Hospitality-Analytics-PowerBI/blob/eba6796db3422bf9100e368896c1feed873d7417/Chart04.png)
![image alt](https://github.com/itsankit018/StayWise-Hospitality-Analytics-PowerBI/blob/eba6796db3422bf9100e368896c1feed873d7417/Chart07.png)

#### Overall (all months)
Only 4 of the 25 hotels reach the Excellent tier. Three are in Mumbai, led by Atliq Exotica (16559) with 118M revenue, 1,064K RevPAR and a 4.32 rating, and Atliq Palace (17563) with 102M revenue. The fourth is Atliq Bay (19562) in Bangalore, with 82M revenue, 933K RevPAR and a 4.28 rating.

The hotels that Need Attention have two different problems:

 Good demand, low rates: Hyderabad's Atliq Bay (18562) and Atliq City (18560) have strong occupancy (65-66%) and good ratings (4.25+), but earn  little because ADR is only 8.6K-9.4K.
 
 Poor guest experience: Atliq Seasons (17564, Mumbai) and Atliq Exotica (18559, Hyderabad) have ratings of 2.29-2.36 and occupancy below 45%.

#### Bangalore, May vs. July
Atliq Bay (19562) led the city in May (28M revenue, 949K RevPAR, 66.73% occupancy, 4.31 rating) and stayed on top in July. Atliq Blu (19561) held steady in the middle (25M in May, 24M in July). Atliq Grands (19558) lagged because of a low rating (2.31) and weak occupancy (44-45%).

#### Takeaway

The weak hotels don't all have the same problem. Well-rated Hyderabad hotels need gradual rate increases, while Atliq Seasons (17564) and Atliq Grands (19558) need service fixes before any price changes.

<hr>

### Chart 5: Revenue and Occupancy % by Room ID (RT1 to RT4)

![image alt](https://github.com/itsankit018/StayWise-Hospitality-Analytics-PowerBI/blob/eba6796db3422bf9100e368896c1feed873d7417/Chart05.png)

#### May
RT2 earned the most (191M) at mid-level occupancy (58.35%), followed by RT3 (157M, 58.26%). RT4 had the highest occupancy (59.88%) but only 128M in revenue, and RT1 earned the least (105M, 58.48%).

#### July
All four categories lost about 1% occupancy and a little revenue compared to May: RT2 (188M, 57.12%), RT3 (155M, 57.28%), RT4 (126M, 58.82%) and RT1 (104M, 57.46%). RT3 edged ahead of RT2 on occupancy by 0.16%.

#### Takeaway

RT4 fills up fastest because it is priced lower, while RT2 is the biggest earner because of its higher ADR. Raising occupancy in RT2 and RT3 will do more for revenue than discounting RT4.

<hr>

### Chart 6: Booking % by Platform

![image alt](https://github.com/itsankit018/StayWise-Hospitality-Analytics-PowerBI/blob/eba6796db3422bf9100e368896c1feed873d7417/Chart06.png)

#### May and June
Booking shares hardly moved between months (less than 0.5%). In May, Others (41.01%) and MakeYourTrip (19.97%) together made up over 60% of bookings, followed by Logtrip (10.97%), Direct Online (9.83%), Tripster (7.15%), Journey (6.00%) and Direct Offline (5.07%). June looked almost the same, with MakeYourTrip at 20.23% and Others at 40.72%.

#### July
Again almost identical: Others 41.00%, MakeYourTrip 19.77%, Logtrip 10.99%, Direct Online 10.17%, Tripster 7.08%, Journey 6.07% and Direct Offline 4.92%.

#### Takeaway

More than 60% of bookings come from third-party OTAs, while Direct Online (~10%) and Direct Offline (~5%) are the smallest channels. Direct offers like first-time guest discounts, festive deals and loyalty perks could bring in more direct bookings and cut commission costs.

<hr>

## Recommendations

These are the main actions I'd suggest for AtliQ Hotels, roughly in order of priority.

### 1. Adjust pricing market by market

| Market / Property | Occupancy | ADR | Suggested action |
|---|---|---|---|
| Delhi | ~60% | 11K-13K | Raise rates 5-10% gradually |
| Hyderabad (Atliq Blu, Atliq City) | 65-66% | 9K | Raise rates 5-10% gradually |
| Atliq Seasons | 44.62% | 17K | Fill rooms first, revisit price later |
| Atliq City, Mumbai | 53.14% | 15K | Fill rooms first, revisit price later |

Delhi and Hyderabad have strong demand but low rates, so there is room to grow RevPAR. Atliq Seasons and Atliq City Mumbai already charge high rates, so occupancy comes first there.

### 2. Fix service at the low-rated hotels

Atliq Seasons (17564) and Atliq Grands (19558) both have ratings below 2.5, along with weak occupancy and ADR. Housekeeping, staff behaviour and on-time service need attention first, along with replying to guest reviews. Rates should stay where they are until ratings are back above 3.5.

### 3. Encourage longer stays

Guests stay only 2.74 nights on average. Discounts for stays of 4+ nights and simple staycation packages could extend stays and raise revenue per booking.

### 4. Use dynamic pricing and fill the slow weeks

Weekends already earn 13.38% more RevPAR than weekdays, so prices should move up on peak weekends. In the slow mid-month weeks (21, 30 and 31), when weekday occupancy falls below 50%, targeted deals and corporate or small group events can help fill rooms.

### 5. Bring more bookings direct

Over 60% of bookings come through third-party platforms (Others 41%, MakeYourTrip ~20%). A simple loyalty program with member-only perks could pull repeat guests to book direct. Tie-ups with tour planners could also grow group bookings, which are only about 5% through Direct Offline today.

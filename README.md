# StayWise-Hospitality-Analytics-PowerBI
Analyzed 3 months of hotel booking data in Power BI to find out why revenue and occupancy were dropping across 25 properties.

### Insight 1A: City-Level Performance (`Filters: Date = May vs. July`, `Bookmark: Revenue & Occupancy % by City`)
* **What we found:**
  * **Revenue stays consistent across May and July:** In July (`573M` total revenue), **Mumbai (`0.22bn` / 220M)** and **Bangalore (`0.14bn` / 140M)** remained the top revenue-generating cities, while **Hyderabad (`0.11bn` / 110M)** and **Delhi (`0.10bn` / 100M)** stayed at the bottom—almost identical to May's ranking.
  * **Delhi leads occupancy but trails in revenue:** Just like in May (`61.02%`), **Delhi had the highest occupancy in July (`60.13%`)** and top customer ratings (`3.8`), ahead of Hyderabad (`57.57%`), Mumbai (`57.55%`), and Bangalore (`55.33%`).
  * **Slight occupancy dip from May to July:** Across all cities, occupancy edged down by about **1%** from May to July (overall July occupancy: `57.45%`, avg rating: `3.62`).
* **Why it matters:**
  * Delhi is doing great at filling rooms and keeping guests happy, yet brings in the least revenue in both May and July—confirming that Delhi's properties are priced much lower (lower ADR) than Mumbai and Bangalore.

### Insight 1B: City Performance by Booking Platform (`Filters: Date = May`, `Platform`)
* **What we found:**
  * **Mumbai leads across every single channel:** It generated the highest revenue on MakeYourTrip (`134M`), Tripster (`48M`), Journey (`40M`), Direct Offline (`33M`), and Others (`270M`).
  * **Delhi consistently ranks at the bottom:** Delhi had the lowest revenue across all platforms—MakeYourTrip (`59M`), Tripster (`22M`), Journey (`18M`), Direct Offline (`15M`), and Others (`120M`).
  * **Mid-tier cities:** Bangalore performed well on MakeYourTrip (`81M`) and Others (`170M`), while Hyderabad lagged on Tripster (`23M`) and Journey (`20M`).
* **Why it matters:**
  * MakeYourTrip and Others are the biggest revenue drivers across all cities, while Direct Offline brings in the least money. Delhi's low revenue isn't caused by just one bad platform—it is underperforming across every booking channel.

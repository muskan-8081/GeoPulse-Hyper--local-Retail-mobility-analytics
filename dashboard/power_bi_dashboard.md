\# GeoPulse – Power BI Retail Performance Dashboard



\## Project Overview

The dashboard analyzes simulated Delhi retail footfall and store performance using Power BI.



\## Data Sources

1\. Store Performance

2\. Store Hourly Footfall

3\. GPS Hotspots

4\. Location Suitability

5\. Cannibalization Summary



\## Data Relationships

\- Store Performance to Store Hourly Footfall

\- Store Performance to Cannibalization Summary



\## DAX Measures Created

\- Total Stores: Counts distinct store IDs.

\- Total GPS Pings: Calculates the total GPS pings across stores.



\## Dashboard Progress

The five datasets have been imported, the store relationships have been checked, and initial KPI measures have been created.



\## Data Limitation

The project uses synthetic GPS data and simulated store locations. Results represent a demonstration of retail analytics methods, not verified real-world customer behaviour.





## Complete KPI Measures

* Total Stores: 15 stores.
* Total GPS Pings: 14,885 pings across store catchments.
* Average Hourly Pings: Average hourly footfall per store.
* Peak Hourly Pings: Highest peak-hour footfall among stores.
* Total Active Hours: Sum of active hours across all stores.
* Average Store Footfall: 992.33 GPS pings per store.

## Dashboard Interpretation

The KPI measures help compare store activity and understand retail performance. Hourly footfall helps identify busy periods, while store performance helps compare locations.

## Important Data Note

GPS pings are simulated activity records, not actual customer visits or sales. Overlapping store catchments can count the same ping more than once.

\## GPS Hotspot and Location Suitability Visualizations



\### GPS Hotspot Analysis

The project identifies 93 GPS hotspot grid cells across Delhi:

\- High activity: 24 cells

\- Medium activity: 47 cells

\- Low activity: 22 cells



The analysis helps identify areas with concentrated simulated GPS activity.



\### Retail Location Suitability

The suitability analysis evaluates hotspot locations using GPS activity and nearby-store density.



The suitability score combines:

\- GPS activity ranking (60% weight)

\- Nearby-store density factor (40% weight)



The highest recorded suitability score is 96.043.



\### Dashboard Purpose

These visualizations support retail location comparison, footfall analysis and preliminary site-selection decisions.



\### Data Limitation

All GPS records and store locations are simulated. Suitability scores are preliminary analytical indicators, not verified commercial recommendations.


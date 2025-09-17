# Uber Trip Analysis – Power BI Dashboard

## Executive Summary
This project explores Uber trip data using **Power BI** to provide insights into booking patterns, revenue, trip efficiency, and customer preferences.  
The dashboard is designed with three views:
- **Overview Analysis** – Key KPIs and high-level business insights.  
- **Time Analysis** – Trends by pickup time, day of week, and hour.  
- **Details** – A data-level drilldown for transparency and validation.  

By combining KPIs, interactive charts, and drill-through capabilities, the project delivers actionable insights to optimize pricing models, improve customer satisfaction, and support operational decision-making.

## Business Problem
Uber generates massive volumes of trip data daily, but business stakeholders face challenges in:
- Identifying booking and revenue trends across time.  
- Understanding trip efficiency (distance & duration).  
- Optimizing vehicle distribution based on customer demand.  
- Evaluating customer preferences by payment type, trip type, and location.  

This dashboard bridges the gap by transforming raw data into **insightful business intelligence**.

## Methodology
1. **Data Preparation**
   - Cleaned trip data and standardized date, time, and distance fields.  
   - Built relationships across Trips, Locations, and Vehicle tables.  

2. **KPI Development**
   - **Total Bookings** 
   - **Total Booking Value**  
   - **Average Booking Value**  
   - **Total Trip Distance** 
   - **Average Trip Distance** 
   - **Average Trip Time** 

3. **Dashboard Features**
   - **Dynamic Measure Selector** – Users can switch between Bookings, Revenue, and Trip Distance.  
   - **Dynamic Titles & Tooltips** – Context-aware details to enhance analysis.  
   - **Slicers** – Filter by date, city, payment type, and trip type (Day/Night).  
   - **Conditional Formatting** – Highlights KPI outliers in vehicle type analysis.  
   - **Bookmarks & Buttons** – Data details pop-up, Clear Filters button, Export raw data.  

4. **Visualization Highlights**
   - **Overview Analysis** – KPIs, bookings by payment type, day/night analysis, top pickup & drop-off points, farthest trip, vehicle type breakdown.  
   - **Time Analysis** – Trends by pickup time, weekday patterns, hourly demand heatmap.  
   - **Details Page** – Tabular data view with all trip attributes for transparency.  

## Skills Demonstrated
- **Power BI**: Data modeling, DAX calculations, disconnected tables, measure switching, bookmarks, slicers.  
- **Data Analysis**: Trend analysis, efficiency evaluation, and location-based demand insights.  
- **Business Intelligence**: Translating operational data into strategic recommendations.  
- **Visualization**: Interactive dashboards with storytelling elements.  

## Results and Business Recommendations
**Key Insights**
- **Peak Demand**: Highest bookings occur in the evenings and on weekends (Saturday & Sunday).  
- **Revenue**: Consistent average booking value ($15), but varies slightly across vehicle types.  
- **Trip Efficiency**: Short trips dominate (avg. 3 miles, 16 minutes), with a few long-distance outliers.  
- **Payment Types**: Uber Pay (67%) is the most preferred method, followed by Cash (32%).  
- **Vehicle Preferences**: UberX is the most popular vehicle, especially at major pickup points.  
- **Locations**: Penn Station/Madison Sq West is the top pickup point; Upper East Side North is the top drop-off.  

**Business Recommendations**
- Increase driver availability during peak hours and weekends.  
- Allocate more UberX vehicles in high-demand zones.  
- Optimize long-distance trip pricing to improve revenue.  
- Promote digital payment adoption to reduce cash dependency.  
- Use location demand analysis to enhance dynamic pricing strategies.  

## Next Steps
- Integrate **real-time trip data** for live monitoring.  
- Apply **predictive analytics** to forecast demand and set surge pricing.  
- Add **customer segmentation** (repeat vs. new riders) to understand loyalty patterns.  
- Automate **scheduled reporting** via Power BI Service and Power Automate.  

## Dashboard Previews

### Overview Dashboard
![Overview](./images/Overview.png)

### Time Analysis
![Time Analysis](./images/Time%20Analysis.png)

### Details Page
![Details](./images/Details.png)






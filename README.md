Smart Disaster Response Dashboard
Overview

The Smart Disaster Response Dashboard is an interactive data analytics solution built using Power BI to support disaster management authorities in making faster and more effective decisions during emergencies.

The dashboard integrates multiple datasets such as rescue requests, resource inventory, shelter status, and weather risk to provide a unified view of disaster situations.

Problem Statement

During disasters such as floods, cyclones, and earthquakes, authorities face several challenges:

Data is scattered across multiple systems
Decision-making is slow during critical situations
Resource allocation may be inefficient
Lack of real-time insights

These challenges can delay response efforts and increase the impact on affected populations.

Solution

This project provides a centralized dashboard that:

Monitors disaster impact in near real time
Tracks affected population and SOS calls
Analyzes resource availability
Manages shelter capacity
Provides decision-support recommendations
Dashboard Structure
Page 1: Emergency and Disaster Monitoring
Total Requests
SOS Calls
Total Affected People
Priority Alert
Rainfall Trend Analysis
Flood Risk Analysis
Resource Sufficiency Indicator

Purpose: Identify critical disaster zones and monitor emergency conditions.

<img width="1918" height="1130" alt="Screenshot 2026-04-10 215654" src="https://github.com/user-attachments/assets/531306bb-6e28-4145-8596-c6ea69daf84a" />


Page 2: Resource and Shelter Management
Available Resources (Water, Food Packs, Medical Kits, Blankets)
Shelter Capacity and Occupancy
Resource Distribution
Severity Score
Shelter Analysis

Purpose: Support efficient allocation of resources and management of shelters.

<img width="1919" height="1126" alt="Screenshot 2026-04-10 215602" src="https://github.com/user-attachments/assets/0a510a8e-a4db-49cd-b48c-1759093218c1" />

Page 3: AI Decision Support System
Disaster Summary
Resource Requirement Estimation
Recommendation Panel
Resource Exhaustion Indicators (Remaining Hours)
Interactive Question Panel

Purpose: Provide analytical insights and assist in decision-making.

<img width="1916" height="1127" alt="Screenshot 2026-04-10 215458" src="https://github.com/user-attachments/assets/94ee8e81-0cc5-4b3b-a730-e2523abf7c01" />

Datasets Used

The dashboard is built using four structured datasets:

Rescue_Requests
Request_ID
Date
Region
City
Priority
Affected_People
SOS_Calls
Resource_Inventory
Resource_ID
Date
Region
Resource_Type
Quantity_Available
Shelter_Status
Shelter_ID
Shelter_Name
Region
City
Capacity
Occupied
Available
Weather_Risk
Record_ID
Date
Region
City
Rainfall_mm
Flood_Risk_Level
Data Relationships

The datasets are connected using common fields:

Region → Links disaster impact with resource availability
City → Connects affected population with shelter data
Date → Relates disaster events with weather conditions

These relationships allow integrated analysis across all datasets.

Key Features
Disaster impact monitoring
Interactive visualizations
Priority alert system
Resource sufficiency analysis
Shelter capacity tracking
Resource exhaustion estimation
Decision-support recommendations
Interactive filtering and analysis
Map Visualization Note

Due to technical and login-related constraints in the Power BI environment, map-based visualizations could not be included in the final dashboard.

Equivalent insights were represented using alternative visuals such as bar charts, scatter plots, and treemaps to ensure location-based analysis is still supported.

The dashboard can support map visualizations in a production environment with proper configuration.

Technologies Used
Microsoft Power BI
DAX (Data Analysis Expressions)
Data modeling and visualization techniques
Real-World Impact

This dashboard helps authorities to:

Identify critical disaster areas quickly
Allocate resources efficiently
Monitor shelter capacity
Anticipate resource shortages
Improve response time during emergencies
Future Enhancements
Integration with real-time data sources such as weather APIs
Predictive analytics using machine learning
Mobile-based dashboard access
Automated alert systems.

Team

Kalyan Ram Ayinabathina

Hema Nandini Anala

Conclusion

The Smart Disaster Response Dashboard transforms raw disaster-related data into actionable insights. By integrating multiple data sources and providing clear visualizations, the system supports faster decision-making and more effective disaster response.

Note: Maps work without logging in, but after logging in they do not function due to certain settings issues, so those features were removed.

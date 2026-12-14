# An Evaluation of First & Last Mile Bike Access in Western Queens, New York City
*By Scott Qi | Command-Line GIS Final Project | Edward J. Bloustein School at Rutgers University, NJ*

This project will explore the current state and potential of bikes as a first and last mile mode of transportation to the subway in the western part of Queens in New York City (including the neighborhoods of Astoria, Sunnyside, Woodside, Long Island City). 

We will compare 10-minute walk & bike sheds, bike lanes and its protection levels, and Citi Bike access to understand: 1) How bikes can expand the access of subway within 10-minutes compared to walking, 2) If and how the 10-minute catchment area changes between biking on all bikeable streets, bike lanes, and class I (protected) bike lanes, 3) How well are the Citi Bike share stations located and their proximity to bike lanes.

Then, we will compare them with the commute mode share of subway, bus, biking, and walking of census tracts in the area to understand how the access to different levels of bike lanes, bike share stations & dock capacity, and whether it is in a 10-minute bike shed impact its commute mode share for subway, bus, biking, and walking. 

Finally, we would like to understand if residents in neighborhoods that are more than a 10-minute walk from the subway but are within a 10-minute bike ride are more likely to commute by the subway. 
<br><br>
## Data and Methodology
The study was done with GIS methods using Python coding. Network analysis was used for constructing the 10-minute walk and bike sheds, assuming a walking speed of 3 mph and biking speed of 10 mph.

A combination of datasets from multiple sources was extracted for this study. Data for bike lanes, its protected level, subway lines and stations were extracted from New York City and New York State databases respectively **(geojseon)**. Population and commute mode share data were from the **U.S. Census (American Community Survey 2024 5-year estimates)** using **API**. Data for all bikeable streets calculation (Open Street Maps) was extracted from GEOFRABRIK in **Protocolbuffer Binary Format (pbf)**. Finally, Citi Bike share station locations were provided by Citi Bike **(json)**. 

A few steps were taken to clean the data in order to make them mapping-ready:
1) New York City bike lane data was narrowed down to the borough of Queens. A series was created to distinguish bike lanes that are protected (Class I).
2) New York State level census tract shapefiles were narrowed down by county (Queens county/borough).
3) Commute mode share, population data from census were joined with the census tract shapefile with the attribute "GEOID". While Citi Bike share station data were joined with the census tract using **spatial join**.
4) Because New York City Subway has multiple services running on the same corridor (or line), the overlap caused issues visually. So cleaning to the dataset was done to show only one service along each corridor.
5) The bike lane data available only provided the "highest level" on each segment. Meaning I could not know the protection level of every each of bike lane in the area, but instead can only know what was the highest level that existed in a segment. This means if a segment was labeled as protected, it might not be protected along the entire segment, but instead the highest level of bike lane there was Class I (protected). This was a major limitation and compromise when labeling the protection level.
   
<br><br>
## Results
## 1. 10-Minute Bike Reach & Infrastructure Protection
![10-Minute Bike Reach](map_1.png)
<br><br>
This map compares the 10-minute bike shed created with all bikeable streets (from OSM) to bike lanes (with level labeled). 
Looking at the map, the 10-minute bike reach for all bikeable streets is the widest, as it is considering any street, regardless of having a designated bike lane or not. Comparatively, the 10-minute bike shed is narrowed when only calculating designated bike lanes. However, note that not all designated bike lanes are created equal, as not all of them are built with protection. Finally, if one is only willing to ride a bike on a protected bike lane, their reach is much narrower. 

To conclude, a combination of bikeable streets with no bike lanes, and different levels of bike lanes is needed for most first and last mile trips from subway stations in Western Queens.
<br><br>
## 2. Citi Bike Access & Bike Lane Catchment
![Citi Bike Access](map_2.png)
<br><br>
This map shows the location of Citi Bike share stations labeled in color based on its distance to the nearest bike lane. Most bike share stations are located near bike lanes, while there are some that are between two bike lanes, or distanced away from them.
<br><br>
## 3. Subway Commute Share & Walk vs. Bike Reach
![Subway Commute Share](map_3.png)
<br><br>
This map shows the 10-minute bike (designated bike lanes only) and walk (OSM) shed with census tracts labeled by subway commute mode share. The reason I choose subway commute mode share is because I want to find out if census tracts covered by the bike shed would have higher percentage of residents commuting by subway compared to one outside of it. From my observation, the subway commute mode share were lower in census tracts further away from the subway, but I didn't notice any obvious difference between census tracts (similar distance to subway) that were inside the bike shed compared to outside the bike shed.
<br><br>
## 4. Citi Bike Dock Capacity per 1,000 Residents
![Citi Bike Dock Capacity](map_4.png)
<br><br>
This map shows the dock capacity per 1,000 residents in each census tract, with Citi Bike stations and 10-minute bike shed layered on top. Census tracts with less that 500 residents were excluded as the dock capacity per 1,000 residents would be inflated due to the low population. Looking at the map, there were several census tracts that had higher numbers (more than 30) of docks per 1,000 residents, but a majority of census tracts had less than 20 docks per 1,000 residents. 
<br><br>
## 5. 
<iframe src="map_5.html" width="100%" height="680" style="border:1px solid #ccc; border-radius:6px;"></iframe>
<br><br>
This is an interactive map including 10-minute walk shed and 10-minute bike shed with both all bikeable streets and designated bike lanes, Citi Bike Stations, bike lanes and its protected levels, as well as options for census tracts to be labeled by different mode shares (bike, subway, bus, walk), and Citi Bike dock capacity by per 1,000 residents and per 1,000 subway riders. 
<br><br>
## Limitations
One major limitation is how commute mode share data is collected. If a person biked to the subway station, and then took the subway, they are counted as using subway to commute in census data, and is not counted in bike mode share data. Furthermore, since this is commute mode share, biking for other reasons like recreation and running errands are also not counted. This means the actual bike usage in the area could be underestimated. 

In the future, bike traffic data can be used to showcase the actual usage of bikes, regardless of purpose. 

For this study, I calculated the bike share dock capacity per 1,000 residents and per 1,000 subway riders, instead of 1,000 commuters, to understand the supply of shared bikes for residents, and for subway riders in respect to people biking for all purposes, and for first and last mile connections to subway.

## Sources
1. https://data.cityofnewyork.us/dataset/New-York-City-Bike-Routes/mzxg-pwib/about_data
2. https://data.ny.gov/Transportation/MTA-Subway-Service-Lines/s692-irgq/about_data
3. https://www2.census.gov/geo/tiger/TIGER2020/TRACT/tl_2020_36_tract.zip
4. https://gbfs.citibikenyc.com/gbfs/en/station_information.json
5. https://data.ny.gov/Transportation/MTA-Subway-Stations/39hk-dx4f/about_data
6. https://download.geofabrik.de/north-america/us/new-york.html
7. https://data.cityofnewyork.us/City-Government/Borough-Boundaries/gthc-hcne/about_data


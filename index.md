# EV Charging Station Distribution Across New Jersey

**A Geographic Analysis of EV Charging Infrastructure, Vehicle Ownership, and Socioeconomic Characteristics**

**Author:** Joseph Owadee  


---

## Navigation

[Project Overview](#project-overview) | [Research Questions](#research-questions) | [Static Maps](#static-maps) | [Interactive Map](#interactive-map) | [Data Sources](#data-sources-and-documentation) | [Methodology](#methodology) | [Findings](#findings-and-limitations)

---

## Project Overview

Electric vehicle adoption continues to grow, creating a need for accessible and geographically distributed charging infrastructure. The location and availability of charging stations can influence the practicality of EV ownership, particularly across communities with different socioeconomic characteristics.

This project examines the distribution of public electric vehicle charging infrastructure across New Jersey. It combines charging station records from the U.S. Department of Energy, municipal EV ownership estimates, American Community Survey demographic data, and Census geographic boundaries.

The analysis explores differences in charging infrastructure across municipalities and Census tracts, with particular attention to population, household income, and EV ownership.

## Research Questions

1. How are public EV charging stations and charging ports distributed across New Jersey municipalities?
2. How does charging infrastructure compare with municipal population and registered EV ownership?
3. What is the geographic relationship between median household income and public EV charging station locations?
4. How does the distribution of Level 2 and DC Fast charging infrastructure vary across municipalities?

---

## Static Maps

### Map 1: Geographic Distribution of EV Charging Infrastructure

This map displays the distribution of reported EV charging ports across New Jersey municipalities. Municipal areas are shaded according to their total reported charging-port counts, while county boundaries and labels provide geographic context.

![Geographic Distribution of EV Charging Infrastructure](Output/Map1_EV_Charging_Distribution.png)

### Map 2: EV Charging Infrastructure and Median Household Income

This map compares public EV charging station locations with median household income estimates at the Census tract level.

Income estimates are classified according to their coefficient of variation (CV):

- **Reliable:** CV below 40%.
- **High CV:** CV of 40% or higher.
- **Missing data:** No available income estimate.

The map distinguishes areas with higher uncertainty and missing estimates to support responsible interpretation of the ACS data.

![EV Charging Infrastructure and Median Household Income](Output/Map2_EV_Charging_and_Median_Income.png)

---

## Interactive Map

Explore the geographic distribution of public EV charging stations across New Jersey. The interactive map includes station locations, clustered markers, geographic layers, and map controls.

<iframe src="Output/nj_ev_charging_interactive_map.html" width="100%" height="650" style="border:1px solid #ccc; border-radius:8px;" loading="lazy" title="Interactive New Jersey EV Charging Map"></iframe>

[Open the interactive map in a separate tab](Output/nj_ev_charging_interactive_map.html)

---

## Data Sources and Documentation

The project combines four primary data sources.

<details>
<summary><strong>1. Alternative Fuels Data Center (AFDC)</strong></summary>

- **Publisher:** U.S. Department of Energy.
- **Source:** https://afdc.energy.gov/data_download
- **Format:** CSV.
- **Retrieved:** November 30, 2026.
- **Local file:** `alt_fuel_stations.csv`

The AFDC dataset provides information about alternative fuel stations, including EV charging locations, geographic coordinates, access restrictions, and charging-port counts.

The data was filtered to retain public New Jersey EV charging stations. Station records were examined for duplicates and missing charging-port information.

The final dataset contains **2,169 public charging stations** and **7,269 reported charging ports**:

| Charging type | Reported ports |
|---|---:|
| Level 1 | 11 |
| Level 2 | 4,980 |
| DC Fast | 2,278 |
| **Total** | **7,269** |

Missing charging-port counts were filled with zero for calculations. This may underestimate actual infrastructure where port information was unavailable.

</details>

<details>
<summary><strong>2. Sustainable Jersey Municipal EV Ownership</strong></summary>

- **Publisher:** Sustainable Jersey Data Resource Hub.
- **Source:** https://www.sustainablejersey.com/resources/data-resource-hub/sustainable-jersey-data-resources/
- **Format:** Excel workbook.
- **Local file:** `EV_Ownership_Data__3.2.26.xlsx`
- **Worksheet:** `EV Ownership in Muni`

This dataset provides municipal EV ownership estimates, including total EVs, battery electric vehicles (BEVs), and plug-in hybrid electric vehicles (PHEVs).

Municipality and county names were standardized to support geographic matching with Census municipal boundaries. The EV ownership data was then combined with municipal charging infrastructure statistics.

The workbook identifies NJDEP New Jersey State EV Registration Data as its underlying registration source. The exact registration snapshot date should be confirmed from the workbook documentation.

</details>

<details>
<summary><strong>3. American Community Survey (ACS) 2024 Five-Year Estimates</strong></summary>

- **Publisher:** U.S. Census Bureau.
- **Source:** https://data.census.gov/
- **Format:** CSV.
- **Geography:** Census tracts.
- **Dataset:** 2024 ACS Five-Year Estimates.

Three ACS tables were used:

**B19013: Median Household Income**

Used to examine the relationship between household income and EV charging station locations.

- `B19013_001E`: Median household income estimate.
- `B19013_001M`: Margin of error.

Income estimates were evaluated using the coefficient of variation. The analysis identified:

- 2,076 reliable estimates.
- 33 high-CV estimates.
- 72 tracts with missing income data.

**B01003: Total Population**

- `B01003_001E`: Total population estimate.
- `B01003_001M`: Margin of error.

Population estimates were used for demographic context and per-capita infrastructure comparisons.

**B08201: Household Vehicle Availability**

- `B08201_001E`: Total households.
- `B08201_002E`: Households with no vehicle available.

These fields were used to calculate the percentage of households without vehicle access.

</details>

<details>
<summary><strong>4. U.S. Census Bureau TIGER/Line Geographic Boundaries</strong></summary>

- **Publisher:** U.S. Census Bureau.
- **Source:** https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html
- **Dataset year:** 2024.
- **Format:** Shapefiles distributed in ZIP archives.

Two geographic datasets were used:

- `tl_2024_34_tract.zip`: New Jersey Census tract boundaries.
- `tl_2024_34_cousub.zip`: New Jersey county subdivision and municipal boundaries.

The geographic files were loaded with GeoPandas and used to perform spatial joins, municipal aggregations, and county boundary creation.

</details>

---

## Methodology

The project used Python and geospatial analysis libraries in Google Colab.

### Data preparation

The original datasets were loaded, cleaned, and filtered to retain relevant New Jersey records. Missing values, geographic identifiers, and duplicate records were examined.

### Spatial analysis

EV charging station point locations were spatially joined to municipal boundary polygons using GeoPandas. Charging stations and charging ports were aggregated by municipality.

Census tract boundaries were joined to ACS demographic estimates using geographic identifiers (GEOIDs).

### Infrastructure indicators

The following measures were calculated:

- Total charging ports by municipality.
- Charging ports per 10,000 residents.
- Level 2 ports per 1,000 registered EVs.
- DC Fast ports per 1,000 registered EVs.
- Percentage of households without vehicle access.

### Mapping

Two static maps were produced using GeoPandas and Matplotlib. An interactive map was developed using Folium, with station markers, marker clustering, geographic layers, and map controls.

---

## Findings and Limitations

The analysis identifies geographic differences in public EV charging infrastructure across New Jersey. Municipal charging-port totals, population-adjusted infrastructure measures, and charging ports relative to registered EV ownership provide different perspectives on infrastructure distribution.

Several limitations affect interpretation:

1. Missing AFDC charging-port counts may result in underestimated infrastructure totals.
2. ACS estimates contain sampling uncertainty, particularly in tracts with high coefficients of variation.
3. EV ownership and charging station datasets may represent different reporting periods.
4. A charging station assigned to a municipality or Census tract does not necessarily serve only residents of that geographic area.
5. Residents may travel outside their municipality or Census tract to access charging infrastructure.
6. High charging-port-to-EV ratios in smaller municipalities should be interpreted carefully because relatively small denominators can produce large ratios.

The results represent a geographic comparison of reported infrastructure, estimated EV ownership, and demographic characteristics. They do not directly measure actual charging accessibility or utilization.

---

## Tools and Technologies

- Python
- Google Colab
- Pandas
- GeoPandas
- Matplotlib
- Folium
- Branca
- U.S. Census Bureau API
- Census TIGER/Line shapefiles
- GitHub Pages

---

**Project Author:** Joseph Owadee  
**Command Line GIS | Rutgers University | Fall 2026**

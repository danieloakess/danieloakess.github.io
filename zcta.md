[Home](index.html) | [About](about.html) | [Resume](resume.html) | [ZCTA](zcta.html) | [Kilauea](kilauea.html) | [Urban Tree](urbantree.html) | [Vermont](vermont.html)

---

# Disease Mapping Across 2019 ZCTAs

**Tools:** ArcGIS Pro, ArcGIS Online

**Completed:** October 2026

![Map of disease-related data by ZIP Code Tabulation Area in 2019, with colors showing lower and higher values](images/zcta_map.png)

*Interactive version, live as of December 2026: [ZCTA web app](https://rccgis24.maps.arcgis.com/apps/instant/basic/index.html?appid=e69dacfd87d841d9805e9aeefa35f831)*

## The question

How does disease-related data vary geographically across ZIP Code Tabulation Areas (ZCTAs), and which areas show lower or higher values?

## Data

Disease-related data for 2019, mapped by ZCTA. The boundaries come from the U.S. Census Bureau.

## Method

I used ArcGIS Pro to join the disease data to the Census Bureau's ZCTA boundaries. I then symbolized each area by its data value so that differences between neighboring areas are easy to compare. I published the result as an interactive web app with ArcGIS Online.

## A design choice I made and why

I used color differences to separate areas by their data values. Readers can pick out clusters of higher and lower values at a glance instead of reading a table of numbers.

## A limitation of this map

The map shows where the values are higher or lower, but it cannot explain why. Factors like population, income, or access to care are not shown, so the patterns alone should not be read as causes.

## What I would do differently

I would add a context layer, such as population or income by ZCTA, so a reader could begin to see why some areas differ instead of only where.

---

[Back to all projects](index.html)

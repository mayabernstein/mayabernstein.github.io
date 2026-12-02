---
name: IS445 Final Project
author: Maya Bernstein
tools: [Python, Altair, vega-lite]
image: assets/pngs/licenses_line_chart.png
description: This webpage explores Illinois professional licensing records through interactive data visualizations, examining how records are distributed across counties, license types, and statuses. Additional population and wage data provide context for understanding differences across Illinois counties. 
custom_js:
  - vega.min
  - vega-lite.min
  - vega-embed.min
  - justcharts
---
# **A Closer Look at Professional Licensing Across Illinois**
*By: Maya Bernstein*

Professional licensing plays an important role in protecting the public by establishing qualifications that individuals must meet before practicing certain occupations. These requirements help ensure that licensed professionals have obtained and demonstrated the necessary knowledge and qualifications that it takes to perform their professional responsibilities. By regulating who is authorized to practice, licensing helps maintain professional standards and reduce potential risks to the general public. 

By taking a closer look at Illinois, we will have the opportunity to better understand how professional licensing records are distributed across the state. In particular, examining differences across counties and license types can reveal patterns in how licensing records are represented throughout Illinois. This project focuses on the five counties with the highest number of records in the dataset: Cook, DuPage, Lake, Will, and Kane counties. 

Through interactive visualizations, viewers can also have the opportunity to explore how licensing records are distributed across these 5 counties, the different types of professional licenses represented, and the statuses associated with these records. Additional population and wage data provide further context into how these counties differ beyond their licensing records. 

## Explore Illinois Professional Licensing Records

Let's start with exploring the interactive dashboard below, so we can investigate how professional licensing records are distributed across different license types and counties in Illinois. 

On the left side of the dashboard is a heatmap, which displays the number of license records for each combination of county and license type. Each cell represents a specific pairing of the two categories. The color intensity helps distinguish combinations with relatively more or fewer records. To begin exploring, select any cell corresponding to a county and license type. 

<vegachart schema-url="{{ site.baseurl }}/assets/json/licensing_dashboard.json" style="width: 100%"></vegachart>

Once you have selected a cell, a bar chart on the right will update to display the distribution of license statuses for the particular combination. In other words, it shows how the records are categorized by their recorded status within the selected county and license type. This allows readers to compare the status distributions across different combinations and explore how the representation of license statuses varies depending on the type of license and county selected. 

You may notice that there is a greater variety of license types represented in Cook County compared with the other counties. The heatmap provides an opportunity to investigate these differences more closely and identify which license types and counties account for the records in the dataset. For example, readers may find that certain license types, such as real estate, have a larger representation of expired records compared with other types of licenses. 

To better understand different patterns, we will take a closer look at the individual components of the dataset, beginning with the distribution of license statuses, license types, and records across counties. This provides a broader perspective on how professional licensing records are represented across the five counties and highlights differences in the types of licenses and recorded statuses found in each county. 

## Understanding the Distribution of License Records
### Distribution by License Status

<vegachart schema-url="{{ site.baseurl }}/assets/json /dist_statuses.json" style="width: 100%"></vegachart>

Active licenses account for the largest proportion of records in the dataaset from 2015 to 2025. In comparison, expired, cancelled, and inactive licenses make up considerably smaller proportions. 

### Distribution by License Type

<vegachart schema-url="{{ site.baseurl }}/assets/json/dist_types.json" style="width: 100%"></vegachart>

We can see Detective Board licenses stand out as having a larger representation than the other license types. The remaining license types have relatively smaller proportions in comparison. 

### Distribution Across Counties

<vegachart schema-url="{{ site.baseurl }}/assets/json/dist_counties.json" style="width: 100%"></vegachart>

The county distribution shows a noticeable difference in the number of licensing records across the five counties. Cook County accounts for substantially more records than DuPage, Lake, Will, and Kane counties. 

## How Have Licensing Records Changed Over Time? 

<vegachart schema-url="{{ site.baseurl }}/assets/json/licenses_line_chart.json" style="width: 100%"></vegachart>

Looking at the distribution of licensing records by original issue year, we can observe fluctuations throughout the period from 2015 to 2025, with a particularly noticeable increase between 2023 and 2024. To better understand this pattern, we can examine how the trends differ across license statuses and counties. 

### Trends by License Status
<vegachart schema-url="{{ site.baseurl }}/assets/json/status_line_chart.json" style="width: 100%"></vegachart>

When looking at the trends by license status, active licenses show a gradual increase over the years, followed by a much sharper rise between 2023 and 2024. In contrast, the number of records associated with expired, cancelled, and inactive statuses generally follows a more gradual downward trend. This suggests that the increase in overall licensing records during this period is largely reflected in the growth of records with an active status. 

### Trends by County

<vegachart schema-url="{{ site.baseurl }}/assets/json/county_line_chart.json" style="width: 100%"></vegachart>

The county-level trends provide another perspective. Cook County's pattern closely resembles the overall trend in licensing records, which may be expected given its substantially larger share of records in the dataset. An interesting observation, however, is that the other four counties also show an increase between 2018 and 2019. This is consistent with the increase observed in the overall distribution during the same period, suggesting that the pattern was not limited only to Cook County.

## Looking Beyond Licensing Records

### Population Trends by Illinois Counties

<vegachart schema-url="{{ site.baseurl }}/assets/json/population_county_chart.json" style="width: 100%"></vegachart>

Looking at population trends across the five counties, one of the most noticeable differences is the gap between Cook County and the other counties. Cook County has a population of over 5 million, while DuPage, Lake, Will, and Kane counties each have populations below 1 million. Compared with Cook County, the other four counties have relatively similar population sizes. 

Over the 10 years, population levels also show some different kinds of fluctuations across the counties. This provides additional context for understanding the five counties represented in the licensing dataset, particularly when considering how differently sized populations may be represented in the distribution of licensing records.  

### Gender Distribution Across Counties

<vegachart schema-url="{{ site.baseurl }}/assets/json/demographics_county_chart.json" style="width: 100%"></vegachart>

The demographic comparison provides another perspective on the population differences across the five counties. By separating population estimates into male and female cateogires, the chart makes the gap between Cook County and the other counties even more noticeable. Cook County has considerably larger populations in both categories, while the distributions across DuPage, Lake, Will, and Kane counties are relatively closer in size. Beyond highlighting these population differences, the visualization also provides additional demographic context for the counties included in this analysis. 

### Average Weekly Wages Across Illinois Counties

<vegachart schema-url="{{ site.baseurl }}/assets/json/wages_county_chart.json" style="width: 100%"></vegachart>

The comparison of average weekly wages across the five counties reveals another interesting pattern. Despite having a substantially larger population and a higher number of licensing records, Cook County has average weekly wages that are quite comparable to those of DuPage and Lake counties, with Lake County showwing the highest average among the five counties. This raises questions about how wages may differ across occupations supported by license types represented in the licensing dataset. Further investigation into occupation-specific wages could help determine whether differences in wage levels are associated with the patterns observed in the central dashboard. Other factors, such as differences in occupational demand and employment opportunities may also contribute to these patterns. 

## Data Sources and Methology

## Data Sources and Methodology

### Primary Dataset: Professional Licensing

For this project, I selected the *Professional Licensing* dataset provided by the Illinois Department of Financial and Professional Regulation (IDFPR) through the [State of Illinois Open Data Portal](https://data.illinois.gov/Business-and-Workforce/Professional-Licensing/pzzh-kp68/about_data). The dataset contains professional licensing records with information such as license types, license numbers, license statuses, and associated geographic locations.

To make the analysis more focused and relevant to Illinois licenses. I also limited the analysis to records with original issue years between 2015 and 2025 to examine patterns across a more recent historical period. Additionally, I focused on the five counties with the highest number of records: Cook, DuPage, Lake, Will, and Kane.

The dataset includes several license types and statuses. To make the visualizations easier to interpret, I focused on selected license categories and grouped the records by license type, county, and recorded status. This approach helps highlight differences across the categories while making the visualizations more accessible to readers.

The original dataset is distributed under the Open Data Commons Open Database License (ODbL) 1.0. This license permits users to share and modify the database, provided that they give appropriate attribution and comply with its share-alike requirements. For additional information, refer to the dataset's licensing terms on the [State of Illinois Open Data Portal](https://data.illinois.gov/Business-and-Workforce/Professional-Licensing/pzzh-kp68/about_data).

### Contextual Datasets

In addition to the primary licensing dataset, I incorporated population and occupational employment and wage data to provide additional context for the patterns observed in the visualizations.

**1. Illinois County Population — U.S. Census Bureau**

Source: [American Community Survey (ACS) — Demographic and Housing Estimates](https://data.census.gov/table/ACSDP1Y2025.DP05?q=illinois+counties+population)

County population estimates provide additional context for understanding the geographic distribution of professional licensing records. Comparing population sizes across the five selected counties helps illustrate how differences in county population may relate to the number of licensing records represented in the dataset. For example, Cook County has a substantially larger population than the other four counties, which provides useful context when examining its higher number of licensing records.

Population and demographic estimates also offer a broader perspective on the characteristics of the counties included in the analysis.

**2. Quarterly Census of Employment and Wages (QCEW)**

Source: [U.S. Bureau of Labor Statistics](https://www.bls.gov/web/cewqtr.supp.toc.htm)

The Quarterly Census of Employment and Wages (QCEW) provides county-level employment and wage information across different industries. This dataset could provide additional context for the geographic distribution of professional license records by allowing comparisons of employment levels across the five Illinois counties selected for the dashboard. These comparisons could help identify broader economic differences among the counties and explore whether there are any connections to the patterns observed in the central dashboard.

### Limitations and Considerations

One important consideration when working with this licensing dataset is that the records do not necessarily represent unique individuals or the number of professionals currently employed in each county. Instead, the dataset provides information about professional licensing records and their recorded statuses. Additionally, the original issue year refers to when a license was only initially issued, rather than when it was renewed, when its status changed, or when an individual began working in a particular occupation. This kind of information is not included in this analysis. 

It is also important to recognize that the contextual datasets including the population and wage information provide broader information about the counties rather than information specifically about individuals who hold professional licenses and the specific occupations themselves. For example, population estimates represent the overall population of each county, while average weekly wages reflect the broader workforce rather than only licensed professionals. Although these datasets provide useful context for understanding differences across the five counties, they do not necessarily and significantly explain the patterns observed in the licensing dataset. They also do not establish a clear and direct relationship between population, wages, and professional licensing records. They are only used to provide more context to the data we are looking at. 

You could find additional information like the specific filtered primary dataset utilized to create the dashboard, as well as the GitHub folder with all the Jupyter notebooks where I have done my work to create visualizations for this webpage. 

<!-- these are written in a combo of html and liquid -->

<div class="left">
{% include elements/button.html link="https://raw.githubusercontent.com/mayabernstein/mayabernstein.github.io/refs/heads/main/final_project/data_files/professional_licensing_filtered_updated.csv" text="The Data" %}
</div>

<div class="right">
{% include elements/button.html link="https://github.com/mayabernstein/mayabernstein.github.io/tree/main/final_project" text="The Analysis" %} 
</div>


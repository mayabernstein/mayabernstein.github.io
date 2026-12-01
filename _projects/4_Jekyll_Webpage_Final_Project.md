---
name: IS445 Final Project
tools: [Python, Altair, vega-lite]
image: assets/pngs/line_chart_cover.png
description: This webpage features two interactive data visualizations using techniques learned through this course, along with practicing how to publish them on the web through integration with Jekyll.
custom_js:
  - vega.min
  - vega-lite.min
  - vega-embed.min
  - justcharts
---
Notes: For the interactive dashboard, I should explain enough so my public audience will understand (if too technical, it is more difficult to understand)
I am thinking about featuring the interactive dashboard first and looking more closely (increasing the scope) into the data being shown. 
First, let's present the interactive dashboard and then run the jekyll webpage to see how it works. 

Data: Main dataset
For contextual datasets: Link them in the webpage

# **Jekyll Webpage Assignment Description**
[Description placeholder - Introduce the story]

# Explanatory Data of main dataset
## Bar Charts - Placeholder Title
### Subtitle
<vegachart schema-url="{{ site.baseurl }}/assets/json/dist_statuses.json" style="width: 100%"></vegachart>

### Subtitle
<vegachart schema-url="{{ site.baseurl }}/assets/json/dist_types.json" style="width: 100%"></vegachart>

### Subtitle
<vegachart schema-url="{{ site.baseurl }}/assets/json/dist_counties.json" style="width: 100%"></vegachart>

## Timely Data (changes over time)
<vegachart schema-url="{{ site.baseurl }}/assets/json/licenses_line_chart.json" style="width: 100%"></vegachart>

### Subtitle (Interative Line Chart for Statuses & Counties)
<vegachart schema-url="{{ site.baseurl }}/assets/json/status_line_chart.json" style="width: 100%"></vegachart>

<vegachart schema-url="{{ site.baseurl }}/assets/json/county_line_chart.json" style="width: 100%"></vegachart>

## Extra Contextual Information that our main dataset does not contain (this being demographic info on counties & wages)
### Subtitle (Population Trends by Illinois County)
<vegachart schema-url="{{ site.baseurl }}/assets/json/population_county_chart.json" style="width: 100%"></vegachart>

#### Sub-Subtitle (Gender Population Dist. Across Counties)
<vegachart schema-url="{{ site.baseurl }}/assets/json/demographics_county_chart.json" style="width: 100%"></vegachart>

### Subtitle (Average Weekly Wages Over Time in Illinois)
<vegachart schema-url="{{ site.baseurl }}/assets/json/wages_county_chart.json" style="width: 100%"></vegachart>

## Central Interactive Dashboard - Placeholder Title

<vegachart schema-url="{{ site.baseurl }}/assets/json/licensing_dashboard.json" style="width: 100%"></vegachart>

<!-- these are written in a combo of html and liquid -->

<div class="left">
{% include elements/button.html link="https://raw.githubusercontent.com/UIUC-iSchool-DataViz/is445_data/main/bfro_reports_fall2022.csv" text="The Data" %}
</div>

<div class="right">
{% include elements/button.html link="https://github.com/mayabernstein/mayabernstein.github.io/blob/main/python_notebooks/hw_5_jekyll_webpage.ipynb" text="The Analysis" %} 
</div>


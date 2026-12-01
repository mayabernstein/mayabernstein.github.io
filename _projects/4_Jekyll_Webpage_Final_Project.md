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


# **Jekyll Webpage Assignment Description**
For this assignment, I will be practicing utilizing the visualization techniques I learned in this class to then export to my Jekyll webpage. The requirement of this assignment is to create two visualizations, where at least one contains some interactivity. For this homework, I have chosen a dataset that contains weather-related measures across all U.S. states. I will go more into depth of what I learned from each of the two visualizations I have created. 

## Dashboard

<vegachart schema-url="{{ site.baseurl }}/assets/json/licensing_dashboard.json" style="width: 100%"></vegachart>

<!-- these are written in a combo of html and liquid --> 

<div class="left">
{% include elements/button.html link="https://raw.githubusercontent.com/UIUC-iSchool-DataViz/is445_data/main/bfro_reports_fall2022.csv" text="The Data" %}
</div>

<div class="right">
{% include elements/button.html link="https://github.com/mayabernstein/mayabernstein.github.io/blob/main/python_notebooks/hw_5_jekyll_webpage.ipynb" text="The Analysis" %} 
</div>


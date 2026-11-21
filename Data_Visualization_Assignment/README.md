2019 Census Population Visualization — Excel
Project overview
This project uses 2019 U.S. Census population data to create two versions of a population comparison visualization in Microsoft Excel. The workbook includes the source dataset and two charts based on 51 selected geographic areas. The source file contains more geographic areas than the chart summary, so the visualizations should not be interpreted as covering every record in the source.

Workbook: Census_Visualization_Assignment.xlsx
Dataset and preparation
The source worksheet contains 2019 population records by geographic area, sex, and age group. For the population comparison, records were filtered to Sex = Total and Age = Total to avoid counting separate demographic categories more than once. The selected geographic areas and their population values were placed in a two-column summary table and sorted by population.
Version 1 — Comparison across 51 geographic areas
Worksheet: Comparison all states

Focal point: Show how population sizes differ across the 51 selected geographic areas.

Presentation challenge: A long table makes relative population sizes hard to compare. An initial vertical column chart also crowded the category labels and made names difficult to read.

Mitigation: The chart was changed to a horizontal bar chart, sorted by population, and enlarged to display all 51 category names. Its title and axes clarify what the bars represent. Bar length (shape) encodes population, so readers can compare the areas visually.
Version 2 — Three population leaders
Worksheet: 3 Highest Population

Focal point: Draw attention to the three largest populations in the selected areas: California (39,283,497), Texas (28,260,856), and Florida (20,901,636).

Presentation challenge: In a chart with 51 similarly styled bars, the main takeaway can be easy to overlook. Showing a data label on every bar adds clutter.

Mitigation: The same horizontal bar layout was retained, while the three leading states were highlighted in orange and the other areas were kept in blue. Population labels were emphasized for the three leaders. Bar length (shape) continues to represent population; color contrast provides an additional visual cue to the focal point.
Design principles and takeaway
Both versions use the shape/length of bars to encode a quantitative value. Version 1 prioritizes a complete ranking within the selected subset, while Version 2 prioritizes a specific comparison using selective emphasis. The charts demonstrate how layout, readable labels, and restrained visual contrast can make the same data easier to interpret.
How to view
Open Census_Visualization_Assignment.xlsx in Microsoft Excel and visit the Comparison all states and 3 Highest Population worksheets. The Source Data worksheet preserves the original dataset.
Scope note
The summary charts contain 51 geographic areas, although the source dataset contains 53. The charts intentionally describe the 51-area subset and do not claim full coverage of the source dataset.
Excel and Python Data Visualizations

Project Overview

This assignment uses Microsoft Excel and Python in JupyterLab to create three data visualizations from the previously selected and cleaned datasets. The purpose is to demonstrate how different visualization techniques can help present information clearly, identify patterns, and make comparisons.

Visualization 1: Top 20 U.S. States by Population (2019)

Technique: Horizontal Bar Chart

This visualization compares the population of the 20 most populated U.S. states in 2019. The states are arranged from highest to lowest population, making it easier to compare their sizes.

Effectiveness: A horizontal bar chart works well because the state names are easy to read, and the differences in population are clearly visible. California has the largest population, followed by Texas and Florida.

Visualization 2: Monthly Google Search Activity (2025–2026)

Technique: Line Chart

This visualization displays monthly Google search activity from June 2025 through November 2026.

Effectiveness: The line chart helps identify changes and fluctuations in search activity over time. It makes increases, decreases, and periods of relatively stable activity easier to recognize. July 2025 has a missing search count, which is preserved rather than replaced with an invented value.

Visualization 3: Male vs. Female Population by State (2019)

Technique: Clustered Bar Chart

This visualization compares male and female populations across 10 U.S. states in 2019.

Effectiveness: The grouped bars allow readers to compare the male and female populations within each state. Different colors help distinguish the two groups, while the horizontal layout keeps the state names readable.

Tools Used

Microsoft Excel for creating and formatting charts.

Python with pandas and matplotlib in JupyterLab for preparing data and generating charts.

Project Files

Excel_Visualizations.xlsx — Three Excel visualizations.

Python_Visualizations.ipynb — Python code and charts.

Python_Top20_Population.png — Population ranking.

Python_Google_Search_Trends.png — Monthly search activity.

Python_Population_by_Sex.png — Male and female population comparison.

Conclusion

Creating the same visualizations in Excel and Python demonstrates how both tools can communicate data effectively. Bar charts are useful for comparing categories, while line charts are better for showing changes over time. Choosing the appropriate chart type helps make data easier to understand and interpret.

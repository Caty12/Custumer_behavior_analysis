# Custumer_behavior_analysis
## Overview

This project explores customer shopping behavior using transactional data. The goal is to uncover patterns in purchasing, understand customer segments, and identify factors that influence spending and engagement.
The workflow covers the full analytics pipeline — from data preparation in Python to SQL analysis, followed by dashboarding and reporting.

## Dataset
The dataset contains customer purchase records across multiple product categories.
It includes:
• Customer information (age, gender, location, subscription status)
• Purchase details (items, categories, price, season, size, color)
• Behavioral variables (discount usage, purchase frequency, review ratings, shipping type)
The dataset was cleaned and prepared before analysis to ensure consistency and reliability.

## Tools
• Python (Pandas, NumPy) <br>
• SQL (PostgreSQL / MySQL / SQL Server) <br>
• Power BI <br>
• PowerPoint <br>
• Claude AI (for report structuring and presentation support) <br>

## Steps
#### 1. Data Loading and Exploration <br> 
• Loaded the dataset into Python using Pandas <br>
• Performed initial exploration using .info() and .describe() <br>
• Identified missing values and data inconsistencies <br>
#### 2. Data Cleaning <br>
• Handled missing values (e.g., review ratings) <br>
• Standardized column names <br>
• Removed redundant or irrelevant fields <br>
• Created new features (e.g., age groups, purchase frequency) <br>
#### 3. SQL Analysis
• Imported cleaned data into a relational database <br>
• Wrote SQL queries to answer key business questions: <br>
&nbsp;  • Revenue by customer segments <br>
&nbsp; • Impact of discounts on spending <br>
&nbsp;  • Product performance and ratings <br>
&nbsp;  • Subscription behavior <br>
&nbsp;  • Customer segmentation (New, Returning, Loyal) <br>
#### 4. Dashboard Creation
• Built an interactive Power BI dashboard  <br>
• Visualized key metrics such as revenue, customer distribution, and product performance  <br>
• Designed visuals to support business decision-making  <br>
#### 5. Reporting and Presentation
• Created a structured analytical report  <br>
• Developed a PowerPoint presentation summarizing insights  <br>
• Used Claude AI to assist with structuring and refining the presentation content  <br>

## Dashboard
The Power BI dashboard provides a clear overview of:  <br>
• Customer segmentation  <br>
• Revenue distribution  <br>
• Product performance  <br>
• Purchase behavior trends  <br>
It allows stakeholders to quickly explore insights and identify key opportunities.  <br>

## Results
• Identified distinct customer segments based on purchase behavior  <br>
• Observed differences in spending between subscribers and non-subscribers  <br>
• Highlighted top-performing and highly rated products <br>
• Detected patterns in discount usage and its impact on revenue <br>
• Found key demographic groups contributing most to sales <br>

## How to Run
1. Clone the repository
2. Install required Python libraries: <br>
&nbsp;  • pip install pandas numpy

3. Run the data preparation script/notebook
4. Load the cleaned dataset into your SQL database (PostgreSQL/MySQL/SQL Server)
5. Execute SQL queries provided in the /sql folder
6. Open the Power BI file to explore the dashboard
7. Review the report and presentation for summarized insights


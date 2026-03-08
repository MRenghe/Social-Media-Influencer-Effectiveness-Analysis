Social Media Influencer Effectiveness Analysis

Project Overview
This project analyzes influencer marketing campaign data to identify the key factors affecting engagement and consumer response. The analysis was performed using Python in Google Colab, and insights were visualized using Power BI dashboards.

Tools & Technologies
- Python
- Pandas
- NumPy
- Google Colab
- Power BI

Dataset
The dataset contains influencer marketing campaign data including:

- Influencer name
- Platform
- Followers
- Engagement rate
- Content relevance score
- Campaign reach
- Click-through rate
- Conversion rate
- Campaign sales

Project Workflow
1. Imported dataset into Google Colab
2. Cleaned missing values and removed duplicates
3. Performed exploratory data analysis using Pandas
4. Created calculated metrics such as engagement interactions and ROI
5. Exported processed data
6. Built interactive Power BI dashboard

Dashboard Layout

  KPIs
- Total Influencers
- Average Engagement Rate
- Average Conversion Rate
- Total Campaign Sales
- Average ROI

  Charts
- Engagement Rate by Platform
- Followers vs Engagement Rate
- Campaign Sales by Category
- Top Influencers by Engagement
- Content Relevance vs Consumer Response
- Campaign Budget vs Campaign Sales

  Filters
- Platform
- Influencer Category
- Influencer Tier

  Key Insights
- Engagement rate is a stronger indicator of campaign success than follower count.
- Content relevance significantly impacts consumer response.
- Some mid-tier influencers outperform large influencers in engagement.
- Instagram influencers show higher engagement compared to other platforms.

 Project Structure

social-media-influencer-effectiveness-analysis
│
├── data
│   ├── influencer_campaign_raw.csv
│   └── influencer_campaign_cleaned.csv
│
├── notebooks
│   └── influencer_analysis.ipynb
│
├── dashboard
│   └── influencer_dashboard.pbix
│
├── images
│   └── dashboard_screenshot.png
│
└── README.md

Future Improvements
- Add influencer sentiment analysis
- Apply machine learning to predict campaign success
- Include time-series campaign analysis
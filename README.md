{\rtf1\ansi\ansicpg1252\cocoartf2822
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\fswiss\fcharset0 Helvetica;}
{\colortbl;\red255\green255\blue255;}
{\*\expandedcolortbl;;}
\margl1440\margr1440\vieww10620\viewh16140\viewkind0
\pard\tx720\tx1440\tx2160\tx2880\tx3600\tx4320\tx5040\tx5760\tx6480\tx7200\tx7920\tx8640\pardirnatural\partightenfactor0

\f0\fs24 \cf0 # Retail Price Intelligence and Best-Value Ranking Engine\
\
## Overview\
This project analyzes women's dress listings from Old Navy, Kohl's, and Macy's to compare pricing, discounts, customer ratings, and overall product value. Using Python and pandas, I cleaned and combined multi-retailer product data, engineered a weighted value score from price, discount, rating, and review count, and identified cross-store trends in affordability and customer satisfaction.\
\
## Problem Statement\
Online apparel listings are often fragmented across retailers, making it difficult for shoppers to compare value directly. Product names, prices, discounts, materials, and review signals vary by store, which creates a challenge when trying to identify which items are truly the best value.\
\
## Dataset\
The dataset consists of 90 women's dress listings collected from:\
- Old Navy\
- Kohl's\
- Macy's\
\
For each product, the dataset includes:\
- retailer\
- item name\
- brand\
- category\
- subcategory\
- current price\
- original price\
- discount percent\
- color\
- material\
- rating\
- review count\
- product URL\
\
## Tools Used\
- Python\
- pandas\
- matplotlib\
- Jupyter Notebook\
- Google Sheets\
\
## Methodology\
1. Collected 30 women's dress listings from each retailer.\
2. Exported each retailer tab as a CSV file.\
3. Loaded and merged the CSVs into a single dataset using pandas.\
4. Cleaned the data by standardizing text fields, converting numeric columns, and handling missing values.\
5. Recalculated discount percentages from current and original prices.\
6. Created a simplified material group variable.\
7. Built a weighted value score using normalized price, discount, rating, and review count features.\
8. Compared retailers using summary statistics, visualizations, and product rankings.\
\
## Value Score Logic\
The final value score was calculated using a weighted combination of:\
- price score\
- discount score\
- rating score\
- review score\
\
The weights used were:\
- 30% price score\
- 30% discount score\
- 25% rating score\
- 15% review score\
\
This scoring approach was designed to reward products that are relatively affordable, heavily discounted, highly rated, and supported by stronger review counts.\
\
## Key Findings\
- Old Navy had the lowest average current price in the sample.\
- Old Navy had the highest average discount percentage.\
- Old Navy had the highest average customer rating.\
- The relationship between price and rating was weakly negative, suggesting that paying more did not reliably lead to higher-rated products in this dataset.\
- The top-ranked products by value score were concentrated in Old Navy, indicating that its dresses most consistently combined low prices, large discounts, and solid customer ratings, making it the strongest value retailer in the sample.\
\
## Outputs\
The project includes:\
- a cleaned scored dataset (`master_products_scored.csv`)\
- saved summary tables in `outputs/tables/`\
- saved charts in `outputs/charts/`\
- a Jupyter notebook documenting the full workflow\
\
## Future Improvements\
Potential next steps for this project include:\
- expanding the dataset to additional retailers\
- collecting more product categories beyond dresses\
- adding SQL-based querying and database storage\
- improving the ranking model with category-level normalization\
- automating data collection through scraping or APIs}
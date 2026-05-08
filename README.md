# Zomato Restaurant Analysis

## Project Overview
This project analyzes 51,717 restaurant listings from Bangalore on Zomato
to uncover key business insights. The goal is to identify top-performing 
locations, popular cuisines, customer preferences, and rating patterns 
to help restaurant businesses make data-driven decisions.

## What is Zomato?
Zomato is one of India's largest food delivery and restaurant discovery 
platforms. Analyzing its data helps understand customer behavior, 
restaurant trends, and market opportunities in the food industry.

## Dataset
- Source: Kaggle — Zomato Bangalore Restaurants
- Link: https://www.kaggle.com/datasets/himanshupoddar/zomato-bangalore-restaurants
- Size: 51,717 restaurants, 17 features
- Location: Bangalore, India

## Features Explained
| Feature | Description |
|---------|-------------|
| name | Restaurant name |
| location | Area in Bangalore |
| cuisines | Type of cuisine served |
| rate | Customer rating (out of 5) |
| votes | Number of votes received |
| approx_cost | Approximate cost for two people |
| rest_type | Type of restaurant |
| online_order | Whether online ordering is available |
| book_table | Whether table booking is available |
| dish_liked | Most liked dishes |

## Key Business Insights
- 65.3% restaurants offer online ordering
- Only 15.19% restaurants offer table booking
- Average rating across Bangalore is 3.70
- Casual Dining is the most common restaurant type
- North Indian and Chinese are most popular cuisines

## Tools Used
- Python (Pandas, Numpy, Matplotlib, Seaborn)
- SQL (SQLite) — 11 business queries
- Power BI (Interactive Dashboard)
- GitHub (Version Control)

## SQL Queries Performed
- Top 10 locations by restaurant count
- Top 10 cuisines
- Average rating by restaurant type
- Online order vs average rating
- Top 10 most expensive restaurants
- Top 10 highest rated restaurants
- Book table vs average rating
- Location wise average cost
- Online order % per location
- Best value restaurants (high rating + low cost)
- Most popular cuisine per location

## How to Run
1. Download dataset from Kaggle link above
2. Install requirements:
pip install pandas numpy matplotlib seaborn
3. Open zomato_analysis.ipynb in Jupyter Notebook
4. Run all cells

## Results
- Total Restaurants Analyzed: 41,505 (after cleaning)
- Average Rating: 3.70
- Online Order Available: 65.3%
- Table Booking Available: 15.19%

## Dashboard
![Power BI Dashboard](power%20bi%20.png)

### **Data Analysis Dashboard Project**

**Jumia Product Analysis** : *Analyzing Pricing, Discounts, and Customer Reviews* 

---

## *Objective*: 
The goal of this project is to create an interactive Excel dashboard that provides insights into the 
performance of products listed on Jumia. The analysis of the dataset is to understand the 
relationship between pricing, discounts, customer reviews, and ratings. The dashboard will help 
Jumia identify trends, popular products, and areas for improvement. 
#### Dataset Overview.
The dataset contains the following columns, 
- Product: Name of the product. 
- Current Price: The current selling price of the product (in KSh). 
- Old Price: The original price of the product (in KSh). 
- Discount: The discount percentage offered on the product. 
- Review: The number of reviews for the product. 
- Rating: The average customer rating of the product (out of 5). 

---

## Project Tasks: 

Step 1: Data Cleaning and Preparation 
1. Data Cleaning: 
- Check for missing values in the dataset (e.g., missing reviews or ratings).
- Remove duplicates if any. 
- Ensure all price columns are in numeric format (remove "KSh" and commas). 
- Standardize the rating column to a numeric format (e.g., convert "4.5 out of 5" to 
4.5). 
2. Data Enrichment: 

---
## LUX DEV: DATA ANALYTICS QUESTION 
- Calculate the absolute discount amount for each product (Old Price - Current 
Price). 
- Create a new column to categorize products based on their rating (e.g., "Poor" for 
ratings below 3, "Average" for 3-4, and "Excellent" for 4.5 and above). 
- Create a new column to categorize products based on discount percentage (e.g., 
"Low Discount" for <20%, "Medium Discount" for 20-40%, "High Discount" for 
>40%). 

---
### Step 2: Data Analysis 
1. Descriptive Statistics: 
- Calculate the average current price, old price, discount percentage, and rating 
across all products. 
- Identify the most expensive and least expensive products. 
- Determine the average discount percentage and rating for each product category. 
2. Trend Analysis: 
- Analyze the relationship between discount percentage and number of reviews. Do 
higher discounts lead to more reviews? 
- Analyze the relationship between rating and number of reviews. Do higher-rated 
products have more reviews? 
- Identify the top 5 products with the highest ratings and the top 5 products with 
the lowest ratings. 
3. Product Performance: 
- Identify the top 10 products with the highest discounts. o Identify the top 10 
products with the most reviews. 
- Compare the performance of products with high discounts versus low discounts 
(e.g., average rating, number of reviews).


### Step 3: Dashboard Design 
1. Dashboard Layout: 
- Create a visually appealing and interactive dashboard in Excel. o Use Pivot 
Tables, Charts, and Slicers to make the dashboard interactive. 
 Include the following sections in the dashboard: 
- Overview: Key metrics such as total number of products, average rating, 
average discount percentage, and total reviews. 
---

## LUX DEV: DATA ANALYTICS QUESTION 
1. Product Performance: A table or chart showing the top 10 products by 
rating, reviews, and discounts. 
2. Trend Analysis: Charts showing the relationship between discount 
percentage and reviews, and between rating and reviews. 
3. Product Categories: A breakdown of products by rating category (Poor, 
Average, Excellent) and discount category (Low, Medium, High). 

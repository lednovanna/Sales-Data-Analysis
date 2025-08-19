
# Sales Data Analyse - PowerBI

## Problem Statement

This project aims to analyze and visualize sales data using Power BI to gain actionable business insights. The report includes interactive dashboards with key performance indicators and visual breakdowns across multiple business dimensions.

### Key features of the analysis:
  1 ) Top/Bottom 5 Products – Identified by Sales, Profit, and Quantity Sold.

  2 ) Sales Trends Over Time – Visualized daily, monthly, quarterly, and annually.

  3 ) Sales vs Profit Correlation – Explored to understand product profitability.

  4 ) Period Comparison – Users can compare Sales, Profit, and Quantity between two selected time periods.

  5 ) Average Discount by Category – Shows how discounts vary across discount levels.

  6 ) Total Number of Orders – Tracked and visualized.

  7 ) Detailed Order Analysis – Displays all key metrics (Sales, Profit, Discount, Net Sales, etc.) with filters for Product, Date, Customer ID, and Promotion Category.

  8 ) Sales by City – Highlights geographic performance.


### Steps followed 

- Step 1 : Loaded data into Power BI Desktop, dataset is a Excel file.
- Step 2 : Transformed data in power query editor & in view tab under Data preview section,  check data types.
- Step 3 : Also since by default, profile was opened only for 1000 rows so we needed to select "column profiling based on entire dataset".
- Step 4 : Data  Model: were created relationship between Fact and Dimantion tables (Product, Promotion, Customers)
- Step 5 : Added Profit column in Fact Table by using Power query. Profit = 10%. To compute Profit we have to multiply 0.1 * Net Sales column.
- Step 6 : We identified the Top 5 and bottom 5 products based on Sales, Profit, and Quantity Sold to highlight the most successful items.

![Image](https://github.com/user-attachments/assets/4c88fb48-f98e-48fa-9dd3-5d4a7da4afd7)


- Step 7 : Represented sales trends. To show sales trends, we created a line chart with total sales by year, month, and day.

![Image2](https://github.com/user-attachments/assets/1fe70e04-f866-4924-ad90-9ed32f5c98ac)

- Step 8 : Showed relationship between sales and profit for this we created scatter chart.

![Image3](https://github.com/user-attachments/assets/3bcc9c20-abe1-4e7b-99cc-a6de8b086709)

- Step 9 : Showed average discount offered in each discount category. For this, we use a bar chart.

![Image4](https://github.com/user-attachments/assets/098fc3f7-5137-4814-a52f-6df6d69910d2)

- Step 10 : Added map visual to show sales by city.

![Image5](https://github.com/user-attachments/assets/1787b282-9f14-414c-9928-cc28fa97a5de)

- Step 11 : Showed the total number of orders with the help of card visual. To show the total sales amount, we added the Order ID column to the fact table. Now we have an index that identifies each order. Since we won’t perform any mathematical operations with this column, we change its data type to text.
 
![Image6](https://github.com/user-attachments/assets/3f918713-a207-4e38-9e51-f1b542e8c00a)

- Step 12 : Compare sales, profit, quantity sold between any two periods selected by the user. To begin with, we add two new tables (Date Table 1, Date Table 2) containing dates, which will later serve as filters (Date Filter 1, Date Filter 2).
 To display the quantity of products, sales, and revenue, we used a Clustered Column Chart (Total Sales). Next, we create a measure called "Sum of Net Sales."

  In our project, we used two separate date tables to allow users to compare different time periods (for example, the current month vs. the previous month).
  By default, Power BI does not support having two active relationships between a fact table and two date tables. Therefore, only one relationship can be active at a time. To make calculations based on the second date table, we used the USERELATIONSHIP function to manually activate the inactive relationship when needed.
  This setup provides flexibility for dynamic time period comparisons in our visualizations.
  Similarly, we create a Total Profit visualization. We created a measure representing total profit.

 ![Image7](https://github.com/user-attachments/assets/15bebe94-7531-4d31-b9c7-8680afb7ae8e)

Next we created visualization for Total Quantity Sales. WE created measure.

![Image8](https://github.com/user-attachments/assets/d4cb691b-d0af-4882-97c2-2afdce922133)

![Image9](https://github.com/user-attachments/assets/6a49dbb5-4f04-4c85-9a18-2821741212ab)

- Step 13: Showed Profit/Sales/Discount/Net Sales /All remaining fields for each order that could be filtered using visual filters. WE provided functionality that we can use for filtering. Filters were added for the following categories: date, customer, product, and promotion.

![Image10](https://github.com/user-attachments/assets/cbf28287-b702-458d-b470-73551bd148bb)



        

# Insights

A report was created on Power BI Desktop 


### Total Number of Orders

 1) Top 5 Best-Selling Products
The top five products with the highest sales are:

- Apple iPhone 14

 - Apple MacBook Air

  - Sony Bravia 55" TV


  - Samsung Galaxy S21

  - HP Pavilion Laptop

These products also generated the highest profit overall.

2) Top 5 Lowest-Selling Products
The five products with the lowest sales are:

- Tupperware Lunch Box

- L’Oréal Shampoo

- Nivea Body Lotion

- Dove Soap Pack

- Colgate Toothpaste

These items also contributed the least to total profit.

3) Total Sales - 122 307 912. 6 

4) Total Profit - 12 230 791. 23

5) Total Quantity Sold - 7 125

6) The analysis shows that the 'Weekend Flash Sale' is the most commonly applied discount campaign, with an average discount amount of  22,572.8.

7) Bhopal is the city with the highest sales volume, 15 403 536. 29
           



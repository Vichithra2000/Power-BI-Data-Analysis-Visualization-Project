# Power-BI-Data-Analysis-Visualization-Project
This repository contains the Power BI dashboard and DAX calculations built for Sectional Assignment II, covering sales performance, order trends, and global employee layoff analytics across three datasets.
## Datasets Used

 Amazingcart.xlsx – Order placement and regional sales records.

 Customer_Data.xlsx – Customer order history, product quantities, unit prices, and order dates.

 Employee_Layoffs.xlsx – Global company layoff records segmented by location, industry, and funds raised
## Visualizations & Report Components
### 1. Countries with Highest Order Placements (Amazingcart.xlsx)

Visual Type: Clustered Column Chart

Purpose: Compares total order placements across different countries to highlight top-performing regions.

Configuration:

X-axis: Country

Y-axis: Count of Order ID (or total orders)
### 2. Order Trend Over Time (Customer_Data.xlsx)

Visual Type: Line Chart

Purpose: Tracks the volume of customer orders received per date to reveal seasonal trends and peak activity.

Configuration:

X-axis: Date (formatted as Date data type and sorted chronologically in ascending order)

Y-axis: Count of Order ID 

### 3. Layoffs by Location (Employee_Layoffs.xlsx)

 Visual Type: Pie Chart

Purpose: Displays the proportional distribution of employee layoffs across different cities/locations.

Configuration:

Legend: Location
## Calculated Columns & DAX Measures

Calculated Column (Customer Data)

Replicates the Total Price column by multiplying unit quantity by unit price for each row:
   created Total Price = 'Customer Data'[Quantity] * 'Customer Data'[Price Per Unit ]

Other Foemulas are ;
  
  Total Sales = SUMX('Customer Data', 'Customer Data'[Quantity] * 'Customer Data'[Price Per Unit ])
  
  Largest Quantity = max('Customer Data'[Quantity])
  
  Smallest quantity = min('Customer Data'[Quantity])
  
  Missing Records = COUNTBLANK(Employee_Layoffs[Total_Laid_Off])
  
  Total sales = SUM('Customer Data'[Total Price ])
  
  Total_numof_rows = COUNTROWS('Customer Data')
  
  Valid Records = COUNT('Customer Data'[Quantity])

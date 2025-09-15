# oddball-code-challenge-repo-1757937348789-johnson-power-bi-developer

# Coding Challenge

## Problem Description
Hi Mike, this coding challenge is for the Power BI Developer position. You will be tasked with creating interactive dashboards and optimizing report performance using Power BI. Your DAX and SQL skills will be put to the test, along with your ability to integrate Azure services.

## Requirements
1. Create a Power BI report that includes:
   - Interactive dashboard visuals based on the provided data.
   - A data model that efficiently organizes the data for reporting.
   - Complex DAX measures for key metrics.
2. Optimize the report for performance.
3. Identify and fix the intentional bugs in the provided starter files.

## Technical Specifications
- You can use Power BI Desktop for this challenge.
- Ensure the report is visually appealing and user-friendly.
- The solution should be completed within 90 minutes.
- Use Azure integration for any data source connection.

## Starter Files

### File 1: SalesData.csv
```csv
OrderID,Product,Quantity,Price,Category
1,Widget A,10,20.50,Widgets
2,Widget B,5,15.75,Widgets
3,Gadget A,3,25.00,Gadgets
4,Gadget B,8,30.00,Gadgets
5,Widget A,2,20.50,Widgets
6,Widget C,0,10.00,Widgets
7,Gadget C,1,50.00,Gadgets
8,Widget B,4,15.75,Widgets
9,Gadget A,5,25.00,Gadgets
10,Widget C,7,10.00,Widgets
```

### File 2: DataModel.pbix
```json
{
  "model": {
    "tables": [
      {
        "name": "Sales",
        "columns": [
          { "name": "OrderID", "dataType": "Int64" },
          { "name": "Product", "dataType": "String" },
          { "name": "Quantity", "dataType": "Int32" },
          { "name": "Price", "dataType": "Currency" },
          { "name": "Category", "dataType": "String" }
        ]
      }
    ]
  },
  "measures": {
    "TotalSales": "SUM(Sales[Quantity] * Sales[Price])",
    "AverageSales": "AVERAGE(Sales[Price])",
    "TotalQuantity": "SUM(Sales[Quantity])"
  }
}
```

### File 3: AzureConnectionSettings.json
```json
{
  "dataSource": {
    "type": "AzureSQL",
    "connectionString": "Server=tcp:yourserver.database.windows.net;Database=yourdb;User ID=youruser;Password=yourpassword;Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;"
  },
  "query": "SELECT * FROM Sales"
}
```

## Sample Data
The `SalesData.csv` file contains sample sales data for widgets and gadgets, which you will use to build your Power BI report.

## Evaluation Criteria
1. Correctness of the DAX measures and their implementation.
2. Quality and interactivity of the Power BI dashboard.
3. Performance optimization of the report.
4. Ability to identify and fix bugs in the starter files.

## Submission Instructions
Please submit your Power BI report as a `.pbix` file along with any additional scripts or files you may have created. Ensure that the report is well-documented. Submit your files via email to the provided address.
# E-Commerce Analytics \| Power BI Executive Dashboard

An interactive Power BI business intelligence project designed to
explore e-commerce sales, customers, products, payments, marketing,
inventory, returns, and shipping operations.

## Project Overview

This project brings multiple e-commerce data sources together in a
relational Power BI data model and presents key business metrics through
an Executive Overview dashboard.

The dashboard includes interactive slicers and visuals to help users
explore performance across currencies, sales channels, and order
statuses.

## Dashboard Preview

Add your screenshots to the `Screenshots/` folder using the filenames
below, or update these paths to match your actual filenames.

### Executive Overview

![Executive Overview Dashboard](Screenshots/Executive_Dashboard.png)

### Power BI Data Model

![Power BI Data Model](Screenshots/Data_Model.png)

## Key Dashboard Features

-   **KPI cards:** Total Orders, Total Customers, Total Products,
    Average Order Value, and Total Units Sold.
-   **Sales by Payment Method:** Breakdown of sales across payment
    methods.
-   **Sales by Product Category:** Category-level sales comparison.
-   **Product-level analysis:** Sales comparison across products and
    categories.
-   **Monthly Sales Trend:** Time-based view of sales performance.
-   **Interactive slicers:** Currency, Sales Channel, and Order Status.

## Data Model

The Power BI model contains tables for the following business areas:

  Table                    Business area
  ------------------------ ---------------------------------------
  customers                Customer information
  Orders                   Order details
  Order_Items              Products and quantities within orders
  products                 Product information
  payments                 Payment transactions
  shipments                Shipping and delivery details
  returns                  Returned orders and products
  reviews                  Customer product reviews
  marketing_events         Marketing campaign and event data
  inventory_transactions   Inventory movements
  Date                     Date-based analysis

The model uses relationships between relevant tables to support
cross-table analysis. The `Date` table supports time-based reporting.

## Tools & Technologies

-   Microsoft Power BI Desktop
-   Power Query for data preparation and transformation
-   DAX for measures and KPI calculations
-   CSV files as data sources
-   Git and GitHub for version control and project sharing

## Repository Structure

``` text
E-Commerce-Analytics/
├── PowerBI/
│   └── Ecommerce_Analytics.pbix
├── Dataset/
│   └── CSV source files
├── Screenshots/
│   ├── Executive_Dashboard.png
│   └── Data_Model.png
├── README.md
└── .gitignore
```

> The filenames above are suggested examples. Update them to match the
> files in your project folder.

## How to View the Project

1.  Download or clone this repository.
2.  Open the `.pbix` file in Microsoft Power BI Desktop.
3.  If Power BI asks for the source CSV locations, update the data
    source paths to the `Dataset/` folder.
4.  Refresh the data.
5.  Explore the dashboard using the slicers and visuals.

## Important Notes

-   The Power BI report may use local file paths. Update the source
    paths after downloading the repository.
-   Check that the dataset is permitted to be shared publicly before
    uploading it.
-   Do not upload passwords, API keys, database credentials, or other
    confidential information.
-   GitHub blocks regular Git files larger than 100 MB. If the `.pbix`
    file exceeds this limit, use Git LFS or share the report through an
    appropriate alternative.

## Author

**Siva R**\
Data Analytics \| Business Intelligence \| Power BI \| SQL \| Python

------------------------------------------------------------------------

*This project was developed for learning, portfolio building, and
demonstrating e-commerce analytics and dashboard development skills.*

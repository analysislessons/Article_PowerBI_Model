# Power BI Multi-Table Data Model

This repository contains the resources for the "Building a Multi-Table Data Model in Power BI" lesson. It demonstrates how to transition from flat CSV files to a relational data model using either direct file imports or a PostgreSQL database, following a Star Schema architecture.

## Repository Contents

### Data Sources (CSV)
Normalized tables used to build the relational model:
*   `traffic_violations.csv`: The central fact table containing violation events.
*   `drivers.csv`: Dimension table with driver details.
*   `cars.csv`: Dimension table with vehicle information.
*   `locations.csv`: Dimension table with geographic data.
*   `violation_details.csv`: Dimension table with penalty points and fine amounts.

### Database Resources
*   `postgresql_schema.sql`: SQL script to create the tables and load the CSV data into a PostgreSQL database.

### Power BI File
*   `traffic_violations_model.pbix`: The final Power BI Desktop file containing the completed data model, dedicated Date table, and verification measures.

## How to Use These Resources

### Option A: Using CSV Files
1. Open Power BI Desktop.
2. Go to **Get Data** > **Text/CSV** and load all five CSV files.
3. Use the **Model View** to define relationships (Many-to-One, Single direction) between the fact table and dimensions.
4. Create a dedicated Date table using DAX: `Date = CALENDARAUTO()`.

### Option B: Using PostgreSQL
1. Run the `postgresql_schema.sql` script in your PostgreSQL environment to set up the database and load data.
2. In Power BI Desktop, go to **Get Data** > **PostgreSQL database**.
3. Connect to your local or remote instance and import the tables.
4. Define the Star Schema relationships and Date table as described in Option A.

## Key Learning Points
*   **Star Schema Design:** Organizing data into one fact table and multiple dimension tables.
*   **Time Intelligence:** Creating and marking a dedicated Date table for robust time-based analysis.
*   **DAX Measures:** Understanding the difference between implicit aggregation and explicit measures like `SUMX` with `RELATED` to handle filters flowing across the model.

---
*For the full step-by-step tutorial, visit [Analysis Lessons](https://www.analysis-lessons.com).*

Inventory Database Management System

Project Overview

This project demonstrates the development of a basic inventory management database using SQLite and SQL.

The database stores fictional retail product information, including product names, categories, prices, and available quantities.

The project was developed to practice database creation, data retrieval, inventory reporting, and basic data validation.

Technologies Used
	•	SQL
	•	SQLite
	•	DB Browser for SQLite
	•	macOS

Database Structure

The database contains a table named Products with five columns:

Column			Description
ProductID		Unique identifier for each product
ProductName		Name of the product
Category		Product category
Price			Product price
Quantity		Available inventory quantity

Sample Data

The database contains five fictional products:
	•	Lenovo Laptop
	•	Logitech Mouse
	•	Dell Monitor
	•	HP Keyboard
	•	USB-C Charger

SQL Skills Demonstrated
	•	CREATE TABLE — Created the Products table.
	•	INSERT INTO — Inserted five product records.
	•	SELECT — Retrieved product information.
	•	WHERE — Filtered products based on conditions.
	•	ORDER BY — Sorted products by price.
	•	GROUP BY — Summarized inventory by category.
	•	COUNT() — Counted product records.
	•	SUM() — Calculated inventory quantities and values.

Database Testing

The project includes SQL queries designed to:
	•	Verify the total number of product records.
	•	Identify missing product information.
	•	Calculate total inventory value.
	•	Identify negative prices or quantities.

The five sample products have a combined inventory value of $11,600.00.

Project Files
	•	inventory.db — SQLite database containing the Products table and sample records.
	•	create_tables.sql — SQL script for creating the Products table.
	•	sample_data.sql — SQL script for inserting sample product records.
	•	queries.sql — SQL queries for retrieving, sorting, filtering, summarizing, and testing inventory data.

How to Run the Project
	1	Download and install DB Browser for SQLite.
	2	Open inventory.db in DB Browser for SQLite.
	3	Navigate to the Execute SQL tab.
	4	Open queries.sql or copy individual queries into the SQL editor.
	5	Execute the queries and review the results.

To recreate the database from scratch, create a new SQLite database and execute create_tables.sql, followed by sample_data.sql.

Future Improvements
	•	Add Customers and Orders tables.
	•	Create relationships using primary and foreign keys.
	•	Implement SQL JOIN queries.
	•	Develop more advanced inventory reports.

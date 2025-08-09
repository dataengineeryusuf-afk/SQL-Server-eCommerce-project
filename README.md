## OverView 🛒 SQL Server eCommerce Backend Project

A comprehensive SQL Server-based backend for an eCommerce platform.  
This project covers **database design, schema creation, query development, stored procedures, analytics, and optimization** — perfect for enhancing mid-level SQL Server skills.

---

## 🚀 Features

- **Product Management** – Add, update, delete, and categorize products
- **Customer Management** – Store and manage customer details
- **Order Processing** – Handle customer orders and order details
- **Inventory Tracking** – Monitor stock levels and receive alerts
- **Sales Analytics** – Generate sales reports and identify top-selling products
- **Database Optimization** – Indexing, query optimization, and maintenance

---

## 🛠️ Technologies Used

- **SQL Server (T-SQL)**
- Stored Procedures, Views, and Functions
- Database Diagrams (ERD)
- Indexing & Query Optimization

---

## 📂 Project Structure

ecommerce-sql-server/
│── schema.sql # Creates database schema (tables, relationships, constraints)
│── data.sql # Inserts sample data for testing
│── procedures.sql # Stored procedures for CRUD operations and business logic
│── queries.sql # Common and advanced SQL queries for analytics
│── reports.sql # Scripts for monthly sales, top products, and inventory alerts
│── README.md # Project documentation
│── images/ # ER diagrams & screenshots
│ ├── er-diagram.png # Entity-Relationship Diagram
│ └── sample-report.png # Example report output


---

## 📋 Database Design

### **Entities**
- **Customers** – CustomerID, Name, Email, Address, CreatedDate
- **Products** – ProductID, Name, Description, Price, Stock, CategoryID
- **Categories** – CategoryID, Name, Description
- **Orders** – OrderID, CustomerID, OrderDate, TotalAmount, Status
- **OrderDetails** – OrderDetailID, OrderID, ProductID, Quantity, UnitPrice
- **Inventory** – ProductID, QuantityInStock, LastUpdated

### **Relationships**
- Customers can have multiple Orders
- Orders contain multiple OrderDetails
- Products belong to a Category and can appear in many OrderDetails

---

## 📊 Example Queries

**1️⃣ Top-Selling Products**
```sql
SELECT TOP 10 P.ProductID, P.Name, SUM(OD.Quantity) AS TotalSold
FROM OrderDetails OD
INNER JOIN Products P ON OD.ProductID = P.ProductID
GROUP BY P.ProductID, P.Name
ORDER BY TotalSold DESC;


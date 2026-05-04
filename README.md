# inventory-procurement-sql-analysis
End-to-end SQL project analyzing inventory and procurement performance

# Inventory & Procurement Analytics (SQL Project)

## 📌 Project Overview
This project analyzes inventory and procurement operations using SQL to identify stock risks, supplier performance issues, and spending patterns.  
The goal is to simulate real-world business analysis for inventory and supply chain management.

---

## 📊 Dataset Description

The project uses the following tables:

- **items_master** → Item details  
- **inventory_stock** → Current stock levels  
- **purchase_orders** → Procurement transactions  
- **goods_receipts** → Delivery tracking  
- **material_issues** → Consumption data  
- **suppliers** → Supplier information  

---

## 🛠️ SQL Skills Used

- Joins (INNER JOIN, LEFT JOIN)  
- Aggregations (SUM, COUNT, AVG)  
- Conditional logic (CASE WHEN)  
- Date functions (DATEDIFF, DATE_FORMAT)  
- GROUP BY and ORDER BY  
- HAVING clause  
- Database constraints (Primary & Foreign Keys)  

---

## 💡 SQL Highlights

- Identified **37 low stock items** using JOIN and filtering  
- Calculated **supplier delay percentage** using CASE WHEN  
- Analyzed **monthly procurement spend trends**  
- Detected **dead stock using DATEDIFF and HAVING**  
- Built **inventory turnover ratio** for performance analysis  

---

## 🔍 Key Analysis

- **Low Stock Items:** 37 items below reorder level  
- **Delayed Deliveries:** 120 delayed orders  
- **Partial Deliveries:** 20 incomplete orders  
- **Inventory Value:** 370,260  
- **Total Spend:** 839,495  
- **Dead Stock:** 5 slow-moving items  

---

## 📈 Business Insights

- High delayed deliveries indicate supplier inefficiencies  
- Low stock items increase risk of stockouts  
- Dead stock indicates capital lock-in and inefficiency  
- Inventory value reflects working capital usage  
- Procurement trends help in budgeting and cost control  

---

## 🧾 Sample SQL Query

```sql
SELECT
    i.item_id,
    i.item_name,
    s.current_stock,
    i.reorder_level
FROM items_master i
JOIN inventory_stock s
    ON i.item_id = s.item_id
WHERE s.current_stock < i.reorder_level;


## 👤 Author
Lokeswari

# 📦 Store Database Project  

## 🚀 Technologies Used  
- **XAMPP** (with Apache and MySQL)  
- **MySQL** as the Database Management System  

This project consists of creating a simple relational database named **`store`** containing three tables:  

- `product`  
- `customer`  
- `orders`  

The schema was designed following the relational model provided in the assignment.  

---

## 🛠️ Steps to Create the Database  

### 1️⃣ Create the Database  

CREATE DATABASE store;
USE store;

2️⃣ Create the Tables

🏷️ Product Table
CREATE TABLE product (
    product_id VARCHAR(20) PRIMARY KEY,
    product_name VARCHAR(20) NOT NULL,
    price INT CHECK (price > 0)   
);

👤 Customer Table

CREATE TABLE customer (
    customer_id VARCHAR(20) PRIMARY KEY,
    customer_name VARCHAR(20) NOT NULL,
    customer_tel INT 
    -- We should use VARCHAR instead of NUMBER for the customer_tel column, because phone numbers are identifiers, not values for calculation and add the CONSTRAINT UNIQUE
);

📑 Orders Table

CREATE TABLE orders (
    customer_id VARCHAR(20),
    product_id VARCHAR(20),
    quantity INT CHECK (quantity >= 0),
    total_amount INT CHECK (total_amount >= 0),
    FOREIGN KEY (customer_id) REFERENCES customer(customer_id),
    FOREIGN KEY (product_id) REFERENCES product(product_id)
);

🔄 Altering the Tables
➕ Add a Category column to Product

ALTER TABLE product ADD category VARCHAR(20);

📅 Add an OrderDate column to Orders with default value
Since we are using MySQL, CURRENT_DATE is used instead of SYSDATE.

ALTER TABLE orders ADD order_date DATE DEFAULT (CURRENT_DATE);

📌 Design Notes and Decisions

Data Types
IDs: VARCHAR(20) was chosen since they are textual identifiers.

Numerical values (price, quantity, total_amount): INT was used because we perform arithmetic operations on them.

Phone numbers: Although initially defined as NUMBER, it is better to use VARCHAR. Phone numbers are identifiers and not real numbers (we do not calculate with them).

Constraints
PRIMARY KEY → ensures unique identification of records.

NOT NULL → ensures mandatory fields.

CHECK → ensures that numeric values such as price and quantity remain positive.

UNIQUE → is more appropriate for customer_tel so that no two customers share the same phone number.

Optimization Consideration
Instead of VARCHAR(20) for integers, fields such as price or quantity can be defined as INT(6).
This helps optimize space usage while keeping values sufficient for this small database.

✅ Conclusion
This project demonstrates the creation of a small relational database using MySQL on XAMPP, following best practices for:

Correct choice of data types

Enforcement of integrity with primary keys, foreign keys, and constraints

Maintaining flexibility for future modifications using ALTER TABLE
# SQL Developer Internship - Task 6: Subqueries and Nested Queries

## 🎯 Objective

To demonstrate advanced query writing skills by using subqueries in different parts of a SQL statement, specifically in the SELECT, WHERE, and FROM clauses.

---

## ✅ Key Concepts Demonstrated

The submitted queries cover the required use cases for nested logic:

* **Subquery in WHERE:** Used to filter the customer list based on criteria from the `Orders` table (e.g., finding customers with high-value orders).
* **Subquery in FROM (Derived Table):** Used to calculate an aggregate metric (average order value) which is then used in the outer query to filter records.
* **Subquery in SELECT (Scalar Subquery):** Used to embed an aggregated value (total quantity sold) into the output of the main query for each product.
**Correlated Subquery Logic:** The subquery in the `SELECT` statement is a correlated subquery, which runs once for every row of the outer query.


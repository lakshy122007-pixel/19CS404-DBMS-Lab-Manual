# Experiment 5: Subqueries and Views

## AIM
To study and implement subqueries and views.

## THEORY

### Subqueries
A subquery is a query inside another SQL query and is embedded in:
- WHERE clause
- HAVING clause
- FROM clause

**Types:**
- **Single-row subquery**:
  Sub queries can also return more than one value. Such results should be made use along with the operators in and any.
- **Multiple-row subquery**:
  Here more than one subquery is used. These multiple sub queries are combined by means of ‘and’ & ‘or’ keywords.
- **Correlated subquery**:
  A subquery is evaluated once for the entire parent statement whereas a correlated Sub query is evaluated once per row processed by the parent statement.

**Example:**
```sql
SELECT * FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
### Views
A view is a virtual table based on the result of an SQL SELECT query.
**Create View:**
```sql
CREATE VIEW view_name AS
SELECT column1, column2 FROM table_name WHERE condition;
```
**Drop View:**
```sql
DROP VIEW view_name;
```

**Question 1**
--
-- Write the SQL query that achieves the selection of the "name" column from the "salesman" table (aliased as "s"), the "cust_name," "city," "grade," and "salesman_id" columns from the "customer" table (aliased as "c"), with a left join on the "salesman_id" column and a condition filtering for salesman_id values that have more than one associated customer.



```sql
SELECT s.name,c.cust_name,c.city,c.grade,c.salesman_id FROM Salesman s
LEFT JOIN Customer c ON s.salesman_id=c.salesman_id WHERE
s.salesman_id IN (SELECT salesman_id FROM Customer GROUP BY salesman_id HAVING COUNT(*)>1);
```

**Output:**

<img width="565" height="314" alt="image" src="https://github.com/user-attachments/assets/33f723d1-2e66-4436-8143-4b7d23909142" />

**Question 2**
---
-- SQL statement to generate a report with customer name, city, order number, order date, order amount, salesperson name, and commission to determine if any of the existing customers have not placed orders or if they have placed orders through their salesman or by themselves.



```sql
SELECT c.cust_name,c.city,o.ord_no,o.ord_date,o.purch_amt AS 'Order Amount',s.name,s.commission FROM customer c
LEFT JOIN orders o ON c.customer_id=o.customer_id LEFT JOIN salesman s ON o.salesman_id=s.salesman_id;
```

**Output:**

<img width="560" height="358" alt="image" src="https://github.com/user-attachments/assets/4d4efdfb-2482-4dfd-a6e1-f45a4547785b" />

**Question 3**
---
-- From the following tables write a SQL query to display the customer name, customer city, grade, salesman, salesman city. The results should be sorted by ascending customer_id.



```sql
SELECT c.cust_name,c.city,c.grade,s.name AS 'Salesman',s.city FROM customer c
JOIN salesman s ON c.salesman_id=s.salesman_id ORDER BY customer_id;
```

**Output:**

<img width="565" height="365" alt="image" src="https://github.com/user-attachments/assets/117ea16a-6d42-4026-8e49-135261620539" />

**Question 4**
---
-- Write the SQL query that achieves the selection of the date of birth from the "patients" table (aliased as "p") and all columns from the "appointments" table (aliased as "a"), with an inner join on the "patient_id" column and a condition filtering for patients with the first name 'Alice'.

PATIENTS TABLE:ATTRIBUTES - patient_id, first_name, last_name, date_of_birth, admission_date, discharge_date, doctor_id APPOINTMENTS TABLE:ATTRIBUTES - appointment_id, patient_id, doctor_id, appointment_date

```sql
SELECT p.date_of_birth,a.appointment_id,a.patient_id,a.doctor_id,a.appointment_date FROM PATIENTS p
INNER JOIN APPOINTMENTS a ON p.patient_id=a.patient_id WHERE p.first_name='Alice';
```

**Output:**

<img width="568" height="190" alt="image" src="https://github.com/user-attachments/assets/f1051427-a874-453e-a52c-ecea8a510719" />

**Question 5**
---
-- Write the SQL query that achieves the selection of the first name from the "patients" table (aliased as "patient_name"), with an inner join on the "patient_id" column and a condition filtering for test results with the test name 'Blood Pressure'.

PATIENTS TABLE:ATTRIBUTES - patient_id, first_name, last_name, date_of_birth, admission_date, discharge_date, doctor_id TEST_RESULT TABLES:ATTRIBUTES - result_id, patient_id, test_name, result, test_date

```sql
SELECT p.first_name AS 'patient_name' FROM PATIENTS p
INNER JOIN TEST_RESULTS t ON p.patient_id=t.patient_id WHERE t.test_name='Blood Pressure';
```

**Output:**

<img width="223" height="237" alt="image" src="https://github.com/user-attachments/assets/93449631-6df7-45bf-9027-9a024fb0d02f" />

**Question 6**
---
-- Write a SQL statement to join the tables salesman, customer and orders so that the same column of each table appears once and only the relational rows are returned.

Sample table: orders,customer,salesman

```sql
SELECT o.ord_no,o.purch_amt,o.ord_date,c.cust_name,c.city AS 'customer_city',c.grade,s.name AS 'salesman_name',s.city AS 'salesman_city',s.commission
FROM orders o JOIN customer c ON o.customer_id=c.customer_id JOIN salesman s ON c.salesman_id=s.salesman_id;
```

**Output:**

<img width="564" height="278" alt="image" src="https://github.com/user-attachments/assets/e84a42db-9568-446f-a831-139934d941b0" />

**Question 7**
---
-- Write the SQL query that achieves the selection of all columns from the "patients" table (aliased as "p"), with an inner join on the "patient_id" column and a condition filtering for test results with a test date between '2024-03-01' and '2024-03-31'.

PATIENTS TABLE:ATTRIBUTES - patient_id, first_name, last_name, date_of_birth, admission_date, discharge_date, doctor_id TEST_RESULT TABLES:ATTRIBUTES - result_id, patient_id, test_name, result, test_date

```sql
SELECT p.patient_id,p.first_name,p.last_name,p.date_of_birth,p.admission_date,p.discharge_date,p.doctor_id FROM PATIENTS p
INNER JOIN TEST_RESULTS t ON p.patient_id=t.patient_id WHERE t.test_date BETWEEN '2024-03-01' AND '2024-03-31';
```

**Output:**

<img width="564" height="167" alt="image" src="https://github.com/user-attachments/assets/d56e4c22-a124-4715-b719-5f50397b7d53" />

**Question 8**
---
-- Write the SQL query that achieves the selection of the "name" column from the "salesman" table (aliased as "s"), with a left join on the "salesman_id" column and a condition filtering for customers in the city 'London'.



```sql
SELECT s.name FROM salesman s LEFT JOIN customer c ON s.salesman_id=c.salesman_id WHERE c.city='London';
```

**Output:**

<img width="193" height="242" alt="image" src="https://github.com/user-attachments/assets/9e958e55-8a3d-4a94-9ea5-a110a23bd4b9" />

**Question 9**
---
-- From the following tables write a SQL query to find those orders where the order amount exists between 500 and 2000. Return ord_no, purch_amt, cust_name, city.

Sample table: customer,orders

```sql
SELECT o.ord_no,o.purch_amt,c.cust_name,c.city FROM orders o
JOIN  customer c ON o.customer_id=c.customer_id WHERE o.purch_amt BETWEEN 500 AND 2000;
```

**Output:**

<img width="556" height="216" alt="image" src="https://github.com/user-attachments/assets/8f992b2a-6014-44d1-bee9-24d8a4627348" />

**Question 10**
---
-- Write a SQL statement to make a report with customer name, city, order number, order date, and order amount in ascending order according to the order date to determine whether any of the existing customers have placed an order or not.

Sample table: orders,customer

```sql
SELECT c.cust_name,c.city,o.ord_no,o.ord_date,o.purch_amt AS 'Order Amount' FROM customer c
LEFT OUTER JOIN orders o ON c.customer_id=o.customer_id ORDER BY o.ord_date;
```

**Output:**

<img width="568" height="398" alt="image" src="https://github.com/user-attachments/assets/ce12c76f-656a-4a7c-96a6-1f0b5862a490" />


## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.

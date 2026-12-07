# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
--
-- How many appointments are scheduled for each patient? Sample table: Appointments Table


```sql
SELECT PatientID,COUNT(*) AS TotalAppointments FROM Appointments GROUP BY PatientID;
```

**Output:**

<img width="439" height="371" alt="image" src="https://github.com/user-attachments/assets/20b6261e-9509-438a-bcfe-87ce43bf7d84" />

**Question 2**
---
-- How many prescriptions were written for each medication? Sample table:Prescriptions Table



```sql
SELECT Medication,COUNT(*) AS TotalPrescriptions FROM Prescriptions GROUP BY Medication;
```

**Output:**

<img width="434" height="412" alt="image" src="https://github.com/user-attachments/assets/e962e164-f4b9-4450-8183-be8cb77e7274" />

**Question 3**
---
-- How many appointments are scheduled in each hour of the day? Sample table:Appointments Table



```sql
SELECT strftime('%H',AppointmentDateTime) AS HourOfDay,
COUNT(*) AS TotalAppointments FROM Appointments GROUP BY HourOfDay;
```

**Output:**

<img width="379" height="335" alt="image" src="https://github.com/user-attachments/assets/163106c2-7a18-4660-b498-df088917bfe8" />

**Question 4**
---
-- Write a SQL query to Calculate the average income of the employees with names starting with 'A': Table: employee



```sql
SELECT AVG(income) AS avg_income FROM employee WHERE name LIKE 'A%';
```

**Output:**

<img width="239" height="209" alt="image" src="https://github.com/user-attachments/assets/c674f459-0ad1-4e76-8f54-dbfd093e4c49" />

**Question 5**
---
-- Write a SQL query to Calculate the average email length (in characters) for people who lives in Mumbai city Table: customer



```sql
SELECT AVG(LENGTH(email)) AS avg_email_length_below_30 FROM customer WHERE city="Mumbai";
```

**Output:**

<img width="352" height="205" alt="image" src="https://github.com/user-attachments/assets/4a2f98b0-7166-4315-b9c7-4c85c7e0e478" />

**Question 6**
---
-- Write a SQL query to find the number of employees who are having the same age removing the duplicate values. Sample table: employee



```sql
SELECT COUNT(DISTINCT age) AS COUNT FROM employee;
```

**Output:**

<img width="261" height="214" alt="image" src="https://github.com/user-attachments/assets/347e80c3-d66c-4d83-9b53-23137c936125" />

**Question 7**
---
-- Write a SQL query to find the total amount of fruits with a unit type of 'LB'. Note: Inventory attribute contains amount of fruits



```sql
SELECT SUM(inventory) AS total FROM fruits WHERE unit='LB';
```

**Output:**

<img width="257" height="210" alt="image" src="https://github.com/user-attachments/assets/5e9ae590-a15a-413c-9e37-7be894c3df34" />

**Question 8**
---
-- Write the SQL query that accomplishes the grouping of data by age, calculates the average income for each age group, and includes only those age groups where the average income falls between 300,000 and 500,000.



```sql
SELECT age,AVG(income) AS 'AVG(income)' FROM employee
GROUP BY age HAVING AVG(income) BETWEEN 300000 AND 500000;
```

**Output:**

<img width="326" height="220" alt="image" src="https://github.com/user-attachments/assets/9c3da26e-4240-4ad1-8760-cf3a5db69070" />

**Question 9**
---
-- Write a SQL query to identify the cities (addresses) where the average salary is greater than Rs. 5000, as per the "customer1" table.



```sql
SELECT address,AVG(salary) AS 'AVG(salary)' FROM customer1
GROUP BY address HAVING AVG(salary)>5000;
```

**Output:**

<img width="329" height="277" alt="image" src="https://github.com/user-attachments/assets/195369cd-f346-4998-83e6-44f964b751da" />

**Question 10**
---
-- Write the SQL query that accomplishes the selection of number of products for each category from products table which includes only those products where the category ID is greater than 

```sql
SELECT category_id,COUNT(category_id) AS COUNT FROM products
GROUP BY category_id HAVING category_id>2;
```

**Output:**

<img width="320" height="223" alt="image" src="https://github.com/user-attachments/assets/49c35618-bfbb-4247-89d8-ca94879d458b" />


## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.

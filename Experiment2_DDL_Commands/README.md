# Experiment 2: DDL Commands

## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**
--
-- Question: Create a table named STUDENT with Roll_No, Name, Age and Department.

```sql
CREATE TABLE STUDENT (
    Roll_No NUMBER PRIMARY KEY,
    Name VARCHAR2(20),
    Age NUMBER,
    Department VARCHAR2(20)
);
```

**Output:**
<img width="947" height="251" alt="image" src="https://github.com/user-attachments/assets/d5ba1482-40a9-42ba-9419-e104374d63c4" />

**Question 2**
---
--Question 2: Add an Address column to the STUDENT table.

```sql
ALTER TABLE STUDENT
ADD Address VARCHAR2(30);

DESC STUDENT;
```

**Output:**

<img width="946" height="266" alt="image" src="https://github.com/user-attachments/assets/5743eb8c-1402-4fda-aed3-ae5ad95256cd" />

**Question 3**
---
-- Question 3: Change the size of the Name column to 40.

```sql
ALTER TABLE STUDENT
MODIFY Name VARCHAR2(40);

DESC STUDENT;
```

**Output:**

<img width="487" height="79" alt="image" src="https://github.com/user-attachments/assets/20fd8727-1896-4ff5-87ec-58afb8f215cb" />

**Question 4**
---
-- Question 4: Rename the Department column to Course.

```sql
-- ALTER TABLE STUDENT
RENAME COLUMN Department TO Course;

DESC STUDENT;
```

**Output:**

<img width="945" height="280" alt="image" src="https://github.com/user-attachments/assets/94640b8c-1e48-4dcd-a81c-1efc63a672ae" />

**Question 5**
---
-- Question 5: Remove the Address column from STUDENT.

```sql
ALTER TABLE STUDENT
DROP COLUMN Address;

DESC STUDENT;
```

**Output:**

<img width="943" height="299" alt="image" src="https://github.com/user-attachments/assets/cc4d7c6f-96e9-4985-a1a7-1770e8fe5091" />

**Question 6**
---
-- Question 6: Create an EMPLOYEE table with Employee_ID as primary key, Name as NOT NULL and Email as UNIQUE.

```sql
CREATE TABLE EMPLOYEE (
    Employee_ID NUMBER PRIMARY KEY,
    Name VARCHAR2(30) NOT NULL,
    Email VARCHAR2(40) UNIQUE
);
```

**Output:**

<img width="946" height="294" alt="image" src="https://github.com/user-attachments/assets/27d45451-7a8e-44ac-ba80-1c168f30c54e" />

**Question 7**
---
-- Question: Create a PRODUCT table where price must be greater than 0.

```sql
CREATE TABLE PRODUCT (
    Product_ID NUMBER PRIMARY KEY,
    Product_Name VARCHAR2(30),
    Price NUMBER CHECK (Price > 0)
);
```

**Output:**

<img width="937" height="360" alt="image" src="https://github.com/user-attachments/assets/2287868a-c3f9-44f7-95ab-bf8577209757" />

**Question 8**
---
-- Question 8: Create a CUSTOMER table with City having a default value of Chennai.

```sql
CREATE TABLE CUSTOMER (
    Customer_ID NUMBER PRIMARY KEY,
    Name VARCHAR2(30),
    City VARCHAR2(20) DEFAULT 'Chennai'
);

INSERT INTO CUSTOMER (Customer_ID, Name)
VALUES (1, 'Arun');

SELECT * FROM CUSTOMER;
```

**Output:**

<img width="932" height="202" alt="image" src="https://github.com/user-attachments/assets/f9a660fa-c494-4e11-8697-c678f7e63a27" />

**Question 9**
---
-- Question 9: Create DEPARTMENT and STAFF tables with Department_ID as a foreign key.

```sql
CREATE TABLE DEPARTMENT (
    Dept_ID NUMBER PRIMARY KEY,
    Dept_Name VARCHAR2(30)
);

CREATE TABLE STAFF (
    Staff_ID NUMBER PRIMARY KEY,
    Staff_Name VARCHAR2(30),
    Dept_ID NUMBER,
    FOREIGN KEY (Dept_ID)
    REFERENCES DEPARTMENT(Dept_ID)
);
```

**Output:**

<img width="486" height="164" alt="image" src="https://github.com/user-attachments/assets/75503ec0-e62f-4025-a296-7e2e9470a3b3" />

**Question 10**
---
-- Question 10: Rename CUSTOMER table to CLIENT and then drop it.

```sql
RENAME CUSTOMER TO CLIENT;

DROP TABLE CLIENT;
```

**Output:**

<img width="473" height="233" alt="image" src="https://github.com/user-attachments/assets/e9023890-0950-4e13-8a29-2286a839ba24" />


## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.

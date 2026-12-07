# Experiment 3: DML Commands

## AIM
To study and implement DML (Data Manipulation Language) commands.

## THEORY

### 1. INSERT INTO
Used to add records into a relation.
These are three type of INSERT INTO queries which are as
A)Inserting a single record
**Syntax (Single Row):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES (value_1, value_2, ...);
```
**Syntax (Multiple Rows):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES
(value_1, value_2, ...),
(value_3, value_4, ...);
```
**Syntax (Insert from another table):**
```sql
INSERT INTO table_name SELECT * FROM other_table WHERE condition;
```
### 2. UPDATE
Used to modify records in a relation.
Syntax:
```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;
```
### 3. DELETE
Used to delete records from a relation.
**Syntax (All rows):**
```sql
DELETE FROM table_name;
```
**Syntax (Specific condition):**
```sql
DELETE FROM table_name WHERE condition;
```
### 4. SELECT
Used to retrieve records from a table.
**Syntax:**
```sql
SELECT column1, column2 FROM table_name WHERE condition;
```
**Question 1**
--
-- Question: Create a STUDENT table and insert one student record.

```sql
CREATE TABLE STUDENT (
    ID NUMBER,
    NAME VARCHAR2(20),
    AGE NUMBER,
    DEPT VARCHAR2(20)
);

INSERT INTO STUDENT
VALUES (1, 'Arun', 19, 'AIML');

SELECT * FROM STUDENT;
```

**Output:**

<img width="938" height="413" alt="image" src="https://github.com/user-attachments/assets/85d97891-ce49-42dc-a2e2-8c18144a3caa" />

**Question 2**
---
-- Question: Insert three student records into STUDENT.

```sql
INSERT ALL
INTO STUDENT VALUES (2, 'Ravi', 20, 'CSE')
INTO STUDENT VALUES (3, 'Priya', 19, 'AIML')
INTO STUDENT VALUES (4, 'Sam', 21, 'IT')
SELECT * FROM DUAL;

SELECT * FROM STUDENT;
```

**Output:**

<img width="464" height="309" alt="image" src="https://github.com/user-attachments/assets/1358df15-d9de-49f3-91d3-fdbb14d8bc22" />

**Question 3**
---
-- Question: Update the age of student with ID 1 to 20.

```sql
UPDATE STUDENT
SET AGE = 20
WHERE ID = 1;

SELECT * FROM STUDENT;
```

**Output:**

<img width="933" height="355" alt="image" src="https://github.com/user-attachments/assets/7cfc2957-dfc7-4021-b8b1-e3002d546133" />

**Question 4**
---
-- Question: Delete the student whose ID is 4.

```sql
-- Paste your SQL code below for Question 4
```

**Output:**

<img width="914" height="171" alt="image" src="https://github.com/user-attachments/assets/68d9739a-1235-4dca-a3f5-36e9cc44f832" />

**Question 5**
---
-- Question: Display all records from the STUDENT table.

```sql
SELECT * FROM STUDENT;
```

**Output:**

<img width="914" height="171" alt="image" src="https://github.com/user-attachments/assets/68d9739a-1235-4dca-a3f5-36e9cc44f832" />

**Question 6**
---
-- Question: Display only student names and departments.

```sql
SELECT NAME, DEPT
FROM STUDENT;
```

**Output:**

<img width="917" height="103" alt="image" src="https://github.com/user-attachments/assets/f1d75eea-3b67-4d68-84f3-c716eea78f13" />

**Question 7**
---
-- Question: Display students whose age is greater than 19.

```sql
SELECT * FROM STUDENT
WHERE AGE > 19;
```

**Output:**

<img width="907" height="42" alt="image" src="https://github.com/user-attachments/assets/da260aa4-7783-4711-a093-82ae8657f2af" />

**Question 8**
---
-- Question: Update the age and department of student ID 2.

```sql
UPDATE STUDENT
SET AGE = 21, DEPT = 'AIML'
WHERE ID = 2;

SELECT * FROM STUDENT;
```

**Output:**

<img width="915" height="83" alt="image" src="https://github.com/user-attachments/assets/c6babd1a-bb0a-4f0c-8618-4f2ca64681e4" />

**Question 9**
---
-- Question: Copy all records from STUDENT into STUDENT_BACKUP.

```sql
CREATE TABLE STUDENT_BACKUP (
    ID NUMBER,
    NAME VARCHAR2(20),
    AGE NUMBER,
    DEPT VARCHAR2(20)
);

INSERT INTO STUDENT_BACKUP
SELECT * FROM STUDENT;

SELECT * FROM STUDENT_BACKUP;
```

**Output:**

<img width="939" height="154" alt="image" src="https://github.com/user-attachments/assets/eddfd35c-068d-4b5e-9dcf-796bdaa8469c" />

**Question 10**
---
-- Question: Delete all records from STUDENT_BACKUP.

```sql
DELETE FROM STUDENT_BACKUP;

SELECT * FROM STUDENT_BACKUP;
```

**Output:**

<img width="476" height="59" alt="image" src="https://github.com/user-attachments/assets/a1d50bc2-81f6-4cd1-a98f-0d4a696a6b38" />

## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.

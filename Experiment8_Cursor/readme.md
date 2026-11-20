# Experiment 8: PL/SQL Cursor Programs

## AIM
To write and execute PL/SQL programs using cursors and exception handling to manage runtime errors effectively and display appropriate messages.

## THEORY

In PL/SQL, cursors are used to handle query result sets row-by-row. 

There are two types of cursors:

- Implicit Cursors: Automatically created by PL/SQL for single-row queries.
- Explicit Cursors: Declared and controlled by the programmer for multi-row queries.

Types of Explicit Cursors:

1. Simple Cursor: Basic cursor to iterate over multiple rows.

2. Parameterized Cursor: Accepts parameters to filter the result dynamically.

3. Cursor FOR Loop: Simplifies cursor operations (open, fetch, close).

4. %ROWTYPE Cursor: Fetches entire row into a record using %ROWTYPE.

5. Cursor with FOR UPDATE: Used for row-level locking and updating the rows while looping.

**Syntax:**
```sql
DECLARE 
   <declarations section> 
BEGIN 
   <executable command(s)>
EXCEPTION 
   <exception handling> 
END;
```

### Basic Components of PL/SQL Block:

- DECLARE: Section to declare variables and constants.
- BEGIN: The execution section that contains PL/SQL statements.
- EXCEPTION: Handles errors or exceptions that occur in the program.
- END: Marks the end of the PL/SQL block.

**Exception Handling**

PL/SQL provides a robust mechanism to handle runtime errors using exception handling blocks. When an error occurs during execution, control is passed to the EXCEPTION section, where specific or general errors can be handled gracefully.

### Components of Exception Handling:
- Predefined Exceptions: Automatically raised by PL/SQL for common errors (e.g., NO_DATA_FOUND, TOO_MANY_ROWS, ZERO_DIVIDE).
- User-defined Exceptions: Declared explicitly in the declaration section using the EXCEPTION keyword.
- WHEN OTHERS: A generic handler for all exceptions not handled explicitly.

```sql
BEGIN
   -- Statements
EXCEPTION
   WHEN exception_name THEN
      -- Handling code
   WHEN OTHERS THEN
      -- Handling for unknown errors
END;
```

### **Question 1: Simple Cursor with Exception Handling**

**Write a PL/SQL program using a simple cursor to fetch employee names and designations from the `employees` table. Implement exception handling for the following cases:**

1. **NO_DATA_FOUND**: When no rows are fetched.
2. **OTHERS**: Any other unexpected errors during execution.

**Steps:**

- Create an `employees` table with fields `emp_id`, `emp_name`, and `designation`.
- Insert some sample data into the table.
- Use a simple cursor to fetch and display employee names and designations.
- Implement exception handling to catch the relevant exceptions and display appropriate messages.

**Code**
```
CREATE TABLE employees (
    emp_id NUMBER,
    emp_name VARCHAR2(30),
    designation VARCHAR2(30),
    salary NUMBER,
    dept_no NUMBER
);
INSERT INTO employees VALUES (1, 'Arun', 'Manager', 50000, 10);
INSERT INTO employees VALUES (2, 'Bala', 'Developer', 30000, 20);
INSERT INTO employees VALUES (3, 'Charan', 'Tester', 25000, 10);
INSERT INTO employees VALUES (4, 'Divya', 'Analyst', 40000, 30);

DECLARE
    CURSOR c1 IS
        SELECT emp_name, designation FROM employees;

    v_name employees.emp_name%TYPE;
    v_des employees.designation%TYPE;
BEGIN
    OPEN c1;

    LOOP
        FETCH c1 INTO v_name, v_des;
        EXIT WHEN c1%NOTFOUND;

        DBMS_OUTPUT.PUT_LINE(v_name || ' - ' || v_des);
    END LOOP;

    IF c1%ROWCOUNT = 0 THEN
        RAISE NO_DATA_FOUND;
    END IF;

    CLOSE c1;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('No employees found');

    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Error occurred');
END;
/
```
**Output:**  
The program should display the employee details or an error message.

<img width="474" height="367" alt="image" src="https://github.com/user-attachments/assets/da10ace6-ae93-45af-9b10-cc8fbd827e2b" />

---

### **Question 2: Parameterized Cursor with Exception Handling**

**Write a PL/SQL program using a parameterized cursor to retrieve and display employees with a salary in a given range. Implement exception handling for the following errors:**

1. **NO_DATA_FOUND**: When no employees meet the salary criteria.
2. **OTHERS**: For any unexpected errors during the execution.

**Steps:**

- Modify the `employees` table by adding a `salary` column.
- Insert sample salary values for the employees.
- Use a parameterized cursor to accept a salary range as input and fetch employees within that range.
- Implement exception handling to catch and display relevant error messages.

**Code**
```
DECLARE
    CURSOR c2 (min_sal NUMBER, max_sal NUMBER) IS
        SELECT * FROM employees
        WHERE salary BETWEEN min_sal AND max_sal;

    v_found NUMBER := 0;
BEGIN
    FOR emp IN c2(20000, 35000) LOOP
        DBMS_OUTPUT.PUT_LINE(
            emp.emp_name || ' - ' || emp.salary
        );
        v_found := v_found + 1;
    END LOOP;

    IF v_found = 0 THEN
        RAISE NO_DATA_FOUND;
    END IF;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('No employees found in this salary range');

    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Error occurred');
END;
/
```

**Output:**  
The program should display the employee details within the specified salary range or an error message if no data is found.

<img width="474" height="361" alt="image" src="https://github.com/user-attachments/assets/07c5833b-2463-4512-9f2e-78fd0f8b2bbe" />

---

### **Question 3: Cursor FOR Loop with Exception Handling**

**Write a PL/SQL program using a cursor FOR loop to retrieve and display all employee names and their department numbers from the `employees` table. Implement exception handling for the following cases:**

1. **NO_DATA_FOUND**: If no employees are found in the database.
2. **OTHERS**: For any other unexpected errors.

**Steps:**

- Modify the `employees` table by adding a `dept_no` column.
- Insert sample department numbers for employees.
- Use a cursor FOR loop to fetch and display employee names along with their department numbers.
- Implement exception handling to catch the relevant exceptions.

**Code**
```
DECLARE
    CURSOR c3 IS
        SELECT emp_name, dept_no FROM employees;

    v_found NUMBER := 0;
BEGIN
    FOR emp IN c3 LOOP
        DBMS_OUTPUT.PUT_LINE(
            emp.emp_name || ' - ' || emp.dept_no
        );
        v_found := v_found + 1;
    END LOOP;

    IF v_found = 0 THEN
        RAISE NO_DATA_FOUND;
    END IF;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('No employees found');

    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Error occurred');
END;
/
```
**Output:**  
The program should display employee names with their department numbers or the appropriate error message if no data is found.

<img width="474" height="368" alt="image" src="https://github.com/user-attachments/assets/8fb66145-4324-447c-8c0a-a963bd322f08" />

---

### **Question 4: Cursor with `%ROWTYPE` and Exception Handling**

**Write a PL/SQL program that uses a cursor with `%ROWTYPE` to fetch and display complete employee records (emp_id, emp_name, designation, salary). Implement exception handling for the following errors:**

1. **NO_DATA_FOUND**: When no employees are found in the database.
2. **OTHERS**: For any other errors that occur.

**Steps:**

- Modify the `employees` table by adding `emp_id`, `emp_name`, `designation`, and `salary` fields.
- Insert sample data into the `employees` table.
- Declare a cursor using `%ROWTYPE` to fetch complete rows from the `employees` table.
- Implement exception handling to catch the relevant exceptions and display appropriate messages.

**Code**
```
DECLARE
    CURSOR c4 IS
        SELECT * FROM employees;

    v_emp employees%ROWTYPE;
BEGIN
    OPEN c4;

    LOOP
        FETCH c4 INTO v_emp;
        EXIT WHEN c4%NOTFOUND;

        DBMS_OUTPUT.PUT_LINE(
            v_emp.emp_id || ' ' ||
            v_emp.emp_name || ' ' ||
            v_emp.designation || ' ' ||
            v_emp.salary
        );
    END LOOP;

    IF c4%ROWCOUNT = 0 THEN
        RAISE NO_DATA_FOUND;
    END IF;

    CLOSE c4;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('No employees found');

    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Error occurred');
END;
/
```
**Output:**  
The program should display employee records or the appropriate error message if no data is found.

<img width="475" height="362" alt="image" src="https://github.com/user-attachments/assets/e5fc11c0-284d-4739-a317-6eaf1b58482a" />

---

### **Question 5: Cursor with FOR UPDATE Clause and Exception Handling**

**Write a PL/SQL program using a cursor with the `FOR UPDATE` clause to update the salary of employees in a specific department. Implement exception handling for the following cases:**

1. **NO_DATA_FOUND**: If no rows are affected by the update.
2. **OTHERS**: For any unexpected errors during execution.

**Steps:**

- Modify the `employees` table to include a `dept_no` and `salary` field.
- Insert sample data into the `employees` table with different department numbers.
- Use a cursor with the `FOR UPDATE` clause to lock the rows of employees in a specific department and update their salary.
- Implement exception handling to handle `NO_DATA_FOUND` or other errors that may occur.

**Code**
```
DECLARE
    CURSOR c5 IS
        SELECT * FROM employees
        WHERE dept_no = 10
        FOR UPDATE;

    v_found NUMBER := 0;
BEGIN
    FOR emp IN c5 LOOP
        UPDATE employees
        SET salary = salary + (salary * 10 / 100)
        WHERE CURRENT OF c5;

        v_found := v_found + 1;
    END LOOP;

    IF v_found = 0 THEN
        RAISE NO_DATA_FOUND;
    END IF;

    DBMS_OUTPUT.PUT_LINE('Salary updated successfully');

    COMMIT;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('No employees found in this department');

    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Error occurred');
        ROLLBACK;
END;
/
```
**Output:**  
The program should update employee salaries and display a message, or it should display an error message if no data is found.

<img width="478" height="365" alt="image" src="https://github.com/user-attachments/assets/14ae71ad-d2ae-41b9-9948-83ede93b4dc7" />

---

## RESULT
Thus, the program successfully executed and displayed employee details using a cursor. 


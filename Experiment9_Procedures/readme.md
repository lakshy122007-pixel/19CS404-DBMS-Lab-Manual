# Experiment 9: PL/SQL – Procedures and Functions

## AIM
To understand and implement procedures and functions in PL/SQL for performing various operations such as calculations, decision-making, and looping.

---

## THEORY

PL/SQL (Procedural Language/SQL) extends SQL by adding procedural constructs like variables, conditions, loops, procedures, and functions. Procedures and functions are subprograms that help modularize the code and improve reusability.

### **Procedure**
A PL/SQL **procedure** is a subprogram that performs a specific action. It does not return a value directly but can return values using `OUT` parameters.

**Syntax:**
```sql
CREATE OR REPLACE PROCEDURE procedure_name (parameters)
IS
BEGIN
   -- statements
END;
```

To call the procedure

```sql
EXEC procedure_name(arguments);
```

### **Function**
A PL/SQL **function** is a subprogram that returns a single value using the RETURN keyword.

```sql
CREATE OR REPLACE FUNCTION function_name (parameters)
RETURN datatype
IS
BEGIN
   -- statements
   RETURN value;
END;
```

To call the function:

```sql
SELECT function_name(arguments) FROM DUAL;
```

Key Differences:

-A procedure does not return a value, whereas a function must return a value.
-Functions can be called from SQL queries, procedures cannot (in most cases).

## 1. Write a PL/SQL Procedure to Find the Square of a Number

### Steps:
- Create a procedure named `find_square`.
- Declare a parameter to accept a number.
- Inside the procedure, compute the square of the input number.
- Use `DBMS_OUTPUT.PUT_LINE` to display the result.
- Call the procedure with a number as input.

**Code** 
```
CREATE OR REPLACE PROCEDURE find_square(a NUMBER)
IS
    s NUMBER;
BEGIN
    s := a * a;
    DBMS_OUTPUT.PUT_LINE('Square of ' || a || ' is ' || s);
END;
/
EXEC find_square(6);
```
**Expected Output:**  
Square of 6 is 36

<img width="476" height="359" alt="image" src="https://github.com/user-attachments/assets/d08453f9-dc6c-43fd-9c9a-46e742f6a9d7" />

---

## 2. Write a PL/SQL Function to Return the Factorial of a Number

### Steps:
- Create a function named `get_factorial`.
- Declare a parameter to accept a number.
- Use a loop to calculate the factorial.
- Return the result using the `RETURN` statement.
- Call the function using a `SELECT` statement or in an anonymous block.

**Code**
```
CREATE OR REPLACE FUNCTION get_factorial(n NUMBER)
RETURN NUMBER
IS
    f NUMBER := 1;
BEGIN
    FOR i IN 1..n LOOP
        f := f * i;
    END LOOP;

    RETURN f;
END;
/
SELECT get_factorial(5) FROM DUAL;
```
**Expected Output:**  
Factorial of 5 is 120

<img width="475" height="359" alt="image" src="https://github.com/user-attachments/assets/fa416d10-bbf8-462a-9eab-e01c1a3e5864" />

---

## 3. Write a PL/SQL Procedure to Check Whether a Number is Even or Odd

### Steps:
- Create a procedure named `check_even_odd`.
- Accept an input parameter.
- Use the `MOD` function to check if the number is divisible by 2.
- Display whether it is Even or Odd using `DBMS_OUTPUT.PUT_LINE`.

**Code**
```
CREATE OR REPLACE PROCEDURE check_even_odd(n NUMBER)
IS
BEGIN
    IF MOD(n, 2) = 0 THEN
        DBMS_OUTPUT.PUT_LINE(n || ' is Even');
    ELSE
        DBMS_OUTPUT.PUT_LINE(n || ' is Odd');
    END IF;
END;
/
EXEC check_even_odd(12);
```
**Expected Output:**  
12 is Even

<img width="470" height="365" alt="image" src="https://github.com/user-attachments/assets/82a70850-bf55-4a5b-a26e-0296cd530415" />

---

## 4. Write a PL/SQL Function to Return the Reverse of a Number

### Steps:
- Create a function named `reverse_number`.
- Accept an input number as parameter.
- Use a loop to reverse the digits of the number.
- Return the reversed number.
- Call the function and display the output.

**Code**
```
CREATE OR REPLACE FUNCTION reverse_number(n NUMBER)
RETURN NUMBER
IS
    r NUMBER := 0;
    d NUMBER;
    temp NUMBER := n;
BEGIN
    WHILE temp > 0 LOOP
        d := MOD(temp, 10);
        r := r * 10 + d;
        temp := TRUNC(temp / 10);
    END LOOP;

    RETURN r;
END;
/
SELECT reverse_number(1234) FROM DUAL;
```
**Expected Output:**  
Reversed number of 1234 is 4321

<img width="491" height="362" alt="image" src="https://github.com/user-attachments/assets/2ceed9dc-9fcd-4fd0-8cf5-62ff434bdfc5" />

---

## 5. Write a PL/SQL Procedure to Display the Multiplication Table of a Number

### Steps:
- Create a procedure named `print_table`.
- Accept an input number.
- Use a loop from 1 to 10 to multiply the input number.
- Display the multiplication results using `DBMS_OUTPUT.PUT_LINE`.

**Code**
```
CREATE OR REPLACE PROCEDURE print_table(n NUMBER)
IS
BEGIN
    FOR i IN 1..10 LOOP
        DBMS_OUTPUT.PUT_LINE(n || ' x ' || i || ' = ' || (n * i));
    END LOOP;
END;
/
EXEC print_table(5);
```

**Expected Output:**  
Multiplication table of 5:  

<img width="492" height="355" alt="image" src="https://github.com/user-attachments/assets/566a2e09-af33-4888-b160-615e89c2be05" />


## RESULT
Thus, the PL/SQL programs using procedures and functions were written, compiled, and executed successfully.

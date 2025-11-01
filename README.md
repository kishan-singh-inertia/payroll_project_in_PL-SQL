#Payroll project in PL/SQL.

# Payroll Management System.

## 📘 Overview
This project implements a **Payroll Management System** using PL/SQL.  
It includes tables for employees, performance reviews, payroll records, and audit logs.  
Additionally, it defines a trigger to log salary changes and a PL/SQL package to process monthly payrolls, calculate bonuses, and sum total salaries.

---

## 🧱 Database Schema

The database consists of the following main tables:
1. **employees** – Stores employee details, department, base salary, and status.
2. **performance** – Holds performance ratings and bonus percentages.
3. **payroll** – Contains monthly salary payments and bonus calculations.
4. **audit_log** – Tracks salary changes for auditing purposes.

---

## ⚙️ Triggers and Packages

### 🔹 Trigger: `tr_salary_update`
Automatically records changes to an employee’s base salary in the `audit_log` table.

### 🔹 Package: `pkg_payroll`
Contains the following components:
- **Function `calc_bonus`** – Calculates employee bonus based on performance rating.
- **Procedure `process_monthly_payroll`** – Processes payroll for active employees and applies bonuses.
- **Procedure `total_salary`** – Calculates the total salary of all employees.

---

## 🧠 Logic Summary
- Bonus percentage depends on employee rating:
  - Rating ≥ 9 → 20% bonus
  - Rating ≥ 7 → 10% bonus
  - Else → 5% bonus
- Payroll is processed only for active employees.
- Audit logs capture every base salary modification automatically.

---

## 📄 Full SQL Script
```
-- Table creation.

CREATE TABLE employees (
    emp_id        NUMBER PRIMARY KEY,
    emp_name      VARCHAR2(100),
    department    VARCHAR2(50),
    base_salary   NUMBER(10,2),
    join_date     DATE,
    status        VARCHAR2(10) DEFAULT 'ACTIVE'
);



CREATE TABLE performance (
    emp_id        NUMBER REFERENCES employees(emp_id),
    review_month  VARCHAR2(10),
    rating        NUMBER(2),
    bonus_percent NUMBER(5,2),
    CONSTRAINT pk_perf PRIMARY KEY (emp_id, review_month)
);



CREATE TABLE payroll (
    pay_id        NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    emp_id        NUMBER REFERENCES employees(emp_id),
    salary_paid   NUMBER(10,2),
    pay_month     VARCHAR2(10),
    processed_on  DATE DEFAULT SYSDATE
);




CREATE TABLE audit_log (
    log_id        NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    emp_id        NUMBER,
    old_salary    NUMBER(10,2),
    new_salary    NUMBER(10,2),
    changed_on    DATE DEFAULT SYSDATE
);



-- Write a trigger to update a audit_log on base_salary update.

CREATE OR REPLACE TRIGGER tr_salary_update
BEFORE UPDATE OF base_salary ON employees
FOR EACH ROW 
BEGIN
    INSERT INTO audit_log (emp_id,old_salary,new_salary)
    VALUES (:OLD.emp_id,:OLD.base_salary,:NEW.base_salary);
END;
/

-- Create a package to process monthly payroll, calculate bonus and calculate sum of total salary .

CREATE OR REPLACE PACKAGE pkg_payroll AS
    FUNCTION calc_bonus(p_emp_id NUMBER, p_month VARCHAR2) RETURN NUMBER;
    PROCEDURE process_monthly_payroll(p_month VARCHAR2);
    PROCEDURE total_salary;
END pkg_payroll;
/


CREATE OR REPLACE PACKAGE BODY pkg_payroll AS

    FUNCTION calc_bonus(p_emp_id NUMBER, p_month VARCHAR2) 
    RETURN NUMBER AS
        v_bonus NUMBER :=0;
        v_rating performance.rating%TYPE;
    BEGIN
        SELECT rating into v_rating FROM performance 
        WHERE emp_id = p_emp_id AND review_month=p_month;
        IF v_rating >= 9 THEN 
            v_bonus := 0.20;
        ELSIF v_rating >= 7 THEN
            v_bonus := 0.10;
        ELSE 
            v_bonus :=0.05;
        END IF;
        RETURN v_bonus;
    EXCEPTION
        WHEN NO_DATA_FOUND THEN 
            RETURN 0;
    END calc_bonus;


    PROCEDURE process_monthly_payroll(p_month VARCHAR2) AS
        TYPE emp_rec IS RECORD (
            emp_id employees.emp_id%TYPE,
            base_salary employees.base_salary%TYPE
        );
        TYPE emp_tab IS TABLE OF  emp_rec;
        v_emps emp_tab;
    BEGIN
        SELECT emp_id,base_salary 
        BULK COLLECT INTO v_emps FROM employees 
        WHERE status='ACTIVE';

        FORALL i IN 1..v_emps.COUNT SAVE EXCEPTIONS
            INSERT INTO payroll(emp_id, salary_paid, pay_month)
            VALUES(v_emps(i).emp_id, v_emps(i).base_salary + 
                    (v_emps(i).base_salary * calc_bonus(v_emps(i).emp_id, p_month)), p_month);
        COMMIT;
    EXCEPTION
        WHEN OTHERS THEN
            ROLLBACK;
            DBMS_OUTPUT.PUT_LINE('ERROR' || SQLERRM);
    END process_monthly_payroll;

    --Procedure to do the same as Select sum(salary) from employees;

    PROCEDURE total_salary as
        v_total NUMBER :=0;
        v_sal NUMBER;
        CURSOR c IS SELECt base_salary FROM employees;
    BEGIN
        OPEN c;
        LOOP 
            FETCH c INTO v_sal;
            EXIT WHEN c%NOTFOUND;
            v_total := v_total + v_sal;
        END LOOP;
        CLOSE c;
        DBMS_OUTPUT.PUT_LINE('Total Salary.' || v_total);
    END total_salary;
END pkg_payroll;
/


```

---


This project demonstrates the use of **PL/SQL** features like packages, triggers, bulk operations, exception handling, and cursors for an efficient payroll system.

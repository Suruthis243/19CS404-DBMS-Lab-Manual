# Experiment 6: Joins

## AIM
To study and implement different types of joins.

## THEORY

SQL Joins are used to combine records from two or more tables based on a related column.

### 1. INNER JOIN
Returns records with matching values in both tables.

**Syntax:**
```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

### 2. LEFT JOIN
Returns all records from the left table, and matched records from the right.

**Syntax:**

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```
### 3. RIGHT JOIN
Returns all records from the right table, and matched records from the left.

**Syntax:**

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```
### 4. FULL OUTER JOIN
Returns all records when there is a match in either left or right table.

**Syntax:**

```sql
SELECT columns
FROM table1
FULL OUTER JOIN table2
ON table1.column = table2.column;
```

**Question 1**


<img width="1362" height="462" alt="image" src="https://github.com/user-attachments/assets/08544525-bc0b-4698-a772-db9775d47501" />

```
SELECT 
    p.first_name AS patient_name,
    t.*
FROM 
    patients p
INNER JOIN 
    test_results t ON p.patient_id = t.patient_id
WHERE 
    t.test_name = 'Blood Pressure';
```
**Output:**


<img width="1301" height="265" alt="image" src="https://github.com/user-attachments/assets/d4303813-ce72-47a4-b0c1-fe2d5d352e2b" />



**Question 2**


<img width="947" height="926" alt="image" src="https://github.com/user-attachments/assets/24595906-6ca6-44ea-ba7d-f4d72967727a" />

```
SELECT 
    o.ord_no,
    o.ord_date,
    o.purch_amt,
    c.cust_name AS "Customer Name",
    c.grade,
    s.name AS "Salesman",
    s.commission
FROM orders o
JOIN customer c
    ON o.customer_id = c.customer_id
JOIN salesman s
    ON o.salesman_id = s.salesman_id;
```
**Output:**


<img width="1347" height="825" alt="image" src="https://github.com/user-attachments/assets/034e58a5-6bf6-4ce9-84d8-03d05f28a5e4" />


**Question 3**


<img width="1327" height="277" alt="image" src="https://github.com/user-attachments/assets/30d32a2d-269c-4cca-8849-0f50aa0d9661" />

```
SELECT c.cust_name, s.name
FROM customer c
LEFT JOIN salesman s ON c.salesman_id = s.salesman_id
WHERE c.city = s.city;
```
**Output:**


<img width="607" height="367" alt="image" src="https://github.com/user-attachments/assets/7d4e6320-f0f0-4bfd-9b9d-ee0415c73748" />


**Question 4**


<img width="1347" height="471" alt="image" src="https://github.com/user-attachments/assets/95ce82e0-4d7e-43c0-8d4b-ff55e08f9796" />

```
SELECT 
    n.*
FROM 
    nurses n
INNER JOIN 
    departments d ON n.department_id = d.department_id
WHERE 
    d.department_name = 'Pediatrics';
```
**Output:**


<img width="1241" height="767" alt="image" src="https://github.com/user-attachments/assets/edc75356-67ce-44c5-a00d-84b546e87b8e" />

**Question 5**


<img width="1097" height="652" alt="image" src="https://github.com/user-attachments/assets/31c29792-29fa-4ab6-adad-14e3f39efba2" />

```
SELECT c.cust_name, c.city, c.grade, s.name AS Salesman, s.city
FROM customer c
JOIN salesman s
ON c.salesman_id = s.salesman_id
ORDER BY c.customer_id ASC;
```
**Output:**


<img width="1212" height="617" alt="image" src="https://github.com/user-attachments/assets/2a7c6be4-1837-4537-9022-3fa4ae8eb237" />



**Question 6**


<img width="1287" height="640" alt="image" src="https://github.com/user-attachments/assets/37ee3ce2-5472-4997-868b-fe007e92a481" />

```
SELECT 
    c.cust_name AS "Customer Name",
    c.city AS "city",
    s.name AS "Salesman",
    s.commission
FROM 
    customer c
INNER JOIN 
    salesman s ON c.salesman_id = s.salesman_id
WHERE 
    s.commission > 0.12;
```
**Output:**


<img width="1037" height="506" alt="image" src="https://github.com/user-attachments/assets/bb38e4f6-143a-4707-86af-a3aea8e70e4d" />



**Question 7**


<img width="1357" height="335" alt="image" src="https://github.com/user-attachments/assets/893747ad-318b-4a3f-81bb-301fbcf6126c" />

```
SELECT c.cust_name, o.ord_no, o.ord_date, o.purch_amt
FROM customer AS c
LEFT JOIN orders AS o
ON c.customer_id = o.customer_id
WHERE o.purch_amt > 1000;
```
**Output:**


<img width="955" height="427" alt="image" src="https://github.com/user-attachments/assets/cc969244-b4fb-4427-bdae-5fac53db59c4" />



**Question 8**


<img width="927" height="662" alt="image" src="https://github.com/user-attachments/assets/8de0f2a3-517d-4707-b2ce-beb5779b47b0" />

```
SELECT 
    c.cust_name AS "Customer Name", 
    c.city, 
    s.name AS "Salesman", 
    s.commission
FROM 
    customer c
LEFT JOIN 
    salesman s ON c.salesman_id = s.salesman_id;
```
**Output:**

<img width="967" height="587" alt="image" src="https://github.com/user-attachments/assets/19cf1600-4a6b-4bab-8dec-233ca0c65462" />


**Question 9**


<img width="1370" height="607" alt="image" src="https://github.com/user-attachments/assets/144cab65-af20-4f4d-909e-f60ca49c24bb" />

```
SELECT 
    c.cust_name AS "Customer Name", 
    c.city AS "city", 
    s.name AS "Salesman", 
    s.city AS "city", 
    s.commission
FROM 
    customer c
JOIN 
    salesman s ON c.salesman_id = s.salesman_id
WHERE 
    c.city <> s.city AND s.commission > 0.12;
```
**Output:**


<img width="1092" height="417" alt="image" src="https://github.com/user-attachments/assets/e8f6b6df-84ff-4a1b-b0d8-bdd9b9af9d7f" />


**Question 10**


<img width="1321" height="482" alt="image" src="https://github.com/user-attachments/assets/d685c9ad-bdd5-4f1a-a42c-aafc5cc27351" />

```
SELECT 
  p.first_name AS patient_name,
  d.first_name AS doctor_name
FROM 
  patients p
INNER JOIN 
  doctors d 
ON 
  p.doctor_id = d.doctor_id
WHERE 
  p.discharge_date IS NULL;
```
**Output:**


<img width="632" height="337" alt="image" src="https://github.com/user-attachments/assets/da0fd100-81d5-4884-b193-9c4b1e6ac8f9" />


## RESULT
Thus, the SQL queries to implement different types of joins have been executed successfully.

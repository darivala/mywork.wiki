You have two tables
emp(emp_id,name,age,address)
sales(emp_id,sales_amt,sales_date)

Print emp_id,emp_name,sales_amt,sales_amt(running_total of the employee's sales incrementally)

```sql
SELECT 
    e.emp_id,
    e.emp_name AS emp_name,
    s.sales,
    SUM(s.sales) OVER (
        PARTITION BY e.emp_id 
        ORDER BY s.sales_date
    ) AS running_total
FROM employee e
JOIN sales s 
    ON e.emp_id = s.emp_id
ORDER BY e.emp_id, s.sales_date;
```
e.emp_id → SQL first groups and sorts all rows by employee ID.
So all records for the same employee appear together.
s.sales_date → Within each employee’s records, rows are further sorted by the date of sale (oldest to newest by default).

emp_id | emp_name | sales | running_total <br>
-- | -- | -- | -- <br>
101 | Alice | 200 | 200 <br>
101 | Alice | 1000 | 1200 <br>
202 | Sam | 1500 | 1500 <br>
202 | Sam | 300 | 1800 <br>
303 | Mark | 1500 | 1500 <br>

emp_id | emp_name <br>
-- | -- <br>
101 | Alice <br>
202 | Sam <br>
303 | Mark <br>

emp_id | sales | sales_date <br>
-- | -- | -- <br>
101 | 1000 | 2026-1-30 <br>
202 | 1500 | 2026-1-28 <br>
101 | 200 | 2026-1-14 <br>
202 | 300 | 2026-1-29 <br>
303 | 1500 | 2026-1-15 <br>
304 | 2000 | 2026-1-16 <br>
 
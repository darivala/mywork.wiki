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
emp_id | emp_name | sales | running_total <br>
-- | -- | -- | -- <br>
101 | Alice | 200 | 200 <br>
101 | Alice | 1000 | 1200 <br>
202 | Sam | 1500 | 1500 <br>
202 | Sam | 300 | 1800 <br>
303 | Mark | 1500 | 1500 <br>


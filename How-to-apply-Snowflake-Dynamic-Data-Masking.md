
> USE ROLE ACCOUNTADMIN;

-- 1. Create custom roles for testing
> CREATE ROLE IF NOT EXISTS hr_full_access;
> CREATE ROLE IF NOT EXISTS hr_analyst;

-- Grant roles to your current user for testing
> SET my_user = CURRENT_USER();
> GRANT ROLE hr_full_access TO USER IDENTIFIER($my_user);
> GRANT ROLE hr_analyst TO USER IDENTIFIER($my_user);

-- 2. Create sample table and insert data
> CREATE OR REPLACE TABLE employee_pii (
>     emp_id INT,
>     emp_name VARCHAR,
>     ssn VARCHAR
> );

> INSERT INTO employee_pii (emp_id, emp_name, ssn) VALUES
>     (1, 'Alice Smith', '123-45-6789'),
>     (2, 'Bob Jones',   '987-65-4321');

-- Grant SELECT privileges on the table to both roles
> SET my_db = CURRENT_DATABASE();
> SET my_schema = CURRENT_SCHEMA();

> GRANT USAGE ON DATABASE IDENTIFIER($my_db) TO ROLE hr_full_access;
> GRANT USAGE ON SCHEMA IDENTIFIER($my_schema) TO ROLE hr_full_access;
> GRANT SELECT ON TABLE employee_pii TO ROLE hr_full_access;

> GRANT USAGE ON DATABASE IDENTIFIER($my_db) TO ROLE hr_analyst;
> GRANT USAGE ON SCHEMA IDENTIFIER($my_schema) TO ROLE hr_analyst;
> GRANT SELECT ON TABLE employee_pii TO ROLE hr_analyst;

> CREATE OR REPLACE MASKING POLICY ssn_mask AS (val VARCHAR) RETURNS VARCHAR ->
>   CASE
>     WHEN CURRENT_ROLE() IN ('HR_FULL_ACCESS', 'ACCOUNTADMIN') THEN val
>     ELSE '***-**-' || RIGHT(val, 4)
>   END;
  
> ALTER TABLE employee_pii 
>   MODIFY COLUMN ssn 
>   SET MASKING POLICY ssn_mask;

> USE ROLE hr_full_access;
> SELECT * FROM employee_pii;

<img alt="image" src="https://github.com/user-attachments/assets/b0d893ab-b7a3-4334-98f2-f1270be49d6e" />

> USE ROLE hr_analyst;
> SELECT * FROM employee_pii;

<img alt="image" src="https://github.com/user-attachments/assets/94da803a-9b9c-49a1-9468-2237aa8b56b8" />






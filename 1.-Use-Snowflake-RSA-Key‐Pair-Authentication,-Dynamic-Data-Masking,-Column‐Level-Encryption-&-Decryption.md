# Architecture

<img alt="image" src="https://github.com/user-attachments/assets/b40cdd19-c7e1-4f64-b810-8b5adeda0246" />

# Concepts

## RSA key pair, Public Key, and Private Key

RSA (named after its creators Ron Rivest, Adi Shamir, and Leonard Adleman) is one of the first and most widely used asymmetric encryption algorithms for secure data transmission.

RSA key pair consists of two mathematically linked cryptographic keys used for secure communication, authentication, and encryption: a Public Key and a Private Key.
* It relies on asymmetric cryptography: what one key does, only the other key in the pair can undo.

Public Key is one half of an asymmetric cryptographic key pair (the other half being the Private Key).
* While a Private Key acts like a physical door key that you keep secret, a Public Key acts like a public lock or mailbox slot—anyone can inspect it, use it, or drop messages into it, but only the owner of the matching Private Key can open it.

Private Key is the secret half of an asymmetric cryptographic key pair. While the public key is shared freely, the private key must never be shared, transmitted, or exposed to anyone under any circumstances.
* If someone gains access to your private key, they can impersonate you, decrypt your private communications, access restricted servers, or authorize transactions on your behalf.

<img alt="image" src="https://github.com/user-attachments/assets/d035f339-0ef5-4116-a555-1225077d6b81" />

# Use Snowflake RSA Key‐Pair Authentication

## Generate Encrypted Private Key

VS Code > Git Bash

> openssl genrsa 2048 | openssl pkcs8 -topk8 -inform PEM -out rsa_key.p8 -nocrypt

**Private key "rsa_key.p8"**

> -----BEGIN PRIVATE KEY-----
> MIIEvgIBADANBgkqhkiG9w0BAQEFAASCBKgwggSkAgEAAoIBAQDOEfBrr5CdYCOR
> SPaIzhIItUOpo7oYOIQj2KNiDnQ7Y5eq6vNw5h0NFTYHseIFz6ggyeZsBlffPjON
> •••••••••••••••

## Generate Public Key
	
> openssl rsa -in rsa_key.p8 -pubout -out rsa_key.pub

**Public key "rsa_key.pub"**

> -----BEGIN PUBLIC KEY-----
> MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAzhHwa6+QnWAjkUj2iM4S
> CLVDqaO6GDiEI9ijYg50O2OXqurzcOYdDRU2B7HiBc+oIMnmbAZX3z4zjc/K4vDE
> •••••••••••••••
> -----END PUBLIC KEY-----

## Create role

**1. Create the functional role**

> USE ROLE SECURITYADMIN;

> CREATE ROLE IF NOT EXISTS TRANSFORMER_DEV
>     COMMENT = 'Functional role for dbt and transformation pipelines in Development';

**2. Grant the role to SYSADMIN to maintain Snowflake role hierarchy management**

> GRANT ROLE TRANSFORMER_DEV TO ROLE SYSADMIN;

## Grant permissions to role

**1. Grant Warehouse privileges (to run queries)**

> USE ROLE SYSADMIN;

> GRANT USAGE ON WAREHOUSE COMPUTE_WH TO ROLE TRANSFORMER_DEV;

**2. Grant READ access to Raw Source Data (e.g., Fivetran raw data)**

> GRANT USAGE ON DATABASE ELS_SOURCE_SYSTEMS_DB_DEV TO ROLE TRANSFORMER_DEV;
> GRANT USAGE ON ALL SCHEMAS IN DATABASE ELS_SOURCE_SYSTEMS_DB_DEV TO ROLE TRANSFORMER_DEV;
> GRANT SELECT ON ALL TABLES IN DATABASE ELS_SOURCE_SYSTEMS_DB_DEV TO ROLE TRANSFORMER_DEV;
> GRANT SELECT ON ALL VIEWS IN DATABASE ELS_SOURCE_SYSTEMS_DB_DEV TO ROLE TRANSFORMER_DEV;

**Ensure future raw tables created by loading tools are automatically readable**

> GRANT SELECT ON FUTURE TABLES IN DATABASE ELS_SOURCE_SYSTEMS_DB_DEV TO ROLE TRANSFORMER_DEV;
> GRANT SELECT ON FUTURE VIEWS IN DATABASE ELS_SOURCE_SYSTEMS_DB_DEV TO ROLE TRANSFORMER_DEV;

## Create user with RSA public key

**Create a new user configured with the public key**

> USE ROLE ACCOUNTADMIN;

> CREATE USER dbt_service_user
>     RSA_PUBLIC_KEY = 'MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAzhHwa6+QnWAjkUj2iM4S
> CLVDqaO6GDiEI9ijYg50O2OXqurzcOYdDRU2B7HiBc+oIMnmbAZX3z4zjc/K4vDE
> •••••••••••••••' -- Paste single-line string here
>     DEFAULT_ROLE = 'TRANSFORMER_DEV'
>     DEFAULT_WAREHOUSE = 'COMPUTE_WH'
>     MUST_CHANGE_PASSWORD = FALSE;

## Grant role to user

**Grant required operational roles to the new user**

> GRANT ROLE TRANSFORMER_DEV TO USER dbt_service_user;

# Use Snowflake Dynamic Data Masking

**1. Create custom roles for testing**

> USE ROLE ACCOUNTADMIN;

> CREATE ROLE IF NOT EXISTS hr_full_access;
> CREATE ROLE IF NOT EXISTS hr_analyst;

**Grant roles to your current user for testing**

> SET my_user = CURRENT_USER();
> GRANT ROLE hr_full_access TO USER IDENTIFIER($my_user);
> GRANT ROLE hr_analyst TO USER IDENTIFIER($my_user);

**2. Create sample table and insert data**

> CREATE OR REPLACE TABLE employee_pii (
>     emp_id INT,
>     emp_name VARCHAR,
>     ssn VARCHAR
> );

> INSERT INTO employee_pii (emp_id, emp_name, ssn) VALUES
>     (1, 'Alice Smith', '123-45-6789'),
>     (2, 'Bob Jones',   '987-65-4321');

**Grant SELECT privileges on the table to both roles**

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

# Use Column‐Level Encryption & Decryption (User‐Controlled)

> USE ROLE ACCOUNTADMIN;

> CREATE OR REPLACE TABLE customer_pii (
>     customer_id INT,
>     customer_name VARCHAR,
>     ssn_encrypted BINARY -- Encrypted output is stored as BINARY
> );

**Define a passphrase (In practice, pass this via session variable or application logic)**

> SET encryption_key = 'MySecretEncryptionPassphrase123!';

> INSERT INTO customer_pii (customer_id, customer_name, ssn_encrypted)
> SELECT 
>     101, 
>     'Jane Doe', 
>     ENCRYPT('123-45-6789', $encryption_key);

> SELECT customer_id, customer_name, ssn_encrypted 
> FROM customer_pii;

<img alt="image" src="https://github.com/user-attachments/assets/efae179f-f8f9-4cd4-9f55-432490196d77" />

> SELECT 
>     customer_id,
>     customer_name,
>     TO_VARCHAR(DECRYPT(ssn_encrypted, $encryption_key), 'utf-8') AS ssn_decrypted
> FROM customer_pii;

<img alt="image" src="https://github.com/user-attachments/assets/07795e7a-938e-4324-8dd9-359069214e06" />





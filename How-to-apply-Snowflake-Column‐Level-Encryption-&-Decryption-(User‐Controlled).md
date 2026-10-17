





> USE ROLE ACCOUNTADMIN;

> CREATE OR REPLACE TABLE customer_pii (
>     customer_id INT,
>     customer_name VARCHAR,
>     ssn_encrypted BINARY -- Encrypted output is stored as BINARY
> );

-- Define a passphrase (In practice, pass this via session variable or application logic)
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


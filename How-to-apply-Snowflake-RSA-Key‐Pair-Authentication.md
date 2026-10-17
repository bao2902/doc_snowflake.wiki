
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

# Prerequisites

## 1. Generate an Encrypted Private Key (Recommended)

VS Code > Git Bash

> openssl genrsa 2048 | openssl pkcs8 -topk8 -inform PEM -out rsa_key.p8 -nocrypt

**Private key "rsa_key.p8"**

> -----BEGIN PRIVATE KEY-----
> MIIEvgIBADANBgkqhkiG9w0BAQEFAASCBKgwggSkAgEAAoIBAQDOEfBrr5CdYCOR
> SPaIzhIItUOpo7oYOIQj2KNiDnQ7Y5eq6vNw5h0NFTYHseIFz6ggyeZsBlffPjON
> •••••••••••••••

## 2. Generate the Public Key
	
> openssl rsa -in rsa_key.p8 -pubout -out rsa_key.pub

**Public key "rsa_key.pub"**

> -----BEGIN PUBLIC KEY-----
> MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAzhHwa6+QnWAjkUj2iM4S
> CLVDqaO6GDiEI9ijYg50O2OXqurzcOYdDRU2B7HiBc+oIMnmbAZX3z4zjc/K4vDE
> •••••••••••••••
> -----END PUBLIC KEY-----

# How to apply Snowflake RSA Key-Pair Authentication

## Create role

> USE ROLE SECURITYADMIN;

-- 1. Create the functional role
> CREATE ROLE IF NOT EXISTS TRANSFORMER_DEV
>     COMMENT = 'Functional role for dbt and transformation pipelines in Development';

-- 2. Grant the role to SYSADMIN to maintain Snowflake role hierarchy management
> GRANT ROLE TRANSFORMER_DEV TO ROLE SYSADMIN;

## Grant permissions to role

USE ROLE SYSADMIN;

-- 1. Grant Warehouse privileges (to run queries)
> GRANT USAGE ON WAREHOUSE COMPUTE_WH TO ROLE TRANSFORMER_DEV;

-- 2. Grant READ access to Raw Source Data (e.g., Fivetran raw data)
> GRANT USAGE ON DATABASE ELS_SOURCE_SYSTEMS_DB_DEV TO ROLE TRANSFORMER_DEV;
> GRANT USAGE ON ALL SCHEMAS IN DATABASE ELS_SOURCE_SYSTEMS_DB_DEV TO ROLE TRANSFORMER_DEV;
> GRANT SELECT ON ALL TABLES IN DATABASE ELS_SOURCE_SYSTEMS_DB_DEV TO ROLE TRANSFORMER_DEV;
> GRANT SELECT ON ALL VIEWS IN DATABASE ELS_SOURCE_SYSTEMS_DB_DEV TO ROLE TRANSFORMER_DEV;

-- Ensure future raw tables created by loading tools are automatically readable
> GRANT SELECT ON FUTURE TABLES IN DATABASE ELS_SOURCE_SYSTEMS_DB_DEV TO ROLE TRANSFORMER_DEV;
> GRANT SELECT ON FUTURE VIEWS IN DATABASE ELS_SOURCE_SYSTEMS_DB_DEV TO ROLE TRANSFORMER_DEV;

## Create user with RSA public key

USE ROLE ACCOUNTADMIN;

-- Create a new user configured with the public key
> CREATE USER dbt_service_user
>     RSA_PUBLIC_KEY = 'MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAzhHwa6+QnWAjkUj2iM4S
> CLVDqaO6GDiEI9ijYg50O2OXqurzcOYdDRU2B7HiBc+oIMnmbAZX3z4zjc/K4vDE
> •••••••••••••••' -- Paste single-line string here
>     DEFAULT_ROLE = 'TRANSFORMER_DEV'
>     DEFAULT_WAREHOUSE = 'COMPUTE_WH'
>     MUST_CHANGE_PASSWORD = FALSE;

## Grant role to user

-- Grant required operational roles to the new user
> GRANT ROLE TRANSFORMER_DEV TO USER dbt_service_user;

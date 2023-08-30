# Questions
## How many "organizations" are there for the company?
## How many accounts are there per organizations?
## What is the limit for the number of accounts an admin can create per organization?
## How many users are there with ORGADMIN role?
## Is snowflake account Azure AD integrated?
## Is there MFA enabled?
## What is the version of Snowflake used for the account?
## Is privatelink used for Snowflake connectivity? 
## Is customer managed keys used for Snowflake databases?
## Is external storage used or internal storage for data load/unload?
## Is network policy applied at the account level of user level?
## Snowflake does not support IPv6 in network policies.


# Org Structure Security: Single or Multiple Accounts?
- How to solve prod, non-prod, dev with a single account?
- How to keep isolation between different businesses?
- How to offer data location restrictions in a multi-region company? Account in different regions? 
- How to charge back when we have only one Snowflake account?

# OrgAdmin Role
- Use Orgadmin role to manage organization’s account

# Infrastructure Security
## Data Storage
- which cloud are you using? AWS, Azure, GCP? S3 in AWS, Azure Blobs in Azure, and GCS in GCP

## Accessing Data
- privatelink not supported everywhere - AWS and Azure only
- A Snowflake account is deployed within a VPC/VNET and is behind a LB.

# What version of Snowflake do you have?
## Standard Multi-tenant Deployment
- Access to SnowFlake VPC is accessed via app layer.
- Data not encrypted within VPC
- Each account uses their own S3 bucket and data warehouse
- Does not meet HIPAA standard.
- customer connection over the internet

## Business Critical
- data within the VPC is also encrypted
- offer tri-secret security feature
- offer encryption using customer managed keys
- customer connection over the internet

## Virtual Private Snowflake
- Dedicated VPC, not shared with any other customers
- customer connection over the internet

## PrivateLink
- customer connection over private link.

# Access to historical data
## Where to store back ups?
- internal backup or external backup?

## UNDROP table
change the parameter data_retention_time_in_days for the specified object. 
ALTER TABLE customer SET data_retention_time_in_days=30;

## Fail Safe
- 7 days

# Notes
- there is no direct access to Snowflake VPC
- data is decrypted in VMs memory
- virtual warehouse is ephemeral


# Data Encryption
- Snowflake out-of-the-box encryption
## Data in Transit
- typically queries to Snowflake is sent over the Internet, results are sent back internet as well
- MITM could be a risk
- Snowflake encrypts all communications by default
- Snowflake does not allow non-encrypted comm.

## Data at Rest
- Snowflake provide end-to-end encryption
- Data is encrypted at rest and only decrypted by the memory of virtual warehouse.
- Data can be loaded to Snowflake by using SQL statement like INSERT or UPDATE
- Data can be moved to Snowflake by uploading files first into a "STAGE" and then copying files into Snowflake tables.

## Uploading files to STAGE
- uploading and copying are two separate operations in Snowflake
- Files can reside in the stage for a very long time
- Stage must be protected with strong authentication/authorization

### Types of Staging areas
- Internal Stage - staging provided by Snowflake. This stage can be used when no other storage is available.
- Customer provided storage - S3 or Blob storage

## Internal Storage / Snowflake Provided storage
- Snowflake automatically encrypts all files before loading to a table
### User stage
- stage area allocated for each and every individual user
- data/files are only accessible to a single user
- PUT file:///tmp/data/salary.csv @~
### Table Stage
- staging area for each table
- data may be copied by many users
- USE ORGDATA.PUBLIC;
  PUT file:///tmp/data/salary.csv @%salary;
### Named storage
- can be created, configured and shared
- CREATE STAGE employees
- PUT file:///tmp/data/salary.csv @salary

## Customer provided storage
- customer must decide what files to encrypt
- No encryption -> not recommended
- SSE - use encryption provided by the cloud provider
- CSE - client side encryption - most secure

### Examples
```
aws s3 cp --sse AES256 salary.csv s3://security/hr/

at Snowflake:

CREATE STAGE hrdata
  url='s3://security/hr/'
  credentials=(aws_key_id='<KEY_ID>' aws_secret_key='<SECRET_KEY>')
  encryption=(type = 'AWS_SSE_S3');
```

## Storage Integration
- with storage integration, there is no need to include credentials in queries
- customer must ensure what types of data are loaded to the storage.

# Snowflake Key - Wrapping
- Master Key
- DEK - data encryption key

## Hierarchical Key Model
- File Key - used to encrypt/decrypt individual table files. keys are encrypted and stored in the files metadata!
- Table Master Key - used to encrypt/decrypt file keys
- Account Master Key - used to encrypt/decrypt table master keys
- Root keys - Used to encrypt and decrypt the account master keys. Only reside in a HSM module. Root key is the only key that is stored in clear text and never leaves the hardware module.

- Snowflake automatically rotates the account and table master keys when they are more than 30 days old
- periodic re-keying - table files that were encrypted with keys that were retired over a year ago are automatically re-encrypted using new keys

# Unloading data from Snowflake
- GET @%salary file:///tmp/data/salary.csv
- COPY INTO @hrdata/salary-out.csv FROM salary

# External Tables
- Snowflake can access files located in external stages by creating an external table.\
- CREATE EXTERNAL TABLE
- Read only table, slower, used with data lake
- Access to these files must be restricted and monitored

# Customer Managed Keys
## Are you using Customer Managed Keys?
- Tri-secret Secure
- With Tri-Secret Secure, data in Snowflake can't be decrypted without the approval of a customer
- If there is data breach, customer can block Snowflake from decrypting data

# Application Level Encryption
- application level encryption is a client side encryption and provides greater control without sharing any keys to Snowflake
- user encrypts data before uploading to Snowflake
- con is that it will make harder for the end user to analyze the data

# Authentication
=================
## User Management in Snowflake
- can be manually created (local to Snowflake)
- can be integrated with an identity provider - Azure AD or Okta
```
CREATE USER snowuser PASSWORD='snow';
```

- There is no password policy on the password. It could allow a very weak password for a new user.
- Use MFA/2FA

## User Provisioning
- Centralized management of user creation, modification and removal
- Snowflake supports Okta, Azure AD which enables SSO and enforcement of authentication policy.
## SCIM integration (System for Cross Domain Identity Management)
- create a security integration of SCIM type
- Assign a role
- Generate API access token
## User Provisioning using SQL integration
### Snowflake's Built in Authentication
- easy to configure and use
- basic auth enables users to enter passwd in the UI or in the SnowSQL commandline.
- least desired, no option to set password length and expiry
### Password policy enforcement
- when a user is created initially, Snowflake does not validate the password strength
- once created however, Snowflake enforces strong password - 8 char, 1 digit, 1 uppercase, 1 lowercase
- set the MUST_CHANGE_PASSSWORD parameter to true whenever a new user is created.
- CLIENT_SESSION_KEEP_ALIVE set to FALSE

# MFA in Snowflake
- MFA support in Snowflake is both for web UI and the SnowSQL commandline
- supports caching of MFA tokens, which can be turned off using ALLOW_CLIENT_MFA_CACHING parameter

# SSO Integration
There are two type of services:
- The identity provider (Azure AD, OKTA - they use SAML 2.0)
- The service provider (Snowflake)
- Easy to enforce session timeout, MFA, auditing
- NOTE: when moving to SSO, we should disable local authentication by:
```
ALTER USER basu SET PASSWORD='';
```

## Key Pair Authentication

# Network Access Control
------------------------------
## Account level
allow access from any IP in the IP range, inserted within the CIDR format, of 1.2.3.0 to 1.2.3.255, excluding 1.2.3.1:
```
CREATE NETWORK POLICY candy_office
ALLOWED_IP_LIST = ('1.2.3.0/24')
BLOCKED_IP_LIST = ('1.2.3.1/32');
ALTER ACCOUNT SET NETWORK_POLICY="branch_office";
```
## User level network policy
```
ALTER USER BASU SET NETWORK_POLICY='branch_OFFICE';
```
## Limitations with network level policy
- no granularity: no groups in Snowflake
- no-support for IPv6

# Private Link Integration
-----------------
- Privatelink is only supported for the Business Critical plan.

# Authorization - Data Access Control

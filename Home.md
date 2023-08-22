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
-


# AWS Serverless Data Pipeline: S3 to S3 ETL with Notifications

This project implements a fully serverless, end-to-end data pipeline on AWS. It automates ingesting raw CSV data, performing ETL (Extract, Transform, Load) operations with AWS Glue (including duplicate removal), storing the processed data, and sending notifications at critical stages.

## Table of Contents

- [Project Overview](#project-overview)
- [Architecture](#architecture)
- [Features](#features)
- [Components Used](#components-used)
- [Setup and Deployment](#setup-and-deployment)
  - [Prerequisites](#prerequisites)
  - [S3 Buckets Configuration](#s3-buckets-configuration)
  - [AWS Lambda Function](#aws-lambda-function)
  - [AWS SNS Topic](#aws-sns-topic)
  - [AWS EventBridge Rules](#aws-eventbridge-rules)
  - [AWS Glue ETL Job](#aws-glue-etl-job)
  - [CloudWatch Log Groups](#cloudwatch-log-groups)
- [How It Works](#how-it-works)
- [Usage](#usage)
- [Screenshots](#screenshots)
- [Monitoring](#monitoring)
- [Future Enhancements](#future-enhancements)

---

## Project Overview

This solution demonstrates a scalable serverless pipeline for handling CSV data ingestion, transformation, and storage within an S3 data lake architecture. By leveraging AWS services, the pipeline minimizes operational overhead, ensures high availability, and provides clear, actionable notifications for file uploads and ETL job statuses.

---

## Architecture

The pipeline is organized as follows:

1. **S3 Input Bucket (Data Lake Raw Layer):**  
   Stores raw CSV data uploaded by users.

2. **AWS Lambda (`activate-s3`):**  
   Triggered by S3 object creation, launches the AWS Glue ETL job.

3. **AWS SNS Topic (`s3-glue-s3_notifications`):**  
   Sends notifications about S3 uploads and Glue job statuses to email subscribers.

4. **AWS Glue ETL Job (`s3-Glue-s3 ETL`):**  
   - **Extract:** Reads CSV from the S3 input bucket.  
   - **Transform:** Cleans data by removing duplicate records.  
   - **Load:** Writes cleaned data to the S3 load bucket.

5. **S3 Load Bucket (Data Warehouse Layer):**  
   Stores processed, de-duplicated data for downstream consumption.

6. **AWS EventBridge:**  
   Monitors Glue job states and triggers SNS notifications on job success or failure.

7. **Amazon CloudWatch:**  
   Aggregates logs from Lambda and Glue for end-to-end monitoring and troubleshooting.

---

## Features

- **Automated Data Ingestion:**  
  New CSV files in S3 are processed automatically.

- **Data Transformation:**  
  Duplicate records are removed via AWS Glue ETL.

- **Serverless Architecture:**  
  Uses Lambda, S3, Glue, SNS, and EventBridge for a robust, cost-effective solution.

- **Real-time Notifications:**  
  Email alerts for:
  - Successful file uploads to S3 input bucket
  - Glue ETL job completion (success/failure)

- **Centralized Logging:**  
  All activities are captured in CloudWatch for easy monitoring.

---

## Components Used

- **AWS S3:** Raw/processed data storage.
- **AWS Lambda:** Triggers Glue jobs on S3 events.
- **AWS Glue:** ETL operations.
- **AWS SNS:** Email notification delivery.
- **AWS EventBridge:** Event-driven automation for Glue job status.
- **Amazon CloudWatch:** Logging and monitoring.

---

## Setup and Deployment

### Prerequisites

- Active AWS account
- (Optional) AWS CLI configured
- Familiarity with AWS S3, Lambda, Glue, SNS, EventBridge

### S3 Buckets Configuration

Create two S3 buckets:
- **Input Bucket:** (e.g., `your-input-data-lake-bucket`) for raw CSV files
- **Load Bucket:** (e.g., `your-processed-data-warehouse-bucket`) for processed data

Configure an S3 event notification on the input bucket to trigger the `activate-s3` Lambda on new object creation.

### AWS Lambda Function (`activate-s3`)

- **Create Lambda Function:**  
  - Name: `activate-s3`  
  - Runtime: Python 3.9+  
  - Execution Role: Permissions for `glue:StartJobRun` and writing logs to CloudWatch
- **Lambda Code:**  
  - Provided in `lambda_function.py` (see repository)
- **Attach S3 Trigger:**  
  - Configure for "All object create events" on the input bucket

### AWS SNS Topic (`s3-glue-s3_notifications`)

- **Create SNS Topic:** Name: `s3-glue-s3_notifications`
- **Create Subscription:**  
  - Protocol: Email  
  - Endpoint: your email address (confirm via email)

### AWS EventBridge Rules

**Rule 1: Glue Job Success Notification**
```json
{
  "source": ["aws.glue"],
  "detail-type": ["Glue Job State Change"],
  "detail": {
    "state": ["SUCCEEDED"],
    "jobName": ["s3-Glue-s3 ETL"]
  }
}
```
Target: SNS Topic (`s3-glue-s3_notifications`)

**Rule 2: Glue Job Failure Notification**
```json
{
  "source": ["aws.glue"],
  "detail-type": ["Glue Job State Change"],
  "detail": {
    "state": ["FAILED"],
    "jobName": ["s3-Glue-s3 ETL"]
  }
}
```
Target: SNS Topic (`s3-glue-s3_notifications`)

### AWS Glue ETL Job (`s3-Glue-s3 ETL`)

- **Create Glue ETL Job:**  
  - Name: `s3-Glue-s3 ETL`
  - Type: Spark ETL
  - IAM Role: Permissions for both S3 buckets, CloudWatch logging, Glue service actions
- **Configure ETL:**  
  - Source: S3 Input Bucket  
  - Transform: Drop Duplicates  
  - Target: S3 Load Bucket  
  - Format: Parquet (recommended) or CSV

**Screenshot: AWS Glue ETL Visual Workflow**  
<img width="1912" height="756" alt="ETL pipeline implemented using Amazon Glue" src="https://github.com/user-attachments/assets/73cf7c33-1a7f-4f25-b500-56a9c0db47b7" />

### CloudWatch Log Groups

CloudWatch log groups are auto-created for Lambda and Glue; set appropriate retention as needed.

**Screenshot: CloudWatch Log Groups**  
<img width="1912" height="862" alt="Cloud Watch Datapipeline monitoring" src="https://github.com/user-attachments/assets/6ec59013-1489-4ccd-9a7f-4f7b9ffc6e2b" />

---

## How It Works

1. **Data Ingestion:**  
   User uploads a CSV (e.g., `data.csv`) to the S3 input bucket.

2. **Lambda Trigger:**  
   S3 `ObjectCreated` event triggers the `activate-s3` Lambda function.

3. **Glue Job Initiation:**  
   Lambda invokes the `s3-Glue-s3 ETL` Glue job.

4. **ETL Process:**  
   Glue reads the new S3 data, removes duplicates, and writes cleaned data to the S3 load bucket.

5. **EventBridge Monitoring:**  
   EventBridge monitors the Glue job state.

6. **SNS Notifications:**  
   - On job **success**, EventBridge triggers SNS to email subscribers.
   - On job **failure**, EventBridge triggers SNS to email subscribers.

**Screenshot: Setup SNS Notification Service**  
<img width="1916" height="808" alt="AWS SNS topics" src="https://github.com/user-attachments/assets/9d7380a6-71ba-4d26-801f-430e7b27dc18" />

**Screenshot: SNS Notification Service via Emails**  
<img width="1916" height="645" alt="AWS notification" src="https://github.com/user-attachments/assets/091d00c3-b9b4-4dc9-816f-fa5aef71ee2d" />

7. **Logging:**  
   All Lambda and Glue activities are logged in CloudWatch.

**Screenshot: Automated the workflow using AWS Lambda Serverless functions**  
<img width="1531" height="818" alt="Automated the workflow using lambda function" src="https://github.com/user-attachments/assets/cace4e3a-3e5e-4fb9-b5b3-3b5360835bb9" />

---

## Usage

1. **Prepare your data:**  
   Have your CSV file ready to upload.

2. **Upload to S3:**  
   Place your CSV in the S3 input bucket.

3. **Monitor Notifications:**  
   Check your email for SNS notifications about the S3 upload (if enabled) and Glue ETL job status.

4. **Verify Processed Data:**  
   After success, check the S3 load bucket for de-duplicated, processed data.

**Screenshot: Load Processed Data Into AWS S3 (Data Warehouse Bucket)**  
<img width="1907" height="752" alt="Transformed data loaded into the destination data warehouse(We Use S3)" src="https://github.com/user-attachments/assets/8ca5f3d6-379e-4181-9817-c1aba7b73afc" />

---

## Screenshots

- **AWS Glue ETL Visual Workflow:**  
  ![ETL pipeline implemented using Amazon Glue](https://github.com/user-attachments/assets/73cf7c33-1a7f-4f25-b500-56a9c0db47b7)
- **CloudWatch Log Groups:**  
  ![Cloud Watch Datapipeline monitoring](https://github.com/user-attachments/assets/6ec59013-1489-4ccd-9a7f-4f7b9ffc6e2b)
- **SNS Notification Service:**  
  ![AWS SNS topics](https://github.com/user-attachments/assets/9d7380a6-71ba-4d26-801f-430e7b27dc18)
- **SNS Notification Email:**  
  ![AWS notification](https://github.com/user-attachments/assets/091d00c3-b9b4-4dc9-816f-fa5aef71ee2d)
- **Lambda Workflow Automation:**  
  ![Automated the workflow using lambda function](https://github.com/user-attachments/assets/cace4e3a-3e5e-4fb9-b5b3-3b5360835bb9)
- **Processed Data in S3:**  
  ![Transformed data loaded into the destination data warehouse(We Use S3)](https://github.com/user-attachments/assets/8ca5f3d6-379e-4181-9817-c1aba7b73afc)

---

## Monitoring

- All AWS Lambda and Glue job logs are available in CloudWatch.
- SNS notifications provide immediate feedback on pipeline success or failure.

---

## Future Enhancements

- Support for additional data sources (e.g., JSON, Parquet).
- Advanced data transformations and validations.
- Integration with downstream analytics tools.
- Enhanced error handling and retry mechanisms.

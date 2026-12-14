# 🏗️ AWS Construction Permits ETL Pipeline

**aws-permits-pipeline**

An automated **serverless ETL pipeline** that ingests construction permit data from the **Los Angeles Open Data Portal**, processes it on AWS, and loads it into an **Amazon RDS PostgreSQL/PostGIS** database.

Once deployed, the pipeline **fetches fresh data daily**, stores raw files in S3, and loads structured geospatial data into PostgreSQL for analytics and GIS workloads.

---

## 📌 Background

> *“The Department of Building and Safety issues permits for the construction, remodeling, and repair of buildings and structures in the City of Los Angeles. Permits are categorized into building, electrical, and mechanical permits.”*
> — Los Angeles Open Data Portal

The dataset includes detailed permit records for **residential and commercial construction projects**, including spatial attributes suitable for geospatial analysis.

---

## 📊 Data Source

* **Los Angeles Building & Safety Permit Data**
* CSV download (~500MB):

  ```
  https://data.lacity.org/api/views/yv23-pmwf/rows.csv?accessType=DOWNLOAD
  ```

---

## 🏗️ Architecture Overview

**Internet → AWS Lambda → Amazon S3 → Amazon RDS (PostgreSQL + PostGIS)**

* **Lambda (fetchData):** Downloads the latest permit data
* **S3:** Stores raw CSV files
* **Lambda (loadData):** Loads and transforms data into PostgreSQL
* **RDS PostgreSQL/PostGIS:** Stores structured and geospatial data
* **CloudFormation + Serverless:** Infrastructure as Code & deployment

---

## 🧰 Built With

* **AWS Services**

  * Lambda
  * S3
  * RDS (PostgreSQL + PostGIS)
  * Parameter Store
* **Infrastructure**

  * CloudFormation
  * Serverless Framework
* **Languages & Libraries**

  * Python
  * psycopg2
  * PostGIS

---

## 🚀 Getting Started

### ✅ Prerequisites

Make sure the following are installed and configured:

* [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html) + credentials
* [Serverless Framework](https://www.serverless.com/framework/docs/getting-started/)
* [Docker](https://docs.docker.com/get-docker/)

---

### ⚙️ Environment Setup

1. **Clone the repository**

   ```bash
   git clone \
     --branch master --single-branch --depth 1 --no-tags \
     https://github.com/GhostCompiler123/aws-permits-pipeline.git
   ```

2. **Install Serverless Python plugin**

   ```bash
   cd aws-permits-pipeline
   npm install --save serverless-python-requirements
   ```

3. **Set environment parameters**

   ```bash
   bash scripts/set_parameters.sh
   ```

   > *(Optional)* Edit `set_parameters.sh` to customize database name, user, and password.

---

## ☁️ Deploy AWS Infrastructure

### 1️⃣ Deploy RDS (CloudFormation)

Choose **one** of the following:

**RDS only (fastest)**

```bash
aws --region us-east-1 cloudformation deploy \
  --template-file cfn/rds.yml \
  --capabilities CAPABILITY_NAMED_IAM \
  --stack-name aws-permits-pipeline
```

**RDS with VPC + Read Replica**

```bash
aws --region us-east-1 cloudformation deploy \
  --template-file cfn/rds-vpc.yml \
  --capabilities CAPABILITY_NAMED_IAM \
  --stack-name aws-permits-pipeline-vpc
```

> ⚠️ If deploying without VPC, ensure port **5432** is open in the default security group.

---

### 2️⃣ Deploy Lambda Functions

```bash
cd src/functions
serverless deploy
```

---

## 🗄️ Initialize the Database

```bash
serverless invoke --function initDatabase \
  --stage dev \
  --region us-east-1 \
  --log
```

This step:

* Enables Postgres extensions (S3 import + PostGIS)
* Creates the `permits_raw` table

---

## 🔄 Running the Pipeline

The pipeline is **scheduled to run daily**, but can be triggered manually:

```bash
serverless invoke --function fetchData \
  --stage dev \
  --region us-east-1 \
  --log
```

---

## 🔌 Accessing the Database

Retrieve the RDS endpoint:

```bash
aws cloudformation describe-stacks \
  --stack-name aws-permits-pipeline \
  --query "Stacks[0].Outputs[?OutputKey=='MasterEndpointDB'].OutputValue" \
  --output text
```

Connect using `psql`:

```bash
psql -h <MasterEndpointDB> -U postgres -p 5432 -d permitsDB
```

---

## 🧹 Cleaning Up Resources

1. **Remove Serverless stack**

   ```bash
   serverless remove
   ```

2. **Get S3 bucket name**

   ```bash
   aws cloudformation describe-stacks \
     --stack-name aws-permits-pipeline \
     --query "Stacks[0].Outputs[?OutputKey=='DataBucket'].OutputValue" \
     --output text
   ```

3. **Delete S3 data**

   ```bash
   aws s3 rm --recursive s3://<your_bucket_name>
   ```

4. **Delete CloudFormation stack**

   ```bash
   aws cloudformation delete-stack \
     --stack-name aws-permits-pipeline
   ```

---

## ⭐ Highlights for Recruiters

* Serverless ETL on AWS
* Infrastructure as Code (CloudFormation + Serverless)
* Daily scheduled ingestion
* PostgreSQL + PostGIS for geospatial analytics
* Production-style cleanup & cost control

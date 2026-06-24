# Event-Driven Enterprise Order Processing System

**Course:** Cloud Computing (CC Lab)  
**Institution:** Lahore Garrison University  
**Submitted To:** Sir Amir Sohail  
**Date:** May 24, 2026

| Name | Roll No |
|------|---------|
| Abdullah Farooq | Fa-2023/BSCS/094 |
| M Abdullah | Fa-2023/BSCS/087 |

---

## Overview

A fully serverless, event-driven order processing system built on AWS. Orders flow from SNS through SQS into a Lambda function, which writes them to an RDS MySQL database. The system includes a Dead-Letter Queue for fault tolerance, email notifications, and CloudWatch observability.

---

## Architecture

```
User → SNS Topic → SQS Queue → Lambda → RDS (MySQL)
                       ↓ (on failure)
                     DLQ
         ↓ (notifications)
       Email / SMS
```

---

## AWS Services Used

| Service | Purpose |
|---------|---------|
| Amazon RDS (MySQL) | Persistent storage for order records |
| Amazon SNS | Pub/Sub entry point for order events |
| Amazon SQS | Message queue for decoupled processing |
| AWS Lambda (Python 3.12) | Serverless compute / core processing logic |
| Amazon CloudWatch | Logging and monitoring |

---

## Key Features

- Decoupled microservices via SNS → SQS → Lambda pipeline
- Dead-Letter Queue (`order-dlq`) with Maximum Receives = 3
- Automatic retry on transient failures
- Real-time email notifications via SNS subscription
- Full observability through CloudWatch logs

---

## Implementation Steps

1. **Create Amazon RDS** — Provision a MySQL instance (`database-1`), create database `lab_project_db` and table `orders` via CloudShell
2. **Create SNS Topic** — Standard topic named `order-topic`
3. **Create SQS Queues** — Standard queue `order-queue` + Dead-Letter Queue `order-dlq`
4. **Connect SNS → SQS** — Subscribe `order-queue` to `order-topic`; configure access policy
5. **Create Lambda Function** — Python 3.12 runtime, named `order-processor`
6. **Connect SQS → Lambda** — Add `order-queue` as a trigger; attach `AWSLambdaSQSFullAccess` IAM policy
7. **Lambda Code** — Parse SQS/SNS message, insert order record into RDS
8. **Email Notifications** — Add email subscription to `order-topic`
9. **End-to-End Testing** — Publish test order via SNS, verify in RDS and email inbox

---

## Lambda Environment Variables

| Key | Description |
|-----|-------------|
| `DB_HOST` | RDS endpoint hostname |
| `DB_NAME` | Database name (`lab_project_db`) |
| `DB_USER` | Master username (`admin`) |
| `DB_PASS` | Master password |

---

## Database Schema

```sql
CREATE TABLE orders (
    order_id      INT AUTO_INCREMENT PRIMARY KEY,
    customer_name VARCHAR(100),
    product       VARCHAR(100),
    quantity      INT,
    status        VARCHAR(50),
    created_at    TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## Test Result

A sample order published to SNS:

```json
{
  "customer_name": "Abdullah Farooq",
  "product": "Steam Deck",
  "quantity": 10
}
```

Was successfully processed through the full pipeline and confirmed in the RDS database with status `PROCESSING`, and an email notification was delivered via AWS SNS.

---

## Future Enhancements

- API Gateway as a RESTful order submission interface
- SQS FIFO queues for strict message ordering
- DynamoDB for high-throughput order caching
- Additional Lambda functions for order analytics dashboards

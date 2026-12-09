# NimMe Customer Intelligence

An AI-powered customer intelligence platform for NimMe, an Indian beauty and skincare e-commerce and subscription business.

## 1. Business Overview

NimMe is a fictional Indian beauty and skincare company offering individual beauty products across budget, mid-range, and premium categories.

Customers can purchase individual products, participate in a free loyalty rewards programme, and optionally subscribe to monthly beauty boxes.

The platform aims to understand customer behaviour, identify potential churn, classify customer support tickets, and provide policy-based AI assistance.

## 2. Project Objectives

- Analyse customer purchasing behaviour.
- Predict customers who are likely to stop purchasing.
- Identify customers at risk of subscription cancellation.
- Automatically classify customer support tickets.
- Provide AI-powered answers using company policies.
- Generate actionable business insights using SQL.

## 3. Customer Support Ticket Categories

The system will classify incoming support tickets into five categories:

1. **Delivery & Shipping** – Delayed, missing, or incorrect deliveries.
2. **Returns & Refunds** – Product returns and refund requests.
3. **Billing & Payments** – Payment failures and billing discrepancies.
4. **Product Issues** – Damaged, defective, or incorrect products.
5. **Account & Subscription Issues** – Account problems and subscription-related requests.

## 4. Dual Churn Definitions

The platform uses two separate churn definitions.

### Customer Churn
A customer is considered churned after 90 consecutive days without making a purchase.

### Subscription Churn
A customer is considered churned when their recurring beauty-box subscription is cancelled.

These definitions allow the business to distinguish between customers who stop purchasing and customers who discontinue their subscriptions.

## 5. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend development and data processing |
| PostgreSQL | Relational database |
| pgvector | Vector storage and similarity search |
| SQLAlchemy | Database interaction |
| Scikit-learn | Machine learning pipelines |
| FastAPI | Backend API development |
| Pytest | Automated testing |
| Git & GitHub | Version control |

## 6. System Architecture

The project follows a modular architecture.

1. Synthetic customer data generation.
2. Data ingestion and validation.
3. Storage in PostgreSQL.
4. Machine learning for churn prediction and ticket classification.
5. RAG pipeline for company policy retrieval using pgvector.
6. FastAPI endpoints to expose application functionality.

### Architecture Flow

```text
Synthetic Data
      |
      v
Data Ingestion & Validation
      |
      v
PostgreSQL Database
      |
      +-------------------+
      |                   |
      v                   v
Machine Learning         RAG
      |                   |
      v                   v
Churn Prediction     Policy Retrieval
Ticket Classification     |
      |                   |
      +---------+---------+
                |
                v
             FastAPI
                |
                v
        Customer Intelligence
```

## 7. Project Structure

```text
nimme-customer-intelligence/
├── data/
├── docs/
├── sql/
├── src/
├── tests/
├── .env.example
├── .gitignore
└── README.md
```

## 8. Project Status

Currently in the initial project setup and architecture documentation phase.

Future development will cover database design, synthetic data generation, machine learning pipelines, RAG implementation, and API integration.
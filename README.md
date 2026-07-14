# 🛒 Self-Healing Customer Returns & Claims Agent

An AI-powered e-commerce return and claims management system that automates product return verification, policy validation, claim decisions, refund processing, and order-status updates using **Java Full Stack, Generative AI, LangChain, LangGraph, and AWS**.

## 📌 Project Overview

Traditional e-commerce return processes require customer-support teams to manually verify product images, order details, return policies, and refund eligibility.

The **Self-Healing Customer Returns & Claims Agent** automates this process using AI. Customers can submit return requests, upload product images and receipts, and track their claim status. The AI agent analyzes uploaded images, verifies order information, checks return policies, and automatically classifies claims as:

* ✅ Approved
* ❌ Rejected
* 👨‍💼 Manual Review Required

The system also provides an admin dashboard for reviewing claims, managing refunds, monitoring inventory, and handling cases that require human intervention.

---

## 🎯 Objectives

* Automate customer return and claim processing
* Reduce manual verification effort
* Analyze uploaded product images using Vision AI
* Validate claims using company return policies
* Automatically approve or reject eligible claims
* Forward uncertain claims for manual review
* Provide real-time return and refund tracking
* Implement self-healing and failure-recovery mechanisms
* Deploy the complete application using AWS services

---

## ✨ Key Features

### 👤 Customer Module

* Customer registration and login
* Secure JWT-based authentication
* Customer profile management
* View order history
* View individual order details
* Submit product return requests
* Select return reasons
* Upload product images and receipts
* Track return and refund status
* View AI-generated claim decisions

### 🤖 AI Claims Agent

* AI-based product-image analysis
* Product-damage verification
* Return-policy retrieval and validation
* Order-eligibility verification
* Automated claim decision
* AI confidence score generation
* Explainable decision generation
* LangGraph-based workflow orchestration
* Automatic routing to manual review

### 🧑‍💼 Admin Module

* Secure admin authentication
* Claims-management dashboard
* View submitted return requests
* Review uploaded product images
* View AI decisions and confidence scores
* Manually approve or reject claims
* Update refund status
* Manage return policies
* Monitor inventory updates
* View return and claim analytics

### 🔄 Self-Healing Features

* Request a new image when an uploaded image is unclear
* Retry failed AI-service requests
* Retry failed database operations
* Route low-confidence AI decisions to human reviewers
* Maintain error and audit logs
* Recover from temporary service failures

---

## 🛠️ Technology Stack

| Layer               | Technology                   |
| ------------------- | ---------------------------- |
| Frontend            | React.js, Vite, Tailwind CSS |
| Backend             | Java 17, Spring Boot         |
| Security            | Spring Security, JWT         |
| Database            | MySQL, AWS RDS               |
| AI Service          | Python, FastAPI              |
| GenAI Framework     | LangChain                    |
| Agent Orchestration | LangGraph                    |
| Image Analysis      | Multimodal Vision AI         |
| API Testing         | Postman                      |
| File Storage        | AWS S3                       |
| Cloud Computing     | AWS EC2                      |
| Deployment          | Docker, Docker Compose       |
| CI/CD               | GitHub Actions               |
| Version Control     | Git and GitHub               |

---

## 🏗️ System Architecture

```text
                    ┌────────────────────┐
                    │  React Frontend    │
                    │ Customer & Admin   │
                    └─────────┬──────────┘
                              │
                         REST APIs
                              │
                    ┌─────────▼──────────┐
                    │ Spring Boot Backend│
                    │ Security & Logic   │
                    └─────┬────────┬─────┘
                          │        │
             ┌────────────▼──┐  ┌──▼────────────────┐
             │ MySQL / RDS   │  │ FastAPI AI Service│
             │ Application DB│  │ LangChain         │
             └───────────────┘  │ LangGraph         │
                                └─────────┬──────────┘
                                          │
                                ┌─────────▼──────────┐
                                │ Vision AI & Policy│
                                │ Validation Agent  │
                                └────────────────────┘

AWS S3 → Product images and customer receipts

AWS RDS → Users, orders, returns, inventory and transactions

AWS EC2 → Backend and AI-service deployment
```

---

## 🔄 Application Workflow

```text
Customer Login
      ↓
View Order History
      ↓
Select an Order
      ↓
Submit Return Request
      ↓
Upload Product Image and Receipt
      ↓
Store Files in AWS S3
      ↓
Verify Order Information
      ↓
Analyze Product Image
      ↓
Retrieve and Validate Return Policy
      ↓
Generate AI Decision
      ↓
┌──────────┬──────────┬─────────────────┐
│ Approved │ Rejected │  Manual Review  │
└──────────┴──────────┴─────────────────┘
      ↓
Update Return and Refund Status
      ↓
Notify Customer
```

---

## 🤖 LangGraph Agent Workflow

```text
START
  ↓
Receive Return Claim
  ↓
Validate Claim Information
  ↓
Fetch Order Details
  ↓
Verify Return Period
  ↓
Analyze Uploaded Product Image
  ↓
Retrieve Applicable Return Policy
  ↓
Evaluate Return Eligibility
  ↓
Calculate AI Confidence Score
  ↓
Decision Router
  ├── APPROVED
  ├── REJECTED
  └── MANUAL_REVIEW
  ↓
Update Claim Status
  ↓
END
```

---

## 🗄️ Database Entities

The initial database contains the following entities:

* Users
* Customers
* Products
* Orders
* Order Items
* Return Requests
* Return Images
* Return Policies
* AI Decisions
* Refunds
* Inventory
* Notifications
* Audit Logs

---

## 📁 Project Structure

```text
self-healing-returns-agent/
│
├── frontend/
│   └── React + Vite application
│
├── backend/
│   └── Spring Boot application
│
├── ai-service/
│   └── FastAPI + LangChain + LangGraph
│
├── database/
│   ├── schema.sql
│   └── sample-data.sql
│
├── infrastructure/
│   ├── docker/
│   └── aws/
│
├── docs/
│   ├── requirements/
│   ├── architecture/
│   ├── database-design/
│   └── api-documentation/
│
├── docker-compose.yml
├── .gitignore
├── LICENSE
└── README.md
```

---

## 👥 Team Roles

| Team Member | Role                                        | Responsibilities                                                             |
| ----------- | ------------------------------------------- | ---------------------------------------------------------------------------- |
| Member 1    | Full Stack Developer – Customer Experience  | Customer portal, authentication UI, orders, return forms and return tracking |
| Member 2    | Java Backend Developer – Orders and Returns | Spring Boot APIs, JWT security, order management and return processing       |
| Member 3    | Full Stack Developer – Admin and Data       | Database design, admin dashboard, claims, refunds and inventory              |
| Member 4    | GenAI Engineer – Claims Automation          | LangChain, LangGraph, Vision AI, policy validation and claim decisions       |
| Member 5    | DevOps and AWS Cloud Engineer               | Docker, CI/CD, AWS EC2, S3, RDS, deployment and monitoring                   |

---

## 🚀 Development Roadmap

### Phase 1: Planning and Design

* Finalize requirements
* Create use-case diagrams
* Design system architecture
* Design database schema
* Create UI wireframes
* Define REST APIs

### Phase 2: Full-Stack Development

* Develop customer portal
* Implement authentication
* Develop product and order modules
* Implement return-request functionality
* Develop admin dashboard

### Phase 3: GenAI Development

* Develop image-analysis workflow
* Implement return-policy retrieval
* Build LangGraph decision workflow
* Generate claim decisions and confidence scores

### Phase 4: System Integration

* Integrate React with Spring Boot
* Integrate Spring Boot with FastAPI
* Connect the AI workflow
* Implement AWS S3 file uploads
* Store AI decisions in the database

### Phase 5: Cloud Deployment

* Containerize services using Docker
* Configure AWS RDS
* Configure AWS S3
* Deploy backend and AI services on AWS EC2
* Configure CI/CD using GitHub Actions

### Phase 6: Testing and Documentation

* Unit testing
* API testing
* Integration testing
* AI workflow testing
* Security testing
* Performance testing
* Final documentation

---

## 📊 Claim Status

```text
SUBMITTED
    ↓
UNDER_AI_REVIEW
    ↓
APPROVED / REJECTED / MANUAL_REVIEW
    ↓
RETURN_ACCEPTED
    ↓
REFUND_INITIATED
    ↓
REFUND_PROCESSING
    ↓
REFUNDED
```

---

## ⚙️ Local Setup

### Prerequisites

Install the following:

* Java 17 or later
* Node.js 18 or later
* Python 3.10 or later
* MySQL 8
* Maven
* Git
* Docker
* Postman

### Clone the Repository

```bash
git clone <repository-url>

cd self-healing-returns-agent
```

### Run the Frontend

```bash
cd frontend

npm install

npm run dev
```

### Run the Spring Boot Backend

```bash
cd backend

mvn spring-boot:run
```

### Run the AI Service

```bash
cd ai-service

python -m venv venv
```

Windows:

```bash
venv\Scripts\activate
```

Linux or macOS:

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the FastAPI server:

```bash
uvicorn main:app --reload
```

---

## 🔐 Environment Variables

Create environment files locally and do not upload credentials to GitHub.

```env
DB_URL=your_database_url
DB_USERNAME=your_database_username
DB_PASSWORD=your_database_password

JWT_SECRET=your_jwt_secret

AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key
AWS_REGION=your_aws_region
AWS_S3_BUCKET_NAME=your_bucket_name

AI_API_KEY=your_ai_api_key
```

---

## 🔒 Security

* JWT-based authentication
* Role-based access control
* Secure password hashing
* Input validation
* File-type and file-size validation
* Protected admin APIs
* Secure environment-variable management
* Audit logging

> API keys, passwords, database credentials, AWS credentials, and `.env` files must never be committed to GitHub.

---

## 🧪 Testing

The project includes:

* Frontend component testing
* Spring Boot unit testing
* REST API testing using Postman
* Database testing
* AI-agent workflow testing
* Integration testing
* User-acceptance testing

---

## 🔮 Future Enhancements

* Automatic refund-gateway integration
* AI-based fraud detection
* Product-condition classification
* Email and SMS notifications
* Multilingual customer support
* AI customer-support chatbot
* Return-pickup integration
* Advanced claims analytics
* Mobile application
* Multi-vendor support

---

## 👨‍💻 Contributors

Developed by **Team 42**

A five-member development team specializing in:

* Java Full Stack Development
* Generative AI
* Agentic AI
* DevOps
* AWS Cloud Deployment

---

## 📄 Project Status

🚧 **Currently Under Development**

---

## 📜 License

This project is developed for educational and academic purposes.






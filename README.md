# RecoverAI

### Automated Revenue Recovery Backend for Failed Payments

RecoverAI is a merchant-facing revenue recovery system designed to identify failed payments, analyse failure conditions, determine suitable recovery actions, generate Razorpay Payment Links, and verify successful payment recovery.

The system converts failed payments into an actionable and trackable recovery workflow through a FastAPI backend, SQLite database, and Razorpay Test Mode integration.

The current MVP uses a **deterministic, rule-based recovery decision engine**. Machine-learning-based recovery prediction and adaptive strategy optimisation are planned future enhancements.

---

## 1. Problem Statement

Failed payments represent direct revenue leakage for merchants.

Payments may fail due to several factors, including:

- Card-related failures.
- Temporary payment issues.
- Invalid or unsupported payment conditions.
- Unknown failures requiring manual intervention.

Without an automated recovery workflow, merchants must manually identify failed transactions, decide what action to take, contact customers, and determine whether a recovery attempt was successful.

RecoverAI addresses this problem by automating the payment recovery lifecycle.

## 2. Proposed Solution

RecoverAI provides a backend recovery engine and merchant dashboard that:

1. Identifies failed transactions.
2. Analyses transaction failure information.
3. Determines an appropriate recovery action.
4. Assigns a recovery priority.
5. Generates a Razorpay Payment Link for eligible transactions.
6. Stores recovery state and Payment Link information in SQLite.
7. Verifies successful recovery through Razorpay Payment Link status.
8. Processes Razorpay webhooks securely.
9. Updates a transaction to `recovered` only after successful payment verification.
10. Provides merchants with recovery metrics and transaction-level visibility.

## 3. Key Features

### 3.1 Rule-Based Recovery Decision Engine

RecoverAI analyses failed transactions and determines whether they are suitable for automated recovery.

The current MVP uses predefined decision conditions rather than a trained machine-learning model.

Example decision logic:

```text
Failed Payment
      |
      v
Analyse Failure
      |
      +---- Card + BAD_REQUEST_ERROR
      |          |
      |          v
      |    Retry Payment
      |    Priority: High
      |
      +---- Unknown Failure
                 |
                 v
            Manual Review
```

Each decision includes:

- Recovery action.
- Reason.
- Priority.
- Recovery eligibility.

Example:

```json
{
  "action": "retry_payment",
  "priority": "high"
}
```

Unknown failure conditions can be routed to manual review:

```json
{
  "action": "manual_review"
}
```

### 3.2 Razorpay Payment Recovery

For eligible failed payments, RecoverAI creates a Razorpay Payment Link.

Each recovery link is associated with its original transaction through a unique reference:

```text
recovery_<payment_id>
```

Example:

```text
recovery_pay_test_005
```

The generated Payment Link and Razorpay Payment Link ID are stored in the database.

### 3.3 Duplicate Payment Link Prevention

Razorpay Payment Links require unique reference IDs.

Before creating a recovery link, RecoverAI checks whether a corresponding link already exists.

If an existing recovery link is available, it is reused instead of creating another one.

This prevents duplicate recovery links and errors caused by repeated recovery attempts.

### 3.4 Recovery Verification

RecoverAI does not consider a transaction recovered simply because a Payment Link has been generated.

It verifies the actual Razorpay Payment Link status.

The recovery lifecycle is:

```text
initiated
    |
    v
pending
    |
    v
paid
    |
    v
recovered
```

A transaction is marked as `recovered` only after the corresponding recovery payment has been successfully verified.

### 3.5 Razorpay Webhook Integration

RecoverAI supports Razorpay webhook processing, including the `payment_link.paid` event.

Webhook requests are validated using the configured Razorpay webhook signature before processing.

Workflow:

```text
Razorpay
    |
    | payment_link.paid
    v
Webhook Endpoint
    |
    v
Signature Verification
    |
    v
Extract Reference ID
    |
    v
Identify Original Transaction
    |
    v
Update Recovery Status
```

Configured webhook events include:

- `payment.failed`
- `payment.captured`
- `payment_link.paid`

### 3.6 Merchant Dashboard

The dashboard provides a centralised view of recovery performance.

It displays:

- Revenue at Risk.
- Revenue Recovered.
- Recovery Rate.
- Failed Payments.
- Recovery Links.
- Recovery Performance.
- Recovery Engine Decisions.
- Recent Failed Payments.

Merchants can inspect individual transactions and their recovery information.

### 3.7 Transaction Management

The application includes dedicated views for:

- All transactions.
- Failed transactions.
- Recovery records.
- Individual transaction details.
- Recovery status.

Transaction information can include:

- Payment ID.
- Order ID.
- Amount.
- Currency.
- Payment status.
- Failure information.
- Recovery status.
- Recovery Payment Link.
- Razorpay Payment Link ID.

### 3.8 Authentication and Authorization

RecoverAI implements JWT-based authentication for merchant-facing APIs.

Security features include:

- Login endpoint.
- Password hashing using PBKDF2-HMAC-SHA256.
- JWT access tokens.
- Protected API routes.
- Authenticated frontend requests.
- Token expiry.
- Logout.
- Unauthorized request handling.

Sensitive configuration values are loaded through environment variables rather than committed to Git.

---

## 4. System Architecture

```text
Merchant
   |
   v
RecoverAI Dashboard
   |
   v
FastAPI Backend
   |
   +------ JWT Authentication
   |
   +------ Rule-Based Recovery Engine
   |              |
   |              v
   |       Recovery Decision
   |              |
   |        +-----+------+
   |        |            |
   |        v            v
   |     Eligible    Manual Review
   |        |
   |        v
   |   Razorpay Client
   |        |
   |        v
   |   Payment Link
   |        |
   |        v
   |   Customer Payment
   |        |
   |        v
   |   Razorpay Webhook
   |        |
   |        v
   |   Signature Verification
   |
   +------ SQLite Database
                  |
                  v
          Recovery State
                  |
                  v
          Merchant Dashboard
```

### Core Components

| Component             | Responsibility                          |
| --------------------- | --------------------------------------- |
| FastAPI               | Backend API and application server      |
| Recovery Engine       | Failure analysis and recovery decisions |
| Razorpay Client       | Razorpay API integration                |
| Recovery Actions      | Payment Link creation and reuse         |
| Recovery Verification | Payment Link status verification        |
| Webhook Handler       | Secure webhook processing               |
| SQLite                | Transaction and recovery persistence    |
| JWT Authentication    | Merchant API authentication             |
| HTML/CSS/JavaScript   | Merchant dashboard                      |

---

## 5. Technology Stack

### Backend

- Python
- FastAPI
- Uvicorn
- SQLite
- PyJWT
- PBKDF2-HMAC-SHA256 password hashing
- Razorpay Python SDK

### Frontend

- HTML5
- CSS3
- JavaScript
- Bootstrap and custom dashboard styling

### Testing

- Pytest
- HTTPX
- FastAPI TestClient

### Payment Infrastructure

- Razorpay Test Mode
- Razorpay Payment Links
- Razorpay Webhooks

---

## 6. Database and Data Persistence

RecoverAI uses SQLite as its relational database.

The database provides persistent storage for transaction information, recovery records, Payment Link references, and recovery states.

The database is used to:

- Maintain transaction records.
- Associate recovery attempts with original payments.
- Store Razorpay Payment Link references.
- Track recovery status.
- Prevent duplicate Payment Link creation.
- Support dashboard metrics and transaction-level queries.

The database is locally persisted by the application. It is not a production-hosted or distributed database in the current MVP.

### Data Relationships

Conceptually, the system maintains the following relationship:

```text
Transaction
     |
     | payment_id
     |
     v
Recovery Record
     |
     | payment_link_id
     |
     v
Razorpay Payment Link
```

The original transaction is associated with its recovery record through its payment identifier.

---

## 7. Project Structure

```text
recoverai/
|
├── backend/
|   |
|   ├── app/
|   |   ├── __init__.py
|   |   ├── main.py
|   |   ├── auth.py
|   |   ├── config.py
|   |   ├── database.py
|   |   ├── dashboard.py
|   |   ├── razorpay_client.py
|   |   ├── recoveries.py
|   |   ├── recovery_actions.py
|   |   ├── recovery_engine.py
|   |   ├── recovery_service.py
|   |   ├── recovery_verification.py
|   |   ├── routes.py
|   |   ├── webhooks.py
|   |   |
|   |   └── services/
|   |       └── risk_engine.py
|   |
|   ├── frontend/
|   |   ├── index.html
|   |   ├── login.html
|   |   ├── recoveries.html
|   |   ├── transactions.html
|   |   ├── transaction.html
|   |   ├── settings.html
|   |   ├── app.js
|   |   ├── auth.js
|   |   ├── login.js
|   |   ├── recoveries.js
|   |   ├── transactions.js
|   |   ├── transaction.js
|   |   ├── settings.js
|   |   └── style.css
|   |
|   ├── scripts/
|   |   ├── check_transactions.py
|   |   ├── migrate_recovery.py
|   |   └── test_webhook.py
|   |
|   ├── tests/
|   |   └── test_api.py
|   |
|   ├── requirements.txt
|   └── .gitignore
|
└── README.md
```

---

## 8. API Endpoints

### General

| Method | Endpoint  | Description            |
| ------ | --------- | ---------------------- |
| GET    | `/`       | API/application status |
| GET    | `/health` | Health check           |

### Authentication

| Method | Endpoint      | Description            |
| ------ | ------------- | ---------------------- |
| POST   | `/auth/login` | Authenticate merchant  |
| GET    | `/auth/me`    | Get authenticated user |

### Dashboard

| Method | Endpoint                               | Description         |
| ------ | -------------------------------------- | ------------------- |
| GET    | `/dashboard/summary`                   | Recovery metrics    |
| GET    | `/dashboard/transactions`              | Transaction listing |
| GET    | `/dashboard/transactions/{payment_id}` | Transaction details |

### Recoveries

| Method | Endpoint                          | Description             |
| ------ | --------------------------------- | ----------------------- |
| GET    | `/recoveries`                     | List recovery records   |
| PATCH  | `/recoveries/{payment_id}/status` | Update recovery status  |
| GET    | `/recovery/verify/{payment_id}`   | Verify recovery payment |

### Razorpay

| Method | Endpoint                                  | Description             |
| ------ | ----------------------------------------- | ----------------------- |
| POST   | `/razorpay/test-order`                    | Create test order       |
| POST   | `/razorpay/test-transaction`              | Create test transaction |
| GET    | `/razorpay/recovery/analyze/{payment_id}` | Analyse failed payment  |
| POST   | `/razorpay/recovery/execute/{payment_id}` | Execute recovery        |

### Webhooks

| Method | Endpoint             | Description              |
| ------ | -------------------- | ------------------------ |
| POST   | `/webhooks/razorpay` | Process Razorpay webhook |

---

## 9. Example API Requests and Responses

The following examples demonstrate the recovery verification workflow.

### Example 1: Check Recovery Status Before Payment

**Request**

```http
GET /recovery/verify/pay_test_005
```

**Response**

```json
{
  "verified": false,
  "status": "pending",
  "razorpay_status": "created"
}
```

The recovery link has been created, but the customer has not completed payment.

### Example 2: Check Recovery Status After Payment

**Request**

```http
GET /recovery/verify/pay_test_005
```

**Response**

```json
{
  "verified": true,
  "status": "recovered",
  "razorpay_status": "paid"
}
```

The successful payment has been verified, and the transaction is marked as recovered.

### Example 3: Execute a Recovery

**Request**

```http
POST /razorpay/recovery/execute/pay_test_005
```

This endpoint initiates the recovery workflow for an eligible transaction.

The resulting recovery information and Payment Link are stored in the database.

**Note:** The exact execution response depends on the transaction state and Razorpay response. Refer to the running API for the actual response structure.

---

## 10. Input Validation and Error Handling

RecoverAI handles invalid inputs and unauthorised requests through API validation and application-level checks.

The current automated test suite covers:

- Missing login credentials.
- Invalid usernames.
- Invalid passwords.
- Unauthorized API access.
- Invalid JWT tokens.
- Malformed authorization headers.
- Invalid transaction requests.
- Missing transactions.
- Missing webhook signatures.
- Invalid webhook signatures.
- Malformed webhook payloads.

### Examples of Invalid Requests

| Invalid condition              | Expected handling             |
| ------------------------------ | ----------------------------- |
| Missing login credentials      | Reject authentication request |
| Incorrect username or password | Reject login                  |
| Missing or invalid JWT token   | Reject protected API request  |
| Malformed transaction request  | Return validation error       |
| Missing webhook signature      | Reject webhook request        |
| Invalid webhook signature      | Reject webhook request        |
| Unknown payment identifier     | Return an appropriate error   |

FastAPI request validation and application-level checks help prevent invalid requests from being processed as valid transactions.

---

## 11. Security

RecoverAI implements the following security controls.

### Authentication

Merchant APIs are protected using JWT bearer tokens.

### Password Security

Passwords are not stored in plaintext. PBKDF2-HMAC-SHA256 is used for password hashing.

### Webhook Security

Razorpay webhook signatures are validated using the configured webhook secret before processing webhook events.

### Secret Management

The following credentials are loaded through environment variables:

```env
RAZORPAY_KEY_ID=your_razorpay_test_key_id
RAZORPAY_KEY_SECRET=your_razorpay_test_key_secret
RAZORPAY_WEBHOOK_SECRET=your_razorpay_webhook_secret

RECOVERAI_JWT_SECRET=your_long_random_jwt_secret

RECOVERAI_ADMIN_USERNAME=your_demo_username
RECOVERAI_ADMIN_PASSWORD=your_demo_password
```

The `.env` file is excluded from Git using `.gitignore`.

Never commit real API credentials or production secrets to GitHub.

---

## 12. Local Setup and Installation

### Prerequisites

- Python 3.10 or compatible version.
- Git.
- Razorpay Test Mode API credentials.

### Step 1: Clone the Repository

```bash
git clone https://github.com/plskillrida/recoverai.git
cd recoverai
```

### Step 2: Enter the Backend Directory

```bash
cd backend
```

### Step 3: Create a Virtual Environment

**Windows**

```bash
python -m venv venv
.\venv\Scripts\activate
```

**Linux/macOS**

```bash
python3 -m venv venv
source venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Configure Environment Variables

Create a `.env` file inside the `backend/` directory.

Add the required Razorpay and RecoverAI configuration variables shown in the Security section.

Use your own local demo credentials and test API keys.

### Step 6: Start the Backend

From the `backend` directory, run:

```bash
uvicorn app.main:app --reload
```

The API will be available at:

```text
http://127.0.0.1:8000
```

Swagger API documentation:

```text
http://127.0.0.1:8000/docs
```

---

## 13. Running the Frontend

The frontend is a static HTML/CSS/JavaScript application.

The main dashboard is located at:

```text
backend/frontend/index.html
```

For local development, the frontend can be opened using a local static server such as VS Code Live Server.

Example:

```text
http://127.0.0.1:5500
```

Open `login.html` and authenticate using the locally configured merchant credentials.

---

## 14. Running Automated Tests

RecoverAI includes an automated API test suite built using Pytest, HTTPX, and FastAPI TestClient.

From the backend directory, run:

```bash
pytest -v
```

The project contains **30 automated test cases** covering:

- Missing login credentials.
- Invalid username.
- Invalid password.
- Unauthorized API access.
- JWT authentication.
- Invalid JWT tokens.
- Malformed authorization headers.
- Root endpoint.
- Health endpoint.
- Invalid transaction requests.
- Recovery verification.
- Missing webhook signatures.
- Invalid webhook signatures.
- Malformed webhook payloads.
- Dashboard authentication.
- Dashboard summary.
- Dashboard transactions.
- Recovery listing.
- Existing transactions.
- Missing transactions.
- Public Swagger documentation.
- OpenAPI endpoint.
- Public webhook endpoint.

**Previously recorded test result:**

```text
30 passed
```

---

## 15. Complete Recovery Workflow

The complete recovery workflow is:

```text
1. Payment fails
        |
        v
2. Transaction is stored
        |
        v
3. RecoverAI analyses failure
        |
        v
4. Recovery action is selected
        |
        v
5. Eligible transaction receives a Razorpay Payment Link
        |
        v
6. Payment Link ID is stored
        |
        v
7. Customer completes payment
        |
        v
8. Razorpay confirms payment
        |
        v
9. Webhook and/or Payment Link verification
        |
        v
10. Recovery marked as recovered
        |
        v
11. Dashboard metrics update
```

A test transaction can be created through:

```http
POST /razorpay/test-transaction
```

Recovery can be executed through:

```http
POST /razorpay/recovery/execute/{payment_id}
```

Recovery can be verified through:

```http
GET /recovery/verify/{payment_id}
```

---

## 16. Current Scope and Limitations

The current MVP focuses on demonstrating the complete payment recovery lifecycle.

### Implemented

- Failed payment detection.
- Failure analysis.
- Rule-based recovery decisioning.
- Recovery eligibility and priority assignment.
- Razorpay Payment Link generation.
- Duplicate Payment Link prevention.
- Recovery state management.
- Payment verification.
- Webhook processing.
- Webhook signature verification.
- SQLite persistence.
- JWT authentication.
- Merchant dashboard.
- Transaction management.
- Recovery status tracking.
- Automated API testing.

### Current Limitations

- Recovery decisions currently use deterministic rules rather than a trained ML model.
- Recovery prediction is not currently trained on historical merchant payment data.
- The project uses Razorpay Test Mode rather than production payment credentials.
- The current database is SQLite-based and locally persisted.
- Production deployment, distributed processing, and multi-merchant isolation are not part of the current MVP.

Being explicit about these limitations helps distinguish implemented functionality from planned enhancements.

---

## 17. Future Improvements

Potential extensions include:

- Customer communication through email, SMS, and WhatsApp.
- More sophisticated failure classification.
- ML-based recovery probability scoring.
- Recovery strategy optimisation.
- Automated retry scheduling.
- Merchant-configurable recovery policies.
- Historical recovery analytics.
- Production-grade database infrastructure.
- Background task processing.
- Multi-merchant authentication and isolation.
- Production deployment and observability.

---

## 18. AI Usage Disclosure

RecoverAI's current recovery decision engine is deterministic and rule-based. It does not use a trained machine-learning model or an externally hosted LLM to make recovery decisions.

AI development tools were used as development assistance where applicable, including support for brainstorming, code assistance, debugging, and documentation.

**AI tools used:** [Insert the exact names of the AI tools used during development.]

The project implementation, testing, integration, and final technical decisions were reviewed and carried out by the developer.

No AI-generated model predictions are represented as actual machine-learning functionality in the current MVP.

---

## 19. Project Status

**RecoverAI MVP — Complete**

Implemented components:

- [x] FastAPI backend.
- [x] Razorpay Test Mode integration.
- [x] Rule-based recovery decision engine.
- [x] Payment Link generation.
- [x] Duplicate recovery prevention.
- [x] Payment Link verification.
- [x] Razorpay webhook integration.
- [x] Webhook signature verification.
- [x] SQLite persistence.
- [x] JWT authentication.
- [x] Merchant dashboard.
- [x] Transaction management.
- [x] Recovery management.
- [x] Recovery status tracking.
- [x] 30 automated API tests.
- [x] Responsive dark merchant UI.

---

## 20. Demo Credentials

For the local demo environment, use the credentials configured through your backend environment variables.

Do not publish real credentials, API keys, or secrets in this repository.

---

## Author

**Rida Fatima**

RecoverAI is a payment recovery backend built using Python, FastAPI, SQLite, and Razorpay Test Mode.

GitHub Repository: [https://github.com/plskillrida/recoverai](https://github.com/plskillrida/recoverai)

---

## License

This project is provided for demonstration and educational purposes.

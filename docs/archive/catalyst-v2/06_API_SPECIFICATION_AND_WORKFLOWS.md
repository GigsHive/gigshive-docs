# 06. API Specification & Workflows - Catalyst Platform

## 1. REST API Architecture Overview

Catalyst provides a structured RESTful API for client apps, mobile platforms, and web interfaces. All protected endpoints require a `Bearer <Sanctum/JWT Token>` in the HTTP Authorization header.

* **Base URL**: `https://catalyst.ng/api/v1`
* **Response Format**: JSON (`application/json`)
* **Standard Response Envelope**:

```json
{
  "success": true,
  "message": "Operation completed successfully",
  "data": {},
  "errors": null
}
```

---

## 2. API Endpoint Inventory

### Authentication & Profiles (`/auth`, `/profile`)

| Method   | Endpoint                | Description                               | Auth Required |
| :------- | :---------------------- | :---------------------------------------- | :------------ |
| `POST` | `/auth/register`      | Register new Client or Creator account    | Public        |
| `POST` | `/auth/login`         | Email/password login, returns auth token  | Public        |
| `POST` | `/auth/logout`        | Revoke active access token                | Yes           |
| `GET`  | `/profile/me`         | Fetch active user profile & wallet stats  | Yes           |
| `POST` | `/profile/verify-bvn` | Validate BVN details via Paystack/SmileID | Yes (Creator) |

### Subscriptions (`/subscriptions`)

| Method   | Endpoint                     | Description                                    | Auth Required |
| :------- | :--------------------------- | :--------------------------------------------- | :------------ |
| `GET`  | `/subscriptions/plans`     | List available subscription tiers (Basic, Pro) | Public        |
| `POST` | `/subscriptions/subscribe` | Initialize Paystack recurring subscription     | Yes (Creator) |
| `GET`  | `/subscriptions/my-status` | Get active subscription & connects balance     | Yes (Creator) |

### Job Management (`/jobs`)

| Method    | Endpoint             | Description                                  | Auth Required |
| :-------- | :------------------- | :------------------------------------------- | :------------ |
| `GET`   | `/jobs`            | Search & filter open jobs (category, budget) | Public        |
| `POST`  | `/jobs`            | Create new job post                          | Yes (Company) |
| `GET`   | `/jobs/{slug}`     | Fetch job details and proposal counts        | Public        |
| `PATCH` | `/jobs/{id}/close` | Close or cancel a job post                   | Yes (Company) |

### Proposals (`/proposals`)

| Method   | Endpoint                   | Description                                  | Auth Required |
| :------- | :------------------------- | :------------------------------------------- | :------------ |
| `POST` | `/jobs/{id}/proposals`   | Submit proposal (deducts proposal connects)  | Yes (Creator) |
| `GET`  | `/jobs/{id}/proposals`   | List all proposals for owned job             | Yes (Company) |
| `POST` | `/proposals/{id}/accept` | Accept proposal & initiate contract creation | Yes (Company) |

### Escrow & Contracts (`/contracts`, `/escrow`)

| Method   | Endpoint                 | Description                               | Auth Required     |
| :------- | :----------------------- | :---------------------------------------- | :---------------- |
| `GET`  | `/contracts/{id}`      | Fetch contract & escrow vault details     | Yes (Parties)     |
| `POST` | `/contracts/{id}/fund` | Initialize Paystack deposit for escrow    | Yes (Company)     |
| `POST` | `/webhooks/paystack`   | Webhook endpoint for gateway confirmation | Webhook Signature |

### Submissions & Review Window (`/submissions`)

| Method   | Endpoint                       | Description                                           | Auth Required |
| :------- | :----------------------------- | :---------------------------------------------------- | :------------ |
| `POST` | `/contracts/{id}/submit`     | Upload deliverable files & trigger 5-day review timer | Yes (Creator) |
| `POST` | `/submissions/{id}/approve`  | Client manually approves work & releases escrow       | Yes (Company) |
| `POST` | `/submissions/{id}/revision` | Client requests work revision with feedback           | Yes (Company) |
| `POST` | `/submissions/{id}/dispute`  | Freeze escrow and escalate to Catalyst Admin          | Yes (Parties) |

### Wallet & Bank Withdrawals (`/wallet`)

| Method   | Endpoint                 | Description                                             | Auth Required |
| :------- | :----------------------- | :------------------------------------------------------ | :------------ |
| `GET`  | `/wallet/balance`      | View available balance & escrow pending                 | Yes           |
| `POST` | `/wallet/resolve-bank` | Perform name inquiry on NIBSS/Paystack for bank account | Yes           |
| `POST` | `/wallet/withdraw`     | Request instant payout to verified Nigerian bank        | Yes (Creator) |

---

## 3. End-to-End Workflow Diagrams (Mermaid)

### Workflow 1: Complete Job Lifecycle (Escrow Deposit to Auto-Release)

```mermaid
sequenceDiagram
    autonumber
    actor Client as Company Client
    participant App as Catalyst Backend
    participant PS as Paystack API
    actor Creator as Freelance Creator
    participant Cron as cPanel Cron Scheduler

    Client->>App: Create Job Brief (₦200,000 Budget)
    App-->>Client: Job Published (Status: OPEN)
    Creator->>App: Submit Proposal (Cost: 2 Connects)
    Client->>App: Accept Proposal & Request Funding
    App->>PS: Initialize Escrow Transaction (₦200,000 + 1.5%)
    PS-->>Client: Paystack Checkout Modal / Bank Transfer Account
    Client->>PS: Pays via NGN Bank App / Card
    PS->>App: Webhook notification (`charge.success`)
    App->>App: Update Contract Status to `FUNDED_LOCKED`
    App-->>Creator: Send Email/SMS: "Escrow Funded! Begin Work."
  
    Note over Creator, App: Work Execution Phase
  
    Creator->>App: Submit Work Deliverables
    App->>App: Status: `SUBMITTED_UNDER_REVIEW`, Set review_deadline = Now() + 120 Hours
    App-->>Client: Notify Client: "Review Work (5 Days Countdown Started)"

    alt Client Approves Manually
        Client->>App: Click "Approve & Release Funds"
        App->>App: Move ₦200,000 Escrow -> Creator Available Wallet
        App-->>Creator: "₦200,000 Available for Bank Payout!"
    else Timer Elapses (120 Hours)
        Cron->>App: Execute `catalyst:check-review-timers`
        App->>App: Auto-Approve Submission & Move Funds to Creator Wallet
        App-->>Creator: "Funds Auto-Released to Wallet!"
    end
```

---

## 4. Sample API Request & Response

### Endpoint: `POST /contracts/45/submit`

#### Request Payload:

```json
{
  "creator_notes": "Completed the logo design package and brand guidelines brief as requested. High-res SVG, PNG, and Adobe Illustrator source files attached.",
  "deliverables": [
    {
      "name": "Brand_Identity_v1.pdf",
      "url": "https://catalyst.ng/storage/deliverables/contract_45_brand.pdf"
    },
    {
      "name": "Figma_Source_Link",
      "url": "https://figma.com/file/xyz123sample"
    }
  ]
}
```

#### Response (200 OK):

```json
{
  "success": true,
  "message": "Deliverables submitted successfully. 5-day review timer initiated.",
  "data": {
    "submission_id": 108,
    "contract_id": 45,
    "status": "UNDER_REVIEW",
    "submitted_at": "2026-07-28T06:00:00Z",
    "review_deadline": "2026-08-02T06:00:00Z",
    "remaining_hours": 120,
    "escrow_locked_ngn": 250000.00
  }
}
```

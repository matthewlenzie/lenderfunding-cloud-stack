# LenderFunding.co.uk - GitHub Pages Content

## Repository: lenderfunding/developers

**Purpose:** Technical documentation hub, API reference, code samples
**URL:** developers.lenderfunding.co.uk (or lenderfunding.github.io)

---

## Site Structure

```
/
├── index.md (Home/Overview)
├── getting-started/
│   ├── index.md
│   ├── authentication.md
│   ├── sandbox.md
│   └── quickstart.md
├── api-reference/
│   ├── index.md
│   ├── applications.md
│   ├── matches.md
│   ├── webhooks.md
│   └── errors.md
├── guides/
│   ├── index.md
│   ├── integration-patterns.md
│   ├── best-practices.md
│   └── troubleshooting.md
├── sdks/
│   ├── index.md
│   ├── nodejs.md
│   ├── python.md
│   └── dotnet.md
└── changelog.md
```

---

## index.md (Homepage)

```markdown
# LenderFunding Developer Documentation

Welcome to the LenderFunding.co.uk developer hub. Everything you need to integrate with our lending infrastructure platform.

## Quick Links

- [Getting Started →](/getting-started/)
- [API Reference →](/api-reference/)
- [Code Samples →](/sdks/)
- [Changelog →](/changelog/)

## What is LenderFunding?

LenderFunding.co.uk provides B2B infrastructure connecting lenders across the UK. Our API enables:

- **Decline Monetisation**: Route declined applications to alternative lenders
- **Lender Matching**: Access our intelligent matching engine
- **Outcome Tracking**: Monitor referral performance and revenue

## Integration at a Glance

```bash
# Submit a declined application
curl -X POST https://api.lenderfunding.co.uk/v2/applications \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "external_reference": "APP-12345",
    "application_type": "personal_loan",
    "decline_reason": "affordability",
    "loan_details": {"amount_requested": 10000},
    "applicant": {...},
    "consent": {"data_sharing": true}
  }'
```

```json
// Response
{
  "id": "app_abc123",
  "status": "matched",
  "matches": [
    {"lender_id": "lndr_x", "match_score": 0.89},
    {"lender_id": "lndr_y", "match_score": 0.76}
  ],
  "customer_url": "https://apply.lenderfunding.co.uk/c/xyz"
}
```

## Getting Started

1. [Request sandbox credentials](mailto:tech-support@lenderfunding.co.uk)
2. [Explore the sandbox](/getting-started/sandbox/)
3. [Implement authentication](/getting-started/authentication/)
4. [Submit your first application](/getting-started/quickstart/)

## Support

- **Technical Support**: tech-support@lenderfunding.co.uk
- **Status Page**: status.lenderfunding.co.uk
- **Response Time**: Within 4 business hours

---

*LenderFunding.co.uk | B2B Lending Infrastructure*
```

---

## getting-started/quickstart.md

```markdown
# Quickstart Guide

Get your first application submitted in 15 minutes.

## Prerequisites

- Sandbox credentials (client_id, client_secret)
- A tool to make HTTP requests (cURL, Postman, or your language of choice)

## Step 1: Get an Access Token

```bash
curl -X POST https://sandbox.api.lenderfunding.co.uk/oauth/token \
  -d "grant_type=client_credentials" \
  -d "client_id=YOUR_CLIENT_ID" \
  -d "client_secret=YOUR_CLIENT_SECRET"
```

Response:
```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIs...",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

Save this access token—you'll use it for subsequent requests.

## Step 2: Submit a Test Application

```bash
curl -X POST https://sandbox.api.lenderfunding.co.uk/v2/applications \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "external_reference": "TEST-001",
    "application_type": "personal_loan",
    "decline_reason": "affordability",
    "decline_date": "2024-01-15T10:30:00Z",
    "loan_details": {
      "amount_requested": 10000,
      "currency": "GBP",
      "term_months": 36,
      "purpose": "debt_consolidation"
    },
    "applicant": {
      "first_name": "Test",
      "last_name": "User",
      "email": "test@example.com",
      "date_of_birth": "1985-03-15"
    },
    "consent": {
      "data_sharing": true,
      "consent_timestamp": "2024-01-15T10:25:00Z"
    }
  }'
```

Response:
```json
{
  "id": "app_test123",
  "status": "matched",
  "external_reference": "TEST-001",
  "matches": [
    {
      "lender_id": "lndr_sandbox_a",
      "lender_name": "Test Lender Alpha",
      "match_score": 0.85,
      "estimated_approval_probability": 0.72
    }
  ],
  "customer_url": "https://sandbox.apply.lenderfunding.co.uk/c/abc123"
}
```

## Step 3: Check Application Status

```bash
curl https://sandbox.api.lenderfunding.co.uk/v2/applications/app_test123 \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

## Step 4: Set Up Webhooks (Optional)

Configure a webhook to receive real-time updates:

```bash
curl -X POST https://sandbox.api.lenderfunding.co.uk/v2/webhooks \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://your-server.com/webhooks/lenderfunding",
    "events": ["application.matched", "application.funded"],
    "secret": "your-webhook-secret"
  }'
```

## Next Steps

- Review the full [API Reference](/api-reference/)
- Explore [integration patterns](/guides/integration-patterns/)
- Check out our [SDKs](/sdks/) for your language
- When ready, request production credentials

## Need Help?

- Email: tech-support@lenderfunding.co.uk
- Response time: Within 4 business hours

---

[← Back to Getting Started](/getting-started/) | [Authentication →](/getting-started/authentication/)
```

---

## api-reference/applications.md

```markdown
# Applications API

Create, retrieve, and manage declined applications.

## Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /v2/applications | Submit a new application |
| GET | /v2/applications | List applications |
| GET | /v2/applications/{id} | Get application details |
| POST | /v2/applications/batch | Submit multiple applications |

---

## Submit Application

`POST /v2/applications`

Submit a declined application for matching.

### Request Body

```json
{
  "external_reference": "string (required)",
  "application_type": "string (required)",
  "decline_reason": "string (required)",
  "decline_date": "ISO8601 datetime (required)",
  "loan_details": {
    "amount_requested": "number (required)",
    "currency": "string (default: GBP)",
    "term_months": "number",
    "purpose": "string"
  },
  "applicant": {
    "title": "string",
    "first_name": "string (required)",
    "last_name": "string (required)",
    "date_of_birth": "date (required)",
    "email": "string (required)",
    "phone": "string",
    "address": {...},
    "employment": {...},
    "financial": {...}
  },
  "consent": {
    "data_sharing": "boolean (required, must be true)",
    "marketing": "boolean",
    "consent_timestamp": "ISO8601 datetime (required)",
    "consent_method": "string",
    "consent_version": "string"
  },
  "metadata": {
    "channel": "string",
    "campaign_code": "string",
    "custom_field": "any"
  }
}
```

### Parameters

#### application_type

| Value | Description |
|-------|-------------|
| personal_loan | Unsecured personal loan |
| mortgage | Mortgage/home loan |
| motor_finance | Vehicle finance |
| secured_loan | Second charge/secured loan |
| business_loan | Business lending |
| credit_card | Credit card application |

#### decline_reason

| Value | Description |
|-------|-------------|
| affordability | Failed affordability assessment |
| credit_history | Adverse credit history |
| employment | Employment type/stability |
| income | Income insufficient/unverifiable |
| age | Age outside criteria |
| property_type | Property type restrictions |
| loan_amount | Amount outside lending criteria |
| fraud | Fraud concerns |
| other | Other reasons |

### Response

```json
{
  "id": "app_abc123xyz",
  "status": "matched",
  "external_reference": "YOUR-REF-001",
  "created_at": "2024-01-15T10:30:05Z",
  "matches": [
    {
      "lender_id": "lndr_abc",
      "lender_name": "Specialist Finance Ltd",
      "match_score": 0.89,
      "estimated_approval_probability": 0.72,
      "indicative_apr": "12.9%",
      "product_type": "personal_loan"
    }
  ],
  "customer_url": "https://apply.lenderfunding.co.uk/c/xyz789",
  "expires_at": "2024-01-22T10:30:05Z"
}
```

### Status Codes

| Code | Description |
|------|-------------|
| 201 | Application created and matched |
| 400 | Validation error |
| 401 | Authentication failed |
| 409 | Duplicate external_reference |
| 422 | Processing error |

---

## List Applications

`GET /v2/applications`

Retrieve applications with filtering and pagination.

### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| status | string | Filter by status |
| created_after | datetime | Applications created after |
| created_before | datetime | Applications created before |
| external_reference | string | Your reference |
| page | integer | Page number (default: 1) |
| per_page | integer | Results per page (default: 50, max: 100) |

### Example

```bash
GET /v2/applications?status=funded&created_after=2024-01-01&per_page=20
```

---

## Get Application

`GET /v2/applications/{id}`

Retrieve details of a specific application.

### Response

```json
{
  "id": "app_abc123xyz",
  "status": "funded",
  "external_reference": "YOUR-REF-001",
  "created_at": "2024-01-15T10:30:05Z",
  "updated_at": "2024-01-20T14:22:18Z",
  "matches": [...],
  "referrals": [
    {
      "lender_id": "lndr_abc",
      "lender_name": "Specialist Finance Ltd",
      "referred_at": "2024-01-15T11:45:22Z",
      "status": "funded",
      "decision": "approved",
      "decision_at": "2024-01-18T09:30:00Z",
      "funded_at": "2024-01-20T14:22:18Z",
      "funded_amount": 10000,
      "commission": {
        "gross": 180.00,
        "your_share": 126.00,
        "currency": "GBP"
      }
    }
  ]
}
```

---

[← API Reference](/api-reference/) | [Matches API →](/api-reference/matches/)
```

---

## sdks/nodejs.md

```markdown
# Node.js SDK

Official Node.js SDK for the LenderFunding API.

## Installation

```bash
npm install @lenderfunding/sdk
```

## Quick Start

```javascript
const LenderFunding = require('@lenderfunding/sdk');

const client = new LenderFunding({
  clientId: 'your_client_id',
  clientSecret: 'your_client_secret',
  sandbox: true // Set to false for production
});

// Submit an application
async function submitDecline() {
  try {
    const result = await client.applications.create({
      external_reference: 'APP-001',
      application_type: 'personal_loan',
      decline_reason: 'affordability',
      decline_date: new Date().toISOString(),
      loan_details: {
        amount_requested: 10000,
        term_months: 36,
        purpose: 'debt_consolidation'
      },
      applicant: {
        first_name: 'John',
        last_name: 'Smith',
        email: 'john.smith@example.com',
        date_of_birth: '1985-06-15'
      },
      consent: {
        data_sharing: true,
        consent_timestamp: new Date().toISOString()
      }
    });

    console.log(`Application ${result.id} matched with ${result.matches.length} lenders`);
    console.log(`Customer URL: ${result.customer_url}`);
  } catch (error) {
    console.error('Error:', error.message);
  }
}

submitDecline();
```

## Handling Webhooks

```javascript
const express = require('express');
const { verifyWebhook } = require('@lenderfunding/sdk');

const app = express();

app.post('/webhooks/lenderfunding', express.raw({type: 'application/json'}), (req, res) => {
  const signature = req.headers['x-lf-signature'];
  const timestamp = req.headers['x-lf-timestamp'];
  
  if (!verifyWebhook(req.body, signature, timestamp, 'your-webhook-secret')) {
    return res.status(401).send('Invalid signature');
  }
  
  const event = JSON.parse(req.body);
  
  switch (event.type) {
    case 'application.funded':
      console.log(`Application ${event.data.application_id} funded!`);
      console.log(`Commission: £${event.data.commission.your_share}`);
      break;
    // Handle other events...
  }
  
  res.status(200).send('OK');
});
```

## Full Documentation

See the [SDK README](https://github.com/lenderfunding/node-sdk) for complete documentation.

---

[← SDKs](/sdks/) | [Python SDK →](/sdks/python/)
```

---

## changelog.md

```markdown
# Changelog

All notable changes to the LenderFunding API.

## [2.3.0] - 2024-01-15

### Added
- New `metadata` field for custom data on applications
- Batch application endpoint for high-volume submissions
- Enhanced matching algorithm with improved conversion predictions

### Changed
- Webhook retry policy extended to 6 attempts (was 4)
- Rate limits increased for Premium tier partners

### Fixed
- Rare issue with duplicate webhook deliveries

## [2.2.0] - 2023-11-01

### Added
- Open Banking data support in matching
- New decline reason: `property_type`
- Sandbox simulation controls

### Changed
- Authentication tokens now valid for 1 hour (was 30 minutes)

## [2.1.0] - 2023-08-15

### Added
- Motor finance product type
- Commission breakdown in funded webhooks
- Application expiry tracking

---

[Subscribe to changelog updates](mailto:developers@lenderfunding.co.uk?subject=Changelog%20Subscription)
```

---

## Jekyll Configuration (_config.yml)

```yaml
title: LenderFunding Developers
description: API documentation and developer resources for LenderFunding.co.uk
url: "https://developers.lenderfunding.co.uk"
baseurl: ""

theme: just-the-docs

logo: "/assets/images/logo.svg"

search_enabled: true
search:
  heading_level: 2
  previews: 3

aux_links:
  "Main Site": "https://lenderfunding.co.uk"
  "Status": "https://status.lenderfunding.co.uk"

footer_content: "© 2024 LenderFunding.co.uk. All rights reserved."

callouts:
  warning:
    title: Warning
    color: yellow
  note:
    title: Note
    color: blue
  tip:
    title: Tip
    color: green
```

---

*Repository: github.com/lenderfunding/developers*
*Contact: tech-support@lenderfunding.co.uk*

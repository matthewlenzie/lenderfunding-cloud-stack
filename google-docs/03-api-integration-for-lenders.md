# API Integration Guide for Lenders: Technical Implementation Made Simple

**Everything You Need to Know About Connecting to the LenderFunding.co.uk Platform**

*Published by LenderFunding.co.uk | The B2B Infrastructure for Lenders*

---

## Executive Summary

In an era where speed and seamlessness define competitive advantage, API integration capabilities have become fundamental to lending operations. The ability to connect systems, automate workflows, and exchange data in real-time separates market leaders from laggards.

This technical guide provides comprehensive coverage of API integration with the LenderFunding.co.uk platform. From architectural principles to implementation details, authentication to error handling, this document equips technical teams with everything needed for successful integration.

Whether you're a bank connecting your core lending system, a fintech building a new product, or a specialist lender seeking deal flow access, this guide will accelerate your path to production.

---

## Platform Architecture Overview

### Design Principles

The LenderFunding.co.uk API is built on principles that prioritise reliability, performance, and developer experience:

**RESTful Design**
Our API follows REST architectural principles, using standard HTTP methods (GET, POST, PUT, DELETE) and returning JSON responses. This familiar pattern minimises learning curves and simplifies integration.

**Stateless Operations**
Each API request contains all information necessary for processing. No server-side session state is maintained between requests, enabling horizontal scaling and improved reliability.

**Versioning**
API versions are explicitly specified in the URL path (e.g., `/api/v2/applications`). This enables evolution without breaking existing integrations. Deprecated versions receive 12 months notice before retirement.

**Idempotency**
Critical operations support idempotency keys, ensuring that retried requests don't create duplicate records. This is essential for reliable integration in distributed systems.

**Comprehensive Documentation**
Interactive documentation enables exploration and testing without writing code. Code samples in multiple languages accelerate development.

### System Components

The platform comprises several interconnected components:

**API Gateway**
Handles authentication, rate limiting, and request routing. All external requests pass through the gateway before reaching internal services.

**Application Service**
Processes submitted applications, managing state transitions and triggering matching workflows.

**Matching Engine**
Analyses applications against lender criteria, applying algorithms to identify and rank suitable options.

**Notification Service**
Manages webhook deliveries, email notifications, and other outbound communications.

**Reporting Service**
Aggregates data for analytics, dashboards, and scheduled reports.

**Partner Portal**
Web interface for configuration, monitoring, and manual operations.

---

## Authentication and Security

### OAuth 2.0 Implementation

API access is secured using OAuth 2.0 with the Client Credentials grant type, appropriate for server-to-server communication.

**Obtaining Credentials**
Upon partnership agreement, you'll receive:
- `client_id` - Your unique identifier
- `client_secret` - Your secret key (treat this as you would a password)

These credentials are issued per environment (sandbox and production).

**Token Request**
Exchange credentials for an access token:

```http
POST /oauth/token HTTP/1.1
Host: api.lenderfunding.co.uk
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
&client_id=YOUR_CLIENT_ID
&client_secret=YOUR_CLIENT_SECRET
```

**Token Response**
```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "applications:write applications:read webhooks:manage"
}
```

**Using Tokens**
Include the access token in the Authorization header of subsequent requests:

```http
GET /api/v2/applications HTTP/1.1
Host: api.lenderfunding.co.uk
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Token Refresh**
Tokens expire after one hour. Implement token refresh logic to obtain new tokens before expiry. We recommend refreshing when less than 5 minutes remain.

### Security Requirements

All integrations must meet minimum security standards:

**Transport Security**
- TLS 1.2 or higher required for all connections
- TLS 1.3 recommended for optimal security
- Certificate pinning supported but not required

**Credential Management**
- Store client secrets securely (not in source code)
- Rotate secrets periodically (annual minimum)
- Use separate credentials for sandbox and production

**IP Allowlisting**
- Production access can be restricted to specific IP addresses
- Contact support to configure IP allowlists

**Audit Logging**
- All API access is logged with client identification
- Logs retained for 7 years for regulatory compliance
- Access logs available via the partner portal

---

## Core API Operations

### Application Submission

Submit declined applications for matching:

**Endpoint:** `POST /api/v2/applications`

**Request Body:**
```json
{
  "external_reference": "YOUR-UNIQUE-ID-12345",
  "application_type": "personal_loan",
  "decline_reason": "affordability",
  "decline_date": "2024-01-15T14:30:00Z",
  
  "loan_details": {
    "amount_requested": 15000,
    "currency": "GBP",
    "term_months": 60,
    "purpose": "debt_consolidation"
  },
  
  "applicant": {
    "title": "Mr",
    "first_name": "James",
    "last_name": "Smith",
    "date_of_birth": "1985-06-20",
    "email": "james.smith@example.com",
    "phone": "+447700900123",
    
    "address": {
      "line1": "123 High Street",
      "line2": "Flat 4B",
      "city": "Manchester",
      "postcode": "M1 1AA",
      "country": "GB",
      "resident_since": "2019-03-01"
    },
    
    "employment": {
      "status": "employed",
      "employer_name": "Acme Corporation",
      "job_title": "Senior Analyst",
      "annual_income": 45000,
      "employed_since": "2018-01-15"
    },
    
    "financial": {
      "monthly_expenditure": 2200,
      "existing_credit_commitments": 450,
      "residential_status": "tenant"
    }
  },
  
  "consent": {
    "data_sharing": true,
    "marketing": false,
    "consent_timestamp": "2024-01-15T14:25:00Z",
    "consent_method": "online_checkbox",
    "consent_version": "v2.3"
  },
  
  "metadata": {
    "channel": "web",
    "campaign_code": "Q1_PROMO",
    "branch_code": null
  }
}
```

**Response (Success):**
```json
{
  "id": "app_7f8g9h0i1j2k3l4m",
  "status": "matched",
  "external_reference": "YOUR-UNIQUE-ID-12345",
  "created_at": "2024-01-15T14:30:05Z",
  
  "matches": [
    {
      "lender_id": "lndr_abc123",
      "lender_name": "Specialist Finance Ltd",
      "match_score": 0.89,
      "estimated_approval_probability": 0.72,
      "indicative_apr": "12.9%",
      "product_type": "personal_loan"
    },
    {
      "lender_id": "lndr_def456",
      "lender_name": "Alternative Credit Co",
      "match_score": 0.76,
      "estimated_approval_probability": 0.65,
      "indicative_apr": "18.9%",
      "product_type": "personal_loan"
    }
  ],
  
  "customer_url": "https://apply.lenderfunding.co.uk/c/xyz789",
  "expires_at": "2024-01-22T14:30:05Z"
}
```

### Retrieving Application Status

Check the current status of a submitted application:

**Endpoint:** `GET /api/v2/applications/{application_id}`

**Response:**
```json
{
  "id": "app_7f8g9h0i1j2k3l4m",
  "status": "referred",
  "external_reference": "YOUR-UNIQUE-ID-12345",
  "created_at": "2024-01-15T14:30:05Z",
  "updated_at": "2024-01-15T15:45:22Z",
  
  "matches": [...],
  
  "referrals": [
    {
      "lender_id": "lndr_abc123",
      "lender_name": "Specialist Finance Ltd",
      "referred_at": "2024-01-15T15:45:22Z",
      "status": "pending_decision",
      "decision": null,
      "decision_at": null
    }
  ]
}
```

### Listing Applications

Retrieve applications with filtering and pagination:

**Endpoint:** `GET /api/v2/applications`

**Query Parameters:**
- `status` - Filter by status (matched, referred, funded, etc.)
- `created_after` - ISO8601 datetime
- `created_before` - ISO8601 datetime
- `external_reference` - Your reference
- `page` - Page number (default: 1)
- `per_page` - Results per page (default: 50, max: 100)

**Example:**
```http
GET /api/v2/applications?status=funded&created_after=2024-01-01T00:00:00Z&per_page=20
```

### Batch Submission

For high-volume scenarios, submit multiple applications in a single request:

**Endpoint:** `POST /api/v2/applications/batch`

**Request Body:**
```json
{
  "applications": [
    { /* application 1 */ },
    { /* application 2 */ },
    { /* application N */ }
  ],
  "options": {
    "continue_on_error": true
  }
}
```

**Response:**
```json
{
  "batch_id": "batch_1a2b3c4d",
  "total": 100,
  "successful": 98,
  "failed": 2,
  "results": [
    { "index": 0, "status": "success", "application_id": "app_..." },
    { "index": 1, "status": "error", "error_code": "INVALID_POSTCODE" },
    ...
  ]
}
```

---

## Webhooks

### Overview

Webhooks provide real-time notifications when significant events occur. Rather than polling for updates, your system receives immediate notification, enabling responsive workflows.

### Webhook Events

| Event Type | Description |
|------------|-------------|
| `application.matched` | Matching complete, results available |
| `application.referred` | Customer clicked through to a lender |
| `application.decision` | Lender made approval/decline decision |
| `application.funded` | Loan completed and funded |
| `application.expired` | Application expired without action |

### Webhook Configuration

Configure webhooks via API or partner portal:

**Endpoint:** `POST /api/v2/webhooks`

```json
{
  "url": "https://your-system.com/webhooks/lenderfunding",
  "events": ["application.matched", "application.funded"],
  "secret": "your-webhook-signing-secret"
}
```

### Webhook Payload

```json
{
  "id": "evt_1234567890",
  "type": "application.funded",
  "created_at": "2024-01-20T10:15:30Z",
  
  "data": {
    "application_id": "app_7f8g9h0i1j2k3l4m",
    "external_reference": "YOUR-UNIQUE-ID-12345",
    "lender_id": "lndr_abc123",
    "lender_name": "Specialist Finance Ltd",
    "funded_amount": 15000,
    "funded_at": "2024-01-20T10:15:30Z",
    "commission": {
      "gross": 450.00,
      "your_share": 315.00,
      "currency": "GBP"
    }
  }
}
```

### Webhook Security

Verify webhook authenticity using HMAC signatures:

```http
X-LF-Signature: sha256=5d5c7e2f8a1b...
X-LF-Timestamp: 1705745730
```

Verification process (Python example):
```python
import hmac
import hashlib

def verify_webhook(payload, signature, timestamp, secret):
    signed_payload = f"{timestamp}.{payload}"
    expected = hmac.new(
        secret.encode(),
        signed_payload.encode(),
        hashlib.sha256
    ).hexdigest()
    return hmac.compare_digest(f"sha256={expected}", signature)
```

### Retry Policy

Failed webhook deliveries are retried with exponential backoff:
- Attempt 1: Immediate
- Attempt 2: 1 minute
- Attempt 3: 5 minutes
- Attempt 4: 30 minutes
- Attempt 5: 2 hours
- Attempt 6: 8 hours

After 6 failures, the webhook is marked as failed and alerts are generated.

---

## Error Handling

### Error Response Format

All errors follow a consistent format:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "details": [
      {
        "field": "applicant.email",
        "message": "Invalid email format"
      },
      {
        "field": "loan_details.amount_requested",
        "message": "Must be between 1000 and 100000"
      }
    ],
    "request_id": "req_abc123xyz"
  }
}
```

### Common Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `AUTHENTICATION_FAILED` | 401 | Invalid or expired token |
| `PERMISSION_DENIED` | 403 | Token lacks required scope |
| `NOT_FOUND` | 404 | Requested resource doesn't exist |
| `VALIDATION_ERROR` | 400 | Request body validation failed |
| `DUPLICATE_REFERENCE` | 409 | External reference already exists |
| `RATE_LIMITED` | 429 | Too many requests |
| `INTERNAL_ERROR` | 500 | Server-side error |

### Rate Limiting

API requests are rate-limited per client:

- **Standard tier:** 100 requests/minute
- **Premium tier:** 1,000 requests/minute
- **Enterprise tier:** Custom limits available

Rate limit headers are included in responses:
```http
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 87
X-RateLimit-Reset: 1705746000
```

When rate limited, wait until the reset timestamp before retrying.

---

## Sandbox Environment

### Overview

The sandbox environment provides a safe space for development and testing without affecting production data or generating real referrals.

**Sandbox Base URL:** `https://sandbox.api.lenderfunding.co.uk`

### Test Scenarios

Use specific values to trigger different scenarios:

| Scenario | Trigger |
|----------|---------|
| Multiple matches | Postcode: `M1 1AA` |
| Single match | Postcode: `B1 1AA` |
| No matches | Postcode: `ZZ1 1ZZ` |
| Validation error | Email: `invalid-email` |
| Server error | Email: `error@test.com` |

### Test Lenders

Sandbox includes simulated lenders with realistic behaviour:
- **Test Lender Alpha** - High approval rate, low APR
- **Test Lender Beta** - Medium approval rate, medium APR
- **Test Lender Gamma** - Specialist, variable outcomes

### Simulated Webhooks

Trigger webhook events manually via API:

```http
POST /api/v2/sandbox/simulate-webhook
{
  "application_id": "app_...",
  "event_type": "application.funded"
}
```

---

## Code Examples

### Node.js

```javascript
const axios = require('axios');

class LenderFundingClient {
  constructor(clientId, clientSecret, baseUrl = 'https://api.lenderfunding.co.uk') {
    this.clientId = clientId;
    this.clientSecret = clientSecret;
    this.baseUrl = baseUrl;
    this.accessToken = null;
    this.tokenExpiry = null;
  }

  async getAccessToken() {
    if (this.accessToken && this.tokenExpiry > Date.now() + 300000) {
      return this.accessToken;
    }

    const response = await axios.post(`${this.baseUrl}/oauth/token`, {
      grant_type: 'client_credentials',
      client_id: this.clientId,
      client_secret: this.clientSecret
    });

    this.accessToken = response.data.access_token;
    this.tokenExpiry = Date.now() + (response.data.expires_in * 1000);
    return this.accessToken;
  }

  async submitApplication(application) {
    const token = await this.getAccessToken();
    
    const response = await axios.post(
      `${this.baseUrl}/api/v2/applications`,
      application,
      {
        headers: {
          'Authorization': `Bearer ${token}`,
          'Content-Type': 'application/json'
        }
      }
    );
    
    return response.data;
  }

  async getApplication(applicationId) {
    const token = await this.getAccessToken();
    
    const response = await axios.get(
      `${this.baseUrl}/api/v2/applications/${applicationId}`,
      {
        headers: { 'Authorization': `Bearer ${token}` }
      }
    );
    
    return response.data;
  }
}

// Usage
const client = new LenderFundingClient('your_client_id', 'your_client_secret');

const result = await client.submitApplication({
  external_reference: 'APP-001',
  application_type: 'personal_loan',
  // ... full application data
});

console.log(`Application ${result.id} matched with ${result.matches.length} lenders`);
```

### Python

```python
import requests
from datetime import datetime, timedelta

class LenderFundingClient:
    def __init__(self, client_id, client_secret, base_url='https://api.lenderfunding.co.uk'):
        self.client_id = client_id
        self.client_secret = client_secret
        self.base_url = base_url
        self.access_token = None
        self.token_expiry = None

    def _get_access_token(self):
        if self.access_token and self.token_expiry > datetime.now() + timedelta(minutes=5):
            return self.access_token

        response = requests.post(
            f'{self.base_url}/oauth/token',
            data={
                'grant_type': 'client_credentials',
                'client_id': self.client_id,
                'client_secret': self.client_secret
            }
        )
        response.raise_for_status()
        
        data = response.json()
        self.access_token = data['access_token']
        self.token_expiry = datetime.now() + timedelta(seconds=data['expires_in'])
        return self.access_token

    def submit_application(self, application):
        token = self._get_access_token()
        
        response = requests.post(
            f'{self.base_url}/api/v2/applications',
            json=application,
            headers={'Authorization': f'Bearer {token}'}
        )
        response.raise_for_status()
        return response.json()

    def get_application(self, application_id):
        token = self._get_access_token()
        
        response = requests.get(
            f'{self.base_url}/api/v2/applications/{application_id}',
            headers={'Authorization': f'Bearer {token}'}
        )
        response.raise_for_status()
        return response.json()


# Usage
client = LenderFundingClient('your_client_id', 'your_client_secret')

result = client.submit_application({
    'external_reference': 'APP-001',
    'application_type': 'personal_loan',
    # ... full application data
})

print(f"Application {result['id']} matched with {len(result['matches'])} lenders")
```

---

## Support and Resources

### Documentation

- **API Reference:** https://lenderfunding.co.uk/api-docs
- **OpenAPI Specification:** https://api.lenderfunding.co.uk/openapi.json
- **Postman Collection:** Available in partner portal

### Support Channels

- **Technical Support:** tech-support@lenderfunding.co.uk
- **Partner Portal:** https://partners.lenderfunding.co.uk
- **Status Page:** https://status.lenderfunding.co.uk

### Integration Support

New partners receive dedicated integration support:
- Technical onboarding call
- Sandbox access and credentials
- Direct access to integration engineers during implementation
- Go-live validation and monitoring

---

## Conclusion

API integration with LenderFunding.co.uk is designed to be straightforward, secure, and powerful. Our RESTful architecture, comprehensive documentation, and dedicated support team ensure that partners can move from agreement to production quickly—typically within 24-48 hours.

Whether you're submitting declined applications for matching, receiving qualified leads, or building analytics on top of our platform, the API provides the capabilities you need.

---

**Ready to start integrating?**

Contact our partnerships team to obtain sandbox credentials and begin development.

🌐 [lenderfunding.co.uk](https://lenderfunding.co.uk)
📧 tech-support@lenderfunding.co.uk
📞 0800 XXX XXXX

*LenderFunding.co.uk - B2B Infrastructure for Lenders*

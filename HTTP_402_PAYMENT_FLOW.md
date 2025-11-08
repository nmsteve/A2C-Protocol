# HTTP 402 Payment Flow - SOHO BNPL Integration

## Overview
This document details the complete payment flow integrating HTTP 402 payment protocol with SOHO's on-chain credit system for Buy Now Pay Later (BNPL) transactions.

---

## Authentication & User Identity Flow

The `user_id` is established during SOHO Credit integration and exposed to agents through authentication. There are two authentication methods for agents to access user credit.

### 1. User Registration with SOHO

```
User → SOHO Mobile App/Web → [Optional: Wallet Connection] → On-chain Registration
```

**Process:**
1. User downloads SOHO app or visits SOHO web platform
2. User completes KYC/verification (off-chain)
3. **Wallet Assignment** (two options):
   - **Option A**: User connects existing wallet (MetaMask, Coinbase Wallet, etc.)
   - **Option B**: Backend generates random address for user automatically
4. SOHO admin calls `Creditor.registerBorrower(userWalletAddress)` on-chain
5. System creates:
   - **Off-chain identity**: `user_id` (user_abc123) - always created
   - **On-chain identity**: `borrower_address` (0x123...abc) - always created (provided or generated)
   - **Mapping**: `user_id ↔ borrower_address` stored in SOHO database

**Important Notes:**
- **Random addresses are identifiers only**: If backend generates a random address, it does NOT store the private key. The address is purely for on-chain credit tracking.
- **No key management needed**: SOHO backend (with `ADMIN_ROLE`) calls `spend()` on behalf of users, so user private keys are never required.
- **Connected wallets are optional**: Users can connect their own wallet if they want direct control, but it's not required for BNPL functionality.

---

### 2. Agent Authentication (Choose One Method)

Agents can authenticate using one of two methods:

### Method A: OAuth 2.0 Flow (Recommended)

**Use Case:** Third-party AI agents (ChatGPT, Claude, custom agents) that need delegated access to user's SOHO credit.

**Flow:**

1. **User initiates connection**
   ```
   User → Agent Platform → "Connect SOHO Credit" → OAuth Flow
   ```

2. **OAuth redirect to SOHO**
   ```
   GET https://auth.soho.finance/authorize?
     client_id=agent_openai_gpt4&
     redirect_uri=https://chatgpt.com/oauth/callback&
     response_type=code&
     scope=read:credit,authorize:purchases&
     state=random_state_123
   ```

3. **User approves in SOHO dashboard**
   ```json
   {
     "user_id": "user_abc123",
     "agent_client_id": "agent_openai_gpt4",
     "requested_permissions": ["read:credit", "authorize:purchases"],
     "approved": true,
     "spending_limits": {
       "per_transaction": 500.00,
       "daily": 1000.00,
       "monthly": 5000.00
     }
   }
   ```

4. **Agent receives authorization code**
   ```
   HTTP/1.1 302 Found
   Location: https://chatgpt.com/oauth/callback?code=AUTH_CODE_xyz789&state=random_state_123
   ```

5. **Agent exchanges code for access token**
   ```
   POST https://auth.soho.finance/token
   Content-Type: application/x-www-form-urlencoded

   grant_type=authorization_code&
   code=AUTH_CODE_xyz789&
   client_id=agent_openai_gpt4&
   client_secret=SECRET&
   redirect_uri=https://chatgpt.com/oauth/callback
   ```

   **Response:**
   ```json
   {
     "access_token": "soho_agent_token_abc123def456",
     "token_type": "Bearer",
     "expires_in": 3600,
     "refresh_token": "soho_refresh_xyz789",
     "scope": "read:credit authorize:purchases",
     "user_context": {
       "user_id": "user_abc123",
       "borrower_address": "0xBorrowerWallet456...",
       "credit_limit": 5000.00,
       "available_credit": 5000.00,
       "spending_limits": {
         "per_transaction": 500.00,
         "daily": 1000.00,
         "monthly": 5000.00
       }
     }
   }
   ```

6. **Agent uses token in all requests**
   ```http
   POST https://merchant.com/quote
   Authorization: Bearer soho_agent_token_abc123def456
   Content-Type: application/json

   {
     "product_id": "prod_12345",
     "quantity": 1
   }
   ```

**Key Features:**
- User grants explicit permission to agent
- Configurable spending limits per agent
- User can revoke access anytime from SOHO dashboard
- Token expires after defined period
- Supports multiple agents per user

---

### Method B: Direct API Key Authorization (For Trusted Agents)

**Use Case:** First-party agents or internal SOHO services that have pre-authorized access.

**Flow:**

1. **User generates API key in SOHO dashboard**
   ```
   User → SOHO Dashboard → "Create Agent API Key" → Configure Permissions
   ```

2. **System generates API key**
   ```json
   {
     "api_key": "sk_live_abc123def456ghi789",
     "user_id": "user_abc123",
     "borrower_address": "0xBorrowerWallet456...",
     "permissions": ["read_credit", "authorize_purchases"],
     "spending_limits": {
       "per_transaction": 500.00,
       "daily": 1000.00,
       "monthly": 5000.00
     },
     "created_at": "2025-11-01T10:00:00Z",
     "expires_at": "2026-11-01T10:00:00Z"
   }
   ```

3. **Agent uses API key directly**
   ```http
   POST https://api.soho.finance/v1/authorize
   X-API-Key: sk_live_abc123def456ghi789
   Content-Type: application/json

   {
     "merchant_address": "0xMerchant...",
     "amount": 250.00
   }
   ```

**Key Features:**
- Simpler integration (no OAuth flow)
- Long-lived credentials
- Same spending limit controls
- User can revoke keys anytime
- WARNING: Less suitable for third-party agents (security risk if leaked)

---

### Token/Key Validation Middleware

Regardless of authentication method, all requests are validated:

```javascript
// Merchant backend middleware
async function extractSOHOContext(req, res, next) {
  let userContext;
  
  // Check for OAuth token
  if (req.headers.authorization?.startsWith('Bearer ')) {
    const token = req.headers.authorization.replace('Bearer ', '');
    userContext = await sohoClient.validateToken(token);
  } 
  // Check for API key
  else if (req.headers['x-api-key']) {
    const apiKey = req.headers['x-api-key'];
    userContext = await sohoClient.validateApiKey(apiKey);
  }
  else {
    return res.status(401).json({ error: 'Missing authentication' });
  }
  
  // Attach to request
  req.sohoUser = {
    user_id: userContext.user_id,
    borrower_address: userContext.borrower_address,
    available_credit: userContext.available_credit
  };
  
  next();
}
```

### Identity Mapping Table

| Identity Type | Example | Purpose | Storage |
|---------------|---------|---------|---------|
| `user_id` | `user_abc123` | Off-chain user identifier | SOHO database |
| `borrower_address` | `0xBorrowerWallet456...` | On-chain wallet address | Blockchain |
| `agent_id` | `openai_gpt4` | Agent platform identifier | SOHO database |
| `session_id` | `session_xyz789` | Current shopping session | Redis/temporary |
| `authorization_id` | `auth_soho_123abc` | Payment authorization ID | SOHO database + blockchain |

### Security Flow Summary

```
┌──────────────┐
│     User     │
└──────┬───────┘
       │ 1. Connects wallet
       │ 2. Completes KYC
       ↓
┌──────────────────┐
│   SOHO Platform  │  Creates: user_id ↔ borrower_address
└──────┬───────────┘
       │ 3. User authorizes agent
       ↓
┌──────────────────┐
│  OAuth Flow      │  Issues: access_token with user_id
└──────┬───────────┘
       │ 4. Agent stores token
       ↓
┌──────────────────┐
│   Agent (GPT-4)  │  Uses token in all requests
└──────┬───────────┘
       │ 5. Makes purchase request
       │    Authorization: Bearer token
       │    X-SOHO-Context: user_id
       ↓
┌──────────────────┐
│ Merchant Backend │  Validates token → extracts user_id
└──────┬───────────┘
       │ 6. Triggers 402 payment
       ↓
┌──────────────────┐
│ SOHO Facilitator │  Maps: user_id → borrower_address
└──────┬───────────┘
       │ 7. Calls smart contract
       ↓
┌──────────────────┐
│ Creditor.spend() │  Uses: borrower_address (on-chain)
└──────────────────┘
```

### Token Payload Example

When agent makes a request with OAuth token, SOHO validates and returns:

```json
{
  "token_valid": true,
  "user_context": {
    "user_id": "user_abc123",
    "borrower_address": "0xBorrowerWallet456...",
    "email": "user@example.com",
    "kyc_verified": true,
    "credit_profile": {
      "credit_limit": 5000.00,
      "outstanding_debt": 0.00,
      "available_credit": 5000.00,
      "credit_score": 750
    },
    "agent_permissions": {
      "agent_id": "openai_gpt4",
      "scopes": ["read:credit", "authorize:purchases"],
      "spending_limits": {
        "per_transaction": 500.00,
        "daily": 1000.00,
        "monthly": 5000.00
      },
      "authorized_until": "2026-11-01T10:00:00Z"
    }
  },
  "rate_limit": {
    "remaining": 98,
    "reset_at": "2025-11-05T16:00:00Z"
  }
}
```

This ensures:
- Agent can't spoof user identity (token cryptographically signed)
- User maintains control (can revoke agent access anytime)
- Spending limits enforced (per-transaction, daily, monthly caps)
- Audit trail (all requests logged with agent_id + user_id)

---

## Flow Sequence

### 1. Browse Products
**Host:** Merchant Server  
**Actor:** User/Agent  
**Endpoint:** `GET /products`

#### Request Payload
```json
{
  "category": "electronics",
  "filters": {
    "price_range": {
      "min": 0,
      "max": 500
    },
    "brand": ["Sony", "Bose"],
    "rating_min": 4.0
  },
  "page": 1,
  "limit": 20
}
```

#### Response Payload
```json
{
  "status": "success",
  "products": [
    {
      "product_id": "prod_12345",
      "name": "Sony WH-1000XM5 Headphones",
      "description": "Industry-leading noise canceling headphones",
      "price": 249.99,
      "currency": "USD",
      "image_url": "https://cdn.merchant.com/products/sony-xm5.jpg",
      "sku": "B0BXYZ123",
      "in_stock": true,
      "rating": 4.8,
      "reviews_count": 15234
    }
  ],
  "pagination": {
    "current_page": 1,
    "total_pages": 5,
    "total_items": 97
  }
}
```

#### Description
User or AI agent browses available products. Merchant returns product catalog with pricing, availability, and metadata.

#### Request Fields Explained
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `category` | string | No | Product category filter |
| `filters` | object | No | Advanced filtering options |
| `filters.price_range` | object | No | Min/max price bounds |
| `filters.brand` | array | No | Brand name filters |
| `filters.rating_min` | number | No | Minimum rating threshold |
| `page` | integer | No | Pagination page number (default: 1) |
| `limit` | integer | No | Items per page (default: 20) |

#### Response Fields Explained
| Field | Type | Description |
|-------|------|-------------|
| `status` | string | Response status: "success" or "error" |
| `products` | array | Array of product objects |
| `products[].product_id` | string | Unique product identifier |
| `products[].name` | string | Product display name |
| `products[].price` | number | Product price in specified currency |
| `products[].currency` | string | Price currency (USD, EUR, etc.) |
| `products[].sku` | string | Stock keeping unit identifier |
| `products[].in_stock` | boolean | Availability status |
| `pagination` | object | Pagination metadata |

---

### 2. Request Quote
**Host:** Merchant Server  
**Actor:** Agent (authenticated with SOHO OAuth token)  
**Endpoint:** `POST /quote`

#### Request Payload
```http
POST /quote HTTP/1.1
Host: merchant.com
Authorization: Bearer soho_agent_token_abc123def456
Content-Type: application/json
```

```json
{
  "product_id": "prod_12345",
  "quantity": 1,
  "shipping_address": {
    "street": "123 Main St",
    "city": "New York",
    "state": "NY",
    "zip": "10001",
    "country": "US"
  }
}
```

#### Response Payload
```json
{
  "quote_id": "quote_xyz789",
  "product_details": {
    "product_id": "prod_12345",
    "name": "Sony WH-1000XM5 Headphones",
    "price": 249.99,
    "quantity": 1,
    "subtotal": 249.99
  },
  "shipping": {
    "method": "standard",
    "cost": 0.00,
    "estimated_days": 3,
    "carrier": "UPS"
  },
  "tax": {
    "amount": 21.87,
    "rate": 0.0875,
    "jurisdiction": "NY"
  },
  "total": 271.86,
  "quote_expires_at": "2025-11-05T16:00:00Z"
}
```

#### Description
Agent requests detailed quote including product pricing, shipping costs, and tax calculations. Merchant returns standard quote without BNPL information—credit options are checked separately with the SOHO facilitator.

#### Request Fields Explained
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| **Headers** | | | |
| `Authorization` | string | Yes | OAuth Bearer token: `Bearer soho_agent_token_...` |
| **Body** | | | |
| `product_id` | string | Yes | Product identifier from catalog |
| `quantity` | integer | Yes | Number of items to purchase |
| `shipping_address` | object | Yes | Delivery address details |
| `shipping_address.street` | string | Yes | Street address |
| `shipping_address.city` | string | Yes | City name |
| `shipping_address.state` | string | Yes | State/province code |
| `shipping_address.zip` | string | Yes | Postal code |
| `shipping_address.country` | string | Yes | Country code (ISO 3166-1) |

#### Response Fields Explained
| Field | Type | Description |
|-------|------|-------------|
| `quote_id` | string | Unique quote identifier (valid for limited time) |
| `product_details` | object | Product information and pricing |
| `product_details.subtotal` | number | Product price × quantity |
| `shipping` | object | Shipping method and cost details |
| `shipping.method` | string | Delivery speed tier |
| `shipping.estimated_days` | integer | Expected delivery timeframe |
| `tax` | object | Tax calculation details |
| `tax.amount` | number | Tax amount in currency |
| `tax.rate` | number | Tax rate percentage (decimal) |
| `total` | number | Final order total (subtotal + shipping + tax) |
| `quote_expires_at` | string | ISO 8601 timestamp when quote expires |

---

### 3. Check BNPL Eligibility
**Host:** SOHO Facilitator  
**Actor:** Agent (authenticated with SOHO OAuth token)  
**Endpoint:** `POST /facilitator/v1/bnpl-options`

#### Request Payload
```http
POST /facilitator/v1/bnpl-options HTTP/1.1
Host: api.soho.finance
Authorization: Bearer soho_agent_token_abc123def456
Content-Type: application/json
```

```json
{
  "amount": 271.86,
  "merchant_id": "merchant_amazon",
  "quote_id": "quote_xyz789"
}
```

#### Response Payload
```json
{
  "available": true,
  "installment_plans": [
    {
      "plan_id": "plan_4x",
      "term": "4 payments",
      "payment_amount": 67.97,
      "frequency": "bi-weekly",
      "first_payment_due": "2025-11-06",
      "interest_rate": 0,
      "total_cost": 271.86
    },
    {
      "plan_id": "plan_6x",
      "term": "6 payments",
      "payment_amount": 45.31,
      "frequency": "monthly",
      "first_payment_due": "2025-11-06",
      "interest_rate": 0,
      "total_cost": 271.86
    }
  ],
  "credit_check": {
    "user_credit_limit": 5000.00,
    "available_credit": 4728.14,
    "outstanding_balance": 271.86,
    "pre_approved": true
  },
  "spending_limits": {
    "per_transaction": 500.00,
    "daily": 1000.00,
    "monthly": 5000.00,
    "daily_spent": 0.00,
    "monthly_spent": 0.00
  },
  "approval_required": false,
  "reason": "Transaction amount within per-transaction limit"
}
```

#### Description
After receiving merchant quote, agent calls SOHO facilitator separately to check BNPL eligibility. Facilitator:
1. Extracts `user_id` from OAuth token
2. Looks up `borrower_address` from database
3. Checks on-chain credit via `Creditor.getAvailableCredit(borrower_address)`
4. Validates against spending limits
5. Returns available payment plans and approval requirements

**Key Benefits:**
- Merchant has no BNPL logic or integration
- User credit info stays private (merchant never sees it)
- Agent can check BNPL options for any merchant
- Facilitator owns all credit decisions

#### Request Fields Explained
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| **Headers** | | | |
| `Authorization` | string | Yes | OAuth Bearer token containing user identity |
| **Body** | | | |
| `amount` | number | Yes | Total purchase amount from quote |
| `merchant_id` | string | Yes | Merchant identifier |
| `quote_id` | string | Yes | Quote reference from merchant |

#### Response Fields Explained
| Field | Type | Description |
|-------|------|-------------|
| `available` | boolean | Whether BNPL is available for this user/amount |
| `installment_plans` | array | Available payment plan options |
| `installment_plans[].plan_id` | string | Plan identifier |
| `installment_plans[].term` | string | Human-readable payment schedule |
| `installment_plans[].payment_amount` | number | Per-installment payment amount |
| `installment_plans[].frequency` | string | Payment frequency (bi-weekly, monthly) |
| `installment_plans[].interest_rate` | number | APR (0 for interest-free) |
| `credit_check` | object | On-chain credit validation results |
| `credit_check.user_credit_limit` | number | Total credit limit from `BorrowerProfile.creditLimit` |
| `credit_check.available_credit` | number | Remaining credit (`creditLimit - outstandingDebt`) |
| `credit_check.pre_approved` | boolean | Whether user has sufficient credit |
| `spending_limits` | object | User's spending limit configuration |
| `spending_limits.per_transaction` | number | Maximum single transaction amount |
| `spending_limits.daily` | number | Maximum daily spending |
| `spending_limits.monthly` | number | Maximum monthly spending |
| `approval_required` | boolean | Whether user approval needed (amount > limit) |
| `reason` | string | Explanation of approval decision |

---

### 4. Create Order (Trigger HTTP 402)
**Host:** Merchant Server  
**Actor:** Agent  
**Endpoint:** `POST /order`

#### Request Payload
```json
{
  "quote_id": "quote_xyz789",
  "idempotency_key": "order_idempotent_456def"
}
```

#### Response Payload (HTTP 402 Payment Required)

**Standard x402 Protocol Response:**
```http
HTTP/1.1 402 Payment Required
Content-Type: application/json
```

```json
{
  "description": "Payment for Sony WH-1000XM5 Headphones",
  "resource": "POST /order",
  "price": "$271.86",
  "recipient": "0xMerchantAddress123...",
  "network": "base",
  "order_context": {
    "order_id": "order_pending_789xyz",
    "quote_id": "quote_xyz789"
  }
}
```

#### Description
Agent requests order creation. Merchant server **always** responds with HTTP 402 Payment Required, regardless of amount or user limits. The merchant is stateless and doesn't know about BNPL or payment methods.

**Merchant is payment-method agnostic:**
- Does NOT specify how to pay (SOHO, Klarna, crypto, card, etc.)
- Does NOT include facilitator URLs
- Simply states: "To complete this order, pay $271.86 to this address on Base network"

**Agent decides payment method:**
- Agent checks user's available payment options (SOHO credit, other BNPL, direct payment, etc.)
- If user has SOHO credit → Agent calls SOHO facilitator
- If user prefers other method → Agent uses that service
- Merchant doesn't care—just needs payment confirmation

#### Request Fields Explained
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `quote_id` | string | Yes | Valid quote ID from previous step |
| `idempotency_key` | string | Yes | Unique key to prevent duplicate orders |

#### Response Fields Explained (HTTP 402)
| Field | Type | Description |
|-------|------|-------------|
| `description` | string | Human-readable description of what's being paid for |
| `resource` | string | The endpoint being requested (e.g., "POST /order") |
| `price` | string | Amount to pay in format "$271.86" |
| `recipient` | string | Merchant's wallet address for settlement |
| `network` | string | Blockchain network (base, ethereum, etc.) |
| `order_context` | object | Additional context for the order (merchant-specific) |
| `order_context.order_id` | string | Pending order identifier |
| `order_context.quote_id` | string | Quote reference |

**Payment Method Selection:**
The merchant does NOT specify a payment method or facilitator. The agent (with user's authenticated context) decides how to pay:
- **SOHO BNPL**: If user has SOHO credit, agent calls `https://api.soho.finance/facilitator/v1/pay`
- **Other BNPL**: Agent could use Klarna, Affirm, etc. via their APIs
- **Direct Payment**: Agent could pay directly with USDC/stablecoins on-chain
- **Traditional**: Agent could use credit card via Stripe/Coinbase Commerce

This follows the true spirit of HTTP 402: merchant requests payment, agent/user chooses method.

---

### 5. Payment Processing (Agent Chooses Method)

After receiving HTTP 402, the agent decides how to fulfill the payment based on user's available options. 

**Agent's Decision Logic:**
```
1. Agent receives 402: "Pay $271.86 to 0xMerchant... on Base"
2. Agent checks user's authenticated payment methods:
   - Has SOHO credit? ✓
   - Has Klarna account? 
   - Has USDC wallet?
3. Agent chooses best option (example: SOHO credit)
4. Agent calls chosen payment service
```

**This section shows SOHO BNPL as one payment option. Agent could alternatively use:**
- **Klarna/Affirm**: Similar facilitator API flow
- **Direct Crypto**: Transfer USDC directly to merchant address
- **Credit Card**: Use Stripe/Coinbase Commerce gateway
- **Other**: Any payment rail that settles to merchant's address

---

#### Option A: Pay with SOHO Credit
**Host:** SOHO Payment Gateway (Facilitator)  
**Actor:** Agent (with SOHO OAuth token)  
**Endpoint:** `POST /v1/pay`

**Note:** Agent chooses to use SOHO because user has authenticated SOHO credit. Merchant never specified SOHO—agent made this decision.

#### Request Payload
```http
POST /v1/pay HTTP/1.1
Host: api.soho.finance
Authorization: Bearer soho_agent_token_abc123def456
Content-Type: application/json
```

```json
{
  "amount": 271.86,
  "recipient": "0xMerchantAddress123...",
  "network": "base",
  "order_context": {
    "order_id": "order_pending_789xyz",
    "quote_id": "quote_xyz789",
    "merchant_id": "merchant_amazon"
  }
}
```

#### SOHO Facilitator Process

The facilitator extracts `user_id` and `borrower_address` from the OAuth token, then checks spending limits:

**Decision Flow:**
```
1. Extract user context from OAuth token
2. Get user's spending limits from database
3. Check: amount <= per_transaction_limit?
   
   YES → Path A: Auto-approve (execute immediately)
   NO  → Path B: Require user approval (wait for confirmation)
```

---

#### Path A: Auto-Approved (Amount Within Limit)

**Condition:** `$271.86 <= $500` (per-transaction limit)

**Facilitator Actions:**
1. Extracts `user_id` from OAuth token
2. Looks up `borrower_address` from database: `user_id → borrower_address`
3. Validates borrower has sufficient credit via `Creditor.getAvailableCredit(borrower_address)`
4. **Backend wallet calls**: `Creditor.spend(borrower_address, merchant_address, amount)` using `ADMIN_ROLE`
5. Smart contract mints SOHOCredit tokens to merchant
6. Smart contract updates borrower's outstanding debt on-chain
7. Returns payment hash immediately

**Important:** The facilitator backend uses its own admin wallet to call `spend()`, not the user's wallet. The `borrower_address` parameter identifies whose credit to use, but the transaction is signed by the backend.

**Response (HTTP 200 - Immediate):**
```json
{
  "status": "paid",
  "payment_hash": "0xabc123def456...",
  "blockchain_transaction": {
    "transaction_id": 12345,
    "network": "base",
    "from": "0xBorrowerWallet456...",
    "to": "0xMerchantAddress123...",
    "timestamp": "2025-11-06T15:31:00Z",
    "block_number": 8234567
  },
  "credit_update": {
    "previous_outstanding_debt": 0.00,
    "new_outstanding_debt": 271.86,
    "available_credit": 4728.14,
    "credit_score": 750
  },
  "approved_at": "2025-11-06T15:31:00Z"
}
```

---

#### Path B: Requires User Approval (Amount Exceeds Limit)

**Condition:** `$600 > $500` (per-transaction limit)

**Facilitator Actions:**
1. Creates pending approval request in database
2. Sends push notification to user's mobile device
3. Creates approval entry in user's dashboard
4. Returns pending status with approval ID

**Response (HTTP 202 - Pending):**
```json
{
  "status": "pending_approval",
  "approval_id": "appr_xyz789abc",
  "reason": "Transaction amount exceeds per-transaction limit",
  "details": {
    "amount": 600.00,
    "per_transaction_limit": 500.00,
    "product_name": "Sony WH-1000XM5 Headphones",
    "merchant": "Amazon"
  },
  "approval_url": "https://soho.app/approvals/appr_xyz789abc",
  "qr_code": "https://api.soho.finance/qr/appr_xyz789abc",
  "expires_at": "2025-11-06T16:00:00Z",
  "notification_sent": true,
  "poll_url": "https://api.soho.finance/v1/pay/status?approval_id=appr_xyz789abc",
  "webhook_url": "https://agent-callback.com/webhook" 
}
```

**User Approval Flow:**

1. **User receives push notification:**
   ```
   "Approve $600 purchase?"
   
   Sony WH-1000XM5 Headphones
   Amazon
   
   [Approve] [Reject]
   ```

2. **User clicks "Approve" in SOHO app**

3. **SOHO backend:**
   - Validates user identity
   - Records approval timestamp
   - Looks up `borrower_address` from user's profile
   - **Backend wallet calls**: `Creditor.spend(borrower_address, merchant_address, amount)` using `ADMIN_ROLE`
   - Updates approval status to "approved"
   - Triggers webhook callback (if provided)

4. **Agent polls status endpoint:**

**Agent Polling:**
```http
GET /v1/pay/status?approval_id=appr_xyz789abc HTTP/1.1
Authorization: Bearer soho_agent_token_abc123def456
```

**Response (While Pending):**
```json
{
  "status": "pending_approval",
  "approval_id": "appr_xyz789abc",
  "created_at": "2025-11-06T15:31:00Z",
  "expires_at": "2025-11-06T16:00:00Z"
}
```

**Response (After User Approves):**
```json
{
  "status": "paid",
  "payment_hash": "0xdef789ghi012...",
  "blockchain_transaction": {
    "transaction_id": 12346,
    "network": "base",
    "from": "0xBorrowerWallet456...",
    "to": "0xMerchantAddress123...",
    "timestamp": "2025-11-06T15:35:00Z",
    "block_number": 8234590
  },
  "credit_update": {
    "previous_outstanding_debt": 0.00,
    "new_outstanding_debt": 600.00,
    "available_credit": 4400.00,
    "credit_score": 750
  },
  "approved_at": "2025-11-06T15:35:00Z",
  "approved_by": "user",
  "approval_method": "mobile_app"
}
```

**Response (If User Rejects):**
```json
{
  "status": "rejected",
  "approval_id": "appr_xyz789abc",
  "rejected_at": "2025-11-06T15:33:00Z",
  "rejected_by": "user",
  "reason": "User declined the transaction"
}
```

**Response (If Timeout):**
```json
{
  "status": "expired",
  "approval_id": "appr_xyz789abc",
  "expired_at": "2025-11-06T16:00:00Z",
  "reason": "User did not respond within timeout period"
}
```

---

#### Description

**Important Context:**
- Agent chose to use SOHO credit (one of many payment options)
- Merchant never specified SOHO—this was agent's decision
- Agent could have chosen Klarna, direct crypto payment, credit card, etc.

The SOHO facilitator is the **intelligent payment processor** that:
1. Enforces spending limits
2. Manages approval workflows
3. Calls blockchain contracts
4. Handles push notifications
5. Provides polling/webhook patterns for async operations

**Key architectural principle:** Merchant remains payment-method agnostic. All payment intelligence lives in the chosen facilitator (SOHO, Klarna, Stripe, etc.).

#### Request Fields Explained
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| **Headers** | | | |
| `Authorization` | string | Yes | OAuth Bearer token containing user identity |
| **Body** | | | |
| `amount` | number | Yes | Transaction amount in currency units |
| `recipient` | string | Yes | Merchant's blockchain wallet address |
| `network` | string | Yes | Blockchain network identifier |
| `order_context` | object | Yes | Order metadata for validation |
| `order_context.order_id` | string | Yes | Pending order identifier from merchant |
| `order_context.quote_id` | string | Yes | Quote reference |
| `order_context.merchant_id` | string | Yes | Merchant identifier |

#### Response Fields Explained

**Common Fields:**
| Field | Type | Description |
|-------|------|-------------|
| `status` | string | Payment status: "paid", "pending_approval", "rejected", "expired" |
| `payment_hash` | string | Blockchain transaction hash (when paid) |
| `blockchain_transaction` | object | On-chain transaction details |
| `credit_update` | object | Updated credit profile information |

**Approval-Specific Fields:**
| Field | Type | Description |
|-------|------|-------------|
| `approval_id` | string | Unique approval request identifier |
| `approval_url` | string | Deep link to approval page in SOHO app |
| `qr_code` | string | QR code URL for mobile approval |
| `poll_url` | string | Endpoint for polling approval status |
| `webhook_url` | string | Callback URL for status updates (if agent provided) |
| `expires_at` | string | When approval request expires |
| `notification_sent` | boolean | Whether push notification was sent |

---

### 6. Retry Order with Payment Hash
**Host:** Merchant Server  
**Actor:** Agent  
**Endpoint:** `POST /order` (retry)

#### Request Payload
```json
{
  "quote_id": "quote_xyz789",
  "idempotency_key": "order_idempotent_456def",
  "payment_hash": "0xabc123def456..."
}
```

#### Response Payload
```json
{
  "status": "success",
  "order_id": "order_confirmed_789xyz",
  "order_details": {
    "order_number": "AMZ-123-4567890-1234567",
    "order_date": "2025-11-06T15:31:30Z",
    "status": "confirmed",
    "total_amount": 271.86,
    "payment_method": "blockchain"
  },
  "shipping_details": {
    "estimated_delivery": "2025-11-09",
    "carrier": "UPS",
    "tracking_number": "1Z999AA10123456784",
    "tracking_url": "https://www.ups.com/track?tracknum=1Z999AA10123456784"
  },
  "blockchain_confirmation": {
    "transaction_id": 12345,
    "payment_hash": "0xabc123def456...",
    "network": "base",
    "verified_at": "2025-11-06T15:31:30Z"
  }
}
```

#### Description
Agent retries order creation with payment hash. Merchant backend:
1. Verifies payment hash independently on blockchain (via RPC node or explorer API)
2. Validates transaction recipient matches merchant's address
3. Validates transaction amount matches order total
4. Checks transaction is confirmed (has block number)
5. Checks idempotency key to prevent duplicate orders
6. Confirms order and ships product

**Merchant doesn't need to know:**
- Payment method used (SOHO BNPL, Klarna, direct crypto, credit card, etc.)
- Payment plan details (installments, schedules, etc.)
- Credit limits or approval workflows

**Merchant verifies payment INDEPENDENTLY:**
- **On-chain verification** via blockchain RPC/explorer API
- Does NOT call facilitator's `/verify` endpoint (trustless verification)
- Checks transaction directly on blockchain

**Independent Verification Flow:**
```javascript
// Merchant verifies payment hash directly on blockchain
const web3 = new Web3(BASE_RPC_URL);
const tx = await web3.eth.getTransaction(payment_hash);

// Verify independently:
if (tx && 
    tx.to.toLowerCase() === merchantAddress.toLowerCase() &&
    parseFloat(web3.utils.fromWei(tx.value, 'ether')) >= orderAmount &&
    tx.blockNumber && // Transaction is confirmed
    await web3.eth.getTransactionReceipt(payment_hash).status === 1) { // Success
  
  // Payment verified - ship product
  return confirmOrder();
}
```

**Alternative verification methods:**
- Basescan/Etherscan API: `GET /api?module=transaction&action=gettxreceiptstatus&txhash={hash}`
- Direct RPC node query
- Subgraph query (The Graph)
- Own blockchain indexer

**Key principle:** Merchant trusts blockchain, not facilitators. Payment hash is cryptographic proof.

#### Request Fields Explained
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `quote_id` | string | Yes | Same quote ID from initial request |
| `idempotency_key` | string | Yes | Same key as initial request (prevents duplicates) |
| `payment_hash` | string | Yes | Blockchain transaction hash from payment provider |

#### Response Fields Explained
| Field | Type | Description |
|-------|------|-------------|
| `status` | string | Request status: "success" or "error" |
| `order_id` | string | Confirmed order identifier |
| `order_details` | object | Order confirmation details |
| `order_details.order_number` | string | Merchant's order number |
| `order_details.order_date` | string | ISO 8601 order creation timestamp |
| `order_details.status` | string | Order status: "confirmed", "processing", etc. |
| `order_details.payment_method` | string | Generic payment method type |
| `shipping_details` | object | Shipping and tracking information |
| `shipping_details.estimated_delivery` | string | Expected delivery date |
| `shipping_details.tracking_number` | string | Shipment tracking number |
| `blockchain_confirmation` | object | On-chain transaction verification |
| `blockchain_confirmation.payment_hash` | string | Transaction hash on blockchain |
| `blockchain_confirmation.verified_at` | string | Verification timestamp |

---

## Smart Contract Integration

### Key Contract Functions Used

#### Creditor.sol - `spend()`
```solidity
function spend(
    address borrower,
    address merchant,
    uint256 amount
) external nonReentrant
```

**Called by:** SOHO Payment Gateway (using backend's `ADMIN_ROLE` wallet)  
**Purpose:** Execute credit spend transaction on behalf of borrower  

**Access Control:**
- Currently requires: `msg.sender == borrower` (will be updated to allow `ADMIN_ROLE`)
- **Planned change**: Allow either borrower OR admin to call this function
- SOHO backend acts as trusted intermediary with `ADMIN_ROLE`

**Why Admin Can Spend:**
- Borrower addresses are often just identifiers (no private keys stored)
- Backend manages spending approval through OAuth/API key flows
- User intent is verified through authentication, not transaction signatures
- On-chain function still tracks per-borrower credit limits and debt

**Actions:**
- Validates borrower registration (`isBorrowerRegistered()`)
- Validates merchant authorization (`isMerchantAuthorized()`)
- Checks available credit: `availableCredit = creditLimit - outstandingDebt`
- Verifies global limit: `currentSupply + amount <= 70% of vaultTVL`
- Mints SOHOCredit tokens to merchant
- Updates `BorrowerProfile`:
  - `outstandingDebt += amount`
  - `totalSpent += amount`
  - `spendingCount++`
  - `lastActivityTime = block.timestamp`
- Creates `Transaction` record
- Emits `Spent` event

**Transaction Flow:**
```
User authenticates → OAuth token contains user_id
                   → Backend looks up: user_id → borrower_address
                   → Backend wallet (ADMIN_ROLE) calls:
                     spend(borrower_address, merchant_address, amount)
```

#### Creditor.sol - `repay()`
```solidity
function repay(
    address borrower,
    uint256 amount,
    address stablecoin
) external nonReentrant
```

**Called by:** User/Agent for installment payments  
**Purpose:** Process BNPL installment payments  
**Actions:**
- Validates borrower has outstanding debt
- Accepts stablecoin payment (USDC, USDT, DAI)
- Burns equivalent SOHOCredit tokens
- Updates `BorrowerProfile`:
  - `outstandingDebt -= amount`
  - `totalRepaid += amount`
  - `repaymentCount++`
  - `creditScore` updated via `_updateCreditScore()`
- May increase `creditLimit` based on payment behavior
- Transfers stablecoin to vault
- Emits `Repaid` event

#### SOHOVault.sol - `merchantWithdraw()`
```solidity
function merchantWithdraw(
    address merchant,
    uint256 amount,
    uint256 withdrawalId
) external onlyCreditor
```

**Called by:** Creditor contract when merchant withdraws  
**Purpose:** Convert SOHOCredit tokens to stablecoins  
**Actions:**
- Burns SOHOCredit tokens from merchant balance
- Calculates withdrawal fee (2.5%)
- Withdraws from Aave (if needed for liquidity)
- Transfers stablecoin to merchant
- Sends fee to Treasury
- Updates merchant balance in Creditor
- Emits `MerchantWithdrawal` event

---

## Complete Flow Diagram

```
┌─────────────┐         ┌─────────────────┐         ┌──────────────────┐         ┌──────────────┐
│             │         │                 │         │                  │         │              │
│   Agent     │         │    Merchant     │         │   SOHO           │         │  Blockchain  │
│   (AI/User) │         │    Backend      │         │   Facilitator    │         │  (Base)      │
│             │         │   (Stateless)   │         │   (Smart)        │         │              │
└──────┬──────┘         └────────┬────────┘         └────────┬─────────┘         └──────┬───────┘
       │                         │                           │                          │
       │  1. GET /products       │                           │                          │
       │────────────────────────>│                           │                          │
       │  Product catalog        │                           │                          │
       │<┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄│                           │                          │
       │                         │                           │                          │
       │  2. POST /quote         │                           │                          │
       │────────────────────────>│                           │                          │
       │  Quote    │                           │                          │
       │<┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄│                           │                          │
       │                         │                           │                          │
       │                         │                           │                          │
       │  3. POST /bnpl-options  │                           │                          │
       │────────────────────────────────────────────────────>│                          │
       │  (check credit)         │                           │                          │
       │                         │                           │                          │
       │  BNPL plans + approval  │                           │                          │
       │<┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄│                          │
       │                         │                           │                          │
       │                         │                           │                          │
       │  4. POST /order         │                           │                          │
       │────────────────────────>│                           │                          │
       │                         │                           │                          │
       │  402 Payment Required   │                           │                          │
       │<┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄│                           │                          │
       │  (no payment method)    │                           │                          │
       │                         │                           │                          │
       │  [Agent chooses SOHO]   │                           │                          │
       │                         │                           │                          │
       │  5. POST /v1/pay        │                           │                          │
       │────────────────────────────────────────────────────>│                          │
       │  (agent's choice)       │                           │                          │
       │                         │                           │  Calls Creditor.spend()  │
       │                         │                           │─────────────────────────>│
       │                         │                           │                          │
       │  payment_hash           │                           │                          │
       │<┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄│                          │
       │                         │                           │                          │
       │                         │                           │                          │
       │  6. POST /order (retry) │                           │                          │
       │────────────────────────>│                           │                          │
       │  + payment_hash         │                           │                          │
       │                         │                           │                          │
       │                         │  Verify hash on-chain     │                          │
       │                         │──────────────────────────────────────────────────────>│
       │                         │                           │                          │
       │                         │  Transaction confirmed    │                          │
       │                         │<┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄│
       │                         │                           │                          │
       │  Order confirmation     │                           │                          │
       │<┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄│                           │                          │
       │                         │                           │                          │
```

**Flow Breakdown:**

1. **Browse Products**: Agent gets product catalog from merchant
2. **Get Quote**: Agent requests pricing from merchant 
3. **Check BNPL Options**: Agent separately calls SOHO facilitator to check user's credit and available payment plans
4. **Create Order**: Agent creates order, merchant returns 402 with payment details (no payment method specified)
5. **Agent Chooses Payment Method**: Agent decides to use SOHO credit (could have chosen Klarna, crypto, card, etc.)
6. **Payment Processing**: Agent calls chosen facilitator (SOHO)
   - **Path A**: Auto-approved (within limits) → immediate payment_hash
   - **Path B**: Requires approval (over limits) → approval_request_id → polling/webhook
7. **Order Fulfillment**: Agent retries order with payment_hash, merchant verifies and confirms

**Key Architectural Points:**
- Merchant is **payment-method agnostic**: Never specifies SOHO, Klarna, or any facilitator
- Agent has **payment choice**: Selects best option based on user's authenticated payment methods
- Follows **true HTTP 402**: "Payment required" not "Pay via this specific service"

---

## Additional Notes

### Credit Limit Management
- Initial credit limit: Set via `Creditor.baseCreditLimit`
- Dynamic updates: Based on `creditScore` from repayment behavior
- Global cap: 70% of `SOHOVault` TVL prevents over-lending

### Payment Flow States
1. **Pre-authorization**: Check credit availability
2. **Authorization**: Lock credit, mint tokens
3. **Settlement**: Confirm order, create loan record
4. **Repayment**: Process installments via `repay()`
5. **Merchant Withdrawal**: Convert tokens to stablecoins

### Error Handling
- `Creditor__InsufficientCredit`: User exceeds credit limit
- `Creditor__ExceedsMaxSupply`: Global credit limit reached
- `Creditor__MerchantNotRegistered`: Invalid merchant
- `Creditor__BorrowerNotRegistered`: Invalid borrower

### Security Features
- ReentrancyGuard on all state-changing functions
- Role-based access control via `SOHOAccessControl`
- Idempotency keys prevent duplicate orders
- Payment proof verification before order confirmation
- On-chain transaction records for audit trail

---

## Related Documentation
- [Creditor Contract](../src/Creditor.sol)
- [SOHOVault Contract](../src/SOHOVault.sol)
- [TMRW Agent Payment Rails](./TMRW_AGENT_PAYMENT_RAILS.md)
- [AI Payment Protocols Integration](./AI_PAYMENT_PROTOCOLS_INTEGRATION.md)

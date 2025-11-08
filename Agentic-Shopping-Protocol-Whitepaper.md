# A2C Protocol: Practical E-Commerce Implementation Guide for Agent Payments Protocol (AP2)

**Version 1.0**  
**Date:** November 8, 2025  
**Author:** Stephen M. Njugi

---

## Abstract

The emergence of autonomous AI agents has created new paradigms for digital commerce. Google's **Agent Payments Protocol (AP2)**, developed with 60+ industry partners including PayPal, Mastercard, Coinbase, and major technology companies, provides the foundational framework for secure, authenticated agent-driven payments through mandates and verifiable credentials.

This white paper proposes **A2C (Agent-to-Commerce)** as a **practical implementation guide** for AP2 specifically tailored to e-commerce workflows. While AP2 defines the authorization and payment security model, A2C provides concrete endpoint specifications, data structures, and implementation patterns for the complete shopping lifecycle: product discovery, purchase intent, payment execution, and order confirmation.

**Positioning:**
- **AP2** = Core payment authorization protocol (mandates, verifiable credentials, security model)
- **A2C** = E-commerce implementation layer built on AP2 (browse, buy, pay, confirm workflows)

A2C demonstrates how to implement AP2's Intent Mandates and Cart Mandates within standard e-commerce scenarios, leveraging HTTP 402 Payment Required responses, OAuth 2.0 authentication, and flexible spending limits. It introduces four core endpoints—`/agent-browse`, `/agent-buy`, `/agent-pay`, and `/agent-confirm`—that together operationalize AP2 for merchant-agent interactions.

---

## 1. Introduction

### 1.1 Background

Autonomous AI agents are rapidly evolving from simple chatbots to sophisticated digital entities capable of making decisions, executing transactions, and managing complex workflows. As these agents become more prevalent, the need for standardized protocols that enable them to participate in economic activities becomes critical.

Current agent communication and payment protocols include:
- **Agent-to-Agent (A2A) Protocol**: Facilitating communication between autonomous agents
- **Agent Payments Protocol (AP2)**: Google's open protocol with 60+ partners (including PayPal, Mastercard, Coinbase, Salesforce) for secure agent-initiated payment transactions using mandates and verifiable credentials
- **A2A x402 Extension**: Production-ready crypto payment extension for AP2
- **x402 Protocol**: Enabling services to charge for API or content access over HTTP

**AP2's Foundation:**

AP2 provides the critical security and authorization layer for agent payments through:
- **Intent Mandates**: Cryptographically-signed contracts capturing user's purchase intent and authorization rules
- **Cart Mandates**: Tamper-proof records of exact items, prices, and payment details
- **Verifiable Credentials**: Digital proof of authorization that creates non-repudiable audit trails
- **Human-Present & Delegated Scenarios**: Support for both real-time purchases and autonomous tasks

**The E-Commerce Implementation Gap:**

While AP2 excellently solves authorization, authenticity, and accountability for agent payments, it focuses on the payment security model rather than prescribing specific e-commerce workflow implementations. Developers need practical guidance on:
- How to structure product discovery APIs for agents
- When and how to create Intent Mandates during shopping
- How to map shopping cart operations to Cart Mandates
- How merchants should expose inventory and pricing
- How to integrate AP2 mandates with existing e-commerce platforms

**A2C's Role:**

A2C provides this implementation layer—a concrete, opinionated guide for building AP2-compliant e-commerce systems with clear endpoint specifications, data structures, and workflow patterns.

### 1.2 Problem Statement

While HTTP 402 Payment Required provides a foundation for payment requests, existing protocol implementations exhibit the following limitations for e-commerce applications:

1. **Incomplete E-Commerce Context**: While HTTP 402 can be extended to include rich payment data (price, recipient, network, order details), most existing implementations lack standardized structures for:
   - Product catalogs with dynamic pricing
   - Quantity specifications and bulk ordering
   - Shipping address management
   - Tax calculations and itemized breakdowns
   - Multiple payment methods and facilitator integration

2. **Lack of Shopping Context**: No standardized mechanism exists for agents to:
   - Express purchase intent with product specifications
   - Browse and discover products in agent-optimized formats
   - Specify shipping preferences (speed, gift wrapping, delivery instructions)
   - Provide delivery address information

3. **Missing Confirmation Flow**: No protocol defines how agents:
   - Verify successful payment processing with cryptographic proof
   - Receive order confirmation and tracking information
   - Handle approval workflows for high-value transactions
   - Manage order status updates and delivery notifications

4. **Authentication & Authorization Gap**: Current protocols lack standardized approaches for:
   - Agent authentication and user identity management
   - OAuth-based authorization for third-party agents
   - Spending limits and approval workflows
   - Multi-agent support per user account

5. **E-Commerce Complexity**: Traditional online shopping involves multiple steps (product selection, cart management, checkout, payment, confirmation) that current agent protocols do not comprehensively address with a unified standard.

### 1.3 Scope and Objectives

This white paper introduces A2C (Agent-to-Commerce) as a practical implementation guide for AP2 in e-commerce contexts, with the following objectives:

**Primary Objectives:**
- **Operationalize AP2 for E-Commerce**: Provide concrete endpoint specifications that implement AP2's mandate model for shopping workflows
- **Bridge Protocol to Practice**: Show developers how Intent Mandates and Cart Mandates map to product discovery, cart operations, and checkout
- **Standardize E-Commerce Patterns**: Define consistent data structures for product catalogs, shipping, pricing, and order confirmation
- **Simplify Integration**: Reduce complexity for merchants adopting AP2 by providing reference implementations
- **Maintain AP2 Compliance**: Ensure all workflows preserve AP2's security guarantees (authorization, authenticity, accountability)

**Complementary Value to AP2:**
- AP2 defines **why and how** payments are secured (mandates, VCs, audit trails)
- A2C defines **what endpoints** merchants expose and **when mandates** are created during shopping
- Together they provide complete specification from product browse to order delivery

---

## 2. Protocol Architecture

### 2.1 Overview

**A2C as AP2 Implementation:**

The A2C Protocol implements AP2's mandate model through four endpoints that map to the complete e-commerce lifecycle:

| A2C Endpoint | AP2 Component | Purpose |
|---|---|---|
| `/agent-browse` (optional) | Pre-mandate discovery | Product exploration before Intent Mandate creation |
| `/agent-buy` | Intent Mandate trigger | Returns HTTP 402 requiring Intent Mandate authorization |
| `/agent-pay` | Cart Mandate creation | Facilitator validates Intent Mandate and creates Cart Mandate |
| `/agent-confirm` | Post-payment audit | Order finalization with verifiable credential trail |

**Optional Endpoint:**
0. `/agent-browse` - Discover and search products (pre-AP2 mandate stage)

**Core Endpoints (Required):**
1. `/agent-buy` - Initiate purchase (returns HTTP 402 requiring AP2 Intent Mandate)
2. `/agent-pay` - Execute payment through facilitator (creates AP2 Cart Mandate)
3. `/agent-confirm` - Confirm order with merchant (completes AP2 audit trail)

**Key Design Principles - AP2 Integration:**
- **HTTP 402 Standard**: Merchants signal AP2 Intent Mandate requirement via HTTP 402 Payment Required
- **OAuth 2.0 with AP2**: Bearer tokens contain user's Intent Mandate reference and authorization scope
- **Intent Mandates**: User's cryptographically-signed authorization for agent purchases (created before shopping)
- **Cart Mandates**: Tamper-proof transaction records created by facilitator with exact items and prices
- **Spending Limits**: Defined in Intent Mandate (per-transaction, daily, monthly) with approval workflows
- **Verifiable Credentials**: Non-repudiable audit trail for authorization, authenticity, and accountability
- **Payment Flexibility**: AP2 supports crypto (via A2A x402), cards, bank transfers, BNPL
- **Merchant Simplicity**: Merchants remain stateless and AP2-compliant without managing payment facilitators


```
┌─────────────┐         ┌─────────────┐         ┌──────────────────┐
│             │         │             │         │                  │
│  AI Agent   │────────▶│  Merchant   │◀───────▶│    Payment       │
│             │         │   Server    │         │   Facilitator    │
│             │         │             │         │                  │
└─────────────┘         └─────────────┘         └──────────────────┘
      │                       │                          │
      │ 0. /agent-browse      │                          │
      │    (optional)         │                          │
      ├──────────────────────▶│                          │
      │                       │                          │
      │ 1. /agent-buy         │                          │
      ├──────────────────────▶│                          │
      │                       │                          │
      │ 2. Payment Details    │                          │
      │◀──────────────────────┤                          │
      │                       │                          │
      │ 3. /agent-pay         │                          │
      ├───────────────────────┴─────────────────────────▶│
      │                                                  │
      │ 4. Payment Proof                                 │
      │◀─────────────────────────────────────────────────┤
      │                                                  │
      │ 5. /agent-confirm     │                          │
      ├──────────────────────▶│                          │
      │                       │                          │
      │ 6. Tracking Info      │                          │
      │◀──────────────────────┤                          │
```

### 2.2 Endpoint Specifications

#### 2.2.0 Endpoint 0 (Optional): `/agent-browse`

**Purpose**: Enable agents to discover and search for products in a standardized, agent-optimized format.

**HTTP Method**: `GET`

**Hosted By**: Merchant Server

**Why Optional**: 
- Agents can discover products through existing methods (web APIs, search engines, direct URLs)
- Not all merchants may have product catalogs (service providers, digital goods)
- Reduces implementation barrier for merchants who want to support A2C payments without building discovery infrastructure
- Merchants with existing product APIs can adapt them to this standard over time

**Why Recommended**:
- Provides structured, agent-optimized responses (no HTML parsing needed)
- Enables sophisticated filtering, sorting, and search tailored for AI decision-making
- Reduces server load from web scraping
- Creates consistent product discovery experience across all A2C-compatible merchants
- Allows agents to efficiently compare products based on user preferences

**Query Parameters**:
```
query           (string, optional)  - Search term (e.g., "wireless headphones")
category        (string, optional)  - Product category filter
minPrice        (number, optional)  - Minimum price filter
maxPrice        (number, optional)  - Maximum price filter
brand           (string, optional)  - Brand name filter
inStock         (boolean, optional) - Only show available items
sortBy          (string, optional)  - Sort order (price_asc, price_desc, rating, newest)
page            (number, optional)  - Pagination page number (default: 1)
limit           (number, optional)  - Results per page (default: 20, max: 100)
specifications  (string, optional)  - JSON-encoded object for product-specific filters
```

**Response Payload**:
```json
{
  "products": [
    {
      "productId": "string",
      "name": "string",
      "description": "string",
      "price": "string",
      "currency": "string",
      "inStock": "boolean",
      "stockQuantity": "number",
      "rating": "number",
      "reviewCount": "number",
      "brand": "string",
      "category": "string",
      "specifications": {
        "key": "value"
      },
      "imageUrls": ["string"],
      "thumbnailUrl": "string",
      "variants": [
        {
          "variantId": "string",
          "name": "string",
          "price": "string",
          "attributes": {"color": "black", "size": "medium"}
        }
      ],
      "shipping": {
        "availableMethods": ["standard", "express"],
        "estimatedDays": "number",
        "cost": "string"
      },
      "purchaseEndpoint": "/agent-buy"
    }
  ],
  "pagination": {
    "currentPage": "number",
    "totalPages": "number",
    "totalResults": "number",
    "hasNextPage": "boolean"
  },
  "filters": {
    "availableCategories": ["string"],
    "availableBrands": ["string"],
    "priceRange": {
      "min": "string",
      "max": "string"
    }
  }
}
```

**Example Request**:
```bash
GET /agent-browse?query=laptop&minPrice=500&maxPrice=1500&category=electronics&sortBy=rating&inStock=true
```

**Description**: 

Agents call this endpoint to search and filter products based on user requirements. The response provides comprehensive product information in a structured format optimized for AI processing, including specifications, pricing, availability, and purchase links that connect directly to the `/agent-buy` endpoint.

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | string | Optional | Search term for product search (e.g., "wireless headphones", "laptop") |
| `category` | string | Optional | Filter products by category (e.g., "electronics", "books", "clothing") |
| `minPrice` | number | Optional | Minimum price filter in merchant's currency |
| `maxPrice` | number | Optional | Maximum price filter in merchant's currency |
| `brand` | string | Optional | Filter by specific brand name |
| `inStock` | boolean | Optional | If true, only return products currently in stock |
| `sortBy` | string | Optional | Sort order: `price_asc`, `price_desc`, `rating`, `newest`, `popularity` |
| `page` | number | Optional | Page number for pagination (default: 1) |
| `limit` | number | Optional | Number of results per page (default: 20, max: 100) |
| `specifications` | string | Optional | URL-encoded JSON string for product-specific filters (e.g., `%7B%22ram%22%3A%2216GB%22%7D` for `{"ram":"16GB"}`) |

**Response Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `products` | array | Array of product objects matching search criteria |
| `products[].productId` | string | Unique identifier for the product, used in `/agent-buy` |
| `products[].name` | string | Product name/title |
| `products[].description` | string | Detailed product description |
| `products[].price` | string | Product price in specified currency |
| `products[].currency` | string | Currency code (USD, EUR, etc.) |
| `products[].inStock` | boolean | Current availability status |
| `products[].stockQuantity` | number | Available quantity (optional, merchant discretion) |
| `products[].rating` | number | Average customer rating (0-5 scale) |
| `products[].reviewCount` | number | Total number of customer reviews |
| `products[].brand` | string | Brand or manufacturer name |
| `products[].category` | string | Product category path |
| `products[].specifications` | object | Product-specific attributes (dimensions, materials, technical specs) |
| `products[].imageUrls` | array | List of product image URLs |
| `products[].thumbnailUrl` | string | Primary thumbnail image URL |
| `products[].variants` | array | Product variations (colors, sizes, configurations) |
| `products[].variants[].variantId` | string | Unique identifier for variant |
| `products[].variants[].name` | string | Variant display name |
| `products[].variants[].price` | string | Variant-specific price if different |
| `products[].variants[].attributes` | object | Variant attributes (color, size, etc.) |
| `products[].shipping` | object | Shipping information for the product |
| `products[].shipping.availableMethods` | array | Available shipping methods (standard, express, overnight) |
| `products[].shipping.estimatedDays` | number | Estimated delivery time in days |
| `products[].shipping.cost` | string | Shipping cost for the product |
| `products[].purchaseEndpoint` | string | Endpoint path for purchasing (should be `/agent-buy`) |
| `pagination` | object | Pagination metadata |
| `pagination.currentPage` | number | Current page number |
| `pagination.totalPages` | number | Total number of pages available |
| `pagination.totalResults` | number | Total number of products matching search |
| `pagination.hasNextPage` | boolean | Whether more pages are available |
| `filters` | object | Available filter options for refinement |
| `filters.availableCategories` | array | List of categories present in results |
| `filters.availableBrands` | array | List of brands present in results |
| `filters.priceRange` | object | Min and max prices in current result set |
| `filters.priceRange.min` | string | Lowest price in results |
| `filters.priceRange.max` | string | Highest price in results |

---

#### 2.2.1 Endpoint 1: `/agent-buy` (AP2 Intent Mandate Required)

**Purpose**: Initiate a purchase request from an autonomous agent to a merchant. Merchant responds with HTTP 402 Payment Required, signaling that an **AP2 Intent Mandate** is required to authorize the transaction.

**AP2 Integration Point**: 
- This endpoint triggers the AP2 authorization workflow
- The HTTP 402 response contains all information needed for Intent Mandate validation
- Agent must present Intent Mandate that covers this merchant and purchase amount
- Cart Mandate will be created later at `/agent-pay` stage

**HTTP Method**: `POST`

**Hosted By**: Merchant Server

**Authentication**: OAuth 2.0 Bearer token (contains user context and Intent Mandate reference)

**Request Payload**:
```json
{
  "productId": "string",
  "quantity": "integer",
  "shippingDetails": {
    "recipientName": "string",
    "addressLine1": "string",
    "addressLine2": "string (optional)",
    "city": "string",
    "state": "string",
    "postalCode": "string",
    "country": "string",
    "phoneNumber": "string (optional)"
  },
  "agentId": "string",
  "idempotencyKey": "string"
}
```

**Response Status**: `HTTP 402 Payment Required`

**Response Payload (HTTP 402)**:
```json
{
  "description": "string",
  "resource": "string",
  "price": "string",
  "recipient": "string",
  "network": "string",
  "orderContext": {
    "orderId": "string",
    "paymentId": "string",
    "orderSummary": {
      "subtotal": "string",
      "shipping": "string",
      "tax": "string",
      "total": "string"
    },
    "expiresAt": "timestamp"
  }
}
```

**Description**: 

The agent calls this endpoint to initiate a purchase. The merchant **always** responds with HTTP 402 Payment Required, regardless of the amount or payment method. This makes the merchant payment-method agnostic—it simply requests payment without knowing or caring how the agent will fulfill it.

**Key Principles:**
- **Merchant is stateless**: No knowledge of payment facilitators, BNPL providers, or user accounts
- **HTTP 402 standard**: Universal payment request format
- **Agent decides payment method**: Agent chooses how to pay based on user's available options (BNPL, crypto, cards)
- **No facilitator coupling**: Merchant doesn't specify which payment service to use

The OAuth Bearer token in the request header contains the user's identity and allows the merchant to validate the request, but the merchant does not extract payment information from it.

**Request Headers:**

| Header | Type | Required | Description |
|--------|------|----------|-------------|
| `Authorization` | string | Yes | OAuth 2.0 Bearer token (format: `Bearer <token>`). Token contains user context from payment facilitator |
| `Content-Type` | string | Yes | Must be `application/json` |

**Request Fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `productId` | string | Yes | Unique identifier for the product being purchased (from `/agent-browse` response) |
| `quantity` | integer | Yes | Number of units to purchase |
| `shippingDetails` | object | Yes | Delivery address information (from user's registered profile) |
| `shippingDetails.recipientName` | string | Yes | Full name of recipient |
| `shippingDetails.addressLine1` | string | Yes | Primary street address |
| `shippingDetails.addressLine2` | string | Optional | Apartment, suite, or additional address details |
| `shippingDetails.city` | string | Yes | City name |
| `shippingDetails.state` | string | Yes | State, province, or region |
| `shippingDetails.postalCode` | string | Yes | Postal or ZIP code |
| `shippingDetails.country` | string | Yes | Country code (ISO 3166-1 alpha-2) |
| `shippingDetails.phoneNumber` | string | Optional | Contact phone number for delivery |
| `agentId` | string | Yes | Self-generated unique identifier from the AI agent (captured by facilitator during authorization) |
| `idempotencyKey` | string | Yes | Unique key to prevent duplicate order creation |

**Response Fields (HTTP 402):**

| Field | Type | Description |
|-------|------|-------------|
| `description` | string | Human-readable description of what is being purchased |
| `resource` | string | The endpoint being requested (e.g., "POST /agent-buy") |
| `price` | string | Total amount to pay (formatted as currency string, e.g., "$271.86") |
| `recipient` | string | Merchant's blockchain wallet address for payment settlement |
| `network` | string | Blockchain network for payment (e.g., `ethereum`, `polygon`, `base`) |
| `orderContext` | object | Additional order information for payment processing |
| `orderContext.orderId` | string | Pending order identifier (completed upon payment confirmation) |
| `orderContext.paymentId` | string | Unique payment request identifier |
| `orderContext.orderSummary` | object | Detailed cost breakdown |
| `orderContext.orderSummary.subtotal` | string | Product cost before additional charges |
| `orderContext.orderSummary.shipping` | string | Shipping cost |
| `orderContext.orderSummary.tax` | string | Tax amount |
| `orderContext.orderSummary.total` | string | Total amount to be paid |
| `orderContext.expiresAt` | timestamp | Payment expiration time (ISO 8601 format) |

**HTTP 402 Payment Flow:**
1. Agent sends purchase request with OAuth token
2. Merchant validates product availability and calculates total
3. Merchant responds with HTTP 402 (never 200 OK until paid)
4. Agent receives payment requirements
5. Agent checks user's available payment methods via facilitator
6. Agent chooses optimal payment method (BNPL, direct crypto, etc.)
7. Agent processes payment through chosen facilitator (`/agent-pay`)
8. Agent confirms payment with merchant (`/agent-confirm`)

---

#### 2.2.2 Endpoint 2: `/agent-pay` (AP2 Cart Mandate Creation)

**Purpose**: Execute payment through the facilitator. Facilitator validates user's **AP2 Intent Mandate**, creates a **Cart Mandate** with exact transaction details, and processes payment. Checks spending limits defined in Intent Mandate and may require user approval for amounts exceeding configured thresholds.

**AP2 Integration Point**:
- **Intent Mandate Validation**: Facilitator verifies the Intent Mandate authorizes this merchant and amount
- **Cart Mandate Creation**: Facilitator creates tamper-proof Cart Mandate containing:
  - Exact items purchased (productId, quantity, prices)
  - Merchant wallet address and network
  - Total amount and cost breakdown
  - Timestamp and expiration
  - Cryptographic signature
- **Verifiable Credential**: Transaction gets non-repudiable proof for audit trail
- **Payment Execution**: Uses payment method approved in Intent Mandate (crypto via A2A x402, cards, bank transfer, BNPL)

**HTTP Method**: `POST`

**Hosted By**: Payment Facilitator

**Authentication**: OAuth 2.0 Bearer token (contains user context and permissions)

**Request Payload**:
```json
{
  "paymentId": "string",
  "agentId": "string",
  "amount": "string",
  "recipient": "string",
  "network": "string",
  "orderContext": {
    "orderId": "string",
    "merchantId": "string",
    "orderSummary": {
      "subtotal": "string",
      "shipping": "string",
      "tax": "string",
      "total": "string"
    }
  },
  "expiresAt": "timestamp"
}
```

**Response Payload (Auto-Approved):**

**Status**: `HTTP 200 OK` (when amount is within spending limits)

```json
{
  "status": "paid",
  "paymentHash": "string",
  "signature": "string",
  "blockchainTransaction": {
    "transactionId": "number",
    "network": "string",
    "from": "string",
    "to": "string",
    "timestamp": "timestamp",
    "blockNumber": "number"
  },
  "creditUpdate": {
    "previousOutstandingDebt": "string",
    "newOutstandingDebt": "string",
    "availableCredit": "string"
  },
  "approvedAt": "timestamp",
  "facilitatorRecordId": "string"
}
```

**Response Payload (Requires Approval):**

**Status**: `HTTP 202 Accepted` (when amount exceeds spending limits)

```json
{
  "status": "pending_approval",
  "approvalId": "string",
  "reason": "string",
  "details": {
    "amount": "string",
    "limitType": "string",
    "limitValue": "string",
    "productName": "string",
    "merchant": "string"
  },
  "approvalUrl": "string",
  "notificationSent": "boolean",
  "expiresAt": "timestamp"
}
```

**Description**: 

The agent forwards payment request from the merchant's HTTP 402 response to the payment facilitator. The facilitator extracts user context from the OAuth token and processes the payment request through this workflow:

**Payment Processing Workflow:**

1. **Extract User Context**: Facilitator validates OAuth token and extracts `userId` and `borrowerAddress`
2. **Check Credit/Balance**: Verify user has sufficient credit or balance for the purchase
3. **Evaluate Spending Limits**: Compare amount against configured limits:
   - Per-transaction limit
   - Daily spending limit
   - Monthly spending limit
4. **Decision Path**:
   - **Path A (Auto-Approve)**: If `amount ≤ per_transaction_limit` → Execute payment immediately
   - **Path B (Require Approval)**: If `amount > per_transaction_limit` → Create approval request and notify user
5. **Execute Payment**: (Path A only) Facilitator's admin wallet calls smart contract to transfer funds to merchant
6. **Record Transaction**: Log all details for audit trail (user, agent, merchant, amount, timestamp)
7. **Return Response**: Provide payment proof (Path A) or approval request ID (Path B)

**Key Features:**
- **Spending Limits**: Configurable per-transaction, daily, and monthly limits
- **Approval Workflows**: Automatic for small amounts, user confirmation for large purchases
- **Payment Flexibility**: Supports BNPL credit, direct crypto, stablecoins, etc.
- **Audit Trail**: Complete transaction history for compliance and user transparency
- **Smart Contract Integration**: On-chain payment execution with cryptographic proof

**Request Headers:**

| Header | Type | Required | Description |
|--------|------|----------|-------------|
| `Authorization` | string | Yes | OAuth 2.0 Bearer token from facilitator authorization |
| `Content-Type` | string | Yes | Must be `application/json` |

**Request Fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `paymentId` | string | Yes | Unique payment identifier from `/agent-buy` HTTP 402 response |
| `agentId` | string | Yes | Self-generated unique identifier from the AI agent |
| `amount` | string | Yes | Payment amount from HTTP 402 `price` field |
| `recipient` | string | Yes | Merchant's wallet address from HTTP 402 `recipient` field |
| `network` | string | Yes | Blockchain network from HTTP 402 `network` field |
| `orderContext` | object | Yes | Order details from HTTP 402 `orderContext` |
| `orderContext.orderId` | string | Yes | Pending order identifier |
| `orderContext.merchantId` | string | Yes | Merchant identifier for facilitator records |
| `orderContext.orderSummary` | object | Yes | Cost breakdown for facilitator record-keeping |
| `orderContext.orderSummary.subtotal` | string | Yes | Product cost before additional charges |
| `orderContext.orderSummary.shipping` | string | Yes | Shipping cost |
| `orderContext.orderSummary.tax` | string | Yes | Tax amount |
| `orderContext.orderSummary.total` | string | Yes | Total amount (should match `amount`) |
| `expiresAt` | timestamp | Yes | Payment expiration time from HTTP 402 response |

**Response Fields (Auto-Approved - HTTP 200):**

| Field | Type | Description |
|-------|------|-------------|
| `status` | string | Payment status: `paid` |
| `paymentHash` | string | Blockchain transaction hash |
| `signature` | string | Cryptographic signature proving payment was executed by facilitator |
| `blockchainTransaction` | object | On-chain transaction details |
| `blockchainTransaction.transactionId` | number | Internal transaction ID |
| `blockchainTransaction.network` | string | Blockchain network used |
| `blockchainTransaction.from` | string | Payer's wallet address (user's borrower address) |
| `blockchainTransaction.to` | string | Recipient's wallet address (merchant) |
| `blockchainTransaction.timestamp` | timestamp | When transaction was confirmed on-chain |
| `blockchainTransaction.blockNumber` | number | Block number containing the transaction |
| `creditUpdate` | object | Updated credit information (for BNPL facilitators) |
| `creditUpdate.previousOutstandingDebt` | string | Outstanding debt before this transaction |
| `creditUpdate.newOutstandingDebt` | string | Outstanding debt after this transaction |
| `creditUpdate.availableCredit` | string | Remaining credit available to user |
| `approvedAt` | timestamp | When payment was approved and executed |
| `facilitatorRecordId` | string | Internal facilitator transaction ID for support |

**Response Fields (Pending Approval - HTTP 202):**

| Field | Type | Description |
|-------|------|-------------|
| `status` | string | Payment status: `pending_approval` |
| `approvalId` | string | Unique approval request identifier |
| `reason` | string | Why approval is required (e.g., "Transaction amount exceeds per-transaction limit") |
| `details` | object | Details about the approval requirement |
| `details.amount` | string | Transaction amount requiring approval |
| `details.limitType` | string | Which limit was exceeded (`per_transaction`, `daily`, `monthly`) |
| `details.limitValue` | string | The limit value that was exceeded |
| `details.productName` | string | Product being purchased (for user context) |
| `details.merchant` | string | Merchant name |
| `approvalUrl` | string | URL where user can approve/deny the request |
| `notificationSent` | boolean | Whether push notification was sent to user |
| `expiresAt` | timestamp | When the approval request expires |

**Approval Workflow (When HTTP 202 Returned):**

1. Agent receives HTTP 202 with `approvalId`
2. Facilitator sends push notification to user's device
3. User reviews purchase in facilitator's app/dashboard
4. User approves or denies the transaction
5. Agent polls approval status: `GET /v1/approval/{approvalId}`
6. If approved: Payment executes and agent receives payment proof
7. If denied: Agent notifies user and cancels order
8. If timeout: Approval request expires, agent cancels order

---

#### 2.2.3 Endpoint 3: `/agent-confirm`

**Purpose**: Confirm payment completion and finalize the order.

**HTTP Method**: `POST`

**Hosted By**: Merchant Server

**Request Payload**:
```json
{
  "signature": "string",
  "paymentId": "string",
  "agentId": "string",
  "transactionHash": "string"
}
```

**Response Payload**:
```json
{
  "orderId": "string",
  "trackingUrl": "string",
  "estimatedDelivery": "timestamp",
  "status": "string",
  "receiptUrl": "string",
  "supportContact": "string"
}
```

**Description**: 

The agent submits proof of payment to the merchant to finalize the order. The merchant verifies the cryptographic signature with the payment facilitator (or on-chain), confirms the transaction, and completes order fulfillment.

**Verification Process:**
1. Merchant receives `signature` and `paymentHash` from agent
2. Merchant verifies signature was issued by trusted facilitator (or checks on-chain transaction)
3. Merchant validates `paymentId` matches the pending order
4. Merchant marks order as paid and begins fulfillment
5. Merchant returns tracking information to agent

**Request Headers:**

| Header | Type | Required | Description |
|--------|------|----------|-------------|
| `Authorization` | string | Yes | OAuth 2.0 Bearer token (same as `/agent-buy`) |
| `Content-Type` | string | Yes | Must be `application/json` |

**Request Fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `signature` | string | Yes | Cryptographic signature from payment facilitator proving payment completion |
| `paymentId` | string | Yes | Payment identifier matching `/agent-buy` HTTP 402 response |
| `agentId` | string | Yes | Self-generated unique identifier from the AI agent |
| `paymentHash` | string | Yes | Blockchain transaction hash from `/agent-pay` response |

**Response Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `orderId` | string | Confirmed order identifier for tracking and support |
| `trackingUrl` | string | URL for shipment tracking |
| `estimatedDelivery` | timestamp | Estimated delivery date and time (ISO 8601 format) |
| `status` | string | Order status (`confirmed`, `processing`, `shipped`) |
| `receiptUrl` | string | URL to download/view order receipt |
| `supportContact` | string | Customer support contact information (email or URL) |

---

## 3. User Control Layer (AP2 Intent Mandate Foundation)

### 3.1 User Registration and Configuration

To balance automation with user control, A2C implements AP2's Intent Mandate model through a comprehensive user management layer with OAuth 2.0 authentication:

**AP2 Integration**: The user registration and spending configuration process creates the foundation for **AP2 Intent Mandates**. These mandates are cryptographically-signed contracts that:
- Authorize specific agents to make purchases on user's behalf
- Define spending limits and approval thresholds
- Specify authorized merchants or merchant categories
- Set expiration times and renewal policies
- Create non-repudiable audit trail of user authorization

#### 3.1.1 Initial Registration

Users register with the payment facilitator, providing:

- **Identity Verification**: KYC/AML compliance through facilitator's verification process
- **Cryptocurrency Wallet** (Two Options):
  - **Option A**: Connect existing wallet (MetaMask, Coinbase Wallet, WalletConnect, etc.)
  - **Option B**: Facilitator generates wallet address automatically (facilitator controls, user doesn't need private key)
- **Default Shipping Addresses** (multiple addresses supported: home, office, alternate)
  - Each address includes: recipient name, street address, city, state, postal code, country, phone number
  - Users can designate a primary default address
  - Addresses are stored securely and made available to authorized agents via OAuth token
- **Communication Preferences**: Email, SMS, push notifications for transactions and approvals
- **Account Creation**:
  - Off-chain: `userId` assigned by payment facilitator
  - On-chain: `borrowerAddress` registered (wallet address for credit/payment tracking)
  - Mapping: `userId ↔ borrowerAddress` stored in facilitator database

#### 3.1.2 Spending Limits Configuration (Intent Mandate Authorization Scope)

Users establish spending controls that are encoded into **AP2 Intent Mandates**:

- **Per-Transaction Limit**: Maximum single purchase amount (e.g., $500)
- **Daily Limit**: Maximum daily spending (e.g., $1,000)
- **Monthly Limit**: Maximum monthly spending (e.g., $5,000)
- **Category-Specific Limits** (optional): Different limits for product categories
  - Books: max $100
  - Electronics: max $500
  - Groceries: max $200

**Approval Thresholds:**
- Transactions **within limits**: Auto-approved and executed immediately
- Transactions **exceeding limits**: Require explicit user approval via push notification

#### 3.1.3 Agent Authorization (OAuth 2.0 Flow)

Users connect their AI agents using standardized OAuth 2.0 authentication:

**OAuth Authorization Flow:**

1. **User Initiates Connection**
   ```
   User → AI Agent Platform → "Connect Payment Facilitator" → OAuth Flow
   ```

2. **Agent Redirects to Facilitator**
   ```http
   GET https://auth.facilitator.com/authorize?
     client_id=agent_openai_gpt4&
     redirect_uri=https://chatgpt.com/oauth/callback&
     response_type=code&
     scope=read:credit,authorize:purchases&
     state=random_state_123
   ```

3. **User Approves in Facilitator Dashboard**
   - Reviews agent's requested permissions
   - Configures agent-specific spending limits (optional)
   - Grants or denies access

4. **Facilitator Returns Authorization Code**
   ```
   HTTP/1.1 302 Found
   Location: https://chatgpt.com/oauth/callback?
     code=AUTH_CODE_xyz789&
     state=random_state_123
   ```

5. **Agent Exchanges Code for Access Token**
   ```http
   POST https://auth.facilitator.com/token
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
     "access_token": "facilitator_agent_token_abc123",
     "token_type": "Bearer",
     "expires_in": 3600,
     "refresh_token": "facilitator_refresh_xyz789",
     "scope": "read:credit authorize:purchases",
     "user_context": {
       "user_id": "user_abc123",
       "borrower_address": "0xUser123...",
       "available_credit": 5000.00,
       "spending_limits": {
         "per_transaction": 500.00,
         "daily": 1000.00,
         "monthly": 5000.00
       }
     }
   }
   ```

6. **Agent Uses Token in All Requests**
   ```http
   POST https://merchant.com/agent-buy
   Authorization: Bearer facilitator_agent_token_abc123
   Content-Type: application/json
   ```

**Key Features (AP2 Intent Mandate Integration):**
- **Agent Self-Generated ID**: Agent provides its own `agentId` during OAuth registration
- **Facilitator Captures**: Links `agentId` to `userId` during authorization
- **Intent Mandate Creation**: OAuth authorization triggers creation of AP2 Intent Mandate containing:
  - User's cryptographic signature authorizing the agent
  - Spending limits (per-transaction, daily, monthly)
  - Authorized merchants/categories
  - Expiration time and renewal policy
  - Verifiable credential for non-repudiation
- **Scoped Permissions**: Agent receives only requested permissions (`read:credit`, `authorize:purchases`)
- **Token Contains Mandate Reference**: OAuth access token includes Intent Mandate ID for validation
- **Token Expiration**: Access tokens expire after defined period (typically 1 hour, Intent Mandate may last longer)
- **Refresh Tokens**: Long-lived tokens for obtaining new access tokens without new Intent Mandate
- **Multiple Agents**: Users can authorize multiple agents, each with unique `agentId` and Intent Mandate
- **Revocation**: Users can revoke Intent Mandates anytime from facilitator dashboard

**OAuth Token Payload:**

The OAuth access token contains embedded user context:

```json
{
  "user_id": "user_abc123",
  "borrower_address": "0xUser123...",
  "agent_id": "agent_openai_gpt4",
  "scopes": ["read:credit", "authorize:purchases"],
  "spending_limits": {
    "per_transaction": 500.00,
    "daily": 1000.00,
    "monthly": 5000.00,
    "daily_spent": 0.00,
    "monthly_spent": 0.00
  },
  "authorized_until": "2026-11-01T10:00:00Z"
}
```

During agent purchases:
1. Agent includes OAuth token in `Authorization` header
2. Merchant validates token exists (but doesn't decode it)
3. Agent forwards token to facilitator for payment
4. Facilitator extracts user context and processes payment according to limits

---

### 3.1.4 AP2 Mandate Workflow in A2C

**How Intent Mandates and Cart Mandates Work in Practice:**

```
┌─────────────────────────────────────────────────────────────────┐
│                    AP2 MANDATE LIFECYCLE IN A2C                  │
└─────────────────────────────────────────────────────────────────┘

1. USER REGISTRATION & INTENT MANDATE CREATION
   ┌───────────┐
   │   User    │ Authorizes agent via OAuth
   └─────┬─────┘
         │
         ▼
   ┌───────────────┐
   │  Facilitator  │ Creates AP2 Intent Mandate:
   └───────────────┘ - Cryptographically signed by user
                     - Contains spending limits
                     - Specifies authorized agent
                     - Sets expiration/renewal
                     - Issues OAuth token with mandate reference

2. PRODUCT DISCOVERY (Pre-Mandate Stage)
   ┌───────────┐
   │   Agent   │──GET /agent-browse──▶ Merchant
   └───────────┘                       (No mandate required yet)

3. PURCHASE INITIATION (Intent Mandate Required)
   ┌───────────┐
   │   Agent   │──POST /agent-buy────▶ Merchant
   └───────────┘  (OAuth token with Intent Mandate ref)
         │
         │◀───HTTP 402 Payment Required──
         │   {
         │     "price": "$271.86",
         │     "recipient": "0xMerchant...",
         │     "network": "polygon"
         │   }

4. CART MANDATE CREATION & PAYMENT
   ┌───────────┐
   │   Agent   │──POST /agent-pay────▶ Facilitator
   └───────────┘  (Intent Mandate + HTTP 402 details)
         │
   ┌───────────────┐
   │  Facilitator  │ Validates Intent Mandate:
   └───────────────┘ ✓ Agent is authorized
                     ✓ Amount within limits
                     ✓ Merchant authorized
                     ✓ Mandate not expired
                     
                     Creates Cart Mandate:
                     {
                       "items": [{productId, quantity, price}],
                       "merchant": "0xMerchant...",
                       "total": "271.86",
                       "network": "polygon",
                       "timestamp": "...",
                       "signature": "0x..." ← Tamper-proof
                     }
                     
                     Executes Payment:
                     - Via A2A x402 (crypto)
                     - Or cards/bank transfer
                     - Records Verifiable Credential

5. ORDER CONFIRMATION (Audit Trail Completion)
   ┌───────────┐
   │   Agent   │──POST /agent-confirm──▶ Merchant
   └───────────┘  (Payment proof + Cart Mandate signature)
         │
         │◀───Order Confirmed───
         │   {
         │     "orderId": "ORD-789",
         │     "trackingUrl": "...",
         │     "status": "confirmed"
         │   }

   Complete Audit Trail Now Exists:
   ✓ Intent Mandate: User authorized agent
   ✓ Cart Mandate: Exact transaction details
   ✓ Verifiable Credential: Non-repudiable proof
   ✓ Payment Hash: On-chain verification (if crypto)
   ✓ Order Confirmation: Merchant acknowledgment
```

**AP2 Security Guarantees Preserved:**
- **Authorization**: Intent Mandate proves user authorized agent
- **Authenticity**: Cart Mandate signature prevents tampering
- **Accountability**: Verifiable Credentials create audit trail
- **Non-Repudiation**: All parties cryptographically sign their actions

---

### 3.2 Approval Mechanisms (Intent Mandate Enforcement)

The protocol supports multiple approval tiers encoded in **AP2 Intent Mandates**:

- **Auto-Approved**: Transactions within user-defined limits in Intent Mandate proceed automatically
- **Notification-Required**: Transactions exceeding Intent Mandate limits trigger push notifications/email requiring user approval and new mandate within a specified timeframe
- **Always-Confirm**: Option for users who prefer Intent Mandates that require approval for all agent transactions
- **Mandate Renewal**: Users can create standing Intent Mandates with auto-renewal or one-time mandates

### 3.3 Transparency and Audit (AP2 Verifiable Credentials)

Users maintain full visibility through **AP2's verifiable credential system**:
- Real-time transaction logs with Cart Mandate signatures
- Detailed purchase history with Intent Mandate references
- Agent activity dashboard showing all mandates and spending
- Cryptographic proof of all authorizations (non-repudiable)
- Audit trail exportable for compliance or dispute resolution
- Spending analytics and reports

---

## 4. Security Considerations

### 4.1 Authentication and Authorization

- **Agent Authentication**: Each agent possesses unique cryptographic credentials issued during registration
- **Multi-Signature Support**: High-value transactions can require multiple signatures
- **Token Expiration**: Payment tokens and nonces expire to prevent replay attacks

### 4.2 Payment Security

- **Cryptographic Signatures**: All payment confirmations use digital signatures to prevent tampering
- **On-Chain Verification**: Payment facilitators verify transactions on blockchain before issuing proof
- **Escrow Options**: Support for escrow services in high-value or untrusted merchant scenarios

### 4.3 Privacy

- **Minimal Data Disclosure**: Agents share only necessary information with merchants
- **Encrypted Communications**: All API calls use TLS 1.3 or higher
- **User Data Protection**: Compliance with GDPR, CCPA, and other privacy regulations

### 4.4 Fraud Prevention

- **Rate Limiting**: Prevent abuse through API rate limits
- **Anomaly Detection**: Machine learning models detect unusual agent behavior
- **Merchant Verification**: Merchants undergo verification before joining the protocol
- **Dispute Resolution**: Clear mechanisms for handling fraudulent transactions

---

## 5. Technical Implementation

### 5.1 Technology Stack Recommendations

**For Merchants:**
- RESTful API framework (Express.js, FastAPI, Django REST)
- Database for inventory and order management
- Integration with existing e-commerce platforms

**For Payment Facilitators:**
- Blockchain node infrastructure (Ethereum, Polygon, BSC, etc.)
- Wallet management systems
- Cryptographic signature libraries
- High-availability infrastructure for transaction processing

**For AI Agents:**
- HTTP client libraries
- Cryptocurrency wallet integration
- State management for multi-step transactions
- Error handling and retry logic

### 5.2 Network Support

Initial implementation should support:
- **Ethereum**: Primary network for smart contracts and DeFi integration
- **Polygon**: Low-cost transactions for smaller purchases
- **Binance Smart Chain**: Alternative low-fee option
- **Lightning Network**: For Bitcoin micropayments
- **Stablecoins**: USDC, USDT, DAI for price stability

### 5.3 Error Handling

The protocol defines standard error codes:
- `INSUFFICIENT_INVENTORY`: Product unavailable
- `PAYMENT_EXPIRED`: Payment window exceeded
- `INVALID_SIGNATURE`: Payment proof verification failed
- `LIMIT_EXCEEDED`: Transaction exceeds user spending limit
- `NETWORK_ERROR`: Blockchain network issues
- `INVALID_ADDRESS`: Shipping or payment address validation failed

### 5.4 Backwards Compatibility

The protocol version is included in API headers:
```
A2C-Version: 1.0
```

This allows future protocol enhancements while maintaining compatibility with existing implementations.

---

## 6. Use Cases

### 6.1 Autonomous Household Agent

An AI agent managing household supplies:
1. Detects low inventory of household items through IoT sensors
2. Calls `/agent-browse?query=laundry+detergent&inStock=true&sortBy=price_asc` to find best options
3. Analyzes results based on user preferences (eco-friendly, specific brand)
4. Initiates purchase via `/agent-buy` with user's default shipping address
5. Processes payment via `/agent-pay` (auto-approved if under $50 limit)
6. Confirms order via `/agent-confirm` and logs tracking information
7. Notifies user of purchase and expected delivery

### 6.2 Business Procurement Agent

A corporate AI agent managing office supplies:
1. Analyzes usage patterns and predicts supply needs
2. Calls `/agent-browse` across multiple A2C-compatible merchants to compare prices
3. Filters by business requirements (bulk discounts, delivery schedules)
4. Initiates bulk purchase requests via `/agent-buy`
5. Routes high-value transactions for manager approval
6. Processes approved payments via `/agent-pay` and tracks deliveries
7. Generates procurement reports and expense summaries

### 6.3 Personal Shopping Assistant

An AI agent helping with personalized shopping:
1. User expresses desire for specific products via natural language ("Find me noise-cancelling headphones under $300")
2. Agent calls `/agent-browse` with sophisticated filters matching user preferences
3. Analyzes reviews, specifications, and compares options across merchants
4. Presents top recommendations with detailed comparisons
5. Upon user confirmation, initiates purchase via `/agent-buy`
6. Handles payment via `/agent-pay` and confirms order via `/agent-confirm`
7. Provides updates on shipping and delivery

---

## 7. Economic Model

### 7.1 Transaction Fees

The protocol supports flexible fee structures:

- **Merchant Fees**: 0.5-2% of transaction value (similar to traditional payment processors)
- **Payment Facilitator Fees**: Flat fee (e.g., $0.10) + network gas fees
- **Agent Service Fees**: Optional subscription or per-transaction fees for premium agent services

### 7.2 Incentive Alignment

- Merchants gain access to automated, 24/7 purchasing agents
- Payment facilitators earn fees from transaction volume
- Users save time and potentially money through agent-optimized purchases
- Agents operate within user-defined budgets, ensuring responsible spending

---

## 8. A2C Position in the Protocol Ecosystem

### 8.1 Relationship to AP2 and Other Protocols

**A2C is positioned as a practical e-commerce implementation guide built on top of AP2's security foundation:**

| Layer | Protocol | Role | What It Provides |
|-------|----------|------|------------------|
| **Application** | **A2C** | E-commerce workflow | Endpoint specs, data structures, shopping lifecycle |
| **Authorization** | **AP2 (Google)** | Security & mandates | Intent Mandates, Cart Mandates, Verifiable Credentials |
| **Payment Execution** | **A2A x402** | Crypto payments | Blockchain settlement, gas management |
| **Communication** | **A2A** | Agent messaging | Agent-to-agent communication protocol |
| **API Monetization** | **x402** | Micropropayments | Per-API-call billing |

**Why A2C Complements AP2:**

AP2 provides the **authorization and security model** (the "why" and "how" of payment security):
- ✅ Intent Mandates for user authorization
- ✅ Cart Mandates for transaction integrity
- ✅ Verifiable Credentials for audit trails
- ✅ Cryptographic signatures for non-repudiation

A2C provides the **e-commerce implementation layer** (the "what" and "when" of shopping workflows):
- ✅ Endpoint specifications (`/agent-browse`, `/agent-buy`, `/agent-pay`, `/agent-confirm`)
- ✅ Data structure definitions (product catalogs, shipping, order confirmation)
- ✅ HTTP 402 integration patterns
- ✅ When to create Intent Mandates (before purchase)
- ✅ When to create Cart Mandates (during payment)
- ✅ How to structure merchant APIs for agent consumption

### 8.2 Protocol Comparison Matrix

| Feature | x402 | A2A | AP2 (Google) | A2C (Implementation Guide) |
|---------|------|-----|------------|----------------|
| **Primary Use Case** | API Monetization | Agent Communication | Payment Authorization | E-Commerce Workflow |
| **Layer** | Application | Communication | Authorization/Security | Application (on AP2) |
| **Industry Backing** | Community | Community | 60+ partners (Google, PayPal, Mastercard, Coinbase) | Complementary to AP2 |
| **Authorization Model** | N/A | N/A | Intent Mandates + Verifiable Credentials | Uses AP2 mandates |
| **Payment Model** | Fixed per-call | N/A | Payment-agnostic (cards, crypto, bank) | Dynamic per-order (via AP2) |
| **Product Discovery** | No | No | No | Yes (`/agent-browse`) |
| **Shopping Context** | No | No | No | Yes (comprehensive) |
| **Shipping Integration** | No | No | No | Yes |
| **Order Tracking** | No | No | No | Yes |
| **Multi-item Carts** | No | No | Yes (Cart Mandates) | Yes (via quantity + Cart Mandates) |
| **User Spending Controls** | No | No | Yes (in Intent Mandates) | Yes (implements AP2 Intent Mandates) |
| **Payment Method** | Crypto-focused | N/A | Payment-agnostic | Payment-agnostic (uses AP2) |
| **Merchant Integration** | Custom | N/A | AP2-compliant APIs | HTTP 402 + AP2 mandates |
| **OAuth Authentication** | No | No | Yes | Yes (with mandate references) |
| **HTTP 402 Standard** | Yes | No | Optional | Yes (triggers Intent Mandate) |
| **Payment Facilitator Agnostic** | Yes | N/A | Yes (multi-provider) | Yes (multi-provider via AP2) |
| **Open Standard** | Yes | Yes | Yes (60+ partners) | Yes (implementation guide) |
| **Crypto Support** | Native | Via x402 | Via A2A x402 extension | Via AP2 + A2A x402 |
| **Production Ready** | Yes | Yes | Yes (2025 launch) | Proposed (AP2 implementation) |

### 8.3 A2C Value Proposition

**What A2C Adds to AP2:**

1. **E-Commerce Specificity**: While AP2 handles authorization for any agent payment, A2C provides opinionated patterns specifically for shopping workflows
2. **Developer Guidance**: Concrete endpoint specifications reduce integration complexity for merchants adopting AP2
3. **HTTP 402 Integration**: Shows how to combine AP2 mandates with HTTP 402 Payment Required standard
4. **Complete Lifecycle**: Documents the entire flow from product discovery to order confirmation
5. **Reference Implementation**: Provides working examples of AP2 Intent Mandate and Cart Mandate usage in e-commerce

**When to Use A2C:**
- ✅ Building e-commerce platforms that need agent shopping support
- ✅ Want clear endpoint specifications and data structures
- ✅ Need examples of AP2 mandate implementation
- ✅ Implementing product catalogs optimized for agent consumption
- ✅ Building merchant APIs that support autonomous purchasing

**When AP2 Alone Is Sufficient:**
- ✅ Non-commerce agent payments (subscriptions, service fees, donations)
- ✅ Simple one-click payment scenarios without product browsing
- ✅ B2B invoice payments
- ✅ Agent-to-agent value transfers

**A2C Unique Features:**
- **Payment Facilitator Agnostic**: Merchants don't integrate with specific payment providers; agents choose (PayPal, crypto, cards, BNPL)
- **HTTP 402 Standard**: Universal payment request format works with any agent or facilitator
- **E-Commerce Workflow**: Complete shopping lifecycle (browse, buy, pay, confirm) not just payments
- **Cryptocurrency Support**: Native support for on-chain payments and BNPL credit systems
- **Open Standard**: Community-driven protocol, not proprietary to one payment provider

**Complementary Approach:**

A2C and PayPal AP2 can coexist harmoniously:
- **A2C as Protocol Layer**: Defines merchant-agent interaction (HTTP 402 payment requests)
- **PayPal AP2 as Facilitator**: Can be one payment method agents use when calling `/agent-pay`
- **Agent Choice**: Agent sees HTTP 402 from merchant, chooses PayPal AP2 if user prefers PayPal

**Example Integration:**
```
1. Merchant returns HTTP 402 Payment Required (A2C standard)
2. Agent checks user's available payment methods
3. User has PayPal account configured
4. Agent uses PayPal AP2 to process payment
5. Agent returns payment proof to merchant (A2C standard)
```

This allows:
- Merchants remain payment-method agnostic
- Users can choose their preferred payment provider
- PayPal AP2 becomes one of many facilitator options
- A2C provides the universal merchant-agent interface

---

## 9. Roadmap and Future Enhancements

### 9.1 Phase 1: AP2 Integration & Reference Implementation (Q1 2026)
- **Finalize A2C Endpoint Specifications**: Complete data structure definitions for `/agent-browse`, `/agent-buy`, `/agent-pay`, `/agent-confirm`
- **AP2 Mandate Integration**: Document Intent Mandate and Cart Mandate creation patterns
- **Reference Implementation**: Build working e-commerce platform demonstrating AP2 + A2C integration
- **Developer Documentation**: Create comprehensive guides showing how to implement A2C endpoints with AP2 compliance
- **Pilot Merchants**: Partner with 3-5 merchants to test A2C implementation patterns

### 9.2 Phase 2: Enhanced Features & Platform Integrations (Q2-Q3 2026)
- **Multi-item Cart Support**: Extend Cart Mandate patterns for complex shopping carts
- **Subscription Management**: Define recurring purchase workflows with standing Intent Mandates
- **Return and Refund Workflows**: AP2-compliant refund processes with mandate reversal
- **Cross-border Support**: International shipping, customs, and multi-currency Intent Mandates
- **E-Commerce Platform Plugins**: Shopify, WooCommerce, BigCommerce plugins implementing A2C + AP2
- **Payment Provider SDKs**: Libraries for facilitators to implement A2C + AP2 easily

### 9.3 Phase 3: Ecosystem Growth & Advanced Features (Q4 2026+)
- **Agent Marketplace Integration**: Connect A2C merchants with AP2-authorized agents
- **Advanced Mandate Patterns**: Category-specific mandates, merchant allowlists, time-bounded authorizations
- **Dispute Resolution**: AP2 verifiable credential-based dispute systems
- **Supply Chain Integration**: Extend A2C to B2B procurement with AP2 enterprise mandates
- **Analytics Dashboard**: Merchant tools showing agent purchase patterns and AP2 mandate usage

### 9.4 Long-term Vision
- **AP2 Ecosystem Contribution**: Contribute A2C patterns back to AP2 working group
- **Cross-Protocol Interoperability**: Integrate with other AP2 implementation guides
- **Industry Standards**: Work with e-commerce standards bodies to incorporate A2C patterns
- **Global Adoption**: Position A2C as the reference implementation for AP2 e-commerce use cases

---

## 10. Standardization and Governance

### 10.1 Open Implementation Guide

A2C is positioned as an **open implementation guide** for AP2 in e-commerce contexts, freely available for any party:
- Published on GitHub with MIT or Apache 2.0 license
- Subject to community review and improvement proposals
- Versioned using semantic versioning (MAJOR.MINOR.PATCH)
- **AP2 Compliant**: All patterns maintain compliance with Google's AP2 specification

### 10.2 Governance Model

**Relationship to AP2 Governance:**
- A2C maintains independence as an implementation guide while respecting AP2's core mandate model
- Breaking changes in AP2 will be incorporated into A2C specifications
- A2C can propose e-commerce patterns to AP2 working group for broader adoption

**A2C Governance:**
- **Working Group**: Technical committee of merchants, facilitators, and agent developers
- **Community Input**: Public GitHub discussions and improvement proposals
- **AP2 Alignment Committee**: Ensures ongoing compliance with AP2 specifications
- **Regular Updates**: Quarterly reviews incorporating AP2 changes and community feedback

**Long-term Vision:**
- Potentially merge A2C patterns into official AP2 e-commerce extension
- Contribute reference implementations to AP2 ecosystem
- Collaborate with AP2's 60+ partners on e-commerce use cases

---

## 11. Call to Action

### 11.1 For Merchants

- Implement core endpoints: `/agent-buy` and `/agent-confirm`
- Consider implementing `/agent-browse` for enhanced product discovery
- Join pilot program for early testing
- Provide feedback on specification requirements

### 11.2 For Payment Facilitators

- Develop `/agent-pay` infrastructure
- Integrate with multiple blockchain networks
- Establish security and compliance frameworks

### 11.3 For AI Agent Developers

- Build A2C client libraries for popular agent frameworks
- Implement reference agent applications
- Contribute to protocol testing and refinement

### 11.4 For the Community

- Review and comment on the specification
- Propose enhancements and extensions
- Help establish best practices and security standards

---

## 12. Conclusion

The A2C Protocol addresses a critical gap in the autonomous agent ecosystem by providing a standardized framework for e-commerce transactions. By combining the payment verification capabilities of existing protocols with comprehensive shopping workflows, A2C enables AI agents to participate fully in the digital economy while maintaining user control, security, and transparency.

As autonomous agents become more sophisticated and prevalent, the need for such protocols will only grow. A2C provides the foundation for a new era of agent-driven commerce, where AI assistants can seamlessly handle purchasing tasks on behalf of users and businesses, creating efficiency and convenience without sacrificing security or oversight.

We invite developers, merchants, payment providers, and the broader AI community to join us in refining and implementing this protocol, building the infrastructure for the next generation of digital commerce.

---

## Appendix A: Example Transaction Flow

### Complete Transaction Example (With Product Discovery)

**Scenario**: Agent searches for and purchases a book for $25.99 with $5 shipping.

**Step 0: Agent Browses Products (Optional)**
```bash
GET https://merchant.example/api/v1/agent-browse?query=machine+learning+books&maxPrice=30&sortBy=rating
```

**Response**:
```json
{
  "products": [
    {
      "productId": "book-12345",
      "name": "Hands-On Machine Learning",
      "price": "25.99",
      "currency": "USD",
      "inStock": true,
      "rating": 4.7,
      "reviewCount": 2341,
      "category": "Books > Technology",
      "imageUrls": ["https://..."],
      "specifications": {
        "author": "Aurélien Géron",
        "pages": "856",
        "publisher": "O'Reilly",
        "format": "Paperback"
      },
      "shipping": {
        "cost": "5.00",
        "estimatedDays": 3
      }
    }
  ],
  "pagination": {
    "totalResults": 1,
    "currentPage": 1
  }
}
```

**Step 1: Agent Initiates Purchase**
```bash
POST https://merchant.example/api/v1/agent-buy
{
  "productId": "book-12345",
  "quantity": 1,
  "shippingDetails": {
    "recipientName": "John Doe",
    "addressLine1": "123 Main St",
    "city": "San Francisco",
    "state": "CA",
    "postalCode": "94102",
    "country": "USA"
  },
  "agentId": "agent-abc-789"
}
```

**Step 2: Merchant Responds**
```json
{
  "maxAmountRequired": "32.00",
  "assetType": "USDC",
  "assetAddress": "0x...",
  "paymentAddress": "0x...",
  "network": "polygon",
  "expiresAt": "2025-11-05T14:00:00Z",
  "nonce": "nonce-xyz-456",
  "paymentId": "pay-merchant-001",
  "orderSummary": {
    "subtotal": "25.99",
    "shipping": "5.00",
    "tax": "1.01",
    "total": "32.00"
  }
}
```

**Step 3: Agent Processes Payment**
```bash
POST https://paymentfacilitator.example/api/v1/agent-pay
{
  "paymentId": "pay-merchant-001",
  "agentId": "agent-abc-789",
  "amount": "32.00",
  "assetType": "USDC",
  "recipientAddress": "0x...",
  "network": "polygon",
  "nonce": "nonce-xyz-456"
}
```

**Step 4: Payment Facilitator Responds**
```json
{
  "signature": "0xsig123...",
  "paymentId": "pay-merchant-001",
  "agentId": "agent-abc-789",
  "status": "confirmed",
  "transactionHash": "0xtx456...",
  "timestamp": "2025-11-05T13:45:00Z"
}
```

**Step 5: Agent Confirms with Merchant**
```bash
POST https://merchant.example/api/v1/agent-confirm
{
  "signature": "0xsig123...",
  "paymentId": "pay-merchant-001",
  "agentId": "agent-abc-789",
  "transactionHash": "0xtx456..."
}
```

**Step 6: Merchant Finalizes Order**
```json
{
  "orderId": "order-789-xyz",
  "trackingUrl": "https://shipping.example/track/789xyz",
  "estimatedDelivery": "2025-11-08T12:00:00Z",
  "status": "confirmed",
  "receiptUrl": "https://merchant.example/receipt/order-789-xyz"
}
```

---

## Appendix B: Security Best Practices

### For Merchants
1. Validate all input parameters
2. Implement rate limiting (e.g., 100 requests/hour per agent)
3. Verify payment signatures with payment facilitator before shipping
4. Maintain audit logs for all agent transactions
5. Implement fraud detection for unusual patterns

### For Payment Facilitators
1. Use hardware security modules (HSM) for key management
2. Implement multi-signature wallets for large transaction pools
3. Monitor blockchain for double-spend attempts
4. Maintain hot/cold wallet separation
5. Regular security audits and penetration testing

### For AI Agents
1. Securely store authentication credentials (use encrypted key stores)
2. Implement exponential backoff for API retries
3. Validate all API responses before proceeding
4. Log all transactions for user review
5. Implement circuit breakers for repeated failures

---

## Appendix C: Glossary

- **A2C**: Agent-to-Commerce Protocol
- **A2A**: Agent-to-Agent Protocol (existing standard for agent communication)
- **Agent**: An autonomous AI entity capable of making decisions and executing transactions
- **Agent-Browse**: Optional endpoint for standardized product discovery and search
- **Core Endpoints**: Required A2C endpoints (agent-buy, agent-pay, agent-confirm)
- **Nonce**: A unique number used once to prevent replay attacks
- **Optional Endpoint**: Non-required endpoint that enhances functionality but is not mandatory for A2C compliance
- **Payment Facilitator**: Entity that processes and verifies cryptocurrency payments
- **Signature**: Cryptographic proof of payment completion
- **Spending Limit**: User-defined maximum amount an agent can spend without explicit approval
- **Transaction Hash**: Unique identifier for a blockchain transaction

---

## References

1. Agent-to-Agent (A2A) Protocol Specification
2. x402 Protocol Documentation
3. a2a-x402 Implementation Guide
4. Ethereum Payment Standard (EIP-1337)
5. OAuth 2.0 Authorization Framework (RFC 6749)
6. Payment Card Industry Data Security Standard (PCI DSS)
7. General Data Protection Regulation (GDPR)

---

## Contact Information

**Author**: Stephen M. Njugi  
**Email**: nmsteve45@gmail.com  
**Project Repository**: https://github.com/nmsteve/Agentic-eCommerces  
**Discussion Forum**: https://github.com/nmsteve/Agentic-eCommerces/issues

---

## License

This specification is released under the [MIT License / Apache 2.0 License - to be determined by community consensus].

Copyright (c) 2025 Stephen M. Njugi

---

**Document Version**: 1.0  
**Last Updated**: November 5, 2025  
**Status**: Proposal / Request for Comments


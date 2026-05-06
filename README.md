# Intellex

**The Decentralized AI Agent Marketplace**

Intellex is a blockchain-powered marketplace where AI creators sell their agents and users purchase access with verifiable on-chain ownership. Built on Base network with smart contract escrow, transparent transactions, and flexible payment models.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Workflows](#workflows)
  - [Authentication Flow](#authentication-flow)
  - [Agent Creation Flow (Seller)](#agent-creation-flow-seller)
  - [Purchase Flow (Buyer)](#purchase-flow-buyer)
  - [Agent Execution Flow](#agent-execution-flow)
- [API Key Authorization](#api-key-authorization)
  - [For Buyers](#for-buyers)
  - [For Agent Providers](#for-agent-providers)
  - [Verification Endpoint](#verification-endpoint)
- [Access Models](#access-models)
- [Tech Stack](#tech-stack)
- [Environment Variables](#environment-variables)
- [Getting Started](#getting-started)
- [API Endpoints](#api-endpoints)
- [API Documentation](#api-documentation)
- [License](#license)

---

## Overview

Intellex connects AI creators with users who need powerful, specialized AI agents. Every transaction is secured by smart contracts on Base network, ensuring:

- **True Ownership** - Verifiable on-chain access, no platform lock-in
- **Flexible Pricing** - Lifetime access or monthly subscriptions
- **Direct Payments** - Creators receive payments directly to their wallet
- **Transparent History** - All purchases and ratings recorded on blockchain

---

## Features

**For Buyers:**
- Browse and discover AI agents
- Purchase lifetime or subscription access
- Execute agents through secure API
- Rate and review agents
- API key for third-party agent integrations

**For Sellers:**
- List AI agents with custom pricing
- Set lifetime and/or subscription pricing
- Receive payments in ETH or supported tokens
- Manage API configurations
- Add social links (GitHub, Twitter, Website)

**Platform:**
- Wallet-based authentication (SIWE)
- IPFS metadata storage (Pinata)
- On-chain access verification
- API key authorization for third-party integrations

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         FRONTEND                                 │
│                    (Next.js + ethers.js)                        │
└──────────────────────────┬──────────────────────────────────────┘
                           │
         ┌─────────────────┼─────────────────┐
         │                 │                 │
         ▼                 ▼                 ▼
┌─────────────┐   ┌─────────────┐   ┌─────────────────┐
│   Backend   │   │    IPFS     │   │ Smart Contract  │
│   (Express) │   │  (Pinata)   │   │     (Base)      │
└──────┬──────┘   └─────────────┘   └────────┬────────┘
       │                                      │
       ▼                                      │
┌─────────────┐                               │
│    MySQL    │◄──────────────────────────────┘
│  Database   │         (Event Sync)
└─────────────┘
```

**Data Flow:**
- **On-Chain**: Agent creation, pricing, purchases, access rights
- **Off-Chain (Database)**: Cached agent data, API configs, user profiles, social links
- **IPFS**: Agent metadata (name, description, image)

---

## Workflows

### Authentication Flow

```
User                    Frontend                   Backend
  │                        │                          │
  │── Connect Wallet ─────►│                          │
  │                        │── GET /auth/nonce ──────►│
  │                        │◄── Return Nonce ─────────│
  │◄── Sign Message ───────│                          │
  │── Signature ──────────►│                          │
  │                        │── POST /auth/verify ────►│
  │                        │◄── JWT Token ────────────│
  │◄── Authenticated ──────│                          │
```

### Agent Creation Flow (Seller)

```
Step 1: Upload image to IPFS
        POST /api/storage/ipfs/upload-agent
        Returns: imageUri (ipfs://Qm...)

Step 2: Create draft metadata
        POST /api/agents/draft
        Returns: draftId

Step 3: Approve metadata (uploads to IPFS)
        POST /api/agents/draft/:id/approve
        Returns: metadataUri (ipfs://Qm...)

Step 4: Create agent on-chain (INACTIVE by default)
        Smart Contract: createAgent(name, description, metadataUri)
        Returns: agentId

Step 5: Set pricing on-chain
        Smart Contract: setAgentPaymentCurrency(
          agentId, 
          token, 
          lifetimePrice, 
          lifetimeAllowed, 
          monthlyPrice, 
          subscriptionAllowed
        )

Step 6: Sync agent to backend
        POST /api/agents/:agentId/sync

Step 7: Sync payment currency
        POST /api/agents/:agentId/sync/payment-currency

Step 8: Set API configuration
        PUT /api/agents/:agentId/api-configs

Step 9: ACTIVATE agent on-chain
        Smart Contract: updateAgent(agentId, name, description, metadataUri, active=true)

Step 10: Sync activation
         POST /api/agents/:agentId/sync
```

**Important:** Agents are created INACTIVE by default. They must be activated via `updateAgent` after completing all setup. This ensures sellers configure pricing and API endpoints before their agent goes live.

### Purchase Flow (Buyer)

```
Step 1: Get agent details and pricing
        GET /api/agents/:agentId

Step 2: Purchase on-chain
        Smart Contract: purchaseAccess(agentId, accessType, months)
        - accessType: 1 = lifetime, 2 = subscription
        - months: number of months (for subscription)

Step 3: Sync purchase to backend
        POST /api/purchases/sync

Step 4: Verify access
        GET /api/agents/:agentId/access
```

### Agent Execution Flow

```
Buyer                    Backend                  Seller's API
  │                         │                          │
  │── Execute Agent ───────►│                          │
  │   (with JWT)            │── Verify Access ────────►│
  │                         │   (on-chain check)       │
  │                         │                          │
  │                         │── Forward Request ──────►│
  │                         │◄── Response ─────────────│
  │◄── Response ────────────│                          │
```

---

## API Key Authorization

Intellex provides API key authentication for agent providers to verify buyers directly. This allows sellers to integrate Intellex authorization into their own APIs without requiring buyers to use the Intellex backend.

### How It Works

```
┌────────┐         ┌──────────────┐         ┌──────────────┐
│ Buyer  │         │ Seller's API │         │   Intellex   │
└───┬────┘         └──────┬───────┘         └──────┬───────┘
    │                     │                        │
    │ 1. Get API Key      │                        │
    │────────────────────────────────────────────►│
    │◄────────────────────────────────────────────│
    │   ix_sk_abc123...   │                        │
    │                     │                        │
    │ 2. Call Agent API   │                        │
    │   X-Intellex-Key    │                        │
    │────────────────────►│                        │
    │                     │ 3. Verify Key          │
    │                     │───────────────────────►│
    │                     │◄───────────────────────│
    │                     │   { valid, hasAccess } │
    │                     │                        │
    │◄────────────────────│                        │
    │   Response          │                        │
```

### API Key Format

```
ix_sk_<32 hex characters>
```

Example: `ix_sk_a1b2c3d4e5f6789012345678901234567890abcd`

### For Buyers

**Get Your API Key:**

```bash
curl -X GET https://api.intellex.com/api/auth/api-key \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

Response:
```json
{
  "success": true,
  "data": {
    "apiKey": "ix_sk_a1b2c3d4e5f6789012345678901234567890abcd",
    "createdAt": "2024-01-15T10:30:00.000Z",
    "isNew": true
  }
}
```

**Regenerate API Key:**

```bash
curl -X POST https://api.intellex.com/api/auth/api-key/regenerate \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

**Using Your API Key:**

When calling a third-party agent API, include your Intellex API key:

```javascript
const response = await fetch('https://seller-agent-api.com/chat', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'X-Intellex-Key': 'ix_sk_your_api_key_here'
  },
  body: JSON.stringify({ prompt: 'Hello!' })
});
```

### For Agent Providers

If you're building an AI agent and want to use Intellex for access control:

**Verify API Key with Intellex:**

```javascript
async function verifyIntellexAccess(apiKey, agentId) {
  const response = await fetch(
    `https://api.intellex.com/api/verify?agentId=${agentId}`,
    { headers: { 'X-API-Key': apiKey } }
  );
  
  const result = await response.json();
  
  if (!result.valid) {
    throw new Error('Invalid Intellex API key');
  }
  
  if (!result.agentAccess?.hasAccess) {
    throw new Error('User does not have access to this agent');
  }
  
  return result;
}
```

**Express Middleware Example:**

```javascript
const verifyAccess = (agentId) => async (req, res, next) => {
  const apiKey = req.headers['x-intellex-key'];
  
  if (!apiKey) {
    return res.status(401).json({ error: 'Missing X-Intellex-Key header' });
  }
  
  try {
    const verification = await verifyIntellexAccess(apiKey, agentId);
    req.intellexUser = verification;
    next();
  } catch (error) {
    return res.status(403).json({ error: error.message });
  }
};

// Usage
app.post('/chat', verifyAccess(YOUR_AGENT_ID), (req, res) => {
  // req.intellexUser contains:
  // - walletAddress
  // - agentAccess.accessType ('lifetime' or 'subscription')
  // - agentAccess.expiresAt (for subscriptions)
});
```

### Verification Endpoint

**GET /api/verify**

No JWT required - uses X-API-Key header.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| agentId | query | No | Agent ID to check access for |

**Request:**
```bash
curl -X GET "https://api.intellex.com/api/verify?agentId=5" \
  -H "X-API-Key: ix_sk_your_api_key_here"
```

**Response (with access):**
```json
{
  "success": true,
  "valid": true,
  "walletAddress": "0x742d35cc6634c0532925a3b844bc9e7595f8fe00",
  "userId": 1,
  "agentAccess": {
    "agentId": 5,
    "hasAccess": true,
    "accessType": "lifetime",
    "expiresAt": null
  }
}
```

**Response (subscription):**
```json
{
  "success": true,
  "valid": true,
  "walletAddress": "0x742d35cc6634c0532925a3b844bc9e7595f8fe00",
  "userId": 1,
  "agentAccess": {
    "agentId": 5,
    "hasAccess": true,
    "accessType": "subscription",
    "expiresAt": "2024-02-15T10:30:00.000Z"
  }
}
```

**Response (no access):**
```json
{
  "success": true,
  "valid": true,
  "walletAddress": "0x742d35cc6634c0532925a3b844bc9e7595f8fe00",
  "userId": 1,
  "agentAccess": {
    "agentId": 5,
    "hasAccess": false,
    "accessType": null,
    "expiresAt": null
  }
}
```

---

## Access Models

| Model | Description | On-Chain Function |
|-------|-------------|-------------------|
| **Lifetime** | One-time payment, permanent access | `purchaseAccess(agentId, 1, 0)` |
| **Subscription** | Monthly payments, auto-expires | `purchaseAccess(agentId, 2, months)` |

Sellers can enable one or both models per agent with independent pricing.

---

## Tech Stack

- **Backend**: Node.js, Express
- **Database**: MySQL
- **Blockchain**: Base (Ethereum L2)
- **Smart Contracts**: Solidity
- **IPFS**: Pinata
- **Authentication**: SIWE (Sign-In with Ethereum)
- **RPC**: QuickNode

---

## Environment Variables

```env
# Server
PORT=3001
NODE_ENV=development

# Database
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=intellex

# JWT
JWT_SECRET=your_jwt_secret
JWT_EXPIRES_IN=7d

# Blockchain
QUICKNODE_RPC_URL=https://your-quicknode-endpoint
CONTRACT_ADDRESS_SEPOLIA=0x...
CONTRACT_ADDRESS_MAINNET=0x...
NETWORK=sepolia

# IPFS (Pinata)
PINATA_JWT=your_pinata_jwt
PINATA_GATEWAY=gateway.pinata.cloud

# Admin
ADMIN_WALLETS=0x...,0x...
```

---

## Getting Started

```bash
# Clone repository
git clone https://github.com/mycrazycodelyfe/intellex-be.git
cd intellex-be

# Install dependencies
npm install

# Setup environment
cp .env.example .env
# Edit .env with your values

# Run database migrations
node src/db/migrate.js

# Start development server
npm run dev
```

---

## API Endpoints

### Authentication (`/api/auth`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/nonce` | Get nonce for SIWE |
| POST | `/message` | Get SIWE message to sign |
| POST | `/verify` | Verify signature and login |
| POST | `/logout` | Logout current session |
| GET | `/me` | Get current user |
| PATCH | `/profile` | Update profile |
| GET | `/api-key` | Get or generate API key |
| POST | `/api-key/regenerate` | Regenerate API key |

### Verification (`/api`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/verify` | Verify API key and agent access |
| GET | `/config` | Get blockchain config |
| POST | `/rpc` | RPC proxy endpoint |

### Agents (`/api/agents`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | List agents (filterable) |
| GET | `/categories` | Get all categories |
| GET | `/purchased` | Get user's purchased agents |
| GET | `/selling` | Get user's selling agents |
| GET | `/:agentId` | Get agent details |
| POST | `/:agentId/sync` | Sync from blockchain |
| PATCH | `/:agentId/metadata` | Update metadata (seller) |
| GET | `/:agentId/access` | Check purchase status |
| POST | `/:agentId/execute` | Execute agent (purchased) |
| GET | `/:agentId/api-configs` | Get API configs |
| PUT | `/:agentId/api-configs` | Update API config (seller) |
| DELETE | `/:agentId/api-configs/:name` | Delete API config (seller) |

### Storage (`/api/storage`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/ipfs/upload-agent` | Upload agent image to IPFS |

### Admin (`/api/admin`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/stats` | Platform statistics |
| GET | `/users` | List all users |
| PATCH | `/users/:id/ban` | Ban/unban user |

---

## API Documentation

Full API documentation available at:
- [API_DOCS.md](./API_DOCS.md) - Complete endpoint reference
- [FRONTEND_INTEGRATION.md](./FRONTEND_INTEGRATION.md) - Frontend integration guide
- [API_EXAMPLES.json](./API_EXAMPLES.json) - Request/response examples

---

## Security Considerations

1. **On-chain Verification**: Purchase status is always verified on-chain
2. **SIWE Authentication**: Secure wallet-based authentication
3. **Rate Limiting**: Configurable limits to prevent abuse
4. **JWT Sessions**: Secure session management
5. **Encrypted Secrets**: API keys are encrypted before storage
6. **API Key Authorization**: Secure third-party integrations

---

## License

MIT License

---

**Built for the decentralized AI future.**

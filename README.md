# Jatevo x402 Payment Platform

Turn any API into a pay-per-use service with x402 payments. Our platform handles payment verification, splits revenue (20% platform fee, 80% to clients), and forwards requests to your API endpoints.

## 🚀 Features

- **Zero Crypto Infrastructure Required**: We handle all x402 payment verification
- **Automatic Revenue Splitting**: 20% platform fee, 80% instant settlement to your wallet
- **Dual Network Support**: Accept payments on Base and Solana networks
- **Real-time Webhooks**: Get notified instantly when payments are received
- **Comprehensive Analytics**: Track usage, revenue, and settlement status
- **Simple Integration**: Just register your API and start earning

## 📊 How It Works

```
User → Makes payment to Jatevo → We verify payment → Split revenue → Forward to your API → Settle to your wallet
      ($0.10)                    (20% = $0.02)                     (80% = $0.08)
```

## 🔧 Quick Start

### 1. Install Dependencies

```bash
cd jatevo-x402-payment/backend
npm install
```

### 2. Set Up Environment

```bash
cp .env.example .env
# Edit .env with your configuration
```

### 3. Set Up Database

```bash
npm run db:push
```

### 4. Start the Server

```bash
npm run dev
```

## 📝 Client Registration

Register your API to start accepting x402 payments:

```javascript
// Register your API
const response = await fetch('http://localhost:3001/api/clients/register', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    name: "My Awesome API",
    email: "contact@myapi.com",
    walletAddress: "0x123...", // Your wallet for receiving settlements
    walletNetwork: "base", // or "solana"
    apiEndpoint: "https://api.myservice.com",
    serviceType: "data", // "llm", "data", "compute", or "content"
    pricing: "0.05", // Price in USD per request
    webhookUrl: "https://myservice.com/webhooks/payment", // Optional
    description: "Premium data analytics API"
  })
});

const { client } = await response.json();
console.log('Your API Key:', client.apiKey); // Save this! Only shown once
console.log('Your Wrapper Endpoint:', client.wrapperEndpoint);
// Output: /api/wrapper/{clientId}/*
```

## 💰 Payment Flow

### For End Users

Users pay to your wrapper endpoint using x402:

```javascript
import { withPaymentInterceptor } from 'x402-axios';
import axios from 'axios';
import { privateKeyToAccount } from 'viem/accounts';

const account = privateKeyToAccount('0xUSER_PRIVATE_KEY');
const client = withPaymentInterceptor(
  axios.create({ baseURL: 'http://localhost:3001' }),
  account
);

// User makes request to your wrapped API
const response = await client.post('/api/wrapper/YOUR_CLIENT_ID/analyze', {
  data: "Analyze this data"
});
```

### For Clients (You)

Your API receives the forwarded request with payment verified:

```javascript
// Your API endpoint receives:
// Headers:
//   x-jatevo-settlement-id: Settlement tracking ID
//   x-jatevo-payer-address: User who paid
//   x-jatevo-payment-network: Network used (base/solana)

app.post('/analyze', (req, res) => {
  const settlementId = req.headers['x-jatevo-settlement-id'];
  const payerAddress = req.headers['x-jatevo-payer-address'];
  
  // Process the request - payment already verified!
  const result = analyzeData(req.body.data);
  
  res.json({ result });
  // You'll receive 80% of the payment in your wallet automatically
});
```

## 📊 Client Dashboard

### Get Your Statistics

```javascript
const stats = await fetch(`/api/clients/${clientId}/stats`, {
  headers: { 'X-API-Key': 'your-api-key' }
});

// Returns:
{
  totalTransactions: 150,
  totalVolume: 7.50,        // Total USD received
  totalEarnings: 6.00,      // Your 80% share
  totalPlatformFees: 1.50,  // Platform's 20% share
  pendingSettlements: 2,
  completedSettlements: 148
}
```

### Track Settlements

```javascript
const settlements = await fetch(`/api/clients/${clientId}/settlements`, {
  headers: { 'X-API-Key': 'your-api-key' }
});

// Returns detailed settlement history with transaction hashes
```

## 🔄 Webhook Events

Receive real-time notifications when payments are processed:

```javascript
// Your webhook endpoint receives:
{
  event: "settlement.completed",
  settlementId: "uuid",
  clientId: "your-client-id",
  amount: 0.04,           // Your 80% share
  platformFee: 0.01,      // Platform's 20% share
  totalAmount: 0.05,      // Total payment received
  transactionHash: "0x...", // Settlement transaction
  network: "base",
  timestamp: "2024-01-01T00:00:00Z"
}
```

## 🌐 Supported Service Types

- **LLM APIs**: Language models, chat APIs, text generation
- **Data APIs**: Analytics, datasets, real-time data feeds
- **Compute Services**: Processing, calculations, simulations
- **Content Delivery**: Premium content, media, downloads

## 💸 Pricing & Settlement

- **Platform Fee**: 20% of each transaction
- **Client Share**: 80% of each transaction
- **Settlement Speed**: Near-instant (within seconds)
- **Minimum Payout**: None - every payment is settled
- **Networks**: Base (USDC) and Solana (USDC)

## 🔒 Security

- API keys are generated securely and only shown once
- All payment verification happens server-side
- Settlements are cryptographically secure
- Webhook signatures ensure authenticity

## 📚 API Reference

### Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/clients/register` | Register new client API |
| GET | `/api/clients` | List all active clients |
| GET | `/api/clients/:id` | Get client details |
| PATCH | `/api/clients/:id` | Update client settings |
| GET | `/api/clients/:id/stats` | Get usage statistics |
| GET | `/api/clients/:id/settlements` | List settlements |
| ALL | `/api/wrapper/:clientId/*` | Wrapper endpoint (for end users) |

### Response Codes

- `200` - Success
- `402` - Payment Required
- `403` - Unauthorized
- `404` - Not Found
- `500` - Server Error
- `502` - Bad Gateway (client API error)
- `504` - Gateway Timeout (client API timeout)

## 🛠️ Development

### Database Schema

```sql
-- Clients table: Registered API services
clients (
  id, name, email, walletAddress, apiEndpoint, 
  pricing, platformFeePercent, apiKey, ...
)

-- Settlements table: Payment tracking
settlements (
  id, clientId, transactionHash, totalAmount,
  platformFee, clientAmount, settlementStatus, ...
)

-- API Usage: Analytics
api_usage (
  id, clientId, endpoint, responseTime, ...
)
```

### Running Tests

```bash
npm test
```

### Database Management

```bash
npm run db:studio  # Open Drizzle Studio
npm run db:push    # Push schema changes
```

## 🤝 Support

- Documentation: [https://docs.jatevo.ai/x402-payment](https://docs.jatevo.ai/x402-payment)
- Email: support@jatevo.ai
- GitHub: [https://github.com/jatevo/x402-payment](https://github.com/jatevo/x402-payment)

## 📄 License

MIT License - See LICENSE file for details

---

Built with ❤️ by Jatevo - Empowering API monetization through x402 payments
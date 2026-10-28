
## Authentication

All requests require:

1. **mTLS** — client certificate signed by trusted CA
2. **HMAC-SHA256 signature** in `X-Hub-Signature` header

## POST /api/v1/bank-webhook

Receives a signed bank transaction notification.

### Headers

| Header | Required | Description |
|---|---|---|
| `Content-Type` | ✅ | `application/json` |
| `X-Hub-Signature` | ✅ | HMAC-SHA256 of raw body, hex-encoded |
| TLS client cert | ✅ | Signed by trusted CA |

### Body

```json
{
  "event_id": "EVT-DOCKER-MTLS-001",
  "account_number": "999888777",
  "amount": 2500000.00,
  "currency": "USD",
  "sender_name": "DOCKER ENTERPRISE BANK",
  "reference": "INV-DOCKER-SECURE",
  "status": "COMPLETED"
}
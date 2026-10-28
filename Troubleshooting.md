# Troubleshooting

Common issues and fixes for KongPay Bank Webhook Listener.

## Database

### `lookup postgres: no such host`

**Cause**: Backend container cannot resolve `postgres` container name via Docker DNS.

**Fix**:
```bash
docker compose ps
# postgres must be "Up (healthy)"
docker compose restart kongpay-backend
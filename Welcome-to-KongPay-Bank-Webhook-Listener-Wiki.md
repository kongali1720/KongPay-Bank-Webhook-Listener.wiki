# Welcome to KongPay Bank Webhook Listener Wiki

**Secure mTLS + HMAC webhook ingestion service for bank transaction notifications.**

## 📖 What is this?

A production-grade Go service that receives bank transaction webhooks, verifies them with mTLS + HMAC-SHA256, stores them idempotently in PostgreSQL, and exposes Prometheus metrics.

## 🗺 Navigation

- [[Getting Started]] — clone, run, first test
- [[Architecture]] — how the pieces fit together
- [[API Reference]] — endpoints and payloads
- [[Security]] — mTLS, HMAC, cert management
- [[Observability]] — Prometheus + Grafana
- [[Troubleshooting]] — common errors and fixes
- [[Testing]] — run the test suite
- [[Deployment]] — production checklist
- [[FAQ]] — frequently asked questions

## 🔗 Links

- [Repository](https://github.com/kongali1720/KongPay-Bank-Webhook-Listener)
- [README](https://github.com/kongali1720/KongPay-Bank-Webhook-Listener/blob/main/README.md)

## 📊 Status

| Component | Status |
|---|---|
| mTLS + HMAC | ✅ Working |
| Idempotent insert | ✅ Working |
| Prometheus metrics | ✅ Working |
| Grafana dashboard | ✅ Working |
| Test suite | ✅ 7/7 passing |
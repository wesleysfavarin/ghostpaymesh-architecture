# Public architecture

GhostPayMesh separates client applications, secure SDK packages, native cryptography, offline transfer transports, backend ledger services, and payment-provider adapters.

The client can create local operations and queue them for synchronization. The backend remains authoritative for ledger and settlement state. Idempotency keys, outbox processing, reconciliation, and explicit balance buckets reduce ambiguity during retries and partial failure.

Security boundaries keep PII separate from cryptographic material. Desktop cryptography is designed to fail closed when the expected native library is unavailable. Provider and regulatory execution remain outside the offline protocol and are never implied by local state alone.

# Changelog

Notable user-facing changes are recorded here.

## Unreleased

- Define complete, versioned remote configuration snapshots and provider contracts for fetch,
  ordered watch updates, and asynchronous resource cleanup.
- Bound and validate JSON payloads before applying typed settings through Core's atomic section
  reload contract. Transport, credentials, durable cursors, retries, and access control remain
  provider or application responsibilities.

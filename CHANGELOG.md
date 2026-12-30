# Changelog

Notable user-facing changes are recorded here.

## Unreleased

### Documentation

- Remove source-file and dependency inventories from the public architecture and development guides.
- Document dependency prerequisites for Core and configuration contracts without checkout-specific paths or registry availability claims.
- Reject reentrant section updates initiated from a Core configuration observer.
- Define complete, versioned remote configuration snapshots and provider contracts for fetch,
  ordered watch updates, and asynchronous resource cleanup.
- Bound and validate JSON payloads before applying typed settings through Core's atomic section
  reload contract. Transport, credentials, durable cursors, retries, and access control remain
  provider or application responsibilities.

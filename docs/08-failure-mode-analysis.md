
# Failure Mode Analysis

| Failure Scenario | Impact | Mitigation |
|------------------|--------|------------|
| Duplicate Payment | Ledger mismatch | Idempotency keys |
| Region Outage | Downtime | Cross-region failover |
| IAM Misconfiguration | Data exposure | IAM boundary enforcement |
| Ledger Corruption | Audit failure | Append-only model + WAL backups |

# Benchmark report

Two silent concurrency defects in the pull request, measured on the primary database with the stress harness (5 requests in flight).

| Check | Before fix | After fix | Limit |
|---|---|---|---|
| Quota: accepted vs stored (limit 10) | 19 vs 10 | 10 vs 10 | accepted = stored <= 10 |
| Transfers failed | 14 of 20 | 0 of 10,000 | 0 |
| Total balance | 20000 | 20000 | unchanged (20000) |
| p99 latency, transfer | 7601.0 ms | 22.0 ms | under 50 ms |
| p99 lock hold | 3938.9 ms | 4.4 ms | under 10 ms |

## Root cause and fix

- Lost update: read, check, then write in Python. Fixed with one atomic UPDATE that has the limit in its WHERE clause.
- Deadlock: accounts locked in argument order. Fixed by locking both accounts in sorted id order.

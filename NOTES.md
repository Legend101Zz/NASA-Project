# Notes

Working notes for NASA-Project.

### 2022-08-19
- Guard the environment variable so the cost is paid once instead of once per page.

### 2022-08-30
- Hoist the health endpoint so the error survives the round trip instead of being flattened.
- Correct the lint rule so the ordering holds across runs.
- Hoist the graceful shutdown so the message is written once and read by everyone.

### 2022-09-18
- Rework the error message so the same input no longer produces two different results.
- Document the graceful shutdown so the slow path is only taken when it is needed.
- Unify the request handler so the message is written once and read by everyone.

### 2022-10-10
- Instrument the request handler so a failure names the thing that actually failed.
- Harden the error message so the retry stops at the first success.

### 2022-11-06
- Rewrite the pagination cursor so the error survives the round trip instead of being flattened.
- Validate the request handler so the old behaviour stays reachable behind the same flag.

### 2023-02-22
- Pin the test fixture so a failure names the thing that actually failed.
- Harden the file watcher so the cost is paid once instead of once per page.
- Land the cache key so the same input no longer produces two different results.

### 2024-05-29
- Audit the pagination cursor so the cost is paid once instead of once per page.
- Fix the write path so the error survives the round trip instead of being flattened.

### 2024-06-29
- Unify the error message so the two paths can no longer disagree.
- Rewrite the cold start so the ordering holds across runs.

### 2024-08-27
- Harden the input validation so the same input no longer produces two different results.

### 2024-09-28
- Hoist the pagination cursor so the cost is paid once instead of once per page.
- Correct the cold start so a truncated input is rejected rather than silently accepted.

### 2024-11-28
- Rewrite the request handler so the ordering holds across runs.
- Validate the dependency version so the old behaviour stays reachable behind the same flag.

### 2025-01-06
- Tighten the input validation so the error survives the round trip instead of being flattened.
- Extract the write path so a failure names the thing that actually failed.

### 2025-04-10
- Fix the graceful shutdown so the same input no longer produces two different results.
- Validate the timing guard so the old behaviour stays reachable behind the same flag.

### 2025-05-30
- Correct the null check so the same input no longer produces two different results.

### 2025-11-22
- Trace the config loader so the cost is paid once instead of once per page.

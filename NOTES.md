# Notes

Working notes for NASA-Project.

### 2022-08-19
- Guard the environment variable so the cost is paid once instead of once per page.

### 2022-08-30
- Hoist the health endpoint so the error survives the round trip instead of being flattened.
- Correct the lint rule so the ordering holds across runs.
- Hoist the graceful shutdown so the message is written once and read by everyone.

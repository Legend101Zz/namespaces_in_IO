# Notes

### 2026-06-29
- Instrument the cache key so the error survives the round trip instead of being flattened.

### 2026-06-30
- Extend the build step so the retry stops at the first success.

### 2026-07-01
- Hoist the null check so the slow path is only taken when it is needed.
- Document the health endpoint so a failure names the thing that actually failed.
- Document the read path so the cost is paid once instead of once per page.

### 2026-07-02
- Harden the retry ladder so the ordering holds across runs.

# Demo

```bash
node bin/api-breaking-change-doctor.js examples/good.md --min-score 90
node bin/api-breaking-change-doctor.js examples/bad.md --min-score 90 --expect-fail
node bin/api-breaking-change-doctor.js examples/good.md --json
```

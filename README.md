# api-breaking-change-doctor

A tiny zero-dependency CLI that grades API documentation for breaking-change quality. It helps teams document what counts as breaking, what is non-breaking, versioning strategy, deprecation policy, notice periods, migration guides, changelogs, customer communication, examples, errors, SDK impact, and compatibility governance.

## Why people use it

Breaking-change docs should answer:

- What counts as a breaking change?
- What changes are backward compatible?
- How are versions introduced?
- How much deprecation notice do customers get?
- Where are migration guides and before/after examples?
- How are customers notified?
- What happens to SDKs and generated clients?

`api-breaking-change-doctor` turns those questions into a repeatable score.

## Run

```bash
npx api-breaking-change-doctor docs/breaking-changes.md
npx api-breaking-change-doctor README.md --min-score 90
npx api-breaking-change-doctor docs/breaking-changes.md --json
```

No dependencies. Node.js 18+.

## What it checks

- Breaking-change definition
- Breaking examples
- Non-breaking/additive changes
- Versioning strategy
- Deprecation and Sunset policy
- Notice period and deadline
- Migration guide
- Changelog/release notes
- Customer communication
- Concrete examples
- Errors for removed/deprecated versions
- SDK/client/codegen impact
- Compatibility governance

## CLI

```text
api-breaking-change-doctor <README.md|docs.md> [--min-score 80] [--json] [--expect-fail]
```

Exit codes: `0` pass, `1` fail threshold, `2` invalid usage.

## License

MIT

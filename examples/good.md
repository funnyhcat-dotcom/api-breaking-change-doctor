# Breaking change policy

A breaking change is any API change that is not backward compatible for existing clients. Breaking changes require a new version, migration guide, customer communication, and approval from API governance.

## Breaking and non-breaking examples

Breaking changes include removing an endpoint, renaming a field, making an optional field required, changing a field type, removing an enum value, changing status code semantics, narrowing validation, removing a webhook event, or changing pagination token behavior.

Non-breaking changes are additive: adding an optional field, adding a new endpoint, adding a new optional enum value when clients are told to handle unknown values, or adding response metadata.

## Versioning, deprecation, and notice

The API uses URL versioning for major versions: `/v1` and `/v2`. Deprecated endpoints return `Deprecation` and `Sunset` headers. Customers receive at least 180 days advance notice before removal through email, dashboard notification, changelog, release notes, and webhook announcement.

```text
Deprecation: true
Sunset: Wed, 31 Dec 2026 23:59:59 GMT
Link: <https://docs.example.com/migrate/v2>; rel="deprecation"
```

## Migration guide

Every breaking change includes a migration guide with before/after examples.

Before:

```json
{
  "customer_name": "Ada Lovelace"
}
```

After:

```json
{
  "customer": {
    "display_name": "Ada Lovelace"
  }
}
```

```bash
curl 'https://api.example.com/v2/customers/cus_123'
```

## Errors and SDK impact

After sunset, removed endpoints return:

```json
{
  "error": {
    "code": "unsupported_version",
    "message": "v1 customers endpoint was removed; migrate to /v2/customers",
    "details": [
      { "migration_guide": "https://docs.example.com/migrate/v2" }
    ]
  }
}
```

SDKs and generated clients receive a major version bump. Type changes are documented in release notes and compile-time migration examples are provided.

## Compatibility governance

Schema diff, contract test results, SDK generation, and compatibility review are required before approval. Changing this compatibility policy is itself a breaking policy change requiring migration notes and deprecation.

# NOTES

Changes to the provider surface and the reasons for them, recorded per spec refresh. The README describes the pipeline and the current surface. Sources: the pinned specs (`provider-dev/downloaded/`, `provider-dev/config/spec_pin.json`), the mock-server integration suite (`tests/integration/`), and probes of the stackql engine (v1.2.1028) against the mock.

## Spec refresh 2026-12-16

The pin check reported drift on Domains v1 and v3 against the first pin (2026-09-16). Accepted with `make refresh-spec`:

| Spec | Pin 2026-09-16 | Pin 2026-12-16 | Change |
|---|---|---|---|
| `domains-v1` | `2fa1a61dc61f...`, 17 paths, 23 operations | `3d09fb52e773...`, 17 paths, 23 operations | 11 operation summaries reworded, one operation description; no structural change |
| `domains-v2` | `18761574474f...`, 23 paths, 30 operations | unchanged | - |
| `domains-v3` | `dc25af4f579d...`, 12 paths, 14 operations | `a251c228f425...`, 18 paths, 20 operations | 6 operations and 4 schemas added, 6 schemas and 10 operation descriptions changed |

Path counts are as the pin records them; the v3 `paths` object also carries an `x-visibility` key, so 17 v3 paths are built (11 before).

The change is additive: no operation, resource or method was removed or renamed. 67 -> 73 operations, 28 -> 31 resources.

New v3 operations (paths relative to the v3 server, rebased under `/v3/domains`):

| Operation | operationId | Provider |
|---|---|---|
| `POST /domain-names/{domain-name}/auto-renew` | `setAutoRenew` | `domains.domains_v3.set_auto_renew` (EXEC) |
| `POST /domain-names/{domain-name}/transfer-lock` | `setTransferLock` | `domains.domains_v3.set_transfer_lock` (EXEC) |
| `POST /renewal-quotes` | `quoteRenewal` | `domains.renewal_quotes_v3.create` (INSERT, write-only resource) |
| `POST /renewals` | `renewDomain` | `domains.renewals_v3.create` (INSERT, billable) |
| `GET /renewals/{renewalId}` | `getRenewal` | `domains.renewals_v3.get` |
| `GET /profile-schemas/{tld}` | `getProfileSchema` | `registration.profile_schemas_v3.get` |

v3 schemas (`x-ext` 46 -> 50):

- Added: `Renewal`, `RenewalConsent`, `RenewalQuote`, `ProfileSchema`.
- `Fee Type`, `Fee`, `Term Price`, `Registration`, `Registration Quote`: descriptions only (registration prices are now stated as excluding taxes and fees).
- `Domain`: `transferLock` is no longer `readOnly` (it is set through the new transfer-lock operation); `links` description.

Pipeline changes:

- `service_names.json`: the v3 path rules gain `renewal-quotes|renewals` (domains) and `profile-schemas` (registration).
- `map_operations.mjs`: one rule per new operation.
- `spec_helpers.mjs`, bare boolean bodies: the auto-renew and transfer-lock bodies are a bare JSON boolean. They are wrapped and unwrapped like the bare-array bodies (`ARRAY_BODY_RULES` takes a `type`); the wrapper properties are `autoRenew` and `transferLock`. Against the mock, `EXEC godaddy.domains.domains_v3.set_auto_renew @domain_name = 'alpha.example', @idempotency_key = 'k-1', @auto_renew = 'false'` sends the body `false`, and `set_transfer_lock` with `'true'` sends `true`. `@idempotency_key` is required, as on the other v3 writes.
- `spec_helpers.mjs`, `ProfileSchema`: declared as a bare `type: object` (the response is a per-TLD JSON Schema document). Normalize turns a structure-less object into an opaque string, which left the resource without columns (`DESCRIBE` empty, `SELECT` an error, the meta-route walk failed). The JSON Schema keywords the vendor examples carry are declared as properties: `$schema`, `title`, `description`, `type` (strings), `properties`, `$defs` (JSON objects).
- `spec_helpers.mjs` and `record_spec_pin.mjs`, examples with literal `$ref` keys: the two `ProfileSchema` examples contain the JSON Schema document's own `#/$defs/...` references. swagger-parser follows them and failed validation (`Missing $ref pointer "#/$defs/Contacts"`), and the docgen resolver failed with `Token "$defs" does not exist`. They are dropped from the validation copy at fetch time (the snapshot keeps them) and from the prepared spec at split time.
- `@stackql/provider-utils` 0.7.12 -> 0.8.0 (`package.json` range `^0.7.12` -> `^0.8.0`). Generated docs now carry a per-page description in the front matter.

Engine: CI installs the latest stackql (v1.2.1028), whose engine is omnisdk (it replaced any-sdk in v1.0). Observed against the mock:

- `SHOW INSERT` and `SHOW METHODS` name request body fields with the `data__` prefix (`data__ttl`); path and query parameters keep their plain names, and `INSERT` still takes the plain names. This is deliberate (stackql's own `SHOW INSERT` fixtures use it). The `records_v3` offline expectation was updated.
- The error for an unset `GODADDY_CUSTOMER_ID` with no `WHERE customer_id` now reads `server variable "customer_id" requires an input or its declared environment configuration`. The integration check accepts the new wording; the behaviour (no request sent, an error) is unchanged.
- Pagination: on v1.2.1028 the v1 `marker` token (`$[-1:].domain`) and the v3 `links[rel=next]` token (`$.links[?(@.rel=="next")].href`) evaluated to empty, so only the first page was read. Fixed in omnisdk (#86); the pagination configuration is unchanged.
- Request bodies by reference: on v1.2.1028 a `requestBody` given as `$ref: '#/components/requestBodies/...'` was treated as no body, so seven methods could not send theirs (`purchases.create`, `purchases.validate`, `registrations_v2.create`, `registrations_v2.validate`, `transfers_v2.transfer_in`, `transfers_v2.accept_transfer_in`, `transfers_v2.retry_transfer_in`). Fixed in omnisdk (#87); the vendor reference is kept as published. The `purchases` offline expectation uses the `data__` names.
- CI needs the first stackql release after v1.2.1028.

Test results. "Before" and "v1.2.1028" were run on 2026-12-16; "Current" is a build of stackql main at 796cd6f (omnisdk v0.1.16-beta20) plus stackql PR #1005, run on 2026-12-20. Before the refresh, CI stopped at the offline step; the later layers were run locally where shown.

| Layer | Before (2026-09-16 pin, provider-utils 0.7.12) | After, v1.2.1028 | Current |
|---|---|---|---|
| Pin check (`make fetch-spec`) | drift on v1 and v3 (a warning in CI) | pass | pass |
| Build and generation drift | - | pass, a rebuild is byte-identical | pass |
| `make test-offline` | 27 of 29 (`records_v3` `data__` names, `purchases` body) | 28 of 29 (`purchases` body) | 29 of 29 |
| `make test-integration` | 21 of 28 (six pagination checks, the `customer_id` wording) | 22 of 28 (six pagination checks) | 28 of 28 |
| `make test-meta` | not run | pass: 4 services, 31 resources, 73 methods, 28 selectable | pass |
| `make docs` | not run | pass | pass |

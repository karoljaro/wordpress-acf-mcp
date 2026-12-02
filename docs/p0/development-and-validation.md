# Development and testing strategy

Status: proposed strategy. P0 executed only the inspections and isolated check in [evidence](evidence-and-experiments.md); none of the application suites below has run.

## Reproducible development without production access

Use a disposable local WordPress environment, preferably Docker Compose or the documented Docker-backed `@wordpress/env` runner. Choose one supported path at P1; do not maintain two equivalent environments. Docker matches the project assumptions. Node is development-only if wp-env/Inspector/browser tests need it; it is not required on production for the preferred PHP architecture. Playground or other experimental wp-env runtimes can aid quick inspection, not replace real database/HTTP integration evidence. [T01](sources.md)

Pin WordPress 7.1.5, ACF Free 6.8.12 and Adapter 0.7.2 initially, then refresh for security updates. Use a vendor-verified ACF Free package, fixed theme version and supported database (MariaDB 10.11+ or MySQL 8.4+ with current maintenance verified). Record image/package digests and HTTP/rewrite configuration. Never use production credentials, mount production uploads or connect tests to the live database.

Seed deterministic fixtures using WordPress/ACF APIs or test-only JSON/PHP registrations:

- Classic page and post using ACF Free text, choice, image, Group and reference fields.
- Core-block content, nested blocks, a shared reusable reference, template/parent/taxonomy rules.
- Field groups loaded from DB/local JSON/PHP; source-ID rules; conditional and custom location/validation hooks.
- Unknown/sensitive/custom field; bidirectional relationships; metadata keys requiring exclusion.
- Existing/shared media, provider candidates, duplicate hashes and controlled valid/invalid image files.
- Restricted preparer, author, publisher and no-access users.
- Failure stages, response loss and competing workers/editors.

A minimal fixture theme should render discovered fields; it does not pretend to reproduce the production builder. Once known, add a sanitized representative theme/builder/source profile, with permissions for any licensed assets. No PRO fixture is required for baseline acceptance.

Use a separately approved HTTPS test endpoint and Business workspace to prove the cloud client path. A public staging hostname must still require auth. If a local tunnel is considered, assess its Platform/key/account prerequisites and operational cost explicitly [C04](sources.md). Do not expose the real site for an experiment.

## Tooling and dependency management

PhpStorm is the configured project IDE; always pass the verified project path. Composer handles reviewed pinned libraries/dev tools. Use PHPCS with WordPress Coding Standards, PHPStan with WordPress/ACF-compatible stubs and PHPCompatibilityWP for the approved runtime range. Treat stub drift and scanner gaps as limitations, especially for PHP 8.6. A growing ignore baseline is not a compatibility result. [T04–T06](sources.md)

Use the WordPress PHPUnit test framework and a maintained compatible PHPUnit/polyfill combination selected from actual constraints at P1. A newer runner can require a newer PHP version than the plugin; separate development tooling from deployment dependencies rather than silently raising the product floor. Adapter's own PHPUnit 9.6/polyfill configuration is upstream evidence, not a mandate for this project.

Inspector is the official protocol testing tool and has CLI/UI paths for automation. Pin its current compatible release and Node runtime at P1; do not run arbitrary unpinned npx packages in a production context. Browser automation may be added for editor/preview validation. No extra production framework or AI SDK is justified. [T02](sources.md)

## Test layers and required assertions

| Layer | What it proves | Required cases |
|---|---|---|
| Pure unit | Deterministic policy and normalization | Copy classifications, value patches, fingerprints, URL/host policy, limits, idempotency payload equality. |
| Real WP + ACF | Actual API/hook behavior | Contextual discovery, raw/format handling, field-key references, custom validation, omitted/unknown preservation, REST permission parity. |
| Content integration | Structure/source integrity | Source write-set empty; target draft/new ID; metadata exclusions; valid block/editor round-trip; no shared-reference changes. |
| Persistence/concurrency | Safe retries and coordination | Parallel identical/different idempotency calls; worker crash; lost response; stale lock; same-second human edits; restarted process. |
| Media integration | Safe source-to-attachment path | Redirect chain, DNS/IPv6 changes, byte/pixel limits, wrong MIME, decoder failure, derivative failure, dedup and cleanup ownership. |
| OAuth/authorization | Effective authority | No token, foreign issuer/audience, expiry, refresh/revocation/reuse, role demotion, wrong object/user/site, client/callback/CIMD rejection. |
| MCP wire | Real transport contract | Modern server/discover + metadata/headers; legacy initialize/session lifecycle; tools/list/call; schemas/results/errors; unsupported revision. |
| ChatGPT Business | Intended user workflow | Real OAuth linking, narrow tool discovery, draft write, usable preview, denied unapproved publication, refresh and admin tool update behavior. |
| Independent client | Client portability | One named current client via compatible HTTP/stdio; document differing auth/protocol features. |
| Visual/editor | Intended layout | Reference-versus-target desktop/mobile preview, block validation, theme/builder generated assets, content replacement review. |
| Security/operational | Deployable boundary | Controlled prompt injection, generic-executor bypass, upload/SSRF corpus, resource limits, audit redaction, backup/restore and rollback rehearsal. |

Do not mock the core permission, ACF save/validation or database concurrency boundaries as the only evidence. Provider network errors should be simulated deterministically; use a local controlled HTTP/DNS test network rather than scanning internal or external production resources.

## Proposed runtime/dependency matrix

After owner approval, make PHP 8.3, 8.4 and 8.5 with exact pinned WordPress/ACF/Adapter versions release-blocking. Test the approved minimum and reference runtime for every change; run the full supported set before release. Keep 8.6 exploratory until full upstream/stack validation; a failing exploratory lane blocks claiming 8.6 support, even if it does not block a release restricted to validated runtimes.

Run 8.1.34 and patched 8.2 only as isolated migration diagnostics if useful; never expose those environments. Refresh the minimum policy as PHP branches approach EOL. Test the selected production SAPI/extensions and database in addition to CLI. Test dependency minimums only when deliberately supported; otherwise narrow pins avoid an unnecessary Cartesian product. Latest WordPress trunk/RC may be scheduled as advisory compatibility work only after approval.

For dependency updates run affected suites plus the representative complete workflow. Do not claim compatibility because Composer resolves; record actual platform checks, lint/static results and runtime tests separately.

## Representative end-to-end acceptance

From a clean seeded database, an authorized user finds a source in ChatGPT, reads its applicable structure, creates a new draft, replaces allowed copy, reuses/imports an approved image, validates, previews and reviews it. The source and unrelated objects remain unchanged. A retry yields the same outcome. Publication requires an authorized native review or tested independent approval record.

Repeat without PRO, production access, an OpenAI inference key, a hosted model or an autonomous agent. Negative users fail at raw HTTP even if the client exposes a tool. Retain versions, fixture seeds/hashes, redacted exchanges, operation records, source/target comparisons and screenshots.

## Production readiness criteria

Approve deployment only after owner-selected installation inventory, PHP upgrade/patch evidence, supported theme/field profile, OAuth component/license decision, source allowlist, all critical tests and measured host budgets. Rehearse restore/rollback on staging, confirm disabled/default routes cannot bypass policy, and approve log retention/key rotation and a kill switch for writes/imports.

The local environment currently has PHP 8.5.13 and Composer 2.11.2. Docker was not available; Podman could not initialize under the current execution restrictions. These are local test-environment limitations, not evidence about the production host. No environment stack, CI or production package was installed in P0.

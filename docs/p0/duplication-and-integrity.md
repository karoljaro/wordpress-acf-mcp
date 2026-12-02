# Content duplication, preservation and data integrity

Status: proposed installation-profile design based on verified primitives. Universal duplication fidelity is **not** established.

## Owner clarification

The owner states that a duplicator from Elementor or one of the duplication plugins will be available. Treat this as the preferred integration direction, not verified installation inventory. **Reuse its supported callable duplication mechanism first.** The project owns authorization, draft-only behavior, replacement/validation, idempotency and recovery around that mechanism. Do not build an alternative copy engine before demonstrating a concrete gap.

## Native and maintained approaches

Core provides creation/update, metadata, taxonomy and block parsing APIs; it does not expose a documented REST operation guaranteeing complete, safe duplication across arbitrary plugins/themes. WP-CLI has `wp post create --from-post`, but a CLI copy is not a contract for ACF, builder caches or transactional recovery. WXR export/import is migration-oriented and is not the recommended per-page editing boundary. [W10–W16](sources.md)

Yoast Duplicate Post is a maintained integration candidate with a documented `duplicate_post_create_duplicate()` entry point and configurable copying. Its documented default preserves the original status unless an explicit new status is supplied. Therefore it must always be wrapped with an explicit draft policy and reviewed settings/exclusions. It does not by itself establish this project's source-integrity, concurrency, idempotency or builder-fidelity guarantees. Prefer the owner's selected duplicator when its staging profile meets these controls; Yoast is one documented candidate, not an assumed installed dependency. [D01](sources.md)

Elementor documents a direct dashboard duplicate action specifically for Elementor Host; its general guide describes creating a template from an existing page. Neither UI guide proves a stable PHP/REST duplication API, full ACF copying or applicability to third-party hosting. P1 must identify the actual installed mechanism and its supported callable entry point. Do not automate its admin link/nonce flow as a substitute for an integration contract. A temporary page-derived template is an option only if needed and approved; existing templates are not assumed. [D04–D05](sources.md)

Proposed baseline: wrap the available, tested duplicator in one process under an **approved copy profile**, supplementing only verified gaps through supported Core/ACF APIs. Profile selection is by discovered structural mechanisms, not hardcoded page IDs or field names. An owner-approved per-installation classification is configuration, and is justified because field type alone cannot distinguish a structural heading style from replaceable copy.

## What must be inspected

Read raw source content/configuration and applicable field definitions; build a bounded manifest:

- Post type, raw content, template, parent/menu order and relevant existing taxonomy assignments.
- Blocks/shortcodes, shared references and dependencies on global templates/styles.
- ACF field keys, raw values, location/conditional rules, custom hooks and bidirectional settings.
- Namespaced metadata owners: theme, builder, SEO, localization, forms, caches and integration plugins.
- External storage/tables, generated files, dynamic queries and preview requirements.

A post's ACF definitions are usually shared field-group configuration; duplication should reuse applicable definitions rather than duplicate or edit the definitions. Location rules keyed to the source ID may prevent the same fields appearing on the new draft. In that case stop with an applicability conflict; do not modify rules silently. [A15–A16](sources.md)

## Copy policy

Default is deny for unknown metadata, with a preflight **block** when an unknown key may affect required structure. Silently dropping unfamiliar builder metadata would violate preservation. Classify each discovered item:

| Category | Proposed behavior |
|---|---|
| Structural local data | Preserve supported template, layout tree, presentation settings and explicitly classified structural ACF values. |
| Replaceable content | Inherit only into the private draft as needed, then replace requested title/body/excerpt/ACF values; flag retained source-specific copy for review. |
| Relationships/media | Reuse authorized existing IDs by default; validate type, visibility and side effects. No recursive cloning. |
| Identity/publication | Generate new identity and slug; force draft; choose authorized author; never inherit publish/future/private status blindly. |
| Workflow/temporary data | Exclude edit locks, edit-last markers, old revision/autosave identities, transient state, job IDs and source approval receipts. |
| Unique/plugin-generated state | Regenerate documented caches/indices and unique identifiers through their owner's API; do not copy raw derived rows/files. |
| SEO | Preserve approved presentation policy only; replace canonical/source-specific titles/descriptions; no copied indexable/cache state. |
| Unknown/sensitive values | Preserve-only if proven safe and necessary; otherwise block until classified. Never infer that underscore means safe or disposable. |

Do not copy source `ID`, GUID, publication dates, post password, tracking/integration tokens, webhook state or unique external IDs. Select parent, taxonomy inheritance, menu order, comment/ping policy and redirects deliberately; they can have business consequences. A denylist alone is insufficient because new plugins introduce new identity/state keys.

Use native serialization rules and APIs. Do not regex-replace arbitrary serialized metadata or perform global URL/ID substitution. Raw JSON, escaping and double serialization require fixtures. ACF values should be copied using field definitions/keys and raw forms; formatting is for output. [W14, A16](sources.md)

## Themes, blocks and builders

| Content approach | Feasibility / boundary |
|---|---|
| Classic content + ACF Free template | Strong baseline candidate; same theme/template and contextual groups required. |
| Core blocks | Preserve raw block tree and valid saved markup. Parse/serialize APIs help; round-trip and editor validation still required. |
| Synced patterns/reusable blocks/template parts | Shared objects remain shared. Never modify them through a local draft operation. Block or explicitly detach through a supported, tested workflow when content replacement would change shared data. |
| Dynamic blocks/queries/shortcodes | Stored structure may be preserved while output changes with context; rendered HTML alone cannot prove equivalence. |
| Elementor or other builders | Use a version-specific profile and supported document APIs. Elementor documents JSON layout in private post meta; copying only post_content is insufficient. CSS/assets/global styles may need regeneration. |
| Theme/plugin custom tables or remote data | Post/meta copy cannot cover them automatically. Require a supported integration or report unsupported. |
| ACF PRO content encountered | Detect and block unsupported editing; do not install PRO or flatten its structures to satisfy a Free-only claim. |

[W15, D02, A03](sources.md) The exact builder and duplicator are not yet inventoried; the owner identifies Elementor or a duplication plugin as the intended mechanism. Select the corresponding integration after that inventory, without adding unrelated builder adapters.

## Proposed operation lifecycle

1. **Inspect/preflight:** authorize source read and target creation; capture source/schema/profile fingerprints; classify every structural dependency; detect unsupported or side-effecting fields.
2. **Prepare:** validate the requested patch and complete target state as far as possible before writes. Reserve an idempotency record scoped to user, site and canonical request hash.
3. **Create draft:** invoke the qualified duplicator through its supported API with explicit draft behavior and a new identity; only a documented gap justifies a custom Core-API fallback. Record its ID immediately; never pass the source ID to a mutation API.
4. **Populate:** copy only approved structure/data, assign references and apply validated replacement values; journal each durable outcome.
5. **Verify:** re-read target and source, check invariants and required values, compare structural fingerprints and produce native preview/edit links.
6. **Review:** report remaining inherited values, unsupported elements and warnings. Any source mismatch is an integrity incident requiring investigation, not automatic success.
7. **Publish separately:** only after review authorization tied to the final target revision.

Proposed states are pending, running, needs_review, succeeded, failed and needs_recovery. Names and storage schema are design inputs for P1/P3, not existing contracts. Return an operation identifier and known target ID even when later steps fail.

## Concurrency and retries

MCP request IDs identify RPC exchanges, not business idempotency. Same key/same payload returns the original outcome; same key/different payload conflicts. Unknown outcomes must be resolved from the operation record before another create/import. The reservation must be atomic across workers, and survive PHP restarts; transient-only state is insufficient.

Use target/source fingerprints covering raw content, relevant meta, ACF values, taxonomy and schema/profile version. A modified timestamp alone is insufficient, including multiple writes in one second. Recheck before apply and publication. Expiring locks require ownership/fencing and must not be stolen from an active operation.

**Core APIs alone do not provide a general atomic compare-and-write across all these resources.** Plugin-only locks do not stop wp-admin or other integrations. Baseline writes should target operation-owned drafts without concurrent external writers, honor editor locks and reject detected changes. P3 must prove the chosen coordination/storage primitive and explicitly document the residual race with non-cooperating writers. Broad updates of existing independently edited posts are not eligible until that boundary is resolved.

## Partial failure and source safety

Do not claim database transactions can roll back files, emails, webhooks or third-party hooks. Stage/validate first, journal writes and compensate only owned resources. Prefer an incomplete non-public draft with an actionable recovery report over deleting uncertain/shared data. Cleanup may remove only new unreferenced media/temp files created by the operation; shared assets and source objects are immutable to the operation.

ACF bidirectional fields and save hooks can update other posts, including the source. Reject such profiles before executing unless their effects are both authorized and proven safe. Source snapshots are detection evidence, not permission to restore or rewrite the source after a bad copy. Restore/repair needs a separate reviewed procedure. [A19](sources.md)

Recovery must distinguish failed before creation, draft created but incomplete, media imported but unassigned, successful write with lost response, and conflict after human edits. Never blindly replay a write or overwrite human edits during compensation.

## Fidelity acceptance

On synthetic and then sanitized target-representative fixtures, assert source content/meta/ACF/taxonomy unchanged, target draft and new identity, valid block/builder structure, applicable fields present, omitted values preserved, references valid and no unexpected shared writes. Compare desktop/mobile rendered previews and editor round-trips. Record dynamic-output exceptions separately. Production-specific hooks/builders remain deployment gates even after generic fixtures pass.

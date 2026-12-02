# WordPress and ACF research findings

Status: verified upstream capabilities and proposed usage; no application functionality exists yet. See [sources](sources.md) for all IDs.

## Release baseline and stability

WordPress **7.1.5** is the latest stable release observed, published 2026-11-18. Use its patched 7.1 line for the first isolated fixture. WordPress 7.2 is forthcoming; do not treat release candidates as production dependencies. Only the latest WordPress release is actively supported; security backports are not an equivalent support commitment. [W01](sources.md)

The Abilities API shipped in Core 6.9. It registers described operations with schemas, execution callbacks and permission callbacks. The released `WP_Ability` supplies normalization, validation and permission/execution sequencing. An ability is an integration contract, not an automatic conversion of all WordPress features. In WordPress 7.1.5, `wp_register_core_abilities()` registers only `core/get-site-info`, `core/get-user-info`, and `core/get-environment-info`. Broader Core CRUD proposals and optional AI-plugin experiments do not establish shipped Core CRUD abilities. No Core AI client/provider is needed for this project's ChatGPT workflow. [W04–W07](sources.md)

The official MCP Adapter **0.7.2** is a separately installed WordPress project, not part of Core. It is an active, tagged **0.x** release, not labelled a prerelease by GitHub; that is not a long-term API stability guarantee. Its WordPress minimum is 6.9 and PHP floor 7.4. Reuse its transport/schema bridge with a pinned tested release; do not fork or reimplement the wire protocol merely because business operations are missing. [M01–M02](sources.md)

ACF Free **6.8.12**, published 2026-11-19, is the current observed vendor release. The owner-reported production 6.7.0 predates ACF's Abilities integration. Upgrade is a deployment prerequisite to use those native abilities, subject to staging regression tests. Release metadata requires WP >=6.2 and PHP >=7.4; Abilities themselves need WP >=6.9. ACF's general requirements page is older and incomplete for newer PHP versions. [A01–A05](sources.md)

## Native content, metadata and extensibility

Core REST APIs already search, page, read, create and update posts/pages, assign existing taxonomy terms, set featured images and expose registered metadata. Pages add parent, template and menu-order configuration. Use edit context for raw content where permitted; rendered HTML is not a lossless structural source. Custom post types need their registration, REST controller, supports and capability mappings checked individually. [W10–W11](sources.md)

A same-process plugin can use supported PHP APIs, REST controllers and hooks without another HTTP hop. It must still enforce authorization: a low-level persistence call is not a substitute for REST-controller capability checks. No generic database, arbitrary REST-route executor or filesystem tool is needed. Custom integration gaps are orchestration, safe duplication, bounded schema exposure, validation, operation state and owner approval.

Native revisions, autosaves and editor locks help editors but do not constitute an atomic transaction spanning post, ACF fields, files, plugin tables, caches and hook side effects. A preview URL is available, but a draft normally requires an authenticated reviewer. Return the native editing/preview route; public preview sharing requires a separately approved access design. [W17](sources.md)

The owner clarified that an Elementor/plugin duplicator will be available. Prefer its supported API with a narrow workflow wrapper. Elementor's documented direct duplicate UI is Elementor Host-specific; a separate page-to-template workflow does not establish universal PHP/REST duplication or complete ACF copying [D04–D05](sources.md). The exact duplicator/version/contract must be inventoried in P1.

SEO is installation-specific. Core title/excerpt/slug can be managed now; named plugin fields require an adapter and evidence for the installed version. For example, Yoast's documented REST endpoint reads generated SEO output and does not provide POST/PUT updates. Do not copy its derived/indexable data or promise generic SEO writes. [D03](sources.md)

## ACF native abilities: useful but not sufficient

Source inspected at tag 6.8.12 establishes:

| Capability | Verified behavior | Project implication |
|---|---|---|
| Field discovery | `acf/field-groups` loads field groups and their field definitions | Reuse for privileged inventory; sanitize a smaller content-editing view for the assistant. |
| Permissions | Group listing checks `acf_get_setting('capability')`, normally management access | Do not grant management privileges just for schema reading. |
| CRUD abilities | Generated from active ACF-registered post types with abilities and REST enabled | Do not assume these cover built-in posts/pages or theme/plugin-registered types. |
| REST values | Field groups also need REST visibility for REST-backed values | Enabling Abilities alone does not ensure values are exposed. |
| Schema | Native schema conversion provides field constraints and additional structure | Runtime/location semantics and custom hooks still need testing. |
| Output | REST-backed ACF ability class skips the normal ability output validation | Project tools must normalize and check their promised result contract. |

Evidence: `FieldGroup::register_abilities()` lines 38–76 and `get_ai_accessible_field_groups()`; `PostType::register_acf_post_type_abilities()` lines 213–239; `AbstractAbilityGroup` schema/dispatch methods; `ACF_REST_Ability::validate_output()` lines 19–40. [A10–A13](sources.md)

ACF 6.8.12 enables abilities by default, renames the global setting to `enable_abilities`, and changes generated CRUD ability names. The older March guide's `enable_acf_ai` example and older names must not be copied as current contracts. This broad default is a reason to explicitly constrain exposure during integration. Ordinary content operations must never expose field-group/CPT/taxonomy schema creation. [A01–A02, A05](sources.md)

## Dynamic applicability and values

Use ACF's live field definitions from database, local PHP and local JSON through ACF APIs; do not read only database field posts. Evaluate location rules for the specific source **and target draft**, including post ID, type, template, parent, taxonomy and status. A source-specific `post == ID` rule will not automatically apply to a new draft. Custom location types may depend on editor/screen state unavailable in an MCP request. Report these as unsupported or requiring an installation profile. Re-evaluate after context-changing edits. [A15](sources.md)

Distinguish group location from field conditional display. Conditional logic describes visibility; it is not an authorization boundary and does not prove a hidden field should be cleared. Preserve omitted fields. Validate the complete merged target state before acceptance, while applying only requested, allowed field changes.

Use native REST integration where its public exposure and validation match the requirement. Otherwise a narrow in-process ability may read authorized raw values, explicitly validate, then call `update_field()` using the discovered field key, especially on a fresh draft. This preserves ACF's value-to-definition reference. Do not write a formatted image array or relationship object back as if it were the raw storage contract. A false update return can mean unchanged data; verify the stored result rather than treating it automatically as failure. [A14, A16](sources.md)

`update_field()` is **not** a complete validation boundary. In 6.8.12 it calls `_acf_update_api_value()`, which uses the programmatic save path; `acf_validate_value()` is a distinct pipeline in `includes/validation.php`. Explicitly apply supported validation and custom hooks, then test parity with admin/REST behavior. Do not treat JSON Schema alone as ACF/business validation. [A16–A17](sources.md)

## Free versus PRO and unsupported fields

ACF Free supplies the primary scalar, choice, image/file, link, relationship, taxonomy, user and Group use cases. Repeater, Flexible Content, Gallery, Clone, ACF Blocks and the Options Pages feature are PRO features. Native schema support mentioning those structures does not make them available in Free. No PRO install or license is required for baseline acceptance. [A03](sources.md)

Proposed initial write support: common text/number/choice/boolean/date values and image attachment IDs, then Group and selected reference fields after tests. Discover every type; mark each editable, preserve-only, sensitive or unsupported. Password fields and internal/sensitive schema defaults must not be exposed by default. UI-only fields are not values. Custom field types need an explicit serializer/validator; unknown types block any operation that cannot safely preserve them.

Bidirectional relationships can modify other objects through update hooks. This conflicts with a naive promise that only the target draft changes. Baseline duplication must reject affected sources unless a tested profile prevents unapproved side effects. Never silently disable all ACF hooks. [A19](sources.md)

The result is feasible for validated installation profiles; universal compatibility with every theme, builder and custom field is not established.

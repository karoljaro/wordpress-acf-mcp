# PHP compatibility and dependency strategy

Snapshot: **2026-12-02**. This matrix records upstream evidence and recommendations; the application does not yet exist and no full runtime matrix was executed.

## Runtime matrix

“Constraint allows” is package metadata only. “CI declared” means an inspected workflow definition, not an observed passing run. Production eligibility always requires the complete deployed stack, extensions and patch level to pass staging.

| PHP | Technical/runtime evidence | WordPress 7.1 upstream | ACF Free 6.8.12 | Adapter 0.7.2 / dependencies | PHP security maintenance | Proposed production eligibility |
|---|---|---|---|---|---|---|
| 8.1 | Above WP/ACF minima; project not tested | Compatibility table: yes, backward compatibility only | PHP >=7.4 metadata permits; no local proof | Constraints allow; upstream CI declares 8.1 | **EOL since 2025-12-31**; final 8.1.34 | **Blocked** on supplied facts. No evidenced vendor patch/support exception. |
| 8.2 | Plausible; project not tested | Yes | Constraint permits; older vendor page explicitly reaches 8.3 | Constraints allow; CI declared | Security-only to **2026-12-31** | Do not start a new deployment with only 29 days of upstream runway. Migration/diagnostic lane only. |
| 8.3 | Proposed project minimum, not yet validated | Yes | Constraint permits and vendor compatibility statement includes 8.3 | Constraints allow; CI declared | Security-only to **2027-12-31** | Conditional minimum after full tests, patched latest branch release. |
| 8.4 | Proposed supported runtime | Yes | Constraint permits; complete current vendor certification not found | Constraints allow; CI declared | Active through **2026-12-31**, security through **2028-12-31** | Conditional candidate after full-stack tests. |
| 8.5 | Local CLI **8.5.13** observed; narrow experiment only | Yes | Constraint permits; current changelog includes 8.5-specific fixes, not a full certification | Constraints allow; CI declared | Active through **2027-12-31**, security through **2029-12-31** | Preferred development/reference-production candidate after full-stack tests. |
| 8.6 | Stable **8.6.0**, released **2026-11-19**; no local runtime/test | **Absent** from current compatibility table | Metadata permits; explicit compatibility certification not verified | Constraints allow; inspected CI stops at 8.5 | Active through **2028-12-31**, security through **2030-12-31** | **Hold** pending WP/ACF/dependency and hosting evidence; exploratory lane. |

Sources: [P01–P02, W02–W03, A03–A04, M02, T03](sources.md).

The important distinction is that PHP 8.6 is now a stable PHP release, while WordPress/ACF support for the **combination** remains unverified. A wide `^8.0` constraint is not proof that a dependency has tested a newly released interpreter. ACF's older “through PHP 8.3” statement is incomplete evidence, not proof that 8.4/8.5 fail.

Latest patches observed: **8.2.36, 8.3.37, 8.4.28, 8.5.13, 8.6.0**, all published 2026-11-19. These are a dated observation, not permanently safe pins. Security advisories and vendor/distribution backports must be checked again at deployment. An `8.1.34` version string alone cannot establish vendor-maintained security coverage.

## Recommendation requiring owner approval

- Use **PHP 8.5.13 or a newer patched 8.5 release** as the primary reproducible development/runtime baseline now. Keep PHP 8.6 as a forward-compatibility lane; promote after evidence, not based on feature novelty.
- Adopt **PHP 8.3** as the minimum supported project runtime, with 8.3/8.4/8.5 release-blocking tests after the stack is validated. Prefer supported 8.4 or 8.5 for new production deployment, with adequate host support runway.
- Research 8.1 and 8.2 in isolated, non-public diagnostic lanes only to understand migration/technical constraints; do not make unsupported production operation a compatibility promise.
- Avoid 8.6-only syntax/APIs. Configure syntax/static analysis and dependency resolution against the approved floor. Do not add polyfills/dual code paths solely to retain an end-of-life runtime.
- If the owner retains the provisional 8.1–8.6 technical target, record that decision explicitly and reassess dependency/tooling cost. Technical test results must still be separate from production eligibility.

This is a proposed change to the supplied runtime assumption, not an edit to AGENTS.md or the assumptions. README already lists local 8.5.13, but does not resolve that conflict. [D02](decisions-and-risks.md)

## Dependency evidence

| Component | Inspected version / constraints | Maintenance/license | Selection |
|---|---|---|---|
| WordPress | 7.1.5; PHP >=7.4 | Current security release, GPL family | Required platform; refresh patched stable before delivery. |
| ACF Free | 6.8.12; plugin WP >=6.2/PHP >=7.4; Abilities WP >=6.9 | Current vendor release, GPLv2 or later | Required, separate plugin; do not substitute another fork by slug/name. |
| Official Adapter | 0.7.2; PHP ^7.4 or ^8.0; ext-json | Active 0.x, GPL-2.0-or-later | Required candidate, standalone plugin preferred. |
| Jetpack Autoloader | Adapter lock v6.0.3; PHP >=7.4; Composer plugin API ^2.2 | GPL-2.0-or-later | Adapter-owned runtime/build dependency. |
| wordpress/php-mcp-schema | Adapter lock v0.2.0; PHP >=7.4 | GPL-2.0-or-later | Adapter-owned schema dependency; do not duplicate. |
| wp-media/mcp-oauth | v2.0; PHP >=7.4; apply-filters-typed ^1.0; runtime Adapter >=0.7 | Active; **license declarations conflict** | P1 evaluation candidate only. Full transitive lock not resolved here. |
| League OAuth server | 9.5.0; PHP ~8.2.0 through ~8.6.0, OpenSSL/JSON, PSR/JWT/URI/encryption dependencies | Active release, MIT | Fallback library if a ready maintained integration cannot qualify; adds integration work. |
| Official MCP PHP SDK | v0.10.0; PHP ^8.2 plus JSON-schema/PSR/reflection/Symfony dependencies | Active 0.x, Apache-2.0 | Standalone alternative; unnecessary alongside Adapter in preferred design. |
| Yoast Duplicate Post | Observed 4.7; WP >=7.0, PHP >=7.4; documented duplication function | Optional integration, not required | Qualify the owner's actual duplicator first; Yoast is one documented candidate, not an installed/selected package. |
| Media provider SDK | None | Depends on approved provider | Use WP HTTP API unless an SDK solves a verified gap. |
| OpenAI SDK/model provider | None | Not applicable | Not required; ChatGPT supplies generation. |

[M02, O01–O05, M18, D01](sources.md) The Adapter's production lock contains the two runtime packages listed above; its numerous development dependencies do not belong in the delivered site package. This repository currently has no Composer manifest/lock; no new dependencies were installed in P0.

## Packaging and updates

Prefer one canonical installed copy of ACF and MCP Adapter, with the project plugin declaring/checking them. Do not embed multiple Adapter copies through competing libraries. Composer manages project libraries and development tools; a reviewed build can include only needed runtime vendor files. No runtime Composer invocation or production auto-update process is proposed.

At P1 resolve exact tagged dependencies, licenses, source origin and advisories, including transitive packages. Use Composer's platform setting for the approved minimum, but also run `check-platform-reqs` on actual runtimes: platform emulation does not test behavior. Do not use `--ignore-platform-reqs` to claim compatibility. Review Composer plugins/scripts before enabling; ACF's manifest includes build scripts and should not be treated as an inert generic library. Commit/lock actions would require later authorization. [T04](sources.md)

Track an integration release manifest including WordPress/ACF/Adapter, PHP patch, database, image libraries, theme/builder and source profile. Test updates before promotion and retain rollback artifacts. A currently installed plugin name/version reported by the owner is not independently verified inventory.

## Host requirements and deployment policy

Use HTTPS and a supported database platform. Current WordPress recommendations are PHP >=8.3 and MariaDB >=10.11 or MySQL >=8.4. The eventual versions must also be vendor-maintained; historical Core minima are not suitable production targets. [W18](sources.md)

Check actual PHP SAPI, extensions, upload/temp filesystem, GD/Imagick codecs/delegates, memory/execution limits, outbound DNS/TLS, Authorization header forwarding and OAuth discovery routing. Web PHP can differ from CLI.

Deployment is blocked by PHP 8.1 without evidenced maintained backports, unknown/inadequate patching, unresolved auth/license issues, unsupported required structural fields/builders, failed source-integrity/concurrency tests or missing backup/restore proof. Owner review of a recommendation is not deployment authorization.

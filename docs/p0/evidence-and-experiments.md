# P0 evidence and feasibility experiments

Date: **2026-12-02**. No production endpoint, account or filesystem was accessed.

## Repository identity and scope check

PhpStorm MCP's open-project response identified only `/home/karoljaron/Projekty/wordpress-acf-mcp`. Subsequent IDE calls used that explicit path. The chat's initial directory `/home/karoljaron/Dokumenty/ChatGPT/ACF - MCP Serwer` is not a Git repository.

Read AGENTS.md, README.md and docs/project-assumptions.md before research. Initial repository facts:

- Branch: `main...origin/main`; no pending changes.
- HEAD: `6939532ac6fd62af2d5897c2c03be45d717b9c600d1851f927e8bbc7579d9d2e`.
- Last subject: `chore: Update Readme.md and add project assumptions.`
- Tracked content: governing documents, .gitignore and PhpStorm project configuration; no application, dependency manifest or tests.
- No repository SECURITY.md or nested AGENTS.md was found. AGENTS.md's security rules and supplied assumptions govern the design model.
- CLion and the unrelated project were not inspected.

Baseline SHA-256 values, retained for the final preservation check:

```text
AGENTS.md                     913dc94df312b5db21d190c238e94f7fc798763faaa0bdf602133c946bb964c0
README.md                     701aa55cb36aeb866eb87f3e4e42eb8691c46ea9aa6bff55cc15a1f098e2d277
docs/project-assumptions.md    81356435071d244dca93ea48fb165a770ca22df311184d4899b1010676a85243
```

## Source-contract inspection

This was read-only primary-source review, **not executable integration testing**.

| Inspection | Actual result | Limit |
|---|---|---|
| WP 7.1.5 core registration | Three site/user/environment abilities; no generic content CRUD registration in inspected core ability file | Other installed plugins can add abilities |
| ACF 6.8.12 Free | Field listing loads definitions; management-capability gate; generated content abilities limited to eligible ACF CPTs | No installation-specific schema/permissions run |
| ACF programmatic save | update_field → _acf_update_api_value → acf_update_value; validation is a distinct pipeline | Custom hooks/REST parity require real fixtures |
| Adapter 0.7.2 | Dual revision selection, explicit tool server configuration, fail-closed permission callback error path | No full HTTP or stdio session test |
| Adapter production lock | jetpack-autoloader v6.0.3 and php-mcp-schema v0.2.0 | Dependency advisory audit/build not executed |
| OAuth candidate v2.0 | Claude-default trust, broad meta-tools/mcp scope, fixed audience and license mismatch | No security audit, token-race proof or ChatGPT connection |
| CI source matrices | Adapter and OAuth candidate list PHP through 8.5 | Passing runs not checked; 8.6 not established |

Pinned paths and symbols are in [sources](sources.md); important line anchors are recorded in [research findings](research-findings.md).

## E1 — Isolated Adapter version-negotiation check

**Purpose:** determine whether current Adapter negotiation code actually distinguishes modern per-request support from the older initialize handshake.

**Execution:** copied the retrieved release logic into disposable `/tmp/wordpress-acf-mcp-p0/`, without changing that logic or installing packages. Loaded Adapter v0.7.2 `includes/Core/McpVersionNegotiator.php` and schema v0.2.0 `src/Schemas.php`; exercised only static methods, no WordPress bootstrap, network listener, database or credentials.

The schema source URL is [Schemas.php v0.2.0](https://github.com/WordPress/php-mcp-schema/blob/v0.2.0/src/Schemas.php), Git blob `1433c80983529298de9b3772c287a7c8b29510b4`.

Reproduction: retrieve those two tagged files into a disposable directory and execute a PHP driver with the following assertions (strict equality; throw on mismatch):

```php
require __DIR__ . '/Schemas.php';
require __DIR__ . '/McpVersionNegotiator.php';
use WP\MCP\Core\McpVersionNegotiator as V;
$cases = [
    ['supported modern', V::is_supported('2026-07-28'), true],
    ['supported 2025', V::is_supported('2025-11-25'), true],
    ['legacy handshake', V::negotiate('2025-06-18'), '2025-06-18'],
    ['2025-03-26 counterproposal', V::negotiate('2025-03-26'), '2025-11-25'],
    ['modern is not a handshake version', V::is_negotiable('2026-07-28'), false],
    ['modern handshake counterproposal', V::negotiate('2026-07-28'), '2025-11-25'],
    ['legacy schema projection', V::schema_version_for('2025-06-18'), '2025-11-25'],
    ['unknown exact revision', V::is_supported('2099-01-01'), false],
];
foreach ($cases as [$name, $actual, $expected]) {
    if ($actual !== $expected) { throw new RuntimeException($name); }
    echo $name, ': ', json_encode($actual), PHP_EOL;
}
echo count($cases), " assertions passed on PHP ", PHP_VERSION, PHP_EOL;
```

Actual command: `php /tmp/wordpress-acf-mcp-p0/protocol-check.php`, exit **0**.

```text
supported modern: true
supported 2025: true
legacy handshake: "2025-06-18"
2025-03-26 counterproposal: "2025-11-25"
modern is not a handshake version: false
modern handshake counterproposal: "2025-11-25"
legacy schema projection: "2025-11-25"
unknown exact revision: false
8 assertions passed on PHP 8.5.13
```

Temporary source-copy SHA-256 values:

```text
McpVersionNegotiator.php a3a8eb1da4f76ba9de0ae06ea2143c25cc8b6115d484c1b7386e37c5d68f92f3
Schemas.php             64d6d03d32523c1fec5a365a364aa8b4ab21161e47677b74bf26538ab1ef1901
```

**Conclusion:** the static selection logic behaves as described. **Not proved:** HTTP wire conformance, OAuth, actual ChatGPT revision selection, WordPress/ACF compatibility or application functionality.

## Local tooling check

- PHP CLI: **8.5.13**, Fedora build; this is not the production SAPI.
- Composer: **2.11.2**.
- Docker: command unavailable.
- Podman: could not initialize its runtime configuration under current execution restrictions (read-only filesystem error). No container workload was launched.
- No dependencies, production plugin or model service were installed.

These checks explain why no disposable WordPress integration stack was run in P0. They do not prove that the machine cannot run containers after a separately authorized environment setup.

## Explicitly not executed

No complete WP/ACF load/save/duplication experiment; no image import/SSRF/decoder experiment; no OAuth consent/refresh/concurrency test; no Business workspace connection; no PHP 8.1–8.6 application test matrix; no hosted CI, dependency vulnerability scan, load test, production inspection or deployment. All remain clearly assigned validation gates in the roadmap.

## Documentation validation

Final results are recorded in the completion report: repository-local link and source-ID checks, Markdown structure checks, PhpStorm documentation validation/build applicability, unchanged baseline hashes and Git scope. Document checks cannot certify the proposed runtime behavior.

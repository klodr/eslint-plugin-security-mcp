# Continuity policy

This plugin follows [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html)
as of 1.0.0, with the conventions below.

## Stable API surface (semver-protected)

Across minor releases the following surface is guaranteed stable —
breaking changes require a major bump:

- **Plugin export shape**: `plugin.rules`, `plugin.configs.recommended`,
  `plugin.meta.{name,version}`.
- **Rule names**: `security-mcp/no-encoded-prompt-injection` will not
  be renamed in a non-major release.
- **Rule severities in `recommended`**: a rule won't be downgraded
  from `error` to `warn` (or vice versa) in a minor — it requires a
  major.
- **Rule set in `recommended`**: a rule won't be added to (or removed
  from) `recommended` in a minor — it requires a major.
- **Message IDs**: `base64Text`, `base64Injection`, `invisibleUnicode`
  are part of the public contract (consumers may key off them in
  `eslint-disable-next-line` comments and CI parsers).

## Detector logic — semver semantics

| Change type | Bump |
|---|---|
| Bug fix in detection (false positive removed, edge case handled) | patch |
| New keyword added to `INJECTION_KEYWORDS` | minor |
| New invisible-Unicode codepoint added to detection set | minor |
| New rule added to the plugin | minor |
| New option added to a rule (default = current behavior) | minor |
| Breaking exclusion behavior (e.g. SRI rule changes) | major |
| Default of an existing option flipped | major |
| Rule promoted to `recommended` | major |
| Rule removed from `recommended` | major |
| Rule deleted entirely | major |

## Node / ESLint compatibility

- **Node.js**: ≥ 24.18.1 (`engines.node`), tested on Node 24 and 26 —
  the floor moves with the official Node release schedule (next:
  Node 26 once Node 24 reaches end of life on 2028-04-30).
- **ESLint**: ≥ 10.3.0 (`peerDependencies.eslint`), flat config only.
  ESLint 8 legacy `.eslintrc` is not supported and will not be
  back-ported.

Raising either floor is a breaking change and ships only in a major
release.

## Deprecation process

When a rule, option, or message ID is to be removed:

1. **Minor release**: deprecation notice in CHANGELOG; runtime
   warning emitted on first use; documented in the rule's `docs.url`
   page.
2. **A later major release**: removal.

A deprecation lasts at least 6 months between deprecation notice and
removal.

## SemVer 2.0.0 as of 1.0.0

The contract above is locked as of `1.0.0`: every change it lists as
major ships only in a new major version, and the CHANGELOG calls it
out. Before `1.0.0`, while the plugin was at `0.x`, breaking changes
could also land in minor releases.

A `^0.3.x` range does not pick up `1.0.0`: switch to `^1.0.0`.

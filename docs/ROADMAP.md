# Roadmap

Public-facing plan for `eslint-plugin-security-mcp`. Items here are
indicative — actual prioritisation depends on real-world MCP server
threat reports and user feedback.

## Shipped (v0.1.0 to v0.3.0)

- Rule `no-encoded-prompt-injection` (base64-as-text + invisible
  Unicode + injection-keyword escalation)
- `recommended` config exposing the rule at `error`
- Apache-2.0 license, NOTICE file
- 0 runtime dependencies
- Test coverage on the detection logic
- Node.js ≥ 24.18.1, tested on Node 24 and 26 (v0.3.0, 2026-10-19);
  next floor: Node 26 once Node 24 reaches end of life (2028-04-30)

## Next: configurable rule options

- **Configurable rule options**:
  - `minBase64Length` (default 24)
  - `printableTextRatio` (default 0.9)
  - `extraInvisibleCodepoints` (extension list)
  - `customInjectionKeywords` (regex array, merged with built-ins)
  - `whitelistPatterns` (regex array of strings to never report)
- **Better message context**: byte offset + column inside the literal
  for invisible Unicode, not only character index.
- **JSON file support** documented as a plugin recipe (using
  `eslint-plugin-jsonc`).

## Later: tool-description and input-schema rules

- New rule `no-untrusted-tool-description` — flag string literals
  passed to MCP `Tool.description` / `Prompt.description` /
  `Resource.description` that are not local string literals (i.e.
  read from `fs.readFile`, env, or fetch). Heuristic, opt-in.
- New rule `require-zod-input-schema` — flag MCP tool handlers whose
  `inputSchema` is not a Zod object (or is `z.any()`). Helps enforce
  the strict input validation pattern used in `klodr/*` MCPs.

## Later: handler-hardening rules

- New rule `no-eval-in-mcp-handler` — flag `eval`,
  `new Function(...)`, dynamic `require` inside MCP tool handlers.
- New rule `no-shell-out-without-allowlist` — flag `child_process.exec`
  / `spawn` with non-literal first arg in MCP handlers.

## v1.0.0: contract locked

As of 1.0.0 the plugin export contract in `CONTINUITY.md` is locked
under SemVer 2.0.0. The options and rules planned above ship in minor
releases; anything that breaks the contract (for instance adding a
rule to `recommended`) waits for a major release.

## Out of scope (will not happen here)

- Runtime taint analysis — that's CodeQL territory.
- Secret scanning (API keys, tokens) — use `gitleaks`.
- Known-CVE detection in dependencies — use OSV-Scanner / Dependabot.
- Cross-file dataflow analysis — beyond what an ESLint rule can
  reasonably do without a full project graph.
- Detection of injection at runtime (a malicious user passing an
  injected payload as tool input) — the plugin only reasons about
  source code.

## How to influence this roadmap

Open a feature request issue. Real-world examples (a CVE, a public
MCP server caught with a vector this plugin would have caught, a
false positive with a high-volume codebase) move items up the list.

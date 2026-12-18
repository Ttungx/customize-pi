# Changelog

The version number mirrors the Pi release the skill documents.

## 1.10.0 - 2026-12-11

Re-verified the whole skill against Pi 1.10.0, covering every release from 1.7.0.
The 1.8–1.10 series changed MCP protocols and validation, codemode discovery and
connection waiting, local-model selection, provider authentication, and several
extension contracts. The five-reference routing layout remains unchanged.

### Corrected

- `codemode.inlineBudget` now defaults to `0`, not `3000`. Tool declarations
  live in the codemode system-prompt section, and `api()` is the primary lookup.
- Connecting MCP servers with indirect tools are pending namespaces at 1.10.
  Only calls and lookups that name one wait; cross-namespace searches answer
  immediately and identify namespaces still connecting.
- With llama.cpp router autoload, `/model` is not limited to loaded models. It
  also lists unloaded presets, Hugging Face cache entries, and `--models-dir`
  models, with labels that distinguish duplicate and draft entries.
- OpenRouter's `openrouter-images` API now means `POST /images`; old
  chat-completions image entries must use `openrouter-chat-images`.
- Invalid keybindings now warn at startup or reload and fall back to defaults
  rather than disappearing silently.
- Split the reload guidance for removed versus manually disabled tools: a new
  process applies a `defaultTools` removal or re-enables a configured tool.

### Added

- `mcp.schema.json` and the MCP `protocol: "2026-07-28"` option, including the
  default handshake fallback and the stateless revision's support boundaries.
- Codemode `api()` lookups, case/punctuation-normalized tool calls, and the
  current discovery behavior; provider-invalid direct MCP parameters fall back
  to codemode.
- `/login google-ai-ultra`, its shared monthly plan allowance, and seven-day
  sign-in lifetime.
- llama.cpp template-reported thinking levels and on-demand model loading.
- Provider model `label` and cross-provider `rank`, plus the new decision-model
  provider routes without freezing a fast-moving model-ID list.
- Extension routes for `pi.appendUsage()`, `pi.getAllTools()` output schemas,
  `pi.registerPendingNamespace()`/`pi.getPendingNamespaces()`, and the Windows
  shell environment-command transport exported from `dist/utils/shell.d.ts`.

### Removed

- Replaced the hard-coded 1.7 decision-model inventory with the installed docs
  and `models.getAvailableOfType()` lookup, so newly added providers and models
  do not make the skill falsely exhaustive.
- Removed the one-time Pi to Radius startup intro from current behavior;
  `radiusIntroShown` remains only as legacy bookkeeping, not a user preference.

## 1.7.0 - 2026-11-27

Re-verified the whole skill against Pi 1.7.0, covering every release from 1.4.0.
The 1.5–1.7 series changed settings, authentication, MCP OAuth defaults, package
changelogs, codemode image generation, and Windows shell discovery, and removed
install telemetry.

### Corrected

- `showCacheMissNotices` became `notices.cacheMisses`, `notices.cacheWarming`,
  `notices.compactionCosts`, and `notices.reasoningDrops` at 1.6.1; an old value
  migrates to all four. `cacheWarming` now defaults to `idle`, not `streaming`.
- `enableInstallTelemetry` and `PI_TELEMETRY` were removed at 1.7; the skill no
  longer documents them.
- MCP OAuth `clientRegistration` now defaults to `auto`: Pi uses its Client ID
  Metadata Document when supported and otherwise registers dynamically. `cimd`
  is opt-in, and `dcr` forces registration.
- Windows Bash discovery now includes Git Bash belonging to the `git.exe` on
  `PATH` (Git 2.47+) before other `bash.exe` candidates.
- llama.cpp connects to `http://127.0.0.1:9931` by default and the current
  launcher is `llama serve`, not `llama-server`.
- `httpIdleTimeoutMs` and `websocketConnectTimeoutMs` accept `"disabled"` as
  well as `0`.
- Classifier models are called decision models in 1.7 docs; the provider list
  now includes GitHub Copilot decisions, and image models include Radius.
- On Windows and WSL both `Ctrl+V` and `Alt+V` paste images.

### Added

- `--agent-dir`, which overrides `PI_CODING_AGENT_DIR` and appears in the OSC
  7577 resume command when the agent or session directory is not the default.
- `pi auth login`/`pi auth logout` for credentials without starting a session,
  and `-l` on `pi mcp login`/`pi mcp logout`.
- Program Resume (OSC 7577): the reported `pi --session <id>` command repeats
  `--agent-dir`, `--session-dir`, and the original restriction flags, and needs
  a matching terminal trust rule.
- `selfUpdateCommand` and `PI_SELF_UPDATE_COMMAND` for wrapper-managed installs.
- Package changelogs: `pi.changelogPath`, Extension Updates on the next launch,
  and `collapseChangelog` for extension packages.
- Codemode `models.generateImages(model, context, { aspectRatio, size })` and
  `full_output_error` in the bash tool result.
- Sessions whose working folder is gone now offer Continue, Fork, or Cancel.
- Extension author notes: pi-schema JSON Schema validation and read-only
  `render()` arrays.
- `models.json` `thinkingLevelMap`, including opt-in `xhigh` and `max` levels.
- Trust: a saved decision takes precedence over auto-trust for folders without
  trust-requiring resources.

## 1.4.0 - 2026-10-21

Re-verified the whole skill against Pi 1.4.0 and updated the 1.0-era content.
The frontmatter now carries the release as the `version` entry under `metadata`,
so the skill, the tag, and Pi's release number stay in one series.

### Second pass, same Pi version

A philosophy pass rather than a version pass: audit the skill against its own
contract — let a user make their agent change, debug, and tune their own Pi —
and fill what the 1.0-era content never covered.

- Added a mechanism-selection table to `SKILL.md`: the user's goal → context
  file, system prompt, skill, prompt template, settings, keybindings or theme,
  extension, package, or an isolated experiment. Choosing the surface is the
  first decision, and the skill previously jumped straight to file paths.
- Added diagnosis triage for the "it doesn't work" requests the philosophy
  promises to serve: which layer failed (scope, trust, load, override) for
  settings, tools, resources, MCP, and models, plus `/debug` and `pi-debug.log`.
- Added a read-only configuration audit checklist: shadowed scopes, legacy keys,
  misplaced secrets, unreviewed executable input, cost and context pressure, and
  stale resumed-session state.
- Added context and system-prompt guidance for `AGENTS.md`,
  `AGENTS.override.md`, `SYSTEM.md`, and `APPEND_SYSTEM.md`, including the trust
  asymmetry between context files and project system-prompt files.
- Moved the release marker under `metadata`. A top-level `version` key is outside
  the Agent Skills frontmatter and fails skill-creator's `quick_validate.py`;
  Pi's loader tolerates it, portable consumers do not.
- Added routes that were missing entirely: non-interactive runs (`-p`,
  `--mode json`/`rpc`, `--export`, SDK), local llama.cpp models, Bash alias
  setup through `shellCommandPrefix`, and migration from another agent.

### Corrected

- `retry.provider.*` is nested under `retry` (`retry.provider.timeoutMs`,
  `maxRetries`, `maxRetryDelayMs`); the old flat `provider.*` names were wrong.
- `--tools` now accepts `+name`/`-name` modifiers, which the 1.0 version said it
  did not. Plain names still replace the selection.
- `models.json` `!command` values run at request time and are not cached, not
  "cached for the process" as previously written.
- `compaction.reserveTokens` only decides when compaction starts; since 1.4.0
  summary requests use the model's output limit, and `generateSummary()` ignores
  its `reserveTokens` argument.
- Theme facts: the theme schema moved to `https://pi.dev/schemas/theme.schema.json`,
  theme objects are strict, `theme` accepts a `"light/dark"` pair, and
  `--use-theme` picks a theme for one run.

### Added

- Built-in extension names (`builtin:mcp`, `builtin:llama.cpp`,
  `builtin:codemode`, `builtin:tool-search`) and how to disable or replace them.
- `$schema` support for settings, models, keybindings, and themes, plus the
  bundled copies in `<pi-package>/schemas/`.
- MCP: partial project overrides (`enabled`/`exposure`/`toolExposure` only),
  `autoEnableCodemode`, `type` field and the `codemode-deferred` alias,
  `toolExposure` pattern precedence, the three resource tools, the 20 KB result
  truncation, `mcp.log`, `--no-mcp`, `--tools 'mcp__server__*'`, and the 1.2+
  `resources: true` shape of `pi mcp list --json`.
- OAuth: `clientRegistration: "cimd"`, `callbackPort`/`callbackUrl`, `scope`,
  and the RFC 9728/8414/9207 checks.
- Codemode: `// @options:` as a first line only, output and store limits, the
  two-worker pool with `PI_CODEMODE_MAX_WORKERS` and the 60-second wait,
  `==> text N/M <==` output framing, and the `models.*` API.
- Models: `pi auth check|print-api-key|print-bearer-token`, the classifier
  provider matrix (including GPT-6 Luna's API-key-only rule), image models,
  `inputLimits`, `promptCache`/`cacheWarming`, and
  `samplingParamsByThinkingLevel`.
- Extensions: `exposure: "model-only"`, `namespace.aliases`, `reachesTools`,
  `prepareLoadout`, `registerToolRenderer`, `registerMcpServer`/
  `unregisterMcpServer`/`getMcpServers`, nested `ctx.executeTool()` ids,
  `resources_discover`, and the `before_agent_start` union on `messageType`.
- Trust details: `trust.json`, the `project_trust` extension event, and context
  files loading regardless of trust.
- Terminal and Windows: `%ProgramFiles(x86)%` bash lookup, the PowerShell
  discovery order, capability overrides (`terminal.*` and `PI_*`), OSC 7501
  program status, and the Windows/WSL key defaults.
- `sessionShareDestination`, `/import`, `/name`, and the session storage
  precedence order.

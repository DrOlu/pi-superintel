# Changelog

## [2.1.0] - 2026-03-24

### Fixed — All 18 Critical Issues from Analysis

#### Core Execution (Critical)
- **FIXED:** `executePlan()` `execute` case was a stub returning `"Executed: {task}"` — now has real domain-aware dispatch routing to AWS CLI, REST/GraphQL executors, browser automation, or research pipeline
- **FIXED:** `acquireCapabilities()` was fake — now actually runs `pi install npm:package` and checks exit code
- **FIXED:** `createSkill()` always returned `true` without writing files — now writes real `SKILL.md` to `~/.pi/agent/skills/name/`
- **FIXED:** `research()` returned hardcoded strings — now fetches live content from jina.ai, searches npm, caches results to disk
- **FIXED:** `/si-execute` command called `ctx.tools.call()` which doesn't exist — now calls `engine.executePlan()` directly (no more runtime crash)
- **FIXED:** `/si-autopilot` was cosmetic — now persists real state to `~/.superintel/autopilot.json`

#### Analysis Quality (Significant)
- **FIXED:** Complexity was based on string length (`< 50 chars = simple`) — now uses semantic signal counting (complexSignals/simpleSignals)
- **FIXED:** `TaskAnalysis.components` was always empty — now populated via 12 regex patterns
- **FIXED:** `TaskAnalysis.risks` was always empty — now populated with 6 risk patterns (production, migration, destructive ops, credentials, network exposure, elevated privileges)
- **FIXED:** `TaskAnalysis.estimatedSteps` was always 0 — now calculated from capability count and complexity level
- **FIXED:** `requiredCapabilities` had duplicates — now deduplicated with `[...new Set()]`

#### Learning & Persistence (Medium)
- **FIXED:** `successRate` field existed but was never written — now updated after each execution
- **FIXED:** `lastUsed` was only written in fake acquireCapabilities — now written after real execution
- **ADDED:** `logExecution()` — appends execution records to `~/.superintel/execution-log.json` (last 100)
- **FIXED:** Workspace was `process.cwd()/.superintel` (per-project) — now global `~/.superintel/`
- **FIXED:** `estimatedDuration` always returned `"varies"` — now returns real ranges (`< 1 min`, `1-5 min`, etc.)

#### Code Quality (Waste)
- **REMOVED:** 6 unused imports: `Container`, `Markdown`, `Spacer`, `Text` (pi-tui), `getMarkdownTheme`, `withFileMutationQueue`
- **REMOVED:** 4 unused constants: `SKILLS_REGISTRY_FILE`, `MAX_RESEARCH_ITERATIONS`, `CONFIDENCE_THRESHOLD`
- **FIXED:** Incorrect `pip install awscli` suggestion — now `brew install awscli` with macOS installer fallback

### Added
- `getAutopilot()` / `setAutopilot()` — real persisted autopilot state
- `logExecution()` — execution history with success/failure tracking
- `buildExecutionBrief()` — structured AI execution prompt with components and risks
- `formatResearchOutput()` — formatted research output helper
- `getAvailableCapabilities()` — filtered capability list
- Research: jina.ai web fetch + npm search + skill discovery + disk caching
- `analysis` parameter passed through to `executePlan` for domain dispatch

---

## [2.0.0] - 2026-03-23
Initial release with 80+ capability domains, API integration, browser automation, enterprise app support.

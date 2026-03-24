# Changelog

## [2.1.1] - 2026-03-24

### Fixed — TypeScript Parse & Type Errors

- **FIXED ParseError line 775:** Stray `}` left in `analyzeTask` from block replacement caused extension to fail loading entirely
- **FIXED:** 23 `onUpdate()` calls missing required `details: {}` field (pi TypeScript types require it)
- **FIXED:** `superintel_plan` optional `analysis` parameter used old `TaskAnalysis` shape — missing `task`, `estimatedSteps`, `risks` fields; updated schema + added default cast
- **FIXED:** `ctx.ui.notify(..., "success")` — pi only accepts `"error" | "info" | "warning"`; changed to `"info"`
- **FIXED:** `saveCapabilities` was `private` but called from outside the class in session cleanup; made public
- **FIXED:** `pi.on("session_end", ...)` — correct pi event name is `"session_shutdown"`

---

## [2.1.0] - 2026-03-24

### Fixed — All 18 Critical Issues from Code Review

- Real domain-aware execution dispatch in `executePlan()`
- `acquireCapabilities()` actually runs `pi install npm:package`
- `createSkill()` writes real SKILL.md to `~/.pi/agent/skills/`
- `research()` fetches live content via jina.ai + caches to disk
- `/si-execute` command crash fixed (removed `ctx.tools.call()`)
- `/si-autopilot` persists real state to `~/.superintel/autopilot.json`
- Complexity analysis: semantic signals, not string length
- `components`, `risks`, `estimatedSteps` populated
- `successRate` + `lastUsed` updated after execution
- Execution logged to `~/.superintel/execution-log.json`
- Workspace moved to global `~/.superintel/`
- 7 unused imports removed, 4 unused constants removed
- `pip install awscli` corrected to `brew install awscli`
- Capabilities deduplicated

---

## [2.0.0] - 2026-03-23

Initial release with 80+ capability domains, API integration, browser automation, enterprise app support.

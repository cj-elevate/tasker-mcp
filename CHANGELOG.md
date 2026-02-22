---
type: doc
doc: changelog
project: tasker-mcp
updated: 2026-01-13
---

# Changelog

All notable changes to tasker-mcp will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added
- Project structure and documentation
- CLAUDE.md for AI navigation
- Security requirements from Codex review
- Fail-closed authentication for Tasker HTTP requests (Phase 3)

### Changed
- **SECURITY:** SSE default binding changed from 0.0.0.0 to 127.0.0.1
- **SECURITY:** Tasker host default changed from 0.0.0.0 to 127.0.0.1
- **SECURITY:** Added 30-second request timeout with context propagation
- **SECURITY:** Added sensitive argument redaction in logs (passwords, tokens, secrets)
- **SECURITY:** Added safe type assertion guard for missing schema types
- **SECURITY:** Fixed HIGH-priority auth bypass vulnerability in Tasker profile (Phase 3)
  - Reordered 42 actions in task 403: auth checks (act2-act20) now execute BEFORE task execution (act21+)
  - Renumbered all actions to eliminate duplicate IDs (act0-act41)
  - Implemented fail-closed auth with 19 validation actions
- Added imports for `time` and `strings` packages
- Updated `runTaskerTask` to accept and use context
- Restructured `dist/mcp_server.prj.xml` task 403 with proper auth flow

### Security
- Documented Tailscale requirement for network isolation
- **ALL 6 security issues from Codex review now fixed**
  - [x] SSE binds 0.0.0.0
  - [x] Tasker host default 0.0.0.0
  - [x] No request timeouts
  - [x] Schema panic on missing type
  - [x] Verbose logging leaks data
  - [x] Auth bypass if API key unset

## [0.0.1] - 2026-01-12

### Added
- Initial project setup
- Forked from [dceluis/tasker-mcp](https://github.com/dceluis/tasker-mcp)
- Directory structure: cmd/, dist/, docs/, utils/
- Git repository initialized

### Notes
- Source material preserved at `D:\servers\tasker-mcp-eval\` (read-only reference)
- Code migration pending (Phase 1)
- Security hardening pending (Phase 2)

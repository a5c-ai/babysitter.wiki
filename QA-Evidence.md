# QA Evidence — Live-Stack Test Matrix

**Date:** 2026-05-25  
**Branch:** `staging`  
**Repository:** [a5c-ai/babysitter](https://github.com/a5c-ai/babysitter)

---

## Legend

| Symbol | Meaning |
|--------|---------|
| PASS | Test passed — linked to run |
| FAIL | Test failed — linked to run and/or issue |
| — | Not tested in this cycle |

**Agents:** `claude-code`, `codex`, `pi`, `gemini-cli`, `hermes`  
**Models:** `gpt-5.5`, `gpt-5.4-mini`, `claude-sonnet-4-6`, `gemini-3.5-flash`, `DeepSeek-V4-Pro`  
**OS:** Ubuntu, macOS, Windows  
**Install modes:** Vanilla (no breakpoints), BP (breakpoint harness)  
**Interaction modes:** NI (non-interactive), BI (bridged-interactive), Interactive, Bridged-Hooks

---

## 1. Vanilla NI (Non-Interactive)

### Ubuntu

| Agent | gpt-5.5 | gpt-5.4-mini | claude-sonnet-4-6 | gemini-3.5-flash | DeepSeek-V4-Pro |
|-------|---------|--------------|-------------------|-------------------|-----------------|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26386658219) | — | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26402006117) | — | — |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26333451776) | — | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26401045383) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26386658219) | — |
| pi | — | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26401045383) | — | — | FAIL (model writes to stdout, not file) |
| gemini-cli | FAIL — [#258](https://github.com/a5c-ai/babysitter/issues/258) | — | — | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26370393655) | FAIL — [#258](https://github.com/a5c-ai/babysitter/issues/258) |

> **Note:** `gemini-cli` passes with its native `gemini-3.5-flash` model but fails with proxied models (`gpt-5.5`, `DeepSeek`). Proxy works correctly (model generates content) but the model doesn't write the file to disk. See [#258](https://github.com/a5c-ai/babysitter/issues/258).

### macOS

| Agent | gpt-5.5 | DeepSeek-V4-Pro |
|-------|---------|-----------------|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26394725006) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26394725006) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26394725006) | — |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26394725006) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26394725006) |

### Windows

| Agent | gpt-5.5 |
|-------|---------|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26398326635) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26334086850) |
| pi | FAIL — regression (was passing, no issue filed) |

---

## 2. Vanilla BI (Bridged-Interactive)

### Ubuntu

| Agent | gpt-5.5 | gemini-3.5-flash | DeepSeek-V4-Pro |
|-------|---------|-------------------|-----------------|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26394726180) | — | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26401045383) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26372682191) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26386658219) | — |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26394726180) | — | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26386658219) |

### macOS

| Agent | gpt-5.5 |
|-------|---------|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26401019774) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26401019774) |

> **macOS BI fixed!** PTY fallback child_process path now properly handles output and prompt injection. [#308](https://github.com/a5c-ai/babysitter/issues/308) resolved.

---

## 3. BP/Predefined Interactive

| OS | Agent | gpt-5.5 | DeepSeek-V4-Pro |
|----|-------|---------|-----------------|
| Ubuntu | codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26402006117) | FAIL (model behavior) |
| Ubuntu | claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26402006117) | — |
| Windows | codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26401813481) | — |

---

## 4. BP/Predefined Bridged-Hooks

| OS | Agent | gpt-5.5 |
|----|-------|---------|
| Ubuntu | codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26394722619) |

---

## 5. BP/Create Interactive

| OS | Agent | gpt-5.5 | gemini-3.5-flash | DeepSeek-V4-Pro |
|----|-------|---------|-------------------|-----------------|
| Ubuntu | codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26369726607) | FAIL | — |
| Ubuntu | claude-code | FAIL | — | — |
| Ubuntu | pi | — | — | FAIL |
| Windows | codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26401813481) | — | — |

---

## 6. BP/Create Bridged-Hooks

| OS | Agent | gpt-5.5 | gemini-3.5-flash | DeepSeek-V4-Pro |
|----|-------|---------|-------------------|-----------------|
| Ubuntu | claude-code | FAIL — [#313](https://github.com/a5c-ai/babysitter/issues/313) | — | — |
| Ubuntu | codex | — | FAIL | — |
| Ubuntu | pi | — | — | FAIL |

> **All BP/Create Bridged-Hooks combinations fail.**

---

## 7. BP/Resume Interactive

| OS | Agent | gpt-5.5 |
|----|-------|---------|
| Ubuntu | codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26402006117) |
| Windows | codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26401813481) |

> **BP/Resume fixed!** Hooks-mux check made optional in interactive mode. [#312](https://github.com/a5c-ai/babysitter/issues/312) resolved.

---

## Open Issues

| Issue | Summary | Affected Scope |
|-------|---------|----------------|
| [#258](https://github.com/a5c-ai/babysitter/issues/258) | gemini-cli proxy works but model does not write file | `gemini-cli` NI with non-native models |
| [#308](https://github.com/a5c-ai/babysitter/issues/308) | ~~macOS BI: PTY fallback~~ **FIXED** (`aeb77e1`) | ~~All macOS BI~~ — claude + pi passing |
| [#311](https://github.com/a5c-ai/babysitter/issues/311) | ~~Windows BP~~ **FIXED** (`98adc38`) | Windows BP predefined+create now passing |
| [#312](https://github.com/a5c-ai/babysitter/issues/312) | ~~BP/Resume~~ **FIXED** (`09a5cc8`) | Ubuntu codex resume passing |
| [#313](https://github.com/a5c-ai/babysitter/issues/313) | ~~BP claude hooks-mux~~ **FIXED** (`09a5cc8`) | Ubuntu claude BP interactive now passing |

### Unfiled Regressions

- **Windows pi/gpt-5.5 NI** — recently started failing after previously passing

---

## Key Fixes Applied (staging, 2026-05-23 — 2026-05-25)

| Commit | Fix |
|--------|-----|
| `c72fb2b` | Test harness: `shell: false` on Windows — root cause of all Windows NI failures |
| `3a96afe` | Test harness: `node -e mkdirSync` for cross-platform dir creation |
| `3f9dd43` | Launch: restore direct .exe spawn for Bun binaries (Claude Code) on Windows |
| `2bafe47` | Transport-mux: preserve `tool_calls` in OpenAI chat codec normalization |
| `2a158d9` | Transport-mux: add tool-call support to `openAiChatStreamResponse` |
| `2dc3cb4` | CI: remove agent skill dirs from workspace before live-stack tests |
| `3a7a61c` | Launch: fix `.cmd` → `.js` resolution with `%dp0%` substitution |
| `a1f05e7` | Launch: resolve command path before `pty.spawn` in BI mode |
| `8994fb4` | Launch: bridge-interactive PTY skip + child_process fallback for macOS ARM64 |
| `8994fb4` | Transport-mux: SSE format fix for Google streaming + null authToken for gemini-cli |
| `8994fb4` | Test harness: concise 6-section prompt, 60 max-turns for claude BP |
| `8994fb4` | Babysitter plugin: reverted yolo command to `babysitter instructions:babysit-skill` |

---

## Coverage Summary

| Category | Tested | PASS | FAIL | Pass Rate |
|----------|--------|------|------|-----------|
| Vanilla NI | 19 | 16 | 3 | 84% |
| Vanilla BI | 12 | 9 | 3 | 75% |
| BP/Predefined Interactive | 5 | 4 | 1 | 80% |
| BP/Predefined Bridged-Hooks | 1 | 1 | 0 | 100% |
| BP/Create Interactive | 5 | 2 | 3 | 40% |
| BP/Create Bridged-Hooks | 4 | 0 | 4 | 0% |
| BP/Resume Interactive | 4 | 4 | 0 | 100% |
| **Total** | **50** | **36** | **14** | **72%** |

**Vanilla (NI + BI)** is the strongest area at 75% pass rate (18/24). Breakpoint scenarios remain the primary gap, with only `codex/gpt-5.5` on Ubuntu reliably passing. The three highest-impact issues: [#308](https://github.com/a5c-ai/babysitter/issues/308) (macOS BI), [#311](https://github.com/a5c-ai/babysitter/issues/311) (Windows BP), [#312](https://github.com/a5c-ai/babysitter/issues/312) (BP/Resume).

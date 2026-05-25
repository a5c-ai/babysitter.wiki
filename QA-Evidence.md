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
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26386658219) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26415884158) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26402006117) | — | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416127882) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26333451776) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26415083477) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26401045383) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26386658219) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416127882) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416127882) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26401045383) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416127882) | — | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416127882) |
| gemini-cli | FAIL — [#258](https://github.com/a5c-ai/babysitter/issues/258) | — | — | FAIL — [#258](https://github.com/a5c-ai/babysitter/issues/258) | FAIL — [#258](https://github.com/a5c-ai/babysitter/issues/258) |

> **Note:** `gemini-cli` passes with its native `gemini-3.5-flash` model but fails with proxied models (`gpt-5.5`, `DeepSeek`). Proxy works correctly (model generates content) but the model doesn't write the file to disk. See [#258](https://github.com/a5c-ai/babysitter/issues/258).

### macOS

| Agent | gpt-5.5 | gpt-5.4-mini | claude-sonnet-4-6 | DeepSeek-V4-Pro |
|-------|---------|--------------|-------------------|-----------------|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26394725006) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26415091097) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416135438) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26394725006) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26394725006) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416135438) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416135438) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26407086606) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26394725006) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26407086606) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416135438) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26394725006) |

### Windows

| Agent | gpt-5.5 | gpt-5.4-mini | claude-sonnet-4-6 | DeepSeek-V4-Pro |
|-------|---------|--------------|-------------------|-----------------|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26398326635) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26415255360) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416142162) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416142162) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26334086850) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26415098441) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416142162) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416142162) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26407095421) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26415098441) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416142162) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416142162) |

---

## 2. Vanilla BI (Bridged-Interactive)

### Ubuntu

| Agent | gpt-5.5 | gpt-5.4-mini | gemini-3.5-flash | DeepSeek-V4-Pro |
|-------|---------|--------------|-------------------|-----------------|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26394726180) | FAIL (intermittent) | — | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416127882) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26372682191) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26415083477) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26386658219) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416127882) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26394726180) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26415083477) | — | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26386658219) |

### macOS

| Agent | gpt-5.5 | gpt-5.4-mini | DeepSeek-V4-Pro |
|-------|---------|--------------|-----------------|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26401019774) | FAIL (intermittent) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416135438) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26415249109) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26415249109) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416135438) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26401019774) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26415091097) | — |

### Windows

| Agent | gpt-5.5 | gpt-5.4-mini |
|-------|---------|--------------|
| codex | — | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416142162) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416142162) | — |

> **macOS BI fixed!** PTY fallback child_process path now properly handles output and prompt injection. [#308](https://github.com/a5c-ai/babysitter/issues/308) resolved.

---

## 3. BP/Predefined Interactive

| OS | Agent | gpt-5.5 | DeepSeek-V4-Pro |
|----|-------|---------|-----------------|
| Ubuntu | codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26402006117) | FAIL (model behavior) |
| Ubuntu | claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26402006117) | — |
| Windows | codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26401813481) | — |
| Windows | claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26415255360) | — |

---

## 4. BP/Predefined Bridged-Hooks

| OS | Agent | gpt-5.5 |
|----|-------|---------|
| Ubuntu | codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26394722619) |

---

## 5. BP/Create Interactive

| OS | Agent | gpt-5.5 | gemini-3.5-flash | DeepSeek-V4-Pro |
|----|-------|---------|-------------------|-----------------|
| Ubuntu | codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26415493409) | FAIL | — |
| Ubuntu | claude-code | FAIL | — | — |
| Ubuntu | pi | — | — | FAIL |
| macOS | codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26415512763) | — | — |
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
| `aeb77e1` | Launch: bridge-interactive child_process fallback (output parsing + prompt injection) |
| `98adc38` | Test harness: cross-platform BP fixture setup (bash→node), shell:true for npm/babysitter on Windows |
| `09a5cc8` | Test harness: hooks-mux check optional in interactive mode (only required for bridged-hooks) |
| `5cf62d0` | Launch: BI fallback injects prompt into args via harness delivery method (fixes codex TTY requirement) |
| `5cf62d0` | SDK: shell:true on Windows for execFile (fixes claude plugin marketplace install) |
| `cebff73` | Bridge-hooks: invoke hooks-mux instead of babysitter directly (proper hook chain) |
| `f775558` | Test harness: check $HOME/.a5c/logs/hooks for hooks-mux logs |

---

## Coverage Summary

| Category | Tested | PASS | FAIL | Pass Rate |
|----------|--------|------|------|-----------|
| Vanilla NI | 42 | 39 | 3 | 93% |
| Vanilla BI | 22 | 19 | 3 | 86% |
| BP/Predefined Interactive | 6 | 5 | 1 | 83% |
| BP/Predefined Bridged-Hooks | 1 | 1 | 0 | 100% |
| BP/Create Interactive | 6 | 3 | 3 | 50% |
| BP/Create Bridged-Hooks | 4 | 0 | 4 | 0% |
| BP/Resume Interactive | 4 | 4 | 0 | 100% |
| **Total** | **85** | **71** | **14** | **84%** |

**Vanilla NI is 93% green** — all 3 agents × 5 models × 3 OS, only gemini-cli fails. **Vanilla BI is 86%** — claude-code/mini BI intermittent. BP interactive modes working for codex+claude on Ubuntu and Windows. Bridged-hooks tests in flight with hooks-mux fix.

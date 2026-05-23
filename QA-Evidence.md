# QA Evidence — Live Stack Test Matrix

Last updated: 2026-05-23

## Vanilla Non-Interactive (NI)

### gpt-5.5 (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26333451776/job/77523436097) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26333849797/job/77524432950) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26334086850/job/77525255738) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26333451776/job/77523436106) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26333849797/job/77524432955) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26334086850/job/77525255739) |

### gemini-3.5-flash (Google)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| codex | — | — | — |

### Kimi-K2.6 (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| pi | — | — | — |

## Vanilla Bridged-Interactive (BI)

### gpt-5.5 (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26334429924/job/77525908934) | pending | pending |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26334429924/job/77525908940) | pending | pending |

## BP/Predefined

Not yet tested in this cycle.

## BP/Create

Not yet tested in this cycle.

## BP/Resume

Not yet tested in this cycle.

---

## Key Fixes Applied (staging branch, 2026-05-23)

| Commit | Fix |
|---|---|
| `c72fb2b` | Test harness: `shell: false` on Windows (root cause of all Windows failures) |
| `3a96afe` | Test harness: `node -e mkdirSync` for cross-platform dir creation |
| `3f9dd43` | Launch: restore direct .exe spawn for Bun binaries on Windows |
| `2bafe47` | Transport-mux: preserve tool_calls in OpenAI chat codec normalization |
| `2a158d9` | Transport-mux: add tool-call support to openAiChatStreamResponse |
| `2dc3cb4` | CI: remove agent skill dirs from workspace before live-stack tests |
| `3a7a61c` | Launch: fix .cmd-to-.js resolution with %dp0% substitution |
| `a1f05e7` | Launch: resolve command path before pty.spawn in BI mode |

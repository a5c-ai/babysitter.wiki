# QA Evidence — Live Stack Test Matrix

Last updated: 2026-06-20

> **#936 RESOLVED (2026-06-11).** genty live-stack is fixed at the root across 5 layers: (1) real tool-calling wired into genty-core (`58cc4cc27`), (2) the "Effect failed" JSON-parse spin on the in-process orchestration path (`aa5637b12`+`a39848b6b`), (3) agent non-convergence + the decisive toolless-delegated-worker bug, found via a local Azure repro (`33a59a10e`), (4)/(5) the run now anchors on `<workspace>/.a5c/runs` so completion-proof is discoverable — the genty CLI was eagerly defaulting the runs dir to global, defeating the workspace anchor (`270de90c3`+`fe1aa68f8`). **genty · vanilla NI · gpt-5.5 GREEN on all 3 OSes** ([Ubuntu](https://github.com/a5c-ai/babysitter/actions/runs/27366900253) / [macOS](https://github.com/a5c-ai/babysitter/actions/runs/27372411571) / [Windows](https://github.com/a5c-ai/babysitter/actions/runs/27372413000); all 7 checks pass). Dispatched the other 5 NI models (gpt-5.4-mini, sonnet, gemini-3.5-flash, gemini-3.1-pro, DeepSeek) across all 3 OSes — they all FAIL on the **`file-creation`** check ONLY (orchestration is fine: run-completion + completion-proof + tool-calling all pass; the model emits the content as ~12k-char text but never writes the target file). That is a model-adherence gap, NOT #936 → tracked in [#956](https://github.com/a5c-ai/babysitter/issues/956). genty BI/BP/interactive cells not yet dispatched.
>
> **Relabel (2026-06-13):** all 114 stale `SKIPPED [#936]` genty cells were re-marked `— (#936 fixed; redispatch)` — #936 is **closed**, so they are no longer blocked by an open bug, just not-yet-redispatched. Expectation on redispatch: **gpt-5.5 cells pass**; **weak-model NI cells are capped by [#956](https://github.com/a5c-ai/babysitter/issues/956)** (file-creation/journal-events ceiling); genty BI/BP-mode cells use a different path (`genty call --process`) and are unverified. Cells are flipped to PASS only on a real passing run, never inferred.
>
> **Relabel (2026-06-16):** the 41 hermes-Windows `SKIPPED [#468]` cells were re-pointed to **[#856](https://github.com/a5c-ai/babysitter/issues/856)** — #468 (the cross-platform `-z` headless 0-output bug) is **closed/fixed** (hermes passes on Ubuntu/macOS), but hermes-**Windows** is genuinely blocked by the OPEN #856: hermes accepts prompts only via stdin and Windows prompt_toolkit needs a real console → ConPTY (>60 min overhead) or stdin never arrives. So these cells stay SKIPPED, now against the correct open root cause. Fix needs an upstream hermes `--prompt`/headless mode (or accept the skip, like cursor/copilot).
>
> Verified 2026-06-10 via [run 27259214362](https://github.com/a5c-ai/babysitter/actions/runs/27259214362) (complete): 12 PASS / 11 FAIL. One regression: Vanilla NI · DeepSeek-V4-Pro · pi · Ubuntu flipped PASS→FAIL — reproducible (failed 2×, ~3 min; SIGTERM/timeout with tool calls returning "(no output)"; NI-mode-specific, BI passes) → tracked in [#954](https://github.com/a5c-ai/babysitter/issues/954). All other failures were known-skipped genty (#936) / antigravity (#945). The late-finishing PASS cells (hermes/gpt-5.5 + pi/DeepSeek-V4-Pro, bp/create interactive) are untracked combos (matrix tracks hermes+DeepSeek for BP/Create; hermes Windows SKIPs are #856 ConPTY) — no cell change. Credit cells await Anthropic billing (#485).

Legend: PASS = link to job, — = not yet tested

> **Published live-stack GREEN (2026-06-20).** The matrix below tracks the **source-build** workflow (`live-stack.yml`). Separately, the **published** workflow (`live-stack-published.yml`) — which installs the real npm-published packages + documented marketplace plugin — is now fully green for the gpt-5.5 vanilla-NI lanes on Ubuntu ([run 27870032695](https://github.com/a5c-ai/babysitter/actions/runs/27870032695), all jobs success): **claude-code · codex · pi** Published vanilla-NI PASS, plus **Documented Install (claude-code + codex)** PASS (the #960 documented `plugin marketplace add … @staging` install + hook-load). Root-cause fixes landed this round:
> - **#960** native plugin install — removed a fabricated `BeforePromptBuild` claude hook key that broke hook load (`066218fc5`); claude `@<channel>` ref + codex `url`-source schema. documented_install verifies it every run.
> - **claude harness-CLI install** flaky (~3/4 red) — `@anthropic-ai/claude-code` postinstall `spawn sh ENOENT` → half-installed → launch fails. Fix: `NPM_CONFIG_SCRIPT_SHELL=/bin/bash` + guaranteed system PATH for the install subprocess (`d4df91fc7`), plus install-resilience + non-fatal-install + install-check-trusts-model-reached.
> - **pi harness-CLI install** — catalog node `pi:0-78-1` mis-set to `install:github-release` (empty target); corrected to `install:npm` + `@earendil-works/pi-coding-agent` (`260347880`).
> - **CI signal** — empty interactive/BP matrices now skip instead of failing the run (`b362bbfbd`).
> Broader published lanes (2026-06-20) surfaced — and then **FIXED** — two separate, pre-existing blockers (not the harness-CLI install): (a) **macOS** — every job died at vitest startup with `Cannot find module '@rolldown/binding-darwin-arm64'` (vitest-4 rolldown native binding skipped by npm optional-deps bug [#4828](https://github.com/npm/cli/issues/4828)); fix installs the per-runner rolldown binding explicitly in both deps steps (`9398fe082`) → **macOS now fully GREEN** ([run 27881427274](https://github.com/a5c-ai/babysitter/actions/runs/27881427274): documented_install claude+codex + vanilla claude/codex/pi all pass). (b) **BP/predefined claude-code interactive (Ubuntu)** — `babysitter harness:install-plugin` died with `spawn babysitter ENOENT` because the BP setup re-installed babysitter-sdk from LOCAL unbuilt source, clobbering the global `babysitter` bin with a dangling dist/ symlink; fix gates local-source installs behind `LIVE_STACK_PUBLISHED_PACKAGES` so the published globals are used (`e9f6595c4`) → **BP claude lane now GREEN** ([run 27881158028](https://github.com/a5c-ai/babysitter/actions/runs/27881158028)), making it a genuine published-package runtime test of the plugin (not the prior local-source false-confidence path).
>
> **Windows (2026-06-20):** the published CLIs (`claude`/`codex`/`adapters`) are `.cmd` shims the child-process spawner couldn't resolve without a shell → every Windows job died `spawn <cmd> ENOENT`. Fix routes them through a shell on Windows (`279628ee5`). Result ([run 27882765161](https://github.com/a5c-ai/babysitter/actions/runs/27882765161)): **Windows documented_install (claude+codex) now GREEN** — so the #960 documented install is validated on all 3 OSes. Windows **vanilla** lanes initially failed `file-creation` only (single turn, proxy=1) — root-caused (#996) to a prompt-delivery regression: `shell:true` passes args UNQUOTED to cmd.exe, splitting `--prompt "Write about Homer's Odyssey …"` at the first space so the agent saw only "Write". Fix routes `.cmd` shims via `cmd.exe /d /s /c` with shell:false (`335a7cc7d`). Result ([run 27893680969](https://github.com/a5c-ai/babysitter/actions/runs/27893680969)): **Windows fully GREEN** — documented_install (claude+codex) + vanilla (claude/codex/pi). **#996 closed.** The published live-stack is now GREEN on all three OSes (Ubuntu/macOS/Windows).
>
> **Broader modes/models (2026-06-23):** with the above fixes in place, dispatched the previously-untested dimensions:
> - **BP cross-OS** — claude BP/predefined interactive GREEN on **macOS** ([run 28015137339](https://github.com/a5c-ai/babysitter/actions/runs/28015137339)) and **Windows** ([run 28015147721](https://github.com/a5c-ai/babysitter/actions/runs/28015147721)) (Ubuntu BP already green) — BP works on all 3 OSes.
> - **Bridge modes** — claude `bridged-interactive` (vanilla) AND `bridged-hooks` (BP) both GREEN on Ubuntu ([run 28015157950](https://github.com/a5c-ai/babysitter/actions/runs/28015157950)). The install/spawn/prompt fixes unblocked the bridge modes that previously "failed widely."
> - **Weak model (gpt-5.4-mini)** vanilla NI ([run 28015167975](https://github.com/a5c-ai/babysitter/actions/runs/28015167975)): **claude PASS**; **codex + pi FAIL** but at the MODEL layer, not infra — install/launch/proxy all ✓, pi produced 14k chars then skipped the file write (`file-creation ✗`), codex launch produced no valid artifact. This is the [#956](https://github.com/a5c-ai/babysitter/issues/956) weak-model file-creation ceiling generalizing beyond genty (claude passing the identical path proves the infra is sound). Not an install/spawn bug.

## Vanilla Non-Interactive (NI)

### gpt-5.5 (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26333451776/job/77523436097) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26333849797/job/77524432950) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26334086850/job/77525255738) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26333451776/job/77523436106) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26394725006) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26334086850/job/77525255739) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26340643601/job/77542169935) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26341048134/job/77543246055) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26341048754/job/77543474688) |
| gemini-cli | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26470394945) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26494309394) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26494318144) |
| hermes | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26674992430) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26680636017) | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26343535268/job/77550029456) |
| genty | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27366900253) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27372411571) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27372413000) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | FAIL |

### gpt-5.4-mini (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26415884158) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26337384242/job/77533495677) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26415255360) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26415083477) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26335674813/job/77529200017) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26415098441) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26525391595) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26525404751) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26415098441) |
| gemini-cli | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26620881590) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26621112144) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26621113804) |
| hermes | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26675176896) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26680636017) | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27372409793) [#956](https://github.com/a5c-ai/babysitter/issues/956) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27372411571) [#956](https://github.com/a5c-ai/babysitter/issues/956) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27372413000) [#956](https://github.com/a5c-ai/babysitter/issues/956) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | FAIL | --- | --- |

### claude-sonnet-4-6 (Anthropic)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26402006117) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416135438) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416142162) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26401045383) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416135438) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416142162) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416127882) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416135438) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416142162) |
| gemini-cli | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26620881590) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26621112144) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26620882541) |
| hermes | BLOCKED (credits) [#485](https://github.com/a5c-ai/babysitter/issues/485) | --- | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27372409793) [#956](https://github.com/a5c-ai/babysitter/issues/956) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27372411571) [#956](https://github.com/a5c-ai/babysitter/issues/956) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27372413000) [#956](https://github.com/a5c-ai/babysitter/issues/956) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26704626500) | --- | --- |

### gemini-3.5-flash (Google)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26335662687/job/77529071695) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26525332076) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26337873573/job/77534984488) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26333082111/job/77522487510) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26336799029/job/77532033932) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26336804049/job/77532214185) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26525316415) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26342623373/job/77547507613) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26342623823/job/77547644626) |
| gemini-cli | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26470394945) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26470409411) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26415529439) |
| hermes | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26680636463) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26687306207) | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27372409793) [#956](https://github.com/a5c-ai/babysitter/issues/956) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27372411571) [#956](https://github.com/a5c-ai/babysitter/issues/956) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27372413000) [#956](https://github.com/a5c-ai/babysitter/issues/956) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | FAIL |


### gemini-3.1-pro-preview (Google)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27002776208/job/79688717273) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27002777582/job/79688991745) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27002778755/job/79689754192) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27002776208/job/79688717280) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27002777582/job/79688991750) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27002778755/job/79689754202) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27033959386/job/79796387393) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27002777582/job/79688991729) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27002778755/job/79689754288) |
| gemini-cli | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27002776208/job/79688717275) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27002777582/job/79688991751) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27002778755/job/79689754218) |
| hermes | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27002776208/job/79688717291) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27002777582/job/79688991755) | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27372409793) [#956](https://github.com/a5c-ai/babysitter/issues/956) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27372411571) [#956](https://github.com/a5c-ai/babysitter/issues/956) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27372413000) [#956](https://github.com/a5c-ai/babysitter/issues/956) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | --- | --- | --- |
| copilot-cli | --- | --- | --- |
| opencode | --- | --- | --- |

### DeepSeek-V4-Pro (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416127882) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26339135449/job/77538154566) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416142162) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416127882) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26525404751) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416142162) |
| pi | MODEL-FLAKY [#954](https://github.com/a5c-ai/babysitter/issues/954) — DeepSeek empty-turn after tool result; transport/codec proven sound (gpt-5.5 100% same path); passes macOS/Windows | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26341048134/job/77543246063) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416142162) |
| gemini-cli | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26472067182) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26494309394) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26494318144) |
| hermes | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26675176896) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26680636017) | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26523764098) |
| genty | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27372409793) [#956](https://github.com/a5c-ai/babysitter/issues/956) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27372411571) [#956](https://github.com/a5c-ai/babysitter/issues/956) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27372413000) [#956](https://github.com/a5c-ai/babysitter/issues/956) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26704626500) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26704631045) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26704631790) |

## Vanilla Bridged-Interactive (BI)

### gpt-5.5 (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26334429924/job/77525908934) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26401019774) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26335358535/job/77528523795) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26334429924/job/77525908940) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26415249109) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26335358535/job/77528523798) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26336788465/job/77532025378) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26401019774) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26525345591) |
| gemini-cli | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26627547476) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26494309394) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26627553011) |
| hermes | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26686510065) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26686531005) | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587720892) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587722907) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587724972) |
| opencode | --- | --- | FAIL |

### gpt-5.4-mini (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26553476978) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26433326230) | --- |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26415083477) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26415249109) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26525418189) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26415083477) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26415091097) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26525345591) |
| gemini-cli | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26632451080) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26705152615) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26632452229) |
| hermes | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26686510065) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26687306207) | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | --- |

### claude-sonnet-4-6 (Anthropic)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26335669641/job/77529093157) | BLOCKED (credits) [#485](https://github.com/a5c-ai/babysitter/issues/485) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26368366370/job/77616497766) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26717599980) | BLOCKED (credits) [#485](https://github.com/a5c-ai/babysitter/issues/485) | --- |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26343438317/job/77549532689) | BLOCKED (credits) [#485](https://github.com/a5c-ai/babysitter/issues/485) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26368366370/job/77616497760) |
| gemini-cli | BLOCKED (credits) [#485](https://github.com/a5c-ai/babysitter/issues/485) | --- | --- |
| hermes | BLOCKED (credits) [#485](https://github.com/a5c-ai/babysitter/issues/485) | --- | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | BLOCKED (credits) [#485](https://github.com/a5c-ai/babysitter/issues/485) | --- | --- |

### gemini-3.5-flash (Google)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26525391595) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26525404751) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26525418189) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26556074722) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26525404751) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26368366370/job/77616497761) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26556074722) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26525404751) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26525418189) |
| gemini-cli | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26627547476) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26471087782) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26627553011) |
| hermes | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26686510065) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26687306207) | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | --- |


### gemini-3.1-pro-preview (Google)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27058420166/job/79867956159) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27101588258/job/79984454322) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27101589312/job/79985179226) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27058420166/job/79867956148) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27101588258/job/79984454319) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27101589312/job/79985179227) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27058420166/job/79867956146) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27101588258/job/79984454321) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27101589312/job/79985179219) |
| gemini-cli | --- | --- | --- |
| hermes | --- | --- | --- |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | --- | --- | --- |
| copilot-cli | --- | --- | --- |
| opencode | --- | --- | --- |

### DeepSeek-V4-Pro (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416127882) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26525332076) | --- |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416127882) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26416135438) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26525345591) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26433319946) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26525404751) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26523764098) |
| gemini-cli | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26628264878) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26523749992) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26628256847) |
| hermes | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26686510065) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26687306207) | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) — FAIL |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26704626500) | --- | --- |

## BP/Predefined — Interactive

### gpt-5.5 (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26402006117) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26563884241) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26415255360) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26657350977) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26657361727) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26401813481) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26528968037) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26433326230) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26433332150) |
| gemini-cli | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27124750166/job/80053722237) | --- | --- |
| hermes | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26680919757) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26687313819) | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27124750166/job/80053722224) | --- | --- |

### gpt-5.4-mini (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27124697623/job/80053584217) | --- | --- |
| codex | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27124697623/job/80053584175) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27281003740) | --- |
| pi | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27124697623/job/80053584162) | --- | --- |
| gemini-cli | FAIL | --- | --- |
| hermes | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27124697623/job/80053584201) | --- | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | FAIL | --- | --- |

### claude-sonnet-4-6 (Anthropic)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26717599980) | --- | --- |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26720029150) | --- | --- |
| pi | BLOCKED (credits) [#485](https://github.com/a5c-ai/babysitter/issues/485) | --- | --- |
| gemini-cli | --- | --- | --- |
| hermes | BLOCKED (credits) [#485](https://github.com/a5c-ai/babysitter/issues/485) | --- | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | --- |

### gemini-3.5-flash (Google)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26625154550) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26556078703) | --- |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27124751684/job/80053765007) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26633029585) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26633035165) |
| pi | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27124751684/job/80053765027) | --- | --- |
| gemini-cli | --- | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27281003740) | --- |
| hermes | --- | --- | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | --- |


### gemini-3.1-pro-preview (Google)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27101590774/job/79984548505) | --- | --- |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27101590774/job/79984548516) | --- | --- |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27002802642/job/79689001833) | --- | --- |
| gemini-cli | --- | --- | --- |
| hermes | --- | --- | --- |
| cursor-cli | --- | --- | --- |
| copilot-cli | --- | --- | --- |
| opencode | --- | --- | --- |

### DeepSeek-V4-Pro (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26556899373) | --- | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26560617070) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27124751684/job/80053764983) | --- | --- |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26691420591) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27281003740) | --- |
| gemini-cli | --- | --- | --- |
| hermes | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26690175863) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26691846406) | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | --- |

## BP/Predefined — Bridged-Hooks

### gpt-5.5 (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26557888546) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26557892783) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26557897354) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26658254651) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26658274675) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26585131497) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26553082216) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26555490337) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26555491265) |
| gemini-cli | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27124750166/job/80053722149) | --- | --- |
| hermes | --- | --- | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27124750166/job/80053722186) | --- | --- |

### gpt-5.4-mini (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27118331741/job/80030403587) | --- | --- |
| codex | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27118331741/job/80030403569) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27281003740) | --- |
| pi | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27118331741/job/80030403578) | --- | --- |
| gemini-cli | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27118331741/job/80030403596) | --- | --- |
| hermes | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27118331741/job/80030403572) | --- | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | --- |

### claude-sonnet-4-6 (Anthropic)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | BLOCKED (credits) [#485](https://github.com/a5c-ai/babysitter/issues/485) | --- | --- |
| codex | BLOCKED (credits) [#485](https://github.com/a5c-ai/babysitter/issues/485) | --- | --- |
| pi | BLOCKED (credits) [#485](https://github.com/a5c-ai/babysitter/issues/485) | --- | --- |
| gemini-cli | --- | --- | --- |
| hermes | BLOCKED (credits) [#485](https://github.com/a5c-ai/babysitter/issues/485) | --- | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | --- |

### gemini-3.5-flash (Google)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26563877980) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26636245049) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26563890174) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26631940373) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26633029585) | --- |
| pi | --- | --- | --- |
| gemini-cli | --- | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27281003740) | --- |
| hermes | --- | --- | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | --- |


### gemini-3.1-pro-preview (Google)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | --- | --- | --- |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27117211945/job/80028334853) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27281003740) | --- |
| pi | --- | --- | --- |
| gemini-cli | --- | --- | --- |
| hermes | --- | --- | --- |
| cursor-cli | --- | --- | --- |
| copilot-cli | --- | --- | --- |
| opencode | --- | --- | --- |

### DeepSeek-V4-Pro (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | --- | --- | --- |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26368525486/job/77616629960) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27281003740) | --- |
| pi | --- | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26557892783) | --- |
| gemini-cli | --- | --- | --- |
| hermes | --- | --- | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | --- |

## BP/Create — Interactive

### gpt-5.5 (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26566129598) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26590009942) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26590009942) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26657350977) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26657361727) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26401813481) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27060340429/job/79873024466) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27060340428/job/79873128688) | --- |
| gemini-cli | --- | --- | --- |
| hermes | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27060340429/job/79873024459) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27060340428/job/79873128701) | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | --- |

### gpt-5.4-mini (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27118341954/job/80030420888) | --- | --- |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27118341954/job/80030420899) | --- | --- |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27118341954/job/80030420882) | --- | --- |
| gemini-cli | --- | --- | --- |
| hermes | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27118341954/job/80030420893) | --- | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | --- |

### claude-sonnet-4-6 (Anthropic)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | BLOCKED (credits) [#485](https://github.com/a5c-ai/babysitter/issues/485) | --- | --- |
| codex | BLOCKED (credits) [#485](https://github.com/a5c-ai/babysitter/issues/485) | --- | --- |
| pi | BLOCKED (credits) [#485](https://github.com/a5c-ai/babysitter/issues/485) | --- | --- |
| gemini-cli | --- | --- | --- |
| hermes | BLOCKED (credits) [#485](https://github.com/a5c-ai/babysitter/issues/485) | --- | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | --- |

### gemini-3.5-flash (Google)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27124753144/job/80053743132) | --- | --- |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27124753144/job/80053743141) | --- | --- |
| pi | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27124753144/job/80053743145) | --- | --- |
| gemini-cli | --- | --- | --- |
| hermes | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27124753144/job/80053743120) | --- | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | --- |


### gemini-3.1-pro-preview (Google)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27060325048/job/79872986170) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27060325673/job/79872989785) | --- |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27060325048/job/79872986169) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27060325673/job/79872989788) | --- |
| pi | --- | --- | --- |
| gemini-cli | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27060325048/job/79872986175) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27060325673/job/79872989799) | --- |
| hermes | --- | --- | --- |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | --- | --- | --- |
| copilot-cli | --- | --- | --- |
| opencode | --- | --- | --- |

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27060333175/job/79873064185) | --- | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26563890174) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26567684681) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26570195557) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26570196882) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27060333175/job/79873064194) | --- | --- |
| gemini-cli | --- | --- | --- |
| hermes | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27060333175/job/79873064183) | --- | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | --- |

## BP/Create — Bridged-Hooks

### gpt-5.5 (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26532034118) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26590009942) | --- |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26343601567/job/77549975465) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26590009942) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26590009942) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26566129598) | --- | --- |
| gemini-cli | --- | --- | --- |
| hermes | --- | --- | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | --- |

### gpt-5.4-mini (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27124701276/job/80053674466) | --- | --- |
| codex | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27124701276/job/80053674470) | --- | --- |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27124701276/job/80053674467) | --- | --- |
| gemini-cli | --- | --- | --- |
| hermes | --- | --- | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | --- |

### claude-sonnet-4-6 (Anthropic)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | BLOCKED (credits) [#485](https://github.com/a5c-ai/babysitter/issues/485) | --- | --- |
| codex | BLOCKED (credits) [#485](https://github.com/a5c-ai/babysitter/issues/485) | --- | --- |
| pi | BLOCKED (credits) [#485](https://github.com/a5c-ai/babysitter/issues/485) | --- | --- |
| gemini-cli | --- | --- | --- |
| hermes | --- | --- | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | --- |

### gemini-3.5-flash (Google)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26587657232) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26590009942) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26590009942) |
| codex | --- | --- | --- |
| pi | --- | --- | --- |
| gemini-cli | --- | --- | --- |
| hermes | --- | --- | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | --- |


### gemini-3.1-pro-preview (Google)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | --- | --- | --- |
| codex | --- | --- | --- |
| pi | --- | --- | --- |
| gemini-cli | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27117213539/job/80028351615) | --- | --- |
| hermes | --- | --- | --- |
| cursor-cli | --- | --- | --- |
| copilot-cli | --- | --- | --- |
| opencode | --- | --- | --- |

### DeepSeek-V4-Pro (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | --- | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26566131418) | --- |
| codex | --- | --- | --- |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26678278140) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26568891169) | --- |
| gemini-cli | --- | --- | --- |
| hermes | --- | --- | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | --- |

## BP/Resume — Interactive

### gpt-5.5 (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26559064938) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26556903485) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26560617070) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26402006117) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26440602571) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26401813481) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26566129598) | --- | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26556082323) |
| gemini-cli | --- | --- | --- |
| hermes | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26687319950) | --- | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | --- |

### gpt-5.4-mini (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27118343694/job/80030458454) | --- | --- |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27118343694/job/80030458462) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26563884241) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26563890174) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27118343694/job/80030458447) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26567686519) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26567688192) |
| gemini-cli | --- | --- | --- |
| hermes | --- | --- | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | --- |

### claude-sonnet-4-6 (Anthropic)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27118344694/job/80030466032) | --- | --- |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27118344694/job/80030466037) | --- | --- |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27118344694/job/80030466036) | --- | --- |
| gemini-cli | --- | --- | --- |
| hermes | --- | --- | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | --- |

### gemini-3.5-flash (Google)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27124754795/job/80053841604) | --- | --- |
| codex | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/27124754795/job/80053841565) | --- | --- |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27124754795/job/80053841563) | --- | --- |
| gemini-cli | --- | --- | --- |
| hermes | --- | --- | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | --- |


### gemini-3.1-pro-preview (Google)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27117209317/job/80028301748) | --- | --- |
| codex | --- | --- | --- |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27117209317/job/80028301747) | --- | --- |
| gemini-cli | --- | --- | --- |
| hermes | --- | --- | --- |
| cursor-cli | --- | --- | --- |
| copilot-cli | --- | --- | --- |
| opencode | --- | --- | --- |

### DeepSeek-V4-Pro (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27124754795/job/80053841606) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26556903485) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26557897354) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27124754795/job/80053841574) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26559065984) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26560617070) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27124754795/job/80053841560) | --- | --- |
| gemini-cli | --- | --- | --- |
| hermes | --- | --- | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | --- |

## BP/Resume — Bridged-Hooks

### gpt-5.5 (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26557888546) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26557892783) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26557897354) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26528968037) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26585128915) | --- |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26556899373) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26556903485) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26560617070) |
| gemini-cli | --- | --- | --- |
| hermes | --- | --- | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | --- |

### gpt-5.4-mini (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27124702910/job/80053595116) | --- | --- |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27124702910/job/80053595089) | --- | --- |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27124702910/job/80053595112) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26567686519) | --- |
| gemini-cli | --- | --- | --- |
| hermes | --- | --- | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | --- |

### claude-sonnet-4-6 (Anthropic)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27124702910/job/80053595113) | --- | --- |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27124702910/job/80053595172) | --- | --- |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27124702910/job/80053595169) | --- | --- |
| gemini-cli | --- | --- | --- |
| hermes | --- | --- | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | --- |

### gemini-3.5-flash (Google)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26625154550) | --- | --- |
| codex | --- | --- | --- |
| pi | --- | --- | --- |
| gemini-cli | --- | --- | --- |
| hermes | --- | --- | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | --- |


### gemini-3.1-pro-preview (Google)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27117210976/job/80028334353) | --- | --- |
| codex | --- | --- | --- |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/27117210976/job/80028334359) | --- | --- |
| gemini-cli | --- | --- | --- |
| hermes | --- | --- | --- |
| cursor-cli | --- | --- | --- |
| copilot-cli | --- | --- | --- |
| opencode | --- | --- | --- |

### DeepSeek-V4-Pro (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | --- | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26557892783) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26622400126) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26553082216) | --- | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26622400126) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26559064938) | --- | --- |
| gemini-cli | --- | --- | --- |
| hermes | --- | --- | SKIPPED [#856](https://github.com/a5c-ai/babysitter/issues/856) |
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |
| antigravity | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) | SKIPPED [#945](https://github.com/a5c-ai/babysitter/issues/945) |
| cursor-cli | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#562](https://github.com/a5c-ai/babysitter/issues/562) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) |
| copilot-cli | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587694214) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587696226) | SKIPPED [#560](https://github.com/a5c-ai/babysitter/issues/560) — [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26587698115) |
| opencode | --- | --- | --- |

---

## Tula Agent (Internal Harness)

> Tula uses its internal agent-core → agent-runtime → agent-platform stack to call models directly. Launched via `amux launch tula <provider>`.
> **Status:** Proxy chain works (agent-core → transport-mux → Azure foundry), but tula's `yolo` command creates a babysitter process from the prompt instead of executing a simple file-write task. The live-stack test prompt needs adaptation for tula's process-oriented workflow.

### gpt-5.5 (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| genty | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26677281824) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26677285758) | --- |

### gpt-5.4-mini (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| genty | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26674661922) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26677499820) | --- |

### claude-sonnet-4-6 (Anthropic)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| genty | --- | --- | SKIPPED |

### gemini-3.5-flash (Google)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| genty | --- | --- | SKIPPED |


### gemini-3.1-pro-preview (Google)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| genty | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) | — (#936 fixed; redispatch) |

### DeepSeek-V4-Pro (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| genty | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26677294606) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26677499820) | --- |

---

## Issues Status

| Issue | Summary | Status |
|---|---|---|
| [#258](https://github.com/a5c-ai/babysitter/issues/258) | gemini-cli file write (superseded by #341) | Closed |
| [#308](https://github.com/a5c-ai/babysitter/issues/308) | macOS BI PTY fallback | **FIXED** |
| [#311](https://github.com/a5c-ai/babysitter/issues/311) | Windows BP fixture setup | **FIXED** |
| [#312](https://github.com/a5c-ai/babysitter/issues/312) | BP/Resume hooks check | **FIXED** |
| [#313](https://github.com/a5c-ai/babysitter/issues/313) | BP claude hooks-mux | **FIXED** |
| [#339](https://github.com/a5c-ai/babysitter/issues/339) | claude-code BI intermittent | **FIXED** (PR #427) |
| [#340](https://github.com/a5c-ai/babysitter/issues/340) | BP bridged-hooks logs missing | **FIXED** (`a1f2d66`) |
| [#341](https://github.com/a5c-ai/babysitter/issues/341) | gemini-cli NI --yolo missing | **FIXED** (`9ecb285`) |
| [#368](https://github.com/a5c-ai/babysitter/issues/368) | BP/Create mode fails for claude+pi | **FIXED** (PR #428) |
| [#436](https://github.com/a5c-ai/babysitter/issues/436) | Cross-provider proxy fails pi+gemini with sonnet | Closed |
| [#856](https://github.com/a5c-ai/babysitter/issues/856) | hermes stdin + proxy routing | **PARTIAL** — gemini-flash PASS, foundry needs hermes provider config fix |
| [#482](https://github.com/a5c-ai/babysitter/issues/482) | gemini streaming tool schemas | Merged PR #510 |
| [#483](https://github.com/a5c-ai/babysitter/issues/483) | gemini-cli NI proxy auth | **FIXED** `fbea902` — pinned to 0.43.0, verified all 3 OS |
| [#484](https://github.com/a5c-ai/babysitter/issues/484) | BP/Create process generation | Merged PR #506 |
| [#485](https://github.com/a5c-ai/babysitter/issues/485) | Sonnet — Anthropic credit exhaustion | **BLOCKED** — needs Anthropic billing top-up |
| [#486](https://github.com/a5c-ai/babysitter/issues/486) | gemini-cli BI PTY fallback | Open |
| [#487](https://github.com/a5c-ai/babysitter/issues/487) | mini BP model routing | **FIXED** PR #493 |
| [#488](https://github.com/a5c-ai/babysitter/issues/488) | proxy response loop (Responses tool calls) | Merged PR #492/#525 |
| [#489](https://github.com/a5c-ai/babysitter/issues/489) | DeepSeek BP timeout | Merged PR #511 |
| [#490](https://github.com/a5c-ai/babysitter/issues/490) | hooks-mux shim resolution macOS/Windows | **FIXED** PR #494 (**verified all 3 OS**) |
| [#491](https://github.com/a5c-ai/babysitter/issues/491) | BI Windows mini/DeepSeek too slow for 600s timeout | **WONTFIX** — performance characteristic, not a bug |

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
| `17463c1` | Launch: resolve wrapper scripts on macOS/Linux for node-pty spawn |
| `3ed3a18` | CI: add gpt-5.4-mini model key to live-stack matrix |
| `aeb77e1` | Launch: bridge-interactive child_process fallback (output parsing + prompt injection) |
| `98adc38` | Test harness: cross-platform BP fixture setup (bash→node), shell:true for Windows |
| `09a5cc8` | Test harness: hooks-mux optional in interactive mode |
| `5cf62d0` | Launch: BI fallback prompt-in-args + SDK shell:true on Windows |
| `cebff73` | Bridge-hooks: invoke hooks-mux instead of babysitter directly |
| `a1f2d66` | CI: hooks-mux link pointed to dist/index.js (no-op) — fixed to dist/cli/main.js |
| `9ecb285` | Atlas: gemini-cli --yolo launch config for auto-approval (root cause of #341) |
| `ca98429` | Atlas: hermes --yolo launch config (was --auto-approve, wrong flag) |
| `25ef6dd` | Atlas+catalog: genty agent as adapters-launchable harness with live-stack support |

## Primary Full Tests — BP/Create Interactive

Target: all these combinations must PASS on all 3 OS.

| Agent + Model | Ubuntu | macOS | Windows |
|---|---|---|---|
| codex + gpt-5.5 | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26725073731) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26725074307) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26725075376) |
| claude-code + gpt-5.5 | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26743021443) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26743579015) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26743580836) |
| gemini-cli + gemini-3.5-flash | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26727100617) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26727101232) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26727101972) |
| pi + gpt-5.5 | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26727572929) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26727101232) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26727101972) |
| hermes + DeepSeek-V4-Pro | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26736796790) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26725074307) | SKIPPED — ConPTY >60 min (hermes Windows BP needs native stdin) |
| genty + gpt-5.5 | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26748426067) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26748844088) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26748845924) |

## Primary Full Tests — BP/Resume Interactive

Target: all these combinations must PASS on all 3 OS.

| Agent + Model | Ubuntu | macOS | Windows |
|---|---|---|---|
| codex + gpt-5.5 | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26772603676) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26772606462) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26747342677) |
| claude-code + gpt-5.5 | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26772603676) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26772606462) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26747342677) |
| gemini-cli + gemini-3.5-flash | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26838898036) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26843131637) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26843133201) |
| pi + gpt-5.5 | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26772603676) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26772606462) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26747342677) |
| hermes + DeepSeek-V4-Pro | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26838898036) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26843131637) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26843133201) |
| genty + gpt-5.5 | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26846423511) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26846424980) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26846426767) |

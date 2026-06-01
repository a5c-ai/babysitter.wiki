# Daily Update - 2026-05-27

## Summary of Changes

### feat
- 4341056a3 feat(krate-web): add unified model catalog UI and model route management (Tal Muskal, 21 hours ago)
- 856661cf5 feat(atlas): track Claude Mythos Preview (a5c automation, 21 hours ago)
- e18aedba6 feat(krate): add model route controller for Envoy AI Gateway integration (Tal Muskal, 21 hours ago)
- c37f18de0 feat(graph): track Cohere Command A+ and Embed v4 (a5c automation, 21 hours ago)
- b39c512e1 feat(atlas): track Mistral Large 3 and Medium 3.5 (a5c-ai agent, 21 hours ago)
- ca359f4a4 feat(krate): add Envoy AI Gateway dependency and KrateModelRoute CRD (Tal Muskal, 21 hours ago)
- 25ef6dd42 feat(tula): add tula agent as amux-launchable harness with live-stack support (Tal Muskal, 21 hours ago)
- b627b64c6 feat(krate-web): add For Agents documentation page with MCP setup guide (Tal Muskal, 22 hours ago)
- 80cdfa162 feat(krate): add resource contract tests and server-side validation (Tal Muskal, 22 hours ago)

### fix
- 0e4576396 fix(hermes): add --auto-approve launch config for NI file writes (Tal Muskal, 6 minutes ago)
- 2aefa94e4 fix(atlas): set tula plugin-target npmPublishable=false (Tal Muskal, 7 minutes ago)
- 735811478 fix(krate): remove broken Envoy AI Gateway Helm subchart dependency (Tal Muskal, 27 minutes ago)
- f4b8b240e fix(tula): use non-Azure proxy mode so agent-core sends Bearer auth (Tal Muskal, 20 hours ago)
- 4ab83c990 fix(tula): inject AMUX_* proxy env vars for agent-core endpoint resolution (Tal Muskal, 20 hours ago)
- 65b995a05 fix(tula): map 'tula' to 'tula yolo' in CLI_COMMAND_MAP, fix prompt delivery (Tal Muskal, 20 hours ago)
- 50815d58d fix(launch): TS errors — optional chaining on adapter, rename duplicate launchBehavior (Tal Muskal, 20 hours ago)
- ef50e66ba fix(launch): allow catalog-only harnesses (no adapter) like tula to be launched (Tal Muskal, 21 hours ago)
- 9ecb2859e fix(gemini-cli): add --yolo launch config for auto-approval in NI mode (Tal Muskal, 21 hours ago)
- 3451e5728 fix(live-stack): skip amux install for tula (already linked by CI workflow) (Tal Muskal, 21 hours ago)
- 541935650 fix(agent-platform): fix PI_PARENT_PROMPT_TIMEOUT_MS=0 causing instant abort (Tal Muskal, 21 hours ago)
- 8a704053a fix(krate): fix 4 resource schema mismatches caught by strengthened contract tests (Tal Muskal, 21 hours ago)

### refactor
- d2d6d00d5 refactor(agent-platform): extract agent-core-loop.ts from pi.ts (Tal Muskal, 21 hours ago)
- ff213e0aa refactor(agent-platform): rename PI_ timeout constants to generic agent-core names (Tal Muskal, 21 hours ago)

### docs
- cc9e2061b docs: daily changelog update (a5c automation, 21 hours ago)

### test
- No changes recorded.

### ci
- 02b2d5017 fix(ci): fix bridge-hooks tests for spawnSync, fix extension-mux sdkDefaults count (Tal Muskal, 23 minutes ago)
- 88aae424e fix(ci): update tests for timeout=900000, exclude tula from hooks adapters, fix extension-mux counts (Tal Muskal, 10 hours ago)

### chore
- 1435ff462 Audit Llama 4 405B graph record (a5c agent, 21 hours ago)
- ff41c83e7 Track DeepSeek V4 models in Atlas graph (a5c automation, 21 hours ago)
- 6dd580720 Track OpenAI GPT-5 variants for issue #356 (a5c-ai agent, 21 hours ago)
- df02a45b2 Track Qwen3 Coder model updates (a5c automation, 21 hours ago)
- b3f746f70 Add Gemini 3.5 Flash to Atlas graph (a5c-agent, 21 hours ago)
- 0c9027d7c Track Amazon Nova 2 models (a5c-ai-codex, 21 hours ago)
- 456233c95 Track xAI Grok 4.3 graph records (a5c-ai-agent, 21 hours ago)

## PRs Merged

- [#381](https://github.com/a5c-ai/babysitter/pull/381) docs: changelog update 2026-05-26
- [#379](https://github.com/a5c-ai/babysitter/pull/379) Track Claude Mythos Preview in Atlas graph
- [#377](https://github.com/a5c-ai/babysitter/pull/377) Audit Llama 4 405B graph record
- [#376](https://github.com/a5c-ai/babysitter/pull/376) Track DeepSeek V4 Pro and Flash
- [#375](https://github.com/a5c-ai/babysitter/pull/375) Track Cohere Command A+ and Embed v4.0
- [#374](https://github.com/a5c-ai/babysitter/pull/374) Track OpenAI GPT-5 pro and nano variants
- [#373](https://github.com/a5c-ai/babysitter/pull/373) Track Gemini 3.5 Flash in Atlas graph
- [#372](https://github.com/a5c-ai/babysitter/pull/372) Track Qwen3 Coder model updates
- [#371](https://github.com/a5c-ai/babysitter/pull/371) Track Amazon Nova 2 Lite and Sonic
- [#370](https://github.com/a5c-ai/babysitter/pull/370) Track Mistral Large 3 and Medium 3.5
- [#369](https://github.com/a5c-ai/babysitter/pull/369) Track xAI Grok 4.3 graph records
- [#366](https://github.com/a5c-ai/babysitter/pull/366) Track latest model version updates
- [#354](https://github.com/a5c-ai/babysitter/pull/354) Assimilate Codex CLI 0.133.0
- [#353](https://github.com/a5c-ai/babysitter/pull/353) Assimilate Pi 0.75.5
- [#352](https://github.com/a5c-ai/babysitter/pull/352) Assimilate OpenAI SDK 6.39.0
- [#351](https://github.com/a5c-ai/babysitter/pull/351) Assimilate GitHub Copilot CLI 1.0.54
- [#350](https://github.com/a5c-ai/babysitter/pull/350) Assimilate OMP 15.3.1 graph references
- [#349](https://github.com/a5c-ai/babysitter/pull/349) Assimilate Claude Code 2.1.150
- [#348](https://github.com/a5c-ai/babysitter/pull/348) Assimilate OpenClaw 2026.5.22 metadata
- [#347](https://github.com/a5c-ai/babysitter/pull/347) Fix Amp CLI package metadata
- [#346](https://github.com/a5c-ai/babysitter/pull/346) Assimilate Droid 0.132.1
- [#345](https://github.com/a5c-ai/babysitter/pull/345) assimilate OpenCode 1.15.10 metadata
- [#344](https://github.com/a5c-ai/babysitter/pull/344) Assimilate Claude Agent SDK 0.3.150
- [#343](https://github.com/a5c-ai/babysitter/pull/343) Assimilate Qwen Code 0.16.1

## Issues Opened

- [#425](https://github.com/a5c-ai/babysitter/issues/425) Live-stack failure: windows-latest Live Stack Report (OPEN)
- [#424](https://github.com/a5c-ai/babysitter/issues/424) Live-stack failure: windows-latest Live Stack, gemini-cli/gemini-3.5-flash, bridged-interactive (OPEN)
- [#423](https://github.com/a5c-ai/babysitter/issues/423) Live-stack failure: windows-latest Live Stack, claude-code/claude-sonnet-4-6, non-interactive (OPEN)
- [#422](https://github.com/a5c-ai/babysitter/issues/422) Live-stack failure: windows-latest Live Stack, claude-code/gpt-5.5, bridged-interactive (OPEN)
- [#421](https://github.com/a5c-ai/babysitter/issues/421) Live-stack failure: windows-latest Live Stack, gemini-cli/gpt-5.5, bridged-interactive (OPEN)
- [#420](https://github.com/a5c-ai/babysitter/issues/420) Live-stack failure: windows-latest Live Stack, pi/gpt-5.5, bridged-interactive (OPEN)
- [#419](https://github.com/a5c-ai/babysitter/issues/419) Live-stack failure: windows-latest Live Stack, codex/gpt-5.5, bridged-interactive (OPEN)
- [#418](https://github.com/a5c-ai/babysitter/issues/418) Live-stack failure: windows-latest Live Stack, codex/gemini-3.5-flash, non-interactive (OPEN)
- [#417](https://github.com/a5c-ai/babysitter/issues/417) Live-stack failure: windows-latest Live Stack, codex/gpt-5.5, non-interactive (OPEN)
- [#416](https://github.com/a5c-ai/babysitter/issues/416) Live-stack failure: windows-latest Live Stack, bp/predefined, codex/gpt-5.5, interactive (OPEN)
- [#415](https://github.com/a5c-ai/babysitter/issues/415) Live-stack failure: windows-latest Live Stack, bp/create, codex/gpt-5.5, interactive (OPEN)
- [#414](https://github.com/a5c-ai/babysitter/issues/414) Live-stack failure: windows-latest Live Stack, bp/resume, codex/gpt-5.5, bridged-hooks (OPEN)
- [#413](https://github.com/a5c-ai/babysitter/issues/413) Live-stack failure: windows-latest Live Stack, bp/resume, codex/gpt-5.5, interactive (OPEN)
- [#412](https://github.com/a5c-ai/babysitter/issues/412) Live-stack failure: windows-latest Live Stack, bp/predefined, codex/gpt-5.5, bridged-hooks (OPEN)
- [#411](https://github.com/a5c-ai/babysitter/issues/411) Live-stack failure: windows-latest Live Stack, bp/create, codex/gpt-5.5, bridged-hooks (OPEN)
- [#410](https://github.com/a5c-ai/babysitter/issues/410) Live-stack failure: macos-latest Live Stack Report (OPEN)
- [#397](https://github.com/a5c-ai/babysitter/issues/397)-[#409](https://github.com/a5c-ai/babysitter/issues/409) macos-latest Live Stack lane failures (OPEN)
- [#382](https://github.com/a5c-ai/babysitter/issues/382)-[#396](https://github.com/a5c-ai/babysitter/issues/396) ubuntu-latest-l Live Stack lane failures and report (OPEN)
- [#368](https://github.com/a5c-ai/babysitter/issues/368) Live-stack: BP/Create mode fails for claude-code and pi (OPEN)
- [#367](https://github.com/a5c-ai/babysitter/issues/367) Global babysitter shim can point to missing SDK CLI module (OPEN)
- [#365](https://github.com/a5c-ai/babysitter/issues/365) Track Together AI, Fireworks, and Groq model availability updates (CLOSED)
- [#364](https://github.com/a5c-ai/babysitter/issues/364) Audit Llama 4 405B record against official Llama 4 releases (CLOSED)
- [#363](https://github.com/a5c-ai/babysitter/issues/363) Track Cohere Command A+ and Embed v4.0 (CLOSED)
- [#362](https://github.com/a5c-ai/babysitter/issues/362) Track Amazon Nova 2 Lite and Nova 2 Sonic (CLOSED)
- [#361](https://github.com/a5c-ai/babysitter/issues/361) Track Qwen3-Coder 480B/30B and Qwen3 Coder Next (CLOSED)
- [#360](https://github.com/a5c-ai/babysitter/issues/360) Track Mistral Large 3 and Mistral Medium 3.5 (CLOSED)
- [#359](https://github.com/a5c-ai/babysitter/issues/359) Track DeepSeek V4 Pro and DeepSeek V4 Flash (CLOSED)
- [#358](https://github.com/a5c-ai/babysitter/issues/358) Track xAI Grok 4.3 and Grok provider records (CLOSED)
- [#357](https://github.com/a5c-ai/babysitter/issues/357) Track Gemini 3.5 Flash and related 3.5 model updates (CLOSED)
- [#356](https://github.com/a5c-ai/babysitter/issues/356) Track OpenAI GPT-5.5 pro and GPT-5.4 nano variants (CLOSED)
- [#355](https://github.com/a5c-ai/babysitter/issues/355) Track Claude Mythos Preview gated research model (CLOSED)

## Issues Closed

- [#365](https://github.com/a5c-ai/babysitter/issues/365) Track Together AI, Fireworks, and Groq model availability updates
- [#364](https://github.com/a5c-ai/babysitter/issues/364) Audit Llama 4 405B record against official Llama 4 releases
- [#363](https://github.com/a5c-ai/babysitter/issues/363) Track Cohere Command A+ and Embed v4.0
- [#362](https://github.com/a5c-ai/babysitter/issues/362) Track Amazon Nova 2 Lite and Nova 2 Sonic
- [#361](https://github.com/a5c-ai/babysitter/issues/361) Track Qwen3-Coder 480B/30B and Qwen3 Coder Next
- [#360](https://github.com/a5c-ai/babysitter/issues/360) Track Mistral Large 3 and Mistral Medium 3.5
- [#359](https://github.com/a5c-ai/babysitter/issues/359) Track DeepSeek V4 Pro and DeepSeek V4 Flash
- [#358](https://github.com/a5c-ai/babysitter/issues/358) Track xAI Grok 4.3 and Grok provider records
- [#357](https://github.com/a5c-ai/babysitter/issues/357) Track Gemini 3.5 Flash and related 3.5 model updates
- [#356](https://github.com/a5c-ai/babysitter/issues/356) Track OpenAI GPT-5.5 pro and GPT-5.4 nano variants
- [#355](https://github.com/a5c-ai/babysitter/issues/355) Track Claude Mythos Preview gated research model
- [#342](https://github.com/a5c-ai/babysitter/issues/342) task:post 'effect not found' despite effect existing in state cache (SDK 5.0.0)
- [#341](https://github.com/a5c-ai/babysitter/issues/341) Live-stack: gemini-cli NI regression, model does not write file
- [#340](https://github.com/a5c-ai/babysitter/issues/340) Live-stack: BP bridged-hooks mode, hooks-mux not producing log files
- [#337](https://github.com/a5c-ai/babysitter/issues/337) live-stack failure: ubuntu-latest-l copilot-cli/gemini-3.5-flash non-interactive
- [#336](https://github.com/a5c-ai/babysitter/issues/336) live-stack failure: ubuntu-latest-l hermes/gpt-5.5 non-interactive
- [#335](https://github.com/a5c-ai/babysitter/issues/335) live-stack failure: ubuntu-latest-l gemini-cli/gemini-3.5-flash non-interactive
- [#334](https://github.com/a5c-ai/babysitter/issues/334) live-stack failure: ubuntu-latest-l claude-code/gpt-5.5 bridged-interactive
- [#333](https://github.com/a5c-ai/babysitter/issues/333) live-stack failure: ubuntu-latest-l bp/resume codex/gpt-5.5 bridged-hooks
- [#331](https://github.com/a5c-ai/babysitter/issues/331) live-stack failure: macos-latest gemini-cli/gemini-3.5-flash non-interactive
- [#330](https://github.com/a5c-ai/babysitter/issues/330) live-stack failure: macos-latest bp/resume codex/gpt-5.5 bridged-hooks
- [#328](https://github.com/a5c-ai/babysitter/issues/328) live-stack failure: windows-latest bp/resume codex/gpt-5.5 bridged-hooks
- [#327](https://github.com/a5c-ai/babysitter/issues/327) Assimilate OpenAI SDK 6.39.0
- [#326](https://github.com/a5c-ai/babysitter/issues/326) Assimilate Claude Agent SDK 0.3.150
- [#325](https://github.com/a5c-ai/babysitter/issues/325) Assimilate GitHub Copilot CLI 1.0.54
- [#324](https://github.com/a5c-ai/babysitter/issues/324) Assimilate Droid 0.132.1
- [#323](https://github.com/a5c-ai/babysitter/issues/323) Assimilate Amp 0.0.1779729291-gfe2d7f
- [#322](https://github.com/a5c-ai/babysitter/issues/322) Assimilate Qwen Code 0.16.1
- [#321](https://github.com/a5c-ai/babysitter/issues/321) Assimilate OpenCode 1.15.10
- [#320](https://github.com/a5c-ai/babysitter/issues/320) Assimilate OpenClaw 2026.5.22
- [#319](https://github.com/a5c-ai/babysitter/issues/319) Assimilate OMP 15.3.1
- [#318](https://github.com/a5c-ai/babysitter/issues/318) Assimilate Pi 0.75.5
- [#317](https://github.com/a5c-ai/babysitter/issues/317) Assimilate Codex CLI 0.133.0
- [#316](https://github.com/a5c-ai/babysitter/issues/316) Assimilate Claude Code 2.1.150

## CI Status Summary

- [Live Stack run 26523764098](https://github.com/a5c-ai/babysitter/actions/runs/26523764098): in progress on 0e4576396.
- [Live Stack run 26523749992](https://github.com/a5c-ai/babysitter/actions/runs/26523749992): in progress on 0e4576396.
- [Live Stack run 26523736616](https://github.com/a5c-ai/babysitter/actions/runs/26523736616): in progress on 0e4576396.
- [Model Version Check run 26523720646](https://github.com/a5c-ai/babysitter/actions/runs/26523720646): in progress on 0e4576396.
- [Agent Version Check run 26523718614](https://github.com/a5c-ai/babysitter/actions/runs/26523718614): in progress on 0e4576396.
- [QA Daily run 26523717095](https://github.com/a5c-ai/babysitter/actions/runs/26523717095): in progress on 0e4576396.
- [Publish run 26523510072](https://github.com/a5c-ai/babysitter/actions/runs/26523510072): in progress on 0e4576396.
- Recent completed Publish runs include failures on [02b2d5017](https://github.com/a5c-ai/babysitter/actions/runs/26522560422), [735811478](https://github.com/a5c-ai/babysitter/actions/runs/26522352146), and [88aae424e](https://github.com/a5c-ai/babysitter/actions/runs/26494566693).
- [QA Dispatch run 26471309042](https://github.com/a5c-ai/babysitter/actions/runs/26471309042) completed successfully on 4341056a3.

## Live-Stack Test Results

- The newest six Live Stack runs on 0e4576396 were still in progress at collection time.
- The most recent completed Live Stack runs failed, including [26522089388](https://github.com/a5c-ai/babysitter/actions/runs/26522089388), [26522073509](https://github.com/a5c-ai/babysitter/actions/runs/26522073509), [26494318144](https://github.com/a5c-ai/babysitter/actions/runs/26494318144), [26494309394](https://github.com/a5c-ai/babysitter/actions/runs/26494309394), and [26494300136](https://github.com/a5c-ai/babysitter/actions/runs/26494300136).
- GitHub issues [#382](https://github.com/a5c-ai/babysitter/issues/382)-[#425](https://github.com/a5c-ai/babysitter/issues/425) track the current Ubuntu, macOS, and Windows live-stack failure set.

# QA Evidence — Live Stack Test Matrix

Last updated: 2026-05-23

Legend: PASS = link to job, — = not yet tested

## Vanilla Non-Interactive (NI)

### gpt-5.5 (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26333451776/job/77523436097) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26333849797/job/77524432950) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26334086850/job/77525255738) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26333451776/job/77523436106) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26333849797/job/77524432955) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26334086850/job/77525255739) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26340643601/job/77542169935) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26341048134/job/77543246055) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26341048754/job/77543474688) |
| gemini-cli | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26342787956/job/77547845493) | — | — |
| hermes | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26342787956/job/77547845508) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26343534656/job/77549765571) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26343535268/job/77550029456) |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### gpt-5.4-mini (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26337125773/job/77532832218) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26337384242/job/77533495677) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26335680767/job/77529337894) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26335656970/job/77529059960) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26335674813/job/77529200017) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26335680767/job/77529337895) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26337508949/job/77533813739) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26336951945/job/77532369250) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26343436428/job/77549722278) |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### claude-sonnet-4-6 (Anthropic)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26284163957/job/77367998226) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26335674813/job/77529200013) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26336804049/job/77532214189) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26340643601/job/77542169937) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26341048134/job/77543246059) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26353585211/job/77576569042) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26343435606/job/77549522053) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26342623373/job/77547507611) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26342623823/job/77547644616) |
| gemini-cli | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26343533977/job/77549807766) | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### gemini-3.5-flash (Google)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26335662687/job/77529071695) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26337873125/job/77534843394) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26337873573/job/77534984488) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26333082111/job/77522487510) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26336799029/job/77532033932) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26336804049/job/77532214185) |
| pi | — | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26342623373/job/77547507613) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26342623823/job/77547644626) |
| gemini-cli | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26342787956/job/77547845500) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26343534656/job/77549765539) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26343535268/job/77550029454) |
| hermes | — | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26368949097/job/77617763299) | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### DeepSeek-V4-Pro (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26338908808/job/77537549333) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26339135449/job/77538154566) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26339136026/job/77538329355) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26338908808/job/77537549340) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26339135449/job/77538154564) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26339136026/job/77538329360) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26340643601/job/77542169938) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26341048134/job/77543246063) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26341048754/job/77543474661) |
| gemini-cli | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26343533977/job/77549807755) | — | — |
| hermes | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26342787956/job/77547845498) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26368949097/job/77617763292) | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

## Vanilla Bridged-Interactive (BI)

### gpt-5.5 (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26334429924/job/77525908934) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26335996420/job/77529904880) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26335358535/job/77528523795) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26334429924/job/77525908940) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26336441300/job/77531040942) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26335358535/job/77528523798) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26336788465/job/77532025378) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26342623373/job/77547507622) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26342623823/job/77547644646) |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### gpt-5.4-mini (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26336788465/job/77532025385) | — | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26342914021/job/77548431015) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26335669641/job/77529093150) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26335996420/job/77529904875) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26335997049/job/77530111160) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26342914737/job/77548144085) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26342913411/job/77548185468) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26353587167/job/77576588155) |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### claude-sonnet-4-6 (Anthropic)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26335669641/job/77529093157) | — | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26368366370/job/77616497766) |
| codex | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26335669641/job/77529093159) | — | — |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26343438317/job/77549532689) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26342913411/job/77548185467) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26368366370/job/77616497760) |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### gemini-3.5-flash (Google)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26342915416/job/77548169542) | — | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26368366370/job/77616497759) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26335651565/job/77529023511) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26342913411/job/77548185481) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26368366370/job/77616497761) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26342914737/job/77548144080) | — | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26368367560/job/77616456114) |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### DeepSeek-V4-Pro (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26342914737/job/77548144082) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26342913411/job/77548185471) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26342914021/job/77548431019) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26342914737/job/77548144081) | — | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26342914021/job/77548431020) |
| pi | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26339041704/job/77537890505) | — | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26353583852/job/77576540076) |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

## BP/Predefined — Interactive

### gpt-5.5 (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26284163957/job/77367998129) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26342916058/job/77548173929) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26342916776/job/77548356823) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26284163957/job/77367998055) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26342916058/job/77548173925) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26342916776/job/77548356818) |
| pi | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26342857923/job/77548022786) | — | — |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### gpt-5.4-mini (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26342863857/job/77548059643) | — | — |
| codex | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26342863857/job/77548059645) | — | — |
| pi | — | — | — |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### claude-sonnet-4-6 (Anthropic)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | — | — | — |
| codex | — | — | — |
| pi | — | — | — |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### gemini-3.5-flash (Google)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | — | — | — |
| codex | — | — | — |
| pi | — | — | — |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### DeepSeek-V4-Pro (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26342863857/job/77548059649) | — | — |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26368525486/job/77616629960) | — | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26369727160/job/77620109348) |
| pi | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26344027308/job/77551060008) | — | — |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

## BP/Predefined — Bridged-Hooks

### gpt-5.5 (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26342857923/job/77548022790) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26342916058/job/77548173929) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26342916776/job/77548356823) |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26386697688/job/77667040834) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26342916058/job/77548173925) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26342916776/job/77548356818) |
| pi | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26342857923/job/77548022786) | — | — |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### gpt-5.4-mini (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26342863857/job/77548059643) | — | — |
| codex | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26342863857/job/77548059645) | — | — |
| pi | — | — | — |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### claude-sonnet-4-6 (Anthropic)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | — | — | — |
| codex | — | — | — |
| pi | — | — | — |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### gemini-3.5-flash (Google)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | — | — | — |
| codex | — | — | — |
| pi | — | — | — |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### DeepSeek-V4-Pro (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26342863857/job/77548059649) | — | — |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26368525486/job/77616629960) | — | — |
| pi | — | — | — |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

## BP/Create — Interactive

### gpt-5.5 (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26344026868/job/77551051540) | — | — |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26284163957/job/77367998307) | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26284167851/job/77368221833) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26369727160/job/77620109341) |
| pi | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26343535852/job/77549820351) | — | — |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### gpt-5.4-mini (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | — | — | — |
| codex | — | — | — |
| pi | — | — | — |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### claude-sonnet-4-6 (Anthropic)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | — | — | — |
| codex | — | — | — |
| pi | — | — | — |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### gemini-3.5-flash (Google)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26343260018/job/77549067433) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26343260486/job/77549062276) | — |
| codex | — | — | — |
| pi | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26343260018/job/77549067431) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26343260486/job/77549062264) | — |
| gemini-cli | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26343260018/job/77549067436) | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### DeepSeek-V4-Pro (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | — | — | — |
| codex | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26369726607/job/77619881610) | — | — |
| pi | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26343535852/job/77549820380) | — | — |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

## BP/Create — Bridged-Hooks

### gpt-5.5 (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | — | — | — |
| codex | [PASS](https://github.com/a5c-ai/babysitter/actions/runs/26343601567/job/77549975465) | — | — |
| pi | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26343535852/job/77549820351) | — | — |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### gpt-5.4-mini (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | — | — | — |
| codex | — | — | — |
| pi | — | — | — |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### claude-sonnet-4-6 (Anthropic)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | — | — | — |
| codex | — | — | — |
| pi | — | — | — |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### gemini-3.5-flash (Google)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26343260018/job/77549067433) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26343260486/job/77549062276) | — |
| codex | — | — | — |
| pi | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26343260018/job/77549067431) | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26343260486/job/77549062264) | — |
| gemini-cli | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26343260018/job/77549067436) | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### DeepSeek-V4-Pro (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | — | — | — |
| codex | — | — | — |
| pi | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26343535852/job/77549820380) | — | — |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

## BP/Resume — Interactive

### gpt-5.5 (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26343434763/job/77549499486) | — | — |
| codex | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26343434763/job/77549499490) | — | — |
| pi | — | — | — |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### gpt-5.4-mini (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | — | — | — |
| codex | — | — | — |
| pi | — | — | — |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### claude-sonnet-4-6 (Anthropic)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | — | — | — |
| codex | — | — | — |
| pi | — | — | — |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### gemini-3.5-flash (Google)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | — | — | — |
| codex | — | — | — |
| pi | — | — | — |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### DeepSeek-V4-Pro (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | — | — | — |
| codex | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26369726607/job/77619881615) | — | — |
| pi | — | — | — |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

## BP/Resume — Bridged-Hooks

### gpt-5.5 (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26343434763/job/77549499486) | — | — |
| codex | [FAIL](https://github.com/a5c-ai/babysitter/actions/runs/26343434763/job/77549499490) | — | — |
| pi | — | — | — |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### gpt-5.4-mini (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | — | — | — |
| codex | — | — | — |
| pi | — | — | — |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### claude-sonnet-4-6 (Anthropic)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | — | — | — |
| codex | — | — | — |
| pi | — | — | — |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### gemini-3.5-flash (Google)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | — | — | — |
| codex | — | — | — |
| pi | — | — | — |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

### DeepSeek-V4-Pro (Azure Foundry)

| Agent | Ubuntu | macOS | Windows |
|---|---|---|---|
| claude-code | — | — | — |
| codex | — | — | — |
| pi | — | — | — |
| gemini-cli | — | — | — |
| hermes | — | — | — |
| cursor-cli | — | — | — |
| copilot-cli | — | — | — |
| opencode | — | — | — |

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
| `17463c1` | Launch: resolve wrapper scripts on macOS/Linux for node-pty spawn |
| `3ed3a18` | CI: add gpt-5.4-mini model key to live-stack matrix |

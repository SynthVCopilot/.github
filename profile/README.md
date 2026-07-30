# SynthV Copilot

**为 Synthesizer V 构建 AI 辅助工具生态。**

---

## 关于我们

Synthesizer V 的创作流程长期面临碎片化问题：编辑器、声库、脚本接口与外部工具之间缺乏统一的协议，AI 集成的成本因此被分摊到每一个独立环节，重复且低效。

SynthV Copilot 致力于在这一生态之上建立一套标准化的接入层，使 AI 工具能够以一致的方式与 Synthesizer V 的各版本及其功能进行交互，而无需逐一适配底层差异。

我们的目标不仅是降低工具开发的门槛，也是让 AI 真正深入参与歌声合成的创作过程——从工程读写、参数调校，到辅助作词与编曲。

## 支持范围

**SV1 至 SV2 Pro**，涵盖部分修改版构建。

## 项目方向

| 方向 | 说明 |
|---|---|
| **MCP** | 标准化的模型上下文协议接口，作为 AI 侧的统一功能入口 |
| **Bridge** | 连接编辑器与外部工具的桥接层，提供跨版本的稳定 API |
| **SKILL** | 面向 AI 的领域技能包，覆盖作词、作曲编曲与参数调校 |
| **GUI Agent** | 基于界面操作的自动化智能体，弥补脚本 API 的覆盖盲区 |
| **工具集** | 独立的实用工具，针对具体创作场景提供支持 |
| **声库文档** | 针对单个声库的特性说明、调校建议与参数修正文档 |

## AI 使用说明

SynthV Copilot 的工具旨在辅助创作，而非替代创作者的判断与署名。

我们要求以下使用规范：

- **诚实披露**：在平台、赛事或机构有明确要求的场合，应按规定披露 AI 的参与程度，不应以含糊措辞规避说明义务。
- **责任归属**：工具的产出物由使用者负责，本组织及工具作者不为任何生成内容背书。
- **署名独立**：使用 AI 辅助不影响创作者正当署名，也无需以此为由回避署名。

本组织自身的项目遵守相同标准。

## 仓库

| 仓库 | 说明 |
|---|---|
| [`synthv-agent-bridge`](https://github.com/SynthVCopilot/synthv-agent-bridge) | 编辑器与外部工具之间的桥接层 |
| [`SV1_Harmony_API`](https://github.com/SynthVCopilot/SV1_Harmony_API) | SV1 和声功能 API |
| [`SKILLS`](https://github.com/SynthVCopilot/SKILLS) | AI 领域技能包 |

---

<details>
<summary>English</summary>

## About

Synthesizer V's creative workflow has long suffered from fragmentation: editors, voicebanks, scripting interfaces, and external tools operate in silos with no shared protocol. This forces every AI integration to re-solve the same adaptation problem for each component independently.

SynthV Copilot builds a standardized access layer on top of this ecosystem, enabling AI tooling to interact with Synthesizer V's various versions and capabilities through a consistent interface, without per-version adaptation overhead.

Our goal is both to reduce the cost of building SynthV-related tools and to enable AI to take a meaningful role throughout the vocal synthesis creative process — from project I/O and parameter tuning to lyric assistance and arrangement.

## Supported Scope

**SV1 through SV2 Pro**, including select modified builds.

## Project Directions

| Direction | Description |
|---|---|
| **MCP** | Standardized Model Context Protocol interface — the unified AI-facing entry point |
| **Bridge** | An editor-to-tool bridge providing a stable, cross-version API surface |
| **SKILL** | Domain skill packs for AI: lyrics, composition, vocal tuning |
| **GUI Agent** | Interface-driven automation agent covering gaps in scripting API coverage |
| **Toolset** | Standalone utilities targeting specific creative workflow needs |
| **Voicebank Docs** | Per-voicebank characteristic notes, tuning guidance, and correction parameters |

## AI Use Policy

SynthV Copilot tools are designed to assist creators, not to replace creator judgment or authorship.

Usage expectations:

- **Honest disclosure**: Where a platform, competition, or institution requires disclosure of AI involvement, comply with that requirement clearly and without ambiguity.
- **Creator responsibility**: Outputs produced with these tools are the responsibility of the user. This organization and tool authors do not endorse any generated content.
- **Attribution**: Using AI assistance does not affect a creator's right to attribution, nor does it obligate them to disclaim it.

This organization holds its own projects to the same standard.

## Repositories

| Repository | Description |
|---|---|
| [`synthv-agent-bridge`](https://github.com/SynthVCopilot/synthv-agent-bridge) | Bridge layer between the editor and external tools |
| [`SV1_Harmony_API`](https://github.com/SynthVCopilot/SV1_Harmony_API) | SV1 harmony feature API |
| [`SKILLS`](https://github.com/SynthVCopilot/SKILLS) | AI domain skill packs |

</details>

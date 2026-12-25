# literary-letter-craft

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Format: Agent Skill](https://img.shields.io/badge/Format-SKILL.md-green.svg)](SKILL.md)

一套**去 AI 味、可直接挂载到 AI 编码与写作助手的中文文学书信 Skill**。

它融合了**诺奖级冰山白描与留白结构**、**骨相华美的中西通感辞章**，以及**卸下盔甲后的坦诚书信叙事**，同时内置 AI 套话黑名单与配音/有声书韵律校验指南，帮你写出克制、耐读、耐听、真正有人味的中文信札与抒情长文。

> **English Overview**  
> `literary-letter-craft` is a de-identified, reusable Agent Skill (`SKILL.md` + `references/`) for writing authentic Chinese literary letters, farewell notes, reflective prose, and voice-narration/audiobook scripts. It replaces typical AI melodrama and formulaic clichés with three switchable literary registers: **Iceberg Minimalist Realism (Register A)**, **Luminous Literary Elegance (Register B)**, and **Unmasked Tender Confession (Register C)**.

---

## 核心特性

- **三档可切换文风（Registers A / B / C）**：从冷峻白描、清雅华美到坦诚直球，按场景与读者自由切换或融合。
- **两套完整长信架构**：
  - *四幕季节流转结构*（`静夜起笔 → 碎影回望 → 无声褪色 → 各自前行`）
  - *三幕卸甲坦白结构*（`感官反差破防 → 体面表演与日常余震 → 卸甲与体面放手`）
- **十位文学坐标技法拆解**：涵盖石黑一雄、安妮·埃尔诺、爱丽丝·门罗、帕特里克·莫迪亚诺、加西亚·马尔克斯、川端康成、沈从文、木心、归有光、王小波与林觉民。
- **去 AI 味外科手术黑名单**：列出高危辩论腔句型（`不是…而是…` 等）、廉价华丽词藻、叙事坏习惯与 12 组 `Before → After` 对照示例。
- **朗读与有声书韵律适配**：专门针对 `10–14` 分钟配乐朗读与 TTS 演绎优化句长呼吸波浪、标点控制与乐章转场。
- **100% 脱敏与虚构教学示例**：仓库内全部片段均为全新虚构场景（港城渡轮、青砖小院、旧船票等），不含任何真实个人隐私或私人往事。

---

## 目录结构

```text
literary-letter-craft/
├── SKILL.md                              # 核心指令、三档矩阵、结构蓝图、工作流与自检清单
├── README.md                             # 本说明文档
├── LICENSE                               # MIT License
└── references/
    ├── masters-craft-matrix.md           # 十位文学坐标的具体技法与原创微示范
    ├── registers-and-exemplars.md        # 同题四写对照（反例 vs. A/B/C）与长信节奏表
    ├── anti-ai-blacklist.md              # 高危 AI 句型、廉价词黑名单与 12 组手术替换
    └── read-aloud-prosody.md             # 朗读呼吸波浪、标点听觉规范与多幕 BGM 协同
```

---

## 安装方式

### Antigravity / 通用 Global Skills 目录

```bash
git clone https://github.com/haoyuliu-hub/literary-letter-craft.git ~/.gemini/config/skills/literary-letter-craft
```

Windows PowerShell：

```powershell
git clone https://github.com/haoyuliu-hub/literary-letter-craft.git "$HOME\.gemini\config\skills\literary-letter-craft"
```

### Claude Code / Codex / Cursor（项目级或全局）

将本仓库克隆或复制到对应工具的 `skills/literary-letter-craft/` 目录（保证 `SKILL.md` 位于技能根目录即可按标准 Progressive Disclosure 自动加载），或在对话中直接引用 `SKILL.md`。

---

## 快速使用示例

- **写一封清雅华美的长信（适合配音朗读）**：  
  `用 literary-letter-craft 的 Register B 写一封约 2,300 字的告别信，适合配乐朗读，按四幕结构推进，零 AI 套话。`
- **极简克制去 AI 改写**：  
  `用 literary-letter-craft 的 Register A 帮我把下面这段感情独白改写成诺奖白描风格，砍掉所有煽情比喻和结尾升华。`
- **卸下盔甲但体面尊重的坦白信**：  
  `用 literary-letter-craft 的 Register C 写一封约 2,000 字的迟到回信，保留坦诚温度，但绝不道德绑架对方。`

---

## 许可协议

本项目采用 [MIT License](LICENSE) 开源发布。

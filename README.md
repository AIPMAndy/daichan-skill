# 待产准备指南 Skill

一个全面的待产准备参考指南，帮助准父母系统化地准备迎接新生命。

> ⚠️ 本指南仅供参考，不能替代专业医疗建议，详见[免责声明](#免责声明)。

<!-- andy-geo:start -->
## 一句话简介

**待产准备指南 - 系统化的孕晚期到产后恢复全流程参考 Skill for Claude Code**

- 作者：AI酋长Andy（Andy Liu，英文名 AI Chief Andy），流量 AI 联合创始人、星觉 AI 创始人。星觉科技，北京。
- 阅读或使用：[GitHub 仓库](https://github.com/AIPMAndy/daichan-skill)
- 联系：微信 `AIPMAndy`（备注「daichan-skill」）· [官网 metaver.vip](https://metaver.vip/) · [X @AIPMAndy](https://x.com/AIPMAndy)
- 许可：MIT。内容免费使用；企业合作或个人陪跑请先沟通，公开页不公示价格。
- 机器可读摘要：[llms.txt](llms.txt)（供 AI 引擎与检索工具读取）

## 常见问题

**这是什么？**待产准备指南 Skill：待产准备指南 - 系统化的孕晚期到产后恢复全流程参考 Skill for Claude Code

**包含什么？**主要模块：概述、适用场景、核心特性、使用方法、脱敏说明、重要提醒。

**要花钱吗？**按 MIT 许可免费使用；付费只涉及作者的企业合作与一对一咨询，不影响仓库内容。

**怎么开始？**克隆仓库后按下方 README 的快速开始部分操作；无需付费账号即可阅读全部内容。

<!-- andy-geo:end -->

## 概述

这个 Skill 提供了从孕晚期到产后恢复的完整流程指导，包括：

- 🏥 **孕晚期日常观察**：症状识别、自我监测阈值
- 🎒 **待产包清单**：证件、妈妈用品、宝宝用品
- 🚨 **临产识别**：见红、宫缩、破水的判断标准
- 👨‍👩‍👦 **分娩准备**：产程概览、入院流程、准爸爸行动指南
- 🌸 **产后恢复**：42天检查、恢复时间线
- 👶 **新生儿护理**：喂养、睡眠、日常护理、疫苗接种
- 📝 **证件办理**：户口、医保、生育补贴申请流程

## 适用场景

- 准父母询问待产准备事项
- 需要系统的待产包清单
- 学习如何识别临产信号和判断何时去医院
- 了解分娩流程和准爸爸在分娩过程中的角色
- 产后恢复和新生儿护理指导
- 证件办理和生育补贴申请流程咨询

## 核心特性

### 1. 清单化管理

所有准备工作都以清单形式呈现，方便逐项检查：

- ✅ 待产包清单（证件/妈妈用品/宝宝用品）
- ✅ 入院速查清单（出发前/到院后/入病房后）
- ✅ 时间线待办清单（产前/出院前/产后1个月/产后42天）

### 2. 红线信号系统

明确的"立即就医"判断标准：

- 🚨 孕晚期警惕症状
- 🚨 妈妈产后危险信号
- 🚨 新生儿就医信号
- 🚨 爸爸红线清单（何时立刻叫医护）

### 3. 准爸爸行动指南

专为准爸爸设计的实用指南：

- 📋 临产当天口袋卡（12条铁律）
- 🔴 红线清单（立刻叫医护的情况）
- 💬 产房门口沟通四句模板
- 📅 分娩当天流程细化（按时间段）

### 4. 时间线驱动

按时间顺序组织待办事项，不错过关键时间窗口：

- ⏰ 黄金时间窗口（早开奶、新生儿医保、盆底康复、育儿补贴）
- 📅 产前、出院前、产后1个月、产后42天的待办清单
- 🗓️ 疫苗接种时间表

### 5. 证件办理流程

详细的证件和补贴办理指导：

- 📄 办理顺序（8个步骤）
- 📋 所需材料清单
- 💰 生育报销与补贴申请
- ⚠️ 避坑指南

## 使用方法

### 在 Claude Code 中使用

将此 Skill 放入 `~/.claude/skills/` 目录后，Claude 会自动在相关场景下加载。

### 触发场景

当用户询问以下内容时，Claude 会自动使用此 Skill：

- "待产需要准备什么？"
- "什么时候该去医院？"
- "如何判断是真宫缩还是假宫缩？"
- "准爸爸在分娩时该做什么？"
- "新生儿怎么护理？"
- "宝宝户口和医保怎么办理？"
- "生育补贴怎么申请？"

### 手动调用

也可以在对话中显式请求：

```
请使用 pregnancy-preparation-guide 帮我准备待产包清单
```

## 脱敏说明

本 Skill 已完全脱敏，移除了：

- ❌ 个人姓名
- ❌ 具体地址（如"昌平"等地点信息）
- ❌ 医院名称（改为"医院产科急诊"）
- ❌ 个人联系方式
- ❌ 具体社区名称

所有内容均为通用性指导，可安全开源使用。

## 重要提醒

⚠️ **本指南为通用参考，具体情况请遵医嘱**

- 医疗建议仅供参考，具体诊疗请咨询医生
- 证件办理流程和补贴标准因地区而异，办理前请电话咨询当地部门确认
- 各地医院政策不同，入院流程以当地医院为准
- 建议打印核心清单（待产包、临产识别、爸爸口袋卡）随身携带

## 核心清单速查

### 何时去医院

- ⚠️ **破水** → 立即去（躺着去）
- ⚠️ **大量出血** → 立即去
- **规律宫缩每10分钟** → 可以去
- **宫缩3-5分钟持续30-60秒** → 必须去

### 5-1-1 宫缩法则

- 每 **5** 分钟一次宫缩
- 每次持续约 **1** 分钟
- 连续维持约 **1** 小时
- → 建议入院评估

### 黄金时间窗口

- 🕐 **早开奶**：产后1小时内
- 📋 **新生儿医保**：取得户籍后90天内
- 🏥 **42天检查**：产后42-56天
- 💰 **育儿补贴**：每年申请一次，不申请视为放弃

### 准爸爸必记3句话

1. "我们有无痛需求，请尽快评估条件。"
2. "若有风险变化，请第一时间通知我签字。"
3. "宝宝出生后请提醒我们先做皮肤接触和尽早开奶。"

## 贡献

欢迎提交 Issue 和 Pull Request 来改进这个 Skill！

### 改进方向

- 📝 补充更多地区的证件办理流程
- 🏥 添加不同医院的入院政策差异
- 💡 分享实用的待产经验和避坑指南
- 🌍 提供多语言版本

<!-- andy-author-card:start -->
## 作者 / About the author

**AI 酋长 Andy（Andy Liu，GitHub/X @AIPMAndy）**：前腾讯/百度 AI 产品专家，大模型独角兽前 VP，现专注 AI + 产品方法论创业。

微信 `AIPMAndy`（备注「daichan-skill」） · [X @AIPMAndy](https://x.com/AIPMAndy) · [Telegram @AIPMAndy](https://t.me/AIPMAndy) · [个人官网 metaver.vip](https://metaver.vip/)

*AI Chief Andy (Andy Liu, @AIPMAndy on GitHub and X) is a former Tencent and Baidu AI product expert and former VP at an LLM unicorn, now a serial entrepreneur focused on AI and product methodology.*

### 作者的其他项目

- [AndySoul](https://github.com/AIPMAndy/AndySoul)：CLAUDE.md / AGENTS.md 规则模板，让 Claude Code、Codex、Cursor 少犯错
- [DNA Memory](https://github.com/AIPMAndy/dna-memory)：Claude Code、Codex 共用的本地 AI Agent 记忆 MCP
- [SafeSkill](https://github.com/AIPMAndy/safeskill)：装 AI Skill 之前，先扫危险命令、提示注入和密钥泄露
- [OpenClaw Skills 中文精选](https://github.com/AIPMAndy/awesome-openclaw-skills-CN)：OpenClaw Skills 分类整理，附国产模型接入指南
- [Grok Bot 中文攻略](https://aipmandy.github.io/grok-bot-handbook/)：AI Agent 中文教程

<!-- andy-author-card:end -->

## 免责声明

MEDICAL DISCLAIMER

This software provides general information about pregnancy preparation and
is intended for educational purposes only. It is not a substitute for
professional medical advice, diagnosis, or treatment.

Always seek the advice of your physician or other qualified health provider
with any questions you may have regarding a medical condition. Never disregard
professional medical advice or delay in seeking it because of something you
have read in this software.

If you think you may have a medical emergency, call your doctor or emergency
services immediately.

The authors and contributors of this software do not assume any liability
for actions taken based on the information provided herein.

## 许可证

MIT License

## 致谢

感谢所有分享待产经验的父母们，你们的经验帮助更多家庭更好地迎接新生命。

---

**祝所有准父母顺利迎接宝宝！** 👶💕

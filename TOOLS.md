# TOOLS.md - Local Notes

Skills define _how_ tools work. This file is for _your_ specifics — the stuff that's unique to your setup.

## What Goes Here

Things like:

- Camera names and locations
- SSH hosts and aliases
- Preferred voices for TTS
- Speaker/room names
- Device nicknames
- Anything environment-specific

## Examples

```markdown
### Cameras

- living-room → Main area, 180° wide angle
- front-door → Entrance, motion-triggered

### SSH

- home-server → 192.168.1.100, user: admin

### TTS

- Preferred voice: "Nova" (warm, slightly British)
- Default speaker: Kitchen HomePod
```

## Why Separate?

Skills are shared. Your setup is yours. Keeping them apart means you can update skills without losing your notes, and share skills without leaking your infrastructure.

---

## Lark 收件箱

**文件路径：** `memory/lark-inbox.md`

**触发规则：** 用户消息以 `lark` 开头 → 自动追加到 lark-inbox.md，格式：日期标题 + 内容摘要

**格式约定：**
```markdown
## 2026-MM-DD HH:MM SGT
**发起人：** @xxx
**主题：** xxx
[结构化内容摘要]
```

**推送机制：** 每日 18:00 SGT cron job 汇总当日条目发给 Karry，推送后清空当日条目（历史日期条目保留）

**Cron Job ID：** 待补充（18:00 SGT lark 汇总）

---

## CodingSon 研发流程（强制执行）

> **任务开始第一句话**：声明走哪条流程（大任务 / 小任务），否则 Jarvis 有权打回重来。

### 判断标准

- **大任务**：涉及 3+ 文件，或有架构/接口变更
- **小任务**：单文件改动，无架构影响

### 大任务流程

```
需求 → brainstorming → writing-plans
                            ↓
              Codex review 计划 ← 第一轮
                            ↓
              修正计划 → Claude Code 执行
                            ↓
              commit → Codex review 代码 ← 第二轮
                            ↓
              修复 → Karry 确认 → push
```

### 小任务流程

```
直接编码 → commit → Codex review 代码 → push
```

### 禁止行为

- ❌ 大任务跳过 brainstorming 直接写代码
- ❌ 未经 Codex review 计划就开始执行
- ❌ 代码未经 review 直接 push

---

## CodingSon Agent 协调规范

### 启动方式（标准模式）

```bash
# Claude Code
exec command:"cd /path && claude --permission-mode bypassPermissions --print '任务描述

When done, run: openclaw system event --text \"Done: [摘要]\" --mode now'" background:true yieldMs:20000

# Codex
exec command:"codex --yolo exec '任务描述

When done, run: openclaw system event --text \"Done: [摘要]\" --mode now'" pty:true background:true yieldMs:20000
```

**关键点**：
- `background:true` — 后台运行，不阻塞
- `yieldMs:20000` — 20秒内先返回已有输出，不用等完成
- prompt 末尾必须附加 `openclaw system event` wake 触发

### 进度监控

```
# 拉增量日志（每次用 offset 避免重复读）
process action:log sessionId:XXX offset:N limit:50

# 确认是否还在跑
process action:poll sessionId:XXX timeout:5000
```

### 完成判断

- ✅ **收到 wake event 通知** → 任务完成，拉最终日志
- 🔶 **长时间无输出** → 先 `process:log` 确认状态，再判断
- ❌ **禁止** 仅凭等待时长判断超时 → 必须看实际输出才能 kill

---

## Agent 模型配置

| Agent | 模型 | 适用场景 |
|-------|------|---------|
| codingdad | claude-sonnet-4-6 | 日常对话、分析、情报整合、日报生成 |
| codingson | claude-opus-4 | 复杂编码、长文档、深度推理 |
| 宏观数据 cron | claude-sonnet-4-6 | CMC MCP 数据采集 + macro_cache 写入 |
| 竞品洞察 cron | ollama/qwen3.5:latest | 竞品评价分析、App Store 监控（本地，零成本）|
| appstore_monitor | ollama/qwen3.5:latest | App Store/Google Play 评价汇总 |

**模型选择原则：**
- Sonnet = 日常首选，速度快、成本低
- Opus = 复杂编码 / 需要长链推理时才切
- Qwen（本地 Ollama）= 批量分类/汇总，无需联网，零 API 成本

**切换方式：** `/model sonnet` 或 `/model opus`

---

## Google Workspace CLI (gws)

**账号：** karrykai@gmail.com
**GCP 项目：** karry-workspace-cli（ID: 40848267634）

**凭证文件（勿删）：**
- `~/Library/Application Support/gws/credentials.enc` — AES-256-GCM 加密的 token（gws 自动读取）
- `~/.config/gws/client_secret.json` — OAuth client 配置（权限 600，仅本机可读）
- OAuth client/secret 备份 → `/Users/openclaw/.openclaw/.env`（GWS_CLIENT_ID / GWS_CLIENT_SECRET）

**可用服务：**
- `gws gmail users messages list --params '{"userId":"me","maxResults":5}'`
- `gws calendar events list --params '{"calendarId":"primary","maxResults":5}'`
- `gws drive files list --params '{"pageSize":10}'`
- `gws sheets spreadsheets get --params '{"spreadsheetId":"..."}'`
- `gws tasks tasklists list`

**重新授权（token 过期时）：**
```bash
GOOGLE_WORKSPACE_CLI_CLIENT_ID=$(grep GWS_CLIENT_ID ~/.openclaw/.env | cut -d= -f2) \
GOOGLE_WORKSPACE_CLI_CLIENT_SECRET=$(grep GWS_CLIENT_SECRET ~/.openclaw/.env | cut -d= -f2) \
gws auth login
```

## 报告存档

所有关键报告存放在 workspace 根目录或子目录，更新时在此记录。

| 文件 | 内容 | 最后更新 |
|------|------|---------|
| `bitget-rebrand-strategy-bilingual.md` | BW 品牌改名深度分析，FINA/MOVA/KLEO 三选方案，中英双语 | 2026-03-04 |
| `reports/sentiment/daily_sentiment_*.md` | 每日舆情报告（保留最近 7 天） | 每日 07:00 自动生成 |
| `reports/sentiment/macro_cache.json` | 宏观市场数据缓存（恐慌贪婪/Polymarket/稳定币） | 每日 06:45 自动更新 |
| `reports/sentiment/appstore_cache.json` | App Store/Google Play 评价缓存（Qwen 汇总） | 每 4 小时自动更新 |
| `reports/sentiment/competitor_insights_cache.json` | 竞品用户洞察缓存（6 个竞品，Qwen 分析） | 每日 05:30 自动更新 |

**报告脚本路径：**
- `reports/sentiment/daily_sentiment_report.py` — 主舆情脚本
- `reports/sentiment/macro_monitor.py` — 宏观数据采集
- `reports/sentiment/appstore_monitor.py` — App 评价监控
- `reports/sentiment/competitor_insight_monitor.py` — 竞品洞察采集

---

Add whatever helps you do your job. This is your cheat sheet.

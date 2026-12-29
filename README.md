# Agent Daily Review

一天开了十几个 Codex 和 Claude Code 会话，收工时很容易记住最费劲的那一个。可它最后解决了什么？有没有一段很短的对话，反倒帮你排除了一个错误方向？

Agent Daily Review 把当天的本地会话整理成一份 HTML 日报。你可以对照最初的请求、过程中说过的话和最后的结果，挑一两处值得回看的转折。

## 先在本地看一天

需要 Node.js 18+ 和本机已有的 Codex 或 Claude Code 日志。在仓库根目录运行下面两条命令，日期换成你实际使用过助手的一天。省略 `--date` 会分析今天。

```bash
npm install
npm run daily -- --analysis-mode heuristic --date 2026-03-24
```

打开终端里 `HTML_PATH` 指向的 `report.html`。想自己分析数据，可以读旁边的 `report.json`。默认输出目录是 `work/agent-daily-review/<日期>/`。这条命令只用规则分析，不向 Telegram 发送报告。

如果显示 `SESSIONS=0`，先查 `~/.codex/sessions` 和 `~/.claude/projects`。日志在另一个主目录时，用 `--home-dir` 指向那个目录。

## 怎么读这份日报

假设昨天开的会话今天又聊了三轮，原本想修一个导出错误，后来花了一小时改样式。报告按上海时间（`Asia/Shanghai`）只统计今天的活动，在附录标出“跨天续用”，也可能提醒你偏离了原任务。

这时候值得回头看一句话。是你决定先改样式，还是助手把排错带偏了？工具按“一个会话通常有一个主要目标”来判断，主动换方向也可能被标出来。

| 分析模式 | 使用场景 |
| --- | --- |
| `heuristic` | 用本地规则分析，适合先试跑或固定每晚运行 |
| `auto` | 先按规则分析，再选择部分会话交给模型补读 |
| `compact-first` | 优先用模型梳理重点会话，长日志可能更耗时 |

后两种模式可能通过配置的模型服务处理会话内容。报告和本地缓存（默认在 `~/.agent-daily-review/`）也可能包含对话片段、路径和项目信息。

## 可选的 Telegram 和定时任务

从[示例配置](agent-daily-review.example.json)复制一份，填写 `homeDir` 和夜间任务的输出根目录 `outRoot`。

```bash
cp agent-daily-review.example.json agent-daily-review.local.json
npm run nightly -- --config ./agent-daily-review.local.json --skip-send
```

用自己的 Telegram 机器人时，在本地配置里填写 `telegram.botToken` 和 `telegram.chatId`，不要提交密钥。也支持已有的 cc-connect 会话绑定和直接传入 `--bot-token`、`--chat-id`。

```bash
npm run nightly -- --config ./agent-daily-review.local.json --dry-run
```

`--skip-send` 只生成文件。`--dry-run` 还会检查投递目标。确认接收方和报告内容后，去掉 `--dry-run` 才会尝试发送完整 HTML。遇到 `SEND=blocked_by_quality_gate` 时，先查看 JSON 中的 `qualityGate.issues`。

需要每天自动投递时，在有 Bash 和 cron 的环境中安装任务。默认计划为上海时间 23:30，实际执行时间取决于 cron 对 `CRON_TZ` 的支持。

```bash
npm run install-cron -- --config "$(pwd)/agent-daily-review.local.json" --session daily_review
```

上例使用配置中的直连机器人。若依赖 cc-connect，请把 `daily_review` 换成实际绑定的会话名。移除任务用 `npm run install-cron -- --remove`。

## 继续阅读

[Codex skill](skills/agent-daily-review/SKILL.md) · [命令和配置](scripts/agent-daily-review/README.md) · [分析逻辑](src/utils/agent-daily-report.js) · [Telegram 发送脚本](scripts/telegram/send-daily-html-report.js) · [MIT](LICENSE)

在仓库根目录运行 `npm test`，覆盖跨天会话、报告生成、投递检查和 cron 安装等用例。

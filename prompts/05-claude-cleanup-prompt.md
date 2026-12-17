# Claude-cleanup 全自动清理电脑残留 & 改时区 Prompt

对应章节：[七、清理电脑](../docs/07-device-cleanup.md)

> ⚠️ **注意**：务必用 Codex 或未登录的普通终端执行，**绝对不要让正在登录运行的 Claude Code 清理它自己！**

内置 Skill 路径：[`skills/claude-cleanup/SKILL.md`](../skills/claude-cleanup/SKILL.md)

## 发送给 Agent 的 Prompt

```text
请读取本仓库内置的 skills/claude-cleanup/SKILL.md ，严格按里面的步骤帮我清理这台电脑的 Claude 环境：
1. 先做只读审计，列出将要处理的目录与文件，并把 ~/.claude 和 ~/.claude.json 完整备份到带时间戳的备份目录。
2. 帮我把系统时区改为台北（Asia/Taipei）或新加坡（Asia/Singapore）；如果我是 Windows 系统，请提醒并协助我关掉系统设置里的「自动设置时区」。
3. 重置并轮换本机的 Claude 设备 ID，清理旧账号登录态、钥匙串残留和可再生缓存，但完整保留我的历史会话记录（.jsonl）、CLAUDE.md、Skills 和 Hooks。
4. 顺带帮我检查开局上下文是否有冗余占用。
5. 准备好后先列出操作清单，等我输入 CONFIRM 再正式执行。
```

---

[← 返回 Prompt 索引](README.md) | [🏠 返回项目首页](../README.md)

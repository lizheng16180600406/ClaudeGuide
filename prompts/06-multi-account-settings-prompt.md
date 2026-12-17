# 单机多号 `setup-token` 配置模板与自动化 Prompt

对应章节：[八、日常使用](../docs/08-daily-usage.md)

通过官方原生 `claude setup-token` 切换多个账号，同时补齐 `CLAUDE_CODE_SUBSCRIPTION_TYPE` 与 `CLAUDE_CODE_RATE_LIMIT_TIER` 解决 1M 长上下文报错。

## `~/.claude/settings.json` 参考配置

```json
{
  "_ACCOUNT_1": "sk-ant-oat01-第一个号的Token...",
  "_ACCOUNT_2": "sk-ant-oat01-第二个号的Token...",
  "env": {
    "CLAUDE_CODE_OAUTH_TOKEN": "sk-ant-oat01-当前生效的Token...",
    "CLAUDE_CODE_SUBSCRIPTION_TYPE": "max",
    "CLAUDE_CODE_RATE_LIMIT_TIER": "default_claude_max_20x"
  }
}
```

## 让 Codex 自动安全修改的 Prompt

```text
请帮我修改 ~/.claude/settings.json（修改前先备份原文件，保留我原有的其他配置项）：
1. 在 JSON 最外层（注意必须在 env 对象外面，防止被导出为子进程环境变量）添加我的多个账号 Token 备忘字段："_ACCOUNT_1"、"_ACCOUNT_2"。
2. 在 "env" 对象内写入当前生效的 "CLAUDE_CODE_OAUTH_TOKEN"（设为第 1 个号的 Token），并补齐订阅档位标识：
   - 如果我告诉你当前号是 Max 或 Ultra：写入 "CLAUDE_CODE_SUBSCRIPTION_TYPE": "max" 和 "CLAUDE_CODE_RATE_LIMIT_TIER": "default_claude_max_20x"（解决 1M 长上下文报错问题）。
   - 如果我告诉你当前号是 Pro：写入 "CLAUDE_CODE_SUBSCRIPTION_TYPE": "pro"。
3. 写完后校验 JSON 语法是否正确，并提醒我重开终端窗口生效。
```

---

[← 返回 Prompt 索引](README.md) | [🏠 返回项目首页](../README.md)

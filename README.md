# Claude 防封保姆级教程终极版（2026年11月最新）

![文章封面图片](assets/images/cover.png)

> **更新日期**：2026 年 11 月 12 日  
> **项目说明**：本仓库包含**全部 9 个章节**、**34 张本地高清配图**以及**独立提取的 7 份现成 Prompt 与英文话术模板**，方便离线查阅、GitHub 阅读或直接喂给 Codex / 本地 AI Agent 自动执行配置。

---

## 核心解决什么问题？

11 月 12 日 Anthropic 史上最严的使用政策与地区风控新规正式生效。本教程帮你彻底搞定一件事：

> **怎么在国内不办海外银行卡、不手动折腾复杂配置，从零配出一个长期稳用不掉的 Claude 账号，哪怕万一操作失误被封，也能把当月订阅费退回来。**

> ⚠️ **动手前铁律**：环境没彻底收拾好之前，所有清理电脑和改网络的活儿统统丢给 **Codex（或其他本地 Agent）** 去跑，**绝对不要让正在登录的 Claude Code 清理它自己或碰你的科学上网软件！**

---

## 对号入座：按你当前情况速查

| 你现在的情况 | 重点看哪几章 | 核心动作 |
| --- | --- | --- |
| **全新开号 / 以前用免费号想充钱** | [第 2](docs/02-proxy-nodes.md) → [第 7 章](docs/07-device-cleanup.md) 按顺序走 | 买干净静态 IP → 让 Codex 配防漏网络 → AdsPower 指纹浏览器建新号 → 手机商店内购（优先苹果 / 安卓拔卡）先开 Pro 再升顶配 → 清电脑残留接 Claude Code |
| **手里已有稳定付费老号，怕被 11 月新规误杀** | [第 3](docs/03-network-leak-prevention.md)、[第 7](docs/07-device-cleanup.md)、[第 8 章](docs/08-daily-usage.md) | 别乱换原有注册 IP！让 Codex 配好 Clash 国内白名单与防火墙断网保护、改台北时区，多号改用 `setup-token` 切换 |
| **号刚被封了，想救号 / 退钱 / 重开新号** | [第 9 章](docs/09-appeal-and-refund.md) → [第 7](docs/07-device-cleanup.md)、[4](docs/04-account-registration.md)、[5 章](docs/05-subscription-payment.md) | 先按第 9 章模板向官方申诉 → 申诉不过去苹果/谷歌申请退款 → 跑第 7 章重置本机设备 ID、换全新指纹窗口与商店账号重开 |

---

## 完整目录导航

- 📄 **[单页完整版：FULL_GUIDE.md](FULL_GUIDE.md)**（适合全文检索，或直接发给 Codex / 本地 Agent 当向导一步步带你配环境）

### 按章节阅读（`docs/`）

1. [一、封号原理：平台到底看什么封号](docs/01-ban-principles.md)
   - 官方封号的三条红线与唯一判断标准、决定账号生死的两个核心权重
2. [二、准备节点：什么样的海外 IP 才不会被秒封](docs/02-proxy-nodes.md)
   - 自建干净 VPS vs 70 元以上独享静态 IP、三端同国锁死与静态固定原则
3. [三、网络防漏：为什么开着魔法网络还是会暴露国内 IP](docs/03-network-leak-prevention.md)
   - 虚拟网卡（TUN）接管 + 国内白名单 + 断网防火墙 + 11 项实测验收
4. [四、注册账号：创建一个低风控概率的高权重账号](docs/04-account-registration.md)
   - AdsPower 指纹浏览器 100% 真实度参数对照表、Proton/Gmail 邮箱注册、KYC 实名处理
5. [五、开通订阅：没有海外银行卡如何安全完成首次订阅](docs/05-subscription-payment.md)
   - 美区 App Store + 免税州 Apple ID + 支付宝 Pockyshop/SEAGM/招行万事达自购礼品卡 + 小火箭防漏规则（附安卓拔卡方案）
6. [六、升级顶配：解开 72 小时风控顺利升级 Max / Ultra](docs/06-upgrade-max-ultra.md)
   - Pro 升 Max/Ultra 节奏、避开卡单、破解「无法完成购买」风控拦截两套方案
7. [七、清理电脑：封过号的电脑怎么避免新号连坐](docs/07-device-cleanup.md)
   - 本机设备 ID 机制解析、使用 `claude-cleanup` 全自动备份清理与切换台北/新加坡时区
8. [八、日常使用：长期高强度跑 Claude Code 不翻车](docs/08-daily-usage.md)
   - 单机多号 `setup-token` + CC Switch 切换、多设备共用、第三方 Agent 边界、防反蒸馏分类器与逆向红线
9. [九、申诉退款：被封后成功解封退款的实操方案](docs/09-appeal-and-refund.md)
   - Anthropic 官方申诉解封模板、苹果网页自助退款与 Live Chat 人工复议、重开新号「三换一不换」清单

### 补充实操附录（`docs/`）

- [附录：招商银行万事达储蓄卡购买美区 Apple 礼品卡实操教程](docs/appendix-apple-gift-card-cmb.md)
  - 美区 Apple Store App + Apple Pay 绑定招行万事达一卡通，全程零溢价、免消费税，含免税州账单地址填写、预授权与等码避坑及安全兑换步骤

---

## 现成 Prompt 与英文话术模板（`prompts/`）

所有可直接复制发送给 Codex / AI Agent / 苹果客服 / Anthropic 官方的模板已全部独立提取到 [`prompts/`](prompts/README.md)：

| 编号 | 模板文件 | 用途 |
| --- | --- | --- |
| 01 | [Clash / Mihomo 防漏配置 Prompt](prompts/01-clash-leak-guard-prompt.md) | TUN 虚拟网卡 + 国内白名单 + 防火墙断网开关 + 11 项验收 & 应急还原命令 |
| 02 | [免税州账单地址生成 Prompt](prompts/02-oregon-billing-address-prompt.md) | 生成美国俄勒冈州（Oregon）真实格式住宅账单地址 |
| 03 | [小火箭（Shadowrocket）防漏规则 Prompt](prompts/03-shadowrocket-rules-prompt.md) | iPhone 端国内直连、其余全走海外且无多余 `DIRECT` 兜底的配置 |
| 04 | [苹果 72 小时风控解封话术模板](prompts/04-apple-risk-control-templates.md) | iCloud 申诉英文说明 + 网页 Live Chat 客服路径与两步英文话术 |
| 05 | [Claude-cleanup 清理电脑 Prompt](prompts/05-claude-cleanup-prompt.md) | 自动备份、改台北/新加坡时区、轮换设备 ID、清理登录残留 |
| 06 | [多号 `setup-token` 配置模板与 Prompt](prompts/06-multi-account-settings-prompt.md) | `~/.claude/settings.json` 多号备忘与 1M 长上下文档位标识补齐 |
| 07 | [官方解封申诉 & 苹果退款复议模板](prompts/07-appeal-and-refund-templates.md) | Anthropic 官方英文申诉信 + 苹果自助退款步骤与 Live Chat 复议话术 |

---

## 仓库结构

```text
ClaudeGuide/
├── README.md                              # 项目首页与总览导航
├── FULL_GUIDE.md                          # 全文单页版（适合喂给 AI Agent）
├── docs/                                  # 按 9 个章节拆分的模块化文档与补充附录
│   ├── 01-ban-principles.md
│   ├── 02-proxy-nodes.md
│   ├── 03-network-leak-prevention.md
│   ├── 04-account-registration.md
│   ├── 05-subscription-payment.md
│   ├── 06-upgrade-max-ultra.md
│   ├── 07-device-cleanup.md
│   ├── 08-daily-usage.md
│   ├── 09-appeal-and-refund.md
│   └── appendix-apple-gift-card-cmb.md    # 附录：招行万事达购买美区 Apple 礼品卡实操教程
├── prompts/                               # 独立提取的 Prompt、脚本与英文话术
│   ├── README.md
│   ├── 01-clash-leak-guard-prompt.md
│   ├── 02-oregon-billing-address-prompt.md
│   ├── 03-shadowrocket-rules-prompt.md
│   ├── 04-apple-risk-control-templates.md
│   ├── 05-claude-cleanup-prompt.md
│   ├── 06-multi-account-settings-prompt.md
│   └── 07-appeal-and-refund-templates.md
├── skills/                                # 内置 Agent Skill
│   └── claude-cleanup/                    # 本机清理与上下文瘦身 Skill（含脚本与参考文档）
│       ├── SKILL.md
│       ├── references/context-slim.md
│       └── scripts/claude_cleanup.py
└── assets/
    └── images/                            # 全文 34 张本地化配图（含封面图）
```

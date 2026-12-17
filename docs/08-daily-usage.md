# 八、日常使用：长期高强度跑 Claude Code 不翻车

完成了以上所有步骤，现在你有了一个 Pro 账号、一台清理过设备 ID/配置好网络的电脑。

现在你就可以把 Claude Code 接上敞开跑 Fable 5.2 和 Opus 5.5 了。

如果你电脑上还没装命令行版，跟 Codex 说一句「帮我安装 Claude Code 命令行版」，它自己就会装好。

如果你平时喜欢用 Claude 桌面客户端，记得去系统设置里把它的「开机自启动」关掉，同时关掉 macOS 重启时自动恢复窗口的勾，**防止电脑重启时 Clash 的虚拟网卡模式还没连上，桌面端就抢先直连启动把国内 IP 漏出去。**

## 8.2 问题一：单机多号怎么安全切换与查额度？

现在 Fable 5.2 额度消耗快，而且有些人为了求稳不敢直接冲百刀以上的高阶订阅，干脆手里开两三个 20 刀的 Pro 号轮换着用。

**千万别自己去搭什么反代号池！**在同一台电脑上切多个号，最安全、官方原生支持的做法就是**改用 claude setup-token 拿长效 Token 来切换登录。**

**8.2.1 第一步：在各账号对应的 AdsPower 窗口领出 setup-token**

**1. 在终端运行命令获取授权链接：**打开终端运行 **claude setup-token**，终端会弹出一串专属的网页授权链接：

**2. 复制到对应账号的 AdsPower 窗口点授权：**把这串授权链接复制到对应那个 Claude 账号的 AdsPower 环境窗口里打开，点击 **Authorize** 授权：

**3. 把授权码粘回终端领出长效 Token：**把网页上显示的授权码复制粘回终端，终端就会生成一串以 **sk-ant-oat01-** 开头的长效 Token（有效期一年）。

你手头有几个号，就分别去各自对应的 AdsPower 环境窗口里领出几串 **sk-ant-oat01-** 存好：

![配图 25](../assets/images/img_25.jpg)

**8.2.2 第二步：把 Token 写进 ~/.claude/settings.json 并用 CC Switch 切换**

这里有一个我自己踩出来的关键细节：因为 setup-token 只有调模型的纯推理权限，没有读取账号资料的权限，如果你只填一个 Token，在终端里切 1m 长上下文模型时，客户端会因为读不到你的订阅档位，直接本地拦截报错 Opus with 1M context is not available for your account。

所以在 ~/.claude/settings.json 的 env 里填 Token 时，**记得顺手把订阅档位的两行标识也一起补上**（如果你是 Pro 号就把 max 改成 pro）：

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

嫌麻烦的话，直接把下面这段话连同你的 Token 发给 Codex，让它帮你安全写好：

```
请帮我修改 ~/.claude/settings.json（修改前先备份原文件，保留我原有的其他配置项）：
1. 在 JSON 最外层（注意必须在 env 对象外面，防止被导出为子进程环境变量）添加我的多个账号 Token 备忘字段："_ACCOUNT_1"、"_ACCOUNT_2"。
2. 在 "env" 对象内写入当前生效的 "CLAUDE_CODE_OAUTH_TOKEN"（设为第 1 个号的 Token），并补齐订阅档位标识：
   - 如果我告诉你当前号是 Max 或 Ultra：写入 "CLAUDE_CODE_SUBSCRIPTION_TYPE": "max" 和 "CLAUDE_CODE_RATE_LIMIT_TIER": "default_claude_max_20x"（解决 1M 长上下文报错问题）。
   - 如果我告诉你当前号是 Pro：写入 "CLAUDE_CODE_SUBSCRIPTION_TYPE": "pro"。
3. 写完后校验 JSON 语法是否正确，并提醒我重开终端窗口生效。
```

平时一个号额度用完了，怎么切另一个号最省事？看你习惯选一种就行，两种都是纯直连官方，不叫反代：

**办法一：直接改 settings.json（最原生）。**像上面那样把备用 Token 放在最外层 **_ACCOUNT_1**、**_ACCOUNT_2** 当备忘（**切记放在 env 外面，防止备用号被导出成子进程环境变量**），平时哪个号额度跑满了，直接把它的 **sk-ant-oat01-** 复制替换到 **CLAUDE_CODE_OAUTH_TOKEN** 上就行。

**办法二：用开源可视化工具 CC Switch 点一下切（最省事）。**如果你觉得手动复制粘贴麻烦，可以装一个 CC Switch（ [https://github.com/farion1231/cc-switch](https://github.com/farion1231/cc-switch) ）：

在里面建几个 Claude Official 官方配置档，每个档填不同账号的 setup-token，哪个号用完了点一下旁边的「启用」，本质上就是帮你改写本地的 settings.json，同样是纯直连官方、不改任何请求：

切号时只注意两个小细节：

**细节一：改完配置必须重开终端。**已经开着的旧会话只在启动那一刻读一次配置，改完后必须关掉当前终端、重开一个 Claude Code 会话才会走新 Token。

**细节二：/status 里显示的老邮箱不用管。**切完后敲 /status 显示的可能还是之前缓存的老邮箱，不用理会，实际发请求已经走新 Token 了。

但千万记住：**绝对不要用 CPA（CLIProxyAPI）或者 EasyCLIProxyAPI 这类工具来切号！**

我扒过它的源码，它本质上是在你本地起了一个反代服务，把请求拦截下来重新伪造请求头、补签名和模仿 TLS 握手，只要客户端一升级、伪装特征对不上，很可能触发风控封号。

**8.2.3 第三步：在 AdsPower 网页端秒查实时额度与免费重置**

因为 setup-token 只有调模型的推理权限，没有读取账号信息的权限（user:profile），所以用它登录时，不管你在终端里敲 /usage，还是去装市面上那些调官方接口的菜单栏额度小工具（如 claude-meter、Quotum 或 CC Switch 自带查额度），全都会报错 403 查不到。

**最稳、最准的查额度办法就在手边：**因为 setup-token 和网页端实时共用同一个账号的额度池，而你那几个号的 AdsPower 环境窗口平时本来就一直挂着登录状态，想看哪个号还剩多少额度，**直接切到对应的 AdsPower 窗口看一眼**[**https://claude.ai/settings/usage**](https://claude.ai/settings/usage)**就行**，一秒看清，还不会发任何多余的探测请求。

![配图 26](../assets/images/img_26.jpg)

## 8.3 问题二：MacBook + Mac mini + 手机多台设备，能不能同时登同一个号？

如果你平时只在电脑上写代码，按第六章说的手机付完钱就别再打开了，直接少一个风险源；但如果你像我一样，MacBook、Mac mini 和出门用手机都是刚需，完全可以多设备共用，核心前提只有一个：

**所有登录同一个账号的设备，必须走同一个海外出口 IP、守同一套防漏逻辑！**

如果你笔记本走美国加州 IP，家里的 Mac mini 走新加坡或者直连，两台电脑同时在线，号很快就会嘎（我之前有个 ChatGPT Pro 号就是这么没的）。

把几台电脑的 Clash 都按第三章配好、指向同一个干净出口，手机每次点开前确认小火箭开着、连的是同一个出口，就完全没问题。

## 8.4 问题三：个人订阅号能不能接第三方工具或共享给团队？

这里把我亲自踩出来的真金白银教训送给你：

**千万别把自己的个人订阅号放进 sub2api 这类反代池转成 API，也千万别接进飞书群给整个公司团队多个人高并发共用！**

10 月初的时候我其实还不信邪，自己专门魔改了一套 sub2api，把请求头和格式伪装得跟原版 Claude Code 一模一样。

当时放了个 Pro 号上去测了一周居然没事，我还兴冲冲发帖说自建中转站成了；结果等我把那个号一升上顶配，哪怕只是几个人小范围用，没过两天直接就被 Anthropic 封死了，连绑定的那个美区 Apple ID 都一起折了进去。

![配图 27](../assets/images/img_27.png)

> 实测案例：之前自建 Claude 中转站，Pro 跑了快一周都没事，升到 Max x20 没几天号就被封了，甚至用于订阅 Claude 的 Apple ID 也被封，申诉也申诉不了。

![图像](../assets/images/img_28.jpg)

![图像](../assets/images/img_29.jpg)

![图像](../assets/images/img_30.jpg)

为什么把请求格式伪装得一模一样还是必死？

**因为 Anthropic 抓反代根本不只看你的请求头，它后台有一套极其敏锐的「行为分类器」：**一个正常人类程序员写代码是有思考停顿、上下文是连贯围绕一个项目的；

一旦你把号放进反代池或者接进飞书群给多个人同时调，几个完全不相干的项目上下文在同一秒高并发打过去，在分类器眼里这就是铁板钉钉的「异常并发与机器蒸馏」，露头就秒。

**那什么情况可以接？**如果只是在你自己的电脑或虚拟机里，通过修改 system prompt 把 Claude 订阅**接进你自己单人用的个人助理 Agent（比如 Hermes、OpenMausBot），一人一机正常对话频次**，我已经稳定跑了一个多月，完全没问题。

## 8.5 问题四：Fable 5.2 时代怎么防「反蒸馏分类器」与逆向红线误杀？

有七八个严格按教程配好环境的读者还是被封了，复盘下来全是因为触发了 Anthropic 最近收得很紧的「反蒸馏行为分类器」。

比如有人看到额度快重置了，写了个自动脚本在重置前卡点猛刷 Fable；还有人一口气把 100 多本书塞进上下文，让它连续高强度跑一两个小时洗数据。

正常写代码、干活你怎么高强度用都没事，**但千万别搞这种像「机器批量扒数据或蒸馏模型」的极端突刺行为**，求稳的话单个号额度跑到 95% 左右就可以切小号了。

另外再给写代码的朋友提个醒：**平时千万别拿自己的主力 Claude 号去跑「逆向工程（Reverse Engineering）」、脱壳破解或者跑 REA 这类安全渗透测试！**

哪怕你只是逆向自己公司产品的固件找 bug，在 Anthropic 眼里也属于高危安全红线，上个月已经有好几个用了两三年的老号因为跑逆向分析被当场永封，这种触发安全红线的封号，连申诉都救不回来。

---

[← 上一章：七、清理电脑](07-device-cleanup.md) | [🏠 返回目录](../README.md) | [下一章：九、申诉退款 →](09-appeal-and-refund.md)

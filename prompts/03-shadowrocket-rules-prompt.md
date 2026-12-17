# iPhone 小火箭（Shadowrocket）防漏规则配置 Prompt

对应章节：[五、开通订阅](../docs/05-subscription-payment.md)

实现「国内走国内、其余全走国外、无多余 DIRECT 兜底」的手机端防漏分流配置。

## 发送给 Codex 的 Prompt

```text
帮我写一份 iPhone 小火箭（Shadowrocket）的配置文件，逻辑就一句话：国内走国内，剩下的必须走国外。

1. 国内域名和国内 IP 直连，名单用 https://github.com/Loyalsoldier/surge-rules 的 direct.txt 和 cncidr.txt。
2. Claude 自家域名、还有 proxy.txt 这份海外域名名单，排在国内名单前面，走代理。
3. 其余所有流量都走代理，兜底写 FINAL,PROXY。除了国内名单和局域网，整份配置不能再出现别的 DIRECT。
4. IP 类规则都加 no-resolve，IPv6 关掉。
5. 节点我自己在小火箭里加，配置里不用写节点。
6. 写完告诉我怎么导进小火箭，再告诉我怎么自己验三件事：百度是不是直连、 https://ipinfo.io 显示的是不是我的出口、把节点停掉之后 https://claude.ai 是不是直接打不开。
```

---

[← 返回 Prompt 索引](README.md) | [🏠 返回项目首页](../README.md)

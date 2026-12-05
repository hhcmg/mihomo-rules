# Mihomo 分流规则

供 Mihomo 和 FlClash 的 `classical` 规则提供方使用。规则文件列出匹配条件，主配置的 `RULE-SET` 决定命中后的出口。

| 规则集 | 匹配范围 | 原始文件 |
| --- | --- | --- |
| `personal-direct` | 个人直连清单，含 Web of Science、Clarivate 和指定的服务商网站 | [YAML](https://raw.githubusercontent.com/hhcmg/mihomo-rules/main/rules/personal-direct.yaml) |
| `claude` | Claude 专用域名和 API 入站地址，另有三条可选的共享服务规则 | [YAML](https://raw.githubusercontent.com/hhcmg/mihomo-rules/main/rules/claude.yaml) |
| `paypal` | PayPal 的 GeoSite 域名 | [YAML](https://raw.githubusercontent.com/hhcmg/mihomo-rules/main/rules/paypal.yaml) |
| `exchanges` | 币安、欧易、Neverless、Coinbase 和 Kraken | [YAML](https://raw.githubusercontent.com/hhcmg/mihomo-rules/main/rules/exchanges.yaml) |
| `academic` | Elsevier、ScienceDirect、Springer、Taylor & Francis 及其他学术出版平台 | [YAML](https://raw.githubusercontent.com/hhcmg/mihomo-rules/main/rules/academic.yaml) |

## 在配置中使用

下面的示例让个人清单命中 `DIRECT`。把提供方和规则分别加入主配置中已有的 `rule-providers` 和 `rules`，并将 `RULE-SET` 放在可能先命中的通用规则和 `MATCH` 前面。

```yaml
rule-providers:
  personal-direct:
    type: http
    behavior: classical
    format: yaml
    url: https://raw.githubusercontent.com/hhcmg/mihomo-rules/main/rules/personal-direct.yaml
    path: ./ruleset/personal-direct.yaml
    interval: 28800

rules:
  - RULE-SET,personal-direct,DIRECT
```

添加其他规则集时，替换名称、`url` 和 `path`，并在 `RULE-SET` 行填写主配置中已有的策略组名。使用 `GEOSITE` 的条目依赖客户端加载的 `geosite.dat`。

## 添加域名

编辑 `rules/` 下对应的 YAML 文件，在 `payload` 列表中加一行。`DOMAIN-SUFFIX,example.com` 同时覆盖根域和子域，`DOMAIN,login.example.com` 只匹配这个主机名。

```yaml
  - DOMAIN-SUFFIX,example.com
  - DOMAIN,login.example.net
```

将修改提交到 `main`。`interval: 28800` 表示客户端运行时约每 8 小时检查远程规则文件。需要立即验证时，可手动更新对应规则提供方，再查看连接记录中的匹配规则和出口。

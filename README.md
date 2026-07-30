# Sing-box Ruleset

[![Build RuleSet](https://github.com/coco-yan/proxy_ruleset/actions/workflows/build_srs.yml/badge.svg)](https://github.com/coco-yan/proxy_ruleset/actions/workflows/build_srs.yml)

自用 sing-box 配置模板与规则集，默认绕过中国大陆流量。修改 `rule/*.json` 后，需要在 GitHub Actions 中手动运行 `Build RuleSet` 工作流以重新生成 `.srs` 文件。

## sing-box 1.14.x 模板

| 平台 | 模板 | 主要差异 |
| --- | --- | --- |
| OpenWrt | `conf_templete_openwrt_1.14.json` | 启用 Linux `auto_redirect`，在内核路由层绕过私有地址和中国大陆 IP |
| Windows | `conf_templete_windows_1.14.json` | 启用 `strict_route`，降低 Windows 多宿主 DNS 泄漏风险 |

模板采用以下设计：

- 国内域名优先使用 AliDNS，境外域名使用经代理连接的 Google DoT。
- 对未分类域名先通过直连 DNS 求值；仅当响应命中中国大陆 IP 时直接返回，否则继续使用代理 DNS。
- TUN 使用 sing-box 1.14 的 `dns_mode: "hijack"`，无需重复配置端口 53 路由规则。
- 远程规则集使用显式 HTTP Client，避免依赖 1.14 已弃用的隐式下载客户端。
- `.srs` 扩展名可自动确定二进制格式；同源规则集使用 1.14 的多标签写法减少重复配置。

## 模板占位符

`{all}` 和 outbound 中的 `filter` 是订阅转换器使用的模板指令，并非 sing-box 原生配置字段。转换器应当注入订阅节点、展开 `{all}` 并移除 `filter`，然后再把生成的配置交给 sing-box。

生成配置后建议执行：

```shell
sing-box check -c config.json
```

## sing-box API 安全

两个 1.14.x 模板使用 sing-box API 和支持原生 sing-box API 的 Zashboard。Windows 模板只在 `127.0.0.1:9090` 监听；OpenWrt 模板在 `0.0.0.0:9090` 监听，以便局域网设备通过 `http://路由器的 LAN 地址:9090/dashboard/` 访问。首次设置 Zashboard 后端时请选择 `sing-box`。请为 OpenWrt API 设置强 `secret`，并通过防火墙将访问范围限制在可信 LAN；不要把该端口暴露到 WAN。

## 参考文档

- [sing-box 1.14 迁移说明](https://sing-box.sagernet.org/migration/)
- [DNS 规则动作](https://sing-box.sagernet.org/configuration/dns/rule_action/)
- [TUN 入站](https://sing-box.sagernet.org/configuration/inbound/tun/)
- [远程规则集](https://sing-box.sagernet.org/configuration/rule-set/)
- [HTTP Client](https://sing-box.sagernet.org/configuration/shared/http-client/)
- [sing-box API](https://sing-box.sagernet.org/configuration/service/api/)
- [Zashboard](https://github.com/Zephyruso/zashboard)

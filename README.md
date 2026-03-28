# Clash 规则集合

[![License](https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-blue.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/clashhub-net/clash-rules-collection.svg?style=flat-square)](https://github.com/clashhub-net/clash-rules-collection/stargazers)

> Clash 规则集合 - 精选规则集、代理策略、分流配置一站式解决方案
> 
> 持续更新中 | 最后更新: 2026-03-28

**中文** | **[English](README_EN.md)**

---

## 目录

- [为什么需要规则？](#为什么需要规则)
- [规则类型详解](#规则类型详解)
- [推荐规则集](#推荐规则集)
- [规则配置示例](#规则配置示例)
- [分流策略](#分流策略)
- [广告拦截](#广告拦截)
- [常见问题](#常见问题)

---

## 为什么需要规则？

### 规则的作用

| 作用 | 说明 | 重要性 |
|------|------|--------|
| **分流** | 国内直连，海外代理 | ⭐⭐⭐⭐⭐ |
| **广告拦截** | 过滤广告和追踪器 | ⭐⭐⭐⭐ |
| **访问控制** | 控制特定网站访问 | ⭐⭐⭐ |
| **负载均衡** | 多节点自动切换 | ⭐⭐⭐ |

---

## 规则类型详解

### 按类型分类

| 类型 | 说明 | 示例 |
|------|------|------|
| **DOMAIN** | 精确域名 | `google.com` |
| **DOMAIN-SUFFIX** | 域名后缀 | `.netflix.com` |
| **DOMAIN-KEYWORD** | 域名关键词 | `google` |
| **IP-CIDR** | IP 范围 | `10.0.0.0/8` |
| **GEOIP** | 国家/地区 | `CN,US,JP` |
| **PROCESS-NAME** | 进程名 | `WeChat` |

### 按协议分类

| 协议 | 规则前缀 | 说明 |
|------|----------|------|
| Clash | RULE-SET | 支持规则集引用 |
| Surge | RULE-SET | 同 Clash |
| Quantumult X | host-suffix | 需要转换 |

---

## 推荐规则集

### 热门规则集

| 规则名称 | 特点 | 推荐指数 | 链接 |
|----------|------|----------|------|
| **Loyalsoldier** | 综合规则，广告拦截 | ⭐⭐⭐⭐⭐ | [GitHub](https://github.com/Loyalsoldier/clash-rules) |
| **ACL4SSR** | 适配 Clash，功能全面 | ⭐⭐⭐⭐⭐ | [GitHub](https://github.com/ACL4SSR/ACL4SSR) |
| **blackmatrix7** | iOS 规则合集 | ⭐⭐⭐⭐ | [GitHub](https://github.com/blackmatrix7/ios_rule_script) |
| **ConnersHua** | 老牌经典规则 | ⭐⭐⭐⭐ | [GitHub](https://github.com/ConnersHua/Profiles) |

### 按用途选择

| 用途 | 推荐规则 |
|------|----------|
| 日常浏览 | Loyalsoldier + 广告拦截 |
| 流媒体解锁 | ACL4SSR + Netflix 规则 |
| 游戏加速 | 专用游戏规则 |
| 学术上网 | Loyalsoldier + Google 学术 |

---

## 规则配置示例

### 基础配置

```yaml
rule-providers:
  # 拒绝规则
  reject:
    type: http
    behavior: domain
    url: "https://cdn.jsdelivr.net/gh/Loyalsoldier/clash-rules@release/reject.txt"
    path: ./ruleset/reject.yaml
    interval: 86400
  
  # 国内规则
  direct:
    type: http
    behavior: domain
    url: "https://cdn.jsdelivr.net/gh/Loyalsoldier/clash-rules@release/direct.txt"
    path: ./ruleset/direct.yaml
    interval: 86400

rules:
  # 广告拦截
  - RULE-SET,reject,REJECT
  
  # 国内直连
  - RULE-SET,direct,DIRECT
  
  # 中国 IP 直连
  - GEOIP,CN,DIRECT
  
  # 广告域名拦截
  - DOMAIN-KEYWORD,advertisement,REJECT
  
  # 默认代理
  - MATCH,Proxy
```

### 进阶配置

```yaml
# 代理组配置
proxy-groups:
  # 主代理组
  - name: Proxy
    type: select
    proxies:
      - URLTEST-自动选择
      -香港节点
      - 日本节点
      - 美国节点
  
  # 自动测速
  - name: URLTEST-自动选择
    type: url-test
    proxies: []
    url: 'http://www.gstatic.com/generate_204'
    interval: 300
    tolerance: 50
  
  # 负载均衡
  - name: 负载均衡
    type: load-balance
    proxies:
      - 节点A
      - 节点B
      - 节点C
    strategy: round-robin
```

---

## 分流策略

### 场景化分流

| 场景 | 规则策略 |
|------|----------|
| **国内网站** | GEOIP,CN,DIRECT |
| **海外网站** | MATCH,Proxy |
| **流媒体** | DOMAIN-SUFFIX,netflix.com,Netflix |
| **学术搜索** | DOMAIN-SUFFIX,scholar.google.com,Proxy |
| **广告** | RULE-SET,reject,REJECT |

### 常用分流规则

```yaml
# 流媒体分流
- DOMAIN-SUFFIX,netflix.com,Netflix
- DOMAIN-SUFFIX,youtube.com,YouTube
- DOMAIN-SUFFIX,disneyplus.com,Disney+
- DOMAIN-SUFFIX,hbo.com,HBO

# 社交媒体
- DOMAIN-SUFFIX,twitter.com,Proxy
- DOMAIN-SUFFIX,instagram.com,Proxy
- DOMAIN-SUFFIX,facebook.com,Proxy

# AI 工具
- DOMAIN-SUFFIX,openai.com,ChatGPT
- DOMAIN-SUFFIX,anthropic.com,Claude
- DOMAIN-SUFFIX,midjourney.com,Proxy
```

---

## 广告拦截

### 广告规则

```yaml
# 广告域名拦截
- DOMAIN-KEYWORD,advertisement,REJECT
- DOMAIN-KEYWORD,ads,REJECT
- DOMAIN-SUFFIX,doubleclick.net,REJECT
- DOMAIN-SUFFIX,googlesyndication.com,REJECT
```

### 推荐广告规则集

| 规则名称 | 拦截效果 | 链接 |
|----------|----------|------|
| Loyalsoldier Reject | ⭐⭐⭐⭐⭐ | [Link](https://github.com/Loyalsoldier/clash-rules) |
| AdBlock DNS | ⭐⭐⭐⭐ | [Link](https://adblock-dns.io/) |

### DNS 层面的广告拦截

```yaml
dns:
  enable: true
  enhanced-mode: fake-ip
  nameserver:
    - 223.5.5.5
    - 119.29.29.29
  fallback:
    - 8.8.8.8
    - 1.1.1.1
  fallback-filter:
    geoip: true
    ipcidr:
      - 240.0.0.0/4
```

---

## 常见问题

### Q1: 规则不生效？

| 检查项 | 解决方法 |
|--------|----------|
| 规则格式 | 确认 YAML 语法正确 |
| 规则顺序 | 规则从上到下匹配，重要规则放前面 |
| 规则更新 | 定期更新规则集 |

### Q2: 速度变慢？

| 原因 | 解决方法 |
|------|----------|
| 规则过于复杂 | 简化规则 |
| 规则集过大 | 只加载需要的规则 |
| 规则匹配顺序 | 优化规则顺序 |

### Q3: 如何测试规则？

| 方法 | 说明 |
|------|------|
| 日志查看 | 开启 debug 日志观察匹配 |
| 在线测试 | 使用 Clash webdashboard |
| 分节点测试 | 逐个节点测试 |

---

## 代理推荐

| 名称 | 特点 | 价格 | 链接 |
|------|------|------|------|
| ClashVIP | 高性价比，稳定快速 | ¥15/月起 | [官网](https://clashvip.net) |
| ClashHub | 专线优化，游戏加速 | ¥20/月起 | [官网](https://clashhub.net) |
| CFW官方 | 官方推荐，稳定可靠 | ¥25/月起 | [官网](https://clash-for-windows.net) |

- [机场导航](https://nav.clashvip.net)
- [用户社区](https://bbs.clashhub.net)

---

## License

[CC BY-NC-SA 4.0](LICENSE) - 2026

---

<p align="center">
  <a href="https://clashvip.net">ClashVIP</a> |
  <a href="https://clashhub.net">ClashHub</a> |
  <a href="https://clash-for-windows.net">CFW官网</a> |
  <a href="https://nav.clashvip.net">机场导航</a>
</p>

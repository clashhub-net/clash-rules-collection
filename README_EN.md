# Clash Rules Collection

[![License](https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-blue.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/clashhub-net/clash-rules-collection.svg?style=flat-square)](https://github.com/clashhub-net/clash-rules-collection/stargazers)

> Clash Rules Collection - Premium rule sets, routing strategies, and split-proxy configurations
> 
> Continuously Updated | Last Updated: 2026-03-28

**Chinese** | **[English](README_EN.md)**

---

## Table of Contents

- [Why Rules Matter](#why-rules-matter)
- [Rule Types Explained](#rule-types-explained)
- [Recommended Rule Sets](#recommended-rule-sets)
- [Configuration Examples](#configuration-examples)
- [Split Tunneling Strategies](#split-tunneling-strategies)
- [Ad Blocking](#ad-blocking)
- [FAQ](#faq)

---

## Why Rules Matter?

### Benefits of Rules

| Benefit | Description | Importance |
|---------|-------------|-----------|
| **Split Tunneling** | Direct domestic, proxy overseas | ⭐⭐⭐⭐⭐ |
| **Ad Blocking** | Filter ads and trackers | ⭐⭐⭐⭐ |
| **Access Control** | Control specific website access | ⭐⭐⭐ |
| **Load Balancing** | Auto-switch between nodes | ⭐⭐⭐ |

---

## Rule Types Explained

### By Type

| Type | Description | Example |
|------|-------------|---------|
| **DOMAIN** | Exact domain | `google.com` |
| **DOMAIN-SUFFIX** | Domain suffix | `.netflix.com` |
| **DOMAIN-KEYWORD** | Domain keyword | `google` |
| **IP-CIDR** | IP range | `10.0.0.0/8` |
| **GEOIP** | Country/Region | `CN,US,JP` |
| **PROCESS-NAME** | Process name | `WeChat` |

---

## Recommended Rule Sets

### Popular Rule Sets

| Rule Name | Features | Rating | Link |
|-----------|----------|--------|------|
| **Loyalsoldier** | Comprehensive, ad blocking | ⭐⭐⭐⭐⭐ | [GitHub](https://github.com/Loyalsoldier/clash-rules) |
| **ACL4SSR** | Full-featured for Clash | ⭐⭐⭐⭐⭐ | [GitHub](https://github.com/ACL4SSR/ACL4SSR) |
| **blackmatrix7** | iOS rules collection | ⭐⭐⭐⭐ | [GitHub](https://github.com/blackmatrix7/ios_rule_script) |
| **ConnersHua** | Classic rules | ⭐⭐⭐⭐ | [GitHub](https://github.com/ConnersHua/Profiles) |

### By Use Case

| Use Case | Recommended Rules |
|----------|-------------------|
| Daily Browsing | Loyalsoldier + Ad blocking |
| Streaming | ACL4SSR + Netflix rules |
| Gaming | Dedicated gaming rules |
| Academic | Loyalsoldier + Google Scholar |

---

## Configuration Examples

### Basic Configuration

```yaml
rule-providers:
  reject:
    type: http
    behavior: domain
    url: "https://cdn.jsdelivr.net/gh/Loyalsoldier/clash-rules@release/reject.txt"
    path: ./ruleset/reject.yaml
    interval: 86400
  
  direct:
    type: http
    behavior: domain
    url: "https://cdn.jsdelivr.net/gh/Loyalsoldier/clash-rules@release/direct.txt"
    path: ./ruleset/direct.yaml
    interval: 86400

rules:
  - RULE-SET,reject,REJECT
  - RULE-SET,direct,DIRECT
  - GEOIP,CN,DIRECT
  - MATCH,Proxy
```

### Advanced Configuration

```yaml
proxy-groups:
  - name: Proxy
    type: select
    proxies:
      - URLTEST-Auto
      - HK-Node
      - JP-Node
      - US-Node
  
  - name: URLTEST-Auto
    type: url-test
    proxies: []
    url: 'http://www.gstatic.com/generate_204'
    interval: 300
    tolerance: 50
```

---

## Split Tunneling Strategies

### Scenario-Based

| Scenario | Strategy |
|----------|----------|
| Domestic Sites | GEOIP,CN,DIRECT |
| Overseas Sites | MATCH,Proxy |
| Streaming | DOMAIN-SUFFIX,netflix.com,Netflix |
| Academic | DOMAIN-SUFFIX,scholar.google.com,Proxy |
| Ads | RULE-SET,reject,REJECT |

---

## Ad Blocking

### Ad Rules

```yaml
- DOMAIN-KEYWORD,advertisement,REJECT
- DOMAIN-KEYWORD,ads,REJECT
- DOMAIN-SUFFIX,doubleclick.net,REJECT
```

---

## FAQ

### Q1: Rules not working?

| Check | Solution |
|-------|----------|
| Format | Verify YAML syntax |
| Order | Important rules first |
| Update | Regularly update rule sets |

### Q2: Speed slow?

| Cause | Solution |
|-------|----------|
| Complex rules | Simplify rules |
| Large rulesets | Load only needed rules |
| Rule order | Optimize rule order |

---

## VPN Recommendations

| Name | Features | Price | Link |
|------|----------|-------|------|
| ClashVIP | Great value, stable | $2.5/mo | [Website](https://clashvip.net) |
| ClashHub | Optimized, gaming | $3.5/mo | [Website](https://clashhub.net) |
| CFW Official | Official, reliable | $4.5/mo | [Website](https://clash-for-windows.net) |

---

## License

[CC BY-NC-SA 4.0](LICENSE) - 2026

<p align="center">
  <a href="https://clashvip.net">ClashVIP</a> |
  <a href="https://clashhub.net">ClashHub</a> |
  <a href="https://clash-for-windows.net">CFW</a>
</p>

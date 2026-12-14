<div align="center">

# doubidev

**Small, sharp tools for the messy parts of the internet.**

[![Location](https://img.shields.io/badge/Kuala%20Lumpur-MY-2F6FED?style=flat-square&logo=googlemaps&logoColor=white)](#)
[![Focus](https://img.shields.io/badge/Focus-DNS%20%7C%20Routing%20%7C%20Proxy%20Configs-0B7285?style=flat-square)](#)
[![Repo](https://img.shields.io/badge/Repo-surge-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/doubidev/surge)

</div>

---

## What I work on

The unglamorous layer under the internet: DNS, routing, split-tunnel, and the configs that make them predictable.

### Featured: [surge](https://github.com/doubidev/surge)

Proxy configs for **accessing mainland China services from overseas**, for **Surge 6** and **Stash**.

- **DNS**: real-IP split routing with ControlD + AliDNS DoH, so domestic sites resolve to domestic CDN
- **Routing**: LAN → ads → Apple → domestic domains → domestic IPs → overseas → US → fallback
- **Accuracy**: `cncidr` instead of `GEOIP,CN` (GeoIP mislabels domestic cloud blocks as MY/SG/HK)
- **Verified**: CI checks YAML syntax, Surge sections, FINAL position, and node-link leaks

[![Validate](https://github.com/doubidev/surge/actions/workflows/validate.yml/badge.svg)](https://github.com/doubidev/surge/actions/workflows/validate.yml)

---

## How I build

| Principle | In practice |
|---|---|
| **Measure first** | Routing decisions are backed by lookup tables, not hunches |
| **Explain the why** | Config comments carry the reasoning, not just the syntax |
| **Keep it small** | Rule sets over inline rules; lazy groups over constant probing |
| **Verify in CI** | If it can be checked mechanically, it is |

---

<sub>Based in Kuala Lumpur · Issues and PRs welcome on the repo above</sub>

# French targets
 
Curated list of publicly reachable probe targets located in France, or operated by
French networks. Use it as a starting point when you set up a Smokestack instance
and want a meaningful view of latency from your vantage point to the French Internet.
 
These are **suggestions**, not defaults: Smokestack ships with no target
pre-configured. Pick the ones that make sense for your instance and add them from the
back-office (**Targets → Add target**) or through the configuration file.
 
---
 
## Column conventions
 
| Column | Meaning |
| --- | --- |
| **Name** | Label shown on the public page. Keep it short and neutral. |
| **Host** | Hostname or IP literal handed to the probe. Prefer hostnames when the operator publishes a stable one. |
| **Category** | Category the target is filed under in the back-office. Create it first if it does not exist. |
| **Network** | Operator and AS number, when known. |
| **Site** | City or datacentre, when the operator documents it. |
| **Probe** | `icmp`, `icmp6`, `tcp:<port>` or `http`. |
| **Interval** | Suggested probe interval: `30s`, `60s`, `5m` or `10m`. |
| **Notes** | Anycast, IPv6-only, rate limiting, anything a reader should know before trusting the curve. |
 
---
 
## Transit and hosting
 
| Name | Host | Category | Network | Site | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OVHcloud Roubaix | `rbx.proof.ovh.net` | Hosting | OVHcloud — AS16276 | Roubaix | `icmp` | `60s` | Public reachability endpoint |
| OVHcloud Gravelines | `gra.proof.ovh.net` | Hosting | OVHcloud — AS16276 | Gravelines | `icmp` | `60s` | |
| OVHcloud Strasbourg | `sbg.proof.ovh.net` | Hosting | OVHcloud — AS16276 | Strasbourg | `icmp` | `60s` | |
| OVHcloud looking glass | `lg.ovh.net` | Hosting | OVHcloud — AS16276 | Multi-site | `http` | `5m` | Web endpoint, not a latency reference |
| Scaleway Paris | `ping.online.net` | Hosting | Scaleway / Online — AS12876 | Paris (DC3) | `icmp` | `60s` | Also serves iperf3 |
| Gandi | `www.gandi.net` | Hosting | Gandi — AS29169 | Paris | `tcp:443` | `5m` | Front-end may sit behind a CDN |
 
## Internet exchanges
 
| Name | Host | Category | Network | Site | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| France-IX | `www.franceix.net` | IXP | France-IX | Paris | `tcp:443` | `5m` | Website, not the peering LAN |
| Rezopole / LyonIX | `www.rezopole.net` | IXP | Rezopole | Lyon | `tcp:443` | `5m` | |
 
> Peering LAN addresses are not listed here: they are only reachable from members of
> the exchange, and probing them from outside produces nothing useful.
 
## Access providers
 
| Name | Host | Category | Network | Site | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Free | `ftp.free.fr` | Access | Free / Proxad — AS12322 | Paris | `icmp` | `60s` | Long-standing public mirror |
| Orange | `www.orange.fr` | Access | Orange — AS3215 | — | `tcp:443` | `5m` | |
| SFR | `www.sfr.fr` | Access | SFR — AS15557 | — | `tcp:443` | `5m` | |
| Bouygues Telecom | `www.bouyguestelecom.fr` | Access | Bouygues Telecom — AS5410 | — | `tcp:443` | `5m` | |
 
> Consumer ISP web front-ends are frequently CDN-fronted, so what you measure is the
> edge, not the operator's core. Useful as a user-experience signal, misleading as a
> network metric — say so in the notes on your public page.
 
## DNS and registry
 
| Name | Host | Category | Network | Site | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FDN resolver 1 | `ns0.fdn.fr` | DNS | French Data Network | Paris | `icmp` | `60s` | Open resolver, be gentle |
| FDN resolver 2 | `ns1.fdn.fr` | DNS | French Data Network | Paris | `icmp` | `60s` | |
| .fr authoritative | `d.nic.fr` | DNS | Afnic — AS2486 | Anycast | `icmp` | `60s` | Anycast: measures the nearest node |
 
## Research and public sector
 
| Name | Host | Category | Network | Site | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Renater | `www.renater.fr` | Research | Renater — AS2200 | Paris | `tcp:443` | `5m` | National research network |
 
---
 
## Adding a target
 
1. Verify the host actually answers your chosen probe from your vantage point before
   opening a pull request. A target that never replies is worse than no target.
2. One row per target, in the table matching its category. Keep rows alphabetical
   within a table.
3. Only public infrastructure. No customer equipment, no home connections, no host
   whose operator has not made it publicly reachable on purpose.
4. Do not add a target whose operator has asked to be removed. If you are unsure,
   ask them first — a public latency graph naming their network is something they
   should be able to opt out of.
5. Respect the target: `30s` is reserved for infrastructure that is explicitly meant
   to be probed. Everything else starts at `60s` or slower.
Row template to copy:
 
```markdown
| Name | `host.example.fr` | Category | Operator — ASxxxxx | City | `icmp` | `60s` | |
```
 
---
 
## Disclaimer
 
Smokestack does not endorse, control or monitor these hosts, and their operators have
no relationship with the project. Measurements taken against them reflect the path
between **your** probe and the target, including your own transit — they are not a
ranking of the networks listed above and must not be presented as one.
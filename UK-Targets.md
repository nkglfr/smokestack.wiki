# United Kingdom Targets

> **Status: seed page, unverified.** This list was drafted from public knowledge, not
> from measurements. Nobody has yet confirmed that these hosts answer, that the
> operators are correctly attributed, or that these are the targets a local engineer
> would pick. **If you run a probe in United Kingdom, you are more qualified than whoever
> wrote this — please correct it.**

London is a global interconnection hub, so a UK target is often the shortest path from very far away. Do not read low latency as proximity.

Smokestack ships with **no target pre-configured**. Pick what makes sense for your
instance and add it from the back-office (**Targets → Add target**) or through the
configuration file.

See [French Targets](French-Targets) for a worked example of a completed page, and
[Home](Home) for the contribution rules.

---

## What each family measures

**Infrastructure targets** — exchanges, hosting endpoints, registries, research
networks. Closest to a real network measurement.

**Experience targets** — the sites people actually use. Nearly all are CDN-fronted, so
you reach the nearest edge, not the organisation's own network. Most drop ICMP: probe
them over `tcp:443`. The curve tells you what users feel, not how good a company's
network is. Label the two families differently on your public page.

---

## Infrastructure

| Name | Host | Category | Operator | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| LINX | `www.linx.net` | IXP | LINX | `tcp:443` | `5m` | Website, not the peering LAN |
| LONAP | `www.lonap.net` | IXP | LONAP | `tcp:443` | `5m` |  |
| BT | `www.bt.com` | Access | BT | `tcp:443` | `5m` |  |
| Sky | `www.sky.com` | Access | Sky | `tcp:443` | `5m` |  |
| Virgin Media | `www.virginmedia.com` | Access | Virgin Media O2 | `tcp:443` | `5m` |  |
| Nominet | `www.nominet.uk` | DNS / registry | Nominet | `tcp:443` | `5m` | .uk registry |
| Jisc / Janet | `www.jisc.ac.uk` | Research | Jisc | `tcp:443` | `5m` | Research and education network |

## Experience targets

| Name | Host | Category | Operator | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| BBC | `www.bbc.co.uk` | Media | BBC | `tcp:443` | `5m` | Among the most visited UK sites |
| The Guardian | `www.theguardian.com` | Media | Guardian Media | `tcp:443` | `5m` |  |
| Sky News | `news.sky.com` | Media | Sky | `tcp:443` | `5m` |  |
| GOV.UK | `www.gov.uk` | Public services | GDS | `tcp:443` | `5m` | Single government portal |
| NHS | `www.nhs.uk` | Public services | NHS | `tcp:443` | `5m` |  |
| HMRC | `www.tax.service.gov.uk` | Public services | HMRC | `tcp:443` | `10m` | Self-assessment deadline peaks |
| Amazon UK | `www.amazon.co.uk` | Consumer | Amazon | `tcp:443` | `5m` |  |
| Tesco | `www.tesco.com` | Consumer | Tesco | `tcp:443` | `10m` |  |
| Rightmove | `www.rightmove.co.uk` | Consumer | Rightmove | `tcp:443` | `10m` |  |

---

## Before trusting this page

Work through this list and delete it once the page is verified.

- [ ] Every host answers the listed probe from a probe located in United Kingdom
- [ ] Operator names are correct and current (mergers and rebrands are frequent)
- [ ] AS numbers added — deliberately left out rather than guessed
- [ ] Missing exchanges, regional operators and cable landings added
- [ ] Targets that matter locally but are unknown abroad added — these are the reason
      this page exists
- [ ] Dead or renamed hosts removed
- [ ] Intervals sane: nothing below `60s`, `5m` or slower for commercial websites

Sub-minute intervals are for infrastructure explicitly meant to be probed. A fleet of
Smokestack instances hitting a public service every 30 seconds is how this project
ends up on a blocklist.

## Disclaimer

Smokestack does not endorse, control or monitor these hosts, and their operators have
no relationship with the project. Measurements reflect the path between **your** probe
and the target, including your own transit and the target's CDN — they are not a
ranking of the networks, sites or organisations listed above and must not be presented
as one.

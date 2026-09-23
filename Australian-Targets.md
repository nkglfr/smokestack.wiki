# Australia Targets

> **Status: seed page, unverified.** This list was drafted from public knowledge, not
> from measurements. Nobody has yet confirmed that these hosts answer, that the
> operators are correctly attributed, or that these are the targets a local engineer
> would pick. **If you run a probe in Australia, you are more qualified than whoever
> wrote this — please correct it.**

Everything is far away, including other Australian cities. Transpacific and trans-Indian paths dominate international latency, and the NBN shapes the domestic picture — say so on the public page.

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
| IX Australia | `www.ix.asn.au` | IXP | IX Australia | `tcp:443` | `5m` | Website, not the peering LAN |
| Telstra | `www.telstra.com.au` | Access | Telstra | `tcp:443` | `5m` |  |
| Optus | `www.optus.com.au` | Access | Optus | `tcp:443` | `5m` |  |
| Aussie Broadband | `www.aussiebroadband.com.au` | Access | Aussie Broadband | `tcp:443` | `5m` |  |
| NBN Co | `www.nbnco.com.au` | Access | NBN Co | `tcp:443` | `10m` | Wholesale access network |
| auDA | `www.auda.org.au` | DNS / registry | auDA | `tcp:443` | `10m` | .au registry |
| AARNet | `www.aarnet.edu.au` | Research | AARNet | `tcp:443` | `5m` | Research and education network |

## Experience targets

| Name | Host | Category | Operator | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| ABC | `www.abc.net.au` | Media | ABC | `tcp:443` | `5m` |  |
| news.com.au | `www.news.com.au` | Media | News Corp | `tcp:443` | `5m` |  |
| Nine | `www.9news.com.au` | Media | Nine | `tcp:443` | `10m` |  |
| realestate.com.au | `www.realestate.com.au` | Consumer | REA Group | `tcp:443` | `10m` |  |
| Seek | `www.seek.com.au` | Consumer | Seek | `tcp:443` | `10m` |  |
| Commonwealth Bank | `www.commbank.com.au` | Consumer | CommBank | `tcp:443` | `10m` |  |
| myGov | `my.gov.au` | Public services | Services Australia | `tcp:443` | `10m` |  |
| Australia Post | `auspost.com.au` | Public services | Australia Post | `tcp:443` | `10m` |  |

---

## Before trusting this page

Work through this list and delete it once the page is verified.

- [ ] Every host answers the listed probe from a probe located in Australia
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

# Japan Targets

> **Status: seed page, unverified.** This list was drafted from public knowledge, not
> from measurements. Nobody has yet confirmed that these hosts answer, that the
> operators are correctly attributed, or that these are the targets a local engineer
> would pick. **If you run a probe in Japan, you are more qualified than whoever
> wrote this — please correct it.**

Tokyo and Osaka concentrate almost everything, with dense transpacific capacity. Domestic latency is low and stable, which makes deviations easy to spot.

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
| JPIX | `www.jpix.ad.jp` | IXP | JPIX | `tcp:443` | `5m` | Website, not the peering LAN |
| JPNAP | `www.jpnap.net` | IXP | Internet Multifeed | `tcp:443` | `5m` |  |
| NTT Communications | `www.ntt.com` | Access / transit | NTT | `tcp:443` | `5m` |  |
| KDDI | `www.kddi.com` | Access | KDDI | `tcp:443` | `5m` |  |
| IIJ | `www.iij.ad.jp` | Access / transit | IIJ | `tcp:443` | `5m` |  |
| Sakura Internet | `www.sakura.ad.jp` | Hosting | Sakura Internet | `tcp:443` | `5m` |  |
| JPRS | `jprs.jp` | DNS / registry | JPRS | `tcp:443` | `10m` | .jp registry |
| SINET | `www.sinet.ad.jp` | Research | NII | `tcp:443` | `10m` | Research network |

## Experience targets

| Name | Host | Category | Operator | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Yahoo! Japan | `www.yahoo.co.jp` | Consumer | LY Corporation | `tcp:443` | `5m` | Among the most visited Japanese sites |
| NHK | `www.nhk.or.jp` | Media | NHK | `tcp:443` | `5m` | Spikes on earthquake alerts |
| Rakuten | `www.rakuten.co.jp` | Consumer | Rakuten | `tcp:443` | `5m` |  |
| Amazon Japan | `www.amazon.co.jp` | Consumer | Amazon | `tcp:443` | `5m` |  |
| Mercari | `jp.mercari.com` | Consumer | Mercari | `tcp:443` | `10m` |  |
| Nikkei | `www.nikkei.com` | Media | Nikkei | `tcp:443` | `10m` |  |
| JR East | `www.jreast.co.jp` | Consumer | JR East | `tcp:443` | `10m` |  |

---

## Before trusting this page

Work through this list and delete it once the page is verified.

- [ ] Every host answers the listed probe from a probe located in Japan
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

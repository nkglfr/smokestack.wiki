# Côte d'Ivoire Targets

> **Status: seed page, unverified.** This list was drafted from public knowledge, not
> from measurements. Nobody has yet confirmed that these hosts answer, that the
> operators are correctly attributed, or that these are the targets a local engineer
> would pick. **If you run a probe in Côte d'Ivoire, you are more qualified than whoever
> wrote this — please correct it.**

Abidjan is a major regional hub and cable landing. As elsewhere in West Africa, the interesting question is how much traffic stays local versus transiting Europe.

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
| Orange Côte d'Ivoire | `www.orange.ci` | Access | Orange | `tcp:443` | `5m` |  |
| MTN Côte d'Ivoire | `www.mtn.ci` | Access | MTN | `tcp:443` | `5m` |  |
| Moov Africa CI | `www.moov.ci` | Access | Moov Africa | `tcp:443` | `10m` |  |
| ARTCI | `www.artci.ci` | Regulator | ARTCI | `tcp:443` | `10m` | Telecom regulator |

## Experience targets

| Name | Host | Category | Operator | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Abidjan.net | `news.abidjan.net` | Media | Abidjan.net | `tcp:443` | `5m` | Among the most visited Ivorian sites |
| RTI | `www.rti.ci` | Media | RTI | `tcp:443` | `10m` | Public broadcaster |
| Fraternité Matin | `www.fratmat.info` | Media | Fraternité Matin | `tcp:443` | `10m` |  |
| Jumia CI | `www.jumia.ci` | Consumer | Jumia | `tcp:443` | `10m` |  |
| DGI | `www.dgi.gouv.ci` | Public services | DGI | `tcp:443` | `10m` |  |
| SNEDAI | `www.snedai.com` | Public services | SNEDAI | `tcp:443` | `10m` |  |

---

## Before trusting this page

Work through this list and delete it once the page is verified.

- [ ] Every host answers the listed probe from a probe located in Côte d'Ivoire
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

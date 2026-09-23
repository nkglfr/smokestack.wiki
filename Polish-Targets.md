# Poland Targets

> **Status: seed page, unverified.** This list was drafted from public knowledge, not
> from measurements. Nobody has yet confirmed that these hosts answer, that the
> operators are correctly attributed, or that these are the targets a local engineer
> would pick. **If you run a probe in Poland, you are more qualified than whoever
> wrote this — please correct it.**

A large domestic market with strong local platforms; global brands are not a good proxy for what Polish users actually load.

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
| PLIX | `www.plix.pl` | IXP | PLIX | `tcp:443` | `5m` | Website, not the peering LAN |
| Orange Polska | `www.orange.pl` | Access | Orange | `tcp:443` | `5m` |  |
| Play | `www.play.pl` | Access | Play | `tcp:443` | `5m` |  |
| Plus | `www.plus.pl` | Access | Polkomtel | `tcp:443` | `5m` |  |
| NASK | `www.nask.pl` | DNS / registry | NASK | `tcp:443` | `5m` | .pl registry |
| PIONIER | `www.pionier.net.pl` | Research | PIONIER | `tcp:443` | `5m` | Research network |

## Experience targets

| Name | Host | Category | Operator | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| TVP | `www.tvp.pl` | Media | TVP | `tcp:443` | `5m` |  |
| Onet | `www.onet.pl` | Media | Ringier Axel Springer | `tcp:443` | `5m` | Major portal |
| WP | `www.wp.pl` | Media | Wirtualna Polska | `tcp:443` | `5m` | Major portal |
| Interia | `www.interia.pl` | Media | Interia | `tcp:443` | `10m` |  |
| Allegro | `allegro.pl` | Consumer | Allegro | `tcp:443` | `5m` | Dominant marketplace |
| OLX Poland | `www.olx.pl` | Consumer | OLX | `tcp:443` | `5m` |  |
| gov.pl | `www.gov.pl` | Public services | Government | `tcp:443` | `10m` |  |
| PKP Intercity | `www.intercity.pl` | Consumer | PKP | `tcp:443` | `10m` |  |

---

## Before trusting this page

Work through this list and delete it once the page is verified.

- [ ] Every host answers the listed probe from a probe located in Poland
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

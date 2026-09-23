# Italy Targets

> **Status: seed page, unverified.** This list was drafted from public knowledge, not
> from measurements. Nobody has yet confirmed that these hosts answer, that the
> operators are correctly attributed, or that these are the targets a local engineer
> would pick. **If you run a probe in Italy, you are more qualified than whoever
> wrote this — please correct it.**

Milan concentrates the interconnection, Rome and Palermo the submarine landings. North-south asymmetry is real and worth measuring.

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
| MIX Milan | `www.mix-it.net` | IXP | MIX | `tcp:443` | `5m` | Website, not the peering LAN |
| NaMeX | `www.namex.it` | IXP | NaMeX | `tcp:443` | `5m` | Rome |
| TIM | `www.tim.it` | Access | TIM | `tcp:443` | `5m` |  |
| Fastweb | `www.fastweb.it` | Access | Fastweb | `tcp:443` | `5m` |  |
| Vodafone Italy | `www.vodafone.it` | Access | Vodafone | `tcp:443` | `5m` |  |
| Aruba | `www.aruba.it` | Hosting | Aruba | `tcp:443` | `5m` |  |
| Registro .it | `www.nic.it` | DNS / registry | Registro .it | `tcp:443` | `5m` | .it registry |
| GARR | `www.garr.it` | Research | GARR | `tcp:443` | `5m` | Research network |

## Experience targets

| Name | Host | Category | Operator | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| RAI | `www.rai.it` | Media | RAI | `tcp:443` | `5m` |  |
| Corriere della Sera | `www.corriere.it` | Media | RCS | `tcp:443` | `5m` |  |
| la Repubblica | `www.repubblica.it` | Media | GEDI | `tcp:443` | `5m` |  |
| Gazzetta dello Sport | `www.gazzetta.it` | Media | RCS | `tcp:443` | `5m` |  |
| Poste Italiane | `www.poste.it` | Public services | Poste Italiane | `tcp:443` | `5m` |  |
| Agenzia delle Entrate | `www.agenziaentrate.gov.it` | Public services | Agenzia delle Entrate | `tcp:443` | `10m` |  |
| Trenitalia | `www.trenitalia.com` | Consumer | FS Italiane | `tcp:443` | `5m` |  |
| Subito | `www.subito.it` | Consumer | Adevinta | `tcp:443` | `10m` |  |

---

## Before trusting this page

Work through this list and delete it once the page is verified.

- [ ] Every host answers the listed probe from a probe located in Italy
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

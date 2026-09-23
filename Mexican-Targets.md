# Mexico Targets

> **Status: seed page, unverified.** This list was drafted from public knowledge, not
> from measurements. Nobody has yet confirmed that these hosts answer, that the
> operators are correctly attributed, or that these are the targets a local engineer
> would pick. **If you run a probe in Mexico, you are more qualified than whoever
> wrote this — please correct it.**

A large share of Mexican traffic still turns north and peers in Dallas, Miami or Los Angeles. Showing how much stays in-country is the most valuable curve a probe here can produce.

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
| Telmex | `www.telmex.com` | Access | Telmex | `tcp:443` | `5m` |  |
| Izzi | `www.izzi.mx` | Access | Izzi | `tcp:443` | `5m` |  |
| Totalplay | `www.totalplay.com.mx` | Access | Totalplay | `tcp:443` | `5m` |  |
| Telcel | `www.telcel.com` | Access | Telcel | `tcp:443` | `5m` |  |
| NIC México | `www.registry.mx` | DNS / registry | NIC México | `tcp:443` | `10m` | .mx registry |
| CUDI | `www.cudi.edu.mx` | Research | CUDI | `tcp:443` | `10m` | Research network |

## Experience targets

| Name | Host | Category | Operator | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| El Universal | `www.eluniversal.com.mx` | Media | El Universal | `tcp:443` | `5m` |  |
| Milenio | `www.milenio.com` | Media | Milenio | `tcp:443` | `5m` |  |
| Televisa | `www.televisa.com` | Media | TelevisaUnivision | `tcp:443` | `10m` |  |
| Mercado Libre México | `www.mercadolibre.com.mx` | Consumer | Mercado Libre | `tcp:443` | `5m` |  |
| Amazon México | `www.amazon.com.mx` | Consumer | Amazon | `tcp:443` | `5m` |  |
| SAT | `www.sat.gob.mx` | Public services | SAT | `tcp:443` | `10m` | Heavy declaration-season peaks |
| IMSS | `www.imss.gob.mx` | Public services | IMSS | `tcp:443` | `10m` |  |
| CFE | `www.cfe.mx` | Public services | CFE | `tcp:443` | `10m` |  |

---

## Before trusting this page

Work through this list and delete it once the page is verified.

- [ ] Every host answers the listed probe from a probe located in Mexico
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

# Chile Targets

> **Status: seed page, unverified.** This list was drafted from public knowledge, not
> from measurements. Nobody has yet confirmed that these hosts answer, that the
> operators are correctly attributed, or that these are the targets a local engineer
> would pick. **If you run a probe in Chile, you are more qualified than whoever
> wrote this — please correct it.**

A 4300 km strip of country with international capacity concentrated near Valparaíso and Santiago. North-south domestic latency is the story worth telling here.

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
| PIT Chile | `www.pitchile.cl` | IXP | PIT Chile | `tcp:443` | `10m` | Website, not the peering LAN |
| NIC Chile | `www.nic.cl` | DNS / registry | NIC Chile | `tcp:443` | `10m` | .cl registry |
| Entel | `www.entel.cl` | Access | Entel | `tcp:443` | `5m` |  |
| Movistar Chile | `www.movistar.cl` | Access | Telefónica | `tcp:443` | `5m` |  |
| VTR | `www.vtr.com` | Access | VTR | `tcp:443` | `5m` |  |
| REUNA | `www.reuna.cl` | Research | REUNA | `tcp:443` | `10m` | Research network |

## Experience targets

| Name | Host | Category | Operator | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Emol | `www.emol.com` | Media | El Mercurio | `tcp:443` | `5m` |  |
| BioBioChile | `www.biobiochile.cl` | Media | Bío-Bío | `tcp:443` | `5m` |  |
| La Tercera | `www.latercera.com` | Media | Copesa | `tcp:443` | `10m` |  |
| SII | `www.sii.cl` | Public services | SII | `tcp:443` | `10m` | Tax portal, heavy April peaks |
| ChileAtiende | `www.chileatiende.gob.cl` | Public services | Government | `tcp:443` | `10m` |  |
| Falabella | `www.falabella.com` | Consumer | Falabella | `tcp:443` | `5m` |  |
| Mercado Libre Chile | `www.mercadolibre.cl` | Consumer | Mercado Libre | `tcp:443` | `5m` |  |

---

## Before trusting this page

Work through this list and delete it once the page is verified.

- [ ] Every host answers the listed probe from a probe located in Chile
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

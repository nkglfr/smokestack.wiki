# Spain Targets

> **Status: seed page, unverified.** This list was drafted from public knowledge, not
> from measurements. Nobody has yet confirmed that these hosts answer, that the
> operators are correctly attributed, or that these are the targets a local engineer
> would pick. **If you run a probe in Spain, you are more qualified than whoever
> wrote this — please correct it.**

Madrid and Barcelona carry most of the peering; the islands and Ceuta/Melilla see very different paths and deserve their own probes.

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
| ESPANIX | `www.espanix.net` | IXP | ESPANIX | `tcp:443` | `5m` | Madrid; website, not the peering LAN |
| CATNIX | `www.catnix.net` | IXP | CATNIX | `tcp:443` | `5m` | Barcelona |
| Movistar | `www.movistar.es` | Access | Telefónica | `tcp:443` | `5m` |  |
| Orange Spain | `www.orange.es` | Access | Orange | `tcp:443` | `5m` |  |
| Vodafone Spain | `www.vodafone.es` | Access | Vodafone | `tcp:443` | `5m` |  |
| Dominios.es | `www.dominios.es` | DNS / registry | Red.es | `tcp:443` | `10m` | .es registry |
| RedIRIS | `www.rediris.es` | Research | RedIRIS | `tcp:443` | `5m` | Research network |

## Experience targets

| Name | Host | Category | Operator | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| RTVE | `www.rtve.es` | Media | RTVE | `tcp:443` | `5m` |  |
| El País | `elpais.com` | Media | PRISA | `tcp:443` | `5m` |  |
| Marca | `www.marca.com` | Media | Unidad Editorial | `tcp:443` | `5m` | Huge match-day peaks |
| El Mundo | `www.elmundo.es` | Media | Unidad Editorial | `tcp:443` | `5m` |  |
| Agencia Tributaria | `sede.agenciatributaria.gob.es` | Public services | AEAT | `tcp:443` | `10m` | Tax campaign peaks |
| Seguridad Social | `www.seg-social.es` | Public services | Seguridad Social | `tcp:443` | `10m` |  |
| Renfe | `www.renfe.com` | Consumer | Renfe | `tcp:443` | `5m` |  |
| Idealista | `www.idealista.com` | Consumer | Idealista | `tcp:443` | `10m` |  |
| Wallapop | `es.wallapop.com` | Consumer | Wallapop | `tcp:443` | `10m` |  |

---

## Before trusting this page

Work through this list and delete it once the page is verified.

- [ ] Every host answers the listed probe from a probe located in Spain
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

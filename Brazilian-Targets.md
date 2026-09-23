# Brazil Targets

> **Status: seed page, unverified.** This list was drafted from public knowledge, not
> from measurements. Nobody has yet confirmed that these hosts answer, that the
> operators are correctly attributed, or that these are the targets a local engineer
> would pick. **If you run a probe in Brazil, you are more qualified than whoever
> wrote this — please correct it.**

IX.br in São Paulo is one of the largest exchanges in the world and Brazil has unusually good domestic peering. Latency from São Paulo to the north and northeast is a different story, and the more interesting one.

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
| IX.br | `ix.br` | IXP | NIC.br | `tcp:443` | `5m` | São Paulo and 30+ regional sites |
| Registro.br | `registro.br` | DNS / registry | NIC.br | `tcp:443` | `5m` | .br registry |
| RNP | `www.rnp.br` | Research | RNP | `tcp:443` | `5m` | Research network |
| Vivo | `www.vivo.com.br` | Access | Telefônica Brasil | `tcp:443` | `5m` |  |
| Claro | `www.claro.com.br` | Access | Claro | `tcp:443` | `5m` |  |
| Oi | `www.oi.com.br` | Access | Oi | `tcp:443` | `10m` |  |

## Experience targets

| Name | Host | Category | Operator | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Globo | `www.globo.com` | Media | Grupo Globo | `tcp:443` | `5m` | Among the most visited Brazilian sites |
| G1 | `g1.globo.com` | Media | Grupo Globo | `tcp:443` | `5m` |  |
| UOL | `www.uol.com.br` | Media | UOL | `tcp:443` | `5m` |  |
| Mercado Livre | `www.mercadolivre.com.br` | Consumer | Mercado Libre | `tcp:443` | `5m` |  |
| Magazine Luiza | `www.magazineluiza.com.br` | Consumer | Magalu | `tcp:443` | `10m` |  |
| Nubank | `www.nubank.com.br` | Consumer | Nubank | `tcp:443` | `10m` |  |
| gov.br | `www.gov.br` | Public services | Federal government | `tcp:443` | `5m` | Single government portal |
| Correios | `www.correios.com.br` | Public services | Correios | `tcp:443` | `10m` |  |

---

## Before trusting this page

Work through this list and delete it once the page is verified.

- [ ] Every host answers the listed probe from a probe located in Brazil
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

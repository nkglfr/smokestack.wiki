# Senegal Targets

> **Status: seed page, unverified.** This list was drafted from public knowledge, not
> from measurements. Nobody has yet confirmed that these hosts answer, that the
> operators are correctly attributed, or that these are the targets a local engineer
> would pick. **If you run a probe in Senegal, you are more qualified than whoever
> wrote this — please correct it.**

Dakar is a significant West African cable landing point. Domestic peering is improving but a lot of regional traffic still tromboned through Europe — measuring that is one of the most useful things a probe here can do.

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
| Sonatel / Orange | `www.orange.sn` | Access | Sonatel | `tcp:443` | `5m` | Dominant operator |
| Free Sénégal | `www.free.sn` | Access | Free Sénégal | `tcp:443` | `5m` |  |
| Expresso | `www.expressotelecom.sn` | Access | Expresso | `tcp:443` | `10m` |  |
| ARTP | `www.artp.sn` | Regulator | ARTP | `tcp:443` | `10m` | Telecom regulator |
| NIC Senegal | `www.nic.sn` | DNS / registry | NIC Senegal | `tcp:443` | `10m` | .sn registry |

## Experience targets

| Name | Host | Category | Operator | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Seneweb | `www.seneweb.com` | Media | Seneweb | `tcp:443` | `5m` | Among the most visited Senegalese sites |
| Senego | `senego.com` | Media | Senego | `tcp:443` | `5m` |  |
| APS | `aps.sn` | Media | Agence de Presse Sénégalaise | `tcp:443` | `10m` |  |
| RTS | `www.rts.sn` | Media | RTS | `tcp:443` | `10m` | Public broadcaster |
| Wave | `www.wave.com` | Consumer | Wave | `tcp:443` | `5m` | Widely used mobile money |
| UCAD | `www.ucad.sn` | Education | Université Cheikh Anta Diop | `tcp:443` | `10m` |  |
| Impôts et Domaines | `www.impotsetdomaines.gouv.sn` | Public services | DGID | `tcp:443` | `10m` |  |

---

## Before trusting this page

Work through this list and delete it once the page is verified.

- [ ] Every host answers the listed probe from a probe located in Senegal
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

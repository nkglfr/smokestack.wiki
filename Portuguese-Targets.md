# Portugal Targets

> **Status: seed page, unverified.** This list was drafted from public knowledge, not
> from measurements. Nobody has yet confirmed that these hosts answer, that the
> operators are correctly attributed, or that these are the targets a local engineer
> would pick. **If you run a probe in Portugal, you are more qualified than whoever
> wrote this — please correct it.**

Lisbon is a major submarine cable landing towards Africa and South America; probes here often reveal transatlantic routing changes early.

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
| GigaPIX | `www.gigapix.pt` | IXP | GigaPIX | `tcp:443` | `5m` | Website, not the peering LAN |
| MEO | `www.meo.pt` | Access | Altice Portugal | `tcp:443` | `5m` |  |
| NOS | `www.nos.pt` | Access | NOS | `tcp:443` | `5m` |  |
| Vodafone Portugal | `www.vodafone.pt` | Access | Vodafone | `tcp:443` | `5m` |  |
| .PT registry | `www.dns.pt` | DNS / registry | DNS.PT | `tcp:443` | `5m` | .pt registry |
| FCCN | `www.fccn.pt` | Research | FCCN | `tcp:443` | `5m` | RCTS research network |

## Experience targets

| Name | Host | Category | Operator | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| RTP | `www.rtp.pt` | Media | RTP | `tcp:443` | `5m` |  |
| Público | `www.publico.pt` | Media | Público | `tcp:443` | `5m` |  |
| Record | `www.record.pt` | Media | Cofina | `tcp:443` | `5m` |  |
| SAPO | `www.sapo.pt` | Consumer | Altice Portugal | `tcp:443` | `5m` | Long-standing portal |
| OLX Portugal | `www.olx.pt` | Consumer | OLX | `tcp:443` | `10m` |  |
| CTT | `www.ctt.pt` | Public services | CTT | `tcp:443` | `10m` |  |
| Portal das Finanças | `www.portaldasfinancas.gov.pt` | Public services | AT | `tcp:443` | `10m` | Tax season peaks |
| Continente | `www.continente.pt` | Consumer | Sonae | `tcp:443` | `10m` |  |

---

## Before trusting this page

Work through this list and delete it once the page is verified.

- [ ] Every host answers the listed probe from a probe located in Portugal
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

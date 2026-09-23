# Canada Targets

> **Status: seed page, unverified.** This list was drafted from public knowledge, not
> from measurements. Nobody has yet confirmed that these hosts answer, that the
> operators are correctly attributed, or that these are the targets a local engineer
> would pick. **If you run a probe in Canada, you are more qualified than whoever
> wrote this — please correct it.**

A very wide country with a thin east-west backbone and heavy routing through the United States. Probing from several provinces is worth far more than probing several targets from one.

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
| TorIX | `www.torix.ca` | IXP | TorIX | `tcp:443` | `5m` | Toronto; website, not the peering LAN |
| QIX | `www.qix.ca` | IXP | QIX | `tcp:443` | `5m` | Montreal |
| Bell | `www.bell.ca` | Access | Bell | `tcp:443` | `5m` |  |
| Rogers | `www.rogers.com` | Access | Rogers | `tcp:443` | `5m` |  |
| Telus | `www.telus.com` | Access | Telus | `tcp:443` | `5m` |  |
| OVHcloud Beauharnois | `bhs.proof.ovh.net` | Hosting | OVHcloud | `icmp` | `60s` | Large Quebec datacentre |
| CIRA | `www.cira.ca` | DNS / registry | CIRA | `tcp:443` | `5m` | .ca registry |
| CANARIE | `www.canarie.ca` | Research | CANARIE | `tcp:443` | `5m` | Research network |

## Experience targets

| Name | Host | Category | Operator | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| CBC | `www.cbc.ca` | Media | CBC | `tcp:443` | `5m` |  |
| Radio-Canada | `ici.radio-canada.ca` | Media | Radio-Canada | `tcp:443` | `5m` | French-language |
| CTV News | `www.ctvnews.ca` | Media | Bell Media | `tcp:443` | `5m` |  |
| Canada.ca | `www.canada.ca` | Public services | Government of Canada | `tcp:443` | `5m` |  |
| Amazon Canada | `www.amazon.ca` | Consumer | Amazon | `tcp:443` | `5m` |  |
| Canadian Tire | `www.canadiantire.ca` | Consumer | Canadian Tire | `tcp:443` | `10m` |  |
| Air Canada | `www.aircanada.com` | Consumer | Air Canada | `tcp:443` | `10m` |  |

---

## Before trusting this page

Work through this list and delete it once the page is verified.

- [ ] Every host answers the listed probe from a probe located in Canada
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

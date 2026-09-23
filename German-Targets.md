# Germany Targets

> **Status: seed page, unverified.** This list was drafted from public knowledge, not
> from measurements. Nobody has yet confirmed that these hosts answer, that the
> operators are correctly attributed, or that these are the targets a local engineer
> would pick. **If you run a probe in Germany, you are more qualified than whoever
> wrote this — please correct it.**

Germany carries one of the densest peering ecosystems in the world; a probe here usually says more about your own transit than about the target.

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
| DE-CIX Frankfurt | `www.de-cix.net` | IXP | DE-CIX | `tcp:443` | `5m` | Website, not the peering LAN |
| Hetzner Falkenstein | `speed.hetzner.de` | Hosting | Hetzner | `icmp` | `60s` | Public speed-test host |
| IONOS | `www.ionos.de` | Hosting | IONOS | `tcp:443` | `5m` |  |
| Deutsche Telekom | `www.telekom.de` | Access | Deutsche Telekom | `tcp:443` | `5m` |  |
| Vodafone Germany | `www.vodafone.de` | Access | Vodafone | `tcp:443` | `5m` |  |
| 1&1 | `www.1und1.de` | Access | 1&1 | `tcp:443` | `5m` |  |
| DENIC | `www.denic.de` | DNS / registry | DENIC | `tcp:443` | `5m` | .de registry |
| DFN | `www.dfn.de` | Research | DFN | `tcp:443` | `5m` | National research network |

## Experience targets

| Name | Host | Category | Operator | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Tagesschau | `www.tagesschau.de` | Media | ARD | `tcp:443` | `5m` |  |
| ZDF | `www.zdf.de` | Media | ZDF | `tcp:443` | `5m` |  |
| Spiegel | `www.spiegel.de` | Media | Der Spiegel | `tcp:443` | `5m` |  |
| Bild | `www.bild.de` | Media | Axel Springer | `tcp:443` | `5m` |  |
| Otto | `www.otto.de` | Consumer | Otto | `tcp:443` | `5m` |  |
| Kleinanzeigen | `www.kleinanzeigen.de` | Consumer | Kleinanzeigen | `tcp:443` | `5m` |  |
| Web.de | `web.de` | Consumer | United Internet | `tcp:443` | `5m` | Large webmail portal |
| GMX | `www.gmx.net` | Consumer | United Internet | `tcp:443` | `5m` |  |
| Deutsche Bahn | `www.bahn.de` | Consumer | Deutsche Bahn | `tcp:443` | `5m` | Peaks around timetable changes |
| Bund.de | `www.bund.de` | Public services | Federal government | `tcp:443` | `10m` |  |

---

## Before trusting this page

Work through this list and delete it once the page is verified.

- [ ] Every host answers the listed probe from a probe located in Germany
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

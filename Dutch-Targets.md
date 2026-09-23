# Netherlands Targets

> **Status: seed page, unverified.** This list was drafted from public knowledge, not
> from measurements. Nobody has yet confirmed that these hosts answer, that the
> operators are correctly attributed, or that these are the targets a local engineer
> would pick. **If you run a probe in Netherlands, you are more qualified than whoever
> wrote this — please correct it.**

Amsterdam is one of the densest exchange points on the planet. Expect very low latency from most of Europe, and treat that as a property of the location.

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
| AMS-IX | `www.ams-ix.net` | IXP | AMS-IX | `tcp:443` | `5m` | Website, not the peering LAN |
| NL-ix | `www.nl-ix.net` | IXP | NL-ix | `tcp:443` | `5m` |  |
| KPN | `www.kpn.com` | Access | KPN | `tcp:443` | `5m` |  |
| Ziggo | `www.ziggo.nl` | Access | VodafoneZiggo | `tcp:443` | `5m` |  |
| SIDN | `www.sidn.nl` | DNS / registry | SIDN | `tcp:443` | `5m` | .nl registry |
| SURF | `www.surf.nl` | Research | SURF | `tcp:443` | `5m` | Research and education network |

## Experience targets

| Name | Host | Category | Operator | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| NPO | `npo.nl` | Media | NPO | `tcp:443` | `5m` |  |
| NU.nl | `www.nu.nl` | Media | DPG Media | `tcp:443` | `5m` |  |
| De Telegraaf | `www.telegraaf.nl` | Media | Mediahuis | `tcp:443` | `5m` |  |
| Marktplaats | `www.marktplaats.nl` | Consumer | Adevinta | `tcp:443` | `5m` |  |
| bol | `www.bol.com` | Consumer | bol | `tcp:443` | `5m` |  |
| NS | `www.ns.nl` | Consumer | NS | `tcp:443` | `5m` |  |
| DigiD | `digid.nl` | Public services | Logius | `tcp:443` | `10m` | Gateway to most e-government |
| Belastingdienst | `www.belastingdienst.nl` | Public services | Belastingdienst | `tcp:443` | `10m` |  |

---

## Before trusting this page

Work through this list and delete it once the page is verified.

- [ ] Every host answers the listed probe from a probe located in Netherlands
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

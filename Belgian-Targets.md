# Belgium Targets

> **Status: seed page, unverified.** This list was drafted from public knowledge, not
> from measurements. Nobody has yet confirmed that these hosts answer, that the
> operators are correctly attributed, or that these are the targets a local engineer
> would pick. **If you run a probe in Belgium, you are more qualified than whoever
> wrote this — please correct it.**

Small country, two language communities: pick targets from both, or your curves will only describe half the audience.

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
| BNIX | `www.bnix.net` | IXP | BNIX | `tcp:443` | `5m` | Website, not the peering LAN |
| Proximus | `www.proximus.be` | Access | Proximus | `tcp:443` | `5m` |  |
| Telenet | `www.telenet.be` | Access | Telenet | `tcp:443` | `5m` |  |
| Orange Belgium | `www.orange.be` | Access | Orange | `tcp:443` | `5m` |  |
| DNS Belgium | `www.dnsbelgium.be` | DNS / registry | DNS Belgium | `tcp:443` | `5m` | .be registry |
| Belnet | `www.belnet.be` | Research | Belnet | `tcp:443` | `5m` | Research and government network |

## Experience targets

| Name | Host | Category | Operator | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| VRT NWS | `www.vrt.be` | Media | VRT | `tcp:443` | `5m` | Dutch-language public broadcaster |
| RTBF | `www.rtbf.be` | Media | RTBF | `tcp:443` | `5m` | French-language public broadcaster |
| HLN | `www.hln.be` | Media | DPG Media | `tcp:443` | `5m` |  |
| Le Soir | `www.lesoir.be` | Media | Rossel | `tcp:443` | `5m` |  |
| bpost | `www.bpost.be` | Public services | bpost | `tcp:443` | `10m` |  |
| MyMinfin | `www.myminfin.be` | Public services | FPS Finance | `tcp:443` | `10m` | Tax season peaks |
| SNCB / NMBS | `www.belgiantrain.be` | Consumer | SNCB | `tcp:443` | `5m` |  |
| 2dehands / 2ememain | `www.2dehands.be` | Consumer | Adevinta | `tcp:443` | `10m` |  |

---

## Before trusting this page

Work through this list and delete it once the page is verified.

- [ ] Every host answers the listed probe from a probe located in Belgium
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

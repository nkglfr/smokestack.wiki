# Switzerland Targets

> **Status: seed page, unverified.** This list was drafted from public knowledge, not
> from measurements. Nobody has yet confirmed that these hosts answer, that the
> operators are correctly attributed, or that these are the targets a local engineer
> would pick. **If you run a probe in Switzerland, you are more qualified than whoever
> wrote this — please correct it.**

Four language regions and a lot of cross-border transit through Frankfurt and Milan; note which border your path actually crosses.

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
| SwissIX | `www.swissix.ch` | IXP | SwissIX | `tcp:443` | `5m` | Website, not the peering LAN |
| Swisscom | `www.swisscom.ch` | Access | Swisscom | `tcp:443` | `5m` |  |
| Init7 | `www.init7.net` | Access | Init7 | `tcp:443` | `5m` | Operator friendly to measurement |
| Salt | `www.salt.ch` | Access | Salt | `tcp:443` | `5m` |  |
| Infomaniak | `www.infomaniak.com` | Hosting | Infomaniak | `tcp:443` | `5m` | Geneva |
| SWITCH | `www.switch.ch` | Research / registry | SWITCH | `tcp:443` | `5m` | .ch registry and research network |

## Experience targets

| Name | Host | Category | Operator | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| SRF | `www.srf.ch` | Media | SRG SSR | `tcp:443` | `5m` | German-language |
| RTS | `www.rts.ch` | Media | SRG SSR | `tcp:443` | `5m` | French-language |
| 20 Minuten | `www.20min.ch` | Media | TX Group | `tcp:443` | `5m` |  |
| Blick | `www.blick.ch` | Media | Ringier | `tcp:443` | `5m` |  |
| SBB / CFF | `www.sbb.ch` | Consumer | SBB | `tcp:443` | `5m` |  |
| Die Post | `www.post.ch` | Public services | Swiss Post | `tcp:443` | `10m` |  |
| Migros | `www.migros.ch` | Consumer | Migros | `tcp:443` | `10m` |  |
| Ricardo | `www.ricardo.ch` | Consumer | Ricardo | `tcp:443` | `10m` |  |

---

## Before trusting this page

Work through this list and delete it once the page is verified.

- [ ] Every host answers the listed probe from a probe located in Switzerland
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

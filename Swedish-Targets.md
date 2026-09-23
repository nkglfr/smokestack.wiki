# Sweden Targets

> **Status: seed page, unverified.** This list was drafted from public knowledge, not
> from measurements. Nobody has yet confirmed that these hosts answer, that the
> operators are correctly attributed, or that these are the targets a local engineer
> would pick. **If you run a probe in Sweden, you are more qualified than whoever
> wrote this — please correct it.**

Stockholm is the Nordic interconnection hub and Netnod also operates root server infrastructure. Northern Sweden is a long way from it — probe both.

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
| Netnod | `www.netnod.se` | IXP | Netnod | `tcp:443` | `5m` | Also operates i.root-servers.net |
| STHIX | `www.sthix.net` | IXP | STHIX | `tcp:443` | `10m` |  |
| Telia | `www.telia.se` | Access / transit | Telia | `tcp:443` | `5m` |  |
| Tele2 | `www.tele2.se` | Access | Tele2 | `tcp:443` | `5m` |  |
| Bahnhof | `www.bahnhof.se` | Access | Bahnhof | `tcp:443` | `5m` |  |
| Internetstiftelsen | `internetstiftelsen.se` | DNS / registry | Internetstiftelsen | `tcp:443` | `10m` | .se registry |
| SUNET | `www.sunet.se` | Research | SUNET | `tcp:443` | `10m` | Research and education network |

## Experience targets

| Name | Host | Category | Operator | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| SVT | `www.svt.se` | Media | SVT | `tcp:443` | `5m` |  |
| Aftonbladet | `www.aftonbladet.se` | Media | Schibsted | `tcp:443` | `5m` | Among the most visited Swedish sites |
| Expressen | `www.expressen.se` | Media | Bonnier | `tcp:443` | `5m` |  |
| Blocket | `www.blocket.se` | Consumer | Schibsted | `tcp:443` | `5m` |  |
| SJ | `www.sj.se` | Consumer | SJ | `tcp:443` | `10m` |  |
| Skatteverket | `www.skatteverket.se` | Public services | Skatteverket | `tcp:443` | `10m` | Declaration season peaks |
| 1177 | `www.1177.se` | Public services | Inera | `tcp:443` | `10m` | Health services portal |

---

## Before trusting this page

Work through this list and delete it once the page is verified.

- [ ] Every host answers the listed probe from a probe located in Sweden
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

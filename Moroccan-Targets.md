# Morocco Targets

> **Status: seed page, unverified.** This list was drafted from public knowledge, not
> from measurements. Nobody has yet confirmed that these hosts answer, that the
> operators are correctly attributed, or that these are the targets a local engineer
> would pick. **If you run a probe in Morocco, you are more qualified than whoever
> wrote this — please correct it.**

Most international capacity lands near Casablanca and Tangier and transits through Marseille. A Moroccan probe often measures the Mediterranean crossing more than anything domestic — worth stating on the public page.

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
| Maroc Telecom | `www.iam.ma` | Access | Maroc Telecom | `tcp:443` | `5m` |  |
| Inwi | `www.inwi.ma` | Access | Inwi | `tcp:443` | `5m` |  |
| Orange Maroc | `www.orange.ma` | Access | Orange | `tcp:443` | `5m` |  |
| ANRT | `www.anrt.ma` | Regulator | ANRT | `tcp:443` | `10m` | Telecom regulator |
| MARWAN | `www.marwan.ma` | Research | CNRST | `tcp:443` | `10m` | Research and education network |

## Experience targets

| Name | Host | Category | Operator | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Hespress | `www.hespress.com` | Media | Hespress | `tcp:443` | `5m` | One of the most read Moroccan sites |
| 2M | `www.2m.ma` | Media | SOREAD-2M | `tcp:443` | `5m` |  |
| Le360 | `le360.ma` | Media | Le360 | `tcp:443` | `5m` |  |
| Avito | `www.avito.ma` | Consumer | Avito | `tcp:443` | `5m` | Leading classifieds |
| Jumia Morocco | `www.jumia.ma` | Consumer | Jumia | `tcp:443` | `10m` |  |
| Royal Air Maroc | `www.royalairmaroc.com` | Consumer | RAM | `tcp:443` | `10m` |  |
| ONCF | `www.oncf.ma` | Consumer | ONCF | `tcp:443` | `10m` |  |
| Service-Public.ma | `www.service-public.ma` | Public services | Government | `tcp:443` | `10m` |  |

---

## Before trusting this page

Work through this list and delete it once the page is verified.

- [ ] Every host answers the listed probe from a probe located in Morocco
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

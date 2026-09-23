# India Targets

> **Status: seed page, unverified.** This list was drafted from public knowledge, not
> from measurements. Nobody has yet confirmed that these hosts answer, that the
> operators are correctly attributed, or that these are the targets a local engineer
> would pick. **If you run a probe in India, you are more qualified than whoever
> wrote this — please correct it.**

Mumbai and Chennai carry the cable landings, Delhi and Bangalore much of the traffic. Distances are continental: one probe does not describe India.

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
| NIXI | `www.nixi.in` | IXP | NIXI | `tcp:443` | `5m` | National exchange, several cities |
| Jio | `www.jio.com` | Access | Reliance Jio | `tcp:443` | `5m` |  |
| Airtel | `www.airtel.in` | Access | Bharti Airtel | `tcp:443` | `5m` |  |
| BSNL | `www.bsnl.co.in` | Access | BSNL | `tcp:443` | `10m` |  |
| Registry.in | `www.registry.in` | DNS / registry | NIXI | `tcp:443` | `10m` | .in registry |
| ERNET | `www.ernet.in` | Research | ERNET | `tcp:443` | `10m` | Education and research network |

## Experience targets

| Name | Host | Category | Operator | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Times of India | `timesofindia.indiatimes.com` | Media | Times Group | `tcp:443` | `5m` |  |
| NDTV | `www.ndtv.com` | Media | NDTV | `tcp:443` | `5m` |  |
| Hindustan Times | `www.hindustantimes.com` | Media | HT Media | `tcp:443` | `10m` |  |
| Flipkart | `www.flipkart.com` | Consumer | Flipkart | `tcp:443` | `5m` |  |
| Amazon India | `www.amazon.in` | Consumer | Amazon | `tcp:443` | `5m` |  |
| IRCTC | `www.irctc.co.in` | Consumer | IRCTC | `tcp:443` | `5m` | Extreme peaks at ticket release |
| Hotstar | `www.hotstar.com` | Media | JioStar | `tcp:443` | `5m` | Cricket streaming peaks |
| UIDAI | `uidai.gov.in` | Public services | UIDAI | `tcp:443` | `10m` | Aadhaar |

---

## Before trusting this page

Work through this list and delete it once the page is verified.

- [ ] Every host answers the listed probe from a probe located in India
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

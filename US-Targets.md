# United States Targets

> **Status: seed page, unverified.** This list was drafted from public knowledge, not
> from measurements. Nobody has yet confirmed that these hosts answer, that the
> operators are correctly attributed, or that these are the targets a local engineer
> would pick. **If you run a probe in United States, you are more qualified than whoever
> wrote this — please correct it.**

The United States is not one network destination: Ashburn, Dallas, Chicago, Seattle and San Jose behave like separate countries. Pick targets by region, never one 'USA' target.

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
| Seattle IX | `www.seattleix.net` | IXP | SIX | `tcp:443` | `5m` | Website, not the peering LAN |
| DE-CIX New York | `www.de-cix.net` | IXP | DE-CIX | `tcp:443` | `10m` |  |
| Hurricane Electric | `he.net` | Transit | Hurricane Electric | `tcp:443` | `5m` | Looking glass at lg.he.net |
| Lumen | `www.lumen.com` | Transit | Lumen | `tcp:443` | `10m` |  |
| Comcast | `www.xfinity.com` | Access | Comcast | `tcp:443` | `5m` |  |
| AT&T | `www.att.com` | Access | AT&T | `tcp:443` | `5m` |  |
| Verizon | `www.verizon.com` | Access | Verizon | `tcp:443` | `5m` |  |
| Internet2 | `internet2.edu` | Research | Internet2 | `tcp:443` | `10m` | Research and education network |

## Experience targets

| Name | Host | Category | Operator | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Amazon | `www.amazon.com` | Consumer | Amazon | `tcp:443` | `5m` |  |
| Reddit | `www.reddit.com` | Consumer | Reddit | `tcp:443` | `5m` |  |
| Wikipedia | `en.wikipedia.org` | Media | Wikimedia | `tcp:443` | `10m` |  |
| CNN | `www.cnn.com` | Media | Warner Bros. Discovery | `tcp:443` | `5m` |  |
| New York Times | `www.nytimes.com` | Media | NYT | `tcp:443` | `5m` |  |
| ESPN | `www.espn.com` | Media | Disney | `tcp:443` | `5m` | Game-day peaks |
| IRS | `www.irs.gov` | Public services | IRS | `tcp:443` | `10m` | Filing season peaks |
| USPS | `www.usps.com` | Public services | USPS | `tcp:443` | `10m` |  |

---

## Before trusting this page

Work through this list and delete it once the page is verified.

- [ ] Every host answers the listed probe from a probe located in United States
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

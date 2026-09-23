# South Africa Targets

> **Status: seed page, unverified.** This list was drafted from public knowledge, not
> from measurements. Nobody has yet confirmed that these hosts answer, that the
> operators are correctly attributed, or that these are the targets a local engineer
> would pick. **If you run a probe in South Africa, you are more qualified than whoever
> wrote this — please correct it.**

Johannesburg, Cape Town and Durban each land or aggregate differently, and NAPAfrica has pulled a lot of continental traffic back onshore. Measuring whether your path stays in Africa is the point of a probe here.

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
| NAPAfrica | `www.napafrica.net` | IXP | NAPAfrica | `tcp:443` | `5m` | Johannesburg, Cape Town, Durban |
| INX-ZA | `www.inx.net.za` | IXP | INX-ZA | `tcp:443` | `10m` | JINX, CINX, DINX |
| Telkom | `www.telkom.co.za` | Access | Telkom SA | `tcp:443` | `5m` |  |
| Vodacom | `www.vodacom.co.za` | Access | Vodacom | `tcp:443` | `5m` |  |
| MTN South Africa | `www.mtn.co.za` | Access | MTN | `tcp:443` | `5m` |  |
| Afrihost | `www.afrihost.com` | Hosting / access | Afrihost | `tcp:443` | `10m` |  |
| ZADNA | `www.zadna.org.za` | DNS / registry | ZADNA | `tcp:443` | `10m` | .za registry authority |
| TENET | `www.tenet.ac.za` | Research | TENET | `tcp:443` | `10m` | SANReN research network |

## Experience targets

| Name | Host | Category | Operator | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| News24 | `www.news24.com` | Media | Media24 | `tcp:443` | `5m` | Among the most visited South African sites |
| SABC News | `www.sabcnews.com` | Media | SABC | `tcp:443` | `10m` |  |
| IOL | `www.iol.co.za` | Media | Independent Media | `tcp:443` | `10m` |  |
| Takealot | `www.takealot.com` | Consumer | Takealot | `tcp:443` | `5m` |  |
| Capitec | `www.capitecbank.co.za` | Consumer | Capitec | `tcp:443` | `10m` |  |
| SARS | `www.sars.gov.za` | Public services | SARS | `tcp:443` | `10m` | Filing season peaks |
| Eskom | `www.eskom.co.za` | Public services | Eskom | `tcp:443` | `10m` | Traffic spikes during load shedding |

---

## Before trusting this page

Work through this list and delete it once the page is verified.

- [ ] Every host answers the listed probe from a probe located in South Africa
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

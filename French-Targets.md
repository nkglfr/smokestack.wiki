# French Targets
 
Curated list of publicly reachable probe targets located in France, operated by French
networks, or heavily used from France. Use it as a starting point when you set up a
Smokestack instance and want a meaningful view of latency from your vantage point to
the French Internet.
 
These are **suggestions**, not defaults: Smokestack ships with no target
pre-configured. Pick the ones that make sense for your instance and add them from the
back-office (**Targets → Add target**) or through the configuration file.
 
---
 
## Two kinds of target, two kinds of answer
 
Before copying rows, understand what each family actually measures.
 
**Infrastructure targets** — hosting endpoints, DNS, research networks. They answer
ICMP, they sit where the operator says they sit, and the curve reflects the network
path. This is what a latency graph is for.
 
**Experience targets** — the sites and services people use every day. Almost all are
CDN-fronted and anycast, so you reach the nearest edge node, not the company's origin.
Most drop ICMP, so probe them over `tcp:443`. The curve is still useful — it tells you
what your users feel — but it says very little about the named brand's own network, and
a lot about your transit and the CDN's peering.
 
Label them differently on your public page. Conflating the two is how a latency graph
turns into an accusation it cannot support.
 
---
 
## Column conventions
 
| Column | Meaning |
| --- | --- |
| **Name** | Label shown on the public page. Keep it short and neutral. |
| **Host** | Hostname or IP literal handed to the probe. Prefer hostnames when the operator publishes a stable one. |
| **Category** | Category the target is filed under in the back-office. Create it first if it does not exist. |
| **Network** | Operator and AS number, when known. |
| **Site** | City or datacentre, when the operator documents it. |
| **Probe** | `icmp`, `icmp6`, `tcp:<port>` or `http`. |
| **Interval** | Suggested probe interval: `30s`, `60s`, `5m` or `10m`. |
| **Notes** | Anycast, IPv6-only, rate limiting, anything a reader should know before trusting the curve. |
 
---
 
## Infrastructure
 
### Transit and hosting
 
| Name | Host | Category | Network | Site | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OVHcloud Roubaix | `rbx.proof.ovh.net` | Hosting | OVHcloud — AS16276 | Roubaix | `icmp` | `60s` | Public reachability endpoint |
| OVHcloud Gravelines | `gra.proof.ovh.net` | Hosting | OVHcloud — AS16276 | Gravelines | `icmp` | `60s` | |
| OVHcloud Strasbourg | `sbg.proof.ovh.net` | Hosting | OVHcloud — AS16276 | Strasbourg | `icmp` | `60s` | |
| Scaleway Paris | `ping.online.net` | Hosting | Scaleway / Online — AS12876 | Paris (DC3) | `icmp` | `60s` | Also serves iperf3 |
| Gandi | `www.gandi.net` | Hosting | Gandi — AS29169 | Paris | `tcp:443` | `5m` | Front-end may sit behind a CDN |
 
### Internet exchanges
 
| Name | Host | Category | Network | Site | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| France-IX | `www.franceix.net` | IXP | France-IX | Paris | `tcp:443` | `5m` | Website, not the peering LAN |
| Rezopole / LyonIX | `www.rezopole.net` | IXP | Rezopole | Lyon | `tcp:443` | `5m` | |
 
Peering LAN addresses are not listed here: they are only reachable from members of the
exchange, and probing them from outside produces nothing useful.
 
### Access providers
 
| Name | Host | Category | Network | Site | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Free | `ftp.free.fr` | Access | Free / Proxad — AS12322 | Paris | `icmp` | `60s` | Long-standing public mirror |
| Orange | `www.orange.fr` | Access | Orange — AS3215 | — | `tcp:443` | `5m` | |
| SFR | `www.sfr.fr` | Access | SFR — AS15557 | — | `tcp:443` | `5m` | |
| Bouygues Telecom | `www.bouyguestelecom.fr` | Access | Bouygues Telecom — AS5410 | — | `tcp:443` | `5m` | |
 
Consumer ISP web front-ends are frequently CDN-fronted, so what you measure is the
edge, not the operator's core.
 
### DNS and registry
 
| Name | Host | Category | Network | Site | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FDN resolver 1 | `ns0.fdn.fr` | DNS | French Data Network | Paris | `icmp` | `60s` | Open resolver, be gentle |
| FDN resolver 2 | `ns1.fdn.fr` | DNS | French Data Network | Paris | `icmp` | `60s` | |
| .fr authoritative | `d.nic.fr` | DNS | Afnic — AS2486 | Anycast | `icmp` | `60s` | Anycast: measures the nearest node |
| Cloudflare resolver | `1.1.1.1` | DNS | Cloudflare — AS13335 | Anycast | `icmp` | `60s` | Nearest POP, usually Paris or Marseille |
| Google resolver | `8.8.8.8` | DNS | Google — AS15169 | Anycast | `icmp` | `60s` | |
| Quad9 resolver | `9.9.9.9` | DNS | Quad9 — AS19281 | Anycast | `icmp` | `60s` | |
 
### Research and public sector networks
 
| Name | Host | Category | Network | Site | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Renater | `www.renater.fr` | Research | Renater — AS2200 | Paris | `tcp:443` | `5m` | National research network |
 
---
 
## Experience targets
 
Everything below is an **end-user experience** measurement. Read the warning at the top
of this page before publishing these curves.
 
### Public services
 
The French administration moved most of its high-volume services online, and they are
among the most visited sites in the country. Latency to them is a fair proxy for "can
people do their paperwork today".
 
| Name | Host | Category | Operator | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Assurance Maladie | `www.ameli.fr` | Public services | Cnam | `tcp:443` | `5m` | |
| Impôts | `www.impots.gouv.fr` | Public services | DGFiP | `tcp:443` | `5m` | Heavy seasonal peaks in spring |
| Service-Public | `www.service-public.fr` | Public services | DILA | `tcp:443` | `5m` | |
| FranceConnect | `franceconnect.gouv.fr` | Public services | DINUM | `tcp:443` | `5m` | Identity federation, many services depend on it |
| France Travail | `www.francetravail.fr` | Public services | France Travail | `tcp:443` | `5m` | |
| Météo-France | `meteofrance.com` | Public services | Météo-France | `tcp:443` | `5m` | Spikes during weather warnings |
| La Poste | `www.laposte.fr` | Public services | La Poste | `tcp:443` | `5m` | |
 
### French consumer services
 
| Name | Host | Category | Operator | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Leboncoin | `www.leboncoin.fr` | Consumer | Adevinta | `tcp:443` | `5m` | |
| Doctolib | `www.doctolib.fr` | Consumer | Doctolib | `tcp:443` | `5m` | |
| SNCF Connect | `www.sncf-connect.com` | Consumer | SNCF | `tcp:443` | `5m` | Sharp peaks on ticket-release days |
| Vinted | `www.vinted.fr` | Consumer | Vinted | `tcp:443` | `5m` | |
| Cdiscount | `www.cdiscount.com` | Consumer | Cdiscount | `tcp:443` | `5m` | |
| Fnac | `www.fnac.com` | Consumer | Fnac Darty | `tcp:443` | `5m` | |
| BlaBlaCar | `www.blablacar.fr` | Consumer | BlaBlaCar | `tcp:443` | `5m` | |
| Marmiton | `www.marmiton.org` | Consumer | Reworld Media | `tcp:443` | `10m` | |
| Deezer | `www.deezer.com` | Consumer | Deezer | `tcp:443` | `5m` | |
| Qwant | `www.qwant.com` | Consumer | Qwant | `tcp:443` | `5m` | |
 
### French media and broadcast
 
| Name | Host | Category | Operator | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| France Télévisions | `www.france.tv` | Media | France Télévisions | `tcp:443` | `5m` | |
| franceinfo | `www.francetvinfo.fr` | Media | France Télévisions | `tcp:443` | `5m` | |
| TF1 | `www.tf1.fr` | Media | TF1 | `tcp:443` | `5m` | |
| M6 / 6play | `www.6play.fr` | Media | M6 | `tcp:443` | `5m` | |
| Arte | `www.arte.tv` | Media | Arte | `tcp:443` | `5m` | |
| Le Monde | `www.lemonde.fr` | Media | Le Monde | `tcp:443` | `5m` | |
| Le Figaro | `www.lefigaro.fr` | Media | Le Figaro | `tcp:443` | `5m` | |
| Ouest-France | `www.ouest-france.fr` | Media | Ouest-France | `tcp:443` | `5m` | Largest French daily by circulation |
| BFMTV | `www.bfmtv.com` | Media | RMC BFM | `tcp:443` | `5m` | Breaking-news traffic spikes |
| Radio France | `www.radiofrance.fr` | Media | Radio France | `tcp:443` | `10m` | |
 
### Global platforms, as seen from France
 
These are the top of every French audience ranking. All are anycast or CDN-fronted:
you measure the Paris or Marseille edge, and occasionally a foreign one when routing
degrades — which is precisely what makes them worth watching.
 
| Name | Host | Category | Operator | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Google | `www.google.fr` | Global | Google — AS15169 | `tcp:443` | `5m` | |
| YouTube | `www.youtube.com` | Global | Google — AS15169 | `tcp:443` | `5m` | Largest share of French consumer bandwidth |
| Amazon | `www.amazon.fr` | Global | Amazon | `tcp:443` | `5m` | |
| Facebook | `www.facebook.com` | Global | Meta — AS32934 | `tcp:443` | `5m` | |
| Instagram | `www.instagram.com` | Global | Meta — AS32934 | `tcp:443` | `5m` | |
| TikTok | `www.tiktok.com` | Global | ByteDance | `tcp:443` | `5m` | |
| ChatGPT | `chatgpt.com` | Global | OpenAI | `tcp:443` | `5m` | Now near the top of French rankings |
| Netflix | `www.netflix.com` | Global | Netflix | `tcp:443` | `5m` | Delivery itself runs on in-network OCA caches |
| Twitch | `www.twitch.tv` | Global | Amazon | `tcp:443` | `5m` | Evening peaks |
| Wikipedia | `fr.wikipedia.org` | Global | Wikimedia | `tcp:443` | `10m` | Amsterdam or Marseille edge |
| Booking | `www.booking.com` | Global | Booking | `tcp:443` | `10m` | Strong summer seasonality |
 
### CDN edges
 
Probing a CDN directly separates "the site is slow" from "the path to the CDN is slow".
 
| Name | Host | Category | Operator | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Cloudflare | `www.cloudflare.com` | CDN | Cloudflare — AS13335 | `tcp:443` | `5m` | Anycast, nearest POP |
| Fastly | `www.fastly.com` | CDN | Fastly — AS54113 | `tcp:443` | `5m` | Anycast |
| Akamai | `www.akamai.com` | CDN | Akamai — AS20940 | `tcp:443` | `5m` | |
 
### Real-time and gaming
 
Latency-sensitive by nature, so these are the curves users complain about first.
 
| Name | Host | Category | Operator | Probe | Interval | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Steam | `store.steampowered.com` | Gaming | Valve | `tcp:443` | `5m` | |
| Discord | `discord.com` | Gaming | Discord | `tcp:443` | `5m` | |
| PlayStation Network | `www.playstation.com` | Gaming | Sony | `tcp:443` | `10m` | |
| Xbox | `www.xbox.com` | Gaming | Microsoft | `tcp:443` | `10m` | |
| Ubisoft | `www.ubisoft.com` | Gaming | Ubisoft | `tcp:443` | `10m` | French publisher |
 
---
 
## Adding a target
 
1. Verify the host actually answers your chosen probe from your vantage point before
   opening a pull request. A target that never replies is worse than no target.
2. One row per target, in the table matching its category. Keep rows grouped sensibly
   within a table.
3. Only public infrastructure and public services. No customer equipment, no home
   connections, no host whose operator has not made it publicly reachable on purpose.
4. Do not add a target whose operator has asked to be removed. If you are unsure, ask
   them first — a public latency graph naming their network is something they should
   be able to opt out of.
5. Respect the target: `30s` is reserved for infrastructure that is explicitly meant
   to be probed. Everything else starts at `60s` or slower. Experience targets are
   commercial websites, not test endpoints — `5m` or `10m` is plenty, and a fleet of
   Smokestack instances hammering `tcp:443` every 30 seconds is how this project ends
   up on a blocklist.
Row template to copy:
 
```markdown
| Name | `host.example.fr` | Category | Operator — ASxxxxx | City | `icmp` | `60s` | |
```
 
---
 
## Disclaimer
 
Smokestack does not endorse, control or monitor these hosts, and their operators have
no relationship with the project. Measurements taken against them reflect the path
between **your** probe and the target, including your own transit and the target's CDN
— they are not a ranking of the networks, sites or companies listed above and must not
be presented as one.
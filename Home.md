# Smokestack Wiki
 
**Did you like SmokePing? You're going to love Smokestack.**
 
Smokestack measures latency towards the targets you choose, keeps the history, and
draws it on a public page anyone can read — from a single VM to a dedicated box,
installed in minutes.
 
This wiki is the **community side** of the project: the repository holds the code, the
wiki holds everything the code cannot know — which hosts are worth probing, how people
run it in the real world, and what they learned doing it.
 
New here? Start with the [repository README](https://github.com/nkglfr/smokestack),
then come back for the target libraries below.
 
---
 
## Target libraries
 
Smokestack ships with **no target pre-configured**, on purpose: a relevant target list
is local knowledge. Someone running a probe in Lisbon, Nairobi or Osaka knows which
hosts actually say something about their region's connectivity — and that knowledge
belongs here, not hardcoded in the source.
 
| Country or region | Page | Status |
| --- | --- | --- |
| France | [French Targets](French-Targets) | Published |
| Everywhere else | *not written yet* | **Yours to write** |
 
**Wanted:** Germany, Belgium, Switzerland, United Kingdom, Spain, Italy, Netherlands,
Portugal, Poland, Morocco, Senegal, Côte d'Ivoire, Canada, Brazil, India, Japan,
Australia — and anywhere a Smokestack instance ends up running. There is no queue and
no gatekeeping: if your country is missing, it is missing because nobody has written it
yet.
 
### Writing a country page
 
1. Create a page named **`<Country> Targets`**. The slug becomes `<Country>-Targets`,
   matching the French one.
2. Copy the structure of [French Targets](French-Targets): column conventions first,
   then one table per category (transit and hosting, internet exchanges, access
   providers, DNS, research and public sector), then the contribution rules and the
   disclaimer.
3. Fill in what you actually know and have tested. **A short, verified page beats a
   long, speculative one** — three solid targets are a real contribution, twenty
   copy-pasted hostnames are not.
4. Add a row to the table above so people can find your page.
### Ground rules for targets
 
These are not bureaucracy. They are what keeps the project welcome on other people's
networks.
 
| Rule | Why |
| --- | --- |
| Public infrastructure only | No customer equipment, no home connections, no host that was not made publicly reachable on purpose |
| Test before you publish | A target that never answers is worse than no target |
| Be gentle | Sub-minute intervals are for infrastructure explicitly meant to be probed; everything else starts at `60s` or slower |
| Honour opt-outs | If an operator asks to be removed, remove them — no discussion. Unsure whether they would mind? Ask them first |
| Measurements are not rankings | A curve shows the path between one probe and one host, including the probe's own transit. Every page says so, and keeps saying so |
 
---
 
## Other ways to help
 
You do not need to write code to make Smokestack better.
 
| If you have | You can |
| --- | --- |
| A running instance | Share your setup: sizing, storage layout, retention, what broke |
| A language | Translate the public pages — the front-end is multilingual by design |
| A distro or a platform | Write an installation walkthrough for it |
| A network background | Review a target page for accuracy, or explain how to read a curve |
| Five minutes | Fix a typo. Genuinely useful, genuinely welcome |
 
The back-office is English-only; **public-facing pages and documentation are
multilingual**, so translations are always in scope.
 
---
 
## Where to go
 
| Looking for | Go to |
| --- | --- |
| Something is broken | [Issues](https://github.com/nkglfr/smokestack/issues) |
| An idea, a question, a use case | [Discussions](https://github.com/nkglfr/smokestack/discussions) |
| Code, install, configuration | [Repository](https://github.com/nkglfr/smokestack) |
| Targets, guides, field notes | This wiki — just hit **Edit** |
 
---
 
## Editing this wiki
 
Wiki edits land immediately, with no review step. That is deliberate: friction is what
kills documentation. The history is there, nothing is lost, and a page improved by ten
people is worth more than a page written perfectly by one.
 
Write plainly. Prefer what you have verified over what you assume. If you are unsure
about something, say so in the page rather than leaving it out — a documented doubt is
useful, a silent guess is not.
 
Smokestack is released under the Apache 2.0 licence. Contributions to this wiki are
made under the same terms.
 
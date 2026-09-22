<html>
<body>
<!--StartFragment--><html><head></head><body><h1>French Targets</h1>
<p>Curated list of publicly reachable probe targets located in France, operated by French
networks, or heavily used from France. Use it as a starting point when you set up a
Smokestack instance and want a meaningful view of latency from your vantage point to
the French Internet.</p>
<p>These are <strong>suggestions</strong>, not defaults: Smokestack ships with no target
pre-configured. Pick the ones that make sense for your instance and add them from the
back-office (<strong>Targets → Add target</strong>) or through the configuration file.</p>
<hr>
<h2>Two kinds of target, two kinds of answer</h2>
<p>Before copying rows, understand what each family actually measures.</p>
<p><strong>Infrastructure targets</strong> — hosting endpoints, DNS, research networks. They answer
ICMP, they sit where the operator says they sit, and the curve reflects the network
path. This is what a latency graph is for.</p>
<p><strong>Experience targets</strong> — the sites and services people use every day. Almost all are
CDN-fronted and anycast, so you reach the nearest edge node, not the company's origin.
Most drop ICMP, so probe them over <code>tcp:443</code>. The curve is still useful — it tells you
what your users feel — but it says very little about the named brand's own network, and
a lot about your transit and the CDN's peering.</p>
<p>Label them differently on your public page. Conflating the two is how a latency graph
turns into an accusation it cannot support.</p>
<hr>
<h2>Column conventions</h2>

Column | Meaning
-- | --
Name | Label shown on the public page. Keep it short and neutral.
Host | Hostname or IP literal handed to the probe. Prefer hostnames when the operator publishes a stable one.
Category | Category the target is filed under in the back-office. Create it first if it does not exist.
Network | Operator and AS number, when known.
Site | City or datacentre, when the operator documents it.
Probe | icmp, icmp6, tcp:<port> or http.
Interval | Suggested probe interval: 30s, 60s, 5m or 10m.
Notes | Anycast, IPv6-only, rate limiting, anything a reader should know before trusting the curve.


<hr>
<h2>Adding a target</h2>
<ol>
<li>Verify the host actually answers your chosen probe from your vantage point before
opening a pull request. A target that never replies is worse than no target.</li>
<li>One row per target, in the table matching its category. Keep rows grouped sensibly
within a table.</li>
<li>Only public infrastructure and public services. No customer equipment, no home
connections, no host whose operator has not made it publicly reachable on purpose.</li>
<li>Do not add a target whose operator has asked to be removed. If you are unsure, ask
them first — a public latency graph naming their network is something they should
be able to opt out of.</li>
<li>Respect the target: <code>30s</code> is reserved for infrastructure that is explicitly meant
to be probed. Everything else starts at <code>60s</code> or slower. Experience targets are
commercial websites, not test endpoints — <code>5m</code> or <code>10m</code> is plenty, and a fleet of
Smokestack instances hammering <code>tcp:443</code> every 30 seconds is how this project ends
up on a blocklist.</li>
</ol>
<p>Row template to copy:</p>
<pre><code class="language-markdown">| Name | `host.example.fr` | Category | Operator — ASxxxxx | City | `icmp` | `60s` | |
</code></pre>
<hr>
<h2>Disclaimer</h2>
<p>Smokestack does not endorse, control or monitor these hosts, and their operators have
no relationship with the project. Measurements taken against them reflect the path
between <strong>your</strong> probe and the target, including your own transit and the target's CDN
— they are not a ranking of the networks, sites or companies listed above and must not
be presented as one.</p></body></html><!--EndFragment-->
</body>
</html>
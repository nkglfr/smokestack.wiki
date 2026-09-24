<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Configuring targets, and adjusting them</h1>
<p>A target that is badly sized produces noise: loss that is not loss, a median
that mixes machines, red bars that mean nothing. This page explains how to
size a target, how to recognise the three usual kinds of noise, and what to
change.</p>
<hr>
<h2>The four settings</h2>

Setting | What it does | Sensible values
-- | -- | --
Interval | Time between two passes | 60 s for most things, 30 s for a link you watch closely, 300 s for a distant or fragile target
Packets | How many probes per pass | 10 is a good default; 20 gives finer percentiles but hits rate limiters harder
Spacing | Delay between two packets of a pass | 200 to 300 ms. Below 100 ms you are testing the target's rate limiter
Timeout | How long a reply is still counted | 1000 ms on a national path, 2000 ms intercontinental


<p>TCP targets open a real connection each time: keep the packet count low, and
prefer a service you are allowed to knock on.</p>
<p><strong>A TCP target reads no HTTP status code.</strong> It opens a connection and times
the handshake. A service answering <code>403</code>, <code>401</code> or <code>500</code> is up and is
measured normally; only a refused connection, a timeout or a name that does
not resolve counts as a failure. If such a target fails while <code>curl</code> works
from the same host, look at the reason shown under its name — a missing port
is the usual cause.</p>
<hr>
<h2>Watching for topology changes</h2>
<p>A transit provider decommissioning a peering degrades nothing measurable:
latency moves by a millisecond or two, and the path is no longer the same.
smokestack records a healthy path once a day, compares it with the previous
one, and notes a change of <strong>AS path</strong> as an event — visible on the graph, in
the log, and used as context if a degradation follows. Nobody is alerted for
it on its own.</p>
<p>Two settings matter:</p>
<ul>
<li><strong>Reference traceroute every</strong>, per target: leave it at the instance
default (24 h) for most things, set 4 h on the paths you watch closely.</li>
<li>The comparison is on AS paths, not addresses: an operator balancing traffic
across parallel links raises nothing.</li>
</ul>
<h2>Let the instance tell you</h2>
<p>Rather than reading graphs, press <strong>Why this loss?</strong> next to a target. It
looks at the shape of the loss over the last 24 hours and names the cause:
one or two packets per burst and never a whole one is a limiter; whole passes
lost is a real outage; several packets at once, spread out, is the path. For
the first case it offers the gentler burst, in one click. For the second it
says plainly that changing the settings would only hide the problem.</p>
<h2>Should this be automatic?</h2>
<p>smokestack deliberately does not retune a target on its own. Changing the
packet count changes the resolution of the loss figure, and changing the
interval changes the shape of the history: a graph that silently retunes
itself is no longer comparable with its own past, which is precisely what a
one-year history is for.</p>
<p>What it does instead is name what it sees — rate limiting, a rotating name, a
path that really loses — and offer the one-click change, so the decision stays
yours and is recorded.</p>
<hr>
<h2>Being warned when it matters</h2>
<p><em>My targets alerting</em> in the back-office sends an alert when one of your
targets stays in incident for longer than you choose (5 minutes by default).
A traceroute is taken the moment the incident opens, and its path, compared
with the last healthy one, travels in the message. There is a silence window
per target so a flapping link does not wake anybody every hour, and an
optional notice when it recovers.</p>
<p>Alerts leave through the channels of <em>Notification channels</em>: email with your
own SMTP settings or the local sendmail, a webhook, Slack, Teams, Telegram,
Twilio (SMS and WhatsApp), OVHcloud SMS, GatewayAPI. Chat and SMS get a
shortened message; email carries the traceroute. Test each channel with the
button next to it.</p>
<p>Alerting has two switches: the global one on that screen, and one per target
(<em>Alerts</em> in the target list). A target left out is still measured and its
incidents still recorded — you simply are not woken up for it. Useful for a
target known to be noisy, a test target, or a destination whose owner you do
not control.</p></body></html><!--EndFragment-->
</body>
</html>
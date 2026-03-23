<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Watch</h1>
<p>Monitor your database in real-time. schema-drift polls the database at a configurable interval and fires callbacks when schema changes are detected.</p>
<hr>
<h2>Basic usage</h2>
<pre><code class="language-python">from schema_drift import SchemaDrift

drift = SchemaDrift("postgresql://localhost/mydb")
drift.watch()  # polls every 60 seconds
</code></pre>
<p>Press <code>Ctrl+C</code> to stop.</p>
<hr>
<h2>Callbacks</h2>
<pre><code class="language-python">def on_change(diff):
    print("Schema changed!")
    print(diff)

def on_breaking(diff):
    print("BREAKING CHANGE detected!")
    # page on-call, send alert, etc.

drift.watch(
    interval=30,
    on_change=on_change,
    on_breaking=on_breaking,
)
</code></pre>
<h3>What counts as a breaking change</h3>

change | type
-- | --
table dropped | ❌ breaking
column dropped | ❌ breaking
column type changed | ❌ breaking
table added | ✅ safe
column added | ✅ safe
index added | ✅ safe


<hr>
<h2>CLI</h2>
<pre><code class="language-bash">schema-drift --db ./mydb.sqlite watch
schema-drift --db ./mydb.sqlite watch --interval 30
schema-drift --db ./mydb.sqlite watch --no-snapshot
schema-drift --db ./mydb.sqlite watch --message "auto"
</code></pre>
<hr>
<h2>Slack notifications</h2>
<p>Combine watch with Slack to get notified automatically:</p>
<pre><code class="language-python">from schema_drift.integrations.slack import make_notifier, SlackNotifier

# Simple — notify on every change
notifier = make_notifier("https://hooks.slack.com/services/...")
drift.watch(on_change=notifier)

# Advanced — separate callbacks for safe and breaking changes
notifier = SlackNotifier(
    webhook_url="https://hooks.slack.com/services/...",
    mention_on_breaking="@channel",
)
drift.watch(
    on_change=notifier.on_change,
    on_breaking=notifier.on_breaking,
)
</code></pre>
<hr>
<h2>Baseline snapshot</h2>
<p>If no snapshots exist when <code>watch()</code> is called, a baseline snapshot is automatically created before monitoring begins.</p>
<pre><code>no snapshots found — taking baseline...
snapshot  3bf0e4e34d16  2026-03-20
         baseline (watch)
         2 tables, 5 columns
watching  polling every 60s — press Ctrl+C to stop
</code></pre>
<hr>
<h2>Next steps</h2>
<ul>
<li>[[Integrations]] — Slack, Alembic, Django, team approvals</li>
<li>[[CLI-Reference]] — all watch options</li>
</ul></body></html><!--EndFragment-->
</body>
</html>
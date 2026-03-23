<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Integrations</h1>
<hr>
<h2>Alembic</h2>
<p>Automatically snapshot after every Alembic migration.</p>
<h3>Setup</h3>
<p>In your <code>env.py</code> (the file where you call <code>context.run_migrations()</code>):</p>
<pre><code class="language-python">from schema_drift import SchemaDrift
from schema_drift.integrations.alembic import register

drift = SchemaDrift("postgresql://localhost/mydb")
register(drift)
</code></pre>
<p>That's it. Every migration will now auto-snapshot.</p>
<h3>Options</h3>
<pre><code class="language-python">register(
    drift,
    message_template="alembic: {revision}",  # {revision} = migration ID
    only_on_upgrade=True,                     # skip downgrades
)
</code></pre>
<h3>SQLAlchemy event hook</h3>
<p>For manual registration using SQLAlchemy events:</p>
<pre><code class="language-python">from sqlalchemy import create_engine, event
from schema_drift.integrations.alembic import listener

engine = create_engine("postgresql://localhost/mydb")
event.listen(engine, "after_cursor_execute", listener(drift))
</code></pre>
<hr>
<h2>Django</h2>
<p>Automatically snapshot after <code>manage.py migrate</code>.</p>
<h3>Setup</h3>
<p>In your <code>AppConfig.ready()</code>:</p>
<pre><code class="language-python"># myapp/apps.py
from django.apps import AppConfig

class MyAppConfig(AppConfig):
    name = "myapp"

    def ready(self):
        from schema_drift import SchemaDrift
        from schema_drift.integrations.django import register

        drift = SchemaDrift("postgresql://localhost/mydb")
        register(drift)
</code></pre>
<h3>Snapshot before and after</h3>
<pre><code class="language-python">from schema_drift.integrations.django import register, register_pre_migrate

register(drift)              # snapshot after migrate
register_pre_migrate(drift)  # snapshot before migrate
</code></pre>
<h3>Options</h3>
<pre><code class="language-python">register(
    drift,
    message_template="django: {app}.{migration}",
    only_on_upgrade=True,  # skip rollbacks
)
</code></pre>
<hr>
<h2>Slack</h2>
<p>Send notifications when schema changes are detected.</p>
<h3>Basic usage</h3>
<pre><code class="language-python">from schema_drift.integrations.slack import notify

diff = drift.snapshot("add users.email")
notify("https://hooks.slack.com/services/...", diff)
</code></pre>
<h3>Only notify on breaking changes</h3>
<pre><code class="language-python">notify(
    "https://hooks.slack.com/services/...",
    diff,
    only_breaking=True,
    mention_on_breaking="@channel",
)
</code></pre>
<h3>Use with watch</h3>
<pre><code class="language-python">from schema_drift.integrations.slack import make_notifier

notifier = make_notifier(
    "https://hooks.slack.com/services/...",
    mention_on_breaking="@channel",
)
drift.watch(on_change=notifier)
</code></pre>
<h3>SlackNotifier class</h3>
<p>For separate handling of safe and breaking changes:</p>
<pre><code class="language-python">from schema_drift.integrations.slack import SlackNotifier

notifier = SlackNotifier(
    webhook_url="https://hooks.slack.com/services/...",
    title="Schema drift detected",
    mention_on_breaking="@channel",
)

drift.watch(
    on_change=notifier.on_change,
    on_breaking=notifier.on_breaking,
)
</code></pre>
<h3>Slack message format</h3>

change | appearance
-- | --
table / column added | ✅ green
table / column dropped | ❌ red (breaking)
column type changed | ⚠️ yellow (breaking)


<hr>
<h2>Team approvals</h2>
<p>Track who reviewed and approved schema changes. Useful for compliance and audit trails.</p>
<h3>Approve a snapshot</h3>
<pre><code class="language-python">from schema_drift.integrations.team import approve

approve(drift, approver="alice", note="reviewed in standup")
approve(drift, snapshot_index=2, approver="bob")
</code></pre>
<h3>Add annotations</h3>
<pre><code class="language-python">from schema_drift.integrations.team import annotate

annotate(drift, note="related to PROJ-123", author="alice")
</code></pre>
<h3>View audit trail</h3>
<pre><code class="language-python">from schema_drift.integrations.team import audit_log

audit_log(drift)
</code></pre>
<p>Output:</p>
<pre><code>audit log  3 snapshots

2026-03-20  3bf0e4e34d16  initial schema  (2t/5c)

2026-03-20  a3f9b2c1d4e5  add users.email  (2t/6c)
  note      related to PROJ-123  — alice
  approved  by alice — reviewed in standup

2026-03-21  cc82a1f3b2d1  add tags table  (3t/9c)
</code></pre>
<h3>CI gate — require approval before deploy</h3>
<pre><code class="language-python">from schema_drift.integrations.team import require_approval

if require_approval(drift):
    print("Schema changes need approval!")
    exit(1)
</code></pre>
<p>Or in GitHub Actions:</p>
<pre><code class="language-yaml">- name: Require schema approval
  run: |
    python -c "
    from schema_drift import SchemaDrift
    from schema_drift.integrations.team import require_approval
    import sys
    drift = SchemaDrift('${{ secrets.SCHEMA_DRIFT_DB }}')
    if require_approval(drift):
        sys.exit(1)
    "
</code></pre>
<hr>
<h2>Next steps</h2>
<ul>
<li>[[GitHub-Actions]] — auto-comment schema diffs on PRs</li>
<li>[[Watch]] — real-time monitoring with Slack notifications</li>
</ul></body></html><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Webhooks</h1>
<p>Send HTTP POST notifications when schema changes are detected. Works with any service that accepts HTTP requests — Discord, PagerDuty, Datadog, your own backend, etc.</p>
<hr>
<h2>Basic usage</h2>
<pre><code class="language-python">from schema_drift.integrations.webhook import notify

diff = drift.snapshot("add users.email")
notify("https://your-service.com/webhook", diff)
</code></pre>
<hr>
<h2>Use with watch</h2>
<pre><code class="language-python">from schema_drift.integrations.webhook import make_notifier

notifier = make_notifier("https://your-service.com/webhook")
drift.watch(on_change=notifier)
</code></pre>
<p>Only notify on breaking changes:</p>
<pre><code class="language-python">notifier = make_notifier(
    "https://your-service.com/webhook",
    only_breaking=True,
)
drift.watch(on_change=notifier)
</code></pre>
<hr>
<h2>WebhookNotifier class</h2>
<p>For separate handling of safe and breaking changes:</p>
<pre><code class="language-python">from schema_drift.integrations.webhook import WebhookNotifier

notifier = WebhookNotifier(
    url="https://your-service.com/webhook",
    secret="my-secret",
)

drift.watch(
    on_change=notifier.on_change,
    on_breaking=notifier.on_breaking,
)
</code></pre>
<hr>
<h2>Payload format</h2>
<pre><code class="language-json">{
  "event": "schema.changed",
  "timestamp": "2026-03-24T10:00:00Z",
  "breaking": false,
  "diff": {
    "tables_added": [],
    "tables_removed": [],
    "columns_added": [
      {"table": "users", "column": "email", "type": "TEXT"}
    ],
    "columns_removed": [],
    "columns_modified": [],
    "indexes_added": [],
    "indexes_removed": []
  },
  "metadata": {}
}
</code></pre>
<h3>Event types</h3>

event | when
-- | --
schema.changed | any schema change (safe)
schema.breaking | breaking change (table/column dropped, type changed)


<hr>
<h2>HMAC-SHA256 signing</h2>
<p>Pass a <code>secret</code> to sign requests. The signature is sent in the <code>X-Schema-Drift-Signature</code> header:</p>
<pre><code class="language-python">notify(
    "https://your-service.com/webhook",
    diff,
    secret="my-secret",
)
</code></pre>
<p>Verify on the receiving end:</p>
<pre><code class="language-python">import hashlib
import hmac

def verify_signature(body: bytes, secret: str, signature: str) -&gt; bool:
    expected = "sha256=" + hmac.new(
        secret.encode(), body, hashlib.sha256
    ).hexdigest()
    return hmac.compare_digest(expected, signature)
</code></pre>
<hr>
<h2>Extra metadata</h2>
<p>Include custom data in every webhook payload:</p>
<pre><code class="language-python">notifier = make_notifier(
    "https://your-service.com/webhook",
    metadata={"env": "production", "service": "myapp"},
)
</code></pre>
<hr>
<h2>Next steps</h2>
<ul>
<li>[[API]] — REST API server</li>
<li>[[Integrations]] — Slack, Alembic, Django, and team approvals</li>
</ul></body></html><!--EndFragment-->
</body>
</html>
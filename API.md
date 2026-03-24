<html>
<body>
<!--StartFragment--><html><head></head><body><h1>API</h1>
<p>schema-drift includes a REST API server built with FastAPI.</p>
<hr>
<h2>Install</h2>
<pre><code class="language-bash">pip install "schema-drift[api] @ git+https://github.com/woxlo1/schema-drift.git"
</code></pre>
<hr>
<h2>Start the API server</h2>
<h3>CLI</h3>
<pre><code class="language-bash">schema-drift --db ./mydb.sqlite api
schema-drift --db ./mydb.sqlite api --port 9000
schema-drift --db ./mydb.sqlite api --host 0.0.0.0 --port 8000
</code></pre>
<h3>Python</h3>
<pre><code class="language-python">from schema_drift.api import serve

serve(".schema-drift.json", db_url="./mydb.sqlite", port=8000)
</code></pre>
<p>Open <code>http://127.0.0.1:8000/docs</code> for the interactive Swagger UI.</p>

option | description | default
-- | -- | --
--host HOST | host to bind to | 127.0.0.1
--port PORT | port to listen on | 8000


<hr>
<h2>Endpoints</h2>
<h3><code>GET /health</code></h3>
<p>Health check.</p>
<pre><code class="language-json">{
  "status": "ok",
  "snapshots": 4,
  "storage": ".schema-drift.json"
}
</code></pre>
<hr>
<h3><code>GET /snapshots</code></h3>
<p>List all snapshots.</p>
<pre><code class="language-json">[
  {
    "index": 0,
    "id": "3bf0e4e34d16",
    "timestamp": "2026-03-20T10:00:00Z",
    "message": "initial schema",
    "stats": {"tables": 2, "columns": 5},
    "has_changes": false,
    "is_breaking": false
  }
]
</code></pre>
<hr>
<h3><code>GET /snapshots/{index}</code></h3>
<p>Get a specific snapshot by index.</p>
<pre><code class="language-bash">GET /snapshots/0    # first snapshot
GET /snapshots/-1   # latest snapshot
</code></pre>
<hr>
<h3><code>POST /snapshots</code></h3>
<p>Take a new snapshot of the current schema.</p>
<p><strong>Request body:</strong></p>
<pre><code class="language-json">{
  "message": "add users.email",
  "db": ""
}
</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "id": "a3f9b2c1d4e5",
  "timestamp": "2026-03-20T11:00:00Z",
  "message": "add users.email",
  "stats": {"tables": 2, "columns": 6},
  "has_changes": true,
  "is_breaking": false,
  "diff": {
    "columns_added": [{"table": "users", "column": "email", ...}]
  }
}
</code></pre>
<hr>
<h3><code>GET /diff</code></h3>
<p>Diff between the last two snapshots.</p>
<pre><code class="language-json">{
  "from": {"id": "3bf0e4e34d16", "timestamp": "2026-03-20T10:00:00Z"},
  "to":   {"id": "a3f9b2c1d4e5", "timestamp": "2026-03-20T11:00:00Z"},
  "has_changes": true,
  "is_breaking": false,
  "diff": {
    "columns_added": [{"table": "users", "column": "email", ...}]
  }
}
</code></pre>
<hr>
<h3><code>GET /diff/{a}/{b}</code></h3>
<p>Diff between two specific snapshots by index.</p>
<pre><code class="language-bash">GET /diff/0/1   # diff between first and second snapshot
GET /diff/0/-1  # diff between first and latest
</code></pre>
<hr>
<h3><code>GET /schema</code></h3>
<p>Get the latest schema.</p>
<pre><code class="language-json">{
  "id": "a3f9b2c1d4e5",
  "timestamp": "2026-03-20T11:00:00Z",
  "message": "add users.email",
  "schema": {
    "users": {
      "columns": {
        "id": {"type": "INTEGER", "nullable": false},
        "name": {"type": "TEXT", "nullable": true},
        "email": {"type": "TEXT", "nullable": true}
      }
    }
  }
}
</code></pre>
<hr>
<h2>Next steps</h2>
<ul>
<li>[[Webhooks]] — HTTP notifications on schema changes</li>
<li>[[Watch]] — real-time monitoring</li>
</ul></body></html><!--EndFragment-->
</body>
</html>
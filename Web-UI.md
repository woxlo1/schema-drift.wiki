<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Web UI</h1>
<p>Browse your snapshot history in the browser with the built-in web interface.</p>
<hr>
<h2>Start the web UI</h2>
<h3>CLI</h3>
<pre><code class="language-bash">schema-drift web
</code></pre>
<p>Then open <code>http://127.0.0.1:8080</code> in your browser.</p>
<h3>Python</h3>
<pre><code class="language-python">from schema_drift.web import serve

serve(".schema-drift.json", port=8080)
</code></pre>
<h3>Options</h3>
<pre><code class="language-bash">schema-drift web --port 9000
schema-drift web --host 0.0.0.0 --port 8080  # expose to network
</code></pre>

option | description | default
-- | -- | --
--host HOST | host to bind to | 127.0.0.1
--port PORT | port to listen on | 8080
--storage FILE | snapshot file to load | .schema-drift.json


<p>Press <code>Ctrl+C</code> to stop.</p>
<hr>
<h2>Features</h2>
<ul>
<li><strong>Timeline view</strong> — all snapshots listed newest first</li>
<li><strong>Stats bar</strong> — total snapshots, tables, and columns at a glance</li>
<li><strong>Diff display</strong> — click any snapshot to expand the diff</li>
<li><strong>Color-coded changes</strong> — green for added, red for removed, yellow for modified</li>
<li><strong>Breaking change badges</strong> — snapshots with destructive changes are flagged</li>
<li><strong>JSON API</strong> — <code>GET /api/history</code> returns the full snapshot history</li>
</ul>
<hr>
<h2>JSON API</h2>
<p>The web UI exposes a simple API endpoint:</p>
<pre><code>GET /api/history
</code></pre>
<p>Returns the full snapshot history as JSON. Useful for building your own dashboards or integrations.</p>
<pre><code class="language-bash">curl http://127.0.0.1:8080/api/history
</code></pre>
<hr>
<h2>Next steps</h2>
<ul>
<li>[[Export]] — export snapshots to JSON, CSV, or SQL files</li>
<li>[[Watch]] — monitor your database in real-time</li>
</ul></body></html><!--EndFragment-->
</body>
</html>
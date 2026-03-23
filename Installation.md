<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Installation</h1>
<h2>Requirements</h2>
<ul>
<li>Python 3.9 or later</li>
</ul>
<hr>
<h2>Basic install</h2>
<pre><code class="language-bash">pip install git+https://github.com/woxlo1/schema-drift.git
</code></pre>
<p>This includes support for <strong>SQLite</strong>, <strong>OpenAPI</strong>, and <strong>JSON Schema</strong> out of the box — no extra dependencies needed.</p>
<hr>
<h2>Database-specific installs</h2>
<h3>PostgreSQL</h3>
<pre><code class="language-bash">pip install "schema-drift[postgres] @ git+https://github.com/woxlo1/schema-drift.git"
</code></pre>
<h3>MySQL / MariaDB</h3>
<pre><code class="language-bash">pip install "schema-drift[mysql] @ git+https://github.com/woxlo1/schema-drift.git"
</code></pre>
<p>MariaDB uses the same driver as MySQL.</p>
<h3>Oracle</h3>
<pre><code class="language-bash">pip install "schema-drift[oracle] @ git+https://github.com/woxlo1/schema-drift.git"
</code></pre>
<hr>
<h2>Optional dependencies</h2>

feature | install
-- | --
YAML support for OpenAPI | pip install pyyaml


<hr>
<h2>Verify installation</h2>
<pre><code class="language-python">import schema_drift
print(schema_drift.__version__)
</code></pre>
<hr>
<h2>Windows note</h2>
<p>If you see a <code>UnicodeDecodeError</code> on Windows, run this before using schema-drift:</p>
<pre><code class="language-powershell">$env:PYTHONUTF8=1
</code></pre>
<hr>
<h2>Next steps</h2>
<ul>
<li>[[Quickstart]] — get up and running in 5 minutes</li>
<li>[[Backends]] — supported databases and connection strings</li>
</ul></body></html><!--EndFragment-->
</body>
</html>
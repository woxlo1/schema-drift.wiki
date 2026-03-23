<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Backends</h1>
<p>schema-drift automatically detects the backend from your connection string.</p>
<hr>
<h2>SQLite</h2>
<p>Built-in — no extra dependencies required.</p>
<pre><code class="language-python">from schema_drift import SchemaDrift

# File path
drift = SchemaDrift("mydb.sqlite")

# In-memory
drift = SchemaDrift(":memory:")

# Existing connection object
import sqlite3
conn = sqlite3.connect("mydb.sqlite")
drift = SchemaDrift(conn)
</code></pre>
<hr>
<h2>PostgreSQL</h2>
<pre><code class="language-bash">pip install "schema-drift[postgres] @ git+https://github.com/woxlo1/schema-drift.git"
</code></pre>
<pre><code class="language-python">drift = SchemaDrift("postgresql://user:pass@localhost/mydb")
drift = SchemaDrift("postgres://user:pass@localhost/mydb")

# Existing psycopg2 connection
import psycopg2
conn = psycopg2.connect("postgresql://user:pass@localhost/mydb")
drift = SchemaDrift(conn)
</code></pre>
<hr>
<h2>MySQL</h2>
<pre><code class="language-bash">pip install "schema-drift[mysql] @ git+https://github.com/woxlo1/schema-drift.git"
</code></pre>
<pre><code class="language-python">drift = SchemaDrift("mysql://user:pass@localhost/mydb")
</code></pre>
<hr>
<h2>MariaDB</h2>
<p>Uses the same driver as MySQL.</p>
<pre><code class="language-bash">pip install "schema-drift[mysql] @ git+https://github.com/woxlo1/schema-drift.git"
</code></pre>
<pre><code class="language-python">drift = SchemaDrift("mariadb://user:pass@localhost/mydb")
</code></pre>
<hr>
<h2>Oracle</h2>
<pre><code class="language-bash">pip install "schema-drift[oracle] @ git+https://github.com/woxlo1/schema-drift.git"
</code></pre>
<pre><code class="language-python">drift = SchemaDrift("oracle://user:pass@localhost/ORCL")
</code></pre>
<hr>
<h2>OpenAPI 3.x</h2>
<p>Track API endpoint changes alongside your database schema.</p>
<pre><code class="language-python"># From a JSON file
drift = SchemaDrift("openapi.json")

# From a YAML file (requires pip install pyyaml)
drift = SchemaDrift("openapi.yaml")

# From a dict
drift = SchemaDrift({"openapi": "3.0.0", "paths": {...}})
</code></pre>
<p>What gets tracked:</p>
<ul>
<li>Endpoints (<code>GET /users</code>, <code>POST /users</code>, etc.)</li>
<li>Parameters</li>
<li>Request bodies</li>
<li>Response schemas</li>
<li>Component schemas</li>
</ul>
<hr>
<h2>JSON Schema</h2>
<pre><code class="language-python"># From a file
drift = SchemaDrift("schema.json")

# From a dict
drift = SchemaDrift({"title": "User", "properties": {...}})
</code></pre>
<p>What gets tracked:</p>
<ul>
<li>Properties</li>
<li>Required fields</li>
<li><code>$defs</code> / <code>definitions</code></li>
</ul>
<hr>
<h2>Explicit db_type</h2>
<p>Override auto-detection by passing <code>db_type</code>:</p>
<pre><code class="language-python">drift = SchemaDrift(conn, db_type="sqlite")
drift = SchemaDrift(conn, db_type="postgres")
drift = SchemaDrift(conn, db_type="mysql")
drift = SchemaDrift(conn, db_type="mariadb")
drift = SchemaDrift(conn, db_type="oracle")
drift = SchemaDrift(conn, db_type="openapi")
drift = SchemaDrift(conn, db_type="jsonschema")
</code></pre>
<hr>
<h2>Summary</h2>

backend | connection string | extra install
-- | -- | --
SQLite | ./mydb.sqlite or :memory: | none
PostgreSQL | postgresql://... | [postgres]
MySQL | mysql://... | [mysql]
MariaDB | mariadb://... | [mysql]
Oracle | oracle://... | [oracle]
OpenAPI | .json / .yaml / dict | none
JSON Schema | .json / dict | none


<hr>
<h2>Next steps</h2>
<ul>
<li>[[CLI-Reference]] — use backends from the command line</li>
<li>[[Integrations]] — connect with Alembic, Django, Slack</li>
</ul></body></html><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Export</h1>
<p>Export any snapshot to JSON, CSV, or SQL.</p>
<hr>
<h2>Python API</h2>
<pre><code class="language-python">from schema_drift import SchemaDrift

drift = SchemaDrift("mydb.sqlite")
drift.snapshot("initial schema")

# Export latest snapshot
print(drift.export_json())
print(drift.export_csv())
print(drift.export_sql())

# Export specific snapshot by index
print(drift.export_sql(index=0, dialect="postgres"))
</code></pre>
<hr>
<h2>JSON</h2>
<pre><code class="language-python">json_str = drift.export_json()
</code></pre>
<p>Output:</p>
<pre><code class="language-json">{
  "users": {
    "columns": {
      "id": {"type": "INTEGER", "nullable": false, "primary_key": true},
      "name": {"type": "TEXT", "nullable": true},
      "email": {"type": "TEXT", "nullable": true}
    },
    "indexes": {}
  }
}
</code></pre>
<hr>
<h2>CSV</h2>
<pre><code class="language-python">csv_str = drift.export_csv()
</code></pre>
<p>Output:</p>
<pre><code>table,column,type,nullable,default
users,id,INTEGER,False,
users,name,TEXT,True,
users,email,TEXT,True,
posts,id,INTEGER,False,
posts,title,TEXT,True,
</code></pre>
<hr>
<h2>SQL</h2>
<pre><code class="language-python">sql_str = drift.export_sql()
sql_str = drift.export_sql(dialect="postgres")
sql_str = drift.export_sql(dialect="mysql")
sql_str = drift.export_sql(dialect="sqlite")
</code></pre>
<p>Output:</p>
<pre><code class="language-sql">CREATE TABLE posts (
  id INTEGER PRIMARY KEY NOT NULL,
  title TEXT,
  user_id INTEGER
);

CREATE TABLE users (
  id INTEGER PRIMARY KEY NOT NULL,
  name TEXT NOT NULL,
  email TEXT
);
</code></pre>
<h3>SQL dialects</h3>

dialect | description
-- | --
generic | standard SQL (default)
postgres | PostgreSQL
mysql | MySQL / MariaDB
sqlite | SQLite


<hr>
<h2>Save to file</h2>
<pre><code class="language-python">from schema_drift.export import save

save(drift.export_json(), "schema.json")
save(drift.export_csv(), "schema.csv")
save(drift.export_sql(dialect="postgres"), "schema.sql")
</code></pre>
<hr>
<h2>CLI</h2>
<pre><code class="language-bash">schema-drift --db ./mydb.sqlite export
schema-drift --db ./mydb.sqlite export --format json
schema-drift --db ./mydb.sqlite export --format csv
schema-drift --db ./mydb.sqlite export --format sql
schema-drift --db ./mydb.sqlite export --format sql --dialect postgres

# Save to file
schema-drift --db ./mydb.sqlite export --format csv &gt; schema.csv
schema-drift --db ./mydb.sqlite export --format sql &gt; schema.sql
</code></pre>
<hr>
<h2>Next steps</h2>
<ul>
<li>[[Web-UI]] — browse snapshots in the browser</li>
<li>[[CLI-Reference]] — all available commands</li>
</ul></body></html><!--EndFragment-->
</body>
</html>
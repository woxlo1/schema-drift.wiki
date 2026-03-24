<html>
<body<html>
<body>
<!--StartFragment--><html><head></head><body><h1>schema-drift</h1>
<blockquote>
<p>Track <strong>why</strong> your schema changed, not just what changed.</p>
</blockquote>
<p><code>schema-drift</code> is a lightweight Python library that records your database schema over time — with messages, diffs, and history — like <code>git log</code> but for your tables.</p>
<p>Migration tools run SQL. <code>schema-drift</code> remembers the story.</p>
<hr>
<h2>Install</h2>
<pre><code class="language-bash">pip install git+https://github.com/woxlo1/schema-drift.git
</code></pre>
<hr>
<h2>Quick example</h2>
<pre><code class="language-python">from schema_drift import SchemaDrift

drift = SchemaDrift("mydb.sqlite")
drift.snapshot("initial schema")

# After ALTER TABLE...
drift.snapshot("add users.email")

drift.log()
drift.diff()
</code></pre>
<hr>
<h2>Pages</h2>

page | description
-- | --
[[Installation]] | How to install schema-drift and optional dependencies
[[Quickstart]] | Get up and running in 5 minutes
[[Backends]] | Supported databases (SQLite, PostgreSQL, MySQL, MariaDB, Oracle, OpenAPI, JSON Schema)
[[CLI-Reference]] | All CLI commands and options
[[Integrations]] | Alembic, Django, Slack, and team approval workflows
[[Web-UI]] | Browse snapshot history in the browser
[[Export]] | Export schemas to JSON, CSV, or SQL
[[Watch]] | Real-time schema monitoring
[[API]] | REST API server
[[Webhooks]] | HTTP webhook notifications
[[GitHub-Actions]] | Auto-comment schema diffs on PRs


<hr>
<h2>Links</h2>
<ul>
<li><a href="https://github.com/woxlo1/schema-drift">GitHub</a></li>
<li><a href="https://github.com/woxlo1/schema-drift/blob/main/CHANGELOG.md">CHANGELOG</a></li>
<li><a href="https://github.com/woxlo1/schema-drift/blob/main/CONTRIBUTING.md">CONTRIBUTING</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html>>
<!--StartFragment--><html><head></head><body><h1>schema-drift</h1>
<blockquote>
<p>Track <strong>why</strong> your schema changed, not just what changed.</p>
</blockquote>
<p><code>schema-drift</code> is a lightweight Python library that records your database schema over time — with messages, diffs, and history — like <code>git log</code> but for your tables.</p>
<p>Migration tools run SQL. <code>schema-drift</code> remembers the story.</p>
<hr>
<h2>Install</h2>
<pre><code class="language-bash">pip install git+https://github.com/woxlo1/schema-drift.git
</code></pre>
<hr>
<h2>Quick example</h2>
<pre><code class="language-python">from schema_drift import SchemaDrift

drift = SchemaDrift("mydb.sqlite")
drift.snapshot("initial schema")

# After ALTER TABLE...
drift.snapshot("add users.email")

drift.log()
drift.diff()
</code></pre>
<hr>
<h2>Pages</h2>

page | description
-- | --
[[Installation]] | How to install schema-drift and optional dependencies
[[Quickstart]] | Get up and running in 5 minutes
[[Backends]] | Supported databases (SQLite, PostgreSQL, MySQL, MariaDB, Oracle, OpenAPI, JSON Schema)
[[CLI-Reference]] | All CLI commands and options
[[Integrations]] | Alembic, Django, Slack, and team approval workflows
[[Web-UI]] | Browse snapshot history in the browser
[[Export]] | Export schemas to JSON, CSV, or SQL
[[Watch]] | Real-time schema monitoring
[[GitHub-Actions]] | Auto-comment schema diffs on PRs


<hr>
<h2>Links</h2>
<ul>
<li><a href="https://github.com/woxlo1/schema-drift">GitHub</a></li>
<li><a href="https://github.com/woxlo1/schema-drift/blob/main/CHANGELOG.md">CHANGELOG</a></li>
<li><a href="https://github.com/woxlo1/schema-drift/blob/main/CONTRIBUTING.md">CONTRIBUTING</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html># schema-drift

> Track **why** your schema changed, not just what changed.

`schema-drift` is a lightweight Python library that records your database schema over time — with messages, diffs, and history — like `git log` but for your tables.

Migration tools run SQL. `schema-drift` remembers the story.

---

## Install

```bash
pip install git+https://github.com/woxlo1/schema-drift.git
```

---

## Quick example

```python
from schema_drift import SchemaDrift

drift = SchemaDrift("mydb.sqlite")
drift.snapshot("initial schema")

# After ALTER TABLE...
drift.snapshot("add users.email")

drift.log()
drift.diff()
```

---

## Pages

| page | description |
| ---- | ----------- |
| [[Installation]] | How to install schema-drift and optional dependencies |
| [[Quickstart]] | Get up and running in 5 minutes |
| [[Backends]] | Supported databases (SQLite, PostgreSQL, MySQL, MariaDB, Oracle, OpenAPI, JSON Schema) |
| [[CLI-Reference]] | All CLI commands and options |
| [[Integrations]] | Alembic, Django, Slack, and team approval workflows |
| [[Web-UI]] | Browse snapshot history in the browser |
| [[Export]] | Export schemas to JSON, CSV, or SQL |
| [[Watch]] | Real-time schema monitoring |
| [[GitHub-Actions]] | Auto-comment schema diffs on PRs |

---

## Supported databases

| database | install |
| -------- | ------- |
| SQLite | built-in |
| PostgreSQL | `pip install "schema-drift[postgres] @ git+https://github.com/woxlo1/schema-drift.git"` |
| MySQL | `pip install "schema-drift[mysql] @ git+https://github.com/woxlo1/schema-drift.git"` |
| MariaDB | `pip install "schema-drift[mysql] @ git+https://github.com/woxlo1/schema-drift.git"` |
| Oracle | `pip install "schema-drift[oracle] @ git+https://github.com/woxlo1/schema-drift.git"` |
| OpenAPI 3.x | built-in |
| JSON Schema | built-in |

---

## Links

- [[GitHub](https://github.com/woxlo1/schema-drift)](https://github.com/woxlo1/schema-drift)
- [[CHANGELOG](https://github.com/woxlo1/schema-drift/blob/main/CHANGELOG.md)](https://github.com/woxlo1/schema-drift/blob/main/CHANGELOG.md)
- [[CONTRIBUTING](https://github.com/woxlo1/schema-drift/blob/main/CONTRIBUTING.md)](https://github.com/woxlo1/schema-drift/blob/main/CONTRIBUTING.md)# schema-drift

> Track **why** your schema changed, not just what changed.

`schema-drift` is a lightweight Python library that records your database schema over time — with messages, diffs, and history — like `git log` but for your tables.

Migration tools run SQL. `schema-drift` remembers the story.

---

## Install

```bash
pip install git+https://github.com/woxlo1/schema-drift.git
```

---

## Quick example

```python
from schema_drift import SchemaDrift

drift = SchemaDrift("mydb.sqlite")
drift.snapshot("initial schema")

# After ALTER TABLE...
drift.snapshot("add users.email")

drift.log()
drift.diff()
```

---

## Pages

| page | description |
| ---- | ----------- |
| [[Installation]] | How to install schema-drift and optional dependencies |
| [[Quickstart]] | Get up and running in 5 minutes |
| [[Backends]] | Supported databases (SQLite, PostgreSQL, MySQL, MariaDB, Oracle, OpenAPI, JSON Schema) |
| [[CLI-Reference]] | All CLI commands and options |
| [[Integrations]] | Alembic, Django, Slack, and team approval workflows |
| [[Web-UI]] | Browse snapshot history in the browser |
| [[Export]] | Export schemas to JSON, CSV, or SQL |
| [[Watch]] | Real-time schema monitoring |
| [[API]] | REST API server |
| [[Webhooks]] | HTTP webhook notifications |
| [[GitHub-Actions]] | Auto-comment schema diffs on PRs |

---

## Supported databases

| database | install |
| -------- | ------- |
| SQLite | built-in |
| PostgreSQL | `pip install "schema-drift[postgres] @ git+https://github.com/woxlo1/schema-drift.git"` |
| MySQL | `pip install "schema-drift[mysql] @ git+https://github.com/woxlo1/schema-drift.git"` |
| MariaDB | `pip install "schema-drift[mysql] @ git+https://github.com/woxlo1/schema-drift.git"` |
| Oracle | `pip install "schema-drift[oracle] @ git+https://github.com/woxlo1/schema-drift.git"` |
| OpenAPI 3.x | built-in |
| JSON Schema | built-in |

---

## Links

- [[GitHub](https://github.com/woxlo1/schema-drift)](https://github.com/woxlo1/schema-drift)
- [[CHANGELOG](https://github.com/woxlo1/schema-drift/blob/main/CHANGELOG.md)](https://github.com/woxlo1/schema-drift/blob/main/CHANGELOG.md)
- [[CONTRIBUTING](https://github.com/woxlo1/schema-drift/blob/main/CONTRIBUTING.md)](https://github.com/woxlo1/schema-drift/blob/main/CONTRIBUTING.md)
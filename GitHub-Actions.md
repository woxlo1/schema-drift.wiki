<html>
<body>
<!--StartFragment--><html><head></head><body><h1>GitHub Actions</h1>
<p>Automatically comment schema diffs on pull requests and fail CI on breaking changes.</p>
<hr>
<h2>Setup</h2>
<h3>1. Add your DB connection as a secret</h3>
<p>Go to <strong>Settings → Secrets and variables → Actions</strong> and add:</p>

name | value
-- | --
SCHEMA_DRIFT_DB | your connection string e.g. postgresql://user:pass@host/mydb


<hr>
<h2>How schemas are compared</h2>
<p>schema-drift looks for snapshots in two ways:</p>
<ol>
<li><strong>From <code>.schema-drift.json</code> in git</strong> — if you commit your snapshot file, it uses the most recent snapshot at each ref</li>
<li><strong>From live DB</strong> — if no snapshot file is found, it connects to <code>SCHEMA_DRIFT_DB</code> and extracts the schema directly</li>
</ol>
<p>The recommended approach is to commit <code>.schema-drift.json</code> and run <code>drift.snapshot()</code> as part of your migration workflow.</p>
<hr>
<h2>CI for automated tests</h2>
<p>The repo also includes a CI workflow that runs tests on every push:</p>
<pre><code class="language-yaml">name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    name: Python ${{ matrix.python-version }}
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.9", "3.10", "3.11", "3.12"]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
      - run: pip install -e ".[dev]"
      - run: pytest tests/ -v --tb=short
</code></pre>
<hr>
<h2>Next steps</h2>
<ul>
<li>[[Integrations]] — Alembic, Django, Slack, and team approvals</li>
<li>[[Quickstart]] — get started with schema-drift</li>
</ul></body></html><!--EndFragment-->
</body>
</html>
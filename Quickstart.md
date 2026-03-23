# Quickstart

Get up and running with schema-drift in 5 minutes.

---

## 1. Install

```bash
pip install git+https://github.com/woxlo1/schema-drift.git
```

## 2. Take your first snapshot

```python
from schema_drift import SchemaDrift

drift = SchemaDrift("mydb.sqlite")
drift.snapshot("initial schema")
```

Output:
```
snapshot  3bf0e4e34d16  2026-03-20
         initial schema
         2 tables, 5 columns
```

## 3. Make a change and snapshot again

```python
import sqlite3

conn = sqlite3.connect("mydb.sqlite")
conn.execute("ALTER TABLE users ADD COLUMN email TEXT")
conn.commit()

drift.snapshot("add users.email")
```

Output:
```
snapshot  a3f9b2c1d4e5  2026-03-20
         add users.email
         2 tables, 6 columns

+ users.email  (TEXT)
```

## 4. View history

```python
drift.log()
```

Output:
```
date         id             tables   cols  message
────────────────────────────────────────────────────────────
2026-03-20   3bf0e4e34d16       2       5  initial schema
2026-03-20   a3f9b2c1d4e5       2       6  add users.email
```

## 5. View diff

```python
drift.diff()
```

Output:
```
+ users.email  (TEXT)
```

---

## CLI quickstart

The same workflow from the terminal:

```bash
# Set DB once
export SCHEMA_DRIFT_DB=./mydb.sqlite

# Snapshot
schema-drift snapshot "initial schema"

# After ALTER TABLE...
schema-drift snapshot "add users.email"

# View history
schema-drift log

# View diff
schema-drift diff
```

---

## Next steps

- [[Backends]] — connect to PostgreSQL, MySQL, MariaDB, Oracle, OpenAPI
- [[CLI-Reference]] — all available commands
- [[Watch]] — monitor your database in real-time
- [[Web-UI]] — browse snapshot history in the browser
# Postgres DB
To use the CLI on a local DB: `psql -U username`

To connect to a specific database locally: `\c database_name`

To use the CLI on the heroku DB: `heroku pg:psql`

To close psql: `\q`

To execute SQL commands from file: `\i filepath`

To show all tables: `\dt`

To show a specific table's structure: `\d table_name`

SQL queries can be executed directly, e.g.: `SELECT * FROM games;`

To connect to the local database in python:
```python
# Replace line creating the DB connection
self._conn = psycopg2.connect(database="go", user="postgres", password="...", host="localhost")
```

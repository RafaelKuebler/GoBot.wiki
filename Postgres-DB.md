# Postgres DB
To use the CLI on a local DB: `psql -U username`

To connect to a specific database locally: `\c database_name`

To use the CLI on the heroku DB: `heroku pg:psql`

To close psql: `\q`

To execute SQL commands from file: `\i filepath`

To show all tables: `\dt`

To show specific table structure: `\d table_name`

SQL queries can be executed directly, e.g.: `SELECT * FROM games;`

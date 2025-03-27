# installing psycopg2
This is a python driver for PostgreSQL. It's not necessary for the dev environment which uses Python's built-in Sqlite3 library, but would be required for the production environment. On linux use `sudo apt install libpq-dev build-essentials` to install the development libraries and headers for PostgreSQL and the GCC compliers used to build the binding.

# PSQL client
Communicate with the database use the [`psql` client](https://www.postgresql.org/docs/current/app-psql.html). On linux use `sudo apt install postgresql-client` and then use `psql <service uri>` to connect. Get the `SERVICE_URI` from the Aiven console overview. To quit enter `\q`, to list databases enter `\l` and to list tables use `\d`.

# SQL commands
A quick way to delete all rows and restart the index, without having to vacuum, is to use [`TRUNCATE`](https://www.postgresql.org/docs/current/sql-truncate.html):

```sql
TRUNCATE <table name> RESTART IDENTITY;
```

You might want to restart the index so that the first record is #1, versus some random number. Although this might break some folks code if they are querying the db by index instead of parameter "Name". Oh well.

# chunking files 
If using the upload helper, you will need to chunk the files into a size small enough to upload in the 3-minute window the server allows before it times out. There is a convenience script in the top level called `chunk_sam_param_tables.py` that takes a single argument, the file to chunk, and returns enumerated files that are chunks of the original file. You can also pass an argument to set the chunking size which defaults to 500 records. Then you can use the upload link on the navbar after logging in first, select the type of parameter and choose the file. Alternately you can use the API or the Django shell to upload records by writing code.
# Installing psycopg2
This is a Python driver for PostgreSQL. It's not necessary for the dev environment which uses Python's built-in Sqlite3 library, but would be required for the production environment. On Linux use `sudo apt install libpq-dev build-essentials` to install the development libraries and headers for PostgreSQL and the GCC compliers used to build the binding. See [PSQL client](#psql-client) & [PostgreSQL](#postgresql) sections below.

# PSQL client
To interact with the database use the [`psql` client](https://www.postgresql.org/docs/current/app-psql.html). On Linux use `sudo apt install postgresql-client` and then use `psql <service uri>` to connect. Get the `SERVICE_URI` from the Aiven console overview. To quit enter `\q`, to list databases enter `\l`, to list tables use `\d`, to list roles use `\du` or `\dg`, and use `\?` for help. You will need `psql` to interact with both the Aiven PostgreSQL database and the local `travis_ci_test` database. See [Database setup](#database-setup) below.

# connect to Django app databaese
To connect to the local database on Ubuntu either use the builtin django commands

```bash
python manage.py dbshell --settings=pvfree.settings.travis
```

or use

```base
sudo -u postgres psql travis_ci_test
```

You should see `travis_ci_test=#`. If you leave off `travis_ci_test` then you will _not_ be able to access the tables. **Note**: you will _not_ be able to log into `psql` as the database user `travis` because in the default PostgreSQL configuration file, only the built-in `postgres` user can make peer connections. Other database users like `travis` can only connect using tcp/ip, which is how Django connects. There is no reason to edit the `/etc/postgresql/16/main/pg_hba.conf` file. **Leave it alone!** There is also a tool called [`pg_conftool`](https://manpages.ubuntu.com/manpages/focal/man1/pg_conftool.1.html) that will show or allow edits to other PostgreSQL configs. EG: `pg_conftool show all` displays PostgreSQL cluster configurations. **Just leave it alone!**

# PostgreSQL
To install on Ubuntu use `sudo apt install postgresql postgresql-contrib libpq-dev` and if not using conda, then also install Python headers `python3-dev` to build any extensions, eg: psycopg2, the Python binding.

# Database setup
Before you can use the database with Django there are a few hoops to jump through.

1. When you install PostgreSQL on Ubuntu it creates a new system user called `postgres` who is the main db admin. (Before you can use postgres you _may_ need to create a system password for the postgres user using the Linux command `sudo passwd postgres` which will prompt you for a password. NOTE: this may not be strictly true. EG: I was able to use the postgres user without setting a system password.)

2. Now you can start the database using `sudo service postgresql start`. You can also check the status with `sudo service postgresql status` or stop the db with `sudo service postgresql stop`.

3. These next steps are super important! You need to create a new database for your Django app and a new db user role with access to the new database. First start psql the postgres command line interface with `sudo -u postgres psql`. You should see the prompt `postgres-#`. You can use `\q` to exit. Also `\l` to list databases and `\du` to list the database user roles which are different from Ubuntu system users. As mentioned earlier, you won't be able to list the database tables.

4. In psql, create a new database for your Django app with `CREATE DATABASE <django-app-dbname>;` and don't forget the semicolon or psql will ignore your input and combine it with the next line.

5. Now create a new user role with `CREATE ROLE <django-app-dbuser> WITH PASSWORD '<django-app-dbpswd>';` and don't forget the single quotes or the semicolon.

6. You need to add the ability to login and create database tables to the new django user. Enter the following lines:

```
ALTER ROLE <django-app-dbuser> WITH LOGIN;
ALTER ROLE <django-app-dbuser> WITH SUPERUSER;
ALTER ROLE <django-app-dbuser> WITH CREATEDB;
```

7. Following the Django PostgreSQL notes alter the role to use UTF8 encoding, set timezone to UTC, and set the default transaction isolation level to "read committed" with these commands:
```
ALTER ROLE <django-app-dbuser> SET client_encoding TO 'UTF8';
ALTER ROLE <django-app-dbuser> SET default_transaction_isolation TO 'read committed';
ALTER ROLE <django-app-dbuser> SET timezone TO 'UTC';
```

8. Finally grant the new user access to the new database with `GRANT ALL PRIVILEGES ON DATABASE <django-app-dbname> TO <django-app-dbuser>;`

9. If you want to edit the database with psql use `sudo -u postgres psql <django-app-dbname>` and you should see the prompt `<django-app-dbname>=#`. You can also list the tables with `\d`.

10. Quit psql with `\q` and restart the database server.

# SQL commands
In `psql` use `\h` to get a list of SQL commands

## delete all table records and restart index
A quick way to delete all rows and restart the index, without having to vacuum, is to use [`TRUNCATE`](https://www.postgresql.org/docs/current/sql-truncate.html):

```sql
TRUNCATE <table name> RESTART IDENTITY;
```

You might want to restart the index so that the first record is #1, versus some random number. Although this might break some folks code if they are querying the db by index instead of parameter "Name". Oh well.

## reset a sequence
After failed attempts to write to the database or after deleting records you may wish to reset the index. The command below resets the index for the CEC Modules table in parameters to 21378. This [SO](https://stackoverflow.com/questions/5342440/reset-auto-increment-counter-in-postgres) answer has many examples.

```sql
ALTER SEQUENCE parameters_cec_module_id_seq RESTART WITH 21378;
```

# chunking files 
If using the upload helper, you will need to chunk the files into a size small enough to upload in the 3-minute window the server allows before it times out. There is a convenience script in the top level called `chunk_sam_param_tables.py` that takes a single argument, the file to chunk, and returns enumerated files that are chunks of the original file. You can also pass an argument to set the chunking size which defaults to 500 records. Then you can use the upload link on the navbar after logging in first, select the type of parameter and choose the file. Alternately you can use the API or the Django shell to upload records by writing code.
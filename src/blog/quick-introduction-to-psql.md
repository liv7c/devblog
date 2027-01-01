---
title: Quick introduction to psql
date: 2027-01-01
topics:
  - database
  - Docker
  - tooling
description: Learn the basics of psql, PostgreSQL's command-line tool. Explore how to connect to a database, understand its structure, and debug permission issues.
keywords:
  - psql
  - PostgreSQL
  - tooling
---

`psql` is PostgreSQL’s official terminal-based frontend. With `psql`, you can run SQL commands against a database, explore its tables, permissions, indexes, and many other things. It is a quick way to interact with, explore, and sometimes debug a database via the command-line interface.
In this post, we’ll explore how to connect to a PostgreSQL instance with `psql`, how to connect with different database users, and a few of the main `psql` commands. We'll look at a permission issue example and how to debug it with the help of `psql`. By the end of the article, you’ll have the basics of `psql` to start using it in your everyday tasks.

## Install and start the example project

We’ll work with a simple PostgreSQL database for a bookshelf application. For now, it contains a few tables for books, users, and tags. We’ll explore and modify it throughout this post.

::: aside
To use the example repository, you **need to have Docker and Docker Compose installed**.
:::

First, clone this [repository](https://github.com/liv7c/psql-intro-example):

```sh
git clone https://github.com/liv7c/psql-intro-example.git

# then cd into it
cd psql-intro-example
```

Make sure Docker is running on your computer. You can either start the database with `make`:

```sh
make up
```

Or you can start the project using Docker Compose directly:

```sh
docker compose up -d
```

Both commands start the database container in a background job (via the `-d` flag).

If you run `docker ps`, you should have one container running on port `5432` by default.

## A quick tour of the example project code

The setup uses two images: [PostgreSQL 18](https://www.postgresql.org/docs/18) and an awesome Go SQL migration tool called [`goose`](https://github.com/pressly/goose). A short-lived container uses `goose` to run the migrations in the `migrations` folder to initialize a few SQL tables with seed data.

## Connect to the database

Whether you use a remotely hosted PostgreSQL or a local instance, there is a **connection string** to connect to the PostgreSQL server that hosts your database. When working with `psql`, you can use this connection string to connect in one go to the database running:

```sh
psql [DATABASE_CONNECTION_STRING]
```

Once connected, you’ll be in the `psql` interactive terminal where you can start writing commands.

To find our database connection string when using Docker, run `docker ps` to list running Docker containers. In the list, you should see a container running `postgres:18.7-alpine` along with the port information (`127.0.0.1:5432->5432/tcp`). The port section indicates that the database is available at `127.0.0.1:5432`. The database created by Docker is called `bookshelf` (as declared in the `compose.yml` file).

To start `psql` with our test database, if you have `psql` installed locally, you can run:

```sh
psql postgres://postgres@127.0.0.1:5432/bookshelf
```

When prompted for a password, type `example`. This is the [default password declared in `compose.yml`](https://github.com/liv7c/psql-intro-example/blob/main/compose.yml#L7).

If you don’t have a local instance of `psql`, use the `psql` that comes with the PostgreSQL container:

```sh
docker compose exec db psql postgres://postgres@127.0.0.1:5432/bookshelf
```

You should now see an interactive prompt for `psql`.

::: aside
For security purposes, it is better practice to leave the password out of the connection string or terminal arguments passed to `psql` to avoid showing passwords in your shell history.
:::

## Explore a database structure with psql meta-commands

In `psql`, you can write SQL commands (and `psql` then acts as an intermediary between you and the Postgres server). But you can also enter meta-commands. `psql` meta-commands start with a backslash `\` preceding a short command name (sometimes just one or two letters long).

With the command `\l`, we can list all the databases available on our PostgreSQL server.

![Terminal output of running \l from within psql. There are 4 databases listed: bookshelf, postgres, template0 and template1.](../img/list_databases.jpg)

The command output shows our database `bookshelf` and its owner. By default, it is the superuser `postgres`.

If you want to connect to another database, you can use `\c` to switch to another database without leaving `psql`.

```sh
\c [DATABASE_NAME]
```

Let’s explore what is available inside bookshelf. Type `\dt` at the `psql` prompt.

![List of database tables inside the bookshelf database. It shows 5 database tables: book_tags, books, goose_db_version, tags, and users.](../img/list_database_tables_dt.jpg)

We can see a list of all the database tables. `goose` has created its own table `goose_db_version` to track database migrations. Let’s dig deeper into the `books` table.

With `\d books`, `psql` shows details about the table columns (type, whether the columns are nullable). It also shows a list of all the indexes created for that table as well as the foreign key constraints.

![Output of \d books. A table lists each column with its type, collation, nullable, and default values. Below the table are its indexes, foreign-key constraints and the tables that reference it.](../img/psql_d_books_output.jpg)

We can use `\d [TABLE_NAME]` for other tables to better understand each table structure.

Beyond tables, we can also check which database roles exist with `\du`.

![Output of \du listing two roles: demo_reader, which has no attributes, and postgres, which has Superuser, Create role, Create DB, Replication, and Bypass RLS.](../img/du_psql_db_users.jpg)

We have two roles: `postgres`, the superuser, and `demo_reader`, a role created during the database container initialization. In an existing project, you’ll generally see different roles with their configured permissions.

One last detail we might be curious about is the extensions our database comes with. Extensions are like plugins that extend PostgreSQL capabilities. We can run `\dx` and see the current list of installed extensions:

![Output of \dx listing one installed extension: plpgsql, version 1.0, in the pg_catalog schema, described as PL/pgSQL procedural language.](../img/list_db_extensions_dx.jpg)

If you run the following SQL command, you can see a list of extensions you could install (if you ever need any of them):

```sql
SELECT * FROM pg_available_extensions;
```

So to recap, we have seen a few commands like:

- `\l`: to list all the databases available.
- `\c [DATABASE_NAME]`: to connect to another database available on the PostgreSQL server.
- `\dt`: to list the database tables.
- `\d [TABLE_NAME]`: to see all the details about a specific table.
- `\du`: to list all the database roles with their attributes.
- `\dx`: to show the installed extensions for our current database.

If you start typing `\d` and then hit your `TAB` key, you should see a whole list of possible commands. You can reference [`psql`’s official documentation](https://www.postgresql.org/docs/current/app-psql.html#APP-PSQL-META-COMMAND-D) if you're ever searching for a specific meta-command.

## Get help from within psql and quit the program

A handy command is `psql`’s help command `\h` for SQL. For instance, if you need a quick reminder about how to create an index, you could run in `psql`:

```sh
\h CREATE INDEX
```

`psql` then prints out a description of what the command does along with a section called `Syntax` that shows you how to structure the SQL command with its different arguments.

If you need help with `psql`’s meta-commands, you can run:

```sh
\?
```

It prints out a list of the meta-commands with a short explanation next to each one.

Finally, to exit `psql`, you can run `\q`.

## Get some information about your current connection

With the command `\conninfo`, when using `psql` version 18 or later, `psql` prints out a table with information about the current connection. It shows the database you’re connected to, the user you’re connected as, and information like the host address and port.

::: aside
If you use `psql` version 17 or older, you’ll get a sentence instead of a table display.
:::

## Improve your display when working with wide tables

With `\x`, you can toggle the expanded display. It helps readability when working with tables with many columns. When the expanded display is `on`, the SQL query results will be displayed vertically instead of horizontally, as shown in the following screenshot:

![Output of SELECT * FROM books with expanded display on. Each book is shown as a separate numbered record, with one column name and its value per line: id, title, author, published_year, and added_by.](../img/expanded_display_psql_x.jpg)

Run `\x` again to turn it off.

## Debug permission issues

When the database was created, the script [`init/01_roles.sql`](https://github.com/liv7c/psql-intro-example/blob/main/init/01_roles.sql) created a second database user. Let’s switch to that user. In your current `psql` session, type:

```sh
\c - demo_reader
```

::: aside
If prompted for a password, enter `example`. It is the password that has been set for both `postgres` and `demo_reader`.
:::

`\c` means ‘connect’. The `-` means that we want to use the current database we’re connected to. `demo_reader` is the database user we want to use as our session user (remember, you can type `\du` to get a list of all the database users available).

You can check with `\conninfo` whether your current user is now `demo_reader`. In the table, the entry ‘Client User’ should have a value of `demo_reader`.

![Output of \conninfo showing a table of connection details. The database is bookshelf, the client user is demo_reader, and superuser is off.](../img/conn_info_after_user_switch.jpg)

Now, let’s try to see how many books we have in our books table:

```sql
SELECT COUNT(*) FROM books;
```

If you follow along, instead of a total count, you should get back an error that looks like this:

```sh
ERROR:  permission denied for table books
```

Our database user `demo_reader` doesn’t have permission to read the `books` table. We can check what access privileges a table has by running `\dp` with the table name:

```sh
\dp books
```

![Output of \dp books in psql, with the access privileges column empty](../img/dp_books_before_grant.jpg)

It shows a table with empty columns, indicating that only default permissions apply. By default, only the table owner has access to a table. Superusers bypass permission checks. In our case, `demo_reader` neither created those tables nor is a superuser. Thus, we need to grant it permissions explicitly to fix the issue.

Let’s see what happens when we explicitly grant `SELECT` access to the `books` table to our demo reader. First, switch to the `postgres` user again (`demo_reader` cannot grant itself more privileges):

```sh
\c - postgres
```

Then, run the query to grant more access:

```sql
GRANT SELECT ON books TO demo_reader;
```

If we run `\dp books` again, we should see that our `demo_reader` now appears in the access privileges column with the `r` indicating `read` access. `/postgres` indicates the user `postgres` granted the read access.

![psql output of \dp books, with access privileges listing postgres=arwdDxtm/postgres and demo_reader=r/postgres](../img/dp_books_after_grant.jpg)

The other line you see above `demo_reader=r/postgres` is the owner’s default access now listed explicitly. If we switch back to `demo_reader` (`\c - demo_reader`) and attempt the same query to retrieve the total book count, things now work as expected!

We can also use a built-in PostgreSQL function `has_table_privilege` to check whether a user has certain privileges on a given table:

```sql
SELECT has_table_privilege('demo_reader', 'books', 'SELECT');
```

This query returns a boolean `t` (true) or `f` (false). `\dp` gives more detail (like who granted the permissions).

## Clean up created containers and volumes

When you’re done with the example project, you can either run:

```sh
make clean
```

Or, if you don’t have `make`, you can run:

```sh
docker compose down -v
```

This command stops and removes the project containers. With `-v`, it also removes the created volumes. If you’d rather keep your data (volumes), run `make down` or skip the `-v` flag instead.

## Conclusion

In this tutorial, we explored the command-line tool `psql` and its meta-commands. `psql` is a great tool for interacting with a database and getting information about its structure, tables, and users. There are many more commands you might use in different use cases. I hope that this article gives you a good foundation to explore further on your own. As always, if you have any questions, don’t hesitate to reach out on [Bluesky](https://bsky.app/profile/oliviac.dev) or [LinkedIn](https://www.linkedin.com/in/olivia-coumans/).

## Resources

- Check out the [official documentation on `psql` with a list of all its meta-commands](https://www.postgresql.org/docs/18/app-psql.html).
- [PostgreSQL's documentation on access privilege inquiry functions](https://www.postgresql.org/docs/current/functions-info.html#FUNCTIONS-INFO-ACCESS-TABLE)
- A [detailed article on a PostgreSQL connection string](https://www.geeksforgeeks.org/postgresql/postgresql-connection-string/) (its different parts, optional params).
- [Explanation on how to add initialization scripts that run directly once the database has been set up when using the PostgreSQL Docker image](https://hub.docker.com/_/postgres/#initialization-scripts).
- If you’re curious about the migration tool in the example project, check out the [`goose` repository](https://github.com/pressly/goose).

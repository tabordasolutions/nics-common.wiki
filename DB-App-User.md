# Database: Application User

## Prerequisites

* A running PostgresSQL server

## Create Application User

Connect as a superuser or user with `CREATEROLE` privilege and create the application user

```sql
CREATE USER nics WITH PASSWORD 'yourpassword'
```

You can use the [PostgreSQL Client Container] to accomplish this task if you are running the [nics-docker]
configuration.

```
% docker run -it --rm --link nics_postgis_1:postgis -e PGDATABASE=postgres nicsdb psql -c "CREATE USER nics WITH PASSWORD 'nics'"
```

[nics-docker]: https://github.com/tabordasolutions/nics-docker
[PostgreSQL Client Container]: DB-Docker-PG-Client-Container

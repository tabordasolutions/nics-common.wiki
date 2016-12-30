# Database: PostGIS

## Prerequisites

* A running PostgresSQL server with PostGIS extensions installed

## Validate PostGIS Installation

Connect as a superuser and run the following

```sql
SELECT name, default_version, installed_version FROM
pg_available_extensions WHERE name LIKE 'postgis%' or name LIKE 'address%';
```

You should see something like the following, most importantly, the postgis entry:

```
             name             | default_version | installed_version 
------------------------------+-----------------+-------------------
 address_standardizer_data_us | 2.3.1           | 
 postgis_topology             | 2.3.1           | 2.3.1
 postgis_sfcgal               | 2.3.1           | 
 postgis_tiger_geocoder       | 2.3.1           | 2.3.1
 postgis                      | 2.3.1           | 2.3.1
 address_standardizer         | 2.3.1           | 
(6 rows)

```

You can use the [PostgreSQL Client Container] to accomplish this task if you are running the [nics-docker]
configuration.

[nics-docker]: https://github.com/tabordasolutions/nics-docker
[PostgreSQL Client Container]: DB-Docker-PG-Client-Container

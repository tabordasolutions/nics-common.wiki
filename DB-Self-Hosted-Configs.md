# Database: Self-Hosted Configurations

## Prerequisites

* Postgres 9.4

## Configure PostgreSQL

You must edit PostgreSQL to allow unencrypted remote connections on port 5432.

First, edit the postgresql.conf file to allow external connections to the database:

    % sudo vi /etc/postgresql/9.4/main/postgresql.conf

Locate the section labeled "CONNECTIONS AND AUTHENTICATION" and ensure that listen_addresses is '*', port is 5432, and
ssl is commented out.

When you are done, that section should contain these settings

```
listen_addresses = '*'
port = 5432
#ssl = true
```

Next, restart the postgres service

    % sudo service postgresql restart
    
Depending on your configuration and security requirements, you may also want to configure the client authentication
settings before proceeding. At a minimum, the application user, typically `nics`, will need to authenticate using a
password from one or more hosts running the NICS application servers. A typical pg_hba.conf file looks like this:

```
# TYPE  DATABASE        USER        ADDRESS                 METHOD
local   all             postgres                            peer
host    all             nics        all                     md5
```

Refer to [PostgreSQL Client Authentication documentation] for further details.

[PostgreSQL Client Authentication documentation]: https://www.postgresql.org/docs/9.4/static/auth-pg-hba-conf.html
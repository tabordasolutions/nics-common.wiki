# Database: Docker PostgreSQL Client Container

## Prerequisites

* A running [nics-docker] environment

## Build Docker Image

Until we publish the [Docker] image to a repository, the simplest way to get an image is to build it. From the nics-db
directory,

    % docker build -t nicsdb .
     
## Run Docker Container

To validate your image, run a container and connect to the postgis database

    % docker run -it --rm --link nics_postgis_1:postgis nicsdb bash -c 'psql --user postgres -h postgis postgres'

This should give you a psql shell connected to the postgres database on the postgis host.

## Execute Database Scripts

The image copies the contents of the [nics-db] repository to `/opt/nics/nics-db` inside the container.

The image also writes a .pgpass file such that running the `psql` command without any arguments will connect to the
postgis database server as user postgres using the nics database. These paramters are configurable using environment
variables to allow for variations in deployment configuration. Please reference the `Dockerfile` for details.

[Docker]: https://docs.docker.com/
[nics-docker]: https://github.com/tabordasolutions/nics-docker
[nics-db]: https://github.com/tabordasolutions/nics-db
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

[Docker]: https://docs.docker.com/
[nics-docker]: https://github.com/tabordasolutions/nics-docker
Using [Docker](https://docker.io) and [Docker
Compose](https://docs.docker.com/compose/install/) is the preferred method for
deploying an instance of Piecewise SaaS, since it makes the application very
portable and consistent across server environments.

## First Steps
 
To install and run Piecewise SaaS, you'll need a server or VM with enough
resources to run as many instances of Piecewise as separate Docker containers as
you will need. Work on a cloud-based configuration instead of a single VM is ongoing.

We recommend first deciding the URL you wish to use for the Piecewise SaaS
instance, and setting up a DNS A/AAAA record pointing the URL to the IP address
of your server or VM. 

We also recommend installing a web server such as Nginx before installing
Piecewise Saas.

Once the URL resolves to your server/VM, you are ready to proceed.

## Deploying Piecewise SaaS With Docker

You can deploy this tool using [Docker](https://docker.io). There is an included
`docker-compose.yml` file that will allow you to run it in a production
configuration. First, clone the repo and from this directory run docker-compose:

```
docker-compose up --build -d
```

This will build the docker container from the current repository, download the
official Postgres docker image, and configure them both (the `-d` flag will
detach from the current shell so that you can leave it running, but you can omit
it in order to leave the log output attached).

If this is the first time you've run it on this system, you'll want to run the
database migrations to initialize the database:

```
docker-compose run piecewise-saas npm run db:migrations
```

and then optionally seed the database with a default admin user:

```
docker-compose run piecewise-saas npm run db:seeds
```

By default, it runs behind [Traefik](https://traefik.io) on ports 80 & 443, and Traefik will take care of issuing certificates via Letsencrypt.

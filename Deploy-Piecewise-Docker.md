# Install & Deploy Piecewise Using Docker

Using [Docker](https://docker.io) and [Docker
Compose](https://docs.docker.com/compose/install/) is the preferred method for
deploying an instance of Piecewise, since it makes the application very portable
and consistent across server environments.

There is an included `docker-compose.yml` file that will allow you to run it in
a production configuration. First, clone the repo and from this directory run docker-compose:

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
docker-compose exec piecewise npm run db:migrations
```

and then optionally seed the database with a default admin user:

```
docker-compose exec piecewise npm run db:seeds
```

By default, it runs on [http://localhost:3000](http://localhost:3000), but you
can place it behind a proxy such as [Nginx](https://nginx.com) in order to
provide TLS support and other features.

Once your instance is deployed, access the administrative pages to configure your instance at: http:/localhost:3000/login 

## Using Nginx to Secure Local Ports for Piecewise Web Service

## Backups
To backup an instance of Piecewise running in a Docker container, run the following command:

```
docker exec <name of postgres container> pg_dumpall -c -U <database user, default piecewise> dump_`date +%d-%m-%Y"_"%H_%M_%S`.sql
```

To restore:
```
cat <backup file>.sql | docker exec -t <name of postgres container> pg_dumpall -c -U <database user, default piecewise > dump_`date +%d-%m-%Y"_"%H_%M_%S`.sql
```

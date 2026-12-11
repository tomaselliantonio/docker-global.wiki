## The page does not open

Check that Docker is running, then look at the services:

```bash
docker compose ps
```

## "port is already allocated"

Another program is using port 80. Close it and run `docker compose up -d` again.

## "network web_network not found"

```bash
docker network create web_network
```

## Linux: the dashboard does not see the containers

```bash
echo "DOCKER_GID=$(stat -c %g /var/run/docker.sock)" >> .env
docker compose up -d
```

## An added project does not start

Read its logs from the project folder:

```bash
docker compose logs -f
```

## A project shows as "not found"

Its containers were removed, for example with `docker compose down`. Run `onboard` on its folder again.

## Something looks wrong after an update

Run `docker compose up -d --build --remove-orphans`, then reload the page with Ctrl+F5.

## Still stuck?

[Open an issue](https://github.com/tomaselliantonio/docker-global/issues/new/choose), in English or Italian.

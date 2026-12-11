## Requirements

- Docker with Compose v2 (Docker Desktop on Windows and macOS)
- Git
- Port 80 free
- Python 3, only to add your projects

Tested on Windows with Docker Desktop. macOS and Linux have not been tested yet.

## Install

```bash
git clone https://github.com/tomaselliantonio/docker-global.git
cd docker-global
docker network create web_network
```

On Linux only, tell the services which group owns the Docker socket:

```bash
echo "DOCKER_GID=$(stat -c %g /var/run/docker.sock)" >> .env
```

Then start everything:

```bash
docker compose up -d --build
```

The first run takes a few minutes. Open http://homepage.localhost: the dashboard asks for your name, which stays in your browser.

Next: [[Adding your projects|Adding-projects]] or [[Widgets]].

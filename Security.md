## Access code

Starting and stopping projects requires a code. Read it with:

```bash
docker compose exec projects-ctl cat /data/token
```

In Git Bash on Windows write `//data/token`, with two slashes. The browser remembers the code: do not share it.

The same code opens the Traefik dashboard: user `admin`, password the code.

## What is protected

- Port 80 listens only on your computer (`127.0.0.1`).
- No service uses the Docker socket directly: proxies allow read-only access, plus start and stop for the project button.
- Your projects run on a network separate from the docker-global services.

## Known limits

- The dashboard has no login. **Never expose port 80 to a network.**
- A container can still reach the pages through your computer: it can see the dashboard and the project list, but cannot start or stop anything without the code.
- Projects on `web_network` can see each other.
- Traefik and the dashboard can read container details, including environment variables.
- Icons are downloaded from the internet.
- Only run projects you trust.

## Reporting a vulnerability

Do not open a public issue: follow the [security policy](https://github.com/tomaselliantonio/docker-global/security/policy).

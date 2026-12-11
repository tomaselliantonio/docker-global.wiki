Run these commands from the `docker-global` folder.

| To | Command |
|---|---|
| Start (also after rebooting the computer) | `docker compose up -d` |
| Stop | `docker compose stop` |
| See what is running | `docker compose ps` |
| Update | `git pull` then `docker compose up -d --build --remove-orphans` |

After updating, read the [release notes](https://github.com/tomaselliantonio/docker-global/releases).

## Starting and stopping your projects

Each project in the dashboard has a switch (**Accendi** = start, **Spegni** = stop). The first time, the browser asks for the [[access code|Security]].

The `onboard` script adds a project to the dashboard. The project must answer on a web port. On macOS and Linux write `python3` instead of `python`.

## Compose, Dockerfile, Node, Django, PHP or static site

```bash
python onboard ../my-project
```

## Any other language

```bash
python onboard ../my-project --image golang:alpine --command "go run ." --port 8080
```

The command must listen on `0.0.0.0`.

## A program already running on your computer

```bash
python onboard --url 3000 --name my-app
```

Here the switch only turns the link on and off, not your program.

## Options

| Option | Effect |
|---|---|
| `--name name` | address `http://name.localhost` |
| `--group "Title"` | title shown in the dashboard |
| `--port N` | port the project answers on |
| `--image IMG`, `--command CMD` | run it with this image and command |
| `--dry-run` | preview, without writing or starting anything |
| `--no-up` | write the files without starting |

For a Compose project with several web services you can name the ones to publish: `python onboard ../my-project web:3000 api:8000`.

## What happens to your files

- If there is no Compose file, `onboard` creates one. Your own files are never overwritten.
- In Compose projects it adds an override file. If the project is shared, keep that file out of git.
- Static sites and PHP projects without a `public` folder do not serve hidden or sensitive files such as `.env`, databases, logs and configuration files.
- In Node projects the lockfiles are not modified. An empty `node_modules` folder appears.
- Automatic detection creates a basic development setup. For databases or extensions, write your own Compose file.

## Removing a project

Run `docker compose down` in the project folder (for a program added with `--url`: `docker compose -p my-app down`). It disappears from the dashboard, unless you listed it by hand in `PROJECTS` in `docker-compose.override.yml`: in that case remove it there too and run `docker compose up -d` in `docker-global`.

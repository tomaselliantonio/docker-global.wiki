## Settings panel

The **Impostazioni** (settings) button at the top changes the look without editing files.

| Theme | Look |
|---|---|
| **Vetro** | photo background, apps in a dock, projects with a switch |
| **Scrivania** | menu bar, dock at the bottom, one window per project |
| **Studio** | sidebar and compact lists, good for many projects |
| **Terminale** | monospace font, choice of text color |

Depending on the theme you can also change light or dark mode, wallpaper (or upload your own image), accent color, glass opacity, icons, descriptions, links and clock. Click the greeting to change your name.

These choices stay in your browser.

## Settings in files

Your settings stay on your computer: `docker-compose.override.yml`, `.env` and the `local/` folder are ignored by git.

To give your projects their own tab:

1. Copy `docker-compose.override.example.yml` to `docker-compose.override.yml`.
2. Copy `homepage/config/settings.yaml` to `local/settings.yaml` and uncomment the `volumes` lines in the override file.
3. In `local/settings.yaml`, under `layout`, add one block per project with the same title used in the dashboard, and add `tab: Home` to the other groups if missing:

```yaml
  My Project:
    tab: Progetti
```

4. Apply with `docker compose up -d`.

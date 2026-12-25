---
title: "Develop locally, run Jest tests, rebuild images, and docs"
description: "Edit mounted bot and streaming scripts with container restarts, rebuild images for bot-logic.js changes, run Jest tests with canvas headers, and build docs."
---

# Development

## Live Code Updates

Changes to these files apply without rebuilding, because the development compose file mounts them:

- `bot/spectator-bot.js` - Restart bot container
- `streaming/capture-viewer.js` - Restart streaming container
- `streaming/streaming-service.py` - Restart streaming container

```bash
docker compose restart minecraft-spectator-bot  # For bot changes
docker compose restart streaming-service        # For streaming changes
```

## Rebuilding Images

`bot/bot-logic.js`, which holds the camera and player-following logic, is copied into the image and not mounted, so a change to it needs `docker compose up -d --build minecraft-spectator-bot`.

For dependency changes:

```bash
docker compose build --no-cache
docker compose up -d
```

## Tests

```bash
cd bot
npm install
npx jest --coverage
```

`npm install` builds `canvas`, which needs the Cairo, Pango, JPEG, GIF, SVG and Pixman development headers (`build-essential libcairo2-dev libjpeg-dev libpango1.0-dev libgif-dev librsvg2-dev libpixman-1-dev` on Debian or Ubuntu). The same tests run on every pull request as the `test` check. Logs, updates, restarts: [Usage](usage.md).

## Docs

The site is built with [Zensical](https://zensical.org/) from `docs/` and `zensical.toml`:

```bash
pip install -r docs/requirements-docs.txt
python -m zensical build --clean --strict
python -I .github/scripts/site-check.py site
```

The `Docs` workflow runs the same two steps on every pull request, and a push to `main` deploys the site. The strict build fails on a broken link or anchor; `site-check.py` fails on what the build lets through: a page left out of the nav, a nav entry for a missing file, a missing image, a link rooted at `/`.

## Security notes

- Never commit `.env`; it is in `.gitignore`.
- Keep stream keys secret, and set a strong `MUMBLE_SUPERUSER_PASSWORD`.
- The sign-in tokens live in the `minecraft-bot-auth` volume (`/app/config/.auth` in the bot container); never copy them into the repository.
- Put firewall rules in front of the exposed ports.

## Contributing

Pull requests are welcome.

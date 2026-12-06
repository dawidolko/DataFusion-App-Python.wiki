# Deployment

There are two separate things in this repository: the desktop application and its project page.

## Project page (GitHub Pages)

- `CNAME` points the site to **datafusion.dawidolko.pl**.
- `_config.yml` uses the `jekyll-theme-midnight` theme with `url: https://datafusion.dawidolko.pl`.
- There is no workflow in `.github/`, so GitHub Pages builds the Jekyll site from the branch itself.
- The home page is the README, rendered through `_layouts/default.html`. That layout adds the title, description and Open Graph tags from `_data/pages.json`, a Content Security Policy, JSON-LD and the accessibility panel from `a11y/`.
- `404.html`, `sitemap.xml`, `robots.txt` and `llms.txt` are static extras.

The live site serves this project page (title "DataFusion | Desktop CSV Workbench in Python"). It is documentation only; the application is not hosted.

## Desktop application

The app runs locally only, with `cd src && python main.py` (see [[Getting Started|Getting-Started]]). There are no installers or release builds.

[`.tools/docker/`](https://github.com/dawidolko/DataFusion-App-Python/tree/main/.tools/docker) contains a Dockerfile (`python:3.12-slim`, Tk and X11 packages, non-root user, `CMD python src/main.py`) and a compose file with `network_mode: host`, the X11 socket and `database/` mounted into the container.

## Environment variables

| Name | Where | Purpose |
| --- | --- | --- |
| `DISPLAY` | Dockerfile, compose | X server the window is drawn on (default `:0`) |
| `PYTHONUNBUFFERED`, `PYTHONDONTWRITEBYTECODE` | Dockerfile | Unbuffered output, no `.pyc` files |

The application reads no environment variables. The site's analytics include only renders when `google_analytics` is set in `_config.yml`, and it is not set.

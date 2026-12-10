# haplab.ca

Source for the Huron Auditory Perception Lab website, built with [Eleventy](https://www.11ty.dev/).

## Everyday edits

All content lives in `src/_data/`:

| File | What it holds |
|---|---|
| `publications.yml` | Every paper, chapter and preprint (shared with svanhedger.github.io) |
| `news.yml` | Lab news, newest first (home page shows the newest 10) |
| `people.yml` | Lab members (`status: current` or `alum`) and honours theses |
| `research.yml` | Research areas on the Research page and home-page cards |

Images go in `static/images/`, thesis PDFs in `static/pubs/`.

## Build locally

    npm install
    npm run serve     # preview at http://localhost:8080
    npm run build     # writes the site to _site/

## Deploying

Every push to `main` builds the site and deploys it with GitHub Actions
(`.github/workflows/deploy.yml`), using the `haplab-deploy` AWS role (no stored keys).

- `deploy-target` set to `test`: the site goes to https://haplab.ca/_test/index.html only.
- `deploy-target` set to `live`: the site replaces https://haplab.ca/, and any file in the
  bucket that the built site doesn't contain (including `_test/`) is removed. The run's
  summary lists what was removed.

Each run first saves a copy of the bucket as a downloadable artifact (kept 90 days),
and bucket versioning lets any file be restored.

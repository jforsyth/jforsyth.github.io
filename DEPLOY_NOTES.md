# Deploy notes

Personal academic website (al-folio / Jekyll), served at https://www.jasonforsyth.net via GitHub Pages
(`gh-pages` branch, built by `.github/workflows/deploy.yml`). `README.md`, `INSTALL.md`, etc. are the
unmodified al-folio template docs.

## Deploy gotchas

- **Pin Ruby to a minor series, never an exact patch.** Use `ruby-version: "3.3"` (not `"3.3.5"`) in
  `.github/workflows/*.yml`. In Nov 2026 GitHub moved `ubuntu-latest` to `ubuntu-26.04`, which only ships
  the latest patch of each Ruby series, so exact pins fail with
  `Error: Unavailable version 3.3.5 for ruby on ubuntu-26.04` and the site silently stops deploying.
  This is a GitHub runner change and has nothing to do with the local Docker setup. The same fix was applied to
  `fall-of-the-republic` (commit `065f829a`) and `coin-research-group.github.io`.
- **After pushing, confirm the "Deploy site" run actually succeeded** (`gh run list --workflow deploy.yml --limit 3`).
  A pushed commit is not a live change.
- Google Analytics (`G-1C2911RHTV`) is enabled in `_config.yml` and only loads when
  `jekyll.environment == "production"` (see `_includes/scripts.liquid`, `_includes/distill_scripts.liquid`),
  so local Docker previews do not send page views.

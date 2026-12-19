# AGENTS

`gl-status`: the public status page of the Grapes Labs apps (<https://status.grapeslabs.net>), run by
[Upptime](https://upptime.js.org) in GitHub Actions. It is **not** an app deployed to the Grapes Labs server: no
`grapes.conf`, no container, no `gl-routes` entry. Rules that apply: no secrets in Git (this repository is public on
purpose), and confirm before anything outward (changing which sites are checked, switching the workflows).

## Working here

- The list of checked sites is `.upptimerc.yml`: change a check there, never in the generated files.
- `README.md` (the summary table), `history/`, `api/`, `graphs/` and the commits that say "Update graphs" or "[skip ci]"
  are written by the Upptime workflows: never edit them by hand and never rewrite history here.
- The workflows in `.github/` come from Upptime v1.46.5. Its self-update is off on purpose (it needs a token that can change
  workflows), so a new version is adopted by hand, as a reviewed change.
- Why this exists and what else watches the platform: `docs/14-observability.md` in the private `gl-kb` repository.

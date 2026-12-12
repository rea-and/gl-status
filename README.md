# Grapes Labs status

Public status page of the Grapes Labs apps: <https://status.grapeslabs.net>

It is [Upptime](https://upptime.js.org): GitHub Actions check every prod app from outside our servers about every
5 minutes, a failed check opens an issue here (the owner gets an email), and GitHub Pages serves the page. It keeps
working when the server is down, which a check on the server could not.

- The list of checks is `.upptimerc.yml`. Change it there. The workflows in `.github/` come from Upptime v1.46.5; its
  self-update is switched off (it needs a token that can change workflows), so a new Upptime version is adopted by hand.
- This repository is public on purpose and holds no secrets.
- Why it exists, what else watches the platform and how to read it: `docs/14-observability.md` in `gl-kb`.

<!--start: status pages-->
<!--end: status pages-->

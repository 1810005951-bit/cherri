<h1 align="center">GameVerse</h1>

<p align="center">
  <img alt="GameVerse preview" src="https://github.com/user-attachments/assets/d0532d69-892b-4b08-ae29-f2191295fbf7" />
</p>

<p align="center">
  GameVerse is a rebranded fork of Cherri. The original project and code are credited to x8r and the Cherri Team.
</p>

## About

This fork keeps the upstream Cherri layout and project structure while rebranding the interface as GameVerse. The original AGPL-3.0 license and attribution must remain intact.

## Before deploying

**This repository is not a one-click static-site deployment yet.** It contains a large number of files and includes features that depend on external services and compatible server/proxy infrastructure. A basic static host may display the interface, but that does not mean every embedded service or feature will work.

- Do not use the old classroom-lookalike `start.html` as a public landing page.
- Do not assume GitHub Pages or another static host can run server-side services.
- Review and configure any external service endpoints before publishing.
- Test the deployed site on the actual hosting provider before sharing it.
- Keep secrets, private tokens, and personal account data out of committed files.

## Deployment status

The GameVerse rebrand is committed to the `main` branch. Hosting has not been connected or authorized from this repository, so no public deployment URL is available yet. A hosting provider account must be connected and its deployment permissions approved by the repository owner.

For a deployment that only serves ordinary static pages, first create a separate, reviewed static build that excludes server-dependent functionality. Do not deploy the full repository to a static host and expect all features to work.

## Local development

Clone the repository:

```sh
git clone https://github.com/1810005951-bit/cherri.git
cd cherri
```

Run a basic local server from the repository directory:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`. This serves files only; it does not provide any external backend or proxy services.

## Original project and license

- Original project: https://github.com/x8rr/cherri
- License: AGPL-3.0 (see the repository's LICENSE file)

This repository is a fork. Original code and project work remain credited to x8r and the Cherri Team. GameVerse changes are limited to the rebranding and supporting documentation unless explicitly noted in the commit history.

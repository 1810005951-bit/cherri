<h1 align="center">GameVerse</h1>

<p align="center">
  <img alt="image" src="https://github.com/user-attachments/assets/d0532d69-892b-4b08-ae29-f2191295fbf7" />
</p>

<p align="center">
  A fork of Cherri rebranded as GameVerse. It preserves the original project's games, apps, browser, customization options, and other features. Original project and code are credited to x8r and the Cherri Team.
</p>
 
<hr>

## Roadmap

* [x] Games
* [x] Apps
* [x] Proxy
* [x] Movies
* [x] Chatroom
* [x] Game overlay

## Deployment

Cherri is deployable to remotely any hosting service, and even locally deployable.

Follow the steps below to deploy.

### Method 1: Deploy Buttons

[![Deploy to Heroku](https://binbashbanana.github.io/deploy-buttons/buttons/remade/heroku.svg)](https://heroku.com/deploy/?template=https://github.com/1810005951-bit/cherri)
[![Run on Replit](https://binbashbanana.github.io/deploy-buttons/buttons/remade/replit.svg)](https://replit.com/github/x8rr/cherri)
[![Remix on Glitch](https://binbashbanana.github.io/deploy-buttons/buttons/remade/glitch.svg)](https://glitch.com/edit/#!/import/github/x8rr/cherri)
[![Deploy to Amplify Console](https://binbashbanana.github.io/deploy-buttons/buttons/remade/amplifyconsole.svg)](https://console.aws.amazon.com/amplify/home#/deploy?repo=https://github.com/1810005951-bit/cherri)
[![Run on Google Cloud](https://binbashbanana.github.io/deploy-buttons/buttons/remade/googlecloud.svg)](https://deploy.cloud.run/?git_repo=https://github.com/1810005951-bit/cherri)
[![Deploy to Oracle Cloud](https://binbashbanana.github.io/deploy-buttons/buttons/remade/oraclecloud.svg)](https://cloud.oracle.com/resourcemanager/stacks/create?zipUrl=https://github.com/1810005951-bit/cherri/archive/refs/heads/gameverse-rebrand.zip)
[![Deploy on Railway](https://binbashbanana.github.io/deploy-buttons/buttons/remade/railway.svg)](https://railway.app/new/template?template=https://github.com/1810005951-bit/cherri)
[![Deploy to Vercel](https://binbashbanana.github.io/deploy-buttons/buttons/remade/vercel.svg)](https://vercel.com/new/clone?repository-url=https://github.com/1810005951-bit/cherri)
[![Deploy to Netlify](https://binbashbanana.github.io/deploy-buttons/buttons/remade/netlify.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/1810005951-bit/cherri)
[![Deploy to Koyeb](https://binbashbanana.github.io/deploy-buttons/buttons/remade/koyeb.svg)](https://app.koyeb.com/deploy?type=git&repository=github.com/1810005951-bit/cherri&branch=gameverse-rebrand&name=gameverse)
[![Deploy to Render](https://binbashbanana.github.io/deploy-buttons/buttons/remade/render.svg)](https://render.com/deploy?repo=https://github.com/1810005951-bit/cherri)
[![Deploy to Cyclic](https://binbashbanana.github.io/deploy-buttons/buttons/remade/cyclic.svg)](https://app.cyclic.sh/api/app/deploy/x8rr/cherri)

> [!IMPORTANT]
> The original Cherri Cloudflare-specific mirror excludes Classplay store files to meet Cloudflare's file-size limits. It is a separate upstream project and does not contain this GameVerse fork's changes. Use one of the deployment options above for this fork, or create a separate Cloudflare-compatible build.

### Method 2: Deploying Locally

Clone the repository:

```sh
git clone https://github.com/1810005951-bit/cherri.git
```

Enter the directory:

```sh
cd cherri
```

Run a local development server:

```sh
python3 -m http.server        # simple Python HTTP server
netlify dev                   # emulate a Netlify production environment
```

### Method 3: Deploying to Firebase

Ensure you have a Firebase account and a project ready.

Install the Firebase CLI:

```sh
npm i -g firebase-tools
```

Initialize a hosting project:

```sh
firebase init hosting
```

Follow the CLI steps, then deploy.

---

## If You Fork This Project

Please consider starring the repository.

You must **not**:

* Modify the AGPL license
* Claim this code as your own
* Fail to provide proper credit
* Use this code in your website without attribution
* Detach from the fork network without giving credit
* Violate the license in any way
* Steal the code or redistribute it without acknowledgment

You *may*:

* Deploy it without any modifications
* Deploy it with modifications (as long as credit and a changelog are included)
* Perform other allowed actions as defined by the license

To remain compliant, it is recommended that you include a notice like this:

---

## FORK NOTICE

This repository was derived from [x8rr/cherri](https://github.com/1810005951-bit/cherri). All original code was written by the project owner (x8rr). The following changes have been made to this fork:

* Change 1
* Change 2
* Change 3

---
 


---

## FORK NOTICE

This repository is a fork of [x8rr/cherri](https://github.com/1810005951-bit/cherri). All original code and project work remain credited to x8r and the Cherri Team. The following changes have been made in this fork:

* Rebranded the main interface and supporting pages as GameVerse (page titles, home heading, and selected interface messages).
* Preserved the original project structure, features, assets, and AGPL-3.0 license.
* Updated the fork's deployment buttons to point to this GameVerse repository.

Original project: https://github.com/x8rr/cherri

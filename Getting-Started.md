# Getting started

Contracts Manager runs as three Docker containers: the app, a PostgreSQL database and a background worker. You need a computer or NAS with Docker Compose – on a Synology, the **Container Manager** package is enough.

## 1. Install

1. Create a folder with the subfolders `db` and `media`, e.g. `/volume1/docker/contracts-manager` on a Synology.
2. Download [`docker-compose.yml`](https://github.com/BrainX9/contracts-manager/blob/main/docker-compose.yml) into it and replace `CHANGE_ME` with a database password (letters and digits only).
3. Start it – in **Container Manager › Project › Create**, or with `docker compose up -d`.
4. Open `http://<your-nas>:8010`.

No `.env` file and no `SECRET_KEY` are needed. Step by step, including HTTPS and daily backups: [Installation on a Synology NAS](https://github.com/BrainX9/contracts-manager/blob/main/docs/installation-synology.md) ([Deutsch](https://github.com/BrainX9/contracts-manager/blob/main/docs/installation-synology-de.md)). Other reverse proxies (Nginx, Caddy, Traefik, Nginx Proxy Manager): [Reverse proxy](https://github.com/BrainX9/contracts-manager/blob/main/docs/configuration.md#reverse-proxy).

## 2. Create the administrator

A new installation shows **Create administrator** on the first visit. Do this right away, **before** the app is reachable from the internet – until then, whoever opens the page first becomes administrator. [Details](https://github.com/BrainX9/contracts-manager/blob/main/docs/configuration.md#first-administrator)

## 3. First settings

Everything else is set up in the app under **Administration** (superusers), without a restart:

| Setting | Why | Guide |
|---|---|---|
| Email settings | reminders, invitations, password reset; also the **address of the app** for links in emails | [Email and reminders](https://github.com/BrainX9/contracts-manager/blob/main/docs/configuration.md#email-and-reminders) |
| Users and groups | invite family members or housemates | [Sharing and roles](Sharing-and-Roles) |
| Single sign-on | optional: sign in with the Synology account | [Single sign-on](https://github.com/BrainX9/contracts-manager/blob/main/docs/configuration.md#single-sign-on-with-the-synology-sso-server) |
| Paperless | optional: link or connect Paperless-ngx | [Documents and Paperless](Documents-and-Paperless) |
| AI settings | optional, off by default | [AI assistant](AI-Assistant) |

Each user chooses the language (German or English) under **Settings**.

## 4. Enter your first contracts

A good order:

1. Check the **categories** and create the ones you need (e.g. *Insurance › Car insurance*).
2. Create a **contract** – you can create a missing contract partner from the contract form.
3. Add the **cost** with its payment interval; the overview then shows your totals per month and year.
4. Set a **reminder** for contracts with a notice period.

More: [Contracts and costs](Contracts-and-Costs).

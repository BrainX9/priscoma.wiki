# Troubleshooting

First look at the logs: Container Manager › Container › `contracts-manager-app` (or `-worker`) › Log, or `sudo docker compose logs --tail 50 app`. **Administration › System** shows the worker status and failed tasks.

## Installation and start

| Problem | Solution |
|---|---|
| `Bind mount failed: '…/db' does not exist` | create the folders `db` and `media` in the project folder |
| `container name … is already in use` | an old project with the same containers still runs: `sudo docker compose down` in its folder |
| Port 8010 is taken | change the left number under `ports:` (e.g. `"8020:8000"`) |
| Containers don't start after a reboot | the encrypted shared folder is not mounted yet – mount it, then `sudo docker compose up -d` ([details](https://github.com/BrainX9/contracts-manager/blob/main/docs/operations.md#restart-with-an-encrypted-folder)) |
| Everybody is signed out after moving the installation | the generated key in `config` was lost; a new one was created. No data is lost – just sign in again |

## Sign-in

| Problem | Solution |
|---|---|
| CSRF error behind the reverse proxy | set `USE_HTTPS: "True"`, add the header `X-Forwarded-Proto: $scheme` in the proxy, or set `CSRF_TRUSTED_ORIGINS`; with Nginx pass on the host with `proxy_set_header Host $http_host;` ([details](https://github.com/BrainX9/contracts-manager/blob/main/docs/configuration.md#reverse-proxy)) |
| No connection through the Synology reverse proxy although the app is *healthy* (“Sorry, the page you are looking for is not found”) | the port is bound to one IP address (e.g. `"192.168.1.10:18080:8000"`) but the proxy targets `localhost`: use that IP as target, or write `ports` without an IP |
| No connection or *502* through the reverse proxy | wrong target: in the same Docker network use `contracts-manager-app:8000`, from the host port `8010` ([details](https://github.com/BrainX9/contracts-manager/blob/main/docs/configuration.md#troubleshooting)) |
| Login locked | 5 wrong passwords lock the user name for 15 minutes; lift it with `sudo docker compose exec app python manage.py axes_reset` |
| Forgotten password | **Forgot password?** on the login page (needs email), or `sudo docker compose exec app python manage.py changepassword <user>` |

## Email and reminders

| Problem | Solution |
|---|---|
| No emails at all | set up **Administration › Email settings** and use **Test**; without SMTP, emails only go to the log |
| A reminder did not arrive | the recipient needs an email address and read access; the worker must run; archived contracts send no reminders |
| Links in emails point to the wrong address | set **Address of the app** in Email settings |
| No system emails after an update | the user must be in the group **Systemmail** and have an email address; the *What's new* email is only sent for versions with news, a few minutes after the start, and needs the worker |

## Documents

| Problem | Solution |
|---|---|
| Upload fails with error **413** | the reverse proxy limits the request size; allow at least 21 MB |

## Paperless

| Problem | Solution |
|---|---|
| Transfer of an **EML** or Office file fails: *Could not parse content with tika server* (Tika log: **HTTP 406 Not Acceptable**) | Paperless-ngx does not support Tika 4. Pin Tika 3 in the Paperless Compose file (`image: docker.io/apache/tika:3.3.1.0`), run `docker compose pull tika` and `docker compose up -d tika` there, then click **Try again** |
| Errors are only reported after about an hour | the Paperless user may not view tasks; grant the permission to view tasks |
| A linked document cannot be opened | the Paperless user cannot see it – share the document with that user (e.g. through a group) |
| **Test** reports a wrong address | the address leads to a login page or redirect; use the base address of Paperless |

## AI assistant

| Problem | Solution |
|---|---|
| The assistant does not answer | the `worker` container must run |
| Ollama is not reachable | Ollama must listen on the network (`OLLAMA_HOST=0.0.0.0`); on the Docker host leave the address empty ([details](https://github.com/BrainX9/contracts-manager/blob/main/docs/configuration.md#ollama-local-models)) |
| *Tool call* fails in the test | the model does not support tools; choose another model |
| The first answer with Ollama times out | pull the model first; raise `AI_TIMEOUT` if needed |
| New rules or a changed prompt have no effect | they apply to new conversations – start a new one |

Still stuck? [Open an issue](https://github.com/BrainX9/contracts-manager/issues/new/choose) and include the version and the relevant log lines (without passwords or tokens).

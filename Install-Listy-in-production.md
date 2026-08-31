# Install Listy in Production

This guide deploys Listy to an x86_64 Linux server with Docker Compose. It
installs Caddy, the frontend, the backend, SuperTokens, and PostgreSQL. Caddy
is the only public entry point: it handles HTTPS and serves the application at
`/listy/`.

## Before you begin

Set up a domain name that points to the server's IP address, and allow incoming
TCP connections on ports 80 and 443. Docker Engine and the Docker Compose
plugin must be installed on the server.

The deployment uses images published to GitHub Container Registry. References
provided with each release are immutable: use the release tag or, preferably,
its digest. Never use `latest`. The GHCR packages must be public for this
procedure to work without Docker authentication; otherwise, log in first with
`docker login ghcr.io`.

> **Warning:** Listy does not yet provide a backup or restore procedure. Do not
> store irreplaceable data without an external PostgreSQL backup strategy.

## 1. Create the configuration files

Create a private directory on the server. Download the two files below and save
them under the stated names: they are the only two files required to start the
application.

- [`docker-compose.yml`](https://raw.githubusercontent.com/zemoa/listy/master/compose.production.yaml)
- [`.env`](https://raw.githubusercontent.com/zemoa/listy/master/environment.env.example)

Update every value in `.env`:

- `LISTY_GHCR_OWNER` and `LISTY_IMAGE_REFERENCE` are provided by the release;
  retain the `:` prefix for a tag, or use `@sha256:…` for a digest.
- `LISTY_PUBLIC_DOMAIN` is your domain name.
- The three PostgreSQL passwords must be long and distinct.
- `LISTY_BOOTSTRAP_ADMIN_LOGIN` and `LISTY_BOOTSTRAP_ADMIN_PASSWORD` create
  the first administrator.

Secure this file immediately:

```bash
chmod 600 .env
```

PostgreSQL passwords may contain only letters and digits, because the two
application passwords are used in internal PostgreSQL URLs. The `admin` login
creates the `admin@listy.admin` sign-in account. Never commit `.env` to Git or
share it.

The `/listy/` path is fixed in this release. Do not expose PostgreSQL,
SuperTokens, or the backend: only ports 80 and 443 of the `frontend` service
are public.

## 2. Start and verify

Pull the images and start the stack:

```bash
docker compose pull
docker compose up -d
docker compose ps
```

The services should become `healthy`. The Listy PostgreSQL image creates the
roles and databases when the volume is first initialized. Then open
`https://<your-domain>/listy/` and sign in with the
`<login>@listy.admin` account created in the previous step.

To follow the startup process or investigate an error:

```bash
docker compose logs --follow
```

## Operate Listy

### Update

Only replace `LISTY_IMAGE_REFERENCE` in `.env`, then run:

```bash
docker compose pull
docker compose up -d
docker compose ps
```

Do not remove the `postgres-data`, `caddy-data`, or `caddy-config` volumes
during a regular update: they retain the data, HTTPS certificates, and Caddy
configuration.

### Quick troubleshooting

- Check DNS and ports 80/443 if Caddy cannot obtain its certificate.
- Check the `.env` values if PostgreSQL, SuperTokens, or the backend fail to
  start.
- Run `docker compose logs postgres` if SuperTokens remains stuck: the roles
  and databases are created when the volume first starts.
- Run `docker compose logs backend` and `docker compose logs frontend` if the
  HTTPS URL or authentication does not work.

Local logs are automatically capped by Docker. Health checks, logs, and manual
verification after every update are the monitoring provided by this first
release.

# AfriConnect monorepo deployment

This profile runs PR-Agent as a GitHub App for only
`AfriConnectTechnologies/africonnect`, using the Codex CLI's persisted ChatGPT login.
It does not configure an OpenAI API key.

The profile runs `/review` and `/improve` when a pull request is opened, reopened, or
marked ready for review. The improve command publishes committable suggestions as inline
comments. It also accepts explicit `/review` and `/improve` comments in a pull request
conversation. Mentions and other slash commands are ignored, and push-triggered reruns
remain disabled. Two webhook workers remain available for health checks, while
`cli_agent.lock_file` serializes Codex calls across those workers.

## Security boundaries

- Install the GitHub App with **Only select repositories** and select only
  `AfriConnectTechnologies/africonnect`. This installation selection is the repository
  allowlist. If the app is later installed on another repository, this service can
  process its webhooks too.
- Codex runs in an empty temporary directory with user configuration, rules, shell
  execution, web search, and skill dependency installation disabled. The read-only
  sandbox remains enabled as defense in depth.
- The Codex child receives its auth directory and network trust settings, but not the
  GitHub App private key, webhook secret, API keys, or arbitrary service environment.
- The container runs as UID/GID `10001`, drops all Linux capabilities, uses a read-only
  root filesystem, and is reachable only through the existing Caddy Docker network.
- `state/codex/auth.json` is equivalent to a password. Keep it private, exclude it from
  backups that are not encrypted, and never commit it.

## 1. Prepare the host files

From this directory on the VPS:

```bash
cp .env.example .env
cp secrets.toml.example secrets.toml
mkdir -p state/codex
```

Edit `secrets.toml` with the GitHub App ID, webhook secret, and private key. Do not put
those values in `.env`. Once the file is complete, make both the secret and Codex state
readable only by the container user:

```bash
sudo chown 10001:10001 secrets.toml state/codex
sudo chmod 600 secrets.toml
sudo chmod 700 state/codex
```

The default external network is `buzz-prod_buzz-net`, matching the current Netcup Buzz
Compose project. If Caddy is attached to a different Docker network, set
`CADDY_NETWORK` in `.env` to that network's exact name.

## 2. Build and authenticate Codex

Build the pinned Codex image:

```bash
docker compose build pr-agent
```

The image uses OpenAI's [official standalone installer](https://chatgpt.com/codex/install.sh)
and defaults to Codex CLI `0.148.0`. The version can be changed in `.env`; it remains
pinned so a rebuild cannot silently change CLI behavior.

Log in using the same persisted volume that the service will use:

```bash
docker compose run --rm --entrypoint codex pr-agent login --device-auth
docker compose run --rm --entrypoint codex pr-agent login status
```

Complete the device flow in a browser. Do not copy an `auth.json` from another service;
keeping this deployment's login separate makes revocation and incident response much
cleaner. OpenAI's [non-interactive-mode guidance](https://learn.chatgpt.com/docs/non-interactive-mode)
documents the login file as sensitive credential material.

## 3. Start the service behind Caddy

Start PR-Agent:

```bash
docker compose up -d
docker compose ps
docker compose exec pr-agent curl --fail --silent --show-error http://127.0.0.1:3000/
```

Copy the site block from `Caddyfile.example` into the existing Buzz Caddyfile. The
`pr-agent.188-68-41-68.sslip.io` hostname resolves to this VPS through sslip.io. Because
both containers share the external network, Caddy can route directly to `pr-agent:3000`;
no new host port or firewall rule is needed. Reload the existing Caddy container after
validating its configuration:

```bash
sudo docker exec buzz-prod-caddy-1 caddy validate --config /etc/caddy/Caddyfile
sudo docker exec buzz-prod-caddy-1 caddy reload --config /etc/caddy/Caddyfile
```

Set the GitHub App webhook URL to:

```text
https://pr-agent.188-68-41-68.sslip.io/api/v1/github_webhooks
```

Use the same webhook secret stored in `secrets.toml`.

## 4. GitHub App permissions and installation

Grant only these repository permissions:

- Pull requests: read and write
- Issues: read and write
- Contents: read-only
- Metadata: read-only

Subscribe to the `Pull request` and `Issue comment` events. The deployment allowlist
accepts `/review` and `/improve` from pull request conversation comments. Do not enable
`Pull request review comment` or `Push`: inline diff comments and new commits do not
trigger reviews in this profile.

Install the app with **Only select repositories**, selecting only the AfriConnect
monorepo. Open a small test PR and confirm that one review comment appears. Then check:

```bash
docker compose logs --tail 200 pr-agent
docker compose exec pr-agent codex login status
curl --fail --silent --show-error https://pr-agent.188-68-41-68.sslip.io/
```

## Operations

Restart without rebuilding:

```bash
docker compose restart pr-agent
```

Upgrade Codex by changing the pinned `CODEX_VERSION`, reviewing the corresponding CLI
release, and rebuilding:

```bash
docker compose build --pull pr-agent
docker compose up -d
```

The handler uses strict Codex configuration parsing. If a future CLI removes one of the
security controls, reviews fail instead of continuing with a weaker configuration.

To revoke this deployment's ChatGPT session:

```bash
docker compose run --rm --entrypoint codex pr-agent logout
```

Stop the service without deleting its login state:

```bash
docker compose down
```

Do not add `--volumes` unless deleting the persisted Codex login is intentional.

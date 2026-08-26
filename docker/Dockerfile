FROM python:3.12.13-slim AS base

RUN apt update && apt install --no-install-recommends -y git curl && apt-get clean && rm -rf /var/lib/apt/lists/*

WORKDIR /app
ADD pyproject.toml .
ADD requirements.txt .
ADD docs docs
RUN pip install --no-cache-dir . && rm pyproject.toml requirements.txt
ENV PYTHONPATH=/app

FROM base AS github_app
ADD pr_agent pr_agent
CMD ["python", "-m", "gunicorn", "-k", "uvicorn.workers.UvicornWorker", "-c", "pr_agent/servers/gunicorn_config.py", "--forwarded-allow-ips", "*", "pr_agent.servers.github_app:app"]

FROM github_app AS github_app_codex
ARG CODEX_VERSION=0.148.0
RUN apt update && apt install --no-install-recommends -y bubblewrap ca-certificates \
    && curl -fsSL https://chatgpt.com/codex/install.sh -o /tmp/install-codex.sh \
    && CODEX_RELEASE="${CODEX_VERSION}" CODEX_NON_INTERACTIVE=true \
       CODEX_INSTALL_DIR=/usr/local/bin CODEX_HOME=/opt/codex sh /tmp/install-codex.sh \
    && test "$(codex --version)" = "codex-cli ${CODEX_VERSION}" \
    && groupadd --gid 10001 pragent \
    && useradd --uid 10001 --gid 10001 --create-home --home-dir /var/lib/pr-agent \
       --shell /usr/sbin/nologin pragent \
    && mkdir -p /app/pr_agent/settings_prod /var/lib/pr-agent/.codex \
    && chown -R pragent:pragent /app/pr_agent/settings_prod /var/lib/pr-agent \
    && rm /tmp/install-codex.sh \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*
ENV CODEX_HOME=/var/lib/pr-agent/.codex \
    HOME=/var/lib/pr-agent \
    PYTHONDONTWRITEBYTECODE=1
USER pragent

FROM base AS bitbucket_app
ADD pr_agent pr_agent
CMD ["python", "pr_agent/servers/bitbucket_app.py"]

FROM base AS bitbucket_server_webhook
ADD pr_agent pr_agent
CMD ["python", "pr_agent/servers/bitbucket_server_webhook.py"]

FROM base AS github_polling
ADD pr_agent pr_agent
CMD ["python", "pr_agent/servers/github_polling.py"]

FROM base AS gitlab_webhook
ADD pr_agent pr_agent
CMD ["python", "-m", "gunicorn", "-k", "uvicorn.workers.UvicornWorker", "-c", "pr_agent/servers/gunicorn_config.py", "--forwarded-allow-ips", "*", "pr_agent.servers.gitlab_webhook:app"]

FROM base AS azure_devops_webhook
ADD pr_agent pr_agent
CMD ["python", "pr_agent/servers/azuredevops_server_webhook.py"]

FROM base AS gitea_app
ADD pr_agent pr_agent
CMD ["python", "-m", "gunicorn", "-k", "uvicorn.workers.UvicornWorker", "-c", "pr_agent/servers/gunicorn_config.py","pr_agent.servers.gitea_app:app"]

FROM base AS mosaico_agent
ADD pr_agent pr_agent
EXPOSE 9000
CMD ["python", "pr_agent/mosaico/server.py"]


FROM base AS test
ADD requirements-dev.txt .
RUN pip install --no-cache-dir -r requirements-dev.txt && rm requirements-dev.txt
ADD pr_agent pr_agent
ADD tests tests
ADD docker/mosaico docker/mosaico

FROM base AS cli
ADD pr_agent pr_agent
ENTRYPOINT ["python", "pr_agent/cli.py"]

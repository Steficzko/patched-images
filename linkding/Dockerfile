# linkding 1.47.0 (newest) was built on Debian 13.1; pull in Debian security updates
# and patch-level fixes for Django 6.0.x, PyJWT and certifi (CRITICAL CVEs, 28 Dec 2026).
FROM ghcr.io/astral-sh/uv:0.13 AS uv
FROM sissbruecker/linkding:1.47.0@sha256:e35cb50e0581178f245125ffaa909c565416c94c9f22ace305a7d234a4345522
RUN apt-get update && apt-get -y upgrade && rm -rf /var/lib/apt/lists/*
RUN --mount=from=uv,source=/uv,target=/usr/local/bin/uv \
    uv pip install --no-cache --python /etc/linkding/.venv/bin/python "django~=6.0.11" "pyjwt>=2.14,<3" "certifi>=2026.10.18"

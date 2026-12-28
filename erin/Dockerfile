# erin 1.22.0 ships caddy 2.9.1 on EOSL alpine 3.20 (Go stdlib, x/crypto, x/net CVEs in the caddy binary).
# Rebuild caddy + replace-response on the current caddy 2 base; app files and defaults copied from upstream.
FROM caddy:2-builder AS builder
RUN xcaddy build --with github.com/caddyserver/replace-response
FROM mosswill/erin:1.22.0@sha256:648fc42dbcde22528c60141e7f289d817b3a3082afb23157a38b2087479d114a AS src
FROM caddy:2-alpine
COPY --from=builder /usr/bin/caddy /usr/bin/caddy
COPY --from=src /etc/caddy/Caddyfile /etc/caddy/Caddyfile
COPY --from=src /srv /srv
# Same defaults as upstream's Dockerfile (v1.22.0)
ENV AUTH_ENABLED="true" \
    AUTH_SECRET="\$2a\$14\$qRW8no8UDmSwIWM6KHwdRe1j/LMrxoP4NSM756RVodqeUq5HzG6t." \
    PUBLIC_URL="https://localhost" \
    APP_TITLE="Erin - TikTok feed for your own media" \
    AUTOPLAY_ENABLED="false" \
    IMAGE_DISPLAY_DURATION="5" \
    START_MUTED="true" \
    PROGRESS_BAR_POSITION="bottom" \
    IGNORE_HIDDEN_PATHS="false" \
    SCROLL_DIRECTION="vertical" \
    USE_CUSTOM_SKIN="false" \
    VIDEO_START_POSITION="start"

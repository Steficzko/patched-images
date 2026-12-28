# excalidraw:latest ships on EOSL alpine 3.21 (upstream image not rebuilt since Apr 2026).
# ponytail: reuse upstream's static build, only swap the base. Self-build from source if upstream code needs patching.
FROM excalidraw/excalidraw:latest@sha256:f7ee194addd607bf831d2af0f0a34463dd4225e426cf35199ef0b12a803398e9 AS src
FROM nginx:stable-alpine-slim
COPY --from=src /usr/share/nginx/html /usr/share/nginx/html
HEALTHCHECK CMD wget -q -O /dev/null http://localhost || exit 1

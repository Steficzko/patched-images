Third-party images rebuilt on current bases when upstream has not refreshed them (CVE wave 2, homelab SEC-55).
Each folder is one image: ghcr.io/steficzko/<folder>-patched. Rebuild by workflow_dispatch; the homelab pins by digest.
Drop a folder once upstream publishes a fixed image.

# Upstream CrossPoint Sync 0.4.0
ARG CROSSPOINT_VERSION=0.5.0
FROM ghcr.io/crosspoint-reader/crosspoint-sync:${CROSSPOINT_VERSION}

ARG BUILD_ARCH
ARG BUILD_VERSION

USER root

RUN apk add --no-cache nginx jq \
 && mkdir -p /run/nginx /etc/nginx/http.d /usr/share/licenses/crosspoint-sync \
 && rm -f /etc/nginx/http.d/default.conf

# Fail the build if apk resolved an nginx older than the 2026-11-18 security
# release (1.30.7 / 1.31.9, the NGINX2Root fixes). Guards against stale apk
# indexes and reused Docker layers, which is how 1.30.6 got published.
RUN nginx_v="$(nginx -v 2>&1 | sed -E 's|.*nginx/||')"; \
    echo "Installed nginx: ${nginx_v}"; \
    case "$nginx_v" in \
      1.30.[7-9]*|1.30.[1-9][0-9]*|1.3[1-9].*|1.[4-9][0-9].*) ;; \
      *) echo "FATAL: nginx ${nginx_v} predates the 1.30.7 security release"; exit 1 ;; \
    esac

COPY run.sh /run.sh
RUN chmod +x /run.sh

# MIT requires the upstream notice to travel with every copy of the software
COPY THIRD-PARTY-NOTICES.md /usr/share/licenses/crosspoint-sync/

LABEL \
  io.hass.type="app" \
  org.opencontainers.image.title="CrossPoint Sync" \
  org.opencontainers.image.description="KOSync-compatible sync server for CrossPoint, CrossInk and KOReader" \
  org.opencontainers.image.licenses="MIT" \
  org.opencontainers.image.source="https://github.com/IngoHenning/homeassistant_crosspoint_sync"

CMD ["/run.sh"]

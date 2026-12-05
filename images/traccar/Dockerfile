FROM traccar/traccar:6.18.0-alpine@sha256:6fcefa27e42e9a1ecc1834776e82bfdb88e42a9ee71ab5dc29389ebfa6ea7ffc
LABEL org.opencontainers.image.title="finanzauto-traccar" \
      org.opencontainers.image.source="https://github.com/DiegoAll/finanzauto-technical-challenge"

# Apply Alpine security patches released after the upstream image was built,
# then create an unprivileged user. Traccar only writes to data/, logs/, override/ and media/.
# hadolint ignore=DL3017
RUN apk upgrade --no-cache \
 && addgroup -S -g 10001 traccar \
 && adduser -S -D -H -u 10001 -G traccar traccar \
 && mkdir -p /opt/traccar/override /opt/traccar/media \
 && chown -R traccar:traccar /opt/traccar/data /opt/traccar/logs /opt/traccar/override /opt/traccar/media

USER 10001:10001

# Default ports: 8082 web UI/API, 5055 OsmAnd protocol (GPS simulator).
# Each environment overrides them with WEB_PORT and OSMAND_PORT.
EXPOSE 8082 5055

# Checks the port of the current environment (WEB_PORT), falling back to 8082.
HEALTHCHECK --interval=30s --timeout=5s --start-period=60s --retries=3 \
  CMD ["sh", "-c", "wget -q -O /dev/null http://127.0.0.1:${WEB_PORT:-8082}/api/server"]

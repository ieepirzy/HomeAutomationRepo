FROM alpine:3.22 AS fetch

ARG XIAOMI_MIOT_VERSION
ARG XIAOMI_MIOT_SHA256

RUN test -n "${XIAOMI_MIOT_VERSION}" \
    && test -n "${XIAOMI_MIOT_SHA256}" \
    && wget -q \
      "https://github.com/al-one/hass-xiaomi-miot/archive/refs/tags/v${XIAOMI_MIOT_VERSION}.tar.gz" \
      -O /tmp/xiaomi-miot.tar.gz \
    && echo "${XIAOMI_MIOT_SHA256}  /tmp/xiaomi-miot.tar.gz" | sha256sum -c - \
    && mkdir -p /payload \
    && tar -xzf /tmp/xiaomi-miot.tar.gz \
      -C /payload \
      --strip-components=2 \
      "hass-xiaomi-miot-${XIAOMI_MIOT_VERSION}/custom_components/xiaomi_miot"

FROM alpine:3.22

# One-shot installer: copies the payload into the custom_components bind mount.
# Runs unprivileged; the host directory must be writable by uid 10001.
RUN addgroup -S -g 10001 installer \
    && adduser -S -D -H -u 10001 -G installer -s /sbin/nologin installer \
    && rm -f /usr/bin/wget

COPY --from=fetch /payload/xiaomi_miot /source/xiaomi_miot
COPY install.sh /usr/local/bin/install-xiaomi-miot

USER 10001:10001

ENTRYPOINT ["/usr/local/bin/install-xiaomi-miot"]

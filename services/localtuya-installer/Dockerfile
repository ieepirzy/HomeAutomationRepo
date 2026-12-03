FROM alpine:3.22 AS fetch

ARG LOCALTUYA_VERSION
ARG LOCALTUYA_SHA256

RUN test -n "${LOCALTUYA_VERSION}" \
    && test -n "${LOCALTUYA_SHA256}" \
    && wget -q \
      "https://github.com/xZetsubou/hass-localtuya/archive/refs/tags/${LOCALTUYA_VERSION}.tar.gz" \
      -O /tmp/localtuya.tar.gz \
    && echo "${LOCALTUYA_SHA256}  /tmp/localtuya.tar.gz" | sha256sum -c - \
    && mkdir -p /payload \
    && tar -xzf /tmp/localtuya.tar.gz \
      -C /payload \
      --strip-components=2 \
      "hass-localtuya-${LOCALTUYA_VERSION}/custom_components/localtuya"

FROM alpine:3.22

# One-shot installer: copies the payload into the custom_components bind mount.
# Runs unprivileged; the host directory must be writable by uid 10001.
RUN addgroup -S -g 10001 installer \
    && adduser -S -D -H -u 10001 -G installer -s /sbin/nologin installer \
    && rm -f /usr/bin/wget

COPY --from=fetch /payload/localtuya /source/localtuya
COPY install.sh /usr/local/bin/install-localtuya

USER 10001:10001

ENTRYPOINT ["/usr/local/bin/install-localtuya"]

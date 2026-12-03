FROM eclipse-mosquitto:2.0.22

COPY mosquitto.conf /mosquitto/config/mosquitto.conf
COPY entrypoint.sh /usr/local/bin/mosquitto-entrypoint

# The password file is generated at start into /mosquitto/auth, so that dir is
# pre-created for the image's own mosquitto user instead of chowned as root.
RUN mkdir -p /mosquitto/auth /mosquitto/data \
    && chown mosquitto:mosquitto /mosquitto/auth /mosquitto/data \
    && chmod 0700 /mosquitto/auth \
    && rm -f /usr/bin/wget

USER mosquitto

ENTRYPOINT ["/usr/local/bin/mosquitto-entrypoint"]
CMD ["mosquitto", "-c", "/mosquitto/config/mosquitto.conf"]

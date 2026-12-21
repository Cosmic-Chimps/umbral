# The landing and privacy pages: static files served by static-web-server, a single binary
# on a scratch image. `aspire deploy` builds and pushes this image as it does the sample's.
FROM ghcr.io/static-web-server/static-web-server:2.44.4@sha256:9816c7236b4ff2b591f0866870943efd56887803bf6fd4e7d7195790933b58d9

COPY sws.toml /etc/sws.toml
COPY public /public

ENV SERVER_CONFIG_FILE=/etc/sws.toml
EXPOSE 8080

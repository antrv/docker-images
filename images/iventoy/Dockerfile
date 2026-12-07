# syntax=docker/dockerfile:1
FROM debian:13-slim AS extract

ARG IMAGE_TAG=1.0.50
ARG IMAGE_PLATFORMS=linux/amd64
ARG IVENTOY_VER=$IMAGE_TAG
ARG IVENTOY_SHA256=07ad1ce9c81c3b1697471cedeb9483a7c92485eff016d140d5759c96c5eac0d0

ADD --checksum=sha256:$IVENTOY_SHA256 https://github.com/ventoy/PXE/releases/download/v$IVENTOY_VER/iventoy-$IVENTOY_VER-linux-x86_64-free.tar.gz /tmp/iventoy.tar.gz
RUN tar -xf /tmp/iventoy.tar.gz -C /opt

FROM debian:13-slim

RUN DEBIAN_FRONTEND=noninteractive apt update && \
    apt upgrade -y && \
    apt install -y --no-install-recommends procps && \
    rm -rf /var/lib/apt/lists/*

COPY --from=extract /opt/ /opt/
COPY entrypoint.sh /opt/iventoy/entrypoint.sh
RUN chmod +x /opt/iventoy/entrypoint.sh

VOLUME /opt/iventoy/iso

EXPOSE 68/udp 69/udp 10809/tcp 16000/tcp 26000/tcp

ENTRYPOINT ["/opt/iventoy/entrypoint.sh"]

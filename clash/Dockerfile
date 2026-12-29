# podman build --platform linux/arm64,linux/amd64 --manifest docker.io/siji/clash:latest .
# podman manifest push docker.io/siji/clash:latest docker.io/siji/clash:latest
FROM docker.io/library/ubuntu:latest AS builder

RUN apt update && apt install -y curl jq

RUN ARCH=$(uname -m) \
    && curl -L -o clash https://github.com/oxi-proxy/clash-rs/releases/latest/download/clash-rs-x86_64-unknown-linux-gnu \
    && chmod +x clash

FROM docker.io/library/ubuntu:latest

LABEL org.opencontainers.image.authors="zhiwei@youya.org"
LABEL org.opencontainers.image.documentation="https://github.com/chenzhiwei/dockerfiles"

RUN apt update \
    && apt -y --no-install-recommends install ca-certificates curl iproute2 \
    && rm -rf /var/lib/apt/lists/*

COPY --from=builder /clash /usr/bin/clash

CMD ["clash", "-d", "/etc/clash"]

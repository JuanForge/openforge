# Use Podman, NOT Docker!
FROM docker.io/debian:12

ARG VERSION=v0.172.0

WORKDIR /app

RUN mkdir mnt

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && \
    apt-get install curl -y

RUN curl -L \
    https://github.com/openai/codex/releases/download/rust-${VERSION}/codex-x86_64-unknown-linux-musl.tar.gz \
    -o /tmp/app.tar.gz 

RUN tar --extract --gzip --file=/tmp/app.tar.gz --directory=/app

VOLUME ["/app/mnt"]
VOLUME ["/root/.codex"]

CMD ["/bin/bash"]
# Use Podman, NOT Docker!
FROM docker.io/debian:12

ARG VERSION=v0.172.0

WORKDIR /app

RUN mkdir mnt

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && \
    apt-get install curl -y

RUN curl -L \
    https://github.com/openai/codex/releases/download/rust-${VERSION}/codex-package-x86_64-unknown-linux-musl.tar.gz \
    -o /tmp/app.tar.gz 

RUN tar --extract --gzip --file=/tmp/app.tar.gz --directory=/app

VOLUME ["/app/mnt"]
VOLUME ["/root/.codex"]

ENTRYPOINT ["/bin/bash", "-c"]
CMD [ \
    "/app/bin/codex \
        --no-daemon \
        --dangerously-bypass-approvals-and-sandbox \
        -c 'model_provider=\"ollama-openai\"' \
        -c 'model_providers.ollama-openai.name=\"OpenAI Compatible\"' \
        -c 'model_providers.ollama-openai.base_url=\"http://host.containers.internal:11434/v1\"' \
        -c 'model_providers.ollama-openai.wire_api=\"responses\"' \
        -c 'tui.show_tooltips=false' \
        -m 'ornith-1.5:35b-128k'" \
]
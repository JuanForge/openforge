# Run

```bash
podman run --rm -it \
    -v "$HOME/.codex:/root/.codex" \
    -v "./data:/app/mnt" \
    codex:0.172.0 \
    /app/codex-x86_64-unknown-linux-musl \
    --no-daemon \
    --dangerously-bypass-approvals-and-sandbox \
    -c 'model_provider="ollama-openai"' \
    -c 'model_providers.ollama-openai.name="OpenAI Compatible"' \
    -c 'model_providers.ollama-openai.base_url="http://host.containers.internal:11434/v1"' \
    -c 'model_providers.ollama-openai.wire_api="responses"' \
    -m ornith-1.5:35b-128k
```
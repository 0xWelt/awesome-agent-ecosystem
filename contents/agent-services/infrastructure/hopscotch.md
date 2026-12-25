---
name: "Hopscotch"
link: "https://hopscotchlabs.ai/"
---

Hopscotch is an OpenAI-compatible LLM router. One API key at `https://api.hopscotchlabs.ai/v1` reaches 500+ models named as pinned `provider/model` ids (for example `z-ai/glm-5.3`), with chat completions, streaming, tool calling and embeddings at `/v1/embeddings`. An agent can list the models its key can use with `GET /v1/models` and check the key's spend and remaining limit with `GET /v1/key/usage` before starting more paid work.

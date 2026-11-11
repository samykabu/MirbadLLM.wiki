Plenty of tools only know how to talk to Ollama: some home-automation add-ons, note-taking plugins, chat front ends. You don't have to run Ollama next to MirbadLLM for them. MirbadLLM answers Ollama's API on the same port as everything else and translates each request to its own `/v1` API.

## Point your client at it

Open **Access > Connect** and choose the **Ollama** tab. It shows the settings for your address, ready to paste:

![The Ollama tab on Access > Connect](images/connect-ollama.png)

In short:

- **Base URL:** `http://<host>:8080`, with no `/v1` on the end. Ollama's own default port is 11434; MirbadLLM uses its normal port.
- **Model:** the served name you see on **Models**. `name:latest` works too, because many Ollama clients add it.
- **API key:** the same key as `/v1`, sent as `Authorization: Bearer <key>`.

A quick test from a terminal:

```bash
curl http://<host>:8080/api/chat \
  -H "Authorization: Bearer $MIRBADLLM_API_KEY" \
  -d '{"model":"<served-name>","messages":[{"role":"user","content":"Hello"}],"stream":false}'
```

## What works

| Route | What you get |
|---|---|
| `/api/chat` | Chat, including images, tools and thinking |
| `/api/generate` | A prompt and its completion |
| `/api/embed`, `/api/embeddings` | Embeddings |
| `/api/tags`, `/api/ps` | The list of models that are ready |
| `/api/show` | What one model can do |
| `/api/version` | MirbadLLM's version |

Because requests are translated to `/v1`, everything you set up there carries over: API keys, model names, the `-nothink` names for reasoning models, and [[Swap Models on Demand]].

## What doesn't, and why

- **Pulling, creating and deleting models.** `/api/pull` and friends answer with an error that points you to **Models**. MirbadLLM decides which model runs on which machine and checks memory first, so models are managed there.
- **Clients that cannot send an API key.** The `ollama` command line is one: you can point it at MirbadLLM with `OLLAMA_HOST=http://<host>:8080`, and it has no setting for a key. Such clients work only while `/v1` is open, which is before you create your first key.
- **Clients that insist on port 11434 or on Ollama's root page.** Nothing listens on 11434, and the root address serves the MirbadLLM UI. A client like that needs a reverse proxy in front.
- **Options that belong to loading a model**, such as `num_ctx`. They are ignored without an error; the context length is the model's own setting in MirbadLLM.

The full list of routes, options and numbers is in the [configuration guide](https://github.com/samykabu/MirbadLLM/blob/main/docs/configuration.md#ollama-clients).

## Did your client work?

This API was built against Ollama's published documentation and has not been tried with real client apps yet. If your app works, or trips over something, a short note in the [issues](https://github.com/samykabu/MirbadLLM/issues) helps the next person with the same app.

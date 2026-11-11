Two ways in. The demo shows you the UI in about a minute with nothing but Docker. The real install puts MirbadLLM on a machine with a GPU and serves an actual model.

## 1. Look around first: the demo

```bash
docker run --rm -p 127.0.0.1:8080:8080 ghcr.io/samykabu/mirbadllm-demo
```

Open `http://127.0.0.1:8080/` once the log prints `Up`. You get a master, two fake nodes and four fake models, with generated traffic so the charts move.

![The Overview page of a running fleet](images/overview-dark.png)

Click around freely. Start and stop a model, open a node, look at **Access**. Nothing here can break anything real.

Two things to keep in mind:

- **Everything in the demo is fake.** The models answer with made-up text, and the numbers are generated.
- **The demo has no login.** Anyone who can reach its port controls it. The command above publishes the port on `127.0.0.1` only, so leave that part as it is.

Stop it with Ctrl+C. Its state goes away with the container.

## 2. Install it for real

Pick the machine that stays switched on. The master runs there, next to that machine's own agent, as two containers.

**You need:** a Linux PC with an NVIDIA GPU, Docker Engine with the NVIDIA Container Toolkit, and a vLLM image the machine can run. Don't have an NVIDIA card? A machine like that joins as a node instead; see [[Add Your Machines]].

```bash
mkdir mirbadllm && cd mirbadllm
curl -fsSLO https://github.com/samykabu/MirbadLLM/releases/latest/download/compose.release.yaml
curl -fsSL -o .env https://github.com/samykabu/MirbadLLM/releases/latest/download/env.example
sudo install -d -o 1654 -g 1654 /srv/mirbadllm/data /srv/mirbadllm/backups
sudo install -d /srv/mirbadllm/models /srv/mirbadllm/cache
```

Open `.env` and set at least these three:

| Setting | What to put there |
|---|---|
| `DOCKER_GID` | the output of `stat -c %g /var/run/docker.sock` |
| `MIRBADLLM_VLLM_IMAGE` | a vLLM image that is available on this machine |
| `MIRBADLLM_ADMIN_PASSWORD` | the password you will sign in with |

Then start it:

```bash
docker compose -f compose.release.yaml up -d
```

Open `http://<host>:8080/` and sign in. The newest release runs unless `MIRBADLLM_VERSION` in `.env` names another one, for example `1.0.0`.

Prefer to build from a clone? The [setup guide](https://github.com/samykabu/MirbadLLM/blob/main/docs/setup.md) covers that too.

## 3. Add your first model

Go to **Models** and choose **Add model**. The wizard downloads a model from Hugging Face, works out how much memory it needs, and refuses to start one that would not fit, with the reason. That refusal is a feature: on a shared machine it is what keeps a new model from pushing a running one out of memory.

![The Models page](images/models-on-demand.png)

A first start takes a while. vLLM needs 2 to 5 minutes to load weights and compile; llama.cpp and MLX are much quicker.

## 4. Call it

Every model answers on one OpenAI-compatible address:

```bash
curl http://<host>:8080/v1/chat/completions \
  -H "Authorization: Bearer $MIRBADLLM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"<served-name>","messages":[{"role":"user","content":"Hello"}],"max_tokens":128}'
```

Until you create the first API key, `/v1` is open and the UI says so in its header. Create a key on **Access** before you let anyone else on the network near it. **Access > Connect** also has ready-to-paste settings for VS Code, Cline, Continue and others.

## Where next

- More machines: [[Add Your Machines]]
- Several models on one small card: [[Swap Models on Demand]]
- Apps that speak Ollama: [[Use Ollama Clients]]

Welcome! This wiki is the friendly way into MirbadLLM: short guides with pictures, written for someone setting it up for the first time. The full reference lives in the [docs folder](https://github.com/samykabu/MirbadLLM/tree/main/docs) and on the [website](https://mirbadllm.vektragrid.com/docs/).

![The Overview page in the dark theme](images/overview-dark.png)

## What it does, in one minute

You probably have machines that could run a language model and mostly sit idle: an old gaming PC, a laptop with a decent graphics card, a Mac. MirbadLLM puts a small agent on each one and gives you one web page to manage all of them. Every model you start, on any machine, answers on the same address. Your coding agent or chat app keeps one URL and picks a model by name.

It is built for a handful of machines you own. If you are looking for a cluster scheduler or a hosted service, this is the wrong tool.

## Where to start

| You want to... | Read this |
|---|---|
| See the UI in a minute, with no GPU | [[Getting Started]], the demo section |
| Install it for real on one machine | [[Getting Started]] |
| Add the other PCs, laptops and Macs | [[Add Your Machines]] |
| Run several models on a card that fits one | [[Swap Models on Demand]] |
| Connect an app that only speaks Ollama | [[Use Ollama Clients]] |

## New in 1.0

- **Published images and a demo.** You no longer need to build anything to try it.
- **Swap models on demand.** A request can start a stopped model, and idle models step aside when memory is needed.
- **An Ollama-compatible API.** Apps that only know Ollama's API can use your fleet.
- **Machines without an NVIDIA card.** CPU-only machines can join, and AMD or Intel cards can join through Vulkan (experimental).

## A note on the pictures

The screenshots in this wiki come from the development fleet, which runs fake models on fake nodes. The pages look the same as the real thing; the numbers in them are made up.

## Getting help

- Questions and ideas: [GitHub Discussions](https://github.com/samykabu/MirbadLLM/discussions)
- Bugs and feature requests: [GitHub issues](https://github.com/samykabu/MirbadLLM/issues/new/choose)
- Security problems: please use private reporting, as described in [SECURITY.md](https://github.com/samykabu/MirbadLLM/blob/main/SECURITY.md)

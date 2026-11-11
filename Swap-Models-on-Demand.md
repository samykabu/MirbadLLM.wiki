An 8 GB card holds one model at a time. Let's take a simple example: you chat with one model in the morning and want a coding model after lunch. Without help, that means opening the UI, stopping one and starting the other, every time. Swap on demand lets a request do it for you.

## The three settings

Open a model on **Models**, go to its settings, and find **On demand**. All three are off until you turn them on, and none needs a restart.

![The On demand section of the model editor](images/on-demand.png)

| Setting | What it does |
|---|---|
| **Start when a request names it** | A request for a stopped model starts it. The request waits until the model is ready, then gets its answer. |
| **Stop after idle (minutes)** | A model nobody has called for that long is stopped, which frees its memory. |
| **May be stopped to make room** | When another model needs the memory to start, this one may be stopped while it is idle. Least recently used goes first. |

A common setup for two chat models that share one card: turn all three on for both. Whichever one you call is loaded, and the other steps aside.

The Models page shows what each model is set to do, right under its state:

![The Models page with on-demand settings](images/models-on-demand.png)

In this picture `gemma-3-12b-it` is running and `qwen3-8b` is stopped. Both sit on the same GPU, which fits one of them. A request for `qwen3-8b` would stop `gemma-3-12b-it` and start `qwen3-8b`.

## What it will never do

- **Stop a model that is answering.** A model with a request in flight is left alone.
- **Skip the memory check.** Every start still goes through memory admission. If the model does not fit even after idle models are stopped, the request gets the usual refusal.
- **Touch a model you did not flag.** Only models with **May be stopped to make room** are ever stopped for another model.

## When it fits, and when it doesn't

The request waits while the model loads. That works well with **llama.cpp** and **MLX**, which load in seconds. **vLLM, SGLang and NIM** take minutes to start, and most clients give up before that. For those, keep the model running.

So is this always the right choice? No. If a machine has room for all your models at once, leave them running: a model that is already loaded answers straight away. Swapping earns its keep on the small card that can only hold one.

## Edge cases worth knowing

- **Two requests at the same moment for two models that cannot both fit.** One is answered. The other gets a 503 with a `Retry-After` header, and a retry works once the first is done.
- **A restart.** A model that was stopped for being idle, or to make room, stays stopped after a restart, like one you stopped by hand. It starts again on the next request.
- **The audit log.** These stops are recorded with the actors `system:idle-stop` and `system:make-room`, so you can always see why a model went away.
- **One global switch still exists.** `MirbadLLM:AutoStartOnRequest` turns start-on-request on for every model at once.

One more honest note: this was tested end to end on the development fleet with fake models, and not yet on real GPUs with real load times.

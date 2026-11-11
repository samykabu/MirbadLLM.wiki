Once the master is up, every other machine joins the same way: one command on the machine, one click in the browser.

![The Nodes page with two machines online](images/nodes.png)

## Join a machine

1. On the master, open **Nodes** and choose **Add node**. Pick the operating system.
2. Copy the one-line command and run it on the new machine: in a shell with `sudo` on Linux, in an elevated Windows PowerShell window on Windows, or in Terminal on macOS. It downloads the agent from your master, checks its SHA-256, installs it as a service and enrolls it.
3. Back on **Nodes**, compare the key fingerprint the command printed with the one on screen, and choose **Approve**.

That fingerprint check is worth the ten seconds. It is how you know the machine asking to join is the one you just set up.

The node is ready when it shows **Online** and its GPUs or memory appear on its page. The machine needs to reach the master on ports 8080 and 8443, and the master needs to reach it on 9443. Keep all three on your LAN.

## What kind of machine is it?

| Machine | What runs the models | Good to know |
|---|---|---|
| Linux PC with NVIDIA GPUs | vLLM, llama.cpp and SGLang in Docker | The path the project is measured on |
| Windows 11 PC with an NVIDIA GPU | llama.cpp as a native process | Runs as a Windows service |
| Apple Silicon Mac | llama.cpp with Metal, and MLX | Memory is shared with macOS |
| PC with no supported GPU | llama.cpp on the CPU | New in 1.0, see below |
| PC with an AMD or Intel GPU | llama.cpp through Vulkan | New in 1.0 and experimental, see below |

## A machine with no NVIDIA card

Before 1.0 the installer turned these machines away. Now it lets them in.

### CPU only

If the installer finds no NVIDIA driver, it sets the machine up as a CPU-only node by itself. On Windows it installs the CPU build of llama.cpp; on Linux the node uses llama.cpp's CPU `server` image. A model's whole memory budget is counted against the machine's RAM, and the node shows no GPU figures because there are none to read.

What is this good for? A mini PC or an old desktop with plenty of RAM can serve an embedding model or a small chat model. No speed has been measured on this path yet, so try a small model first and see how it feels before you plan around it.

### AMD and Intel GPUs, through Vulkan

This is experimental, and you have to ask for it when you install llama.cpp on the node:

```powershell
.\install-agent.ps1 -LlamaCpp -Accelerator vulkan     # Windows
```

On Linux the installer takes `--accelerator vulkan`, for AMD cards only. The [Linux guide](https://github.com/samykabu/MirbadLLM/blob/main/deploy/agent/linux/README.md) has the full command.

Here is the honest state of it. On Windows, the GPU memory readings were compared with `nvidia-smi` on two NVIDIA cards and matched closely. Nothing has run on a real AMD or Intel card yet. On Linux it covers AMD cards only, one GPU per model. If the agent cannot read a card's free memory, it refuses to start a model there and tells you why.

If you try it on an AMD or Intel card, please tell us how it went in the [issues](https://github.com/samykabu/MirbadLLM/issues), whether it worked or not.

A PC with an NVIDIA card keeps the NVIDIA path. Mixing an NVIDIA card with an AMD or Intel one in the same machine is not supported.

## Full install guides

Each operating system has a guide with every option, upgrades and removal: [Linux](https://github.com/samykabu/MirbadLLM/blob/main/deploy/agent/linux/README.md), [Windows](https://github.com/samykabu/MirbadLLM/blob/main/deploy/agent/windows/README.md) and [macOS](https://github.com/samykabu/MirbadLLM/blob/main/deploy/agent/macos/README.md).

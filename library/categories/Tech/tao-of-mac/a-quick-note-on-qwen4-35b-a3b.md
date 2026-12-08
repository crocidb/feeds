+++
title = "A Quick Note on Qwen4-35B-A3B"
description = "Qwen finally released their new mixture-of-experts model [a couple of days ago](https://huggingface.co/Qwen/Qwen4-35B-A3B?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac"
date = "2026-12-06T16:31:00Z"
url = "https://taoofmac.com/space/notes/2026/12/06/1631?utm_content=atom"
author = "Rui Carmo"
text = ""
lastupdated = "2026-12-06T21:58:24.098646857Z"
seen = false
+++

[Qwen](https://qwen.ai?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) finally released their new mixture-of-experts model [a couple of days ago](https://huggingface.co/Qwen/Qwen4-35B-A3B?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), and having slaved over getting [Flash Next](/space/notes/2026/10/11/1355#hot-dogs-and-gpus) to work on [`borg`](/space/blog/2023/02/18/1845#borg-my-post-pandemic-homelab-server) with [Strata](https://github.com/Niko1221/Strata?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) and having had no end of hardware trouble, this has so far been surprisingly good–enough that I am bothering posting my notes since I think this might be the first local model that I’ve found genuinely useful for low-end hardware.

[

I’m Not Picky, I Just Have Standards
----------

](/space/notes/2026/12/06/1631#i-m-not-picky-i-just-have-standards)

And by that I mean a model that:

* Does more than silly chats or help you do web searches
* Is actually capable of using tools reliably
* Is actually useful for coding other than just one-shot toys
* I can run on my machines without making them slow
* Can take more than 128K context size (I am not interested in anything that can only take smaller context windows–they’re just pointless for my use case)
* Does all the above at an acceptable speed (which for me is at least 60 tok/s output)

Now, I don’t have anything near the latest hardware. If you’re just landing here, I’ve been spending the past few years making do with [a 12GB RTX 3060 on an i7](/space/blog/2023/02/18/1845#borg-my-post-pandemic-homelab-server) and an M3 MacBook Pro (as well as a menagerie of low-power ARM machines where I’ve been trying to shove [Go-based inference engines](https://github.com/rcarmo/go-pherence?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com)).

And so far results have been fairly underwhelming–yes, you can staple previous [Qwen](https://qwen.ai?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) or [Gemma](https://deepmind.google/models/gemma/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) models to home automation and have shallow interactions with them, but I need something that can do sysadmin work and scripting *and* work offline (especially now that all providers seem to sneeze cyber-security warnings when your agent does perfectly normal things like upgrading security tools, which is just dumb…).

Right now, this is the closest I’ve gotten, and the mixture-of-experts approach (with a hot cache of the active experts on VRAM), when coupled with SSD streaming, is the only way for it to work on my humble hardware.

I’ve also started poking at running it on a Mac, but a) the right balance between inference engine and weight formats will probably take a while to settle and b) I don’t want the model actually running on my laptop (or desktop) and melting battery or slowing it down, so Linux it is.

[

Running It on a 12GB RTX 3060
----------

](/space/notes/2026/12/06/1631#running-it-on-a-12gb-rtx-3060)

After a fair amount of messing about with tuning and the latest version of [Strata](https://github.com/Niko1221/Strata?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), this is *completely usable* and, so far, if it were not for the obvious limitation of only having one request going at a time, it is not just cogent but very capable:

<img src="/space/notes/2026/12/06/1631/sandbox-machine-inventory.jpg?v=7ed47ba6ca02" alt="Agent machine inventory of the sandbox VM, with the RTX 3060 showing about 10GB occupied by the Qwen4 Strata service" width="1520" height="1135"> This is the kind of detail I appreciate from Qwen with such a short prompt.

I haven’t thrown it at any real coding yet (so I can’t judge the quality or reliability), but asking it (using [`piclaw`](https://github.com/rcarmo/piclaw?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com)) to do an audit of [`rexweb`](https://github.com/rcarmo/rexweb?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) not only threw up a few low-hanging performance tweaks that it had no trouble implementing, testing and pushing out, but was also decently fast–I’ve had runs where it nudges 75 tok/s decode and 1000 prefill, but this is a typical run:

<img src="/space/notes/2026/12/06/1631/strata-speed-panel.jpg?v=60206254c71d" alt="Strata speed panel showing 68.0 tok/s average decode and 807 tok/s average prefill" width="466" height="375"> A typical run on the 3060, at 262K context.

And this is with 262K context size, which is kind of the sweet spot for me for the kind of medium-to-long tasks my agents need to do.

You can get it to go faster with smaller context sizes (there’s always a trade-off there), but I tend to push context as much as I can, which, of course, makes things harder to fit into 12GB.

[

### Config Files ###

](/space/notes/2026/12/06/1631#config-files)

Here’s my current setup, which has a few safeguards in place–first, a unit file (`strata-qwen4.service`):

```
[Unit]
Description=Qwen4-35B-A3B Strata measured winning profile and private API/UI
After=network-online.target llama-qwen4.service strata.service
Wants=network-online.target
Conflicts=llama-qwen4.service strata.service

[Service]
Type=exec
WorkingDirectory=/home/agent/.local/lib/strata/qwen4-service-0.1.75.1
ExecStart=/home/agent/.local/lib/strata/qwen4-service-0.1.75.1/serve.sh
Restart=on-failure
RestartSec=10
TimeoutStopSec=60
KillSignal=SIGTERM
MemoryMax=44G
TasksMax=128
StandardOutput=null
StandardError=null
UMask=0077

[Install]
WantedBy=default.target

```

…then the [Strata](https://github.com/Niko1221/Strata?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) `serve.sh` script:

```
#!/bin/bash
set -euo pipefail
umask 077
root=/home/agent/.local/lib/strata/qwen4-service-0.1.75.1
state=/home/agent/.local/state/strata-qwen4
cache=/home/agent/.cache/strata/qwen4
scratch="${XDG_RUNTIME_DIR:?}/strata/qwen4"
mkdir -p "$state/conversation-spill-ud-iq4-xs" "$cache/cuda" "$scratch/tmp"
export STRATA_DATA_DIR="$state/data" CUDA_CACHE_PATH="$cache/cuda" XDG_CACHE_HOME="$cache"
export TMPDIR="$scratch/tmp" TMP="$scratch/tmp" TEMP="$scratch/tmp"
unset PYTHONHOME LD_PRELOAD LD_LIBRARY_PATH
export PYTHONPATH="$root/terminal" PYTHONNOUSERSITE=1
/usr/bin/nvidia-smi --query-gpu=power.limit --format=csv,noheader,nounits | /usr/bin/awk 'NF { n++; if ($1 != 100) bad=1 } END { exit(n != 1 || bad) }'
exec "$root/python/bin/python" -Bs "$root/terminal/serve/server.py" --engine strata --config /home/agent/.config/strata/qwen4.json --host 192.168.1.208 --port 8112 --no-api-key --offline --strict-model

```

…and, finally, the JSON config file:

```
{
  "exe": "/home/agent/.local/lib/strata/qwen4-0.1.75.1-cuda12/strata",
  "args": [
    "--serve",
    "--pack", "/home/agent/.local/share/strata-qwen4/model/pack",
    "--native", "/home/agent/.local/share/strata-qwen4/model/trunk40.gguf",
    "--ple-gguf", "/home/agent/.local/share/strata-qwen4/model/Qwen4-35B-A3B-UD-Q4_K_M-00002-of-00002.gguf",
    "--spec", "3",
    "--max-context", "262144",
    "--kv", "int8",
    "--kv-resident", "32768",
    "--expert-cache", "auto",
    "--expert-profile", "/home/agent/.local/share/strata-qwen4/model/neutral-profile.bin",
    "--vram-reserve-mib", "2048",
    "--prefill", "512",
    "--pcie-frac", "0.25",
    "--ple-io", "mmap",
    "--suffix-draft", "0",
    "--lookup-chain", "0",
    "--lookup-max-t", "0",
    "--greedy",
    "--stop-eos",
    "--eos-ids", "248046,248044",
    "--mtp", "/home/agent/.local/share/strata-qwen4/model/mtp-rt",
    "--spec-min-p", "0.5",
    "--prompt-cache", "6",
    "--conversation-cache-mib", "4096",
    "--conversation-cache-slots", "2",
    "--conversation-cache-min-tokens", "2048",
    "--conversation-cache-min-free-mib", "8192",
    "--conversation-spill-dir", "/home/agent/.local/state/strata-qwen4/conversation-spill-ud-iq4-xs"
  ],
  "cwd": "/home/agent/.local/lib/strata/qwen4-0.1.75.1-cuda12",
  "lib_dirs": [
    "/home/agent/.local/lib/strata/qwen4-0.1.75.1-cuda12"
  ],
  "arch": "qwen4exp_q4_lite",
  "backend": "cuda",
  "tokenizer": "/home/agent/.local/share/strata-qwen4/model/pack/tokenizer",
  "model_name": "qwen4-35b-a3b-ud-iq4-xs",
  "aliases": ["qwen4-35b-a3b"],
  "drafting": "mtp",
  "effort": "high",
  "parallel": 1,
  "vision": false,
  "host": "192.168.1.208",
  "port": 8112,
  "open_browser": false,
  "api_key": "none",
  "fit_max_tokens": false,
  "cors_origins": [
    "http://192.168.1.208:8112",
    "https://sandbox.foo.ts.net:8444"
  ],
  "env": {
    "STRATA_POOL_SPIN_US": "1000",
    "STRATA_ROUTE_TAIL_SKIP": "0",
    "STRATA_ROUTE_PRIOR": "0"
  },
  "allowed_hosts": ["sandbox.foo.ts.net"]
}

```

I’ve had mixed results with more aggressive KV cache and MTP settings, so your mileage may vary (it most likely will if you have a decent GPU).

[

On a Modern ARM CPU (the Minisforum MS-R1)
----------

](/space/notes/2026/12/06/1631#on-a-modern-arm-cpu-the-minisforum-ms-r1)

I’ve yet to put up all my notes about this machine in a proper review, but, in short, it’s a *very* nice piece of hardware that came in as a donation, and it has the same CIX P1 chipset as the [Orange Pi 6+](/space/reviews/2026/04/11/1900#the-orange-pi-6-plus) but with a whopping 64GB RAM that has been lingering in a corner of my office because I have yet to rotate out another machine.

Before doing that, I got the latest [Armbian](/space/os/linux/distributions/armbian) to boot on it, cloned [my `llama.cpp` fork](https://github.com/rcarmo/llama-cpp?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) into it and told [MAI Code 2](https://microsoft.ai/models/mai-code-2/?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) to do three things:

* Re-use my Vulkan and SIMD optimisations as applicable
* Fine-tune MoE placement (including testing keeping the hottest experts in Vulkan)
* Profile everything thoroughly and optimise *by sections* to the CIX P1’s relatively funky ARMv9 instructions, and use the NPU if possible

This was fun because I just tossed [`pi`](/space/ai/agentic/pi#pi-dev-ecosystem), [`brew`](/space/apps/homebrew) and [`rexweb`](https://github.com/rcarmo/rexweb?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com) into the thing and it was a pretty great working experience, but the NPU wasn’t fully supported in [Armbian](/space/os/linux/distributions/armbian) and there was a *lot* of Vulkan fixing involved:

<img src="/space/notes/2026/12/06/1631/ms-r1-rexweb-llama-profiling.jpg?v=147f7ba268e5" alt="rexweb workspace on the MS-R1, with Pi working on the engine and another Qwen driven instance looking at rexweb code" width="2048" height="1241"> The rexweb UI, with Pi tweaking llama.cpp and another session using Qwen4 to audit rexweb

In the end, after [a lot of tuning and Vulkan fixes that are documented on GitHub](https://github.com/rcarmo/llama-cpp/tree/master/docs/local/cix-p1?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com), I got roughly 15-20 tok/s prefill and almost 12 tok/s decode at 32K context–however, I can’t use all cores because this is a big.LITTLE architecture and there’s all sorts of memory bandwidth trade-offs, and the GPU is out of the picture for now (in short, the Mesa PanVK driver fails `llama.cpp`’s expert-routing tests and falls over when I offload layers… Might be fixable, might not.)

This is pretty slow and borderline usable for chat, but tantalizingly good considering that it is a much more capable model than anything else I’ve run on (local) ARM so far.

I’ve yet to clean up my notes on the MS-R1, but it bears noting that the machine can run Qwen at this relatively sedate pace for *hours* at a time without getting past 50°C–so I can theoretically use it to do low-priority stuff overnight, or as a local research assistant with [`memento`](https://github.com/rcarmo/memento?utm_campaign=unsolicited_traffic&utm_medium=web&utm_source=taoofmac.com).

Were it not for the dismal state of affairs regarding hardware, I would seriously look into getting a single-slot, half-height NVIDIA card like the RTX A2000 (with a custom cooler) to turn the MS-R1 into my main local AI box…

Ah well.
# Awesome Run LLMs Locally - Local LLM Tools to Run LLMs on Your Own Hardware

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/amardeeplakshkar/awesome-run-llms-locally/pulls) [![License: CC0-1.0](https://img.shields.io/badge/License-CC0--1.0-lightgrey.svg)](https://github.com/amardeeplakshkar/awesome-run-llms-locally/blob/main/LICENSE) [![Entries](https://img.shields.io/badge/Entries-66-blue.svg)](https://github.com/amardeeplakshkar/awesome-run-llms-locally)

A curated list of 66 local LLM tools to run LLMs locally - Ollama, llama.cpp, LM Studio, vLLM and more tools to run AI models privately on your own hardware. Every entry is verified before listing.

## Why This List

Local LLMs let you run AI models on your own computer with privacy, no per-token cost and offline access. This list keeps it simple: 66 local LLM tools worth trying first, grouped by job, one line each.

## Contents

- [Run Models Locally](#run-models-locally) - 39 tools to run models on your own computer
- [Serve and Chat](#serve-and-chat) - 17 tools to serve models and chat with them
- [Local Coding and Helpers](#local-coding-and-helpers) - 10 tools for coding and picking the right model
- [Related Lists](#related-lists)
- [Contributing](#contributing)
- [License](#license)

## Run Models Locally

| Tool | What it does |
| --- | --- |
| [Ollama](https://ollama.com/) | Run LLMs locally with one command and call them from your apps |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | Fast C/C++ engine for running LLMs locally on CPU and GPU |
| [LM Studio](https://lmstudio.ai/) | Desktop app to discover, download and chat with local LLMs |
| [Jan](https://github.com/janhq/jan) | Open source desktop app to run LLMs offline on your computer |
| [GPT4All](https://github.com/nomic-ai/gpt4all) | Run local LLMs privately on everyday desktops and laptops |
| [LocalAI](https://github.com/mudler/LocalAI) | Open source local AI server compatible with the OpenAI API |
| [KoboldCpp](https://github.com/LostRuins/koboldcpp) | Easy local LLM runner with a built in chat interface |
| [Project Maya](https://github.com/mw00/project-maya) | Runs very large MoE models on your own NVIDIA or AMD GPUs with browser chat and compatible APIs, free and open source |
| [AI:GO](https://go.backend.ai/) | Runs LLMs locally on your own PC in a desktop app and headless server with an OpenAI-compatible API - free, Apache 2.0, no account needed |
| [Strata](https://github.com/Niko1221/Strata) | Free open-source local inference engine that spreads large models across GPU, RAM and SSD and serves local OpenAI and Anthropic compatible APIs |
| [llamafile](https://github.com/mozilla-ai/llamafile) | Run LLMs from a single cross-platform file with no installation |
| [ExLlamaV3](https://github.com/turboderp-org/exllamav3) | Fast quantization and inference library for LLMs on consumer GPUs |
| [Unsloth](https://github.com/unslothai/unsloth) | Local interface to run and train LLMs on your own hardware |
| [Splash](https://github.com/incoai/splash) | Local inference engine for Apple silicon Macs with M3 or newer |
| [Colibri](https://github.com/JustVugg/colibri) | Free open-source local inference engine that runs very large MoE models on consumer hardware by streaming experts from disk |
| [Basalt](https://github.com/jesdga95/basalt) | Free open-source local inference engine for NVIDIA Blackwell GPUs with OpenAI and Anthropic compatible APIs |
| [Kinetic](https://github.com/Veloresearch/kinetic) | Free open-source Rust inference engine that runs GGUF models on CPU and NVIDIA, AMD, Intel and Apple GPUs from one binary |
| [FLYX](https://github.com/enwove/flyx) | Free open-source zero-dependency local LLM engine in a single binary with speculative decoding, up to 1M context and a built-in web dashboard |
| [Genie](https://github.com/gpustack/genie) | Free open-source local LLM engine for Apple Silicon with a shared prefix cache that speeds up parallel coding-agent work |
| [inferzero](https://github.com/rizagp/inferzero) | Free open-source local LLM engine for Intel Arc iGPUs that runs GGUF models with an OpenAI-compatible API and web UI |
| [Seppia](https://github.com/sfumato-ai/seppia) | Free single-binary C++ and CUDA engine that serves Qwen4-35B-A3B and Inkling-2-Mini with 1M context on one 24GB GPU, with OpenAI and Anthropic compatible APIs and a built-in chat UI |
| [DankAttn](https://github.com/Dankpaws/DankAttn) | Free open-source Metal 4 inference engine for Apple Silicon that runs Qwen4-35B-A3B and Hy4-flash with an OpenAI-compatible API and measured quantization quality |
| [DynaLM](https://github.com/dynalm-project/dynalm) | Free open-source local LLM engine for Mac, Linux and Windows with Metal GPU support, an OpenAI-compatible API server and continuous batching |
| [peer-llm](https://github.com/p2plabsxyz/peer-llm) | Free open-source tool that runs large local models across your own laptop, desktop and phone as one encrypted peer-to-peer mesh, with an OpenAI-compatible API |
| [SLMAgents](https://github.com/t00114218-stack/SLMAgents) | Free open-source harness that runs 27 autonomous AI agents 100% offline on a standard CPU with llama.cpp GGUF models, an OpenAI-compatible API and an MCP server | 
| [RamaLama](https://github.com/containers/ramalama) | Free open-source tool that runs local LLMs inside OCI containers, treating models like container images on Podman or Docker |
| [muse-inference](https://github.com/meta-models/muse-inference) | Free open-source local inference engine from Meta that runs Muse Glimmer models on your own machine with an OpenAI-compatible API, no API key |
| [Inferrax](https://github.com/erfanzar/inferrax) | Free open-source Rust and Metal 4.1 inference engine for Apple Silicon that runs a 95B MoE model in about 23 GiB RAM, with an OpenAI-compatible API |
| [FerrousLLM](https://github.com/rohitrppatil9188/ferrous-llm) | Free open-source Rust inference engine that runs GGUF models on low-VRAM NVIDIA laptops from a single 3.2 MB binary, no CUDA Toolkit needed |
| [Infire](https://github.com/cloudflareresearch/infire) | Free open-source Rust inference engine from Cloudflare with an OpenAI-compatible server and disaggregated prefill and decode, shared as a reference implementation, not production-ready |
| [zwaan-inference](https://github.com/zwaan-labs/zwaan-inference) | Free open-source Apache-2.0 hardware-adaptive GGUF inference engine in Rust with an OpenAI-compatible daemon and prebuilt Linux wheels, in beta |
| [LocalMaxxer](https://github.com/LocalMaxxer/LocalMaxxer) | Free open-source Rust and Vulkan engine that runs Qwen 4 at 100 tok/s and DeepSeek V4.1 Flash on an 8 GB GPU, private and offline |
| [oxil](https://github.com/zach0028/oxil) | Free open-source Apache-2.0 Rust and Metal 4 engine for Apple Silicon that runs GGUF, MLX and FITQ models with an OpenAI-compatible API |
| [Oktin](https://github.com/oktin-labs/oktin) | Free open-source Apache-2.0 pure-Rust headless inference engine in a 1.55 MB binary that runs SafeTensors models with no conversion and serves an OpenAI and Anthropic compatible API |
| [tqllm](https://github.com/turbo-tan/tqllm) | Free open-source Apache-2.0 C++ inference engine for NVIDIA, Apple Silicon and AMD that runs Qwen4, DeepSeek V4.1 Flash and other large open models on your own GPUs with an OpenAI-compatible server |
| [konyok](https://github.com/oy-ai/konyok) | Free open-source Apache-2.0 Rust inference engine for Apple Silicon Macs that runs GGUF models with an OpenAI-compatible server, continuous batching and speculative decoding |
| [Hako](https://github.com/varien199x/hako) | Free open-source MIT pure-Rust on-device LLM inference engine with a cross-platform TUI and a 3.17 MB Android app, no llama.cpp |
| [Tundra](https://github.com/alesha-pro/Tundra) | Free open-source MIT Ampere-first LLM inference engine that runs GGUF models on RTX 30 series, RTX A6000 and A100 with an OpenAI-compatible API and a built-in web chat |
| [Ocak](https://github.com/Mechres/ocak) | Free open-source MIT Rust inference engine that runs GGUF models on AMD, NVIDIA and Intel GPUs through its own Vulkan kernels with no CUDA or ROCm, with a web UI and an OpenAI-compatible API |

## Serve and Chat

| Tool | What it does |
| --- | --- |
| [vLLM](https://github.com/vllm-project/vllm) | High throughput serving engine for running LLMs on GPUs |
| [SGLang](https://github.com/sgl-project/sglang) | Fast serving framework for large language and multimodal models |
| [AX Engine SGLang](https://github.com/defai-digital/ax-engine-sglang) | SGLang add-on for DFlash2 state replay on local NVIDIA GPUs |
| [Open WebUI](https://github.com/open-webui/open-webui) | Self hosted web interface for chatting with local models |
| [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) | Local AI app to chat with your documents using local models |
| [TextGen](https://github.com/oobabooga/textgen) | Web interface for running and experimenting with local LLMs |
| [Cherry Studio](https://github.com/CherryHQ/cherry-studio) | Desktop AI client for local and remote models in one app |
| [Lemonade](https://github.com/lemonade-sdk/lemonade) | Local LLM server with GPU and NPU acceleration |
| [oMLX](https://github.com/jundot/omlx) | Local LLM inference server for Apple Silicon Macs with continuous batching, tiered RAM and SSD KV cache and a menu bar app |
| [LocalMind](https://github.com/abdulmominsakib/localmind) | Open-source mobile chat app that runs GGUF and LiteRT models fully offline on your phone or connects to Ollama and LM Studio |
| [OlliteRT](https://github.com/NightMean/OlliteRT) | Turns an Android phone into a local OpenAI-compatible LLM server, free and open source |
| [TurboLLM](https://github.com/mohitsoni48/TurboLLM) | Local AI workspace that runs any llama.cpp-compatible engine auto-tuned to your GPU, free and offline |
| [Locally Uncensored](https://github.com/PurpleDoubleD/locally-uncensored) | Free open-source desktop studio for local chat, image and video generation and a coding agent, no account needed for local use |
| [Orkas](https://github.com/Orkas-AI/Orkas) | Desktop chat with documents and project agents using a local model endpoint |
| [InferBridge](https://github.com/Quazmoz/InferBridge) | Free open-source local AI workstation and inference server on OpenVINO GenAI, with chat, vision and an OpenAI-compatible API for Intel CPU, GPU and NPU |
| [QVAC Grid](https://github.com/tetherto/qvac-grid) | Free open-source Apache-2.0 inference engine that serves LLMs on NVIDIA H100, B300 and RTX 5090 servers with an OpenAI-compatible API |
| [OllamaDesktop](https://github.com/fiendpelicanmarch/OllamaDesktop) | Free MIT Windows desktop app for Ollama with local LLM chat, one-click model downloads, conversation history and a portable build, no account or telemetry |

## Local Coding and Helpers

| Tool | What it does |
| --- | --- |
| [Continue](https://github.com/continuedev/continue) | Open source AI code assistant that can use local models |
| [Aider](https://github.com/Aider-AI/aider) | AI pair programming in your terminal with local model support |
| [Cline](https://github.com/cline/cline) | AI coding agent in VS Code that can run with local models |
| [llmfit](https://github.com/AlexsJones/llmfit) | Find which local models fit and run well on your hardware |
| [RunOnMine](https://runonmine.com/) | Shortlist local LLMs by task and a manually selected GPU or Mac memory budget |
| [Bonsai](https://github.com/PrismML-Eng/Bonsai-demo) | Compact local models for running coding agents on your own machine |
| [Magnitude](https://github.com/magnitudedev/magnitude) | Local inference engine that runs larger models using your SSD |
| [Songe](https://github.com/sous-labs/songe) | Local training engine that fine-tunes a LoRA adapter for your local model while your agent is idle, free and open source |
| [AutoSE](https://autose.dev/) | Local coding agent harness that finds Ollama, LM Studio, vLLM or llama.cpp on your machine and checks its own code changes |
| [Local AI Harness](https://github.com/aic0d3r/local-ai-harness) | Installs the fastest local LLM engine for your GPU and tunes your coding agent for it |

## Related Lists

- [Awesome Free LLM APIs](https://github.com/amardeeplakshkar/awesome-free-llm-apis) - 60 permanently free LLM APIs
- [Awesome Local AI Coworkers](https://github.com/amardeeplakshkar/awesome-local-ai-coworkers) - 44 local AI coworkers
- [Awesome AI Agents](https://github.com/amardeeplakshkar/awesome-ai-agents) - 52 AI coding agents
- [Awesome Long-Running AI Agents](https://github.com/amardeeplakshkar/awesome-long-running-ai-agents) - 37 long-running AI agents
- [Awesome Remote Coding Agents](https://github.com/amardeeplakshkar/awesome-remote-coding-agents) - 59 remote coding agents
- [Awesome Claude Code Agent Skills](https://github.com/amardeeplakshkar/awesome-claude-code-agent-skills) - 68 Claude Code agent skills
- [Awesome Cursor Coding Plugins](https://github.com/amardeeplakshkar/awesome-cursor-coding-plugins) - 39 Cursor coding plugins
- [Awesome Free Dev Tools](https://github.com/amardeeplakshkar/awesome-free-dev-tools) - 90 free developer tools
- [Awesome Free Hosting](https://github.com/amardeeplakshkar/awesome-free-hosting) - 38 free hosting services
- [Awesome AI Agent Chatbots](https://github.com/amardeeplakshkar/awesome-ai-agent-chatbots) - 34 AI agent chatbots

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full guide. The short version:

- Add an entry as one line in the right table in this format: `| [Name](URL) | What it does |`
- The tool must be a real tool for running LLMs locally
- One entry per tool
- No duplicates

## License

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) - public domain. Use freely, no attribution required.

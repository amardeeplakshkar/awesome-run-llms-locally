# 🖥️ Awesome Run LLMs Locally - Local LLM Tools to Run LLMs on Your Own Hardware

> A curated list of local LLM tools to run LLMs locally - Ollama, llama.cpp, LM Studio, vLLM and more tools to run AI models privately on your own hardware.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![License: CC0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)
[![Entries](https://img.shields.io/badge/Entries-44-blue.svg)](#contents)

**Keywords:** `local llm tools` · `run llms locally` · `local ai` · `ollama` · `llama.cpp` · `lm studio` · `run ai locally`

## Why This List

Local LLMs let you run AI models on your own computer with privacy, no per-token cost and offline access. This list keeps it simple: 44 local LLM tools worth trying first, grouped by job, one line each.

## Contents

- Run Models Locally - 22 tools to run models on your own computer
- Serve and Chat - 13 tools to serve models and chat with them
- Local Coding and Helpers - 9 tools for coding and picking the right model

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
| [Seppia](https://github.com/sfumato-ai/seppia) | Free single-binary C++ and CUDA engine that serves Qwen4-35B-A3B and Inkling-2-Mini with 1M context on one 24GB GPU, with OpenAI and Anthropic compatible APIs and a built-in chat UI 
| [DankAttn](https://github.com/Dankpaws/DankAttn) | Free open-source Metal 4 inference engine for Apple Silicon that runs Qwen4-35B-A3B and Hy4-flash with an OpenAI-compatible API and measured quantization quality |

## Serve and Chat


| Tool | What it does |
| --- | --- |
| [vLLM](https://github.com/vllm-project/vllm) | High throughput serving engine for running LLMs on GPUs |
| [SGLang](https://github.com/sgl-project/sglang) | Fast serving framework for large language and multimodal models |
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

## Local Coding and Helpers

| Tool | What it does |
| --- | --- |
| [Continue](https://github.com/continuedev/continue) | Open source AI code assistant that can use local models |
| [Aider](https://github.com/Aider-AI/aider) | AI pair programming in your terminal with local model support |
| [Cline](https://github.com/cline/cline) | AI coding agent in VS Code that can run with local models |
| [llmfit](https://github.com/AlexsJones/llmfit) | Find which local models fit and run well on your hardware |
| [Bonsai](https://github.com/PrismML-Eng/Bonsai-demo) | Compact local models for running coding agents on your own machine |
| [Magnitude](https://github.com/magnitudedev/magnitude) | Local inference engine that runs larger models using your SSD |
| [Songe](https://github.com/sous-labs/songe) | Local training engine that fine-tunes a LoRA adapter for your local model while your agent is idle, free and open source |
| [AutoSE](https://autose.dev/) | Local coding agent harness that finds Ollama, LM Studio, vLLM or llama.cpp on your machine and checks its own code changes |
| [Local AI Harness](https://github.com/aic0d3r/local-ai-harness) | Installs the fastest local LLM engine for your GPU and tunes your coding agent for it |

## Contributing


See [CONTRIBUTING.md](CONTRIBUTING.md) for the full guide. The short version:

- Add an entry as one line in the right table in this format: `| [Name](URL) | What it does |`
- The tool must be a real tool for running LLMs locally
- One entry per tool
- No duplicates

## License

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) - public domain. Use freely, no attribution required.

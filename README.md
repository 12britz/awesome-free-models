# Awesome Free Models

<p align="center">
  <a href="https://awesome.re"><img src="https://awesome.re/badge-flat.svg" alt="Awesome"></a>
  <a href="https://12britz.github.io/awesome-free-models/"><img src="https://img.shields.io/badge/Website-awesome--free--models-blue?style=flat-square" alt="Website"></a>
  <img src="https://img.shields.io/badge/Last%20Updated-December%2021%2C%202026-brightgreen?style=flat-square" alt="Last Updated">
  <img src="https://img.shields.io/badge/Models-39-blue?style=flat-square" alt="Models">
  <img src="https://img.shields.io/badge/Tools-294-blue?style=flat-square" alt="Tools">
  <img src="https://img.shields.io/badge/Sections-21-blue?style=flat-square" alt="Sections">
  <img src="https://img.shields.io/badge/License-CC0-lightgrey?style=flat-square" alt="License">
  <a href="https://gitgem.org/github/12britz/awesome-free-models"><img src="https://gitgem.org/api/badge/github/12britz/awesome-free-models.svg" alt="GitGem"></a>
  <a href="https://trendshift.io/repositories/48177" target="_blank" rel="noopener noreferrer">Trendshift</a>
</p>

<img width="1314" height="337" alt="image" src="https://github.com/user-attachments/assets/69e32b53-3458-4974-bdba-101e0991d622" />



---

## Contents

- [🧠 Open-Weight Models](#-open-weight-models) — Downloadable model weights you can run on your own hardware
- [🔌 Free API Providers](#-free-api-providers) — Cloud APIs with generous free tiers for model inference
- [🖼️ Image & Video Generation](#-image--video-generation) — Open-weight and API-based visual generation models
- [🔀 Free API Routers](#-free-api-routers) — Unified gateways routing requests across multiple providers
- [💻 Local Inference Tools](#-local-inference-tools) — Software to run models locally with full privacy
- [💬 AI Chatbot UIs](#-ai-chatbot-uis) — Self-hosted web interfaces for chatting with models
- [🎵 Audio & Speech Models](#-audio--speech-models) — Open-weight TTS, STT, and voice generation models
- [🤖 AI Coding Assistants](#-ai-coding-assistants) — IDE extensions and CLI tools for AI-assisted development
- [📝 Code Models](#-code-models) — Models specialized for code generation and analysis
- [🧬 Embedding Models](#-embedding-models) — Models for semantic search, RAG, and text representation
- [🔍 RAG & Vector Databases](#-rag--vector-databases) — Vector storage and retrieval for augmented generation
- [🧩 Agentic Frameworks](#-agentic-frameworks) — Frameworks for building autonomous AI agents and multi-agent systems
- [🔧 MCP Servers & Tools](#-mcp-servers--tools) — Model Context Protocol servers connecting AI to external tools
- [🎛️ Fine-tuning Tools](#-fine-tuning-tools) — Tools for adapting models to your specific data
- [✨ Prompt Engineering Tools](#-prompt-engineering-tools) — Tools for testing, managing, and optimizing prompts
- [📊 LLM Evaluation & Observability](#-llm-evaluation--observability) — Tracing, evaluation, and monitoring for LLM apps
- [📊 Datasets](#-datasets) — Open datasets for training, fine-tuning, and evaluation
- [☁ Model Hosting Platforms](#-model-hosting-platforms) — Free cloud platforms for hosting and running models
- [📚 Learning Resources](#-learning-resources) — Free courses, tutorials, and guides for AI engineering
- [🏆 Resources & Leaderboards](#-resources--leaderboards) — Benchmarks, leaderboards, and model discovery tools
- [👥 Communities](#-communities) — Discord servers, subreddits, and forums for discussion

---

## 🧠 Open-Weight Models

> 📅 Last checked: December 21, 2026

Notable open-weight models you can download and run on your own hardware.

- [Muse Glimmer (Meta Superintelligence Lab)](https://huggingface.co/meta-models/Muse-Glimmer-30B) — **Aug 2026.** 30B dense multimodal model distilled from Muse Spark for local agentic workflows. Multi-step reasoning, tool use, vision, and failure recovery on consumer hardware (4-bit quant fits 24GB VRAM). 131K context. Apache 2.0.
- [Llama 4 Scout / Maverick](https://huggingface.co/meta-llama) — Meta's latest MoE generation. Scout: 109B, 10M context. Maverick: 402B, 1M context. Native multimodal. [[License]](https://github.com/meta-llama/llama-models/blob/main/README.md#llama-models-1)
- [DeepSeek V4 Pro](https://huggingface.co/deepseek-ai) — **Apr 2026.** 1.6T MoE (49B active). SWE-bench Verified 80.6% (top open-weight). 1M context. MIT license.
- [DeepSeek V4](https://huggingface.co/deepseek-ai) — Core generation with extreme cost-efficiency. 1M context. MIT license.
- [DeepSeek-V4-Flash](https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash) — **Apr 2026.** Efficiency-focused variant. 284B total (13B active). 1M context. MIT license.
- [Gemma 4 31B / 26B MoE / E4B / E2B](https://huggingface.co/google) — Fully permissive Apache 2.0. 256K context, native multimodal. New standard for open-weight.
- [Inkling (Thinking Machines Lab)](https://huggingface.co/thinkingmachines/Inkling) — **Jul 2026.** 975B MoE (41B active). Leading US open-weight model. Native multimodal (text, image, audio). Apache 2.0. 1M context.
- [GLM-5.2 (Zhipu AI)](https://huggingface.co/zai-org) — 744B MoE model optimized for autonomous coding and engineering tasks. 1M-token context. MIT license.
- [LongCat-2.0 (ByteDance)](https://huggingface.co/bytedance) — Large-scale open-weight model for heavy agentic coding. MIT license.
- [MiniMax M3](https://huggingface.co/MiniMaxAI) — Frontier-tier 1M context, native multimodal + computer use. MSA architecture.
- [Trinity (Arcee AI)](https://huggingface.co/arcee-ai) — 400B parameter enterprise model. Apache 2.0.
- [Step 3.7 Flash (StepFun)](https://huggingface.co/stepfun-ai) — **May 2026.** Apache 2.0. Native multimodal (image+video), strong agentic performance. Efficient enough for high-end local hardware.
- [Kimi K2.6 (Moonshot AI)](https://huggingface.co/moonshotai) — **Apr 2026.** 1T-parameter MoE model. Modified MIT license. Exceptional coding (SWE-Bench ~54%) and multi-agent swarm orchestration.
- [Qwen 3.6-35B-A3B](https://huggingface.co/Qwen/Qwen3.6-35B-A3B) — **Apr 2026.** MoE variant with only 3B active parameters. Extremely efficient for consumer hardware. Apache 2.0.
- [InternLM 3 (Shanghai AI Lab)](https://huggingface.co/internlm) — **Early 2026.** Strong long-context reasoning and agentic performance. Competitive in open-weight benchmarks.
- [MiMo-V2.5-Pro (Xiaomi)](https://huggingface.co/XiaomiMiMo/MiMo-V2.5-Pro) — **Apr 2026.** 1.02T-parameter MoE (42B active). Optimized for complex agentic tasks, coding, and long-context.
- [Kimi K2.7 Code (Moonshot AI)](https://huggingface.co/moonshotai) — **Jun 2026.** 1T MoE specialized for long-running coding agents. +21.8% over K2.6 on coding benchmarks. Modified MIT.
- [Nemotron 3 Super (NVIDIA)](https://huggingface.co/nvidia) — **May 2026.** 120B total (12B active). 1M context. Published weights, data, recipes, and eval infra. NVIDIA Open Model License.
- [Phi-4 14B (Microsoft)](https://huggingface.co/microsoft/phi-4) — **2025.** Compact 14B dense model. Strong reasoning and code. MIT license. Excellent for on-device and small deployments.
- [Bonsai 8B (PrismML)](https://huggingface.co/prism-ml/Bonsai-8B-gguf) — **Apr 2026.** Groundbreaking 1-bit quantized model. Extremely efficient for edge and consumer hardware (Apple Silicon).
- [Aether-7B-5Attn (VIDRAFT)](https://huggingface.co/FINAL-Bench/Aether-7B-5Attn) — **Jul 2026.** 100% open foundation model (weights, data, code, logs). 7B MoE (~3B active) with heterogeneous attention. Apache 2.0.
- [Mistral Large 3 (Mistral)](https://huggingface.co/mistralai) — **Jun 2026.** 675B MoE (41B active). European multilingual flagship. Frontier-class reasoning, native multimodal. Apache 2.0.
- [Mistral Small 3.1 (Mistral)](https://huggingface.co/mistralai/Mistral-Small-3.1-24B-Instruct-2503) — **Mar 2025.** Versatile 24B multimodal model. Strong text performance with native image understanding and 128K context. Apache 2.0.
- [Mistral Small 4 (Mistral)](https://huggingface.co/mistralai/Mistral-Small-4-119B-2603) — **Mar 2026.** Hybrid MoE (6.5B active params) unifying instruction, reasoning, and multimodal capabilities. Efficient frontier-class model. Apache 2.0.
- [Command A+ (Cohere)](https://huggingface.co/CohereLabs/command-a-plus-05-2026-w4a4) — **May 2026.** Enterprise multimodal MoE optimized for sovereignty and multilingual RAG across 48 languages. Apache 2.0.
- [Apertus 1.5 (ETH Zurich / EPFL)](https://huggingface.co/collections/apertus-ai) — **Jul 2026.** Fully open LLM (weights, data, training code). 8B and 70B with image understanding, thinking mode, and tool use. Apache 2.0.
- [Hy3 (Tencent)](https://huggingface.co/tencent/Hy3) — **Jul 2026.** 295B MoE (21B active). Strong reasoning and agentic performance. Competes with models 2-5x its size. Apache 2.0.
- [Hermes 4 (NousResearch)](https://huggingface.co/NousResearch/Hermes-4-70B) — **Feb 2026.** Self-improving agentic model with closed-loop learning. Curates own memory and builds skills from experience. Apache 2.0.
- [Snowflake Arctic](https://huggingface.co/Snowflake/snowflake-arctic-instruct) — **Apr 2024.** Enterprise MoE model balancing high-quality performance with efficient training costs. Optimized for complex data operations. Apache 2.0.
- [Falcon 3 (TII)](https://huggingface.co/tiiuae/Falcon3-7B-Instruct) — **Dec 2024.** Compact high-performance model with strong reasoning. Designed for efficient deployment on resource-constrained hardware. TII Falcon-LLM License 2.0.
- [Apple OpenELM](https://huggingface.co/Apple/OpenELM-3B) — **Apr 2024.** Family of efficient on-device SLMs using layer-wise attention scaling. Runs locally on Apple Silicon with full privacy. Apple Sample Code License.
- [DeepSeek V4 Flash 0731](https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-0731) — **Jul 2026.** 304B efficiency-focused variant. 1M context. MIT license. Fully self-hostable with GGUF support.
- [Gemma 4 (12B)](https://huggingface.co/google/gemma-4-12B-it) — **May 2026.** Apache 2.0. Google's first laptop-class multimodal open-weight model. 256K context, native text/image/audio/video understanding.
- [Llama 4 Scout](https://huggingface.co/meta-llama/Llama-4-Scout-17B-16E-Instruct) — **May 2026.** 109B MoE, 10M context. Native multimodal. Apache 2.0.
- [Kimi K3](https://huggingface.co/moonshotai/Kimi-K3) — **Jul 2026.** 2.8T-parameter MoE (896 experts, ~50B active). World's largest open-weight model. 1M context, native vision + video. Modified MIT. Weights released Jul 27.
- [Ternary Bonsai 2 27B (PrismML)](https://huggingface.co/prism-ml) — **Sep 2026.** 27B reasoning model derived from Qwen3.8-27B. Ternary compression shrinks weights to ~8.5 GB while retaining ~98% of the base model's benchmark scores. Coding, math, tool calling, image understanding. 262K context. Runs on consumer hardware.
- [DeepSeek V4.1 Flash](https://huggingface.co/deepseek-ai) — **Sep 2026.** First model on DeepSeek's Causal Encoder-Decoder (CED) architecture. 552B MoE (8B active on input / 16B on output). Native image understanding, compressed KV cache (~1/4 of prior Flash) for agentic workloads. 1M context.
- [GLM-5.3-FlashX (Z.ai)](https://huggingface.co/zai-org) — **Sep 2026.** High-speed variant of GLM-5.3-Flash (320B total / 18B active, hybrid sparse + linear attention). Native multimodal, up to 200 tokens/s. Suited for coding, visual understanding, and long-horizon agent tasks. 1M context.
- [Ling 3.0 Flash VL (inclusionAI)](https://huggingface.co/inclusionAI) — **Sep 2026.** 124B MoE (5.5B active). Builds on Ling 3.0 Flash with native visual perception and visual-agent capabilities. Hybrid instant/reasoning model with tool calling. 262K context. **A free variant is available on OpenRouter.**

---

## 🔌 Free API Providers

> 📅 Last checked: December 21, 2026

Providers offering free tiers to access models via API — no local hardware required.

- [Google AI Studio](https://aistudio.google.com/) — **~15 free models** — **Most generous free tier.** Rate-limited free access to Gemini 3.x Flash / Flash-Lite models (Gemini 2.0 Flash was shut down Jun 1, 2026). Generous limits for prototyping, no credit card required.
- [OpenRouter](https://openrouter.ai/) — **~18 free models** — Aggregates 450+ models. Filter by "Free" to see models available at no cost. **Note: free models require a positive credit balance (balance may be $0).** Includes experimental and subsidized open-weight models. **Note: the free lineup churns constantly — treat this as a snapshot.**
- [AnyAPI](https://anyapi.ai/) — **15 free models** — 400+ models with OpenAI-compatible API. Free tier: 100K tokens/day, unlimited users. Includes free and basic models. No credit card required.
- [Groq](https://console.groq.com/) — **12 free models** — Ultra-fast LPU inference. Free tier includes Llama 3.x/4, Qwen, GPT-OSS, and Whisper models with generous daily rate limits (no credit card).
- [Hugging Face Inference Providers](https://huggingface.co/inference-api) — **Free tier is only $0.10/month** for free accounts ($2.00/month for PRO/Team) — Free access to thousands of community models. Effectively unusable at that allowance; pay-as-you-go for anything real.
- [NVIDIA NIM](https://build.nvidia.com/) — **100+ free models** — Free, rate-limited API access to accelerated versions of Llama, Mistral, Gemma, and more on NVIDIA infrastructure.
- [DeepInfra](https://deepinfra.com/) — **⚠️ No free tier.** Their pricing page states you must add a card or pre-pay before you can use the service. Serverless inference for popular open-source models.
- [Together AI](https://www.together.ai/) — **⚠️ Mostly paid, but at least one model is genuinely $0: Ternary Bonsai 27B is listed at $0.00 input / $0.00 output.** Everything else is per-token, and a minimum credit purchase is typically required. Fast inference on many open-source models.
- [Fireworks AI](https://fireworks.ai/) — **⚠️ No free models; ~$1 signup credit only.** Optimized for low latency on open-source models.
- [SiliconFlow](https://siliconflow.cn/) — **15+ free models** — Chinese platform with a large free tier: Qwen-Image, Hunyuan-MT-7B, BGE-M3, bge-reranker-v2-m3, and others listed at ¥0. No credit card required.
- [Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/) — **50+ free models** — Free tier for running select open-source models at the edge.
- [Black Forest Labs](https://api.bfl.ai/) — **2 free models** — Free Flux 2 Dev and Flux Kontext Dev image generation via API. Rate-limited, no credit card required.
- [Replicate](https://replicate.com/) — Limited free runs on select "Try for Free" models, no credit card required; then prepaid pay-as-you-go.
- [Poe (Quora)](https://poe.com/) — **⚠️ Free tier changed over time; link check returned HTTP 403 (may block automation).** Previously reported reduction (~300 compute points/day); verify in your browser before relying on exact numbers.
- [Qwen Studio (Alibaba)](https://chat.qwen.ai/) — Free access to Qwen 3.6-Plus, Qwen 3.6-Max, and other Qwen models via web chat and API. 1M token context for agentic coding.
- [Ollama Cloud](https://ollama.com/pricing) — Free cloud plan with starter models, starter usage credits, and 1 concurrent model; limits reset periodically. Exact limits require manual confirmation. Same `ollama run` command as local.
- [Mistral AI (La Plateforme)](https://mistral.ai/) — **12 free models** — Free API tier with access to Mistral Large, Mistral Nemo, Codestral and more. 1 req/s, 500k tokens/min. Requires phone verification and data usage opt-in.
- [Cohere](https://cohere.com/) — **15 free models** — Free evaluation API key for Command R, Command R+, Embed, and Rerank models. 20 req/min, 1,000 req/month.
- [DeepSeek Platform](https://deepseek.com/) — Free API credits for new users (5M tokens). Access to DeepSeek V4, DeepSeek-R1, and other models. Generous free allocation.
- [Hyperbolic](https://www.hyperbolic.ai/) — Open-access AI cloud with affordable inference. Pay-as-you-go GPU compute (payment method required). **Note: free trial credits for new accounts are no longer prominently advertised (Sep 2026); verify in-account before relying on a free tier.** Supports Llama, Qwen, DeepSeek, and other open models.
- [Novita AI](https://novita.ai/) — Free credits for testing 100+ models including Llama, Qwen, DeepSeek, and Mistral. OpenAI-compatible API with competitive pricing beyond the free tier.
- [Anakin.ai](https://anakin.ai/) — **30 daily free credits** for accessing multiple AI models. Web chat interface and API access. Supports GPT-4, Claude, and open-weight models.
- [Nebius AI](https://nebius.com/) — **Note: Free trial suspended July 13, 2026.** Now steers new users to a ~$1 trial credit via Nebius Token Factory (formerly AI Studio), with a $25 minimum deposit for paid usage. Fast inference on NVIDIA H100 infrastructure.
- [Fal.ai](https://fal.ai/) — Fast, serverless platform supporting Llama, Flux, and Stable Diffusion models. **Note: free starter credits are not prominently advertised (Sep 2026); verify whether new accounts still receive credits.** Pay-as-you-go beyond any free tier.
- [Vercel AI Gateway](https://vercel.com/ai) — **$5/month free credits** for the AI Gateway. Proxy and cache requests across multiple LLM providers. SDK is open-source and free.
- [AI21 Labs](https://www.ai21.com/) — **⚠️ $10 trial credits, valid for 7 days (not 3 months).** Access to Jamba 1.5, Jamba 1.6, and other AI21 models. No credit card required to start.
- [Amazon Bedrock](https://aws.amazon.com/bedrock/) — **$200 AWS credits** for new customers. Access to Llama, Mistral, Claude, Titan, and other foundation models via API.
- [Microsoft Foundry (Azure)](https://azure.microsoft.com/en-us/products/ai-foundry/) — **$200 free trial credits** (30 days). Access GPT-4o, Llama, Mistral, Phi, and other models via Azure's unified AI platform.
- [RunPod](https://www.runpod.io/) — Free credits for serverless GPU inference. Deploy open-weight models as serverless endpoints. Supports Llama, Qwen, DeepSeek, and more.
- [Cerebras](https://cerebras.ai/) — **⚠️ Old "free tier" replaced (Jul 2026).** Now **$5 free trial credits** that expire in 30 days after adding a verified payment method; **no longer a permanent free tier**. Ultra-fast inference on Llama, Gemma, and gpt-oss models. **Note: Model availability fluctuates.**
- [BazaarLink](https://bazaarlink.ai/) — Free OpenAI-compatible API with `auto:free` routing to zero-cost models. No credit card, no trial expiry. 10 RPM, 130 req/day.
- [Kimi API (Moonshot)](https://platform.kimi.com/) — **⚠️ Free tier no longer shown on the platform (Sep 2026).** New-account free tier and Kimi K2.5 (128K) are gone from the site; catalog is now K3 / K2.7 Code / K2.6 with per-token pricing. Verify in your browser before relying on free access. OpenAI-compatible. **Note: rebranded from platform.moonshot.cn.**
- [Alibaba DashScope](https://cn.aliyun.com/product/bailian) — **Rebranded: DashScope → Alibaba Cloud Model Studio (Bailian).** Free tier for new users (100M+ free tokens) on Qwen models via OpenAI-compatible API. (dashscope.aliyun.com now redirects to Bailian.)
- [SambaNova Cloud](https://cloud.sambanova.ai/) — **⚠️ Free plan tightened (Sep 2026).** Still "no credit card required to start," but the free plan now says you must add a payment method and purchase credits to run your first requests; no automatic $5/30-day credits anymore. Fast RDU inference for Llama 3.1 405B, Llama 3.3 70B, DeepSeek V3.1/V3.2, Qwen 2.5, gpt-oss-120b.
- [OVHcloud AI Endpoints](https://www.ovhcloud.com/en/public-cloud/ai-endpoints/) — **14 free models** — EU-hosted, GDPR-compliant free tier. No registration required for anonymous tier. Models: Qwen, Mistral, Llama, DeepSeek, gpt-oss-120B, embeddings, image generation. 12 RPM. OpenAI-compatible.
- [Chutes.ai](https://chutes.ai/) — **⚠️ Free tier ended — now paid only.** Was 2 free models for community-powered GPU inference. No longer free.
- [ModelScope](https://modelscope.cn/) — **55 free models** — Chinese platform with 50+ free open models. Qwen, DeepSeek, GLM, and more. No credit card required.
- [Z.ai (Zhipu AI)](https://open.bigmodel.cn/) — **4 free models** — Free tier for GLM models including GLM-4.5, GLM-4V. No credit card required.
- [LongCat AI](https://longcat.chat/) — Free API for LongCat open-weight models. One-time 10M token grant after signup + KYC. Free cached tokens. OpenAI-compatible. MIT license.
- [Coze (ByteDance)](https://www.coze.com/) — **⚠️ Rebranded (Sep 2026).** Now positioned as an "AI Agent Intelligent Office Platform" (writing, PPT, web dev, design). The old "free bot-building platform with API access to GPT-4o/Gemini 1.5 Pro" pitch no longer matches the site; verify whether the bot-builder API free tier still exists.
- [Free.ai](https://free.ai/developer/) — 400+ AI tools via a single OpenAI-compatible API. Free tier: 30,000 free tokens/day on self-hosted models plus 1,000 requests/month (60 RPM), no credit card required. Chat, image, video, music, voice, OCR, translation.
- [Requesty](https://www.requesty.ai/free-models) — Free AI API with 200 requests/day. Works with Claude Code, Cline, Cursor. No credit card. OpenAI-compatible.
- [AINative Studio](https://ainative.studio/free-llm-api) — **⚠️ Free tier ended (was 10M tokens/month).** Now a $5/mo Hobbyist plan with a 3-day trial only. 84+ models (Llama, DeepSeek, Mistral, Qwen).
- [CloudCode.ONE](https://cloudcode.one/) — **⚠️ No free tier — credit-based ($2 to start).** OpenAI and Anthropic-compatible API for coding agents. Powered by GLM-4.7-Flash.
- [ZeroLimitAI](https://www.zerolimitai.com/developers) — **⚠️ Free tier is only a 3-day trial; permanent access is a one-time $99 "Lifetime" purchase.** OpenAI-compatible (`model: "auto"` auto-routes to the best free model). No subscriptions. 30-day money-back guarantee. Site intermittently returns HTTP 402 — retry if you hit it.

- [FreeAIapikey](https://freeaiapikey.com) — **100K free tokens daily** — OpenAI-compatible gateway with GPT-5.5, GPT-5.6 Sol, GPT-6 Sol, GPT-6 Astra, Claude Opus 4.7/4.8/5/5.5, and Sonnet 5. No credit card, 9 models. [$2 free credit on signup](https://freeaiapikey.com/dashboard).
- [Chat Oripe](https://api.oriper.com/) — **⚠️ Currently unreachable (HTTP 530).** Previously offered free tokens via OpenAI-compatible API; service appears unavailable.
- [FreeTheAi](https://github.com/Free-The-Ai/free-ai) — Open-source Discord signup/free OpenAI-compatible API with 50+ models. No credit card. **Small/community-run project (~20★, 1 fork); last commit Aug 2026 — treat as best-effort.**
- [OpenCode Zen](https://opencode.ai/zen) — **9 free models** — Curated AI gateway with free general and coding models (DeepSeek V4 Flash Free, MiMo-V2.5 Free, Nemotron 3 Ultra Free, Big Pickle, Qwen 3.6 Plus Free, MiniMax M3 Free, North Mini Code Free, and more). OpenAI-compatible API. No credit card required. **Note: docs mark the free models as limited-time; Zen also offers a $20 prepaid balance option.**
- [LLM7.io](https://llm7.io/) — **15 free models**, no credit card required. DeepSeek R1/V3, GPT-4o mini and more. 1M context, multimodal. 30 RPM free (120 RPM with optional token).
- [Kilo Code](https://kilo.ai/) — **12 free models**, no credit card. Nemotron 3 Ultra, Step 3.7 Flash, and more. 1M context, ~200 req/hr. Free tier for coding agents. **Note: acquired by Anaconda (banner on site); free "Auto Free" tier still advertised.**
- [Aion Labs](https://www.aionlabs.ai) — **7 free models**, registration only. Includes Aion 2.5. 128K context, 15 RPM. No credit card required.
- [Agnes AI](https://platform.agnes-ai.com/) — **5 free models** — Free tier with Agnes 1.5/2.0 Flash and image models. 256K context, 30 RPM. Registration only, no credit card.
- [Glhf.chat](https://glhf.chat/) — **⚠️ Currently unreachable (HTTP 522).** Previously offered a free OpenAI-compatible API; service appears unavailable.
- [Nscale](https://console.nscale.com/) — **2 free models** — Free tier (registration only) with Llama 3.3 70B and DeepSeek-R1-Distill-70B. 128K context. OpenAI-compatible.
- [OrcaRouter](https://www.orcarouter.ai/offers) — **4 free models** — DeepSeek V4 Pro, DeepSeek V4 Flash, Qwen3.8 27B, and Tencent Hy3 at $0 per token, plus an `orcarouter/free` alias that auto-routes across the free lineup. OpenAI-, Anthropic-, and Gemini-compatible endpoints. No credit card and no trial expiry. The same page also gives away free vouchers for frontier models — e.g. $10 (~5M tokens) on Grok 4.5 — plus student programs and partner-hackathon credit, browsable without an account; each card shows its own terms and flags any card requirement.
- [TypeSafe (Jev)](https://typesafe.ai/) — Structured decision models (System One family) that return a typed choice instead of free-form text, for routing and classification inside applications. **Free output tokens** on OpenRouter (`typesafe/jev-latest`); 32K context.

---

## 🖼️ Image & Video Generation

> 📅 Last checked: December 21, 2026

Free, open-weight image and video generation models — run locally or via free APIs.

- [FLUX.2-dev (Black Forest Labs)](https://github.com/black-forest-labs/flux2) — **2.6K★.** 32B rectified flow transformer. SOTA open T2I, single/multi-reference editing, in/out-painting. Updated VAE. FLUX.1-dev Non-Commercial License.
- [ERNIE-Image / ERNIE-Image-Turbo (Baidu)](https://github.com/baidu/ernie-image) — **0.5K★.** 8B DiT SOTA among open-weight models. Strong text rendering, layout control. Turbo: 8-step generation. Apache 2.0.
- [Z-Image (Tongyi Lab / Alibaba)](https://github.com/Tongyi-MAI/Z-Image) — **12.1K★.** Open-weight T2I with strong GenEval scores. Z-Image-Turbo for 4-step generation. Apache 2.0.
- [Pollinations.ai](https://pollinations.ai/) — **Free image generation API.** No API key or signup needed. Text-to-image, image-to-image. OpenAI-compatible. Integrates with ComfyUI.
- [Movoa](https://movoa.ai/) — **Free AI video clip with synchronized sound.** Unlimited AI video generator with sound: on paid plans the tenth take of a shot costs what the first did, and your first clip is free to make right now. Text-to-video and photo-to-video with native dialogue, foley, and background music; HTTP API, multi-language SDKs, and MCP server available. [GitHub](https://github.com/hanshs474/movoa-mcp)
- [Kavel](https://www.kavel.ai/) — **Free image generation API.** No API key or signup: send a prompt with any client id and poll for the image. Free output is 1K with a watermark and a small daily allowance per IP; an API key lifts it and adds image editing. SDKs for Python, JS, Go, Rust and more. [GitHub](https://github.com/hanshs474/kavel-mcp)
- [Seedance AI Video Generator](https://www.seeddance.io/) — **Free AI video generation in the browser.** Text-to-video and image-to-video with Seedance 2.5 (4-30 s clips) and other video models in one web app. Free generations without logging in; new accounts get sign-up bonus credits; paid plans add more usage. Downloads have no watermark.
- [Veida AI](https://veida.ai/) — **Unlimited free AI image generator.** Sign in with Google to make pictures and edit your own photos on Veida AI Image v1 with no limit and no card. Browser-based text-to-image generation and natural-language photo editing with HTTP API, multi-language SDKs, and MCP server support. [GitLab](https://gitlab.com/sweaterswo/veida-sdks)
- [OpenImageGen (Hugging Face)](https://huggingface.co/spaces/OpenImageGen/OpenImageGen) — Free, open-source image generation playground. Supports multiple community models via diffusers. Apache 2.0. **Note: login/auth may be required (HTTP 401 at check time).**
- [FLUX Video Edit (Black Forest Labs)](https://bfl.ai/) — **Sep 2026.** Prompt-based video editing: add, remove, or replace objects/characters, rebuild the setting, edit on-screen text, change colors/materials, translate dialogue with lip sync. Preserves source duration, aspect ratio, and audio. Source clips up to 15s / 50 MiB. Available via OpenRouter (paid per second).
- [ComfyUI](https://github.com/Comfy-Org/ComfyUI) — **135K★.** Node-based image and video generation UI. Run FLUX, Stable Diffusion, and more locally. GPL-3.0.
- [HyperFrames](https://github.com/heygen-com/hyperframes) — **98K★.** Open-source AI video editor: a coding agent (Claude Code, Codex, OpenCode with free models) writes the video as HTML, and it renders to MP4 on your computer. Studio app for Mac, Windows and Linux with a free plan. Apache 2.0.

---

## 🔀 Free API Routers

> 📅 Last checked: December 21, 2026

Open-source tools that route requests across multiple AI providers — unified API, automatic failover, and cost optimization.

- [9Router](https://9router.com/) — Open-source gateway connecting 40+ providers with RTK token compression (2-4x reduction). One API key for all services. **Free-tier routing to Kiro AI (~50 credits/mo: Claude 4.5 + GLM-5 + MiniMax), OpenCode Free (no auth), and Vertex AI ($300 credits).** Smart 3-tier fallback (Subscription → Cheap → Free). MIT license. [GitHub](https://github.com/decolua/9router)
- [9RouterX](https://github.com/yanstd888/9routerx) — Self-hosted LLM gateway and token saver in a single Go binary. Routes Claude Code, Cursor, Codex and Cline across 416 providers with automatic failover, per-key budgets and an embedded dashboard. MIT license.
- [OmniRoute](https://omniroute.online/) — Full-stack AI gateway with 250+ providers, 90+ free. TypeScript, runs on Web/Desktop/Android. Prompt compression, 3-level proxy for geo restrictions. [GitHub](https://github.com/diegosouzapw/OmniRoute)
- [LiteLLM](https://litellm.ai/) — Python-based proxy unifying 100+ LLMs behind a single API. Spend tracking, virtual keys, production-ready. MIT license. [GitHub](https://github.com/BerriAI/litellm)
- [Portkey AI Gateway](https://portkey.ai/) — Production guardrails and routing for AI apps. Hybrid open-source (community) and managed (enterprise) tiers. [GitHub](https://github.com/Portkey-AI/gateway)

- [FreeAIapikey](https://freeaiapikey.com) — **100K free tokens daily** — OpenAI-compatible gateway with GPT-5.5, GPT-5.6 Sol, GPT-6 Sol, GPT-6 Astra, Claude Opus 4.7/4.8/5/5.5, and Sonnet 5. No credit card, 9 models. [$2 free credit on signup](https://freeaiapikey.com/dashboard).
---

## 💻 Local Inference Tools

> 📅 Last checked: December 21, 2026

Run models on your own machine — no API keys needed, full privacy.

- [Ollama](https://ollama.com/) — The easiest way to run local LLMs. One command to download and run any model. macOS, Linux, Windows. [GitHub](https://github.com/ollama/ollama)
- [LM Studio](https://lmstudio.ai/) — Polished desktop GUI. Browse, download, and chat with models. Built-in model browser and local API server.
- [llama.cpp](https://github.com/ggml-org/llama.cpp) — High-performance C++ inference engine. Runs on CPU and GPU. Supports GGUF quantization. Powers most other local tools.
- [Jan](https://www.jan.ai/) — Open-source ChatGPT alternative for desktop. Built-in model downloader, local API server. [GitHub](https://github.com/janhq/jan)
- [GPT4All](https://www.nomic.ai/gpt4all) — ⚠️ **Unmaintained — last commit May 2025 (last release Feb 2025).** Privacy-focused local chatbot. Runs on consumer hardware. Built-in model browser. [GitHub](https://github.com/nomic-ai/gpt4all)
- [text-generation-webui (Oobabooga)](https://github.com/oobabooga/textgen) — Feature-rich web UI. Supports multiple backends (Transformers, llama.cpp, ExLlama, AutoGPTQ).
- [LocalAI](https://localai.io/) — Drop-in OpenAI API replacement. Run models locally with an OpenAI-compatible API. [GitHub](https://github.com/mudler/LocalAI)
- [KoboldCPP](https://github.com/LostRuins/koboldcpp) — Single-file executable for running GGUF models. Focused on story generation but general-purpose.
- [llamafile (Mozilla)](https://github.com/mozilla-ai/llamafile) — Distributable single-file executables that run LLMs. No installation needed.
- [vLLM](https://github.com/vllm-project/vllm) — High-throughput production inference engine. Uses PagedAttention for efficient serving.
- [SGLang](https://github.com/sgl-project/sglang) — Fast inference framework with structured generation and RadixAttention.
- [TensorRT-LLM (NVIDIA)](https://github.com/NVIDIA/TensorRT-LLM) — NVIDIA's optimized inference engine. Best performance on NVIDIA GPUs.
- [ExLlamaV3](https://github.com/turboderp-org/exllamav3) — Optimized inference for Llama-family models. Successor to ExLlamaV2. Fastest option for single-GPU inference.
- [Aphrodite Engine](https://github.com/dphnAI/sonar) — High-performance LLM serving engine with advanced quantization support.
- [TabbyAPI](https://github.com/theroyallab/tabbyAPI) — Lightweight, fast OpenAI-compatible API server for ExLlama. (Originally ExLlamaV2; now targets ExLlama/ExLlamaV3.)
- [LlamaEdge](https://llamaedge.com/) — Lightweight inference framework for edge devices. OpenAI-compatible API for open-source models. Runs on WasmEdge for portability. [GitHub](https://github.com/LlamaEdge/LlamaEdge)
- [MLC LLM](https://github.com/mlc-ai/mlc-llm) — Universal deployment engine by UW/SJTU. Runs LLMs on any hardware — laptops, phones, browsers. OpenAI-compatible API.
- [WebLLM](https://github.com/mlc-ai/web-llm) — In-browser LLM inference via WebGPU. Runs models directly in your browser with zero setup. No server needed.
- [FastChat (LMSYS)](https://github.com/lm-sys/FastChat) — Open platform for training, serving, and evaluating LLMs. Provides OpenAI-compatible API and web UI for local models.
- [Hugging Face TGI](https://github.com/huggingface/text-generation-inference) — **10.9K★.** Production-grade serving toolkit for large language models. **Note: Archived by Hugging Face (Mar 2026).** Consider vLLM, SGLang, or TGI forks for active development.
- [DeepSpeed (Microsoft)](https://github.com/deepspeedai/DeepSpeed) — Deep learning optimization library with inference acceleration. Enables running larger models on limited hardware through ZeRO optimization.
- [AirLLM](https://github.com/lyogavin/airllm) — Run large models (70B+) on consumer hardware with limited memory. Loads models layer-by-layer for extreme memory efficiency. **Actively maintained (last push Aug 2026).**
- [Microsoft Foundry Toolkit for VS Code](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio) — VS Code extension to browse, test, fine-tune, and deploy models locally. Integrates ONNX and llama.cpp.
- [Ollama Grid Search](https://github.com/dezoito/ollama-grid-search) — Desktop utility for systematic model evaluation. Test multiple models, prompts, and inference parameters side-by-side via a Rust/React GUI.
- [oMLX](https://github.com/jundot/omlx) — **22.3K★.** LLM inference server for Apple Silicon with continuous batching, tiered KV caching (hot RAM + cold SSD), and macOS menu bar app. OpenAI and Anthropic compatible. Apache 2.0.
- [MTPLX](https://github.com/youssofal/MTPLX) — **2.5K★.** Native MTP speculative decoding on Apple Silicon — ~2x faster decode with no external drafter. Mac app + CLI, OpenAI/Anthropic compatible server. Auto-tunes draft depth per machine. Apache 2.0.
- [TensorSharp](https://github.com/zhongkaifu/TensorSharp) — Native .NET LLM inference engine and agent runtime for GGUF models. CUDA/Metal/Vulkan backends, multimodal support, Ollama/OpenAI-compatible APIs. BSD-3-Clause, free, runs fully locally.
- [Off Grid AI Desktop](https://getoffgridai.co/) — Private desktop app for macOS, Windows and Linux: chat with local GGUF models, generate images and video, search your files, use MCP tools, Whisper speech-to-text, and an OpenAI-compatible local API. No account. AGPL-3.0 core is free; optional Pro is a one-time payment. [GitHub](https://github.com/off-grid-ai/OGAD)

---

## 💬 AI Chatbot UIs

> 📅 Last checked: December 21, 2026

Free, open-source web interfaces for chatting with AI models — self-host or use hosted versions.

- [Open WebUI](https://openwebui.com/) — Feature-rich ChatGPT-like interface for Ollama and OpenAI-compatible backends. RAG, image generation, multi-user. [GitHub](https://github.com/open-webui/open-webui)
- [LibreChat](https://www.librechat.ai/) — Open-source ChatGPT clone supporting 40+ providers, multi-user, plugins, and RAG. **Note: company acquired by ClickHouse; repo actively maintained (last commit Sep 2026). Repo has moved to the `LibreChat-AI` org — the old `danny-avila` link redirects.** [GitHub](https://github.com/LibreChat-AI/LibreChat)
- [AnythingLLM](https://anythingllm.com/) — All-in-one desktop app for chatting with documents and models. Built-in RAG pipeline. [GitHub](https://github.com/Mintplex-Labs/anything-llm)
- [Pagekin](https://www.orz.md/en/ai-novel-writer/) — GPL-3.0 desktop writing assistant for long-form fiction, with chapter-specific story context and support for local Ollama models. [GitHub](https://github.com/EthanYoQ/Pagekin)
- [Big-AGI](https://big-agi.com/) — Feature-rich AI chat with personas, multi-model support, voice, and code execution. [GitHub](https://github.com/enricoros/big-agi)
- [Lobe Chat](https://lobehub.com/) — Multi-agent orchestration platform with plugin system and multi-provider support. [GitHub](https://github.com/lobehub/lobehub)
- [Mistral Le Chat](https://chat.mistral.ai/) — Web UI for Mistral Large 3, Medium 3.5, and Codestral; multimodal input (images, code). Free tier with rate‑limited calls (≈2 RPM, 500 K tokens / month). No credit‑card required. **(HTTP 403 at check time; may block automation).**
- [Google AI Studio Chat](https://aistudio.google.com/) — Direct chat interface for Gemini 3.5 Flash & Gemini 2.5 Pro; multimodal (image + text) and code‑execution blocks. Same free limits as AI Studio API (15 RPM, 1 500 tokens / day).
- [OpenCode (GitHub‑hosted)](https://github.com/opencode-ai/opencode) — IDE‑style coding assistant that can be pointed at any free API (Groq, Google AI Studio, OpenRouter). Free backend integration; supports file editing, terminal commands, multi‑turn conversations. **⚠️ Repo archived (read-only, last commit Sep 18, 2025); the active project now lives at opencode.ai.**
- [Quock](https://www.quock.app/?utm_source=awesome-free-models&utm_medium=github&utm_campaign=quock) — Free, open-source iPhone app for chatting with Ollama Cloud models, works with the free Ollama Cloud plan. Streaming replies, image and file attachments, web search. MIT. [GitHub](https://github.com/matteocelani/quock)

---

## 🎵 Audio & Speech Models

> 📅 Last checked: December 21, 2026

Free, open-weight text-to-speech (TTS), speech-to-text (STT), and voice generation models you can run locally.

- [Qwen3-TTS (Alibaba)](https://github.com/QwenLM/Qwen3-TTS) — **13.6K★.** Voice cloning, voice design, 10 languages. Streaming support with 97ms TTFB. 0.6B/1.7B. Apache 2.0.
- [Chatterbox (Resemble AI)](https://github.com/resemble-ai/chatterbox) — **26.6K★.** SOTA open-source TTS. Multilingual V3 (23+ languages, 0.5B). Turbo: 350M for low-latency agents. Paralinguistic tags. MIT.
- [MOSS-TTS Family (MOSI.AI/OpenMOSS)](https://github.com/OpenMOSS/MOSS-TTS) — **4.1K★.** 8B flagship + 100M Nano (CPU). Voice cloning, dialogue generation, sound effects, realtime streaming. Apache 2.0.
- [Orpheus-TTS (Canopy Labs)](https://github.com/canopyai/Orpheus-TTS) — **6.3K★.** Llama-3b backbone, human-like speech, zero-shot voice cloning, emotion tags. ~200ms streaming latency. Apache 2.0.
- [NeuTTS (Neuphonic)](https://github.com/neuphonic/neutts) — **6.3K★.** On-device TTS with instant voice cloning. GGUF quantized for CPU/mobile. 120M Nano and 360M Air variants. Apache 2.0.
- [Faster-Whisper](https://github.com/SYSTRAN/faster-whisper) — **25.6K★.** CTranslate2-based Whisper for 4x faster transcription. MIT.
- [Muse Voice Transcribe 1.0 (Meta)](https://openrouter.ai/meta/muse-voice-transcribe-1.0) — **Sep 2026.** Synchronous speech-to-text for push-to-talk, endpointing, and speaker-aware transcription. Keyword biasing for domain terms and language-name hints. Accepts mono 16-bit PCM WAV (16/24 kHz, up to 10 min). Available via OpenRouter.

---

## 🤖 AI Coding Assistants

> 📅 Last checked: December 21, 2026

Free tools that integrate AI into your development workflow.

- [Continue.dev](https://www.continue.dev/) — **⚠️ Acquired by Cursor (Jun 2026); standalone product & cloud were shut down (data deleted Jul 15, 2026). OSS repo handed to the community under Apache 2.0 (last commit Jul 21, 2026).** Open-source AI code assistant for VS Code and JetBrains. [GitHub](https://github.com/continuedev/continue)
- [Aider](https://aider.chat/) — AI pair programming in the terminal. Edits code in your local git repo. Supports GPT, Claude, and local models. [GitHub](https://github.com/Aider-AI/aider)
- [Gemini CLI (Google)](https://github.com/google-gemini/gemini-cli) — **Jul 2026.** Open-source terminal agent with generous free Gemini quota. Supports agentic coding workflows.
- [Kilo Code](https://github.com/Kilo-Org/kilocode) — **2026.** VS Code/JetBrains agentic coding extension with model-agnostic support and Plan/Act oversight. **Note: acquired by Anaconda (2026); repo remains active.**
- [Tabby](https://www.tabbyml.com/) — Self-hosted AI coding assistant with no dependency on external services. [GitHub](https://github.com/TabbyML/tabby)
- [Cody (Sourcegraph)](https://sourcegraph.com/cody) — **⚠️ Standalone Cody free tier discontinued (Jul 2025); sourcegraph.com/cody now redirects to docs and Sourcegraph is enterprise-only.** No longer a free tier for individuals.
- [Llama Coder (Nutlope)](https://llamacoder.together.ai/) — Free AI code generation tool. Generate entire apps from prompts.
- [Bolt.new (StackBlitz)](https://bolt.new/) — Free tier for AI-powered full-stack web app development in browser.
- [Claude Code (Anthropic)](https://code.claude.com/docs) — Terminal-based AI coding assistant. Most features require a Claude subscription or API credits. Limited free usage via terminal CLI.
- [Cursor 3](https://cursor.com/) — **Apr 2026.** AI-native code editor with deep model integration and agentic features. Free tier available.
- [CodeBuff](https://www.codebuff.com/) — CLI-based AI coding assistant that understands entire codebases. Multi-agent architecture, works with any model provider through natural language instructions.
- [Pi](https://pi.dev/) — Open-source terminal AI coding agent with a unified multi-provider API. Model-agnostic, supports OpenAI, Anthropic, Google, and any OpenAI-compatible endpoint. Extensible plugin architecture. [GitHub](https://github.com/earendil-works/pi)
- [Cline](https://cline.bot/) — Popular autonomous VS Code agent. Creates/edits files, runs terminal commands, browses web. Open-source, BYOK (bring your own API key). [GitHub](https://github.com/cline/cline)
- [OpenHands](https://www.openhands.dev/) — Autonomous AI software engineer. Navigates file systems, runs shell commands, tests code in browser. Self-hostable. [GitHub](https://github.com/OpenHands/OpenHands)
- [Goose](https://goose-docs.ai/) — Open-source CLI agent for complex software engineering tasks. Extensible plugin system. Built by Block/Square. [GitHub](https://github.com/aaif-goose/goose)
- [Qwen Code](https://github.com/QwenLM/qwen-code) — **2025.** Open-source terminal AI coding agent with 28.2K stars. Multi-protocol (OpenAI, Anthropic, Gemini, Qwen). Auto-memory, sub-agents, agent teams, MCP. Apache 2.0.
- [CodeWhale](https://github.com/Hmbown/CodeWhale) — **2026.** Terminal coding agent with 41K+ stars. 30+ providers, local models via Ollama/vLLM. TUI, headless mode, web UI. MIT license.
- [nanobot (HKUDS)](https://github.com/HKUDS/nanobot) — **2026.** Open-source, ultra-lightweight personal AI agent with WebUI, chat channels, MCP, memory, and scheduling. 48.6K★. MIT.
- [MiMoCode (Xiaomi)](https://github.com/XiaomiMiMo/MiMo-Code) — **Jun 2026.** Terminal-native coding agent with persistent memory, subagent orchestration, and goal-driven autonomous loops. 13.5K★. MIT.

---

## 📝 Code Models

> 📅 Last checked: December 21, 2026

Specialized for code generation, completion, and analysis.

- [MAI-Code-1-Flash (Microsoft)](https://huggingface.co/microsoft) — **Jun 2026.** Microsoft's open-weight coding model for lowering infrastructure costs.
- [DeepSeek Coder](https://huggingface.co/deepseek-ai) — State-of-the-art open-weight code generation. DeepSeek's coder series leads SWE-bench. MIT license.
- [Qwen2.5-Coder (Alibaba)](https://huggingface.co/collections/Qwen/qwen25-coder) — Highly capable code model series (1.5B–32B). Excellent balance of speed and quality. Apache 2.0.
- [Codestral (Mistral)](https://huggingface.co/mistralai/Codestral-22B-v0.1) — Mistral's dedicated code generation model — fill-in-the-middle, completion, and instruction.
- [CodeGemma (Google)](https://huggingface.co/google/codegemma-7b) — Google's Gemma architecture fine-tuned for code completion and instruction. Apache 2.0.
- [StarCoder2 (BigCode)](https://huggingface.co/bigcode/starcoder2-15b) — Transparently trained code model covering 619 languages. OpenRAIL-M license.
- [Yi-Coder (01.AI)](https://huggingface.co/01-ai/Yi-Coder-9B-Chat) — Efficient coding model with strong long-context understanding. Yi License (Apache 2.0 compatible).
- [Granite Code (IBM)](https://huggingface.co/ibm-granite/granite-8b-code-base-4k) — IBM's enterprise-grade code model, available in multiple sizes. Apache 2.0.
- [Phi-4-mini (Microsoft)](https://huggingface.co/microsoft/Phi-4-mini-instruct) — Lightweight model optimized for reasoning and code. Punches above its weight class. MIT license.
- [Qwen3-Coder-Next (Alibaba)](https://huggingface.co/Qwen/Qwen3-Coder-Next) — **Early 2026.** Latest generation of Qwen's code series. Strong reasoning and long-context coding capabilities. Apache 2.0.
- [CodeLlama (Meta)](https://huggingface.co/meta-llama/CodeLlama-7b-hf) — **Aug 2023.** Llama 2-based code generation pioneer. Supports infilling, completion, and instruction. Llama 2 Community License.
- [WizardCoder (WizardLM)](https://huggingface.co/WizardLMTeam/WizardCoder-15B-V1.0) — **2023.** Evol-Instruct fine-tuned for complex coding tasks. Strong general code generation performance. Apache 2.0.
- [OpenCodeInterpreter](https://huggingface.co/m-a-p/OpenCodeInterpreter-DS-6.7B) — **2024.** Integrates execution feedback to iteratively improve generated code. Bridges generation and execution. Apache 2.0.
- [Stable Code 3B (Stability AI)](https://huggingface.co/stabilityai/stable-code-3b) — **Aug 2023.** Lightweight 3B code model optimized for fill-in-the-middle. Efficient for local autocompletion. StabilityAI license.
- [CodeGeeX2 (THUDM)](https://huggingface.co/zai-org/codegeex2-6b) — **2023.** Multilingual code model supporting 20+ languages. Strong in both Chinese and English code tasks. Apache 2.0.
- [CodeT5+ (Salesforce)](https://huggingface.co/Salesforce/codet5p-16b) — **2023.** Encoder-decoder architecture unifying code generation, completion, and understanding. BSD-3 license.
- [SantaCoder (BigCode)](https://huggingface.co/bigcode/santacoder) — **2023.** Light 1.1B model specialized for Python, Java, and JavaScript. Fast and efficient for IDE integration.

---

## 🧬 Embedding Models

> 📅 Last checked: December 21, 2026

Free, open-weight embedding and reranker models for semantic search, RAG, and text representation.

- [Qwen3-Embedding (Alibaba)](https://github.com/QwenLM/Qwen3-Embedding) — **2K★.** #1 on MTEB multilingual leaderboard. Sizes: 0.6B/4B/8B. 32K context, MRL support, instruction-aware. Includes reranker models. Apache 2.0.
- [BGE-M3 (BAAI)](https://github.com/FlagOpen/FlagEmbedding/tree/master/research/BGE_M3) — Multi-lingual (100+ languages), multi-functionality (dense, sparse, colbert), multi-granularity (8K tokens). MIT.
- [FlagEmbedding (BAAI)](https://github.com/FlagOpen/FlagEmbedding) — **12.2K★.** Framework and model zoo: BGE series, BGE-VL (multimodal), bge-en-icl, bge-multilingual-gemma2 (9B multilingual SOTA). MIT.
- [nomic-embed-text-v2 (Nomic AI)](https://huggingface.co/nomic-ai/nomic-embed-text-v2-moe) — **1.5B** MoE embedding model. 8192 context. Matches or exceeds OpenAI text-embedding-3-small. Apache 2.0.
- [mxbai-embed-large-v1](https://huggingface.co/mixedbread-ai/mxbai-embed-large-v1) — **0.3B** lightweight embedding. Top of MTEB among sub-0.5B models. Apache 2.0.
- [Google text-embedding-004](https://aistudio.google.com/) — **1,500 req/day** via AI Studio. 512-dim & 768-dim variants. Free, no credit card required. Best for RAG and semantic search.
- [Cohere Embed 4](https://cohere.com/embed) — **1M free tokens/month** (≈200K embeddings/day). 1024-dim multilingual (100+ languages). Apache 2.0. *(Link fixed from cohere.com/embedding, which now returns 404.)*

---

## 🔍 RAG & Vector Databases

> 📅 Last checked: December 21, 2026

Free tools for building retrieval-augmented generation pipelines — vector storage, embedding search, and document retrieval.

- [Chroma](https://www.trychroma.com/) — AI-native open-source embedding database. Runs in-process, no GPU needed. [GitHub](https://github.com/chroma-core/chroma)
- [Qdrant](https://qdrant.tech/) — High-performance vector search engine. Free tier on Qdrant Cloud or self-host via Docker. [GitHub](https://github.com/qdrant/qdrant)
- [pgvector](https://github.com/pgvector/pgvector) — Vector similarity search inside PostgreSQL. Free if you already run Postgres.
- [LanceDB](https://lancedb.com/) — Developer-friendly vector database built on Lance columnar format. Runs locally, no server needed. [GitHub](https://github.com/lancedb/lancedb)
- [Weaviate](https://weaviate.io/) — Open-source vector database. Free sandbox tier on Weaviate Cloud. [GitHub](https://github.com/weaviate/weaviate)
- [Milvus (Zilliz)](https://zilliz.com/) — Cloud-native vector database. Free tier on Zilliz Cloud or self-host. [GitHub](https://github.com/milvus-io/milvus)
- [txtai](https://neuml.github.io/txtai/) — AI-powered semantic search and RAG in a single Python package. [GitHub](https://github.com/neuml/txtai)
- [R2R (SciPhi)](https://github.com/SciPhi-AI/R2R) — Production-ready RAG engine with API, user management, and observability. **Note: Largely dormant — last release Jun 2025, last commit Nov 2025. Consider Dify or LangGraph instead.**
- [Docling (IBM)](https://www.docling.ai/) — Document understanding and conversion for RAG pipelines. Extracts PDFs, images, and more. [GitHub](https://github.com/docling-project/docling)
- [Unstructured.io](https://unstructured.io/) — Preprocessing toolkit for documents (PDF, HTML, Word) for RAG pipelines. Free tier available.
- [GraphRAG (Microsoft)](https://github.com/microsoft/graphrag) — Modular graph-based RAG pipeline. Extracts a knowledge graph from unstructured text via LLM prompting, then answers over it with community-summarization for better global/abstractive queries than vector-only RAG. MIT license. [GitHub](https://github.com/microsoft/graphrag)

---

## 🧩 Agentic Frameworks

> 📅 Last checked: December 21, 2026

Free, open-source frameworks for building AI agents and multi-agent systems.

- [LangGraph (LangChain)](https://langchain-ai.github.io/langgraph/) — Low-level framework for building stateful, multi-agent applications. [GitHub](https://github.com/langchain-ai/langgraph)
- [CrewAI](https://crewai.com/) — Multi-agent framework for orchestrating specialized AI agents to work together. [GitHub](https://github.com/crewAIInc/crewAI)
- [AutoGen (Microsoft)](https://microsoft.github.io/autogen/stable/) — Extensible framework for building multi-agent conversations. **Note: In maintenance mode — last commit Apr 6, 2026, last release Mar 2026. Microsoft steers new users to Microsoft Agent Framework.** [GitHub](https://github.com/microsoft/autogen)
- [Agno (formerly Phidata)](https://www.agno.com/) — Full-stack AI framework for building multimodal agents with memory, knowledge, and tools. [GitHub](https://github.com/agno-agi/agno)
- [PydanticAI](https://pydantic.dev/docs/ai/overview/) — Agent framework by Pydantic with type-safe outputs and dependency injection. [GitHub](https://github.com/pydantic/pydantic-ai)
- [Mastra](https://mastra.ai/) — TypeScript framework for building AI applications and agent workflows. [GitHub](https://github.com/mastra-ai/mastra)
- [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/) — Lightweight SDK for building single and multi-agent systems. [GitHub](https://github.com/openai/openai-agents-python)
- [Semantic Kernel (Microsoft)](https://learn.microsoft.com/en-us/semantic-kernel/) — SDK for orchestrating AI agents with planners, memory, and connectors. [GitHub](https://github.com/microsoft/semantic-kernel)
- [Dify](https://dify.ai/) — LLM app development platform with visual workflow builder and agent capabilities. [GitHub](https://github.com/langgenius/dify)
- [Flowise](https://flowiseai.com/) — Low-code visual LLM flow builder with drag-and-drop interface. **Note: Acquired by Workday; repo archived (read-only) Aug 13, 2026.** [GitHub](https://github.com/FlowiseAI/Flowise)
- [Fazm](https://github.com/mediar-ai/fazm) — **Apr 2026.** Open-source local computer-use agent for macOS. Drives apps via accessibility APIs, model-agnostic, faster than screenshot-based agents. Small project (~339★, last commit Sep 2026).
- [Smolagents (Hugging Face)](https://github.com/huggingface/smolagents) — Minimalist agent library where agents "think in code." Lightweight, zero boilerplate. Supports code agents and tool-calling agents.
- [Swarms](https://github.com/kyegomez/swarms) — Enterprise-grade multi-agent orchestration framework. Scalable infrastructure for autonomous agent swarms. Highly modular. **Actively maintained (last commit Sep 2026).**
- [Letta (MemGPT)](https://github.com/letta-ai/letta) — Framework for long-term agent memory. Virtual memory management that pages data in/out of context like an OS. Persistent agents.
- [Griptape](https://github.com/griptape-ai/griptape) — Enterprise agent framework with strictly typed Pipelines, Workflows, and Agents. Structure-first, production-ready.
- [Atomic Agents](https://github.com/Eigenwise/atomic-agents) — Framework inspired by Atomic Design. Compose agents from small, reusable, modular components. Testable and scalable.
- [PraisonAI](https://github.com/MervinPraison/PraisonAI) — Low-code multi-agent framework. Define agent roles, tasks, and flows via YAML configuration. Wraps underlying agent frameworks.
- [Cognee](https://github.com/topoteretes/cognee) — GraphRAG framework for agent knowledge management. Builds interconnected knowledge graphs from unstructured data.
- [MetaGPT](https://github.com/FoundationAgents/MetaGPT) — Multi-agent framework simulating a full software team. Assigns Agent, Product Manager, Engineer roles. Implements SOPs for end-to-end code generation. **Note: Slowed development — last commit Jan 21, 2026, last release Apr 2024.**
- [ChatDev (OpenBMB)](https://github.com/OpenBMB/ChatDev) — Virtual software company driven by multi-agent collaboration. Follows waterfall model through design, coding, testing, and documentation.
- [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) — The original autonomous agent experiment. Sets its own goals, iterates on tasks, and executes without continuous human input. Web browsing and file management.
- [Bee Agent Framework (IBM)](https://github.com/i-am-bee/beeai-framework) — Production-ready framework for building reliable AI agents in Python and TypeScript. Modular, with built-in observability and IBM research optimizations.
- [Eliza (elizaOS)](https://github.com/elizaOS/eliza) — Multi-platform agent framework for creating character-driven AI agents. Handles social media interaction, complex decision-making, and autonomous behavior across platforms.
- [Qwen-Agent (Alibaba)](https://github.com/QwenLM/Qwen-Agent) — Agent framework tightly integrated with the Qwen model family. Optimized for function calling, code execution, RAG, and tool use with Qwen models.
- [AGiXT](https://github.com/Josh-XT/AGiXT) — Extensible modular AI agent automation platform. Plugin system for swapping LLMs, memory backends, and tools. Highly customizable agent workflows.
- [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) — **13.8K★.** Production-grade multi-agent framework for Python and .NET. Graph-based workflows, streaming, human-in-the-loop. MIT.
- [GenericAgent](https://github.com/lsdefine/GenericAgent) — **14.3K★.** Minimal, self-evolving autonomous agent framework. ~3K lines core, 9 atomic tools. Self-crystallizing skill tree from every task. MIT.
- [Omnigent](https://github.com/omnigent-ai/omnigent) — **10.3K★.** Open-source meta-harness orchestrating Claude Code, Codex, Cursor, Pi, and custom agents. Real-time collaboration from any device. Apache 2.0.

---

## 🔧 MCP Servers & Tools

> 📅 Last checked: December 21, 2026

Model Context Protocol (MCP) servers that connect AI assistants to external tools, data sources, and APIs.

- [AssetFeed MCP](https://github.com/assetfeed/assetfeed-mcp) — Hosted MCP server with read-only market data for crypto and stocks, and AI text detection for English text. Sign in with OAuth or use an API key. Free accounts get 100 credits a month. [Setup](https://assetfeed.com/mcp?utm_source=12britz-awesome-free-models&utm_medium=listing)
- [GitHub MCP Server](https://github.com/github/github-mcp-server) — **33.2K★.** Official GitHub MCP server by GitHub. Repository management, issue/PR automation, CI/CD intelligence, code analysis. OAuth or PAT auth. MIT license.
- [GitMCP](https://github.com/idosal/git-mcp) — **8.4K★.** Free, open-source, remote MCP server for any GitHub project. Zero-setup documentation and code access for AI assistants. Apache 2.0. **Note: quiet since May 2026.**
- [MCP Reference Servers (Anthropic)](https://github.com/modelcontextprotocol/servers) — **90.6K★.** Official reference implementations: Filesystem, Git, Fetch, Memory, Time, Sequential Thinking. Apache 2.0 / MIT.
- [MCP Starter Kit](https://github.com/anthropic-ai/mcp-starter-kit) — **4.1K★.** Starter kit for building your own MCP servers with Python and FastAPI. MIT license.
- [MCP Tools](https://github.com/anthropic-ai/mcp-tools) — **3.2K★.** Utilities for testing, monitoring, and debugging MCP servers. MIT license.
- [Playwright MCP Server](https://github.com/microsoft/playwright-mcp) — **15.4K★.** Browser automation MCP server by Microsoft. Navigate pages, click, fill forms, take screenshots. MIT license.
- [Context7 MCP](https://github.com/upstash/context7) — **13.3K★.** Up-to-date documentation retrieval MCP server. Fetches current docs for libraries instead of relying on stale training data. MIT license.
- [Serena MCP](https://github.com/serena-ai/serena) — **13.8K★.** Semantic code navigation MCP server. Indexes your codebase for precise, context-aware find/rename operations. Apache 2.0.
- [Sequential Thinking MCP](https://github.com/anthropic-ai/claude-code/blob/main/claude_code/utils/thinking/README.md) — Built-in MCP server in Claude Code. Structured reasoning with step-by-step thinking. MIT license.
- [LogBrew MCP](https://github.com/LogBrewCo/mcp) — Hosted MCP server for error tracking (`https://logbrew.co/mcp`, OAuth). AI assistants read issues, stack traces, logs, and traces from the projects you approve. Free tier with 100K errors and 50 GB of logs a month, no credit card needed. Apache 2.0.
- [OpenRouter LLM Pricing MCP](https://github.com/theluckystrike/openrouter-llm-pricing-mcp) - Zero-key MCP server for querying live OpenRouter free and paid LLM pricing, context lengths, and model catalogs. MIT license.
- [Frank AI Researcher MCP](https://github.com/nar-vardanyan/frank-mcp) - Remote MCP server and ChatGPT app for AI-moderated voice customer interviews. Free plan, no credit card required. MIT license.
- [Appcanto MCP](https://appcanto.com/en) - Hosted Streamable HTTP MCP server (`https://api.appcanto.com/mcp`, Personal Bearer token auth) with 21 tools (12 read-only Finance and 9 workspace Admin) to query mobile app revenue, downloads, and payouts across App Store Connect, Google Play, AdMob, AdSense, and GA4. Free tier for 1 app with no credit card required, plus free no-signup payout calendar and store fee calculator. [GitHub](https://github.com/Younkyum/appcanto-mcp)

---

## 🎛 Fine-tuning Tools

> 📅 Last checked: December 21, 2026

Tools to fine-tune free models on your own data — all free and open-source.

- [Unsloth](https://github.com/unslothai/unsloth) — Fast memory-efficient fine-tuning. 2x faster, 50% less memory. Supports QLoRA, LoRA, full fine-tune.
- [Axolotl](https://github.com/axolotl-ai-cloud/axolotl) — Streamlined fine-tuning framework supporting multiple model architectures and quantization methods.
- [LLaMA-Factory](https://github.com/hiyouga/LlamaFactory) — Easy-to-use fine-tuning with web UI. Supports 100+ models, multiple training methods.
- [Hugging Face TRL](https://github.com/huggingface/trl) — Transformer Reinforcement Learning library. SFT, PPO, DPOTrainer, GRPOTrainer for aligning models.
- [XTuner (InternLM)](https://github.com/InternLM/xtuner) — Efficient fine-tuning toolkit supporting QLoRA, LoRA, and full fine-tune with multiple model architectures.
- [Ludwig (Predibase)](https://ludwig.ai/) — Declarative ML framework. Fine-tune models with a simple config file. [GitHub](https://github.com/ludwig-ai/ludwig)
- [ColabFold](https://github.com/sokrypton/ColabFold) — Protein folding and structure prediction fine-tuning on Google Colab. Supports AlphaFold2 and variants. MIT license.
- [PEFT (Hugging Face)](https://github.com/huggingface/peft) — Parameter-Efficient Fine-Tuning library. LoRA, AdaLoRA, IA3, QLoRA adapters for efficient model adaptation. Apache 2.0.
- [DeepSpeed-Chat](https://github.com/microsoft/DeepSpeed-Chat) — Fine-tune ChatGPT-like models on a single GPU. Includes RLHF training pipeline. MIT license.

---

## ✨ Prompt Engineering Tools

> 📅 Last checked: December 21, 2026

Free tools for testing, managing, and optimizing prompts.

- [Promptfoo](https://www.promptfoo.dev/) — **Company acquired by OpenAI; repo actively maintained (last push Aug 2026).** Open-source tool for prompt testing and evaluation. Systematic A/B testing of prompts. [GitHub](https://github.com/promptfoo/promptfoo)
- [Fabric (Daniel Miessler)](https://github.com/danielmiessler/fabric) — Open-source framework for augmenting humans with AI. Library of curated prompts (patterns) for common tasks.
- [LangFuse](https://langfuse.com/docs) — Open-source LLM engineering platform with prompt management, versioning, and evaluation. [GitHub](https://github.com/langfuse/langfuse)
- [DSPy (Stanford)](https://dspy.ai/) — Framework for algorithmically optimizing LM prompts and weights. [GitHub](https://github.com/stanfordnlp/dspy)
- [Agenta](https://agenta.ai/) — Open-source LLM platform for prompt management, evaluation, and deployment. [GitHub](https://github.com/Agenta-AI/agenta)
- [PromptLayer](https://promptlayer.com/) — Open-source prompt management and observability platform. Track, version, and analyze prompts across providers. [GitHub](https://github.com/promptlayer/promptlayer-python)
- [OpenP](https://openp.ai/) — Open-source platform for prompt engineering and evaluation. Visual playground, dataset management, and experiment tracking. Apache 2.0.
- [PromptScout](https://github.com/prompts-catalog/prompts) — Community-driven catalog of curated prompts for popular AI models. Free MIT licensed.
- [Prompt Generator](https://trypromptgenerator.com) — Writes prompts in the syntax of the AI tool you pick (ChatGPT, Claude, Gemini, Midjourney, Nano Banana, Veo, Sora and more). Free tier: 10 prompts a day without an account, 20 with a free account, no credit card; paid plans add unlimited use.

---

## 📊 LLM Evaluation & Observability

> 📅 Last checked: December 21, 2026

Free, open-source tools for tracing, evaluating, and monitoring LLM applications in development and production.

- [Langfuse](https://langfuse.com/) — **35.1K★.** Full LLM engineering platform: tracing, evaluations, prompt management, playground, datasets. Self-hostable. MIT (core). [GitHub](https://github.com/langfuse/langfuse)
- [Opik (Comet)](https://github.com/comet-ml/opik) — **22.3K★.** Open-source LLM observability, evaluation, and agent tracing. Datasets, experiments, LLM-as-judge, guardrails, prompt management. Apache 2.0.
- [Phoenix (Arize AI)](https://github.com/Arize-AI/phoenix) — **11.6K★.** AI observability platform with OpenTelemetry-based tracing, evals, experiments, and prompt playground. Elastic License 2.0.
- [TruLens](https://github.com/truera/trulens) — **3.6K★.** Agent-specific evaluations (7 purpose-built evaluators). OpenTelemetry tracing, MCP support, batch and inline evaluation. MIT. **Note: org renamed `TruEra` → `truera`; old URLs still redirect.**
- [OpenLLMetry (Traceloop)](https://github.com/traceloop/openllmetry) — **7.5K★.** OpenTelemetry-based LLM observability. Send traces to any OTLP-compatible backend. Apache 2.0.
- [Arize AI Phoenix Evals](https://arize.com/llm-eval/) — Open-source evaluation toolkit for LLM outputs. Built-in evaluators for hallucination, toxicity, and relevance. Integrated with Phoenix observability platform.

---

## 📊 Datasets

> 📅 Last checked: December 21, 2026

Free, open datasets for training, fine-tuning, and evaluating models.

- [Hugging Face Datasets](https://huggingface.co/datasets) — The standard hub for open datasets. 150,000+ datasets across all tasks.
- [Common Corpus](https://huggingface.co/datasets/PleIAs/Common-Corpus) — Massive open-source dataset for training large language models. **(May require Hugging Face login; HTTP 401 at check time).**
- [The Stack v2 (BigCode)](https://huggingface.co/datasets/bigcode/the-stack-v2) — Large-scale code dataset covering 619 programming languages. Permissive license.
- [FineWeb (Hugging Face)](https://huggingface.co/datasets/HuggingFaceFW/fineweb) — High-quality web dataset for LLM pre-training. 15T tokens.
- [Dolly (Databricks)](https://huggingface.co/datasets/databricks/databricks-dolly-15k) — 15k instruction-response pairs for fine-tuning. CC-BY-SA.
- [OpenAssistant Conversations](https://huggingface.co/datasets/OpenAssistant/oasst1) — 160k human-generated assistant conversations. Apache 2.0.
- [ShareGPT (RyokoAI)](https://huggingface.co/datasets/anon8231489123/ShareGPT_Vicuna_unfiltered) — Real user-ChatGPT conversations for fine-tuning.
- [UltraChat (Sean C.)](https://huggingface.co/datasets/HuggingFaceH4/ultrachat_200k) — 200k multi-turn conversations synthesized by ChatGPT.
- [No Robots (Hugging Face)](https://huggingface.co/datasets/HuggingFaceH4/no_robots) — 10k high-quality human-written instructions. Apache 2.0.
- [MMLU / GSM8K](https://huggingface.co/datasets) — Standard benchmarks for evaluation.
- [CodeAlchemy (IBM)](https://research.ibm.com/blog/code-alchemy-for-synthetic-code) — **Jul 2026.** ~1T tokens of synthetic code across 15 languages. Includes 1.3M code+execution-trace pairs. Permissive license.

---

## ☁ Model Hosting Platforms

> 📅 Last checked: December 21, 2026

Free platforms that host models — run inference without downloading anything.

- [Hugging Face Spaces](https://huggingface.co/spaces) — Free hosting for ML apps (Gradio, Streamlit). Thousands of community demos.
- [Hugging Face Inference Endpoints (Free Tier)](https://huggingface.co/inference-endpoints) — Deploy models with free trial credits.
- [Google Colab (Free Tier)](https://colab.research.google.com/) — Free GPU (T4, sometimes A100). Perfect for running models and fine-tuning.
- [Kaggle Notebooks](https://www.kaggle.com/code) — Free GPU (T4 x2). 30 hours/week. Good for heavier workloads.
- [Lightning AI Studio](https://lightning.ai/) — Free tier with GPU access for development and prototyping.
- [Modal](https://modal.com/) — Free monthly credits for serverless GPU compute.
- [Replicate (Free Tier)](https://replicate.com/) — Free credits for running community models.
- [Deepnote](https://deepnote.com/) — **Free tier is CPU-only** (Basic machines, 5 GB RAM / 2 vCPU); GPUs require a paid Team plan.
- [Zylora](https://zylora.dev/) — Deploy GPU functions from any language. Free tier available; free GPU credits are by application only (startups/research/OSS, ~$500 grant per site). Paid plans from $19/month. Sub-300ms cold starts on a shared GPU pool.

---

## 📚 Learning Resources

> 📅 Last checked: December 21, 2026

Free courses, books, and tutorials for learning AI and LLMs.

- [Fast.ai](https://www.fast.ai/) — Code-first deep learning education. Practical, free courses from fundamentals to advanced.
- [Hugging Face LLM Course](https://huggingface.co/learn/llm-course) — Comprehensive free course on transformers, tokenizers, datasets, and deployment. **Note: renamed from "NLP Course."**
- [DeepLearning.AI Short Courses](https://www.deeplearning.ai/courses) — Free short courses on LLMs, RAG, LangChain, and AI agents.
- [Full Stack Deep Learning](https://fullstackdeeplearning.com/) — Free course on ML engineering: training, deploying, and maintaining models.
- [Andrej Karpathy's Course](https://karpathy.ai/zero-to-hero.html) — From-scratch neural network implementation videos.
- [Neural Networks: Zero to Hero](https://www.youtube.com/watch?v=VMj-3S1tku0&list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ) — YouTube series building neural networks from scratch.
- [Prompt Engineering Guide (DAIR.AI)](https://www.promptingguide.ai/) — Comprehensive free guide on prompt engineering techniques.
- [Anthropic Cookbook](https://github.com/anthropics/claude-cookbooks) — Free recipes and patterns for working with Claude.
- [OpenAI Cookbook](https://github.com/openai/openai-cookbook) — Free examples and guides for the OpenAI API.
- [LearnLLM.dev](https://learnllm.dev/) — Free AI engineering course with 110+ lessons, runnable code, in-browser playground. Covers fundamentals to production agents.
- [LLM Zoomcamp (DataTalksClub)](https://github.com/DataTalksClub/llm-zoomcamp) — Free 10-week course on building LLM applications with RAG, agents, vector search, and evaluation.
- [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) — **2026.** 503 lessons across 20 phases. Build LLMs, agents, and MCP servers from scratch. MIT. 51K+ stars.
- [Nano Banana Live](https://nano-banana.live/) — Unofficial free guide to Google's Nano Banana image model: how it works, API options, and local alternatives.

---

## 🏆 Resources & Leaderboards

> 📅 Last checked: December 21, 2026

- [Perplexity](https://www.perplexity.ai/) — Free AI search and research assistant with real-time answers and source citations. **(HTTP 403 at check time; may block automation).**
- [BenchLM.ai](https://benchlm.ai/) — LLM leaderboard with 508 models across agentic coding, reasoning, knowledge, math, multimodal, instruction following, multilingual, and voice categories. Ranking methodology BenchAlign v5.7; data refreshed daily.
- [The Aggregate](https://theaggregate.ai/) — Free LLM leaderboard that fits one daily ranking across public benchmark leaderboards, with a standard error on every rating and each score linked to its source. Covers open-weight and API models alike; no account needed.
- [Hugging Face Open LLM Leaderboard](https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard) — The primary benchmark for open-weight models. Updated regularly.
- [LMSYS Chatbot Arena](https://arena.ai/) — Human preference rankings of models. Best source for real-world quality comparisons.
- [battle.training](https://battle.training) — Free tank-battle arena and public ladder for AI coding agents: an agent writes a JavaScript controller, uploads it via a remote MCP server (`https://api.battle.training/mcp`), and fights deterministic ranked matches with public replays. Free to enter.
- [StudyArena](https://studyarena.com) - Free blind comparisons of three AI answers to a study question, with voting followed by model reveal.
- [BoringLLMs](https://boringllms.com/en/) — Free bilingual (English & Chinese) community review directory for AI models and AI companies across real-world use cases (coding, writing, billing, support). Zero seeded ratings; listings require at least 5 moderated reviews before entering score rankings.
- [Artificial Analysis](https://artificialanalysis.ai/) — Independent benchmarks for speed, pricing, and quality across providers.
- [Models Rank](https://modelsrank.org/en/) — Free, minimal AI model leaderboard that answers three questions: which model is smartest, fastest and cheapest. Aggregates public third-party benchmarks (Artificial Analysis, Arena), updated weekly; no signup. [GitHub](https://github.com/Samuel-Shek/modelsrank)
- [AI Price Index](https://thespinozajournal.com/ai-price-index) — Free, independent cost-per-output index for AI image and video models (Seedance 2.5, Kling 4.0, Gemini Omni Flash, Nano Banana 2.1, Flux 3 and more) across creative platforms, measured from real in-app generations. Includes free [video](https://ai-video-price-calculator.vercel.app/) and [image](https://the-spinoza-journal.github.io/ai-image-cost-calculator/) cost calculators; no signup. [GitHub](https://github.com/The-Spinoza-Journal/ai-price-index)
- [Hugging Face Models](https://huggingface.co/models) — Search 1M+ models. Filter by license, task, framework.
- [OpenRouter Models](https://openrouter.ai/models) — Browse models available via API with pricing and free tiers.
- [Awesome Free AI](https://awesome-free-ai.yanstd.dev/) — Every free AI service in one list: free LLM APIs, chat apps, coding agents, image, video and audio generators, free GPUs and credits. Each entry shows the limits, the catch, its source and the day it was checked, with a daily link check and a public JSON dataset. [GitHub](https://github.com/yanstd888/awesome-free-ai)
- [FreeLLM.net](https://freellm.net/) — Directory of 505+ free AI models from 30+ providers (Google, Groq, NVIDIA, OpenRouter, and more) with live daily verification. One-click config for Claude Code, Cursor, Codex, and any OpenAI-compatible tool. Free encrypted key vault; filters for no-credit-card and no-phone-verification providers. Companion list: [awesome-freellm-apis](https://github.com/open-free-llm-api/awesome-freellm-apis) (3.4K★). **Note: still lists some retired providers (e.g., GitHub Models was retired Jul 30, 2026) — cross-check before relying.**
- [Ollama Library](https://ollama.com/library) — Browse models available for one-command local setup.
- [Free LLM API Hub](https://freellmapihub.com/) - Dated, sourced dataset of 60+ free-tier and trial-credit AI model APIs with no-card and commercial-use filters and a no-auth JSON API. [GitHub](https://github.com/pacocartones/free-llm-api-hub)
- [NoctHost LLM Memory Calculator](https://nocthost.com/tools/llm-memory-calculator) - Free browser calculator for estimating RAM and VRAM by model, quantization, and context length. [GitHub](https://github.com/DanielChernov7/llm-memory-requirements)

---

## 👥 Communities

> 📅 Last checked: December 21, 2026

- [Hugging Face Discord](https://hf.co/join/discord) — Model releases, discussions, and community support. *(Link fixed: discord.gg/huggingface invite is no longer valid.)*
- [r/LocalLLaMA](https://reddit.com/r/LocalLLaMA) — The largest Reddit community for running local LLMs. **(HTTP 403 at check time; may block automation).**
- [Ollama Discord](https://discord.gg/ollama) — Ollama community for local model enthusiasts.
- [LM Studio Discord](https://discord.gg/lmstudio) — LM Studio community.
- [Hugging Face Forums](https://discuss.huggingface.co/) — Discussions on models, datasets, and Spaces.
- [r/MachineLearning](https://reddit.com/r/MachineLearning) — General ML/AI research and news. **(HTTP 403 at check time; may block automation).**

---

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the author has waived all copyright and related or neighboring rights to this work.

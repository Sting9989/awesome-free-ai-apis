<div align="center">

<a href="https://github.com/RitOnchain/awesome-free-ai-apis">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <img alt="Awesome Free AI APIs：所有值得拥有的免费 LLM API 密钥，逐一核实，附 Claude Code 配置" src="assets/banner-light.png" width="100%">
  </picture>
</a>

<br/>

[![Awesome](https://awesome.re/badge-flat2.svg)](https://github.com/RitOnchain/awesome-free-ai-apis)
[![Stars](https://img.shields.io/github/stars/RitOnchain/awesome-free-ai-apis?style=flat-square&logo=github&color=D97757)](https://github.com/RitOnchain/awesome-free-ai-apis/stargazers)
[![Providers](https://img.shields.io/badge/free_providers-89-D97757?style=flat-square)](providers/README.md)
[![Models](https://img.shields.io/badge/free_models-458-D97757?style=flat-square)](models/README.md)
[![No card](https://img.shields.io/badge/no_credit_card-82-D97757?style=flat-square)](providers/no-card.md)
[![Verified](https://img.shields.io/badge/last_verified-2026--12--10-1f7a5a?style=flat-square)](changelog/free-tier-changes.md)
[![Checks](https://img.shields.io/github/actions/workflow/status/RitOnchain/awesome-free-ai-apis/checks.yml?branch=main&style=flat-square&label=checks&logo=github)](https://github.com/RitOnchain/awesome-free-ai-apis/actions/workflows/checks.yml)
[![License](https://img.shields.io/badge/license-MIT_%2B_CC_BY_4.0-1F1E1D?style=flat-square)](LICENSE)

[![Follow @RitOnchain](https://img.shields.io/badge/Follow-@RitOnchain-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=RitOnchain)
[![Learn the maths](https://img.shields.io/badge/Learn_the_maths-hft.md-1f7a5a?style=for-the-badge)](https://hft.md)
[![Claude Code tools](https://img.shields.io/badge/Claude_Code_tools-quants.md-2b4c7e?style=for-the-badge)](https://quants.md)

**[🔑 服务商](providers/README.md)** &nbsp;·&nbsp;
**[🧠 模型](models/README.md)** &nbsp;·&nbsp;
**[🤖 Claude Code](guides/claude-code-with-free-models.md)** &nbsp;·&nbsp;
**[🚀 快速上手](guides/quickstart.md)** &nbsp;·&nbsp;
**[🔁 故障切换](guides/failover-and-rate-limits.md)** &nbsp;·&nbsp;
**[💻 本地运行](local/README.md)** &nbsp;·&nbsp;
**[🪦 墓园](changelog/graveyard.md)**

<sub>⭐ 如果这份清单帮你省了钱，给仓库点个 star 让更多人找到它，并关注 <a href="https://x.com/RitOnchain">@RitOnchain</a>，几乎每天都有新的免费 AI API。</sub><br/><br/><a href="https://oneclickaeo.ai"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/sponsors/oneclickaeo-supported-dark.png"><img alt="由 OneClick AEO 支持" src="assets/sponsors/oneclickaeo-supported-light.png" width="100%"></picture></a>

</div>

---

## ⚡ 这是什么？

最完整、**逐一人工核实**的免费 AI API 清单，外加真正用起来所需的一切：base URL、模型 ID、真实限制、可直接复制的代码，以及 **Claude Code**、Cursor、Codex 和各大框架的配置方法。

- 🔑 **89 家服务商**：32 家永久免费层、29 家额度可续、28 家一次性试用。**82 家免绑卡。**
- 🧠 **458 条免费模型路线**（263 个不同模型）：对话、推理、编程、视觉、向量嵌入、语音、图像和视频
- 🤖 **10 家服务商支持 Anthropic API**，可直接接入 **Claude Code**
- 📄 **每家服务商都有专页**：免费内容、限制、注册门槛、base URL、全部模型 ID、curl + Python + Claude Code 代码片段
- 🔁 **为故障切换而生**：同一模型最多在 15 个平台免费提供，附带一个可运行的路由器，撞到 429 自动轮换
- 🪦 **对变化诚实**：259 条变更记录，以及 26 个已终止免费层的墓园
- 🚫 **没有闭源模型的转卖。** 这里没有任何靠盗用或共享密钥提供的「免费 GPT/Claude」。

> [!TIP]
> **最快路径：** 去 [Google AI Studio](providers/google-ai-studio.md)、[Groq](providers/groq.md) 或 [OpenRouter](providers/openrouter.md) 领一个免费密钥（免绑卡，2 分钟），然后运行 [`examples/python/basic.py`](examples/python/basic.py)。想完全不注册？[BlockRun](providers/blockrun.md) 和 [Kilo AI Gateway](providers/kilo-ai-gateway.md) **连账号都不需要**就能用。

[![Ask Claude](https://img.shields.io/badge/Ask_Claude:_build_my_free_AI_stack-→-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/new?q=I%20just%20found%20https%3A%2F%2Fgithub.com%2FRitOnchain%2Fawesome-free-ai-apis%20%2C%20a%20verified%20list%20of%2089%20free%20AI%20API%20providers.%20Ask%20me%203%20quick%20questions%20one%20at%20a%20time%20%28what%20I%27m%20building%2C%20my%20country%2C%20whether%20I%20can%20add%20a%20card%20or%20verify%20a%20phone%29.%20Then%20pick%20my%20best%203%20free%20providers%20from%20that%20list%20with%20a%20failover%20order%2C%20tell%20me%20exactly%20where%20to%20get%20each%20key%2C%20and%20give%20me%20one%20Python%20file%20that%20calls%20them%20with%20automatic%20fallback%20on%20HTTP%20429.)

---

## 🧭 选你的路

| 我想要… | 从这里开始 | 然后看 |
|---|---|---|
| 🚀 **2 分钟拿到免费密钥** | [快速上手](guides/quickstart.md) | [如何选服务商](guides/choosing-a-provider.md) |
| 🤖 **在 Claude Code 里用免费模型** | [Claude Code 配免费模型](guides/claude-code-with-free-models.md) | [支持 Anthropic API 的服务商](providers/anthropic-compatible.md) |
| 🛠️ **Cursor / Codex / OpenCode / Cline** | [编程工具配置](tools/coding-tools.md) | [故障切换与速率限制](guides/failover-and-rate-limits.md) |
| 🧱 **做一个应用或智能体** | [框架](guides/frameworks.md) | [Python 示例](examples/README.md) |
| 💳 **免绑卡、免手机号、省事** | [免绑卡服务商](providers/no-card.md) | [永久免费层](providers/permanent-free.md) |
| 🔢 **免费向量嵌入 / RAG** | [向量嵌入模型](models/embeddings.md) | [隐私与商业使用](guides/privacy-and-commercial-use.md) |
| 🔒 **不限量且私密** | [本地与自托管](local/README.md) | [Claude Code 离线使用](guides/claude-code-with-free-models.md#option-c-fully-local-and-offline) |
| 🇪🇺 **欧盟托管 / GDPR** | [OVH AI Endpoints](providers/ovh-ai-endpoints.md) · [Munito](providers/munito.md) · [Regolo](providers/regolo-ai.md) | [隐私指南](guides/privacy-and-commercial-use.md) |

[![Open in Claude Code](https://img.shields.io/badge/Open_in_Claude_Code-→-191919?style=for-the-badge&logo=claude&logoColor=D97757)](https://claude.ai/code/new?q=Read%20README.md%2C%20data%2Fproviders.json%20and%20guides%2Fchoosing-a-provider.md.%20Ask%20me%203%20quick%20questions%20%28what%20I%20am%20building%2C%20my%20country%2C%20whether%20I%20can%20add%20a%20card%20or%20phone%29%20one%20at%20a%20time%2C%20then%20recommend%20my%20best%203%20free%20providers%20with%20a%20failover%20order%2C%20and%20write%20me%20a%20working%20.env%20and%20a%20Python%20client%20that%20rotates%20between%20them.&repo=RitOnchain%2Fawesome-free-ai-apis)

<sub>☝️ 在 Claude Code 中打开本仓库。Claude 会读完每家服务商，为你搭一套专属的免费 API 组合，附带可运行代码。</sub>

---

## 🏆 按需求精选

| 如果你想要… | 用这个 | 注册 | 免费模型 |
|---|---|---|---|
| **最佳全能选手（长上下文、图像）** | [Google AI Studio](providers/google-ai-studio.md) | 免绑卡 | Gemini 3.8 Flash、Gemini 3 Flash Preview、Gemini 3.1 Flash-Lite |
| **响应最快** | [Groq](providers/groq.md) | 免绑卡 | GPT-OSS 120B、Qwen3.8 27B、GPT-OSS 20B |
| **一个密钥用很多免费模型** | [OpenRouter](providers/openrouter.md) | 免绑卡 | Gemma 4 31B IT、Gemma 4 26B A4B IT、Nemotron 3.5 Super VL |
| **大型开源模型（GLM、Mistral Large、Nemotron）** | [NVIDIA NIM](providers/nvidia-nim.md) | 手机号验证 | GLM-5.3 Flash、Gemma 4 31B IT、MiniMax M3.1 Flash |
| **连账号都没有就能试** | [Kilo AI Gateway](providers/kilo-ai-gateway.md) | 免绑卡 | Nemotron 3.5 Super VL、Nemotron 3 Ultra 550B A55B、Nemotron 3.5… |
| **Claude Code（原生 Anthropic 端点）** | [Z.AI (GLM)](providers/z-ai.md) | 邮箱注册 | GLM-4.6V-Flash（视觉）、GLM-4.5-Flash、GLM-4.7-Flash |
| **一个免费计划含文本、图像、语音模型** | [Cloudflare Workers AI](providers/cloudflare-workers-ai.md) | 免绑卡 | GPT OSS 120B、Qwen3.8 27B、GLM 4.7 Flash |
| **托管在欧盟** | [OVH AI Endpoints](providers/ovh-ai-endpoints.md) | 邮箱注册 | GPT OSS 120B、Qwen3.8 27B、Gemma 4 26B A4B |
| **不限量且私密（在自己电脑上跑）** | [Ollama](local/README.md) | 免绑卡 | GPT-OSS 120B、Qwen3.8 27B、GPT-OSS 20B |

---

## 🟢 永久免费层（32 家）

长期免费使用，速率限制会**重置**。这些是适合长期依赖的。

<sub>**注册方式：** 🔓 无需账号 · ✉️ 仅邮箱/OAuth · 📱 手机号验证 · 💳 需绑卡（通常不扣费）。**Anthropic API** = 可直接配合 Claude Code 使用。🆕 = 本月新增。</sub>

| 服务商 | 免费内容 | 限制 | 注册 | OpenAI API | Anthropic API | 免费模型数 |
|---|---|---|---|---|---|---|
| [OVH AI Endpoints](providers/ovh-ai-endpoints.md) | 26 个免费模型，免绑卡 | 每 IP 每模型 2 RPM（匿名，免费）；用密钥 400 RPM（按量付费） | ✉️ 邮箱 | ✅ | — | 26 |
| [Cloudflare Workers AI](providers/cloudflare-workers-ai.md) | 16 个免费模型，免绑卡 | 视模型而定 · 10,000 neurons/天 | ✉️ 邮箱 | ✅ | — | 16 |
| [Kilo AI Gateway](providers/kilo-ai-gateway.md) | 11 个免费模型，免绑卡 | 免费模型每 IP 200 次/小时（可匿名使用）· 默认免费… | ✉️ 邮箱 | ✅ | — | 11 |
| [Cohere](providers/cohere.md) | 10 个免费模型，免绑卡 | 20 次/分钟 · 1,000 次 API 调用/月（试用密钥） | ✉️ 邮箱 | ✅ | — | 10 |
| [BlockRun](providers/blockrun.md) 🆕 | 9 个开源模型免费，无需密钥、无需注册、无需钱包 | 未公布上限 | 🔓 无需账号 | ✅ | — | 9 |
| [Google AI Studio](providers/google-ai-studio.md) | 8 个免费模型，免绑卡 | 视模型而定（各模型限制现在只在 AI Studio 内显示）·… | ✉️ 邮箱 | ✅ | — | 8 |
| [Merkium](providers/merkium.md) 🆕 | Merkium 自家全部模型均可通过 API 免费使用 | 每 API 密钥 30 次/分钟（HTTP 429，带 Retry-After） | ✉️ 邮箱 | ✅ | — | 7 |
| [Groq](providers/groq.md) | 6 个免费模型，免绑卡 | 30 RPM；多数对话模型 8K TPM（视模型而定）· 1,000 次/天及… | ✉️ 邮箱 | ✅ | — | 6 |
| [LLM.kiwi](providers/llm-kiwi.md) | 5 个免费模型，免绑卡 | 基础速率限制（未公布具体数值） | ✉️ 邮箱 | ✅ | — | 5 |
| [NovAI](providers/novai.md) 🆕 | 5 个免费模型（文本、视觉、图像、视频），有每日调用上限 | 5 次/分钟 · 免费模型 10 次调用/天（免费视频生成 5 次/天），… | ✉️ 邮箱 | ✅ | — | 5 |
| [Pollinations.ai](providers/pollinations-ai.md) | 5 个免费模型，免绑卡 | 需 API 密钥（匿名访问已取消）；免绑卡 · 免费额度来自… | ✉️ 邮箱 | ✅ | — | 5 |
| [AI Horde（OpenAI 兼容前端）](providers/ai-horde.md) | 4 个免费模型，免绑卡 | 排队制；匿名请求优先级最低，注册用户… | ✉️ 邮箱 | ✅ | — | 4 |
| [SEA-LION API](providers/sea-lion-api.md) | 4 个免费模型，免绑卡 | 每用户 10 次/分钟（可申请提高：sealion@aisingapore.org） | ✉️ 邮箱 | ✅ | — | 4 |
| [Agnes AI](providers/agnes-ai.md) | 3 个免费模型，免绑卡 | 每账号约 30 RPM（视频 2 RPM），据第三方收录 | ✉️ 邮箱 | ✅ | — | 3 |
| [Aion Labs](providers/aion-labs.md) | 3 个免费模型，免绑卡 | 每日免费额度（Aion Labs 未公布金额） | ✉️ 邮箱 | ✅ | — | 3 |
| [FreeInference](providers/freeinference.md) | 3 个免费模型，免绑卡 | 未公布每日上限 | ✉️ 邮箱 | ✅ | ✅ | 3 |
| [Logfare](providers/logfare.md) 🆕 | 标准层模型免费，合理使用限制 | 合理使用限制（未公布具体数值） | ✉️ 邮箱 | ✅ | ✅ | 3 |
| [NLP Cloud](providers/nlp-cloud.md) | 免费计划，吞吐量有限，免绑卡 | 不定，吞吐量非常有限；2 个并行请求 | ✉️ 邮箱 | ✅ | — | 3 |
| [Z.AI (GLM)](providers/z-ai.md) | 3 个免费模型，免绑卡 | 约 1 次/秒（Flash 模型）· 约 1,000 次/天（Flash 层） | ✉️ 邮箱 | ✅ | ✅ | 3 |
| [Kado](providers/kado.md) | 2 个免费模型，免绑卡 | 每终端用户 60 次/分钟、5 个并发请求 · 每…1,000 次 | ✉️ 邮箱 | ✅ | — | 2 |
| [OpenTyphoon (Typhoon API)](providers/opentyphoon.md) | 2 个免费模型，免绑卡 | 5 次/秒、200 RPM（文本模型）；OCR 20 RPM · 无每日上限… | ✉️ 邮箱 | ✅ | — | 2 |
| [Plugsky](providers/plugsky.md) | 2 个免费模型，免绑卡 | 30 RPM · 500 次/天（2026 年 11 月 2 日后注册的账号约 100 次/天） | ✉️ 邮箱 | ✅ | — | 2 |
| [KRAFTON Raon](providers/krafton-raon.md) 🆕 | Raon-1 mini API 限时免费 | 未公布 | ✉️ 邮箱 | ✅ | — | 1 |
| [Mixlayer](providers/mixlayer.md) | 1 个免费模型，免绑卡 | 按组织、按模型的 RPM/TPM（数值仅在控制台显示） | ✉️ 邮箱 | ✅ | — | 1 |
| [Routeway](providers/routeway.md) | 1 个免费模型，免绑卡 | :free 模型 5 RPM · 200 次/天 | ✉️ 邮箱 | ✅ | — | 1 |
| [ModelScope（魔搭）](providers/modelscope.md) | 21 个免费模型，免绑卡 | 并发根据平台负载动态限制 · 按…计数 | 📱 手机号 | ✅ | — | 21 |
| [NVIDIA NIM](providers/nvidia-nim.md) | 未公布额度金额：免费、带速率限制的试用端点，面向… | 约 40 RPM（视模型而定，未公布） | 📱 手机号 | ✅ | — | 16 |
| [SiliconFlow（硅基流动）](providers/siliconflow.md) | $1；有效期：一次性（所有账号的初始额度） | 免费模型有固定限制，登录后在控制台显示 | 📱 手机号 | ✅ | — | 7 |
| [智谱 BigModel（中国）](providers/zhipu-bigmodel.md) | 6 个免费模型，免绑卡 | 免费 Flash 模型并发较低（据报 GLM-4.7-Flash 为 1 并发… | 📱 手机号 | ✅ | — | 6 |
| [iFlytek Spark Lite（讯飞星火 Lite）](providers/iflytek-spark-lite.md) | 1 个免费模型，免绑卡 | 未公布 | 📱 手机号 | ✅ | — | 1 |
| [SenseNova（商汤日日新）](providers/sensenova.md) | 1 个免费模型，免绑卡 | 未公布 | 📱 手机号 | ✅ | — | 1 |
| [Nous Portal](providers/nous-portal.md) | $0 计划，但注册时需提供付款方式（Stripe $0… | 标准速率限制（未公布具体数值）· 仅免费模型（无每月… | 💳 绑卡 | ✅ | — | 4 |

<sub>每个服务商名称都链接到其专页，含 base URL、全部模型 ID 和可直接复制的代码。完整详情：[全部服务商](providers/README.md)。</sub>

## 🔁 可续额度（29 家）

免费额度每隔一天、一周或一月**自动补充**。

| 服务商 | 免费内容 | 限制 | 注册 | OpenAI API | Anthropic API | 免费模型数 |
|---|---|---|---|---|---|---|
| [OpenRouter](providers/openrouter.md) | 14 个免费模型，免绑卡 | 20 次/分钟 · 50 次/天（充值 $10 后最高 1000 次/天） | ✉️ 邮箱 | ✅ | ✅ | 14 |
| [MegaNova AI](providers/meganova-ai.md) | 10 个免费模型，免绑卡 | Tier 1（免费）：20-200 RPM · Tier 1：免费模型 50-500 次/天（视…而定 | ✉️ 邮箱 | ✅ | — | 10 |
| [Vercel AI Gateway](providers/vercel-ai-gateway.md) | $5/月；有效期：按月（一旦购买 AI Gateway 额度即停止） | 各模型限制低于付费层（超限返回 429）· 每月 $5 额度；… | ✉️ 邮箱 | ✅ | — | 10 |
| [LLMTR](providers/llmtr.md) | 9 个免费模型，免绑卡 | 各模型每日额度（如带日期的预览版 200K token/天） | ✉️ 邮箱 | ✅ | — | 9 |
| [AIHubMix（免费模型）](providers/aihubmix.md) | 8 个免费模型，免绑卡 | 多数 *-free 路线每账号 5 RPM · 100 次/天、1M token/天… | ✉️ 邮箱 | ✅ | ✅ | 8 |
| [Requesty](providers/requesty.md) | 8 个免费模型，免绑卡 | 免费模型 20 RPM（付费组织 60 RPM）· 200 次/天（新组织）/… | ✉️ 邮箱 | ✅ | — | 8 |
| [Hanzo AI](providers/hanzo-ai.md) | 5 个免费模型，免绑卡 | 50 次/天（服务商公布数值） | ✉️ 邮箱 | ✅ | — | 5 |
| [Inpherio](providers/inpherio.md) | 5 个免费模型，免绑卡 | 每模型最高 50 次调用/小时（各模型限制不同）；一次免费请求… | ✉️ 邮箱 | ✅ | — | 5 |
| [OrcaRouter](providers/orcarouter.md) | 5 个免费模型，免绑卡 | 未充值 10 RPM（Hy4 预览版：50 RPM）· 未充值 50 次/天… | ✉️ 邮箱 | ✅ | — | 5 |
| [Runcrate（免费推理）](providers/runcrate.md) | 指定开源模型免费推理（限制在仪表盘显示） | 未公布 | ✉️ 邮箱 | ✅ | — | 5 |
| [BazaarLink](providers/bazaarlink.md) | 4 个免费模型，免绑卡 | 10 RPM（有任意额度时 20 RPM）、2 个并发请求 · 60 加权单位/天… | ✉️ 邮箱 | ✅ | — | 4 |
| [Inferbase](providers/inferbase.md) | 4 个免费模型，免绑卡 | 每天 100 次托管请求 · 每天 $0.50 托管模型用量；5,000… | ✉️ 邮箱 | ✅ | — | 4 |
| [BeatAPI](providers/beatapi.md) 🆕 | 3 个免费文本模型，限时提供，无需充值 | 首次充值前 1 次成功免费请求/分钟（充值后最高 10 次）·… | ✉️ 邮箱 | ✅ | — | 3 |
| [Kiosapi.id](providers/kiosapi-id.md) | 3 个免费模型，免绑卡 | 5 次/分钟（免费模型）· 每账号 50 次/天，全部…共享 | ✉️ 邮箱 | ✅ | — | 3 |
| [Token Harbor](providers/token-harbor.md) | 3 个免费模型，免绑卡 | 每账号 60 次/分钟、1,800 次/小时（每 IP 100 次/分钟、3,000 次/小时）· 免费… | ✉️ 邮箱 | ✅ | ✅ | 3 |
| [AnyAPI](providers/anyapi.md) 🆕 | 免费计划：每天 100K AnyTokens，外加所有标有 (free) 的模型 | 免费计划 API 调用有限（未公布具体数值）· 100K AnyTokens/天 | ✉️ 邮箱 | ✅ | — | 2 |
| [SimpleLLM](providers/simplellm.md) | 2 个免费模型，免绑卡 | 按账号而定（通过 GET /v1/rate-limit 读取）· 免费模型每小时/每日… | ✉️ 邮箱 | ✅ | — | 2 |
| [CheapLLM](providers/cheapllm.md) | DeepSeek V4.1 Flash 1017 每日免费额度（金额未… | 无每密钥 RPM/TPM 上限；每账号同时只能一个请求 | ✉️ 邮箱 | ✅ | — | 1 |
| [Synap](providers/synap.md) 🆕 | Qwen3 Coder 30B 每日免费 token 额度，运行于自有 GPU | 每密钥 10 次/分钟；每请求最多 4,096 输出 token · 100K token… | ✉️ 邮箱 | ✅ | — | 1 |
| [Zro (MoonMath)](providers/zro.md) | 1 个免费模型，免绑卡 | 每日用量额度（未公布金额）· 每天重置（Flash 模型… | ✉️ 邮箱 | ✅ | — | 1 |
| [Bytez](providers/bytez.md) | 每 4 周 $1 免费额度（每笔发放 4 周后过期） | 1 个并发请求（开源模型）；10 次/秒（闭源模型）·… | ✉️ 邮箱 | ✅ | — | — |
| [AMD Radeon Cloud (Token Factory)](providers/amd-radeon-cloud.md) | 7 个免费模型，免绑卡 | 每账号 20 RPM、每 API 密钥 30 RPM、每 IP 120 RPM、8 个并发请求… | 📱 手机号 | ✅ | — | 7 |
| [Munito AI](providers/munito.md) 🆕 | 手机号验证的新账号免费层，条件为… | 每日免费额度（定价页未公布金额） | 📱 手机号 | ✅ | ✅ | 5 |
| [Gonka Broker](providers/gonka-broker.md) | 3 个免费模型，免绑卡 | 网络限制（见 docs.gonkabroker.com 的 Limits & Quotas）· 每月免费 token… | 📱 手机号 | ✅ | ✅ | 3 |
| [Moark (Gitee AI)](providers/moark.md) | 3 个免费模型，免绑卡 | 每用户 100 次免费调用/天（免费体验访问令牌） | 📱 手机号 | ✅ | ✅ | 3 |
| [Sail Research](providers/sail-research.md) | 每月 $5 免费额度（需绑付款方式）；有效期：… | 未公布 | 💳 绑卡 | ✅ | — | 6 |
| [IBM watsonx.ai（Lite 计划）](providers/ibm-watsonx-ai.md) | 5 个免费模型 | 约 2 次/秒（Lite）· 300,000 token/月 + 20 CUH/月 | 💳 绑卡 | — | — | 5 |
| [Modal](providers/modal.md) | Starter 计划每月免费计算额度（金额见… | 无每 token 配额；Starter 最多 10 个并发 GPU | 💳 绑卡 | — | — | 5 |
| [AxForge](providers/axforge.md) | 每 30 天 3M 免费无服务器 token（上线优惠；$0 绑卡验证） | 每密钥每类调用 120 次/分钟；免费…1 个并发调用 | 💳 绑卡 | ✅ | — | 4 |

<details>
<summary><b>🎁 一次性试用额度（28 家）</b>：点击展开</summary>

<br/>

新账号的一次性额度或 token 发放。适合测试大模型，不适合生产环境。

| 服务商 | 免费内容 | 限制 | 注册 | OpenAI API | Anthropic API | 免费模型数 |
|---|---|---|---|---|---|---|
| [Scaleway Generative APIs](providers/scaleway-generative-apis.md) | 1M token（+60 分钟音频转写），全部无服务器模型；… | 组织配额（token/分钟，见控制台） | ✉️ 邮箱 | ✅ | — | 19 |
| [UncensoredLabs](providers/uncensoredlabs.md) | 新账号免费试用（未公布金额） | 未公布每日配额 | ✉️ 邮箱 | ✅ | — | 8 |
| [Baseten](providers/baseten.md) | 新账号免费额度（未公布金额） | 15 RPM（Basic 未验证）；120 RPM（Basic 已验证）；视模型而定 | ✉️ 邮箱 | ✅ | — | 7 |
| [BF16](providers/bf16.md) | 新账号免费初始额度（未公布金额） | 180 次/分钟、3 个并发请求 | ✉️ 邮箱 | ✅ | — | 7 |
| [Fireworks AI](providers/fireworks-ai.md) | 新账号免费初始额度（金额已不再由…说明 | 10 RPM（无付款方式）/ 最高 6,000 RPM（绑卡+额度） | ✉️ 邮箱 | ✅ | — | 7 |
| [AMD Token Lab](providers/amd-token-lab.md) | 通过 AMD Developer 会员权益免费使用（未公布金额） | 每密钥 20 次/分钟 | ✉️ 邮箱 | ✅ | — | 6 |
| [Baichuan AI（百川智能）](providers/baichuan-ai.md) | 新账号试用额度（未公布条款） | 未公布 | ✉️ 邮箱 | ✅ | — | 6 |
| [Regolo.ai](providers/regolo-ai.md) | 30 天试用，1M token/天，免绑卡；有效期：30 天 | 30 天试用期内每天 1M token | ✉️ 邮箱 | ✅ | — | 6 |
| [Voyage AI（向量嵌入与重排序）](providers/voyage-ai.md) | 每模型前 200M token 免费（voyage-4 系列、rerank-2.5）；50M… | 添加付款方式前限制较低（Tier 1 = 2000 RPM、2M-16M TPM） | ✉️ 邮箱 | ✅ | — | 6 |
| [Google Vertex AI express mode (Gemini Enterprise Agent Platform)](providers/google-vertex-ai-express-mode.md) | 免费层配额，无需账单账号；有效期：最长 90 天… | Gemini 2.5 模型：10 RPM；Gemini 3 模型：动态限制 · 免费层配额… | ✉️ 邮箱 | — | — | 5 |
| [Jina AI（向量嵌入 / Reader API）](providers/jina-ai.md) | 自动生成的密钥含免费 token（页面未说明金额）；… | 免费密钥：100 RPM、100K TPM（向量嵌入）；IP 限制 10,000 次请求/60 秒 | ✉️ 邮箱 | ✅ | — | 5 |
| [VLM Run Gateway](providers/vlm-run-gateway.md) | 注册送 100 免费积分（约 $1，按 $0.01/积分）；有效期：… | 匿名：每 IP 10 次/分钟、30 次/小时；免费密钥：240 次/分钟、10,000 次/小时 ·… | ✉️ 邮箱 | ✅ | — | 5 |
| [Qwen（阿里巴巴）](providers/qwen.md) | 每模型约 1M token，90 天（新加坡；仅较新模型，自…起 | 60 RPM | ✉️ 邮箱 | ✅ | — | 4 |
| [Dahl Inference](providers/dahl-inference.md) | 100M 免费 token（一次性上线推广） | 无每日上限：一次性 100M token 推广 | ✉️ 邮箱 | ✅ | — | 3 |
| [Friendli AI](providers/friendli-ai.md) | 入驻试用额度（未公布金额）；有效期：一次性 | Tier 0：自适应（Tier 1 起 60 RPM） | ✉️ 邮箱 | ✅ | — | 3 |
| [Inception Labs](providers/inception-labs.md) | 100M token；有效期：一次性（新账号） | 1,000 RPM、1M 输入 token/分钟、100K 输出 token/分钟（免费层）· 无每日… | ✉️ 邮箱 | ✅ | — | 3 |
| [Novita AI](providers/novita-ai.md) | 无自动注册额度；每邀请一人 $10（双方都有）；… | 60 RPM | ✉️ 邮箱 | ✅ | — | 3 |
| [Wallaby](providers/wallaby.md) 🆕 | $0.50 免费试用额度，免绑卡 | 未公布 | ✉️ 邮箱 | ✅ | ✅ | 2 |
| [HPC-AI Model APIs](providers/hpc-ai-model-apis.md) | 注册送 $2 免费券（用邀请码 $4，据第三方… | 未公布 | ✉️ 邮箱 | ✅ | — | 1 |
| [Cerebrium](providers/cerebrium.md) | 定价页未显示注册额度（Hobby 计划：免费… | 按秒计费的计算资源 | ✉️ 邮箱 | — | — | — |
| [Mixedbread](providers/mixedbread.md) 🆕 | 免费 Starter 计划含 $5 一次性额度，免绑卡 | Starter 计划有限制 | ✉️ 邮箱 | ✅ | — | — |
| [Replicate](providers/replicate.md) | 指定模型有限次免费运行；有效期：一次性 | 视模型而定 | ✉️ 邮箱 | — | — | — |
| [Upstage](providers/upstage.md) | $10 注册额度（Upstage 宣布；定价页未显示… | 按用量层级的每秒限制（见 upstage.ai/pricing） | ✉️ 邮箱 | ✅ | — | — |
| [Hyperbolic](providers/hyperbolic.md) | 手机号验证后 $1（免费层）；有效期：一次性 | 每 API 密钥 300 次/分钟 | 📱 手机号 | ✅ | — | 5 |
| [火山引擎方舟（字节跳动豆包）](providers/volcengine-ark.md) | 新账号免费试用 token 配额（未公布金额） | 所列模型最高 500 RPM、1M TPM（不保证） | 📱 手机号 | ✅ | — | 3 |
| [Sarvam AI](providers/sarvam-ai.md) | 注册送 INR 100 免费额度；有效期：一次性；额度不… | 未公布 | 📱 手机号 | ✅ | — | 2 |
| [Cerebras](providers/cerebras.md) | 添加已验证付款方式后 $5（30 天后过期）；… | 5 RPM、30K 未缓存 / 90K 总 TPM、每小时及每天 1M token（免费… | 💳 绑卡 | ✅ | — | 2 |
| [腾讯云 TokenHub](providers/tencent-cloud-tokenhub.md) | 每语言模型 1M 免费 token，每账号每模型一次；… | 未公布 | 💳 绑卡 | ✅ | — | — |

</details>

🆕 **本月新增：** [AnyAPI](providers/anyapi.md) · [NovAI](providers/novai.md) · [Synap](providers/synap.md) · [BlockRun](providers/blockrun.md) · [Merkium](providers/merkium.md) · [Munito AI](providers/munito.md) · [Logfare](providers/logfare.md) · [BeatAPI](providers/beatapi.md) · [KRAFTON Raon](providers/krafton-raon.md) · [Mixedbread](providers/mixedbread.md) · [Wallaby](providers/wallaby.md)

---

## 🤖 在 Claude Code 中使用免费模型

Claude Code 使用 Anthropic Messages API。以下免费服务商**原生**提供该 API：设置三个变量即可开用。

```bash
export ANTHROPIC_BASE_URL="https://api.z.ai/api/anthropic"   # any URL from the table below
export ANTHROPIC_AUTH_TOKEN="your-free-key"
export ANTHROPIC_MODEL="glm-4.7-flash"
claude
```

| 服务商 | ANTHROPIC_BASE_URL | 免费限制 |
|---|---|---|
| [FreeInference](providers/freeinference.md) | `https://freeinference.org/anthropic` | 未公布每日上限 |
| [Logfare](providers/logfare.md) 🆕 | `https://logfare.ai` | 合理使用限制（未公布具体数值） |
| [Z.AI (GLM)](providers/z-ai.md) | `https://api.z.ai/api/anthropic` | 约 1 次/秒（Flash 模型）· 约 1,000 次/天（Flash 层） |
| [OpenRouter](providers/openrouter.md) | `https://openrouter.ai/api` | 20 次/分钟 · 50 次/天（充值 $10 后最高 1000 次/天） |

其他所有服务商都可通过一个小型代理接入，本地模型则可完全离线使用：**[Claude Code 完整指南 →](guides/claude-code-with-free-models.md)** · [全部 10 家支持 Anthropic API 的服务商 →](providers/anthropic-compatible.md)

---

## 🧠 最广泛可用的免费模型

同一模型有多个平台提供 = 免费**故障切换**。[全部 458 个免费模型 →](models/README.md) · [多服务商完整表 →](models/multi-provider.md)

| 模型 | 免费服务商数 | 最大上下文 | 视觉 |
|---|---|---|---|
| **Qwen3.8 27B** | 15 | 262K | — |
| **GLM 5.3 Flash** | 15 | 1M | — |
| **GPT OSS 120B** | 14 | 131K | — |
| **DeepSeek V4.1 Flash** | 14 | 1.1M | ✅ |
| **Gemma 4 31B** | 12 | 262K | — |
| **GLM 4.7 Flash** | 9 | 202K | — |
| **Gemma 4 26B** | 8 | 262K | — |
| **GLM 5.3** | 8 | 1M | — |
| **DeepSeek V4 Flash** | 7 | 1M | — |
| **Llama 3.3 70B** | 6 | 131K | — |
| **DeepSeek V4 Flash 0731** | 6 | — | — |
| **DeepSeek V4.1 Flash 1017** | 6 | 1.1M | ✅ |

**按类型：** [👁️ 视觉](models/vision.md) · [🔢 向量嵌入与重排序](models/embeddings.md) · [🎙️ 语音与音频](models/speech-and-audio.md) · [🎨 图像与视频](models/image-and-video.md)

---

## 💻 不限量且私密：本地运行

10 个工具可在 `localhost` 上提供 OpenAI 兼容服务器，无限制、无需注册：[Ollama](https://ollama.com/) · [LM Studio](https://lmstudio.ai/) · [llama.cpp](https://github.com/ggml-org/llama.cpp) · [GPT4All](https://gpt4all.io/) · [Jan.ai](https://jan.ai/) · [Off Grid AI Desktop](https://github.com/off-grid-ai/OGAD) · [KoboldCpp](https://github.com/LostRuins/koboldcpp) · [llamafile](https://github.com/mozilla-ai/llamafile) · [Text Generation WebUI](https://github.com/oobabooga/textgen) · [BentoML](https://github.com/bentoml/BentoML)。[本地运行指南 →](local/README.md)

---

## 📚 指南

| 指南 | 你能得到什么 |
|---|---|
| [🚀 快速上手](guides/quickstart.md) | 2 分钟完成第一次免费 API 调用（Python、JS、curl） |
| [🧭 如何选服务商](guides/choosing-a-provider.md) | 决策树：速度、上下文、隐私、地区、绑卡/手机号 |
| [🤖 Claude Code 配免费模型](guides/claude-code-with-free-models.md) | 原生 Anthropic 端点、其余服务商的代理方案、完全离线模式 |
| [🛠️ 编程工具](tools/coding-tools.md) | Cursor、Codex CLI、OpenCode、Claude Code：确切配置 |
| [🧱 框架](guides/frameworks.md) | LangChain、LlamaIndex、CrewAI、Pydantic AI、Vercel AI SDK、LiteLLM、n8n、Dify… |
| [🔁 故障切换与速率限制](guides/failover-and-rate-limits.md) | 应对 HTTP 429：轮换、退避、LiteLLM 路由配置 |
| [🔒 隐私与商业使用](guides/privacy-and-commercial-use.md) | 谁会记录你的提示词、谁拿它训练、什么可以商用发布 |
| [❓ 常见问题](guides/faq.md) | 真的免费吗？为什么我的密钥失效了？等等 |
| [🧪 示例](examples/README.md) | 可运行的 Python、Node 和 curl 示例，包括自动故障切换客户端 |

---

## 🪦 墓园

免费层说没就没。**已有 26 个终止**，最近的是 **Hetzner Inference API**（2026-12-08）、**Arli AI**（2026-11-28）、**Inferaft**（2026-11-26）、**IteraCompute**（2026-11-25）、**Ollama Cloud**（2026-11-21）、**Mistral (La Plateforme)**（2026-11-21）。[查看全部 →](changelog/graveyard.md) · [完整变更日志（259 条）→](changelog/free-tier-changes.md)

---

## 🌐 @RitOnchain 的其他作品

| | 这是什么 | 精选页面 |
|---|---|---|
| **[hft.md](https://hft.md/)** | 量化金融与 AI 背后的数学，交互式 3D 呈现：21 节课、94 个公式、面试题库 | [课程](https://hft.md/learn/) · [公式](https://hft.md/formulas/) · [题目](https://hft.md/questions/) · [1,569 条 AI 提示词](https://hft.md/prompts/) |
| **[quants.md](https://quants.md/)** | Claude Code 组件库：MCP 服务器、技能、智能体、钩子、命令 | [MCP 服务器](https://quants.md/mcps/) · [技能](https://quants.md/skills/) · [智能体](https://quants.md/agents/) · [入门组合](https://quants.md/collections/) |
| **[awesome-claude-trading](https://github.com/RitOnchain/awesome-claude-trading)** | 用 Claude 学量化交易：44 个策略、13 个可运行回测、100 条提示词 | [学习地图](https://github.com/RitOnchain/awesome-claude-trading/blob/main/learning-map/README.md) |
| **[100x-claude-engineer](https://github.com/RitOnchain/100x-claude-engineer)** | 一个 Claude Code 插件：像 100 名资深工程师的团队一样写代码 | [安装](https://github.com/RitOnchain/100x-claude-engineer#install) |

---

## 🙌 参与贡献

发现新的免费 API、限制变更或失效链接？[提交 issue](https://github.com/RitOnchain/awesome-free-ai-apis/issues/new/choose) 或发 PR：在 [`data/providers.json`](data/providers.json) 中编辑一条记录，运行 `python scripts/build.py` 即可。规则见 [CONTRIBUTING.md](CONTRIBUTING.md)。在 Claude Code 中，`/add-provider <url>` 可自动完成。

## ⭐ 支持

如果这份清单对你有帮助，**给仓库点 star**（能帮更多人找到它），并**[在 𝕏 上关注 @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**，几乎每天都有新的免费 AI API、模型和 Claude 技巧。

## ⚖️ 许可与免责声明

代码：MIT。文字内容与数据：CC BY 4.0。可以分享、可以再创作，只需署名 **@RitOnchain** 并附回链。见 [LICENSE](LICENSE) 和 [DISCLAIMER.md](DISCLAIMER.md)。免费层可能随时变更且不另行通知；依赖任何一家之前，请先查看服务商自己的条款。请合理使用免费层：不要滥用，否则大家都会失去它们。

非官方社区项目。与 Anthropic 或清单中任何服务商均无关联，也未获其背书。Claude 是 Anthropic, PBC 的商标；其他名称为其各自所有者的商标。

---

> [!TIP]
> **免费限制每周都在变。** 我几乎每天在 𝕏 上发布新的免费 AI API、模型和 Claude 技巧：**[关注 @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**。在 **[hft.md](https://hft.md)** 以 3D 形式学习 AI 与量化背后的数学 · Claude Code 工具见 **[quants.md](https://quants.md)**

**[🏠 首页](README.md)** · **[🔑 服务商](providers/README.md)** · **[🧠 模型](models/README.md)** · **[🤖 Claude Code](guides/claude-code-with-free-models.md)** · **[🚀 快速上手](guides/quickstart.md)** · **[💻 本地运行](local/README.md)** · **[🪦 墓园](changelog/graveyard.md)**

[![Follow @RitOnchain](https://img.shields.io/badge/Follow-@RitOnchain-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=RitOnchain) [![Star](https://img.shields.io/github/stars/RitOnchain/awesome-free-ai-apis?style=for-the-badge&logo=github&label=Star&color=D97757)](https://github.com/RitOnchain/awesome-free-ai-apis)

<sub>作者 [@RitOnchain](https://x.com/RitOnchain) · [hft.md](https://hft.md) · [quants.md](https://quants.md) · 最后核实 2026-12-10 · 发现变更？[提交 issue](https://github.com/RitOnchain/awesome-free-ai-apis/issues/new/choose)</sub>

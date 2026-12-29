## AskCrawl: real AI answers as JSON

**Ask ChatGPT, Perplexity, Gemini, Google AI Overviews, Doubao (豆包), DeepSeek and more on their websites, mobile apps and official APIs (46 surfaces), and get the answer text, sources (`cited` vs `found`), searches, product cards, full-page screenshots (23 surfaces, 21 conditional), platform share links (19 surfaces) and 12-month SHA-256 evidence back as JSON, priced per answer.**

**在 ChatGPT、豆包、DeepSeek、元宝、千问、Kimi、文心、Perplexity 等 46 个平台的网页、手机 App 和官方接口里提问，拿回回答原文、引用来源（区分用进回答和只搜到）、检索词、商品卡、整屏截图（23 端，21 端支持提到才截）和平台官方分享链接（19 端），支持国内 31 省与最高 241 国出口，同一个 Key 同时提供社媒搜索与被引原文详情接口，按条付费。**

```bash
pip install askcrawl   # or: npm install askcrawl
```

```python
from askcrawl import AskCrawl, DEMO_KEY

client = AskCrawl(api_key=DEMO_KEY)  # Free saved samples. Your own key collects live answers.
run = client.ask_many("Which running shoes are best for flat feet?", "chatgpt.web",
                      max_price="0.05", idempotency_key="github-demo-shoes-run-1")
answer = next(each for each in run if each["engine"] == "chatgpt.web")
print(answer["text"][:105])
print([source["url"] for source in answer["citations"] if source["cited"]][:2])
print(answer["search_queries"])
```

```text
The best running shoes for flat feet are generally **stability running shoes with a wide, supportive base
['https://www.runnersworld.com/gear/a25750345/running-shoes-flat-feet/', 'https://runrepeat.com/guides/best-flat-feet-running-shoes']
['best running shoes for flat feet stability shoes guide 2026']
```

Runs as it is, no account needed: the demo key returns saved real answers. 不用注册就能跑，演示 Key 返回存好的真实回答。

### How this differs from an official model API / 和官方模型接口有什么不同

- You get what the website, app or API you pick returned, not only what a model says over its API. With the same prompt at the same moment, 33% of the URLs Perplexity's website cited were also in its API's list ([study](https://www.askcrawl.com/research/web-vs-api/)). 拿到的是你选的网页、App 或接口真实返回的回答；同题同时问，Perplexity 网页引用的网址只有 33% 也在它的接口里。
- One request and one format for every platform. `cited` separates sources the answer used from ones it only found. 所有平台一套参数、一种格式，来源分清用了的和只搜到的。
- Each answer keeps its capture time, region, login state and raw reply. 每条都记着采集时间、地区、登录状态和原始返回。

### Platforms and prices / 平台和价格

<!-- platforms:start -->
46 platforms, basic-tier prices. "Used / found" means each source is marked as used in the answer or only found while searching.

| Platform | Asked through | Engine ID | Comes with | Per answer | Per 1,000 |
|---|---|---|---|--:|--:|
| ChatGPT | website | `chatgpt.web` | sources (used / found), searches, product cards, screenshot add-on (full tier) | `$0.0018` | `$1.80` |
| Gemini | website | `gemini.web` | sources (used / found), screenshot add-on | `$0.00225` | `$2.25` |
| Perplexity | website | `perplexity.web` | sources (used / found), searches | `$0.0032` | `$3.20` |
| Perplexity Sonar API | official API | `perplexity.api` | sources | `$0.0092` | `$9.20` |
| Claude API with web search | official API | `claude.api` | sources (used / found), searches | `$0.0189` | `$18.90` |
| Microsoft Copilot | website | `copilot.web` | sources (used / found) | `$0.00415` | `$4.15` |
| Grok | website | `grok.web` | sources, searches | `$0.00435` | `$4.35` |
| Meta AI | website | `meta_ai.web` | sources (used / found), searches, product cards, screenshot add-on (full tier) | `$0.00375` | `$3.75` |
| Google AI Overviews | website | `google.ai_overview` | sources (used / found on the full tier) | `$0.0016` | `$1.60` |
| Google AI Mode | website | `google.ai_mode` | sources (used / found), product cards, screenshot add-on | `$0.0031` | `$3.10` |
| Bing Copilot Search | website | `bing.copilot_search` | sources (used / found on the full tier), screenshot add-on (full tier) | `$0.0013` | `$1.30` |
| Naver AI Briefing | website | `naver.ai_briefing` | sources | `$0.0021` | `$2.10` |
| Naver AI Tab | website | `naver.ai_tab` | sources (used / found) | `$0.0021` | `$2.10` |
| Amazon Rufus / Alexa for Shopping | website | `amazon.assistant` | product cards | `$0.0113` | `$11.30` |
| DeepSeek API | official API | `deepseek.api` | sources (used / found), searches | `$0.0064` | `$6.40` |
| DeepSeek Web | website | `deepseek.web` | sources (used / found), searches (with thinking mode, `$0.0191` extra), screenshot add-on | `$0.0191` | `$19.10` |
| Doubao Web | website | `doubao.web` | sources (used / found), searches, product cards, screenshot add-on | `$0.0191` | `$19.10` |
| Doubao Web (signed out) | website | `doubao.web_signed_out` | sources, searches | `$0.00625` | `$6.25` |
| Tencent Yuanbao Web | website | `yuanbao.web` | sources (used / found), product cards, screenshot add-on | `$0.0191` | `$19.10` |
| Qwen Web | website | `qwen.web` | sources, searches | `$0.00625` | `$6.25` |
| Qwen Web (with screenshots) | website | `qwen.web_screenshot` | sources (used / found), searches, screenshot add-on | `$0.0191` | `$19.10` |
| ERNIE (Wenxin) Web | website | `ernie.web` | sources | `$0.0021` | `$2.10` |
| ERNIE (Wenxin) Web (with screenshots) | website | `ernie.web_screenshot` | sources, product cards, screenshot add-on | `$0.0191` | `$19.10` |
| Kimi Web | website | `kimi.web` | sources (used / found), searches, screenshot add-on | `$0.0191` | `$19.10` |
| Zhipu GLM | website | `zhipu.web` | sources (used / found), searches | `$0.0634` | `$63.40` |
| Metaso | website | `metaso.web` | sources (used / found), searches | `$0.0634` | `$63.40` |
| iFLYTEK Spark | website | `spark.web` | sources, searches | `$0.0634` | `$63.40` |
| Ant Afu | website | `afu.web` | sources (used / found), searches, screenshot add-on | `$0.0221` | `$22.10` |
| Baidu AI Search | website | `baidu.ai_search` | sources (used / found), searches | `$0.00625` | `$6.25` |
| Bing China AI Answers | website | `bing_cn.ai_search` | sources (used / found), screenshot add-on | `$0.0191` | `$19.10` |
| Quark AI Search | website | `quark.search` | sources (used / found), searches, screenshot add-on | `$0.0191` | `$19.10` |
| Quark Chat | website | `quark.chat` | sources, searches, screenshot add-on | `$0.0191` | `$19.10` |
| Weibo AI Search | website | `weibo.ai_search` | sources (used / found), screenshot add-on | `$0.0191` | `$19.10` |
| Douyin AI Search | website | `douyin.ai_search` | searches (with thinking mode, `$0.0191` extra), screenshot add-on | `$0.0253` | `$25.30` |
| Xiaohongshu Diandian | built into the platform | `xiaohongshu.diandian` | sources | `$0.1057` | `$105.70` |
| Xiaohongshu Diandian Web | website | `xiaohongshu.diandian_web` | sources, screenshot add-on | `$0.2113` | `$211.30` |
| Zhihu Zhida | built into the platform | `zhihu.zhida` | sources (used / found) | `$0.00765` | `$7.65` |
| Doubao App | mobile app | `doubao.app` | sources (used / found), searches, product cards, screenshot add-on | `$0.0191` | `$19.10` |
| Tencent Yuanbao App | mobile app | `yuanbao.app` | sources (used / found), product cards, screenshot add-on | `$0.0191` | `$19.10` |
| Qwen App | mobile app | `qwen.app` | sources (used / found), product cards, screenshot add-on | `$0.0191` | `$19.10` |
| DeepSeek App | mobile app | `deepseek.app` | sources (used / found), searches (with thinking mode, `$0.0191` extra), screenshot add-on | `$0.0221` | `$22.10` |
| Kimi App | mobile app | `kimi.app` | sources (used / found), searches, screenshot add-on | `$0.0191` | `$19.10` |
| ERNIE (Wenxin) App | mobile app | `ernie.app` | sources, product cards, screenshot add-on | `$0.0221` | `$22.10` |
| WeChat AI Search | mobile app | `wechat.ai_search` | sources (used / found), screenshot add-on | `$0.2113` | `$211.30` |
| Xiaohongshu Diandian App | mobile app | `xiaohongshu.diandian_app` | sources (used / found), screenshot add-on | `$0.2113` | `$211.30` |
| Claude | website | `claude.web` | sources | `$0.0078` | `$7.80` |
<!-- platforms:end -->

#### 中文

<!-- platforms-zh:start -->
目前开放 46 个入口。基础版单价，按美元结算；人民币是参考价，按 2026-12-22 的汇率 1 美元约 6.7 元折算。

| 平台 | 在哪提问 | 编号 | 带什么 | 每条 | 每千条 |
|---|---|---|---|--:|--:|
| ChatGPT 网页 | 网页 | `chatgpt.web` | 来源（标出用没用）、搜索词、商品卡、完整版可加截图 | `$0.0018`（约 ¥0.012） | `$1.80`（约 ¥12） |
| Gemini 网页 | 网页 | `gemini.web` | 来源（标出用没用）、可加截图 | `$0.00225`（约 ¥0.015） | `$2.25`（约 ¥15） |
| Perplexity 网页 | 网页 | `perplexity.web` | 来源（标出用没用）、搜索词 | `$0.0032`（约 ¥0.021） | `$3.20`（约 ¥21） |
| Google AI 概览 | 网页 | `google.ai_overview` | 来源（完整版标出用没用） | `$0.0016`（约 ¥0.011） | `$1.60`（约 ¥11） |
| Google AI Mode | 网页 | `google.ai_mode` | 来源（标出用没用）、商品卡、可加截图 | `$0.0031`（约 ¥0.021） | `$3.10`（约 ¥21） |
| DeepSeek 官方接口 | 官方接口 | `deepseek.api` | 来源（标出用没用）、搜索词 | `$0.0064`（约 ¥0.043） | `$6.40`（约 ¥43） |
| DeepSeek 网页 | 网页 | `deepseek.web` | 来源（标出用没用）、搜索词（要开深度思考，每条加 `$0.0191`）、可加截图 | `$0.0191`（约 ¥0.128） | `$19.10`（约 ¥128） |
| 豆包网页 | 网页 | `doubao.web` | 来源（标出用没用）、搜索词、商品卡、可加截图 | `$0.0191`（约 ¥0.128） | `$19.10`（约 ¥128） |
| 豆包网页（未登录） | 网页 | `doubao.web_signed_out` | 来源、搜索词 | `$0.00625`（约 ¥0.042） | `$6.25`（约 ¥42） |
| 元宝网页 | 网页 | `yuanbao.web` | 来源（标出用没用）、商品卡、可加截图 | `$0.0191`（约 ¥0.128） | `$19.10`（约 ¥128） |
| 千问网页 | 网页 | `qwen.web` | 来源、搜索词 | `$0.00625`（约 ¥0.042） | `$6.25`（约 ¥42） |
| 千问网页（可截图） | 网页 | `qwen.web_screenshot` | 来源（标出用没用）、搜索词、可加截图 | `$0.0191`（约 ¥0.128） | `$19.10`（约 ¥128） |
| 文心网页 | 网页 | `ernie.web` | 来源 | `$0.0021`（约 ¥0.014） | `$2.10`（约 ¥14） |
| 文心网页（可截图） | 网页 | `ernie.web_screenshot` | 来源、商品卡、可加截图 | `$0.0191`（约 ¥0.128） | `$19.10`（约 ¥128） |
| Kimi 网页 | 网页 | `kimi.web` | 来源（标出用没用）、搜索词、可加截图 | `$0.0191`（约 ¥0.128） | `$19.10`（约 ¥128） |
| 智谱 | 网页 | `zhipu.web` | 来源（标出用没用）、搜索词 | `$0.0634`（约 ¥0.425） | `$63.40`（约 ¥425） |
| 秘塔 | 网页 | `metaso.web` | 来源（标出用没用）、搜索词 | `$0.0634`（约 ¥0.425） | `$63.40`（约 ¥425） |
| 讯飞星火 | 网页 | `spark.web` | 来源、搜索词 | `$0.0634`（约 ¥0.425） | `$63.40`（约 ¥425） |
| 蚂蚁阿福 | 网页 | `afu.web` | 来源（标出用没用）、搜索词、可加截图 | `$0.0221`（约 ¥0.148） | `$22.10`（约 ¥148） |
| 百度 AI 搜索 | 网页 | `baidu.ai_search` | 来源（标出用没用）、搜索词 | `$0.00625`（约 ¥0.042） | `$6.25`（约 ¥42） |
| 必应国内版 AI 回答 | 网页 | `bing_cn.ai_search` | 来源（标出用没用）、可加截图 | `$0.0191`（约 ¥0.128） | `$19.10`（约 ¥128） |
| 夸克搜索 | 网页 | `quark.search` | 来源（标出用没用）、搜索词、可加截图 | `$0.0191`（约 ¥0.128） | `$19.10`（约 ¥128） |
| 夸克对话 | 网页 | `quark.chat` | 来源、搜索词、可加截图 | `$0.0191`（约 ¥0.128） | `$19.10`（约 ¥128） |
| 微博智搜 | 网页 | `weibo.ai_search` | 来源（标出用没用）、可加截图 | `$0.0191`（约 ¥0.128） | `$19.10`（约 ¥128） |
| 抖音 AI 搜 | 网页 | `douyin.ai_search` | 搜索词（要开深度思考，每条加 `$0.0191`）、可加截图 | `$0.0253`（约 ¥0.170） | `$25.30`（约 ¥170） |
| 小红书点点 | 平台内嵌 | `xiaohongshu.diandian` | 来源 | `$0.1057`（约 ¥0.708） | `$105.70`（约 ¥708） |
| 小红书点点（网页） | 网页 | `xiaohongshu.diandian_web` | 来源、可加截图 | `$0.2113`（约 ¥1.4） | `$211.30`（约 ¥1416） |
| 知乎直答 | 平台内嵌 | `zhihu.zhida` | 来源（标出用没用） | `$0.00765`（约 ¥0.051） | `$7.65`（约 ¥51） |
| 豆包 App | 手机 App | `doubao.app` | 来源（标出用没用）、搜索词、商品卡、可加截图 | `$0.0191`（约 ¥0.128） | `$19.10`（约 ¥128） |
| 元宝 App | 手机 App | `yuanbao.app` | 来源（标出用没用）、商品卡、可加截图 | `$0.0191`（约 ¥0.128） | `$19.10`（约 ¥128） |
| 千问 App | 手机 App | `qwen.app` | 来源（标出用没用）、商品卡、可加截图 | `$0.0191`（约 ¥0.128） | `$19.10`（约 ¥128） |
| DeepSeek App | 手机 App | `deepseek.app` | 来源（标出用没用）、搜索词（要开深度思考，每条加 `$0.0191`）、可加截图 | `$0.0221`（约 ¥0.148） | `$22.10`（约 ¥148） |
| Kimi App | 手机 App | `kimi.app` | 来源（标出用没用）、搜索词、可加截图 | `$0.0191`（约 ¥0.128） | `$19.10`（约 ¥128） |
| 文心 App | 手机 App | `ernie.app` | 来源、商品卡、可加截图 | `$0.0221`（约 ¥0.148） | `$22.10`（约 ¥148） |
| 微信搜一搜 AI | 手机 App | `wechat.ai_search` | 来源（标出用没用）、可加截图 | `$0.2113`（约 ¥1.4） | `$211.30`（约 ¥1416） |
| 小红书点点（App） | 手机 App | `xiaohongshu.diandian_app` | 来源（标出用没用）、可加截图 | `$0.2113`（约 ¥1.4） | `$211.30`（约 ¥1416） |
<!-- platforms-zh:end -->

### What you pay / 怎么收费

- Answers that could not be collected are free, and stay in the results with the reason. Answered, no-answer and refused results are charged ([how each outcome is billed](https://www.askcrawl.com/pricing/#outcomes)). 没采到不收费，原因写在结果里；有回答、没出现 AI 回答和拒绝回答的照常收费（[每种结果怎么收费](https://www.askcrawl.com/zh/pricing/#outcomes)）。
- The same `Idempotency-Key` returns the same job, so a rerun never charges twice. 同一个编号重发拿回同一个任务，不会重复扣费。
- Every request can carry a price limit. No monthly fee, and credit does not expire. 每次请求都能设上限，没有月费，余额不过期。

### Start from something that already works / 现成能用的

| | |
|---|---|
| [askcrawl](https://github.com/askcrawlhq/askcrawl) | How-to pages: one question per page, with code that runs, plus a page for each of the 46 platforms · 一问一页的教程和 46 个入口的用法 |
| [ai-visibility-tracker](https://github.com/askcrawlhq/ai-visibility-tracker) | Track your brand across AIs: one command, a report you can open offline, weekly runs on GitHub Actions. Also checks a report an agency gave you. `npx ai-visibility-tracker demo` · 自己搭 GEO 监测：一条命令出报告，每周自动跑，还能核对服务商给的报告 |
| [geo-monitor](https://github.com/askcrawlhq/geo-monitor) | 开源的 GEO 监测系统：放进你的题，到豆包、DeepSeek、元宝、千问里问一遍，出中文报告；下周再跑，告诉你哪道题换了推荐对象 · Self-hosted monitoring for Chinese AI apps, with week-to-week changes |
| [geo-tools-real-answers](https://github.com/askcrawlhq/geo-tools-real-answers) | Real app and website answers for Elmo, marmalade, GeoLook, Gego, ansvisor and GEOFlow: configs, patches and scripts · 已经在用这六个开源工具，照着做就能测豆包和 DeepSeek 的 App |
| [china-ai-changelog](https://github.com/askcrawlhq/china-ai-changelog) | 国内 AI 哪天变了什么、你的程序要改哪，附 CSV · Dated changes in DeepSeek, Yuanbao, Kimi and ERNIE that affect your data |
| [ai-answer-source-overlap](https://github.com/askcrawlhq/ai-answer-source-overlap) | Data: 2,401 answers. Do AI engines cite the same pages? Two engines share 3.9% · 数据：各家 AI 引用的网页重合多少 · [Hugging Face](https://huggingface.co/datasets/askcrawl/ai-answer-source-overlap) |
| [doubao-app-vs-api](https://github.com/askcrawlhq/doubao-app-vs-api) | Data: 150 answers. The Doubao app and its official API name different sources and brands · 数据：豆包 App 和官方接口的回答差多少，附换成自己的题重做的脚本 · [Hugging Face](https://huggingface.co/datasets/askcrawl/doubao-app-vs-api) |

### Pick your way in / 怎么接

| | |
|---|---|
| Python | [askcrawl-python](https://github.com/askcrawlhq/askcrawl-python) · [PyPI (`askcrawl`)](https://pypi.org/project/askcrawl/) |
| Node.js | [askcrawl-node](https://github.com/askcrawlhq/askcrawl-node) · [npm (`askcrawl`)](https://www.npmjs.com/package/askcrawl) |
| Command line / 命令行 | `askcrawl ask "best crm for small business" --engine chatgpt.web` (in both packages) |
| AI assistants (MCP) / AI 助手 | `https://api.askcrawl.com/mcp` · [askcrawl-mcp](https://github.com/askcrawlhq/askcrawl-mcp) ([npm](https://www.npmjs.com/package/askcrawl-mcp)) · [setup](https://www.askcrawl.com/docs/mcp/) · [中文](https://www.askcrawl.com/zh/docs/mcp/) |
| Claude Code, Codex, Cursor | [Plugin](https://github.com/askcrawlhq/askcrawl-plugin) with four skills: `/plugin marketplace add askcrawlhq/askcrawl-plugin` · 插件，装好直接问“AI 推不推荐我们” |
| `seo` CLI / `seo` 命令行 | [askcrawl-seo-provider](https://github.com/askcrawlhq/askcrawl-seo-provider) ([npm](https://www.npmjs.com/package/@askcrawl/seo-provider)): `seo providers install @askcrawl/seo-provider` · 在 Claude Code、Codex 里用 `seo` 的，装上就能查豆包、DeepSeek、元宝、千问怎么说你 |
| LangChain | [langchain-askcrawl](https://github.com/askcrawlhq/langchain-askcrawl) ([PyPI](https://pypi.org/project/langchain-askcrawl/)): an agent tool and a document loader · `pip install langchain-askcrawl` |
| Dify | [Plugin in the Dify Marketplace](https://marketplace.dify.ai/plugin/askcrawl/askcrawl), with a [ready-made brand check workflow](https://github.com/askcrawlhq/dify-plugin-askcrawl) · Dify 市场里的插件，附一个现成的品牌检查工作流 |
| OpenAI SDK | Base URL `https://api.askcrawl.com/v1` · [docs](https://www.askcrawl.com/docs/openai-compatible/) |
| n8n | [Community node](https://github.com/askcrawlhq/n8n-nodes-askcrawl) · [workflow template](https://github.com/askcrawlhq/examples/tree/main/n8n) |
| Apify | [Actor](https://apify.com/askcrawl/askcrawl-ai-answers) |
| curl, Postman | [examples](https://github.com/askcrawlhq/examples) |
| REST API | [Docs](https://www.askcrawl.com/docs/) · [中文文档](https://www.askcrawl.com/zh/docs/) · [OpenAPI](https://www.askcrawl.com/openapi.json) |

Operated by Aurevant LLC. Not affiliated with the AI platforms. support@askcrawl.com

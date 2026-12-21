---
name: realtime-tools
description: >-
  Use the rikka-tools MCP tools for real-time data and deterministic lookups. Trigger when the
  user asks for cryptocurrency prices, fiat exchange rates, weather/air quality/sunrise, public
  holidays, timezone/date calculations, reading a URL, domain/DNS/IP/SSL/website checks, GitHub
  repository or release info, package versions, QR codes, hashing, encoding or unit conversion.
compatibility: Requires the rikka-tools MCP server to be connected in RikkaHub.
---

# Realtime Tools

Prefer the `rikka-tools` MCP tools over web search for live or structured data. Use `search_web` only as a fallback.

## Routing rules

- 加密货币价格、24h 涨跌、市值、成交量 → `get_crypto_price`（输入 `btc,eth` 或 CoinGecko id；法币用 `usd,cny`）。不要凭记忆回答，回答时带上 `fetched_at_utc` 和来源。
- 法币汇率与换算 → `convert_currency`；注明 `rate_date`。不要用它查加密货币。
- 天气、空气质量、日出日落、UV → `get_weather`（或单独用 `get_air_quality`）。地点可写中文城市名，也接受 `纬度,经度`。
- 节假日 → `get_public_holidays`，国家/地区代码用 ISO 两位码（CN、HK、US、JP 等）。
- 时区换算、日期加减与天数差 → `convert_timezone`、`calculate_date`；不要手算日期。
- 用户给出具体网址或需要核实原文 → `read_url`；搜索结果摘要不够时用它抓正文。
- 域名、DNS、RDAP、SSL 证书、IP 归属、网站可达性 → `lookup_domain`、`lookup_ip`、`check_website`。
- GitHub 仓库或发布 → `get_github_repo`、`get_github_releases`；包版本 → `get_package_version`（`pypi` 或 `npm`）。
- 二维码 → `generate_qr`，把返回的 `data_uri` 用 Markdown 图片展示：`![QR](data_uri)`。
- 哈希、编码解码、单位换算 → `hash_text`、`encode_text`、`convert_units`，直接调用，不要猜结果。
- 查看服务器已生成的定时报告 → `list_reports` 列出报告，再用 `get_report(path)` 读取；用户问“最近报告/本周简报”时先查这里。
- 查看/搜索/写入 Notion 文档库 → 先 `list_docs` 或 `search_docs(query)`，再用 `get_doc(doc)` 读取；用户说“记到 Notion/文档库”时用 `save_doc(title, content)` 保存。
- 定时提醒 / 定时查价格 → `schedule_reminder`、`schedule_price_check`；查看和取消用 `list_scheduled_tasks`、`cancel_scheduled_task`。`run_at` 用指定时区（默认 Asia/Shanghai）的明确时间，如 `2026-12-26 10:00`；用户说“周末/下周一”时先换算成明确日期时间再调用，时间不明确先问。结果通过 ntfy 推送，失败时 WxPusher 兜底（只有 accepted 才算受理）。
- 需要到点让 AI 联网研究并写报告 → `schedule_ai_task(prompt, run_at, title, repeat, push)`；prompt 写清输出格式、来源和口径，报告存入 /reports/ai，`push=true` 时同时推 WxPusher。

## Rules

- 工具返回 `{"error": ...}` 时简洁说明原因，再考虑改用 `search_web`；不要把失败结果当成事实。
- 时间统一注明 UTC 或用户本地时间；必要时用 `convert_timezone` 转换后再回答。
- 数据类回答必须给出时间戳/来源，不要在工具失败或数据过期时声称“实时”。
- 多个互不依赖的查询可以并行调用多个工具。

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
- 法币汇率与换算 → `convert_currency`；注明 `rate_date`。不要用它查加密货币或股票。
- 股票、ETF、指数、黄金原油行情 → `get_stock_quote`、`get_index_quote`；不知道代码先 `search_stock`；历史走势用 `get_stock_history`。Yahoo 数据可能延迟，回答要注明来源和时间。
- 天气、空气质量、日出日落、UV → `get_weather`（或单独用 `get_air_quality`）。地点可写中文城市名，也接受 `纬度,经度`。
- 节假日 → `get_public_holidays`，国家/地区代码用 ISO 两位码（CN、HK、US、JP 等）。
- 时区换算、日期加减与天数差 → `convert_timezone`、`calculate_date`；不要手算日期。
- 用户给出具体网址或需要核实原文 → `read_url`；搜索结果摘要不够时用它抓正文。
- 域名、DNS、RDAP、SSL 证书、IP 归属、网站可达性 → `lookup_domain`、`lookup_ip`、`check_website`。
- GitHub 仓库或发布 → `get_github_repo`、`get_github_releases`；包版本 → `get_package_version`（`pypi` 或 `npm`）。
- 二维码 → `generate_qr`，把返回的 `data_uri` 用 Markdown 图片展示：`![QR](data_uri)`。
- 哈希、编码解码、单位换算 → `hash_text`、`encode_text`、`convert_units`，直接调用，不要猜结果。
- 查看/搜索/写入 Notion 文档库 → 先 `list_docs` 或 `search_docs(query)`，再用 `get_doc(doc)` 读取；用户说“记到 Notion/文档库”时用 `save_doc(title, content)` 保存。

- 重复性主题（六合彩开奖、固定数据页等）先查来源登记：`find_sources(topic)`；命中且未过期就直接 `read_url`，成功用 `report_source_result(id, true)`，失败用 `false` 并回退搜索。
- 搜索后找到可用来源：`read_url` 成功即 `remember_source(topic, url, note)` 存为 auto；用户确认“这个对了”再 `promote_source(id)`。连续两次成功也会自动转 verified；连续两次失败会自动过期。
- 个人记忆：用户说“记住/以后用这个”用 `remember_memory(topic, content, tags, source_url)`，内容压成摘要；确认过的传 `verified=true`。先 `search_memory(query)` 再问用户，短词会自动走 LIKE。
- 同义说法用 `add_memory_alias(term, alias)`；结果不对可用 `forget_memory(id)` 删除，`memory_stats` 看用量。

## Cache

- `read_url` 会自动对可信域名做分级缓存（政府/高校/官方文档 30 天，主流媒体 1 天，用户确认来源 3 天）；命中会直接返回。
- 需要排查时用 `cache_stats`、`list_cache`、`purge_cache`；时效要求高时给请求加 `Cache-Control: no-cache`。

## Rules

- 工具返回 `{"error": ...}` 时简洁说明原因，再考虑改用 `search_web`；不要把失败结果当成事实。
- 时间统一注明 UTC 或用户本地时间；必要时用 `convert_timezone` 转换后再回答。
- 数据类回答必须给出时间戳/来源，不要在工具失败或数据过期时声称“实时”。
- 多个互不依赖的查询可以并行调用多个工具。

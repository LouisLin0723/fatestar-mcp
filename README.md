# FateStar MCP — Zi Wei Dou Shu (紫微斗数) for AI agents

[![FateStar MCP connector](https://glama.ai/mcp/connectors/top.fatestar/zwds/badges/score.svg)](https://glama.ai/mcp/connectors/top.fatestar/zwds)

Remote MCP server for Zi Wei Dou Shu (Purple Star Astrology): cast birth charts, read decade/annual transits,
and ask the AI reader "Zheng Daqian" (郑大钱) questions about a chart.

- Endpoint (OAuth): https://www.fatestar.top/mcp
- Endpoint (API key header): https://www.fatestar.top/api/mcp
- School: San He (三合派) by default. The optional `school` parameter of `ziwei_chart` / `ziwei_transits` selects one of 7 school presets: `sanhe` (San He, default), `quanshu` (Quan Shu, Complete Book), `zhongzhou_wang` (Zhong Zhou, Wang Ting Zhi), `qintian` (Lu Bin Zhao / Qin Tian Men), `beipai` (Bei Pai, Northern School), `feixing` (Fei Xing, Flying Star), `wenmo` (same as 文墨天机's default); `starRules` overrides single items on top of a preset. Every chart states the school it used (`school`, plus a `ruleCode`). `ziwei_reading` and `fatestar_save_chart` do not take a school yet. Changed 2026-12-04; before that every chart was San He.
- Default (San He) Geng-stem Si Hua: Lu Tai Yang, Quan Wu Qu, Ke Tian Tong, Ji Tai Yin. This is a modern common reading not found in the classical texts; other schools and editions differ.
- Transit Si Hua: annual uses the year stem; monthly / daily / hourly use the real calendar month / day / hour stem (same as iztro and 文墨天机; changed 2026-11-23, earlier results for these three levels differed); decade and minor periods use the palace stem.
- Late Zi hour: a birth from 23:00 to 23:59 counts as the next day's Zi hour (the lunar day and day pillar move to the next day), same as 文墨天机 and most Ziwei software; changed 2026-12-02, earlier results for these births differed. With longitude, the true-solar-time hour decides.
- Pricing: charts and transits are free; AI readings cost US$0.10 (long questions US$0.20). New accounts get a one-time US$3 trial.
- Limits: charting without sign-in is free up to 100 per IP per day. REST responses carry `RateLimit` / `RateLimit-Policy` headers, and a 429 adds `Retry-After`. Every tool declares an `outputSchema` and returns matching `structuredContent`. The API version is in the path (`/api/v1`); breaking changes go to a new version, and an endpoint being removed sends `Deprecation` / `Sunset` headers at least 90 days ahead ([OpenAPI](https://www.fatestar.top/api/v1/openapi.json)).

## Tools

| Tool | What it does | Cost |
|---|---|---|
| ziwei_chart | Natal chart: 12 palaces, 14 main stars, brightness, Si Hua, patterns (optional `school` preset) | Free |
| ziwei_transits | Decade / minor / annual / monthly / daily / hourly periods (optional `school` preset) | Free |
| ziwei_reading | AI reading of a chart for a question | Paid |
| fatestar_credits | Remaining coins | Free (sign-in) |
| fatestar_list_charts / fatestar_get_chart / fatestar_save_chart | Charts saved in your account (the list pages: pass the returned `nextCursor` as `cursor`) | Free (sign-in) |

## Install

Claude Code:
    claude mcp add --transport http --scope user fatestar https://www.fatestar.top/mcp

Codex:
    codex mcp add fatestar --url https://www.fatestar.top/mcp && codex mcp login fatestar

Cursor (~/.cursor/mcp.json):
    { "mcpServers": { "fatestar": { "url": "https://www.fatestar.top/mcp" } } }

Claude Desktop / claude.ai: Settings → Connectors → Add custom connector → https://www.fatestar.top/mcp

Full guide for agents: https://www.fatestar.top/agent.md

## Learn Zi Wei Dou Shu
- The 14 Main Stars: https://www.fatestar.top/ziwei-doushu/learn/14-main-stars
- The 12 Palaces: https://www.fatestar.top/ziwei-doushu/learn/12-palaces
- The Four Transformations: https://www.fatestar.top/ziwei-doushu/learn/four-transformations
- San He vs Fei Xing: https://www.fatestar.top/ziwei-doushu/learn/san-he-vs-fei-xing
- Free chart calculator (no signup): https://www.fatestar.top/en/try
- Base rates from 262,980 birth moments (with CSV): https://www.fatestar.top/ziwei-doushu/learn/statistics
- 2027 annual chart facts (Ding Wei year): https://www.fatestar.top/ziwei-doushu/learn/annual/2027
- 繁體中文：https://www.fatestar.top/zh-TW/wiki ｜ 简体中文：https://www.fatestar.top/wiki

Listed in the official MCP Registry as `top.fatestar/zwds` (see [server.json](server.json)).

Readings are cultural and reflective, not medical, legal, mental-health or financial advice.

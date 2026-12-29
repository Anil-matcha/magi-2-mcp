# Magi 2 MCP Server

## Overview

- **Name:** Magi 2 MCP Server
- **Tagline:** Generate Magi 2 videos from any MCP-compatible assistant
- **Homepage:** https://muapi.ai
- **Repository:** https://github.com/Anil-matcha/magi-2-mcp
- **License:** MIT
- **Category:** Video Generation, AI, MCP

## Description

This focused server exposes Magi 2 text-to-video, image-to-video, and reference-to-video generation through MuAPI, plus Magi 2 Spicy variants, with 540p, 720p or 1080p output, generated audio and 4–30 second clips. It includes a standards-based local stdio transport plus an HTTP bridge with discovery, async prediction polling, and SSE status streaming.

## Setup

```bash
export MUAPI_API_KEY=your_muapi_key_here
python -m pip install -r requirements.txt
python mcp_stdio.py
```

## Transport

- **stdio:** `python mcp_stdio.py`
- **HTTP bridge:** `python mcp_server.py`, default port `8000`

## Authentication

The stdio process reads `MUAPI_API_KEY` (or legacy `MUAPIAPP_API_KEY`) from its environment. The HTTP bridge accepts the same environment variable or an `Authorization: Bearer ...` / `x-api-key` header.

## Tool count

Eight tools: three Magi 2 and three Magi 2 Spicy generation tools, `muapi_predict_result`, and `muapi_account_balance`.

# Magi 2 MCP Server

[![Powered by MuAPI](https://img.shields.io/badge/Powered%20by-MuAPI-6366f1?style=flat-square)](https://muapi.ai)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![MCP compatible](https://img.shields.io/badge/MCP-compatible-green?style=flat-square)](https://modelcontextprotocol.io)

> Magi 2 is live on [MuAPI](https://muapi.ai/magi-2): 540p, 720p or 1080p video with generated audio, 4-30 second clips, at $0.03 / $0.06 / $0.08 per second at 540p / 720p / 1080p. [Magi 2 Spicy](https://muapi.ai/magi-spicy): $0.0375 / $0.075 / $0.10.

A focused [Model Context Protocol](https://modelcontextprotocol.io) server for the **Magi 2 API** through [MuAPI](https://muapi.ai/magi-2), for Claude, Cursor, Windsurf and any MCP client. Get a key at [muapi.ai/access-keys](https://muapi.ai/access-keys).

## Included tools

| Tool | MuAPI endpoint | Purpose |
| --- | --- | --- |
| `magi_2_text_to_video` | `magi-2-text-to-video` | Video from a text prompt |
| `magi_2_image_to_video` | `magi-2-image-to-video` | Animate one image |
| `magi_2_reference_to_video` | `magi-2-reference-to-video` | Guide with image, video and audio references |
| `magi_2_spicy_text_to_video` | `magi-2-spicy-text-to-video` | Spicy video from a prompt |
| `magi_2_spicy_image_to_video` | `magi-2-spicy-image-to-video` | Spicy image animation |
| `magi_2_spicy_reference_to_video` | `magi-2-spicy-reference-to-video` | Spicy reference-guided video |
| `muapi_predict_result` | | Poll a prediction by `request_id` |
| `muapi_account_balance` | | Read MuAPI credit balance |

Endpoint IDs can be overridden with `MAGI2_T2V_ENDPOINT`, `MAGI2_I2V_ENDPOINT` and `MAGI2_REF_ENDPOINT` (spicy: `MAGI2_SPICY_T2V_ENDPOINT`, `MAGI2_SPICY_I2V_ENDPOINT`, `MAGI2_SPICY_REF_ENDPOINT`). Every generation tool takes `resolution` (default 1080p).

Spicy tools use relaxed moderation. Sexual content involving minors is never allowed, and neither is sexual content depicting a real person without their consent. The [Muapi terms](https://muapi.ai/terms) apply to every request.

## Quick start

```bash
git clone https://github.com/Anil-matcha/magi-2-mcp.git
cd magi-2-mcp
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
export MUAPI_API_KEY=your_muapi_key_here
python mcp_stdio.py
```

## Claude Code

```bash
claude mcp add magi-2 -- python /absolute/path/to/magi-2-mcp/mcp_stdio.py
```

## Cursor, Windsurf, Claude Desktop

```json
{
  "mcpServers": {
    "magi-2": {
      "command": "python",
      "args": ["/absolute/path/to/magi-2-mcp/mcp_stdio.py"],
      "env": { "MUAPI_API_KEY": "${MUAPI_API_KEY}" }
    }
  }
}
```

## HTTP bridge and Docker

```bash
python mcp_server.py   # http://localhost:8000/docs
docker build -t magi-2-mcp . && docker run --rm -p 8000:8000 -e MUAPI_API_KEY="$MUAPI_API_KEY" magi-2-mcp
```

## Development

```bash
python -m unittest discover -s tests -v
```

## Related projects

- [Magi 2 on MuAPI](https://muapi.ai/magi-2) — API page
- [Magi-Spicy-API](https://github.com/Anil-matcha/Magi-Spicy-API) — Magi 2 Spicy examples ([page](https://muapi.ai/magi-spicy)).
- [Magi-2-API](https://github.com/Anil-matcha/Magi-2-API) — API guide with cURL, Python and JavaScript
- [magi-2-mcp](https://github.com/Anil-matcha/magi-2-mcp) — MCP server
- [magi-2-comfyui](https://github.com/Anil-matcha/magi-2-comfyui) — ComfyUI nodes
- [n8n-nodes-magi2](https://github.com/Anil-matcha/n8n-nodes-magi2) — n8n node
- [Magi 2.5 on MuAPI](https://muapi.ai/magi-2.5) — newer model, with [Magi-2.5-API](https://github.com/Anil-matcha/Magi-2.5-API)
- [MuAPI video generation guide](https://muapi.ai/docs/video-generation) — shared async workflow
- [MuAPI API keys](https://muapi.ai/access-keys) — create a key
- [awesome-ai-video-models](https://github.com/Anil-matcha/awesome-ai-video-models) — video model hub

<sub>Keywords: Magi 2 MCP, Magi 2 MCP server, Magi 2 API, Magi 2 Claude, Magi 2 Cursor.</sub>

> ⚠️ Output must comply with MuAPI's and the underlying provider's terms and applicable law.

## License

MIT. See [LICENSE](LICENSE).

# Linkup for Cline

## Important: this is not an OpenAI-compatible LLM provider

Linkup is a web-search and page-fetch API. Its official API and MCP server expose search/fetch tools, not an OpenAI Chat Completions model catalog. Therefore this repository intentionally does **not** publish a fake `models.json` for Cline's **Model Source URL** field. A fabricated model entry might appear in the UI but would fail when Cline tries to call `/chat/completions`.

## Official remote MCP server

Endpoint:

```text
https://mcp.linkup.so/mcp
```

Authentication:
- Prefer an HTTP header: `Authorization: Bearer YOUR_LINKUP_API_KEY`
- If the MCP client cannot set custom headers, Linkup also documents the query parameter form: `https://mcp.linkup.so/mcp?apiKey=YOUR_LINKUP_API_KEY`

Do not commit your API key to this repository.

## Official API base

```text
https://api.linkup.so/v1
```

This is the Linkup Search API base, not an OpenAI-compatible Chat Completions base URL.

## Official references

- MCP server: https://github.com/LinkupPlatform/linkup-mcp-server
- JavaScript SDK: https://github.com/LinkupPlatform/linkup-js-sdk
- Linkup documentation: https://docs.linkup.so/

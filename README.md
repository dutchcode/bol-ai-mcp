# Bol.ai MCP Server

Extract structured data from **Bill of Lading documents** directly from Claude, Cursor, or any
[Model Context Protocol](https://modelcontextprotocol.io) client. Send a BOL as a URL or base64 —
get back 20+ fields: B/L number, booking number, SCAC, carrier, vessel/voyage, shipper, consignee,
notify party, ports, per-container details (container number, seal, type, packages, gross weight,
CBM), freight terms, incoterms and date of issue.

Built for freight forwarders, customs brokers and logistics teams. Fields that can't be read from
the document are `null` — never guessed. Documents and extracted data are stored exclusively in
the EU.

## Quick start

1. Create a [Bol.ai](https://bol.ai) account — **new accounts include 10 free documents** — and an API key (*API keys* section in the app).
2. Add the server to your MCP client:

### Claude Code

```bash
claude mcp add --transport http bol-ai https://bol.ai/api/mcp \
  --header "Authorization: Bearer bolai_YOUR_KEY"
```

### Claude Desktop / other clients

```json
{
  "mcpServers": {
    "bol-ai": {
      "type": "http",
      "url": "https://bol.ai/api/mcp",
      "headers": { "Authorization": "Bearer bolai_YOUR_KEY" }
    }
  }
}
```

## Tools

| Tool | Description |
|---|---|
| `extract_bol` | Extract a BOL from a `url` or `base64` content (PDF/PNG/JPG, max 10 MB). Bills one document per successful extraction. |
| `list_documents` | List your 100 most recent documents with status. |
| `get_document` | Fetch one extraction result by id (returns user-corrected fields when available). |

## Example

> *"Extract the bill of lading at https://example.com/draft-bl.pdf and check that the container
> numbers match my packing list."*

Claude calls `extract_bol`, receives structured JSON, and reasons over the fields — no retyping,
no copy-paste.

## Pricing & limits

Per-document pricing — see [bol.ai/#pricing](https://bol.ai/#pricing). Failed extractions are
never billed. Max file size 10 MB.

## Links

- Website: https://bol.ai
- REST API docs: https://bol.ai/docs/
- Discovery metadata: https://bol.ai/.well-known/mcp.json
- Support: via the app at https://bol.ai/app/

---

Made in the Netherlands by [Dutchcode](https://bol.ai). The server is a remote MCP endpoint —
this repository hosts documentation and the registry manifest only.

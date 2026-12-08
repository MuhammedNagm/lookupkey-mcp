# LookupKey MCP Server

<img src="https://lookupkey.com/icon.png" width="64" alt="LookupKey" />

Live data your AI agent can't guess: **signup fraud verdicts, email validation, IP intelligence and domain lookups** — one API key, one credit balance.

- Website: https://lookupkey.com
- Docs: https://lookupkey.com/docs#mcp
- Official MCP Registry: `io.github.MuhammedNagm/lookupkey`

## Endpoint

| | |
|---|---|
| Transport | Streamable HTTP |
| URL | `https://lookupkey.com/api/mcp` |
| Auth | `Authorization: Bearer <API key>` |

Get a free API key with 100 credits at https://lookupkey.com — no card required.

## Tools

| Tool | What it does | Credits |
|---|---|---|
| `check_signup` | Allow / review / block verdict for a new signup, with a 0–100 risk score and reasons (disposable email, Gmail alias, new domain, datacenter IP, IP blocklist, signup bursts) | 3 |
| `validate_email` | Syntax, mail server (MX), disposable, role and free-provider checks, typo suggestions | 1 |
| `lookup_ip` | Country, city, ASN, hostname, datacenter / VPN / proxy / Tor flags, risk score | 1 |
| `lookup_domain` | Registration date, age and registrar (RDAP), DNS, SPF/DMARC, SSL expiry, new / parked flags | 2 |
| `get_account` | Plan and remaining credits | 0 |

Failed lookups are free. Repeat lookups within 7 days are free (except `check_signup`, which is always live).

## Setup

### Claude Code
```bash
claude mcp add --transport http lookupkey https://lookupkey.com/api/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

### Cursor / Windsurf / VS Code (`mcp.json`)
```json
{
  "mcpServers": {
    "lookupkey": {
      "url": "https://lookupkey.com/api/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

### Claude Desktop (via mcp-remote)
```json
{
  "mcpServers": {
    "lookupkey": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://lookupkey.com/api/mcp",
               "--header", "Authorization: Bearer YOUR_API_KEY"]
    }
  }
}
```

## Example

> **You:** Is jane@gmial.com a real signup?
>
> **Agent** → `validate_email` → *Risky — likely a typo of jane@gmail.com, and gmial.com is a disposable domain.*

## REST API

The same tools are available as REST endpoints with the same key: see https://lookupkey.com/docs.

## Support

support@lookupkey.com

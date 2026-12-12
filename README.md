# LookupKey MCP Server

<img src="https://lookupkey.com/icon.png" width="64" alt="LookupKey" />

Live data your AI agent can't guess: **signup fraud verdicts, business verification, email, IP, phone and domain checks, sanctions and exclusion screening, and US/EU registry lookups** — 17 tools, one API key, one credit balance.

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

### Fraud and verification

| Tool | What it does | Credits |
|---|---|---|
| `check_signup` | Allow / review / block verdict for a new signup, with a 0–100 risk score and reasons (disposable email, Gmail alias, new domain, datacenter IP, IP blocklist, repeat signups in the last hour) | 3 |
| `verify_business` | Is this company real? Domain age, website, SSL, mail setup, EU VAT, LEI and OFAC screening in one call. Returns verified / review / high_risk with reasons | 10 |

### Data checks

| Tool | What it does | Credits |
|---|---|---|
| `validate_email` | Syntax, mail server (MX), disposable, role and free-provider checks, typo suggestions. DNS-based: the mailbox is never contacted | 1 |
| `lookup_ip` | Country, city, ASN, hostname, datacenter / hosting detection and a risk score. VPN, proxy and Tor flags are returned only when the IP data source provides them (`null` means not checked) | 1 |
| `lookup_domain` | Registration date, age and registrar (RDAP), DNS, SPF/DMARC, SSL expiry, new / parked flags | 2 |
| `validate_phone` | Validity, E.164 / national formats, country and line type from the numbering plan (not live carrier data) | 1 |

### Compliance

| Tool | What it does | Credits |
|---|---|---|
| `screen_sanctions` | Fuzzy-match a person, company, vessel or aircraft against the OFAC SDN and Consolidated lists. Returns potential matches for human review | 3 |
| `check_oig_exclusion` | HHS-OIG exclusion list (LEIE) | 3 |
| `check_sam_exclusion` | SAM.gov federal exclusions and debarments | 3 |
| `check_eu_vat` | EU VAT number check via VIES | 2 |
| `lookup_lei` | Legal Entity Identifier records from GLEIF | 2 |
| `verify_nonprofit` | US tax-exempt status from the IRS Exempt Organizations file, by EIN or name | 2 |

### Registries

| Tool | What it does | Credits |
|---|---|---|
| `lookup_sec_company` | SEC EDGAR filer profile, recent filings and 8-K events | 2 |
| `lookup_npi` | US healthcare provider records (CMS NPPES) | 2 |
| `lookup_dot_carrier` | USDOT / MC number lookup (FMCSA) | 2 |
| `decode_vin` | Make, model, year and specs (NHTSA) | 2 |

### Account

| Tool | What it does | Credits |
|---|---|---|
| `get_account` | Plan and remaining credits | 0 |

Failed lookups and "not found" results are free. Repeat email, IP, domain, phone and VIN lookups within 7 days are free, and registry lookups (VAT, LEI, nonprofit, SEC, NPI, DOT) are cached for 24 hours. `check_signup`, `verify_business`, sanctions and exclusion checks always run live. Potential sanctions or exclusion matches need human review and are not legal advice.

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

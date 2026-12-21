# Halteverbot beantragen – MCP server

Prices, lead times and a prefilled order link for temporary no-parking zones (German: *Halteverbotszone*) in Germany, Austria, Switzerland and Belgium – for example for a move, a furniture delivery or construction work.

This is a **remote MCP server** operated by [halteverbot-beantragen.de](https://www.halteverbot-beantragen.de/). There is nothing to install or run locally.

> **No code in this repository.** The server runs as a hosted service. This repository only documents it for MCP registries and clients.

| | |
|---|---|
| Server URL | `https://www.halteverbot-beantragen.de/mcp` |
| Transport | Streamable HTTP |
| Authentication | none (public, read-only data) |
| Registry name | `de.halteverbot-beantragen/halteverbot` |
| Documentation | https://www.halteverbot-beantragen.de/halteverbot-per-ki.html |

## What it can do

All five tools are **read-only**. The server never places or pays an order. The tools have no fields for personal data such as name, email, phone, billing address or payment data; only the street of the zone can optionally be passed for the order link.

| Tool | What it does |
|---|---|
| `get_service_info` | Static facts about the service: supported countries, the German sign posting lead time (and that it does not apply in Austria, Switzerland and Belgium), payment methods, and that there is no express service. |
| `search_locations` | Finds cities by name or postal code fragment, tolerant of typos. |
| `get_location` | For one location: starting price, minimum lead time, earliest possible date and the responsible permit authority. |
| `get_quote` | Calculates a non-binding quote for a date range at one location. No order is created. |
| `prepare_checkout` | Creates a time-limited link to the order form on halteverbot-beantragen.de, prefilled with place, dates and options. It only creates a link; the user enters their details, accepts the terms and pays on the website. |

Typical flow: find the place → get a quote → the user confirms place, dates and price → `prepare_checkout` → the user opens the link and orders on the website.

Good to know:

- Prices are city-specific. Use only the prices and dates the tools return.
- Whether a zone is approved as requested is decided by the responsible authority.
- In Germany the signs must stand at least three full days before the zone starts (signage rule). The booking lead time is city-specific; the tools return it for every location. Austria, Switzerland and Belgium follow their own local rules.

## Setup

### Claude (claude.ai, Claude Desktop)

Settings → Connectors → *Add custom connector*

- Name: `Halteverbot beantragen`
- URL: `https://www.halteverbot-beantragen.de/mcp`

No sign-in is needed.

### Claude Code

```bash
claude mcp add --transport http halteverbot https://www.halteverbot-beantragen.de/mcp
```

### VS Code / GitHub Copilot

Add to `.vscode/mcp.json` in your workspace (or to your user MCP configuration):

```json
{
  "servers": {
    "halteverbot": {
      "type": "http",
      "url": "https://www.halteverbot-beantragen.de/mcp"
    }
  }
}
```

Then start the server from the MCP view and use it in Copilot Chat (agent mode).

### Other MCP clients

Add a remote server with transport **Streamable HTTP** and the URL `https://www.halteverbot-beantragen.de/mcp`. No headers or tokens are required.

## Example prompts

- *I'm moving in Cologne in March. How much is a no-parking zone for two days, and what is the earliest possible date?*
- *Do you offer the service in Graz?*
- *Please prepare the order for a one-sided no-parking zone at Musterstraße 5, 50667 Köln, for 3 days from the earliest possible date.*

## Privacy

The tools have no fields for name, contact or payment data. Usage statistics are kept without IP addresses. Details: [privacy policy, section 18](https://www.halteverbot-beantragen.de/datenschutzerklaerung.html#ds-18).

## Support

Email: info@halteverbot-beantragen.de · Website: https://www.halteverbot-beantragen.de/

---

## Kurz auf Deutsch

Öffentlicher MCP-Server von halteverbot-beantragen.de für Halteverbotszonen in Deutschland, Österreich, der Schweiz und Belgien: Ort suchen, stadtspezifischen Festpreis, Mindestvorlauf, frühesten Termin und zuständige Behörde abrufen, unverbindlich berechnen und einen vorausgefüllten Link ins Bestellformular erstellen. Alle Werkzeuge lesen nur; bestellt und bezahlt wird selbst auf der Webseite. Ob eine Zone wie beantragt genehmigt wird, entscheidet die zuständige Behörde.

Adresse: `https://www.halteverbot-beantragen.de/mcp` (Streamable HTTP, ohne Anmeldung) · Anleitung: https://www.halteverbot-beantragen.de/halteverbot-per-ki.html

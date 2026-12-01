# Linyal MCP server

Linyal is a brand workspace where designers build measured brand guidelines from their Illustrator artwork and hand the brand over to the company, which keeps it, shares it and connects it to AI tools.

This server gives an AI tool a company's approved brand: the right logo, the colours, the type, design tokens and the usage rules, read from the published guideline in Linyal. The tool reads only. It cannot change the brand.

- Server address: `https://app.linyal.com/api/mcp` (Streamable HTTP)
- Sign-in: OAuth. You sign in to Linyal in your browser and pick your organization.
- Registry name: `com.linyal/brand`
- Website: [linyal.com](https://linyal.com) · [Connect your brand to AI tools](https://linyal.com/ai-tools)

This repository holds the description of the server. The server itself runs at the address above.

## What it does

Five read-only tools. Each answers from the brand's published guideline and names the version it answers for.

| Tool | What it returns |
|---|---|
| `get_brand` | The brand's name, tagline, address and story, as published. Start here. |
| `get_logo` | The right logo for where it is going: the mark or the wordmark, as SVG and as a short-lived link, with its clear space and minimum size. |
| `get_tokens` | The colours, type and logo measures as DTCG design tokens, as CSS variables, and as recorded with CMYK and Pantone. |
| `get_rules` | How the brand is used: clear space, minimum sizes, its do and don't rows, and its voice where the guideline has one. |
| `get_brand_pack` | A short-lived link to the brand pack: a ZIP of tokens, CSS, the logo SVGs, the rules and a README. |

Every tool takes an optional `brand` (a name or id). Leave it out when your organization has one brand.

## What you need

A Linyal workspace account with access to a published brand. Sign up at [linyal.com](https://linyal.com).

## Configure

### VS Code with GitHub Copilot

Add Linyal to `.vscode/mcp.json` in your project, or to your user configuration:

```json
{
  "servers": {
    "linyal": {
      "type": "http",
      "url": "https://app.linyal.com/api/mcp"
    }
  }
}
```

Start the server. When VS Code asks you to sign in, sign in to Linyal in the browser and pick your organization. Then use Linyal's tools in Copilot Chat in agent mode.

### Claude Code

```sh
claude mcp add --transport http --scope user linyal https://app.linyal.com/api/mcp
claude mcp login linyal
```

### Cursor

In `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "linyal": { "url": "https://app.linyal.com/api/mcp" }
  }
}
```

Add it by its address alone, with no headers, and sign in to Linyal when Cursor asks.

### Claude and ChatGPT

Add `https://app.linyal.com/api/mcp` as a custom connector. The steps for each are on [linyal.com/ai-tools](https://linyal.com/ai-tools) and inside the Linyal workspace under Connect.

## Use

Ask in a chat, for example:

- "Use our logo in this slide. It goes on a dark background."
- "Write the CSS variables for our brand colours."
- "What is the clear space around our logo, and how small can it go?"
- "Draft a LinkedIn post in our brand's voice."

The tool picks the Linyal tool it needs and answers from the approved brand.

## Privacy and support

Linyal is made by KADLAB, a design agency in Sweden. What the server reads and keeps is in the [privacy policy](https://linyal.com/privacy). Write to hello@linyal.com.

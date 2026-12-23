# freemeansfree MCP Server

Build and publish a free, permanent link-in-bio minisite at `https://freemeansfree.link/<handle>` directly from your AI assistant — no sign-up, no login, no OAuth, no paid tier, and 0% platform cut.

- **Remote MCP Endpoint (Streamable HTTP, JSON-RPC 2.0):** `https://freemeansfree.link/mcp`
- **Authentication:** None
- **Docs:** https://freemeansfree.link/mcp-docs
- **Official MCP Registry:** `link.freemeansfree/freemeansfree`
- **Contact:** hello@freemeansfree.link
- **Creator:** prorookiegamer

## Presets (4)
- `Creator` — bio, links & featured video
- `Shop` — products, courses & in-page checkout sheet (0% platform cut)
- `Minimal` — clean, fast link list
- `Business card` — logo, contact/WhatsApp & 1 main CTA

## Tools (6)
- `check_handle` — Check whether a handle is available (read-only)
- `hold_handle` — Briefly reserve an available handle while building a page
- `import_existing_page` — Import public links and profile info from an existing link-in-bio page (read-only)
- `validate_minisite_layout` — Validate layout, links, and preset fields before publishing (read-only)
- `create_or_update_minisite` — Publish a new minisite or update an existing page using its private edit key
- `get_page` — Read a published page configuration using its handle and private edit key (read-only)

## Client Config (Streamable HTTP)
```json
{
  "mcpServers": {
    "freemeansfree": {
      "url": "https://freemeansfree.link/mcp"
    }
  }
}
```

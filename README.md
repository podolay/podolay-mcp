# PodoLay MCP server

Connect an AI assistant to [PodoLay](https://podolay.com), a browser-based page layout editor for print — books, magazines, flyers and covers — and work on your layouts in a chat.

- **Server URL:** `https://podolay.com/mcp`
- **Transport:** Streamable HTTP
- **Sign-in:** OAuth 2.1 with PKCE (dynamic client registration — no client ID or secret to enter)
- **Account:** a PodoLay account; the Free plan works

This repository holds the connection guide and the registry metadata (`server.json`). The server itself is hosted by PodoLay; there is nothing to install or run.

## What it can do

| You ask for                                                                      | Tools                                                                                                          |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| "Show me my layouts", "What's on page 3?"                                        | `get_account`, `list_layouts`, `get_layout`, `get_page`                                                        |
| "Show me page 3 as it will print"                                                | `render_page`                                                                                                  |
| "Check this layout for print problems"                                           | `check_layout`                                                                                                 |
| "Make a PDF"                                                                     | `export_pdf`                                                                                                   |
| "Create an A5 layout", "Add four pages", "Remove page 2"                         | `create_layout`, `add_pages`, `remove_pages`                                                                   |
| "Put a title on page 1", "Change this text", "Place this picture", "Add a table" | `place_text`, `edit_text`, `place_image`, `place_inline_image`, `place_shape`, `place_table`, `update_objects` |
| "Define heading and body styles"                                                 | `apply_styles`                                                                                                 |
| "Flow this manuscript into the layout"                                           | `import_manuscript`, `flow_text`                                                                               |
| "Make a paperback cover for a 240-page book"                                     | `create_cover`                                                                                                 |
| "Rename it", "Move it to the Drafts folder"                                      | `rename_layout`, `move_layout`                                                                                 |
| "Undo that"                                                                      | `undo_last_change`                                                                                             |

After each change the assistant receives an image of the changed page, so it can check its own work. Every call is saved as one step, and `undo_last_change` reverts it.

Positions are in points (1 pt = 1/72 inch, 1 mm = 2.8346 pt) from the page's top-left corner.

Colors can be RGB (`"#1d4ed8"`), CMYK (`{ "cmyk": [80, 68, 40, 58] }`, 0–100), gray (`{ "gray": 60 }`) or a swatch from the layout. `create_layout` takes `color_mode: "cmyk"` for a layout meant for print.

## Plans

| What                                             | Free                                             | Starter and above  |
| ------------------------------------------------ | ------------------------------------------------ | ------------------ |
| List and read layouts, page images, print checks | Yes                                              | Yes                |
| Rename and move layouts                          | Yes                                              | Yes                |
| Create and change layouts                        | Layouts that are open in the PodoLay editor      | Any time           |
| PDF                                              | Proof PDF of a layout that is open in the editor | Print PDF any time |

Working through an AI assistant does not use PodoLay AI credits. See [pricing](https://podolay.com/en/pricing).

When a layout is open in a PodoLay editor tab, changes run inside that tab and you see them at once.

## Connect

### Claude (web and desktop)

1. Open **Connectors** in Claude's settings.
2. Choose **Add custom connector**, enter `PodoLay` and `https://podolay.com/mcp`.
3. Sign in to PodoLay and approve the connection.

### Claude Code

```
claude mcp add --transport http podolay https://podolay.com/mcp
```

Then choose `podolay` in `/mcp` to sign in.

### ChatGPT

1. Open **Plugins** and choose **Add › Add custom MCP server** (in some versions: turn on developer mode in the Apps / Connectors settings and create a connector).
2. Name `PodoLay`, Server URL `https://podolay.com/mcp`, authentication **OAuth**.
3. Sign in to PodoLay and approve the connection.

Adding a custom MCP server may need a paid ChatGPT plan.

### Google Antigravity

Ask the agent: "Install the MCP server `https://podolay.com/mcp` under the name podolay", then click **Authenticate** for podolay in the MCP server list. Or add it to the raw config:

```json
{
  "mcpServers": {
    "podolay": {
      "serverUrl": "https://podolay.com/mcp"
    }
  }
}
```

### Any other MCP client

Point it at `https://podolay.com/mcp` with Streamable HTTP and OAuth. Authorization server metadata is at `https://podolay.com/.well-known/oauth-authorization-server`.

Menu names differ between versions of each app. The full guide, kept up to date, is in the [PodoLay manual](https://podolay.com/en/support/manual).

## Things to try

- "Show me my PodoLay layouts."
- "Show me page 3 of 'My Novel'."
- "Check 'My Novel' for print problems."
- "Create a new A5 layout and put a title on page 1."
- "Make an A4 flyer in CMYK with a dark blue band across the top."
- "Flow this manuscript into the layout: …"
- "Make a KDP paperback cover for a 6 × 9 in book with 240 pages on cream paper."
- "Undo what you just changed."

## Permissions and privacy

When you connect, PodoLay shows what the assistant may do and asks you to approve:

- **Read layouts** — list layouts and read their pages
- **Change layouts** — create and edit layouts
- **Export PDF**

The assistant cannot delete a whole layout and has no access to your password or payments. About your account it sees only the email, name and plan.

Each request sends layout content (text, objects, page details) to the AI service you are using, which handles it under its own policies. You can disconnect at any time in PodoLay under **Account › Connected AI**.

- [Privacy policy](https://podolay.com/en/legal/privacy)
- [Terms](https://podolay.com/en/legal/terms)

## Support

support@podolay.com · [podolay.com/en/support](https://podolay.com/en/support)

## Also for developers

- **Layout API (PodoVDP)** — render templates with your data to PDF over HTTP: [podolay.com/en/developers/api](https://podolay.com/en/developers/api), SDKs [`@podolay/layout-api`](https://www.npmjs.com/package/@podolay/layout-api) (npm) and [`podolay-layout`](https://pypi.org/project/podolay-layout/) (PyPI).
- **User guide — connecting ChatGPT, Claude and other assistants:** [podolay.com/en/support/manual/190-web-ai-assistant](https://podolay.com/en/support/manual/190-web-ai-assistant)

---

The text in this repository is licensed under CC BY 4.0. PodoLay is a service of Podo Co., Ltd.

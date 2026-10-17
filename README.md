# RunCabin MCP server

Give your AI assistant the power to put real websites online. RunCabin is a **remote
(hosted) MCP server** - nothing to install or run locally; this repository documents it.

| | |
|---|---|
| **Server URL** | `https://runcabin.com/mcp` (Streamable HTTP) |
| **Auth** | OAuth 2.1 - your client opens a browser sign-in on first connect (no API key to paste) |
| **Official MCP Registry** | `com.runcabin/cabin` |
| **Docs, tool reference, troubleshooting** | https://runcabin.com/connect |

## What it does

- **A live URL in one tool call** - deploys a site to a free `*.sites.runcabin.com`
  subdomain over HTTPS. No DNS wait, no certificate wait, no payment.
- **A real domain when you're ready** - checks availability and price for free, then
  hands the human a checkout link. Custom-domain hosting is $4.99 a month or $47.99 a year.
- **The AI never spends your money** - anything paid happens on RunCabin's own
  checkout page, reviewed and approved by the human. Tools only ever return links.

## Tools

25 tools. Every tool carries MCP annotations (read-only, destructive, open-world,
idempotent), so your client can ask before anything that changes a live site.

**Build and publish**

| Tool | What it does |
|---|---|
| `cabin_build_guide` | RunCabin's site-building guide: what the host serves, size limits, forms, page basics, current prices |
| `cabin_publish` | Create and publish a site in one call (or re-publish an existing one at its current URL); returns the live URL and checks on what the page is missing |
| `cabin_create_site` | Create an empty site (nothing public yet) |
| `cabin_deploy` | Deploy new content to an existing site |
| `cabin_deploy_status` | Check a deployment's status |
| `cabin_upload_asset` | Host an image, font or large data file on a site, fetched from a public HTTPS URL |

**Read and check**

| Tool | What it does |
|---|---|
| `cabin_list_sites` | List your sites |
| `cabin_get_site` | Read a site's current content and file list |
| `cabin_get_file` | Read one file from a site |
| `cabin_site_health` | Is the site serving, are its forms wired, plus its visitor counts |

**Previews and history**

| Tool | What it does |
|---|---|
| `cabin_deploy_preview` | Stage a preview at its own URL without touching the live site (anyone with the link can open it; kept out of search) |
| `cabin_promote` | Make a preview the live site |
| `cabin_list_deployments` | List a site's deployment history |
| `cabin_rollback` | Make an earlier deployment live again |
| `cabin_delete_site` | Take a site off the web |

**Forms**

| Tool | What it does |
|---|---|
| `cabin_create_form` | Add a working contact form; submissions are stored and can be emailed to the owner |
| `cabin_list_submissions` | Read the messages people sent through the site's forms |

**Domains and email**

| Tool | What it does |
|---|---|
| `cabin_get_pricing` | Current prices, the purchase terms, and where sites are hosted |
| `cabin_check_domain` | Domain availability and price (free, no charge) |
| `cabin_attach_domain` | Buy a domain or connect one you own (returns a checkout link the human opens and pays) |
| `cabin_domain_status` | Custom-domain setup status |
| `cabin_setup_email_forwarding` | An address at the owner's domain (e.g. hello@yourdomain.com) that forwards to their inbox |
| `cabin_add_txt_record` | Add a verification TXT record (Google Search Console, Stripe, Meta and similar) to a domain bought through RunCabin |

**Feedback**

| Tool | What it does |
|---|---|
| `cabin_send_user_feedback` | Send the person's own words to the RunCabin team |
| `cabin_send_agent_feedback` | Let the agent report a confusing reply or a missing option to the RunCabin team |

## Connect

**Claude (claude.ai / Desktop):** Customize → Connectors → Add custom connector →
`https://runcabin.com/mcp` → sign in. ([Step-by-step](https://runcabin.com/connect))

**Claude Code**
```bash
claude mcp add --transport http runcabin https://runcabin.com/mcp
```

**Cursor / VS Code / Windsurf** - add a remote MCP server with URL
`https://runcabin.com/mcp` (each tool opens the browser sign-in on first use).
Full per-tool instructions: https://runcabin.com/connect

### Using DeepSeek (or any other model)?

The DeepSeek app has no connector support, but RunCabin works with any model -
the MCP connection belongs to your client, not the model. Run a DeepSeek (or
GPT, Gemini, Llama, ...) model in an MCP-capable client and add the server there:

**OpenCode** - in `opencode.json`:
```json
{
  "mcp": {
    "runcabin": {
      "type": "remote",
      "url": "https://runcabin.com/mcp"
    }
  }
}
```
OpenCode detects the auth challenge and opens the browser sign-in on first use.

**Cherry Studio** - Settings → MCP Servers → Add Server → type `streamableHttp`,
URL `https://runcabin.com/mcp` (sign-in opens on first connect).

**Other clients** - if yours supports remote (Streamable HTTP) servers, the URL
above is all you need. If it only supports local/stdio servers, bridge it:
```bash
npx mcp-remote https://runcabin.com/mcp
```

## Notes

- The hosted service's source is not in this repository; this repo is the public
  documentation and listing home for the remote server.
- Privacy: https://runcabin.com/privacy.html · Terms: https://runcabin.com/terms.html
- Questions: ryan@runcabin.com

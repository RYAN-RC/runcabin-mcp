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

**Class** (the read / write / sensitive classes Muse, Meta's AI agent, asks connectors to document):
**Read** only looks. **Write** adds or changes something without changing what the site shows, sending
anything for you, or starting a purchase. **Sensitive** changes what the public sees, takes something down,
changes the domain's mail, sends something for you, or starts a purchase. Each tool's side effects, the
error shape (`{"error", "message"}` with `isError: true`) and the limits are in the tool reference at
https://runcabin.com/connect#tools.

**Build and publish**

| Tool | What it does | Class |
|---|---|---|
| `cabin_build_guide` | RunCabin's site-building guide: what the host serves, size limits, forms, page basics, current prices | Read |
| `cabin_publish` | Create and publish a site in one call (or re-publish an existing one at its current URL); returns the live URL and checks on what the page is missing | Sensitive |
| `cabin_create_site` | Create an empty site (nothing public yet) | Write |
| `cabin_deploy` | Deploy new content to an existing site | Sensitive |
| `cabin_deploy_status` | Check a deployment's status | Read |
| `cabin_upload_asset` | Host an image, font or large data file on a site, fetched from a public HTTPS URL | Sensitive |

**Read and check**

| Tool | What it does | Class |
|---|---|---|
| `cabin_list_sites` | List your sites | Read |
| `cabin_get_site` | Read a site's current content and file list | Read |
| `cabin_get_file` | Read one file from a site | Read |
| `cabin_site_health` | Is the site serving, are its forms wired, plus its visitor counts | Read |

**Previews and history**

| Tool | What it does | Class |
|---|---|---|
| `cabin_deploy_preview` | Stage a preview at its own URL without touching the live site (anyone with the link can open it; kept out of search) | Sensitive |
| `cabin_promote` | Make a preview the live site | Sensitive |
| `cabin_list_deployments` | List a site's deployment history | Read |
| `cabin_rollback` | Make an earlier deployment live again | Sensitive |
| `cabin_delete_site` | Take a site off the web | Sensitive |

**Forms**

| Tool | What it does | Class |
|---|---|---|
| `cabin_create_form` | Add a working contact form; submissions are stored and can be emailed to the owner | Write |
| `cabin_list_submissions` | Read the messages people sent through the site's forms | Read |

**Domains and email**

| Tool | What it does | Class |
|---|---|---|
| `cabin_get_pricing` | Current prices, the purchase terms, and where sites are hosted | Read |
| `cabin_check_domain` | Domain availability and price (free, no charge) | Read |
| `cabin_attach_domain` | Buy a domain or connect one you own (returns a checkout link the human opens and pays) | Sensitive |
| `cabin_domain_status` | Custom-domain setup status | Read |
| `cabin_setup_email_forwarding` | An address at the owner's domain (e.g. hello@yourdomain.com) that forwards to their inbox | Sensitive |
| `cabin_add_txt_record` | Add a verification TXT record (Google Search Console, Stripe, Meta and similar) to a domain bought through RunCabin | Write |

**Feedback**

| Tool | What it does | Class |
|---|---|---|
| `cabin_send_user_feedback` | Send the person's own words to the RunCabin team | Sensitive |
| `cabin_send_agent_feedback` | Let the agent report a confusing reply or a missing option to the RunCabin team | Write |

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

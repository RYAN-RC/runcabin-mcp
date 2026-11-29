# RunCabin plugin for Claude

RunCabin hosts websites for small businesses and connects them to the owner's own domain. This plugin adds RunCabin's
remote MCP server (`https://runcabin.com/mcp`) and two skills to Claude.

- **publish-website**: build a page from the facts you give, publish it to a live HTTPS address, then change it, add
  your own photos from your phone, add a contact form that emails you, connect your own domain, undo a change, or check
  that the site is up.
- **plan-website**: RunCabin's website planner, one card of questions at a time, ending in a plan you review on
  runcabin.com.

## Sign-in

The first time Claude calls a RunCabin tool, the connector opens RunCabin's sign-in (OAuth 2.1 with PKCE). Claude then
reaches only the sites on your own RunCabin account. Disconnect any time at https://runcabin.com/keys.

## Data

The tools send RunCabin what you ask Claude to do: site files, domain names to check, form settings and photo requests.
They return your own sites, versions, status, visit totals, and the contact-form messages your visitors sent. RunCabin
does not receive your conversation or Claude's memory and does not use your data to train AI models. Details:
https://runcabin.com/privacy. Terms: https://runcabin.com/terms.

## Help

Tool reference and setup for every app: https://runcabin.com/connect. Email: hello@runcabin.com.

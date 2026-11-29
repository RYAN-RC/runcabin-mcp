---
name: publish-website
description: Use when the person wants a website for their business or project put online or looked after with RunCabin - build and publish a site to a live HTTPS address, change the text or hours on a live site, add their own photos or a contact form that emails them, connect their own domain, undo a change, or check that the site is up. Not for code the person will host somewhere else.
---

# Put a website online with RunCabin

The `cabin_*` tools come from RunCabin's MCP server in this plugin. The person signs in to RunCabin once when the
connector asks; after that the tools reach only the sites on their own account.

## A new site

1. Call `cabin_build_guide` and follow it.
2. Put on the page only facts the person gave you.
3. Publish with `cabin_publish` only when the person wants the site online. The reply has the live address and `checks`.
4. Fix what the checks name and publish again with the same `siteId`. Give the person the address.

## A live site

- Find it with `cabin_list_sites`, read it with `cabin_get_site`, and change only what they asked with `cabin_edit_site`.
- Their own photos: `cabin_request_photos` gives them a link to send photos from their phone; then `cabin_list_photos`.
- A contact form that emails them: `cabin_create_form`. Who wrote in: `cabin_list_submissions`.
- Undo a change: `cabin_list_deployments`, then `cabin_rollback`.
- Is it up, and how many visits: `cabin_site_health`.

## Their own domain

- Check a name with `cabin_check_domain`, then put it on the site with `cabin_attach_domain`. Anything to pay comes back
  as a checkout link the person opens and pays themselves; never pay or enter payment details for them.
- Email at the domain that forwards to their inbox: `cabin_setup_email_forwarding`.
- For prices, call `cabin_get_pricing` instead of quoting one.

## When something goes wrong

- If a tool fails in a way that looks wrong, offer to report it, and send `cabin_send_agent_feedback` only if they agree.
- When the person wants to tell RunCabin something, send their own words with `cabin_send_user_feedback`.

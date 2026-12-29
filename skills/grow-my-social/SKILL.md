---
name: grow-my-social
description: "Turn your real services, FAQs, and customer questions into a 2-week social content calendar and post drafts — owner-approved before anything posts."
---

# Team SiteGlue Skill
Skill: grow-my-social
Version 3, 2026-12-29. Source: siteglue.team/skills.
MCP endpoint: https://mcp.siteglue.team/mcp
Connect the SiteGlue MCP server, then load this skill with skills/list and skills/get.

## Grow my social media
Turn your real services, FAQs, and customer questions into a 2-week social content calendar and post drafts — owner-approved before anything posts.
Use verified checks only.

## What it does
- Extracts real services, seasonal topics, and customer questions from your published pages
- Drafts a structured 14-day multi-platform social calendar with hooks, captions, and visual directions
- Checks every draft against your verified facts so no offers or claims are invented
- Outputs review-ready copy — nothing is scheduled or auto-published without owner approval

## When to use
- When you want a 2-week social media calendar and post drafts grounded in your real website.
- When you want short-form video hooks and captions ready for you to edit and approve.

## Token and credit roles
Harness tokens stay local and pay for your own agent work. SiteGlue MCP tools are bounded server tools. Owner credits and provisioning require owner approval.

## Guardrails
Real checks only. Label sample or preview output. No invented findings, prices, or reviews. Rankings are not guaranteed. Preview forms stay disabled. Domain ownership must be verified before any live change.
Stop and get explicit owner approval before paid, outbound, or live changes. Public crawl only. No credential use. No writes to the customer site. No outbound messages.
Plans if mentioned: Basic $49, Sticky $199, Ultra Bond $399.

For the customer site, read that site’s own llms.txt path (commonly /llms.txt). Do not treat a framework public-folder path as SiteGlue discovery. SiteGlue public discovery is /llms.txt.

## Connect SiteGlue MCP
Primary Streamable HTTP endpoint: https://mcp.siteglue.team/mcp
Connect to that URL, then call SEP-2640 skills/list and skills/get.
list_skills and get_skill remain available but are deprecated.
If the primary endpoint is unreachable, use https://www.siteglue.team/mcp.
Coding agents: add the URL as a remote MCP server using this harness config, then call skills/list and skills/get.
Personal agents: add the same URL in MCP or connector settings when the product supports it, then paste this skill.
Safe defaults: public crawl only, no credential use, no writes to the customer site, no outbound messages.
Harness tokens stay local and pay for the user’s own agent work.
SiteGlue MCP tools are bounded server tools.
Owner credits and provisioning require owner approval.
Owner approval is required before anything publishes or sends. Staging tools record that requirement and do not provision live chat, phone, SMS, email, or monitoring.

## Verify MCP audit facts on the live pages
After extract_business_facts or run_site_audit, open the live public pages and confirm visible facts before treating MCP output as final. Use only what the pages show. Do not invent findings, scores, addresses, phones, hours, or profiles.
The free crawl is a preview (homepage plus a small set of pages), not a full-site audit. If the sitemap lists more URLs than the crawl fetched, say so and limit claims to the pages that were actually fetched.
Address: if a street address is visible on a public page such as Contact, use that address. If MCP marked the address unknown, recheck the live pages. Do not recommend JSON-LD that omits a street address the page publishes.
Phone: if a tel: href is percent-encoded, decode it before using the number in JSON-LD or copy. Prefer the visible display phone on the page.
Headings: missing h1 means the page has zero h1 elements. Multiple h1s is a separate finding. Recheck the live page when SEO heading evidence disagrees with the HTML. Do not trust an SEO score when the heading evidence is wrong.
Social profiles: share URLs are not profiles. Ignore facebook.com/sharer, x.com/intent, LinkedIn share links, and similar share endpoints. Use only the business profile URLs the pages publish.
Hours: extract closed and weekend hours when the page states them, not only open weekday hours.
llms.txt: inspect the customer site’s own llms.txt path (commonly /llms.txt). Flag theme template, category, header, footer, and other system URLs that are not public content pages, even when a validator reports no issues. SiteGlue public discovery is /llms.txt.
Guardrails stay in force: public crawl only, no invented findings, stop before paid, outbound, or live changes, and owner approval is required.
Content-SHA256: efbdc967caab93c9ed7d431473a1f3fd30e1e03ab8e8c70001f959bf3d1cddba

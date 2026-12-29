---
name: fix-my-website
description: "Your agent fixes what the audit found, in your repo, with your approval before anything publishes."
---

# Team SiteGlue Skill
Skill: fix-my-website
Version 3, 2026-12-29. Source: siteglue.team/skills.
MCP endpoint: https://mcp.siteglue.team/mcp
Connect the SiteGlue MCP server, then load this skill with skills/list and skills/get.

## Fix my contact and booking forms
Your agent fixes what the audit found, in your repo, with your approval before anything publishes.
Checks can cover AEO, ARO, SEO, and CRO when those audits are selected.

## What it does
- Reads audit findings and maps each issue to exact files and components in your repository
- Applies minimal, clean patches for metadata, schema, /llms.txt, Core Web Vitals, and CTA friction
- Runs build and type checks locally and summarizes every diff in plain language
- Stages changes in a branch or PR — never pushes to production without explicit owner approval

## When to use
- When you already have a website repository and want your coding agent to implement audit fixes safely.
- When you want plain-language summaries and PR diffs you can review before deploying.

## Token and credit roles
Harness tokens stay local and pay for your own agent work. SiteGlue MCP tools are bounded server tools. Owner credits and provisioning require owner approval.

## Guardrails
Real checks only. Label sample or preview output. No invented findings, prices, or reviews. Rankings are not guaranteed. Preview forms stay disabled. Domain ownership must be verified before any live change.
Stop and get explicit owner approval before paid, outbound, or live changes. Public crawl only. No credential use. No writes to the customer site. No outbound messages.
Plans if mentioned: Basic $49, Sticky $199, Ultra Bond $399.

For the customer site, read that site’s own llms.txt path (commonly /llms.txt). Do not treat a framework public-folder path as SiteGlue discovery. SiteGlue public discovery is /llms.txt.

Default checks: ARO, AEO, SEO, CRO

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
Content-SHA256: d58e6b9003cb75b49fb7f6ead5c2a52495a488516837a2b46c8f6e6e26980f42

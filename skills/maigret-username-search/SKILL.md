---
name: maigret-username-search
description: "Use when the user wants to find every account that uses a username. Runs the Username Search & OSINT - Maigret Profile Finder, 5,000+ Sites Apify actor through its MCP server: confirm the inputs, make one run, then fetch and show every row."
---

# Username Search & OSINT - Maigret Profile Finder, 5,000+ Sites

Search any username on 5,000+ websites and social networks. Get profile links, real names, bios, follower counts and linked handles. No login needed.

Follow this plan. It is the README prompt, in the user's words:

> Find every account that uses a username with Maigret Username Search (anshumanatrey/maigret-username-search).
> 1. Ask me for the usernames, and confirm the list.
> 2. Run ONE search with all the usernames together, on all sites. No test runs, no repeats.
> 3. Fetch every account the run returns, not just the first page, and show them all: I pay for each one. Group by username, then by site type, with the profile link and what the profile shows (name, bio, location, links).

## Using the tool

- The `maigret-username-search` MCP server (`https://mcp.apify.com?tools=anshumanatrey/maigret-username-search`) runs the Apify actor `anshumanatrey/maigret-username-search`. The first call asks the user to sign in to Apify; runs bill to their account.
- A run returns a dataset ID and an item count. Fetch the rows with the dataset tool using a `limit` equal to the item count (page with `offset` past 100). The server suggests 20, but the user pays for every row, so show them all.
- Make one run with every input together; do not start test runs or one run per item.
- Price: Pay per event: **$0.015 per profile found** ($15 per 1,000).
- No Apify account yet: https://apify.com/anshumanatrey/maigret-username-search?fpr=free-access (Try for free: $5 of free usage every month, no card).

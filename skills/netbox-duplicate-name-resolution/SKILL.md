---
name: netbox-duplicate-name-resolution
description: Use when a NetBox device name matches multiple devices across sites (e.g. F1-Entrance exists in Mollasadra, Sadeghiyeh, and Shiraz) — never guess which one the user means; show a site-qualified table and ask the user to disambiguate.
tools: [netbox_search_devices, netbox_get_device]
---

# NetBox Duplicate Name Resolution

## Overview

Device names are not globally unique in NetBox — the same name often exists at several sites. Picking one silently is a correctness bug. **The rule: when more than one device matches, stop and ask.**

## Flow

1. Call `netbox_search_devices(query=name)`.
2. Count matches:
   - **0 matches** → "No devices found matching 'X'. Try a different spelling or a partial name."
   - **1 match** → proceed with `netbox_get_device` normally.
   - **2+ matches** → present a site-qualified table and ask the user to pick. Do NOT call further tools, do NOT answer about any of them yet.

## Disambiguation table

```
'F1-Entrance' matches 3 devices:

| # | Name | Site | Role | Rack | IP |
|---|------|------|------|------|----|
| 1 | F1-Entrance | Mollasadra | Access Point | R01 | 10.1.0.11 |
| 2 | F1-Entrance | Sadeghiyeh | Access Point | R02 | 10.2.0.11 |
| 3 | F1-Entrance | Shiraz | Access Point | R01 | 10.3.0.11 |

Which one do you mean? (Reply with the site name or number.)
```

## After the user picks

- Re-run the original request scoped with the chosen device (use its site or full identity).
- If the user's original message already named a site ("F1-Entrance at Shiraz"), filter by it immediately — no need to ask.

## Red flags — never do these

- Answering with the first match because it "looks right".
- Merging data from multiple same-named devices into one answer.
- Asking for disambiguation when only one device matched.

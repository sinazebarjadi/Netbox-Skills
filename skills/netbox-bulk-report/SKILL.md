---
name: netbox-bulk-report
description: Use when the user asks for aggregate NetBox queries ("all servers in rack R16", "all cameras at site X with full specs", "list every switch") — standard table columns, truncation rules, and how to present large result sets without dumping raw JSON.
tools: [netbox_rack_inventory, netbox_device_by_role, netbox_search_devices, netbox_list_cables]
---

# NetBox Bulk Report

## Overview

Aggregate queries can return dozens or hundreds of rows. Present a clean, bounded table — never raw JSON, never an unbounded dump.

## Standard table columns

Pick the columns that answer the question; don't show everything:

| Query type | Columns |
|---|---|
| Devices in a rack | Name \| Role \| Model \| U position \| Status |
| Devices by role at a site | Name \| Model \| Serial \| Rack \| IP |
| Search results | Name \| Role \| Site \| Rack \| IP |
| Cable listings | Device A : Interface \| Device B : Interface \| Type |

## Truncation rule

- **Show at most 10 rows** by default.
- Always state the total: `Found 47, showing first 10 — narrow your search (site, role, rack, or name pattern) to see more.`
- If the user explicitly asks for all rows and the total is ≤ 25, show them all. Above 25, confirm first.

## Presentation template

```
**Servers in rack R16 (Found 47, showing first 10):**

| Name | Role | Model | U | Status |
|------|------|-------|---|--------|
| SRV-01 | Server | Dell R750 | 10 | active |
...

_Narrow your search (e.g. by role or name) to see more._
```

## Rules

1. **Never paste raw JSON** — always a markdown table.
2. **Never silently truncate** — the "Found N, showing M" line is mandatory whenever N > M.
3. If 0 results: "No devices found matching your criteria." Suggest a broader filter.
4. Large payloads from composite tools: extract only the needed list, then apply this template.

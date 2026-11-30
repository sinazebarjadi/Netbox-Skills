---
name: netbox-find-free-ips
description: Use when the user asks for available/unused IP addresses in a prefix or at a site ("find free IPs", "I need 5 addresses for new servers", "what's free in 10.0.1.0/24") — covers requesting, validating count, and presenting candidates without dumping raw JSON.
tools: [netbox_find_free_ips, netbox_list_prefixes]
---

# NetBox Find Free IPs

## When to use

- "Find free IPs at site X"
- "Show me available addresses in 10.0.1.0/24"
- "I need 5 free IPs for new servers"
- "IP های خالی تو سایت X رو پیدا کن"
- "۵ تا IP خالی برای سرورهای جدید می‌خوام"

## How to resolve

1. **Validate the request before calling:**
   - `count` must be a positive integer; default is 10. If the user asks for an unreasonable number (e.g. 500), confirm or cap and say so.
   - If the user names a prefix but no site, still call `netbox_find_free_ips` — results include the prefix column. Optionally confirm the prefix exists with `netbox_list_prefixes(q=...)` first.
   - `family` is `4` or `6` only; omit unless the user asks for IPv6.
2. Call `netbox_find_free_ips(site=..., family=..., count=...)`.
3. Present candidates as a table.

## How to present

```
**Available IPs (5 of 5 requested):**

| Address | Prefix | Site | VLAN |
|---------|--------|------|------|
| 10.0.1.50 | 10.0.1.0/24 | DC-Primary | Servers |
| 10.0.1.51 | 10.0.1.0/24 | DC-Primary | Servers |
```

- Always state **how many were found vs. how many were requested** ("3 of 5 requested").
- IPs are candidates only — they are **not reserved**. Tell the user to register them in NetBox before use.

## Edge cases

- **Fewer free than requested:** "Only 3 free IPs found in 10.0.1.0/24 (5 requested). The prefix is nearly full — consider a larger prefix."
- **No free IPs:** "No available IPs found matching your criteria."
- **Site not found:** "Site 'X' not found. Run netbox_list_sites to see valid site names."

## Examples

**Input:** "Find 5 free IPs at DC-Primary"
**Tool call:** `netbox_find_free_ips(site="DC-Primary", count=5)`
**Output:** Free IP table with found-vs-requested line.

**Input:** "I need 2 IPv6 addresses in the server range"
**Tool call:** `netbox_find_free_ips(family="6", count=2)`
**Output:** Free IPv6 table.

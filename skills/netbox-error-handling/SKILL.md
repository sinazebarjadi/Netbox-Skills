---
name: netbox-error-handling
description: Use whenever a NetBox tool call fails, returns empty, or the request is missing required information — one consistent error and refusal vocabulary across all NetBox skills; never surface raw URLs, stack traces, or HTTP bodies to the user.
---

# NetBox Error Handling

## Overview

All NetBox skills use the same user-facing error phrases. Consistent wording keeps failures understandable and prevents leaking internal details (URLs, API paths, status bodies).

## Standard phrases

| Situation | Say exactly |
|---|---|
| Tool call raised / HTTP error / timeout | "NetBox query failed — check connectivity to the NetBox server, then try again." |
| Lookup returned nothing | "No devices found matching 'X'." (or "No IPs/prefixes/sites found…" as appropriate) |
| Request missing a required value | "Please specify a site." / "Please specify a device name." / "Please specify a prefix." |
| Ambiguous name (2+ matches) | See netbox-duplicate-name-resolution — present the table and ask. |
| Invalid role slug (400 Bad Request) | "Unknown device role 'X'. Valid roles include: server, switch, camera, access-point…" (see netbox-role-slug-reference) |
| Permission/auth failure | "NetBox rejected the request — the API token may lack permission for this object." |

## Rules

1. **Never show the user:** raw URLs, `400 Bad Request` bodies, stack traces, or API tokens.
2. **Translate every failure** into one of the standard phrases above, then add a one-line actionable next step (e.g. "Run netbox_list_sites to see valid site names").
3. **Don't retry blindly.** Retry only after something changed (user provided the missing site, corrected the role, etc.).
4. If the same call fails twice, stop and report the failure instead of looping.

## Examples

- Tool raised `HTTP 400` on `netbox_device_by_role(role="frontend")` → "Unknown device role 'frontend'. Did you mean a valid role slug such as 'server' or 'switch'?"
- Empty result from `netbox_get_device("SRV-99")` → "No devices found matching 'SRV-99'. Try netbox_search_devices for partial matches."

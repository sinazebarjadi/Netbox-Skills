---
name: netbox-role-slug-reference
description: Use when calling netbox_device_by_role or any NetBox query filtered by device role — valid role slugs are lowercase-with-hyphens (server, camera, access-point); guessed names like "front-end" or "frontend" fail with 400 Bad Request.
tools: [netbox_device_by_role]
---

# NetBox Role Slug Reference

## Overview

NetBox device roles are filtered by **slug**: lowercase, hyphenated, case-sensitive. `netbox_device_by_role` passes the value straight to the API, so a guessed name like `"frontend"` or `"Front End"` returns 400 Bad Request. Map the user's words to a valid slug **before** calling.

## Known valid slugs

| User says | Slug to use |
|---|---|
| server | `server` |
| switch | `switch` |
| camera, CCTV, IP camera | `camera` |
| access point, AP, wireless AP | `access-point` |
| storage, SAN, NAS | `storage` |
| wireless controller, WLC | `wireless-controller` |
| firewall | `firewall` |
| router | `router` |
| PDU, power | `pdu` |
| patch panel | `patch-panel` |

## Rules

1. **Translate, don't pass through.** Convert the user's wording to a slug from this table before calling.
2. **If the word isn't in the table** (e.g. "front-end", "load balancer", "NVR"): don't guess a slug. Either ask the user which role they mean, or use `netbox_search_devices` with the name instead.
3. **On 400 Bad Request**: respond per netbox-error-handling — "Unknown device role 'X'. Valid roles include: server, switch, camera, access-point, storage, wireless-controller…" Never show the raw URL or error body.
4. This table may not match every NetBox deployment — roles are user-defined. When in doubt, ask rather than guess.

## Common mistakes

- Passing `"Access Point"` (capitalized, spaced) → 400. Use `access-point`.
- Inventing `"frontend"` for "front-end servers" → 400. Ask the user, or search by name.

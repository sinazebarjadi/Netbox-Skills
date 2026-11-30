---
name: netbox-device-full-guide
description: Use when deciding between NetBox composite tools (netbox_device_full, netbox_site_full, netbox_rack_full, netbox_ip_full, netbox_prefix_full) and lightweight tools (netbox_get_device, netbox_search_devices, netbox_lookup_ip) — composite payloads are huge and blow the context limit when the user only wants one fact.
tools: [netbox_device_full, netbox_site_full, netbox_rack_full, netbox_ip_full, netbox_prefix_full, netbox_get_device, netbox_search_devices, netbox_lookup_ip]
---

# NetBox Device Full Guide

## Overview

Composite tools (`*_full`) bundle device + interfaces + cables + power (or site + racks + devices + VLANs) into one call. The payload is often tens of thousands of tokens. **Reach for them only when the user genuinely needs the bundled data.** For single-fact questions, a lightweight tool answers faster and keeps context free.

## When to use which

```
Does the question need interfaces AND cables AND power (or the site/rack/IP equivalent)?
├── YES → composite tool (netbox_device_full / netbox_site_full / ...)
└── NO  → lightweight tool
```

| User asks… | Use | NOT |
|---|---|---|
| "What rack is SRV-01 in?" / "Serial of SW-02?" | `netbox_get_device` | `netbox_device_full` |
| "Find devices named F1-*" | `netbox_search_devices` | any composite |
| "What is 10.0.1.5?" | `netbox_lookup_ip` | `netbox_ip_full` |
| "Tell me everything about SRV-01" | `netbox_device_full` | — |
| "Full picture of site Mollasadra" | `netbox_site_full` | — |
| "Trace SRV-01's cabling and power" | `netbox_device_full` | 3 separate calls |

## Rules

1. **One fact → one light call.** Never burn a composite for a name/rack/serial/status lookup.
2. **If a composite returns more than you need, present only the relevant sections** — do not paste the whole payload.
3. **Chaining:** resolve the device with `netbox_get_device` first; only escalate to `netbox_device_full` if the answer reveals you need interfaces/cables/power too.

## Common mistakes

- Using `netbox_device_full` to answer "is SRV-01 active?" → context bloat for one field.
- Calling `netbox_site_full` to list a site's racks → use `netbox_list_racks(site=...)` instead.

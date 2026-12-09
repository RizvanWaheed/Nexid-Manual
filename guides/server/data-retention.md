---
title: Configuring data retention
summary: Decide how long webhook deliveries, event-bus history and dead letters are kept before they are pruned.
category: Server
section: Configuration
order: 15
---

# Configuring data retention

The audit service prunes operational records once an hour, from one replica at a time:

| Key | Default | What is deleted |
|---|---|---|
| `Nexid:Retention:WebhookDeliveryDays` | `30` | SIEM webhook deliveries that are no longer pending, older than this. |
| `Nexid:Retention:BusEventDays` | `14` | Event-bus history older than this, whether or not every consumer has read it. |
| `Nexid:Retention:DeadLetterDays` | `90` | Dead letters (events a consumer could not process), older than this. Investigate them first: see [Logging, monitoring and alerts](observability.md). |

These settings do not touch the audit log, users or other business data. Personal data is erased per person through
data-subject requests (Admin → DSAR), which reach every service that holds it, the biometric services included.

```bash
Nexid__Retention__BusEventDays=30
```

Each service reads the bus from its own position in this history. Keep `BusEventDays` longer than the longest time any
service may be down: events pruned before a stopped service comes back are never delivered to it.

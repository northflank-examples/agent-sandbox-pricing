# Sprites (Fly.io) Pricing

Sprites are persistent Fly.io microVMs (fixed 8 vCPU / 100 GB) that pause automatically when idle. CPU and memory are billed on actual consumption, not allocation, so costs depend heavily on how busy the sandbox is.

<!-- BEGIN GENERATED: provider:sprites -->
Last verified: **2026-12-15** · Official pricing: <https://fly.io/sprites>

## At a glance

|  |  |
| --- | --- |
| Billing model | usage |
| Billing unit | usage-metered (page says hourly; docs say per-second) |
| CPU | $0.0385 per vCPU-hour |
| Memory | $0.02187 per GiB-hour |
| 2 vCPU + 4 GiB sandbox, 1 hour (CPU 25% busy) | $0.1067 |
| Storage | Persistent: hot ~$0.50/GB-mo while awake, cold ~$0.02/GB-mo |
| Egress | Not metered today |
| GPU | Not offered |
| Idle billing | Only billed while running; pauses after ~30 s idle (warm/cold not billed) |
| Max session | No limit (persistent) |
| Free tier / credits | $1 trial credit (7 days); Free plan $5 usage/mo once a card is added |
| Paid entry | Pay As You Go ($0/mo, up to 100 Sprites); Team $250/mo incl. $150 usage (up to 2,500 Sprites) |
| Isolation | microVM |
| BYOC / self-host | No |

## Published rates (verbatim)

- "CPU Time: Cumulative CPU usage measured by cpu.stat $0.0385 /CPU-hour"
- "Memory Time: Actual memory usage $0.021875 /GB-hour"
- "Storage HOT $0.000683 /GB-hour, COLD $0.000027 /GB-hour"
- "All resources are billed hourly, based on actual usage"

## Plans and limits

| Plan | Monthly fee | Max concurrent sandboxes | Max concurrent vCPU | Max session |
| --- | --- | --- | --- | --- |
| Pay As You Go | $0 | 100 | not published | not published |
| Team | $250 | 2,500 | not published | not published |
| Enterprise / custom plan (custom limits, committed-spend discounts; prices not published) | custom | custom | custom | custom |

## Cost in the standard scenarios

| Scenario | Compute total | Cheapest plan that fits |
| --- | --- | --- |
| [1,000 × 5 min](../scenarios/short-lived-agents.md) | $5.53 | Pay As You Go (no plan fee) |
| [100 × 1 h](../scenarios/100-sandboxes.md) | $11.36 | Pay As You Go (no plan fee) |
| [1,000 × 2 h](../scenarios/large-batch.md) | $265.66 | Team ($250/mo) |
| [10 × 24/7 (month)](../scenarios/long-running-agents.md) | $794.68 | Pay As You Go (no plan fee) |

## Caveats and open questions

- Fixed 8 vCPU / 100 GB per Sprite; memory is platform-managed. CPU and memory are billed on actual use, not allocation; this comparison assumes the stated memory is fully used.
- The pricing page says 'billed hourly'; the docs comparison table says 'Per-second'.
- Sprites run on Fly.io's general plans (Free, Pay As You Go, Team); limits are per org: up to 3 Sprites on Free, 100 on Pay As You Go, 2,500 on Team. The former Sprites-only plans (Adventurer through Mythic, e.g. Hero) are no longer sold; existing subscribers keep them.
- Team's $250/mo includes $150 of usage; usage above that is billed at Pay As You Go rates.
- The pricing page's 'Web App' example ($1.05/month) adds cold storage (5 GB × 732 h, $0.10) to CPU, RAM and hot storage ($0.95); this comparison does not model cold storage.

## Sources

- <https://fly.io/sprites>
- <https://docs.fly.io/sprites>
- <https://docs.fly.io/sprites/concepts/lifecycle>
- <https://fly.io/pricing?view=full>
<!-- END GENERATED: provider:sprites -->

[← Back to the comparison](../README.md)

# Cloudflare Sandbox Pricing

Cloudflare Sandboxes run on Cloudflare Containers, where each instance is a microVM. CPU is billed on active usage, memory and disk on provisioned size, in 10 ms increments. Requires the Workers Paid plan; Durable Objects and Workers charges apply on top.

<!-- BEGIN GENERATED: provider:cloudflare -->
Last verified: **2026-11-30** · Official pricing: <https://developers.cloudflare.com/containers/platform/pricing/>

## At a glance

|  |  |
| --- | --- |
| Billing model | active CPU |
| Billing unit | per 10 ms |
| CPU | $0.072 per vCPU-hour |
| Memory | $0.009 per GiB-hour |
| 2 vCPU + 4 GiB sandbox, 1 hour (CPU 25% busy) | $0.0720 |
| Storage | Disk $0.00000007/GB-s while running; no persistent volume pricing; snapshots free during beta |
| Egress | $0.025/GB NA/EU (1 TB included); $0.05/GB Oceania, Korea, Taiwan and $0.04/GB elsewhere (500 GB included) |
| GPU | Not offered |
| Idle billing | Memory/disk billed while running; CPU only when busy; stops shortly after inactivity unless an inactivity timeout (up to 6 h) is set |
| Max session | No published max; inactivity timeout up to 6 h |
| Free tier / credits | Included in Workers Paid: 375 vCPU-min, 25 GiB-hr memory, 200 GB-hr disk/mo |
| Paid entry | Workers Paid $5/mo + usage |
| Isolation | microVM |
| BYOC / self-host | No |

## Published rates (verbatim)

- "+$0.000020 per additional vCPU-second"
- "+$0.0000025 per additional GiB-second"
- "+$0.00000007 per additional GB-second"
- "Memory and disk usage are based on the provisioned resources for the instance type you select, while CPU usage is based on active usage only"

## Plans and limits

| Plan | Monthly fee | Max concurrent sandboxes | Max concurrent vCPU | Max session |
| --- | --- | --- | --- | --- |
| Workers Paid | $5 | not published | 15,000 | not published |
| Enterprise (custom limits) | custom | custom | custom | custom |

## Cost in the standard scenarios

| Scenario | Compute total | Cheapest plan that fits |
| --- | --- | --- |
| [1,000 × 5 min](../scenarios/short-lived-agents.md) | $4.60 | Workers Paid ($5/mo) |
| [100 × 1 h](../scenarios/100-sandboxes.md) | $7.45 | Workers Paid ($5/mo) |
| [1,000 × 2 h](../scenarios/large-batch.md) | $221.04 | Workers Paid ($5/mo) |
| [10 × 24/7 (month)](../scenarios/long-running-agents.md) | $404.71 | Workers Paid ($5/mo) |

## Caveats and open questions

- Durable Objects and Workers request charges apply on top and are not modelled.
- Sandbox containers use the durable_object scheduling policy (public beta), whose custom instance types have minimums of 1/16 vCPU, 256 MiB memory and 2 GB disk; no memory-per-vCPU ratio is published, so the requested size is billed. The legacy default policy may have different constraints.
- Account limits are defaults and can be increased.
- Account limits also cap concurrent memory (60 TiB) and disk (300 TB).

## Sources

- <https://developers.cloudflare.com/containers/platform/pricing/>
- <https://developers.cloudflare.com/containers/platform/limits/>
- <https://developers.cloudflare.com/sandbox/>
- <https://developers.cloudflare.com/sandbox/concepts/lifetime/>
<!-- END GENERATED: provider:cloudflare -->

[← Back to the comparison](../README.md)

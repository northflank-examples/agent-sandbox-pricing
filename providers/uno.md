# Uno Instant VM pricing

Uno runs Linux sandboxes in Firecracker microVMs. Its monthly subscription includes a shared pool of cloud hours. The comparison uses the marginal rate beyond that pool, available on paid plans with pay-as-you-go enabled.

For example, 100 concurrent 2 vCPU / 4 GiB sandboxes running for one hour consume 400 cloud hours. If the pool has 400 hours left, the extra charge is $0. If only 100 remain, the charge is 300 × $0.012 = $3.60. With an exhausted pool it is $4.80, the amount in the scenario table. The monthly plan fee is separate in all three cases.

<!-- BEGIN GENERATED: provider:uno -->
Last verified: **2026-12-25** · Official pricing: <https://uno.place/how-it-works/plans/>

## At a glance

|  |  |
| --- | --- |
| Billing model | cloud hours |
| Billing unit | cloud hour beyond the monthly pool |
| Additional cloud hour | $0.012 |
| 2 vCPU + 4 GiB sandbox, 1 hour (CPU 25% busy) | $0.0480 |
| Storage | Ephemeral disk. No separate Instant VM disk rate published. |
| Egress | Small includes 500 GB. Excess rate not published. |
| GPU | Not published |
| Idle billing | Allocated size while running. Instant VMs expire at their TTL. |
| Max session | 30 days for explicit Instant VM expiry |
| Free tier / credits | 50 cloud hours/month, 10 concurrent Instant VMs, no paid overage |
| Paid entry | Small $10/mo (Americas) includes 750 cloud hours. Overage is opt-in. |
| Isolation | Firecracker microVM |
| BYOC / self-host | Not published |

## Published rates (verbatim)

- "Enable pay-as-you-go at $0.012 / cloud hour ($1.20 per 100 h)."
- "Fractional VMs from 256 MB (0.25 CU) and 512 MB (0.50 CU)."
- "max(vcpu, ceil(ram_mb / 1024))"

## Plans and limits

| Plan | Monthly fee | Max concurrent sandboxes | Max concurrent vCPU | Max session |
| --- | --- | --- | --- | --- |
| Small | $10 | 50 | not published | 720 h |
| Plus | $30 | 5,000 | not published | 720 h |
| Pro | $90 | 5,000 | not published | 720 h |
| Max | $200 | 5,000 | not published | 720 h |

Included cloud hours per month: Small 750, Plus 3,000, Pro 12,000, Max 36,000.

## Cost in the standard scenarios

| Scenario | Compute total | Cheapest plan that fits |
| --- | --- | --- |
| [1,000 × 5 min](../scenarios/short-lived-agents.md) | $2.00 | Small ($10/mo) |
| [100 × 1 h](../scenarios/100-sandboxes.md) | $4.80 | Plus ($30/mo) |
| [1,000 × 2 h](../scenarios/large-batch.md) | $96.00 | Plus ($30/mo) |
| [10 × 24/7 (month)](../scenarios/long-running-agents.md) | $350.40 | Small ($10/mo) ⚠ max session 720 h; restart or use a persistent VM |

## Caveats and open questions

- The table prices **additional** usage after the pool is exhausted. It excludes the subscription and all included hours. Free cannot buy overage, so plan selection starts at Small. Rates use the Americas catalog. A US exit IP does not imply US compute residency.
- The monthly pool is shared with persistent VMs. Always-On reservations reduce the available balance. The guest demo has a separate 30-minute lifetime with no outbound network.
- Plus, Pro and Max have no plan concurrency cap. The table shows the highest configurable account safety limit (5,000). The default is 100. Bursts must have budget for at least 15 minutes.
- The API caps explicit expiry at 2,592,000 seconds. Persistent Always-On sizes are not documented as hard limits for Instant VMs. Confirm large shapes and disk availability before provisioning.
- A separate per-start fee, minimum billing increment and excess traffic price could not be verified and are excluded.

## Sources

- <https://uno.place/how-it-works/plans/>
- <https://uno.place/llms.txt>
- <https://console.uno.place/api/v1/box-plans?audience=us>
- <https://console.uno.place/api/v1/openapi.json>
<!-- END GENERATED: provider:uno -->

# Canter

[Canter](https://canter.dev) publishes usage rates for Linux sandbox compute. This entry models durable sandbox compute only and makes no statement about settled invoices or observed performance.

<!-- BEGIN GENERATED: provider:canter -->
Last verified: **2026-12-07** · Official pricing: <https://canter.dev/sandboxes/cost>

## At a glance

|  |  |
| --- | --- |
| Billing model | allocated capacity units |
| Billing unit | per awake minute |
| Capacity | $0.00417 per unit-hour |
| 2 vCPU + 4 GiB sandbox, 1 hour (CPU 25% busy) | $0.0167 |
| Storage | Retained storage is billed separately; excluded from this compute estimate. |
| Egress | Not modeled |
| GPU | Not modeled |
| Idle billing | Awake compute stops when sleeping; retained storage is separate. |
| Max session | Not modeled |
| Free tier / credits | 50 shared awake hours/month for the eligible 1 vCPU / 1 GiB workspace tier; this paid example excludes it. |
| Paid entry | Usage-based sandbox compute |
| Isolation | Firecracker microVM |
| BYOC / self-host | Not modeled |

The calculator uses $3.00 per unit per 720 awake hours. Eligible workspaces with the durable-sandbox tariff enabled use $2.50 per unit for the same period. Each unit is the larger of the allocated vCPU or RAM rounded up to whole GiB. The fixed disk sizes are 20, 40, 80 and 160 GiB, converted to GB for the estimator. This is a compute-only row.

## Published rates (verbatim)

- "Sandbox compute: $2.50–$3.00 per unit per 720 awake hours."

## Plans and limits

| Plan | Monthly fee | Max concurrent sandboxes | Max concurrent vCPU | Max session |
| --- | --- | --- | --- | --- |
| Check current workspace limits and any plan charges | custom | custom | custom | custom |

## Cost in the standard scenarios

| Scenario | Compute total | Cheapest plan that fits |
| --- | --- | --- |
| [1,000 × 5 min](../scenarios/short-lived-agents.md) | $0.69 | Check current workspace limits and any plan charges |
| [100 × 1 h](../scenarios/100-sandboxes.md) | $1.67 | Check current workspace limits and any plan charges |
| [1,000 × 2 h](../scenarios/large-batch.md) | $33.33 | Check current workspace limits and any plan charges |
| [10 × 24/7 (month)](../scenarios/long-running-agents.md) | $121.67 | Check current workspace limits and any plan charges |

## Caveats and open questions

- At 2 vCPU and 4 GiB for 500 awake hours, the $3.00 rate is $8.33 and the eligible $2.50 tariff gives $6.94. Check the live workspace quote before approval.
- The example excludes account requirements, plan fees, retained storage, other charges and tax.

## Sources

- <https://canter.dev/llms.txt>
- <https://canter.dev/docs/sandboxes/sizes-and-billing>
- <https://github.com/canter0/canter/blob/78e4f3717b73d2fce98400d73c26f85f180d6d29/pricing/resource.go>
- <https://github.com/canter0/canter/blob/78e4f3717b73d2fce98400d73c26f85f180d6d29/internal/controlplane/sandboxes.go#L158-L161>
- <https://github.com/canter0/canter/blob/78e4f3717b73d2fce98400d73c26f85f180d6d29/internal/controlplane/sandboxes.go#L167-L176>
- <https://github.com/canter0/canter/blob/78e4f3717b73d2fce98400d73c26f85f180d6d29/internal/controlplane/sandbox_tools.go#L370-L381>
<!-- END GENERATED: provider:canter -->

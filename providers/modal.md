# Modal Sandbox Pricing

Modal Sandboxes run arbitrary code in containers on Modal's serverless platform, under gVisor or a VM runtime. Sandboxes are billed per second on max(request, actual usage), at 3× the Modal Function rate (non-preemptible pricing); Modal quotes CPU per physical core (= 2 vCPU), normalised to per-vCPU here.

<!-- BEGIN GENERATED: provider:modal -->
Last verified: **2026-12-15** · Official pricing: <https://modal.com/pricing>

## At a glance

|  |  |
| --- | --- |
| Billing model | max(request, usage) |
| Billing unit | per second |
| CPU | $0.07096 per vCPU-hour |
| Memory | $0.02401 per GiB-hour |
| 2 vCPU + 4 GiB sandbox, 1 hour (CPU 25% busy) | $0.2380 |
| Storage | Volumes $0.09/GiB-mo (1 TiB/mo free) |
| Egress | $0.04/GiB (1 TiB/mo included on Starter, 10 TiB on Team) |
| GPU | Standard GPU rates + CPU/RAM: L4 ~$0.74/hr, A100 80GB ~$2.69/hr, H100 SXM5 ~$4.29/hr |
| Idle billing | Billed while running; optional idle_timeout terminates |
| Max session | 5 min default, up to 24 h |
| Free tier / credits | Starter: $30/mo free credits |
| Paid entry | Team $250/mo + usage ($100/mo credits) |
| Isolation | gVisor or VM runtime (Modal chooses if unset) |
| BYOC / self-host | No |

## Published rates (verbatim)

- "Modal Sandbox + Notebooks pricing: CPU Physical core (2 vCPU equivalent) $0.00003942 / core / sec"
- "Memory $0.00000667 / GiB / sec"
- "You pay for max(request, actual)"

## Plans and limits

| Plan | Monthly fee | Max concurrent sandboxes | Max concurrent vCPU | Max session |
| --- | --- | --- | --- | --- |
| Starter | $0 | 250 | not published | 24 h |
| Team | $250 | 10,000 | not published | 24 h |
| Enterprise (custom) | custom | custom | custom | custom |

## Cost in the standard scenarios

| Scenario | Compute total | Cheapest plan that fits |
| --- | --- | --- |
| [1,000 × 5 min](../scenarios/short-lived-agents.md) | $9.92 | Starter (no plan fee) |
| [100 × 1 h](../scenarios/100-sandboxes.md) | $23.80 | Starter (no plan fee) |
| [1,000 × 2 h](../scenarios/large-batch.md) | $475.92 | Team ($250/mo) |
| [10 × 24/7 (month)](../scenarios/long-running-agents.md) | $1,737.11 | Starter (no plan fee) ⚠ max session 24 h; restart or Enterprise (custom) |

## Caveats and open questions

- Billed on max(request, actual usage). Modal now advises most Sandboxes not to set a request (default reservation 0.125 cores / 128 MiB), so you pay for active use; the figures here assume an explicit request for the full size and can overstate cost.
- Sandbox CPU/RAM rates are 3x Modal Function rates: "Sandboxes are billed at non-preemptible rates of 3x list price."
- Snapshot pricing not published.
- Concurrency limits are per workspace container counts (250 Starter / 10,000 Team); sandboxes are containers.
- CPU maximum is published as 64 physical cores, i.e. 128 vCPU at Modal's 2 vCPU per core.

## Sources

- <https://modal.com/pricing>
- <https://modal.com/docs/guide/sandbox>
- <https://modal.com/docs/guide/sandbox-resources>
- <https://modal.com/docs/guide/resources>
- <https://modal.com/docs/guide/scale>
- <https://modal.com/docs/guide/network-egress-billing>
<!-- END GENERATED: provider:modal -->

[← Back to the comparison](../README.md)

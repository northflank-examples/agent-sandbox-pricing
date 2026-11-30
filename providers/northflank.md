# Northflank Sandbox Pricing

Northflank runs sandboxes in microVMs (Cloud Hypervisor) for CPU workloads and under gVisor for GPU workloads, on its managed cloud or inside your own cloud account (BYOC). On Northflank cloud, sandboxes use fixed compute plans (for example `nf-compute-200`: 2 vCPU / 4 GB at $0.0667/hr), billed per second of runtime.

> Disclosure: this repository is maintained by Northflank. Northflank's data follows the same methodology as every other provider here.

<!-- BEGIN GENERATED: provider:northflank -->
Last verified: **2026-11-30** · Official pricing: <https://northflank.com/pricing>

## At a glance

|  |  |
| --- | --- |
| Billing model | allocated |
| Billing unit | per second |
| CPU | $0.01667 per vCPU-hour |
| Memory | $0.00833 per GiB-hour |
| 2 vCPU + 4 GiB sandbox, 1 hour (CPU 25% busy) | $0.0667 |
| Storage | Ephemeral disk included; NVMe persistent disk $0.11657/GiB-mo |
| Egress | $0.06/GB |
| GPU | L4 $0.80/hr, A100 40GB $1.42/hr, A100 80GB $1.76/hr, H100 $2.74/hr, RTX PRO 6000 $3.00/hr, H200 $3.14/hr, B200 $5.87/hr (GPU plans include CPU and RAM) |
| Idle billing | Billed while running; paused = no compute charge (volumes still billed) |
| Max session | No limit |
| Free tier / credits | Sandbox plan: 2 services, 2 jobs, 1 database; up to $20/mo of resources on Northflank Cloud |
| Paid entry | Pay-as-you-go, no plan fee |
| Isolation | microVM (Cloud Hypervisor) for CPU sandboxes; gVisor for GPU sandboxes |
| BYOC / self-host | Yes: AWS, GCP, Azure, Oracle, CoreWeave, Nebius, Civo, or your own Kubernetes cluster ($0.02083/vCPU-hr management fee, $0 memory; cloud costs separate) |

Northflank cloud lists fixed plans (nf-compute-*); the cheapest listed plan that fits is billed. Custom plans are available on request, and BYOC is not limited to these plans.

## Published rates (verbatim)

- "CPU $ 0.01667 / vCPU / hour"
- "Memory $ 0.00833 / GB / hour"
- "nf-compute-50 Recommended for dev 0.5 vCPU · 1 GB 0.5 vCPU 1 GB $0.01667 $12.00"
- "nf-compute-100-2 Most popular 1 vCPU · 2 GB 1 vCPU 2 GB $0.03333 $24.00"
- "nf-compute-200 Production 2 vCPU · 4 GB 2 vCPU 4 GB $0.06667 $48.00"
- "Northflank cloud bills compute per second of runtime"
- "Ephemeral storage is included in the compute charge"

## Plans and limits

| Plan | Monthly fee | Max concurrent sandboxes | Max concurrent vCPU | Max session |
| --- | --- | --- | --- | --- |
| Pay-as-you-go | $0 | no limit | no limit | no limit |
| Enterprise (custom platform fee, usage, support and SLA) | custom | custom | custom | custom |

## BYOC pricing

|  |  |
| --- | --- |
| CPU (management fee) | $0.02083 per vCPU-hour |
| Memory | $0.00 per GB-hour |
| Bring your own GPU | $0.00139 per GB vRAM-hour |

- GPU fee is published as $1.00 / GB VRAM / month; gpu_per_gb_vram_hour is that divided by 720 hours.
- Cloud provider costs are separate (paid directly to your cloud).
- Enterprise pricing may apply for high-scale or custom deployments.

Source: https://northflank.com/pricing (Bring your own cloud tab)

## Cost in the standard scenarios

| Scenario | Compute total | Cheapest plan that fits |
| --- | --- | --- |
| [1,000 × 5 min](../scenarios/short-lived-agents.md) | $2.78 | Pay-as-you-go (no plan fee) |
| [100 × 1 h](../scenarios/100-sandboxes.md) | $6.67 | Pay-as-you-go (no plan fee) |
| [1,000 × 2 h](../scenarios/large-batch.md) | $133.32 | Pay-as-you-go (no plan fee) |
| [10 × 24/7 (month)](../scenarios/long-running-agents.md) | $486.62 | Pay-as-you-go (no plan fee) |

## Caveats and open questions

- Northflank cloud lists fixed compute plans ("Custom plans available"); BYOC is not limited to these plans.
- BYOC is billed as a management fee on top of your own cloud bill: $0.02083/vCPU-hour, $0.00/GB-hour memory, $1.00/GB VRAM/month for GPUs (~$0.00139/GB-hour). Enterprise pricing may apply for high-scale or custom deployments.
- The pricing page lists 21 plans and shows five prices without expanding the table; every plan's price is published by the public plans API (api.northflank.com/v1/plans). nf-compute-200-4 duplicates nf-compute-200's size and price.
- H200 and B200 GPUs are listed only in 8-GPU configurations.

## Sources

- <https://northflank.com/pricing>
- <https://northflank.com/product/sandboxes>
- <https://northflank.com/docs/v1/application/sandboxes/sandboxes-on-northflank-cloud>
- <https://northflank.com/docs/v1/application/billing/resource-plans-and-quotas>
- <https://api.northflank.com/v1/plans>
<!-- END GENERATED: provider:northflank -->

[← Back to the comparison](../README.md)

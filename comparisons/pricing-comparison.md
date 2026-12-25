# AI Agent Sandbox Pricing Comparison: Full Tables

All tables are generated from [`data/pricing.json`](../data/pricing.json) and verified against official vendor pricing pages (dates in each [provider page](../providers/)). Rates are list prices for the default US region.

## Compute rates

<!-- BEGIN GENERATED: rates -->
| Provider | CPU / vCPU-hr | RAM / GiB-hr | Billed size for 2 vCPU + 4 GiB | Per hour (CPU 100% busy) | Per hour (CPU 25% busy) | Billing model | Billing unit | Source |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Northflank](../providers/northflank.md) | $0.01667 | $0.00833 | 2 vCPU / 4 GiB | $0.0667 | $0.0667 | allocated | per second | [pricing](https://northflank.com/pricing) |
| [Uno (overage)](../providers/uno.md) | n/a | n/a | 2 vCPU / 4 GiB | $0.0480 | $0.0480 | cloud hours | cloud hour beyond the monthly pool | [pricing](https://uno.place/how-it-works/plans/) |
| [Cloudflare Sandbox](../providers/cloudflare.md) | $0.072 | $0.009 | 2 vCPU / 4 GiB | $0.1800 | $0.0720 | active CPU | per 10 ms | [pricing](https://developers.cloudflare.com/containers/platform/pricing/) |
| [Sprites (Fly.io)](../providers/sprites.md) | $0.0385 | $0.02187 | 2 vCPU / 4 GiB (used) | $0.1645 | $0.1067 | usage | usage-metered (page says hourly; docs say per-second) | [pricing](https://fly.io/sprites) |
| [Vercel Sandbox](../providers/vercel.md) | $0.128 | $0.0212 | 2 vCPU / 4 GiB | $0.3408 | $0.1488 | active CPU | CPU: active time; memory: 1-min increments | [pricing](https://vercel.com/docs/vercel-sandbox/pricing) |
| [E2B](../providers/e2b.md) | $0.0504 | $0.0162 | 2 vCPU / 4 GiB | $0.1656 | $0.1656 | allocated | per second | [pricing](https://e2b.dev/pricing) |
| [Daytona](../providers/daytona.md) | $0.0504 | $0.0162 | 2 vCPU / 4 GiB | $0.1656 | $0.1656 | allocated | per second | [pricing](https://www.daytona.io/pricing) |
| [Modal](../providers/modal.md) | $0.07096 | $0.02401 | 2 vCPU / 4 GiB | $0.2380 | $0.2380 | max(request, usage) | per second | [pricing](https://modal.com/pricing) |
<!-- END GENERATED: rates -->

## How CPU utilisation changes the price

Price per hour for one **2 vCPU / 4 GiB** sandbox at different levels of CPU activity.

- **Allocated-resource providers** (Northflank, E2B, Daytona, and Modal when a resource request is set, as priced here) charge the same at every utilisation.
- **Active-CPU and usage-billed providers** (Vercel, Cloudflare, Sprites) get cheaper as the sandbox spends more time waiting on I/O or LLM calls.
- **Cloudflare** is cheaper than Northflank at 2 vCPU / 4 GiB when the CPU is busy less than about 20% of the time, before Workers and Durable Objects charges.

<!-- BEGIN GENERATED: sensitivity -->
| Provider | CPU 5% busy | CPU 25% busy | CPU 50% busy | CPU 100% busy |
| --- | --- | --- | --- | --- |
| [Northflank](../providers/northflank.md) | $0.0667 | $0.0667 | $0.0667 | $0.0667 |
| [E2B](../providers/e2b.md) | $0.1656 | $0.1656 | $0.1656 | $0.1656 |
| [Daytona](../providers/daytona.md) | $0.1656 | $0.1656 | $0.1656 | $0.1656 |
| [Modal](../providers/modal.md) | $0.2380 | $0.2380 | $0.2380 | $0.2380 |
| [Vercel Sandbox](../providers/vercel.md) | $0.0976 | $0.1488 | $0.2128 | $0.3408 |
| [Cloudflare Sandbox](../providers/cloudflare.md) | $0.0432 | $0.0720 | $0.1080 | $0.1800 |
| [Sprites (Fly.io)](../providers/sprites.md) | $0.0914 | $0.1067 | $0.1260 | $0.1645 |
| [Uno (overage)](../providers/uno.md) | $0.0480 | $0.0480 | $0.0480 | $0.0480 |
<!-- END GENERATED: sensitivity -->

## Plans, free tiers and idle billing

<!-- BEGIN GENERATED: plans -->
| Provider | Free tier / credits | Paid entry | Max session | Idle billing |
| --- | --- | --- | --- | --- |
| [Northflank](../providers/northflank.md) | Sandbox plan: 2 services, 2 jobs, 1 database; up to $20/mo of resources on Northflank Cloud | Pay-as-you-go, no plan fee | No limit | Billed while running; paused = no compute charge (volumes still billed) |
| [E2B](../providers/e2b.md) | Hobby: one-time $100 credit, 1 h sessions, 10 concurrent, up to 8 vCPU / 8 GiB | Pro $150/mo + usage | Continuous runtime 1 h (Hobby) / 24 h (Pro); pausing resets it | Billed while running; paused, killed or timed out = billing stops |
| [Daytona](../providers/daytona.md) | $200 free compute credit | No plan fee; limits rise with top-ups | No limit (auto-stop default 15 min; 0 = never) | Auto-stops after 15 min without API/SDK activity (default), even if processes are running; stopped = disk only |
| [Modal](../providers/modal.md) | Starter: $30/mo free credits | Team $250/mo + usage ($100/mo credits) | 5 min default, up to 24 h | Billed while running; optional idle_timeout terminates |
| [Vercel Sandbox](../providers/vercel.md) | Hobby: 5 h active CPU, 420 GB-hr memory, 5,000 creations/mo; 45 min sessions; 10 concurrent | Pro $20/mo (credited against usage) | 45 min (Hobby), 24 h (Pro); resets on stop/resume | Memory billed while running; CPU only when busy; stopped = snapshot storage |
| [Cloudflare Sandbox](../providers/cloudflare.md) | Included in Workers Paid: 375 vCPU-min, 25 GiB-hr memory, 200 GB-hr disk/mo | Workers Paid $5/mo + usage | No published max; inactivity timeout up to 6 h | Memory/disk billed while running; CPU only when busy; stops shortly after inactivity unless an inactivity timeout (up to 6 h) is set |
| [Sprites (Fly.io)](../providers/sprites.md) | $1 trial credit (7 days); Free plan $5 usage/mo once a card is added | Pay As You Go ($0/mo, up to 100 Sprites); Team $250/mo incl. $150 usage (up to 2,500 Sprites) | No limit (persistent) | Only billed while running; pauses after ~30 s idle (warm/cold not billed) |
| [Uno (overage)](../providers/uno.md) | 50 cloud hours/month, 10 concurrent Instant VMs, no paid overage | Small $10/mo (Americas) includes 750 cloud hours. Overage is opt-in. | 30 days for explicit Instant VM expiry | Allocated size while running. Instant VMs expire at their TTL. |
<!-- END GENERATED: plans -->

## Storage, network, GPU and isolation

<!-- BEGIN GENERATED: extras -->
| Provider | Storage | Egress | GPU | Isolation | BYOC / self-host |
| --- | --- | --- | --- | --- | --- |
| [Northflank](../providers/northflank.md) | Ephemeral disk included; NVMe persistent disk $0.11657/GiB-mo | $0.06/GB | L4 $0.80/hr, A100 40GB $1.42/hr, A100 80GB $1.76/hr, H100 $2.74/hr, RTX PRO 6000 $3.00/hr, H200 $3.14/hr, B200 $5.87/hr (GPU plans include CPU and RAM) | microVM (Cloud Hypervisor) for CPU sandboxes; gVisor for GPU sandboxes | Yes: AWS, GCP, Azure, Oracle, CoreWeave, Nebius, Civo, or your own Kubernetes cluster ($0.02083/vCPU-hr management fee, $0 memory; cloud costs separate) |
| [E2B](../providers/e2b.md) | Included: 10 GiB default (Hobby) / 20 GiB (Pro); up to 25 GiB / 50 GiB on request at template build | Not published | Not listed | Firecracker microVM | Enterprise (AWS, GCP, Azure); separately, E2B Embed (Apache-2.0) can be self-hosted on one machine |
| [Daytona](../providers/daytona.md) | First 5 GiB free, then $0.000108/GiB-hr (~$0.08/GiB-mo) | Not published (restricted on Tier 1-2) | Preemptible: H100 $2.47/hr, H200 $2.87/hr, B200 $4.30/hr; on-demand: H100 $4.29/hr, H200 $4.99/hr, B200 $7.49/hr (others listed) | Containers by default; optional VM sandboxes with their own kernel | Enterprise (bring your own compute) |
| [Modal](../providers/modal.md) | Volumes $0.09/GiB-mo (1 TiB/mo free) | $0.04/GiB (1 TiB/mo included on Starter, 10 TiB on Team) | Standard GPU rates + CPU/RAM: L4 ~$0.74/hr, A100 80GB ~$2.69/hr, H100 SXM5 ~$4.29/hr | gVisor or VM runtime (Modal chooses if unset) | No |
| [Vercel Sandbox](../providers/vercel.md) | 64 GB ephemeral NVMe included; snapshots $0.08/GB-mo; drives $0.05/GB-mo + I/O | 20 GB/mo (Hobby); included in CDN (Pro); $0.15/GB (Enterprise) | Not offered | Firecracker microVM | No |
| [Cloudflare Sandbox](../providers/cloudflare.md) | Disk $0.00000007/GB-s while running; no persistent volume pricing; snapshots free during beta | $0.025/GB NA/EU (1 TB included); $0.05/GB Oceania, Korea, Taiwan and $0.04/GB elsewhere (500 GB included) | Not offered | microVM | No |
| [Sprites (Fly.io)](../providers/sprites.md) | Persistent: hot ~$0.50/GB-mo while awake, cold ~$0.02/GB-mo | Not metered today | Not offered | microVM | No |
| [Uno (overage)](../providers/uno.md) | Ephemeral disk. No separate Instant VM disk rate published. | Small includes 500 GB. Excess rate not published. | Not published | Firecracker microVM | Not published |
<!-- END GENERATED: extras -->

## Related

- [Billing models explained](billing-models.md)
- [Hidden costs](hidden-costs.md)
- [Workload scenarios](../scenarios/README.md)
- [Methodology](../methodology.md)

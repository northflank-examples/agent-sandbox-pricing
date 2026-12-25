# AI Agent Sandbox Pricing Comparison (2026): Northflank, E2B, Daytona, Modal, Vercel, Cloudflare, Sprites & Uno

An open, source-linked comparison of what it costs to run **AI agent sandboxes** (isolated environments where agents execute code), covering per-vCPU and per-GiB rates, billing models, idle charges, plan fees, and **total cost for realistic agent workloads**.

- **Verification dates:** see each provider page for the date its prices were checked.
- **Providers:** [Northflank](providers/northflank.md) · [E2B](providers/e2b.md) · [Daytona](providers/daytona.md) · [Modal](providers/modal.md) · [Vercel Sandbox](providers/vercel.md) · [Cloudflare Sandbox](providers/cloudflare.md) · [Sprites (Fly.io)](providers/sprites.md) · [Uno](providers/uno.md)
- **Note:** Runloop was removed after it wound down; support for existing customers ended November 13, 2026 ([source](https://docs.runloop.ai/docs/transitions/overview)).
- **Data:** every number comes from [`data/pricing.json`](data/pricing.json), and every table below is generated from it. Price your own workload in the [web estimator](https://p01--sandbox-pricing-estimator--wdgpv6bn4jz8.code.run) or the [CLI](#estimate-your-own-workload).

> **Disclosure:** this repository is maintained by [Northflank](https://northflank.com/product/sandboxes), one of the providers compared. To keep it fair, every provider uses the same [methodology](methodology.md), every rate links to the vendor's own pricing page, and corrections from any vendor or user are welcome via [pull request](CONTRIBUTING.md).

## Contents

- [Quick comparison: price per sandbox-hour](#quick-comparison-price-per-sandbox-hour)
- [Cost by workload](#cost-by-workload)
- [How much do AI agent sandboxes cost?](#how-much-do-ai-agent-sandboxes-cost)
- [Why the cheapest rate isn't always the cheapest bill](#why-the-cheapest-rate-isnt-always-the-cheapest-bill)
- [Plans, free tiers and idle billing](#plans-free-tiers-and-idle-billing)
- [Estimate your own workload](#estimate-your-own-workload)
- [FAQ](#faq)
- [Methodology and sources](#methodology-and-sources)

## Quick comparison: price per sandbox-hour

List prices for one sandbox with **2 vCPU and 4 GiB RAM**, with the maintainer first and other providers sorted by the price at 25% CPU utilisation. Two price columns are shown because three providers (Vercel, Cloudflare, Sprites) bill CPU only while it's busy. For the others, CPU utilisation doesn't change the price. The *billed size* column shows what you actually pay for when a provider can't sell exactly 2 vCPU / 4 GiB.

<!-- BEGIN GENERATED: rates -->
| Provider | CPU / vCPU-hr | RAM / GiB-hr | Billed size for 2 vCPU + 4 GiB | Per hour (CPU 100% busy) | Per hour (CPU 25% busy) | Billing model | Billing unit | Source |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Northflank](providers/northflank.md) | $0.01667 | $0.00833 | 2 vCPU / 4 GiB | $0.0667 | $0.0667 | allocated | per second | [pricing](https://northflank.com/pricing) |
| [Uno (overage)](providers/uno.md) | n/a | n/a | 2 vCPU / 4 GiB | $0.0480 | $0.0480 | cloud hours | cloud hour beyond the monthly pool | [pricing](https://uno.place/how-it-works/plans/) |
| [Cloudflare Sandbox](providers/cloudflare.md) | $0.072 | $0.009 | 2 vCPU / 4 GiB | $0.1800 | $0.0720 | active CPU | per 10 ms | [pricing](https://developers.cloudflare.com/containers/platform/pricing/) |
| [Sprites (Fly.io)](providers/sprites.md) | $0.0385 | $0.02187 | 2 vCPU / 4 GiB (used) | $0.1645 | $0.1067 | usage | usage-metered (page says hourly; docs say per-second) | [pricing](https://fly.io/sprites) |
| [Vercel Sandbox](providers/vercel.md) | $0.128 | $0.0212 | 2 vCPU / 4 GiB | $0.3408 | $0.1488 | active CPU | CPU: active time; memory: 1-min increments | [pricing](https://vercel.com/docs/vercel-sandbox/pricing) |
| [E2B](providers/e2b.md) | $0.0504 | $0.0162 | 2 vCPU / 4 GiB | $0.1656 | $0.1656 | allocated | per second | [pricing](https://e2b.dev/pricing) |
| [Daytona](providers/daytona.md) | $0.0504 | $0.0162 | 2 vCPU / 4 GiB | $0.1656 | $0.1656 | allocated | per second | [pricing](https://www.daytona.io/pricing) |
| [Modal](providers/modal.md) | $0.07096 | $0.02401 | 2 vCPU / 4 GiB | $0.2380 | $0.2380 | max(request, usage) | per second | [pricing](https://modal.com/pricing) |
<!-- END GENERATED: rates -->

*Billing model:* **allocated** = you pay for the vCPU and RAM reserved for the sandbox, every second it runs, busy or not · **max(request, usage)** = the same, except you pay for actual usage instead if it exceeds the reservation (Modal) · **active CPU** = RAM billed while running, CPU billed only while it is executing · **usage** = only the CPU time and RAM actually consumed. **Bold** billed sizes mean the provider bills more than you asked for, because of fixed plans or a minimum RAM-per-vCPU ratio. See [billing models explained](comparisons/billing-models.md).

**Cloud hours** combine CPU and RAM in one unit. The Uno row shows the price of usage above the included monthly pool. The [worked example](providers/uno.md) shows how the remaining allowance changes the bill.

*Validation:* the checks cover published prices and worked examples, including Northflank's listed plan prices, E2B's calculator, and Vercel's and Sprites' cost examples. CI re-runs these checks ([`scripts/validate.py`](scripts/validate.py)).

## Cost by workload

Hourly rates don't answer "what will my bill be?", so here are four standard agent workloads, priced on every provider. Totals are **compute plus disk while running, at list price** (disk is $0 where the provider includes it): no free credits, plan fees, egress or persistent storage. Each scenario page also shows which plan you'd need to reach that concurrency.

<!-- BEGIN GENERATED: scenarios -->
| Provider | [1,000 × 5 min](scenarios/short-lived-agents.md) | [100 × 1 h](scenarios/100-sandboxes.md) | [1,000 × 2 h](scenarios/large-batch.md) | [10 × 24/7 (month)](scenarios/long-running-agents.md) |
| --- | --- | --- | --- | --- |
| [Northflank](providers/northflank.md) | $2.78 | $6.67 | $133.32 | $486.62 |
| [Uno (overage)](providers/uno.md) | $2.00 | $4.80 | $96.00 | $350.40 |
| [Cloudflare Sandbox](providers/cloudflare.md) | $4.60 | $7.45 | $221.04 | $404.71 |
| [Sprites (Fly.io)](providers/sprites.md) | $5.53 | $11.36 | $265.66 | $794.68 |
| [Vercel Sandbox](providers/vercel.md) | $8.87 | $14.88 | $425.60 | $805.92 |
| [E2B](providers/e2b.md) | $6.90 | $16.56 | $331.20 | $1,208.88 |
| [Daytona](providers/daytona.md) | $6.90 | $16.61 | $332.28 | $1,220.71 |
| [Modal](providers/modal.md) | $9.92 | $23.80 | $475.92 | $1,737.11 |

- **1,000 × 5 min**: 1,000 short code-execution sandboxes (1 vCPU, 2 GiB, 5 GB disk), 5 minutes each, 50 running at once, CPU 50% busy.
- **100 × 1 h**: 100 coding-agent sandboxes (2 vCPU, 4 GiB, 10 GB disk), 1 hour each, all running at once, CPU 25% busy.
- **1,000 × 2 h**: 1,000 sandboxes for an eval / RL batch (2 vCPU, 4 GiB, 10 GB disk), 2 hours each, all running at once, CPU 50% busy.
- **10 × 24/7 (month)**: 10 always-on agent environments (2 vCPU, 4 GiB, 20 GB disk) running 24/7 for a 730-hour month, CPU 10% busy.
<!-- END GENERATED: scenarios -->

**Key takeaways (for these assumptions):**

- **Plan fees and included hours change the comparison.** Northflank prices the 100-agent workload at $6.67 with no plan fee. Uno's $4.80 is the marginal cost if the pool is already exhausted. Its 100 concurrent VMs require at least Plus ($30/month in the Americas), which includes 3,000 cloud hours.
- **Mostly-idle sandboxes change the order.** Cloudflare bills CPU only while it's busy and has a low memory rate, so at 2 vCPU / 4 GiB it is cheaper than Northflank when the CPU is busy less than about 20% of the time. That comparison excludes Cloudflare's Workers and Durable Objects charges. See the [utilisation sensitivity table](comparisons/pricing-comparison.md#how-cpu-utilisation-changes-the-price).
- **E2B and Daytona publish identical CPU and RAM rates** ($0.0504/vCPU-hr, $0.0162/GiB-hr). The difference is in plan structure: E2B charges $150–$1,150/mo for concurrency, and Daytona raises limits as you top up credit.
- **Modal sandboxes cost about 3× Modal Functions** on CPU and RAM. Compare sandbox rates, not the headline Functions rates.
- **Fixed sizes and ratios add cost.** Northflank cloud sells fixed plans, so you pay for the smallest listed plan that fits (for example 1 vCPU / 2 GB at $0.0333/hr). Vercel includes 2 GB of memory per vCPU, so you can't buy less.
- **Plan limits can cost more than compute.** Northflank has no plan fee or concurrency limit, and Cloudflare's default account limit covers it on the $5/mo Workers Paid plan, while running 1,000 sandboxes at once needs E2B's $1,150/mo concurrency add-on, Modal's $250/mo Team plan, or an enterprise arrangement on Daytona.

## How much do AI agent sandboxes cost?

At 25% CPU utilisation, the table above ranges from $0.048 per hour for additional usage on a paid pool to about $0.24 per hour for a 2 vCPU / 4 GiB sandbox. For separate CPU and memory rates, use this formula.

```
cost = sandboxes × hours × (vCPU × CPU rate × CPU-billing factor  +  GiB × memory rate  +  disk)
       + per-sandbox fees + plan fee
```

For example, 100 agents × 1 hour × 2 vCPU / 4 GiB on Northflank is 100 × 1 × (2 × $0.01667 + 4 × $0.00833) = **$6.67**. The same workload is **$16.56 on E2B** and **$23.80 on Modal**.

The main cost drivers, roughly in order of impact:

1. **Runtime.** You pay for wall-clock time the sandbox exists, not the time your agent is "working", unless the provider bills active CPU or auto-pauses.
2. **Size.** Billed vCPU and memory. Some providers force a shape: Vercel fixes 2 GB per vCPU, and Northflank cloud sells fixed plans.
3. **Concurrency.** It decides which plan you need: E2B Pro caps at 100 concurrent sandboxes, Modal Starter at 250 containers, Vercel Hobby at 10.
4. **Idle time.** It is the biggest hidden cost for long-lived agents (see below).
5. **Storage, snapshots and egress.** These are usually small for short tasks and significant for persistent environments. See [hidden costs](comparisons/hidden-costs.md).

## Why the cheapest rate isn't always the cheapest bill

- **Idle billing.** A coding agent that waits on LLM responses 80% of the time still pays full price on allocated-resource providers, unless you pause it. Active-CPU providers (Vercel, Cloudflare) charge only memory during that wait, and Sprites pauses automatically after about 30 s idle.
- **Forced resource shapes.** On Vercel each vCPU comes with 2 GB of memory, and on Northflank cloud you pay for the smallest listed plan that fits.
- **Plan fees and concurrency caps.** E2B's per-second rate is the same as Daytona's, but 1,000 concurrent sandboxes on E2B adds $1,150/mo.
- **Session limits.** Modal sandboxes have a hard 24 h maximum lifetime. E2B Pro and Vercel Pro limit a single continuous session to 24 h, but pausing and resuming resets the clock. Always-on agents must build snapshot/restore or pause/resume logic; E2B Enterprise offers multi-day sessions, while Vercel Enterprise keeps the 24 h cap.
- **Line items beyond CPU and memory.** Metered disk (Sprites hot storage, Cloudflare, Daytona above 5 GiB) and Vercel's per-creation fee are in the scenario totals. Cloudflare's Durable Objects and Workers requests and egress are not, and several vendors don't publish egress prices at all.

Full breakdown: [comparisons/hidden-costs.md](comparisons/hidden-costs.md).

## Plans, free tiers and idle billing

<!-- BEGIN GENERATED: plans -->
| Provider | Free tier / credits | Paid entry | Max session | Idle billing |
| --- | --- | --- | --- | --- |
| [Northflank](providers/northflank.md) | Sandbox plan: 2 services, 2 jobs, 1 database; up to $20/mo of resources on Northflank Cloud | Pay-as-you-go, no plan fee | No limit | Billed while running; paused = no compute charge (volumes still billed) |
| [E2B](providers/e2b.md) | Hobby: one-time $100 credit, 1 h sessions, 10 concurrent, up to 8 vCPU / 8 GiB | Pro $150/mo + usage | Continuous runtime 1 h (Hobby) / 24 h (Pro); pausing resets it | Billed while running; paused, killed or timed out = billing stops |
| [Daytona](providers/daytona.md) | $200 free compute credit | No plan fee; limits rise with top-ups | No limit (auto-stop default 15 min; 0 = never) | Auto-stops after 15 min without API/SDK activity (default), even if processes are running; stopped = disk only |
| [Modal](providers/modal.md) | Starter: $30/mo free credits | Team $250/mo + usage ($100/mo credits) | 5 min default, up to 24 h | Billed while running; optional idle_timeout terminates |
| [Vercel Sandbox](providers/vercel.md) | Hobby: 5 h active CPU, 420 GB-hr memory, 5,000 creations/mo; 45 min sessions; 10 concurrent | Pro $20/mo (credited against usage) | 45 min (Hobby), 24 h (Pro); resets on stop/resume | Memory billed while running; CPU only when busy; stopped = snapshot storage |
| [Cloudflare Sandbox](providers/cloudflare.md) | Included in Workers Paid: 375 vCPU-min, 25 GiB-hr memory, 200 GB-hr disk/mo | Workers Paid $5/mo + usage | No published max; inactivity timeout up to 6 h | Memory/disk billed while running; CPU only when busy; stops shortly after inactivity unless an inactivity timeout (up to 6 h) is set |
| [Sprites (Fly.io)](providers/sprites.md) | $1 trial credit (7 days); Free plan $5 usage/mo once a card is added | Pay As You Go ($0/mo, up to 100 Sprites); Team $250/mo incl. $150 usage (up to 2,500 Sprites) | No limit (persistent) | Only billed while running; pauses after ~30 s idle (warm/cold not billed) |
| [Uno (overage)](providers/uno.md) | 50 cloud hours/month, 10 concurrent Instant VMs, no paid overage | Small $10/mo (Americas) includes 750 cloud hours. Overage is opt-in. | 30 days for explicit Instant VM expiry | Allocated size while running. Instant VMs expire at their TTL. |
<!-- END GENERATED: plans -->

Storage, egress, GPU, isolation technology and BYOC options are in [comparisons/pricing-comparison.md](comparisons/pricing-comparison.md).

## Estimate your own workload

**Web:** [p01--sandbox-pricing-estimator--wdgpv6bn4jz8.code.run](https://p01--sandbox-pricing-estimator--wdgpv6bn4jz8.code.run). Enter your sandbox count, runtime, size and CPU utilisation and it prices the workload on every provider, using the same data and model as the tables above. Estimates have shareable links.

**CLI:** no dependencies beyond Python 3.9+:

```bash
git clone https://github.com/northflank-examples/agent-sandbox-pricing.git
cd agent-sandbox-pricing
python3 scripts/estimate.py --sandboxes 500 --minutes 30 --vcpu 2 --memory 4 --cpu-busy 0.3 --concurrency 200
```

It prints the per-sandbox-hour price, the compute total and the cheapest published plan that fits your concurrency for every provider.

### Web estimator

The [hosted estimator](https://p01--sandbox-pricing-estimator--wdgpv6bn4jz8.code.run) is the static page in [`web/`](web/) (no build step). To run it locally:

```bash
python3 -m http.server 8000   # from the repo root, then open http://localhost:8000/web/
```

To deploy it, build the root [`Dockerfile`](Dockerfile) (nginx serving `web/` and `data/pricing.json` on port 8080), for example as a Northflank combined service. CI checks that [`web/model.js`](web/model.js) gives the same results as [`scripts/model.py`](scripts/model.py) (`python3 scripts/check_web_model.py`, needs Node.js 18+).

## FAQ

### What is the cheapest AI agent sandbox provider?

It depends on utilisation and existing subscriptions. At 2 vCPU / 4 GiB, Northflank costs $0.0667/hr with no plan fee. Cloudflare can cost less at low utilisation, before Workers and Durable Objects charges. Uno charges $0.048/hr for this size beyond a paid plan's included hours. Compare plan fees and concurrency limits alongside the [compute estimate](https://p01--sandbox-pricing-estimator--wdgpv6bn4jz8.code.run).

### How much does it cost to run 100 AI agents?

Take 100 sandboxes running for one hour at 2 vCPU / 4 GiB with the CPU 25% busy and a 10 GB disk. At list price (compute plus disk) it costs:

<!-- BEGIN GENERATED: answer:100-sandboxes -->
- Northflank: $6.67
- Uno (overage): $4.80
- Cloudflare Sandbox: $7.45
- Sprites (Fly.io): $11.36
- Vercel Sandbox: $14.88
- E2B: $16.56
- Daytona: $16.61
- Modal: $23.80
<!-- END GENERATED: answer:100-sandboxes -->

E2B and Daytona charge exactly the same for CPU and memory; the 5 cents is disk. Daytona doesn't charge for the first 5 GiB and charges $0.000108 per GiB-hour after that ([Daytona pricing](https://www.daytona.io/pricing)), so the other 5 GB × 100 sandbox-hours costs $0.05. E2B doesn't charge for disk; its pricing page lists storage as Free, 10 GiB on Hobby and 20 GiB on Pro ([E2B pricing](https://e2b.dev/pricing), Disk tab). On top of that, E2B requires its $150/mo Pro plan for 100 concurrent sandboxes. Details: [scenarios/100-sandboxes.md](scenarios/100-sandboxes.md).

### Do sandbox providers charge for idle time?

Most do, if the sandbox is still running. Northflank, E2B and Daytona bill allocated CPU and RAM for every second a sandbox runs, idle or not, and so does Modal if you set a resource request (by default Modal bills active use above a small 0.125-core / 128 MiB reservation). Vercel and Cloudflare bill memory while running but CPU only when busy. Sprites bills only actual usage and auto-pauses after about 30 s.

Paused or stopped sandboxes are generally free of compute charges on all providers but may still incur storage. Daytona auto-stops after 15 minutes without API/SDK activity by default. Cloudflare stops an instance shortly after it goes inactive unless you set an inactivity timeout (up to 6 h).

### Which providers charge for egress?

Published egress prices are:

- Northflank: $0.06/GB.
- Modal: $0.04/GiB, with 1 TiB/mo included on Starter.
- Cloudflare: $0.025/GB in NA/EU, with 1 TB included.
- Vercel: included in Pro's CDN allowance, or $0.15/GB on Enterprise.
- Sprites: not metered today.

E2B and Daytona don't publish egress pricing.

### What's the maximum sandbox session length?

- Northflank: no session limit.
- Uno Instant VMs allow an explicit expiry of up to 720 hours.
- E2B: 1 h of continuous runtime on Hobby, 24 h on Pro. Pausing resets it, and paused sandboxes are kept indefinitely.
- Vercel: 45 min per session on Hobby, 24 h on Pro. Stopping and resuming starts a new session.
- Modal: 24 h maximum lifetime. Modal recommends filesystem snapshots for longer work.
- Daytona, Cloudflare and Sprites: no published maximum.

### Is self-hosting or BYOC cheaper than a managed sandbox?

At scale it can be, because you pay your cloud provider's rates (and can use committed-use discounts or spot capacity) plus any platform fee. BYOC is offered by:

- Northflank: AWS, GCP, Azure, Oracle, CoreWeave, Nebius, Civo, or your own Kubernetes cluster. You pay your cloud provider directly, plus a management fee of $0.02083/vCPU-hour ($0 for memory, $1.00/GB VRAM per month for your own GPUs).
- E2B: Enterprise only (AWS, GCP and Azure). The Apache-2.0 runtime can also be self-hosted.
- Daytona: Enterprise only.

Self-hosting also means you operate the isolation layer (Firecracker, Kata, gVisor) yourself.

### Do any sandbox providers offer GPUs?

Yes: Northflank (L4, A100, H100, H200, B200 and RTX PRO 6000, with CPU and RAM included), Modal (standard GPU rates plus CPU/RAM) and Daytona (preemptible or on-demand H100, H200, B200 and others). E2B, Vercel, Cloudflare and Sprites list no GPU sandboxes. See the [GPU column](comparisons/pricing-comparison.md#storage-network-gpu-and-isolation).

### What isn't included in these numbers?

Free credits, plan fees (shown separately), persistent storage, snapshots, egress, regional price multipliers, enterprise discounts, and platform charges outside the sandbox itself, such as Cloudflare Workers and Durable Objects. See [methodology.md](methodology.md).

## Methodology and sources

- Rates come only from official vendor pricing pages and docs, linked from each [provider page](providers/). Anything that isn't published is marked **not published**, never assumed to be free.
- Separate CPU and RAM rates are normalised to **per vCPU-hour** and **per GiB-hour**. Pooled rates use the vendor’s unit. Modal's "physical core" is counted as 2 vCPU, as Modal itself states.
- Fixed sizes are respected: you are billed for the cheapest size the provider actually sells that fits the request.
- Scenario costs assume the sandbox runs for its full duration with the stated CPU utilisation. Active-CPU and usage-billed providers are charged CPU × utilisation. Allocated-resource providers are charged full CPU.
- Full details, including rounding and known limitations, are in [methodology.md](methodology.md).

## Repository layout

```
README.md                     ← you are here
methodology.md                how numbers are collected and calculated
providers/                    one page per provider (rates, plans, limits, sources)
comparisons/
  pricing-comparison.md       full rate, plan, storage/network/GPU tables
  billing-models.md           allocated vs active-CPU vs usage billing
  hidden-costs.md             what the per-hour rate doesn't tell you
scenarios/                    four standard workloads, priced per provider
data/pricing.json             single source of truth
scripts/estimate.py           price your own workload (CLI)
web/                          the same estimator as a web page
scripts/validate.py           checks the model against vendor-published prices
scripts/generate.py           regenerates every table from the data
```

## Contributing

Found a price change or an error? See [CONTRIBUTING.md](CONTRIBUTING.md). Edit `data/pricing.json`, run `python3 scripts/generate.py`, and open a PR with a link to the official source. Vendors are welcome to submit corrections for their own listings.

## License

Content is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): reuse it freely with attribution. Scripts are MIT. Prices are the respective vendors' and may change at any time, so always confirm on the official pricing page before buying.

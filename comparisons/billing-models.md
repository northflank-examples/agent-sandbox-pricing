# Sandbox Billing Models Explained

The providers in this comparison use five billing models. Comparing headline "per vCPU-hour" rates across them is misleading unless you know which model applies.

## 1. Allocated resources

**Providers:** Northflank, E2B, Daytona

You pay for the vCPU and memory **reserved** for the sandbox, every second it runs, whether or not the CPU is doing anything. Think of it like renting a machine by the second: the meter runs on its size, not on how hard it works.

```
cost per hour = vCPU × CPU rate + GiB × memory rate (+ disk, where metered)
```

- **Predictable:** the cost depends only on size and runtime.
- **Pays for idle:** an agent waiting 30 seconds for an LLM response pays for 30 seconds of full CPU and RAM. To avoid that, pause or stop the sandbox:
  - Daytona auto-stops after 15 minutes without API/SDK activity by default.
  - E2B can auto-pause on timeout.
  - Northflank supports pausing through its API, which stops compute charges.
- **Fixed sizes on some providers.** Northflank cloud sells fixed plans (e.g. 1 vCPU / 2 GB, 2 vCPU / 4 GB), so you pay for the smallest listed plan that fits (custom plans on request).
- **Low rates offset idle time.** Northflank's rates are low enough that a fully allocated sandbox still costs less than most active-CPU options unless utilisation is low (below about 20% against Cloudflare at 2 vCPU / 4 GiB; see the [sensitivity table](pricing-comparison.md#how-cpu-utilisation-changes-the-price)).

## 2. max(request, usage)

**Provider:** Modal

You set a CPU and memory **request** (a guaranteed minimum), and the sandbox can burst above it when the host has spare capacity. Modal bills "whichever is higher: your request or actual usage".

```
cost per hour = max(requested cores, used cores) × CPU rate + max(requested GiB, used GiB) × memory rate
```

- If you request what you need, this behaves exactly like **allocated** billing, and this comparison prices it that way.
- Modal now advises that "most workloads don't need to set a resource request for their Sandboxes": with the default 0.125-core / 128 MiB reservation you pay only for active use, which can cost much less than the figures here, at the risk of eviction when the host is busy.
- CPU is quoted per *physical core*, which Modal defines as 2 vCPU.

## 3. Active CPU + provisioned memory

**Providers:** Vercel Sandbox, Cloudflare Sandbox

**Memory** (and on Cloudflare, disk) is billed for the whole runtime. **CPU** is billed only while it is actually executing. Vercel says it outright: "Time spent waiting for I/O (such as network requests, database queries, or AI model calls) does not count toward Active CPU."

```
cost per hour = vCPU × CPU rate × utilisation + GiB × memory rate
```

- **Suits agent loops** that spend most of their time waiting on model responses.
- **Higher CPU rates** (Vercel $0.128, Cloudflare $0.072 per vCPU-hour) mean busy workloads such as builds, tests and data processing cost more than on allocated-resource providers.
- **Fixed memory ratio on Vercel:** each vCPU includes 2 GB of memory. Cloudflare publishes no ratio for Sandbox's custom instance types.

## 4. Actual usage

**Provider:** Sprites (Fly.io)

CPU is billed on cumulative CPU time measured by the kernel (`cpu.stat`), and memory on **actual memory used**, not the allocation. Sprites have a fixed 8 vCPU / 100 GB shape, but you only pay for what's consumed while the Sprite is running. Sprites pause after about 30 seconds idle (per the lifecycle docs) and then cost only storage.

- **Suits** bursty, persistent environments that sit idle most of the day.
- **Hard to predict in advance:** this comparison assumes the full stated memory is used, which is conservative.

## 5. Cloud hours

[Uno Instant VMs](../providers/uno.md) draw from a shared monthly pool. At up to one vCPU, sizes up to 256 MiB use 0.25 units and sizes above 256 through 512 MiB use 0.5 units. Larger sizes use the greater of the allocated vCPU count and memory rounded up to whole GiB. CPU utilisation does not affect that number.

The tables price all units at the optional overage rate for comparison. To find the extra charge for a billing period, multiply **only** the units above the remaining allowance by that rate. Add the subscription fee separately.

## Which model is cheapest?

| Your workload | Usually cheapest model |
| --- | --- |
| Short, CPU-heavy tasks (builds, tests, evals) | Allocated, at low rates |
| Agent loops mostly waiting on LLM calls | Active CPU, or allocated at low rates |
| Long-lived environments idle most of the day | Usage-billed, or anything with automatic pause |
| Thousands of concurrent sandboxes | Whatever has no plan fee for concurrency |

Run your own numbers in the [web estimator](https://p01--sandbox-pricing-estimator--wdgpv6bn4jz8.code.run) or with `python3 scripts/estimate.py --help`.

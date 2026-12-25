# Hidden Costs of AI Agent Sandboxes

The per-hour compute rate is usually the biggest part of a sandbox bill, but not the only part. These are the line items and constraints that most often surprise teams, with what each provider publishes. Items marked **not published** are not shown on the vendor's pricing page or docs; they may be free, quoted on request, or charged.

## 1. Idle compute

On allocated-resource providers, a sandbox that is running but waiting costs the same as one that is busy.

| Provider | What happens when the sandbox is idle |
| --- | --- |
| Northflank | Billed until paused; paused = no compute charge, volumes billed |
| E2B | Billed until paused or killed; auto-pause on timeout available |
| Daytona | Auto-stops after 15 min without API/SDK activity by default (even if processes are running); stopped = disk only |
| Modal | Billed until terminated; optional `idle_timeout`; hard 24 h maximum lifetime |
| Vercel | Memory billed until timeout (default 5 min); CPU not billed while idle |
| Cloudflare | Memory/disk billed until the instance stops (shortly after inactivity, or after an inactivity timeout of up to 6 h); CPU not billed while idle |
| Sprites | Auto-pauses after ~30 s; paused = storage only |
| Uno | Running time draws from the shared pool regardless of CPU utilisation |

## 2. Plan fees and concurrency caps

| Provider | Concurrency limit → fee |
| --- | --- |
| Northflank | No concurrency limit, no plan fee |
| E2B | 10 (Hobby, free) → 100 (Pro, $150/mo) → 600 ($650/mo) → 1,100 ($1,150/mo) → Enterprise ($2,000/mo minimum commit, 500 concurrent included) |
| Modal | 250 containers (Starter, free) → 10,000 (Team, $250/mo) |
| Vercel | 10 (Hobby) → 10,000 (Pro, $20/mo credited to usage) |
| Daytona | 10 → 100 → 250 → 500 vCPU, unlocked by a linked card + $25 top-up / $500 top-up / $2,000 top-up every 30 days (prepaid credit, not a fee) |
| Cloudflare | 15,000 concurrent vCPU per account on Workers Paid ($5/mo) |
| Sprites | 3 Sprites (Free) → 100 (Pay As You Go, no plan fee) → 2,500 (Team, $250/mo incl. $150 usage) → custom |
| Uno | 10 (Free) → 50 (Small, $10/mo in the Americas) → adjustable safety cap up to 5,000 (Plus and above) |

## 3. Session length limits

Always-on agents hit these limits first. You can work around them with pause/resume or snapshot-and-restore, but that adds engineering effort and storage costs.

- **Northflank:** no session limit; sandboxes run until you pause or delete them.
- **E2B:** 1 h (Hobby) or 24 h (Pro) of *continuous* runtime. Pausing resets the clock, and Enterprise offers multi-day sessions.
- **Vercel:** 45 min (Hobby) or 24 h (Pro and Enterprise) per session. Stopping and resuming starts a new session.
- **Modal:** 24 h maximum sandbox lifetime. Modal recommends filesystem snapshots for longer work.
- **Uno:** explicit expiry up to 720 h for Instant VMs. The guest demo expires after 30 minutes.
- **No published limit:** Daytona, Cloudflare, Sprites.

## 4. Forced resource shapes

- **Vercel:** each vCPU includes 2 GB of memory, so you can't buy less.
- **Sprites:** fixed 8 vCPU / 100 GB, billed on usage.
- **Northflank:** fixed plans on Northflank cloud (from 0.1 vCPU / 256 MB to 32 vCPU / 488 GB), billed as the smallest listed plan that fits. Custom plans are available on request, and BYOC isn't limited to the listed plans.
- **Modal:** CPU is quoted per physical core (2 vCPU), with a 0.125-core minimum.

## 5. Storage and snapshots

| Provider | Persistent storage | Snapshots |
| --- | --- | --- |
| Northflank | NVMe persistent disk $0.11657/GiB-mo | Not published |
| E2B | Included (10–20 GiB) | Not published |
| Daytona | First 5 GiB free, then ~$0.08/GiB-mo | Not published |
| Modal | Volumes $0.09/GiB-mo, 1 TiB/mo free | Not published |
| Vercel | Drives $0.05/GB-mo, plus $0.0015/GB reads and $0.004/GB writes | $0.08/GB-mo, expire after 30 days unused |
| Cloudflare | Disk billed per GB-second while running | Free during beta |
| Sprites | ~$0.50/GB-mo hot (awake), ~$0.02/GB-mo cold | Count against storage |
| Uno | No separate Instant VM disk rate published | No Instant VM backups |

## 6. Network egress

| Provider | Egress |
| --- | --- |
| Northflank | $0.06/GB |
| Modal | $0.04/GiB (1 TiB/mo included on Starter) |
| Cloudflare | $0.025/GB NA/EU (1 TB included) |
| Vercel | 20 GB/mo on Hobby; included in Pro CDN allowance; $0.15/GB Enterprise |
| Sprites | Not metered today |
| Uno | Small includes 500 GB, excess rate not published |
| E2B, Daytona | Not published |

## 7. Charges outside the sandbox

- **Cloudflare:** Durable Objects (one per sandbox), Workers requests and Workers Logs are billed on top of Containers pricing.
- **Vercel:** $0.60 per million sandbox creations.
- **Regional pricing:** Vercel rates vary by region, and Modal charges 1.15–1.75× for region selection.

## 8. Free credits expire, and some don't cover everything

- **E2B:** one-time $100 credit.
- **Daytona:** $200 credit, not usable for GPU sandboxes.
- **Sprites:** $1 trial credit (7 days), then $5/mo of usage on the Free plan once a card is added.
- **Modal:** $30/mo credit on Starter, or $100/mo on Team.
- **Cloudflare and Vercel:** included usage depends on the plan (see the [provider pages](../providers/)).

Small prototypes may cost nothing for months. Plan your production costs without the credits.

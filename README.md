# Evoxt Osaka VPS Complete Guide: Is Japan's Softbank-Routed VPS Worth It? Plans, Pricing, Benchmark Results & How to Deploy in Minutes

If you've been hunting for a Japan-based VPS with solid East Asian routing, odds are you've already typed "Osaka VPS" into Google a few times and come away mildly confused. There are a lot of options. Most of them are either overpriced, under-documented, or running on hardware that peaked sometime around 2015.

Evoxt's Osaka node keeps showing up in these conversations — and not just because it's cheap, though it is. There's actually something going on under the hood worth paying attention to. This guide covers everything: what makes the Osaka node different, who should use it, what the benchmark numbers actually look like, and how the pricing stacks up across every plan they offer.

---

## What Is Evoxt, and Why Does the Osaka Node Matter?

Evoxt is a VPS provider founded in 2020, headquartered in Malaysia. Their whole pitch is simple: high CPU clock speed at budget pricing. While most budget VPS providers are running you on processors clocked at 2.2–2.4 GHz and hoping you don't notice, Evoxt comes in with a **minimum base clock of 3.5 GHz**, with turbo frequencies that can hit 6.0 GHz. That gap is not cosmetic — it shows up in real workload performance, especially for web apps, databases, and anything single-threaded.

The Osaka node specifically sits in Evoxt's **Premium Network tier**, alongside Hong Kong and Malaysia Premium. That distinction matters: Premium Network locations use **Softbank (BBTEC) routing** on all three major Chinese carrier paths (China Telecom, China Unicom, China Mobile), which translates to meaningfully lower latency for users in East Asia compared to standard routing.

Third-party benchmarking site VPSBenchmarks has ranked Evoxt in the top 2–3 across multiple budget price categories for several years running — including "2nd Best VPS under $25" in 2025. The Osaka node in particular has drawn attention from reviewers focused on APAC connectivity.

👉 [Check out Evoxt Osaka VPS plans and deploy now](https://bit.ly/Evoxt)

---

## Evoxt Osaka VPS: Network & Routing Deep Dive

The routing situation for Evoxt Osaka is the most important thing to understand before you buy, because it determines who this product is actually for.

### Softbank Bilateral Routing (三网软银)

The Osaka node uses **Softbank (BBTEC) as both inbound and outbound routing for all three major Chinese networks** — China Telecom, China Unicom, and China Mobile. In practical terms:

- **China Telecom**: traffic goes directly to Softbank, keeping latency tight
- **China Mobile**: backbone routes directly into Softbank
- **China Unicom**: inbound direct via AS4837, outbound via Softbank

Latency benchmarks from multiple reviewers put average ping from Chinese domestic networks at **around 80–110ms**, with China Telecom typically coming in lowest at roughly 60ms. That's competitive for a Japan node and significantly better than nodes that rely on indirect routing through the US.

> **Important note (as of mid-2026)**: More recent reviews have flagged some packet loss on Telecom and Mobile paths due to upstream provider issues with the Softbank line. Evoxt's Malaysia node (CN2 + AS9929) is currently rated more stable for users prioritizing mainland China connectivity. If Japan is your specific requirement — for streaming, latency-sensitive apps, or Japanese IP needs — the Osaka node still delivers. But if China routing stability is your top priority, check the Malaysia option too.

### Streaming & Unlock Capabilities

The Osaka node's **IPv4 unlock capability is genuinely impressive**. Third-party unlock tests confirm native access to:

- ✅ Netflix (Japan region, full library)
- ✅ Disney+ (Japan)
- ✅ Amazon Prime Video (Japan)
- ✅ YouTube Premium (Japan)
- ✅ DAZN (Japan)
- ✅ ChatGPT
- ✅ Gemini
- ✅ Steam (JPY currency)

For non-residential datacenter IPs, that's an exceptional unlock profile. IPv6 is more limited — some services show inconsistent results via IPv6, but IPv4 coverage is solid.

### Network Speed Numbers

From the LetsHosting benchmark test of Evoxt's Osaka VM-2:

- Speedtest.net: **842 Mbps upload / 822 Mbps download** (7ms local latency)
- Tokyo, JP: **820 Mbps upload / 841 Mbps download** (8ms latency)
- Shanghai, CN: **806 Mbps upload / 690 Mbps download** (50ms latency)
- Hong Kong: **817 Mbps upload / 637 Mbps download** (57ms latency)
- Los Angeles, US: **732 Mbps upload / 570 Mbps download** (111ms latency)

Within the Asia-Pacific region, the numbers are strong. Cross-Pacific performance holds up reasonably well too.

---

## Disk & CPU Performance

The Osaka node runs on **AMD high-frequency CPUs with NVMe SSD storage**, and it shows in the benchmark numbers.

From real-world tests:

- **I/O speed**: Averaged around **2,023 MB/s** across three runs (peak run hit 2.6 GB/s)
- **fio disk tests** (4k block): 622 MB/s read / 624 MB/s write
- **fio disk tests** (1M block): 2.3 GB/s read / 2.46 GB/s write — effectively **4.77 GB/s combined throughput** on larger block sizes
- **Geekbench 6 (single-core)**: 1,187 on VM-2 configuration
- **UnixBench score**: 3,181 (single thread) / 4,308 (dual thread) on VM-2

The disk performance is a standout. That level of NVMe throughput at this price point is unusual, and you'll notice it in any disk-intensive workload — databases, build pipelines, container layers, log processing.

CPU is clocked at around **4.2 GHz** on the Osaka node in tested configurations (QEMU reports 4199.980 MHz), well above the baseline 3.5 GHz floor Evoxt guarantees across all nodes.

---

## All Evoxt VPS Plans: Complete Pricing Table

Evoxt uses two pricing tiers. **Standard regions** (US, UK, Canada, Germany, Poland, Amsterdam, Japan Tokyo, Malaysia Standard, Australia) get larger monthly transfer allowances. **Premium regions** (Hong Kong, Japan Osaka, Malaysia Premium) have the same price points but roughly half the monthly bandwidth allocation, reflecting higher network costs at those locations.

All plans include:
- KVM virtualization on enterprise hardware
- 1 Gbps network port
- IPv4 + IPv6 included
- Weekly automatic offsite backup (no extra charge)
- Enterprise Layer 3 firewall
- 24-hour money-back window

### Standard Region Plans

| Plan | CPU | RAM | Storage | Transfer/mo | Price |
|------|-----|-----|---------|-------------|-------|
| VM-0.5 | 1 core (up to 6.0 GHz) | 512 MB | 5 GB NVMe | 500 GB | $2.99/mo |
| VM-0.75 | 1 core (up to 6.0 GHz) | 1 GB | 10 GB NVMe | 750 GB | $4.99/mo |
| VM-1 | 1 core (up to 6.0 GHz) | 2 GB | 20 GB NVMe | 1,000 GB | $5.99/mo |
| VM-1.5 | 2 cores (up to 6.0 GHz) | 2 GB | 20 GB NVMe | 1,500 GB | $6.95/mo |
| VM-2 | 2 cores (up to 6.0 GHz) | 4 GB | 30 GB NVMe | 2,000 GB | $11.99/mo |
| VM-3 | 4 cores (up to 6.0 GHz) | 4 GB | 30 GB NVMe | 3,000 GB | $14.99/mo |
| VM-4 | 4 cores (up to 6.0 GHz) | 8 GB | 60 GB NVMe | 4,000 GB | $23.99/mo |
| VM-6 | 8 cores (up to 6.0 GHz) | 8 GB | 60 GB NVMe | 5,000 GB | $29.99/mo |
| VM-8 | 8 cores (up to 6.0 GHz) | 16 GB | 80 GB NVMe | 6,000 GB | $47.99/mo |
| VM-12 | 16 cores (up to 6.0 GHz) | 16 GB | 80 GB NVMe | 8,000 GB | $60.95/mo |
| VM-16 | 16 cores (up to 6.0 GHz) | 32 GB | 100 GB NVMe | 10 TB | $95.99/mo |

### Premium Region Plans (Osaka, Hong Kong, Malaysia Premium)

Same specs and pricing as standard — the only difference is monthly transfer is **roughly halved**. For example, VM-1 in Osaka gives you **500 GB/month** instead of 1,000 GB.

| Plan | CPU | RAM | Storage | Transfer/mo (Osaka) | Price | Get Started |
|------|-----|-----|---------|---------------------|-------|-------------|
| VM-0.5 | 1 core (up to 6.0 GHz) | 512 MB | 5 GB NVMe | ~250 GB | $2.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-0.75 | 1 core (up to 6.0 GHz) | 1 GB | 10 GB NVMe | ~375 GB | $4.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-1 | 1 core (up to 6.0 GHz) | 2 GB | 20 GB NVMe | ~500 GB | $5.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-1.5 | 2 cores (up to 6.0 GHz) | 2 GB | 20 GB NVMe | ~750 GB | $6.95/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-2 | 2 cores (up to 6.0 GHz) | 4 GB | 30 GB NVMe | ~1,000 GB | $11.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-3 | 4 cores (up to 6.0 GHz) | 4 GB | 30 GB NVMe | ~1,500 GB | $14.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-4 | 4 cores (up to 6.0 GHz) | 8 GB | 60 GB NVMe | ~2,000 GB | $23.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-6 | 8 cores (up to 6.0 GHz) | 8 GB | 60 GB NVMe | ~2,500 GB | $29.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-8 | 8 cores (up to 6.0 GHz) | 16 GB | 80 GB NVMe | ~3,000 GB | $47.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-12 | 16 cores (up to 6.0 GHz) | 16 GB | 80 GB NVMe | ~4,000 GB | $60.95/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-16 | 16 cores (up to 6.0 GHz) | 32 GB | 100 GB NVMe | ~5 TB | $95.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |

For most users considering the Osaka node for Japanese IP coverage, streaming, or low-latency East Asia serving, the **VM-2 (2 cores / 4 GB RAM / 30 GB NVMe / $11.99/mo)** is the sweet spot — it's what most independent reviewers tested, and the performance-to-price ratio at that tier is hard to argue with.

---

## Discount Codes: The 40% Recurring Deal

Before you finalize anything, the promo code situation is worth knowing about. Evoxt has a **40% recurring discount** available via codes that have been verified across multiple sources:

- **`EVOXT595`** — 40% off recurring on VM-1 and above
- **`BHW595`** — same deal, alternate code

"Recurring" here means the discount applies every billing cycle, not just the first month. That's genuinely unusual in hosting, where most codes are one-shot first-month discounts.

Applied to the VM-1 at Osaka ($5.99/mo), you're looking at roughly **$3.59/month** for 1 core, 2 GB RAM, 20 GB NVMe, 500 GB transfer, Softbank routing, and weekly backups. At that price, the Osaka node becomes a very low-risk way to get a Japanese IP.

The VM-0.5 plan at $2.99/mo is **not eligible** for the percentage discount, but it's already the entry-level price.

👉 [Apply your promo code at checkout on Evoxt](https://bit.ly/Evoxt)

---

## Who Should Pick Evoxt Osaka VPS?

**Good fit:**

- Developers or businesses that need a **Japanese IP address** for services, API access, or compliance reasons
- Anyone targeting **Japanese streaming content** — Netflix Japan, Disney+ Japan, DAZN, YouTube Premium Japan — the IPv4 unlock profile on Osaka is excellent
- Applications where **single-core CPU performance** matters (web serving, databases, WordPress, PHP apps)
- Users in East Asia (Taiwan, Korea, Southeast Asia) who want low-latency Japan connectivity
- Budget-conscious deployments where you want solid hardware without paying Tokyo-tier prices

**Less ideal:**

- Users in mainland China who need **maximum stability** above all else — as of mid-2026, the Osaka Softbank line has seen intermittent packet loss on some Chinese ISP paths; the Malaysia Premium node is currently rated more consistently stable for that use case
- Workloads requiring massive parallelism (ML training, render farms) — those benefit more from core count than clock speed
- Anyone who needs **dedicated server hardware outside Malaysia** — Evoxt's dedicated server offering is still limited geographically

---

## How to Deploy an Evoxt Osaka VPS: Step-by-Step

1. **Create an account** — Go to Evoxt and register. The control panel supports English and Chinese.

2. **Click "Deploy a Virtual Machine"** — from the dashboard.

3. **Select the Osaka node** — look for "Osaka, JP" in the location picker. It'll be listed under the Premium Network locations.

4. **Choose your plan** — VM-1 or VM-2 covers most use cases. If you're running something lightweight (a bot, a small proxy, a test environment), VM-0.5 works fine.

5. **Select your OS** — Linux options (Debian, Ubuntu, CentOS, Rocky, AlmaLinux, Fedora) and Windows Server are both available at no extra license cost.

6. **Apply your promo code at checkout** — Paste `EVOXT595` or `BHW595` into the promotional code field and hit Apply before completing payment.

7. **Deploy** — VMs are typically live within a few minutes.

The control panel includes one-click installs for WordPress (LiteSpeed), Docker, cPanel, CyberPanel, GitLab, Nextcloud, Minecraft, and others — so you can go from a fresh VM to a running application fast.

👉 [Start your Evoxt Osaka VPS deployment](https://bit.ly/Evoxt)

---

## What's Included (Beyond the Spec Sheet)

A few things that are worth calling out because they're not universal in budget hosting:

**Weekly automatic offsite backups** — included on every plan, including the $2.99 entry tier. Not an upsell. Your VM data is backed up weekly and stored offsite.

**IPv4 and IPv6 both included** — no extra charge. Some providers still nickel-and-dime on IPv6 in 2026.

**Windows VPS at no additional licensing cost** — Windows Server runs on any Evoxt plan at the same price as Linux. If you've priced Windows VPS elsewhere recently, you know that's usually an extra $10–20/month in licensing fees. Evoxt absorbs that cost.

**1 Gbps network port** — all plans, including entry-level, are on gigabit connections.

**Enterprise Layer 3 firewall** — built in, configurable from the dashboard, no additional cost.

**Transparent pricing** — the price listed is the price you pay. No bandwidth overage fees, no CPU burst charges. If Evoxt advertises $2.99/mo, you pay $2.99/mo.

---

## A Realistic Look at the Downsides

**Support response times can be slow.** Ticket-based support sometimes takes 4–8 hours during busy periods. Discord and Telegram tend to get faster responses — worth knowing if you're on a time-sensitive deployment.

**Osaka Softbank stability as of 2026.** Recent reviews note intermittent packet loss affecting some mainland China paths due to upstream issues with the Softbank line. This appears to be an ongoing situation as of early-to-mid 2026. If China routing reliability is critical, monitor the situation or consider their Malaysia Premium node as an alternative.

**Younger company.** Founded in 2020 means under 6 years of operating history. The performance track record is well-documented, but it's a different risk profile than a 10+ year old provider.

---

## Evoxt Osaka vs. Tokyo: Which Japan Node to Choose?

A common question: Evoxt has **two Japan nodes** — Tokyo and Osaka. Which one?

- **Osaka (Premium Network)**: Softbank bilateral routing, better for East Asia / China connectivity, slightly lower bandwidth caps, same pricing
- **Tokyo (Standard Network)**: Standard routing, higher monthly transfer caps, same specs and pricing

If you need a Japanese IP and your traffic is primarily to/from East Asia or mainland China: **Osaka**.

If you're serving global traffic and want higher bandwidth headroom at the same price: **Tokyo**.

Both nodes run on the same AMD high-frequency hardware with NVMe storage. The routing is the meaningful differentiator.

---

## Final Take

The Evoxt Osaka VPS is a straightforward product with a clear value proposition: **high-frequency CPU performance, Softbank-optimized East Asia routing, and streaming unlock capability at budget VPS pricing**.

The VM-2 at $11.99/mo is where the best cost-performance balance lives for the Osaka node — 2 cores, 4 GB RAM, 30 GB NVMe, ~1 TB transfer, and that Geekbench single-core score of 1,187 is legitimate. With the 40% recurring discount applied via `EVOXT595`, you're looking at roughly $7.20/month for a Japanese VPS that can natively unlock Netflix Japan and handle moderate production workloads.

For streamers, developers with East Asia users, or anyone who just needs a reliable Japan IP without paying ¥3,000+ a month for the privilege — it's worth a serious look.

👉 [View all Evoxt plans and deploy your Osaka VPS](https://bit.ly/Evoxt)

---

*Promo codes `EVOXT595` and `BHW595` apply a 40% recurring discount on VM-1 plans and above. The VM-0.5 entry plan at $2.99/mo is not eligible for the percentage discount. Bandwidth caps for Osaka (Premium Network) are approximately half of Standard region caps at the same plan tier.*

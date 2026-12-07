# VMRack CN2 GIA review: is the three-network route real, which tier has it, and what happens when you ask for a refund? (All three tiers, the full plan list, and the clauses that decide the purchase)

CN2 GIA, AS9929 and CMIN2 are all real at VMRack, on one tier out of three. That tier is called **Premium**. The 2 vCPU / 2 GB machine a third-party reviewer benchmarked on 28 October 2026 was billed at **$13/month** with a 500 Mbps port and 1 TB of monthly traffic, and the configurator has also quoted a 1 core / 1 GB entry at **$11.50/month**. The two tiers sitting next to Premium on the same page, Platinum and Global BGP, are not that route, and one of them has been tested returning over Unicom 4837 no matter which Chinese carrier was used.

Below is what the tiers actually are, what the plans cost as of late November 2026, how the line performed in independent testing versus VMRack's own numbers, and the refund and SLA clauses that decide whether this is a box you can put anything important on.

> **Quick pick:** most readers want the Premium tier at 2 vCPU / 2 GB. Depending on location and disk, tracked pricing ran **$9.99/month** (LAX-DC2, 20 GB) to **$13.99/month** (LAX-DC1, 40 GB) on 24 November 2026. Skip Platinum and Global BGP unless you want a plain US box for non-China traffic.
>
> 👉 [See the current Premium 2 vCPU / 2 GB configuration](https://www.vmrack.net?ref_code=5whBVvrNuhh)

## The three tiers, and the one that matches the marketing

VMRack sells bandwidth classes, not a single product line. The Premium class is `L3` in the SKU codes and “三网精品” in the Chinese configurator, and its carriers are named per operator: China Telecom on **CN2 GIA (AS4809)**, China Unicom on **AS9929 (CUII)**, China Mobile on **CMIN2**. Platinum is `L2`, advertised as 163 / 10099 / CMI. A first-hand test of that class found return traffic going over **Unicom 4837 regardless of which carrier was tested**, which makes it a China-adjacent product rather than a cheaper copy of Premium. Global BGP is `L1`, with no China optimisation at all.

The reviewer who ran those tests put it bluntly: only the L3 class is worth buying for route quality, L2 and L1 are landing boxes, and direct connectivity to mainland China on L1 is a struggle. VMRack's own marketing copy leads with CN2 GIA, CUII and CMIN2, a description that is accurate for one class out of three.

| Tier | What the route actually is | Verified example | Price | Link |
| --- | --- | --- | --- | --- |
| **Premium** (`L3`) | CN2 GIA + AS9929 + CMIN2, per-carrier optimisation | 2 vCPU / 2 GB / 40 GB NVMe, LAX-DC1 | **$13.99/mo** | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| **Premium** (`L3`) | Same three carriers | 2 vCPU / 2 GB / 20 GB NVMe, LAX-DC2 | **$9.99/mo** | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| **Platinum** (`L2`) | 163 / 10099 / CMI as advertised; tested return over Unicom 4837 | 2 vCPU / 2 GB / 30 GB NVMe, LAX-DC2 | **$7.88/mo** | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| **Global BGP** (`L1`) | Standard international BGP, no China optimisation | 2 vCPU / 4 GB / 60 GB NVMe, LAX-DC1 | **$5.66/mo** | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |

Bare metal runs on the same three bandwidth classes and starts at **$860.00**.

## Full plan list as tracked on 24 November 2026

VMRack does not publish a stable price table. The configurator reprices as you change options, and on 27 September 2026 the same entry selection moved from **$11.50 to $6.50** between two reads minutes apart. Treat the list below as a snapshot, not a contract, and confirm the number on the order page before you pay.

| Plan | vCPU / RAM | Storage | Route | Price | Link |
| --- | --- | --- | --- | --- | --- |
| L1.VPS.2C4G.Base (DC1) | 2 / 4 GB | 60 GB | Global BGP | $5.66/mo | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L1.VPS.DC2.2C2G.Base | 2 / 2 GB | 20 GB | Global BGP | $6.66/mo | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L2.VPS.DC2.2C2G.Base | 2 / 2 GB | 30 GB | Platinum | $7.88/mo | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L2.VPS.2C4G.Base (DC1) | 2 / 4 GB | 60 GB | Platinum | $8.88/mo | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L1.VPS.4C4G.Plus (DC1) | 4 / 4 GB | 80 GB | Global BGP | $9.66/mo | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L3.VPS.DC2.2C2G.Base | 2 / 2 GB | 20 GB | Premium | $9.99/mo | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L1.VPS.DC2.2C2G.Plus | 2 / 2 GB | 30 GB | Global BGP | $12.66/mo | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L2.VPS.4C4G.Plus (DC1) | 4 / 4 GB | 80 GB | Platinum | $12.88/mo | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L2.VPS.DC2.2C2G.Plus | 2 / 2 GB | 30 GB | Platinum | $12.88/mo | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L3.VPS.2C2G.Base (DC1) | 2 / 2 GB | 40 GB | Premium | $13.99/mo | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L1.VPS.4C8G.Plus (DC1) | 4 / 8 GB | 100 GB | Global BGP | $16.66/mo | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L3.VPS.2C4G.Base (DC1) | 2 / 4 GB | 60 GB | Premium | $19.99/mo | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L2.VPS.4C8G.Plus (DC1) | 4 / 8 GB | 100 GB | Platinum | $20.88/mo | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L3.VPS.DC2.2C2G.Plus | 2 / 2 GB | 30 GB | Premium | $23.99/mo | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L1.VPS.DC2.2C4G.Pro | 2 / 4 GB | 40 GB | Global BGP | $25.66/mo | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L2.VPS.DC2.2C4G.Pro | 2 / 4 GB | 40 GB | Platinum | $25.88/mo | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L1.BVPS.DC1.2C2G.Base | 2 / 2 GB | 20 GB | Global BGP, unmetered 100 Mbps | $36.00/mo | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L1.BVPS.DC2.2C2G.Base | 2 / 2 GB | 20 GB | Global BGP, unmetered 100 Mbps | $36.00/mo | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L3.VPS.DC2.2C4G.Pro | 2 / 4 GB | 40 GB | Premium | $36.99/mo | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L3.VPS.4C4G.Plus (DC1) | 4 / 4 GB | 80 GB | Premium | $49.99/mo | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |

DC1 and DC2 are two Los Angeles locations, and the same name can cost more in one than the other. The 1 core / 1 GB entry that showed up at $11.50 in September and October does not appear in the November snapshot at all, which tells you how much weight to put on any single quoted number, including the ones above.

## The route names check out. The speed depends on you

VMRack's own tests, published 29 April and 2 June 2026, put the Premium line at **130–160 ms** throughout the 20:00–23:00 peak window, against ordinary lines that climb from 160 ms to over 300 ms. On packet loss, one article says “strictly under 1%”, another reports **0%** for the same test window, and a third says loss is “typically controlled below 1%”. Those are the vendor's numbers and they do not quite agree with each other.

The independent test run on 28 October 2026 is the one to plan around. Its return-route trace did show CN2 Backbone for Telecom, AS9929 and CNC Backbone for Unicom and CMIN2 for Mobile, so the carriers are genuine. Its measured latency to nearby Chinese nodes was **267–350 ms**, with download speeds from about **5 Mbps to 165 Mbps** depending on the test point. The reviewer's own warning was that you cannot assume everywhere is fast just because the route name is right.

That gap is normal for a premium route: the carrier label describes which backbone your traffic uses, while the number you see depends on your city, your ISP, the direction of the transfer and the hour. The practical move is to buy the smallest Premium plan, run your own ping and traceroute from the networks you actually serve, and decide inside the first three days. VMRack's review of its own product recommends exactly that: verify the route and the traffic accounting early.

## Hardware: the CPU is the strong part, disk and bandwidth are ordinary

Two independent sets of benchmarks describe different hardware. The October test found an **Intel Xeon (Skylake)** at 2.49 GHz, 2 vCPU, KVM, sysbench single-core **688.60** and multi-core **1345.70**, memory bandwidth roughly 9.46–11.72 GB/s, and 4K random read/write around 25.5k IOPS each. A separate review recorded **AMD EPYC-Rome** with Geekbench 5 single-core of **1011** and **1308** across two runs, and **1245** on the Premium class, plus fio 4K read at 122 MB/s. Both descriptions conclude the same thing: the CPU is the standout, disk throughput and international bandwidth are ordinary.

So a specific benchmark from a blog is not a guarantee for your machine. What you can rely on is the rough class of performance: fine for a low-traffic WordPress site, a small database, a build box or a proxy, not fine for anything that needs sustained disk throughput.

The IP is the other reason people come here. The October test found native US unlocks on **Netflix (US library), Disney+, Amazon Prime Video, YouTube (LAX), TikTok, Spotify, ChatGPT, Gemini and Prime**, with a low fraud score on Scamalytics. Note what that is and is not: a clean native US address, not a residential IP. If your use case is account operations or a streaming matrix, a clean native address removes one class of problem, not all of them, and VMRack's terms explicitly say IPs are not guaranteed to unlock streaming services.

👉 [Price a Premium build in the configurator](https://www.vmrack.net?ref_code=5whBVvrNuhh)

## The paperwork is where this purchase is actually decided

Three clauses matter more than any benchmark.

**Money does not come back as money.** All payments are non-refundable, and refunds are issued only as a non-withdrawable account balance. The published terms are specific: full credit within 3 days if you have used no more than 10 GB of transfer, partial credit up to day 7 based on remaining time or remaining transfer, whichever is lower, with payment-gateway fees deducted and a cap of three refunds per product series. “Poor network quality” and “suffering a DDoS attack” are named exclusions. Budget the payment as spent.

**Disputing a charge costs $40 an hour.** A payment dispute closes the account, and handling time is billed back in 15-minute increments at **$40/hour**, with service restored only after that is settled.

**The 99% SLA excludes most of what breaks a small VPS.** Credits are half a month below 99%, a full month below 95% and two months below 90%, which is a real table rather than a marketing number. The exclusions are wide: scheduled and emergency maintenance, your own software, configuration or data, resource limits, security incidents including DDoS against your VPS, VMRack's own traffic filtering, rate limiting, null-routing and blackholing, upstream provider failures, and any IP blocked or filtered by a government or third party. The SLA text says outright that DDoS filtering is not part of an SLA plan. Claims need logs or monitoring evidence within **3 days**, or the credit is waived.

There is also a billing precedent. On 1 December 2025 VMRack apologised in a community thread for pushing bidirectional billing to production without full testing, which counted uploads and downloads against the same quota and effectively halved usable traffic on metered plans. Affected plans got double traffic, an extra 30% for December, coupons and a renewal promise. The vendor owned the mistake publicly, which is worth something, and the episode also proves the traffic figure in your plan is a number the vendor can change mid-contract.

On identity: the company describes itself as founded in Los Angeles in 2014, while the `vmrack.net` domain was registered on **30 June 2025**, and the “30,000+ customers” and “150,000+ active servers” figures on the site have no independent confirmation. Neither fact stops the server from working. Both are relevant if you are deciding how much of your production to move.

👉 [Check the plan list and the terms before you pay](https://www.vmrack.net?ref_code=5whBVvrNuhh)

## Who this fits, and who should walk away

The 2 GB / 20 GB shape sets the ceiling. A Debian image with Nginx, PHP, MariaDB and a low-traffic WordPress install fits comfortably. Panels, logs, backups and a couple of Docker images will crowd a 20 GB disk, and the reviewer who tested it called the storage tight for exactly that reason. Keep important data somewhere else.

Good fits: a Los Angeles box where China return quality matters, a personal blog or small brochure site, a dev or staging environment, and native-US-IP work such as streaming or account operations. Also anyone comfortable running their own server, because support is ticket-based and scored 3 out of 5 in the same review that gave the product 4.5 for features, for an overall **3.8**.

Bad fits: high-concurrency sites, anyone who needs cash back rather than account credit, anyone who needs DDoS protection inside an SLA, and any production workload that cannot tolerate a provider changing metering terms. The October reviewer's own advice was to watch the machine over time, keep backups and have a migration path ready before putting anything critical on it.

## How it compares on the numbers

| Provider | What you get | Price | Refund and policy notes |
| --- | --- | --- | --- |
| VMRack Premium | CN2 GIA + AS9929 + CMIN2, 2 vCPU / 2 GB | $9.99–$13.99/mo | Credit-only refunds, 99% SLA excluding DDoS, $40/h dispute fee |
| DMIT | CN2 GIA entry | $10.90/mo | Published 99% SLA with credit table, 3-day full and 30-day partial refunds, written IP replacement policy |
| VMISS | CN2 GIA + AS9929 + CMIN2 on one box | from CAD 5.00/mo | Lower monthly commitment for the same carrier set |
| LightLayer | 100–200 Mbps unmetered, Global class | $24.99/year | Bandwidth per dollar rather than China routing |
| RackNerd | Entry annual VPS | $21.99/year | Cheapest annual outlay |
| HostDare | Promo annual VPS | $19.49/year | Cheapest annual outlay on promo |

Read that table for what it is. If a usable refund and a written SLA are the deciding factors, DMIT's terms are the ones to compare against, at a slightly higher monthly entry. If you want the same three carriers for less per month, VMISS prices that combination lower. VMRack's case is the Los Angeles footprint, the native IP behaviour and a 2-core Premium box in the low teens. The reviewer who tested it also said plainly that it cannot be called a complete replacement for BandwagonHost, which remains the expensive long-term default for people with strict route requirements.

## Which plan to order

- **You just need one working CN2 GIA return path to test:** Premium 2 vCPU / 2 GB at **$9.99/month** on LAX-DC2 with 20 GB, and run your own traces for three days.
- **You are hosting a low-traffic WordPress site or a small service:** the same Premium class with more disk, **$13.99/month** for 40 GB on LAX-DC1, so logs and backups are not fighting for space.
- **You need more than 2 GB of RAM:** Premium 2 vCPU / 4 GB at **$19.99/month** before you look at Platinum, because Platinum's tested return path goes over Unicom 4837.
- **You want an annual box for non-China traffic:** Global BGP is cheaper, but pay for it expecting no China optimisation whatsoever.
- **You need withdrawable refunds or DDoS cover inside an SLA:** this provider is the wrong shape for that requirement, whatever the route diagram says.

Two things to confirm on the order page before you pay. First, that the plan name contains the Premium or `L3` class, not Platinum, `L2`, or Global BGP. Second, that you know how traffic is counted in both directions, since that is the item VMRack has already changed once on live plans.

👉 [Start from the Premium tier and confirm the current price](https://www.vmrack.net?ref_code=5whBVvrNuhh)

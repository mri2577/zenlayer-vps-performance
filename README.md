# Zenlayer VPS Review: How Fast Is the Network, What Does $33/Month Buy, and Which Defaults Should You Change First?

A hands-on Frankfurt test of Zenlayer Elastic Compute (2 vCPU, 4 GB RAM, 50 GB Standard NVMe) scored 4.1/5. Provisioning took 39 seconds, downloads ran at 1.5–1.8 Gbit/s, and the disk stopped at exactly 1,248 IOPS because that 50 GB volume is capped at 1,250. The build lists at **$33/month before outbound traffic**, and the identical instance in Jakarta, Mumbai or Riyadh pays 2.4 to 4.9 times more per GB for egress than it does in Frankfurt.

Those four numbers answer most of the buying decision. What follows is the verified pricing, the measured results, the disk wall you have to plan around, and the four default settings I would change before putting anything real on the box.

> **Quick pick:** Zenlayer is worth the trouble when your users sit somewhere like Jakarta, Manila, Mumbai, Riyadh or Bogotá and you want a VM there without a hyperscaler contract. The cheapest published build (1 vCPU, 1 GB, 20 GB NVMe, one IPv4) lists at $15.50/month; the 2 vCPU / 4 GB build with a 50 GB disk lists at $33/month in Frankfurt. Neither includes traffic.
> 👉 [Check current per-region pricing and open a pay-as-you-go instance](https://console.zenlayer.com/referral?referralCode=yCQu4S3U)

## Zenlayer VPS pricing: what the console actually quotes

Elastic Compute is pay-as-you-go with no upfront payment. Usage is metered per second and settled hourly, and vCPU, memory, system disk, public IPv4 and outbound traffic each carry a separate line on the invoice. The monthly number in the console is an estimate at 720 hours of continuous use, not a subscription price.

Here are the price points I could verify against Zenlayer's own pages and the independent test build:

| Verified build | What's included | List price | Notes | Order |
| --- | --- | --- | --- | --- |
| 1 vCPU / 1 GB | 20 GB NVMe system disk, 1 dedicated IPv4 | $15.50/mo | Cheapest published entry point; egress extra | [Open this size](https://console.zenlayer.com/referral?referralCode=yCQu4S3U) |
| 2 vCPU / 4 GB | 20 GB system disk, 1 IPv4 | from $30/mo (vendor headline) | Moves with region and disk size | [Check the current quote](https://console.zenlayer.com/referral?referralCode=yCQu4S3U) |
| 2 vCPU / 4 GB (z2a.cpu.2), Frankfurt | 50 GB Standard NVMe, 1 Premium BGP IPv4 | $33/mo | The configuration that was benchmarked | [Price this build](https://console.zenlayer.com/referral?referralCode=yCQu4S3U) |

Zenlayer's own Elastic Compute page advertises "from $30/month" for a 2 vCPU / 4 GB machine with disk and IPv4 included. The Frankfurt build priced in the independent test came to $33, so treat the headline as a floor rather than a quote.

Two things the table cannot show. First, the catalog goes well above these sizes, up to 64 vCPU and 16 data disks, and those tiers are configured in the console calculator rather than published as a fixed plan list. Second, promos rotate by region and by signup path, so the number you see at checkout is the only one that binds. Bare metal and GPU are separate product lines billed as monthly subscriptions, prepaid by the term. A 4-core / 16 GB bare metal build lists at $232/month, and it does not stop billing when you release it the way an on-demand VM does.

The region count is 23 self-serve locations, which is the reason most people end up reading about this provider at all. Jakarta, Manila, Mumbai, Riyadh and Bogotá are all on the self-serve list. Zenlayer's marketing also cites 50+ countries and hundreds of edge nodes; those figures change between pages and none of them are independently verified, so weigh the 23 you can actually deploy into.

## Performance: what one Frankfurt instance did

Network and CPU are the strong parts. Disk is not.

| Area | Measured result | Reading |
| --- | --- | --- |
| Provisioning | 39 seconds from Confirm Order to first SSH (20 seconds in a second test) | Faster than most |
| Network | 1.5–1.8 Gbit/s download, 3 ms to Frankfurt servers | Close to the 2 Gbit/s instance limit |
| CPU | AMD EPYC Rome, 576 events/s single thread, two threads at almost exactly 2x | Both cores usable, no shared-CPU throttling |
| RAM | 4,570 MiB/s | Fine |
| Web server | 9,327 static requests/s via Apache | Strong |
| Disk | 1,248 IOPS, 581 µs latency | Exactly at the configured cap |

WordPress results were split the same way. A clean install scored 100 on mobile and 100 on desktop in PageSpeed Insights. A WooCommerce store with 1,000 products scored 83 mobile and 92 desktop, which the tester attributed to the theme's oversized images rather than the server. With a page cache, time to first byte landed around 120 ms. Without any cache, the shop homepage generated in under 0.4 seconds off seven database queries, with Redis hitting its cache 95% of the time.

Load testing with k6 at up to 100 concurrent visitors held up: roughly one second average response and practically no errors with everything uncached, then 95% of requests under 0.5 s TTFB across a ten-minute run once page cache and Redis were on. The Hosting Benchmark Tool gave the machine 6.7 and 6.8 out of 10, and the weakest single test was a large database import.

On method: the tester ran two levels, a clean default-theme WordPress with no caching, then a Kadence plus WooCommerce build with WP Fastest Cache and Redis, using Hosting Benchmark Tool, Query Monitor, Speedtest Pro and k6. Zenlayer supplied test credit for that review and the published links were affiliate links, so read the 4.1/5 as one person's instrumented opinion rather than a lab certification. One practical note from that test worth stealing: `speedtest-cli` picked a server 9,000 km away by default and produced nonsense until a nearby node was selected manually.

## The 1,250 IOPS ceiling is the part to plan around

The 50 GB Standard NVMe volume shows an upper limit of **1,250 IOPS and 107 MiB/s** in the console. fio measured 1,248 IOPS with 581 µs of latency. That latency is not slow media, it is roughly 64 concurrent requests queueing behind a hard rate limit.

Both disk types, Basic NVMe and Standard NVMe, are network storage with fixed IOPS and throughput ceilings. Standard can burst for 20 seconds, and that burst is off by default. Snapshots and custom images work on either.

The practical consequence: size the disk by IOPS, not by gigabytes. A cached website will never notice, which is why the PageSpeed scores look clean. A write-heavy database, a bulk import, a backup job moving thousands of small files, or a busy WooCommerce admin will hit the ceiling first and blame everything except the disk. If your workload is one of those, buy a larger volume for the IOPS it unlocks before you buy more vCPU.

👉 [See what a larger volume costs on the current price sheet](https://console.zenlayer.com/referral?referralCode=yCQu4S3U)

## Four default settings to change before you deploy

**1. The default security group allows all inbound ports.** Set your own rules before the instance is reachable. This is the one default that can cost you a weekend.

**2. IPv6 is missing from the default Frankfurt subnet.** Zenlayer documents IPv6 as available where the subnet supports it; in the tested Frankfurt subnet it could not be selected at all. If IPv6 is a requirement, confirm it per region before ordering.

**3. Linux images ship with `mitigations=off`.** CPU side-channel mitigations are disabled at the kernel level for performance. On shared infrastructure you should at least know that, and one kernel parameter turns it back on.

**4. Outbound port 25 does not work.** A reviewer in February 2026 reported being asked by support to deploy servers and submit IPs for review, then told afterward that external port 25 access is never supported, with a refund refused because the machines had been used. That is one user's account, not a published policy, so treat it as a question to settle with support in writing before you buy if you plan to send mail from the box.

## The monthly bill: $33 plus traffic, and traffic depends on the map

Outbound traffic is where the geography shows up in your invoice.

| Region group | Per GB | 1 TB/month |
| --- | --- | --- |
| Frankfurt, Amsterdam, Marseille, Washington, Miami, Dallas, Los Angeles | $0.007 | $7 |
| Mexico City | $0.008 | $8 |
| Singapore, Hong Kong, Jakarta, Kuala Lumpur, Ho Chi Minh City, Hanoi, Manila, Istanbul, São Paulo, Bogotá, Santiago, Buenos Aires, Lima | $0.017 | $17 |
| Mumbai | $0.027 | $27 |
| Riyadh | $0.034 | $34 |

Run the arithmetic on the $33 Frankfurt build:

- 100 GB out per month: $33 + $0.70 = **$33.70**
- 1 TB out per month: $33 + $7 = **$40**
- 4 TB out per month: $33 + $28 = **$61**

Now move that same instance to Singapore and push 1 TB: $50. Mumbai: $60. Riyadh: $67. The cheap regions cost $0.007/GB; the emerging markets that make Zenlayer interesting cost 2.4x, 3.9x and 4.9x that. Pick the region by where your users are, then check the egress price before you commit, because a $17 difference per TB compounds fast on a media or API workload.

You can also buy bandwidth as a flat-rate commitment with an optional cap instead of paying per GB. For steady, predictable egress that is usually the better shape; for spiky traffic, metered is safer.

## Who should use Zenlayer, and who should not

Use it if your latency problem is geographic. A VM in Jakarta or Bogotá with 3 ms to the local market and a private backbone between regions solves something a Frankfurt-only provider cannot, and the per-second billing means a two-hour test costs cents.

Skip it if your workload is disk-bound. Heavy writes, large imports, dense small-file operations and busy shop backends will spend their time in the IOPS queue. Skip it too if you need outbound email, or if you want a fixed monthly price with a free trial attached.

Billing risk splits cleanly by model. Prepaid credit is non-refundable under Zenlayer's terms, and there is a forum account of a customer failing to get a refund on a prepaid Hong Kong VM. Pay-as-you-go avoids that entirely: delete the instance and the meter stops. Elastic Compute has no cancellation fee, which is not true of the prepaid bare metal line.

The SLA reads 99.9% monthly uptime with service credits starting at 10% of the monthly fee, counting only outages of 5 minutes or longer and excluding maintenance windows. Zenlayer's Elastic Compute product page separately advertises a 99.975% monthly availability commitment, so confirm which figure your contract references. Support is ticketed through the console, staffed 24/7 for urgent and high priority, with a 30-minute first-response target in the SLA; one independent test measured a 17-minute technical reply.

## Reputation: small samples, mixed signals

Every public sample here is too small to generalize from, and the numbers should be read as anecdotes with counts attached.

- **A consumer review site:** 2.7/5 from 7 reviews, only 1 in the last 12 months. Three negative (the port 25 refund, a bare metal listing advertising 10 Gbps that measured 100 Mbps, and a BGP incident where a partner's prefix was advertised upstream), three positive (Frankfurt VMs for gaming, Saudi VMs for Palworld with low latency, general speed and support praise). The bandwidth and BGP complaints concern bare metal and network products, not Elastic Compute.
- **A cloud marketplace listing** for Zenlayer's Global Accelerator: 4.6/5 from 10 reviews, 1 from a verified marketplace customer and 9 imported from another review platform. Comments focus on responsive architecture support.
- **An independent review site** states plainly that it does not have enough data for a full evaluation, while its user-submitted reviews skew positive. One of them, an AI gateway team, reports migrating off AWS in mid-2026 for direct HTTPS access from mainland China without a VPN and no unplanned downtime since.
- **A second reviewer** scored the platform 4.8/5 across performance, network and support, and discloses its own referral link. The instrumented test behind the 4.1/5 used a different method. Do not average the two; they measure different things.

## Before you order

Three rules cover most cases.

- **Users in one emerging market, small footprint:** the 1 vCPU / 1 GB build at $15.50/month is enough to test latency from Jakarta or Bogotá, and pay-as-you-go means you can walk away after a week.
- **A real site or API with moderate traffic:** the 2 vCPU / 4 GB build at $33/month in Frankfurt, with the disk sized up if you write heavily, and a flat-rate bandwidth commitment once egress stabilizes.
- **Anything disk-bound or mail-sending:** plan the volume by IOPS first, and settle the port 25 question with support before you pay.

Two things to confirm on the order screen, not in a review: the egress price for the exact region you picked, and the IOPS ceiling attached to the disk size you selected. Those two numbers decide whether the cheap-looking monthly figure survives contact with production.

👉 [Check today's per-region prices and spin up an instance](https://console.zenlayer.com/referral?referralCode=yCQu4S3U)

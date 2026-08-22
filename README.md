# DigitalOcean Basic Droplet Complete Guide: How Much Does a Basic Droplet Cost? Which Plan Should You Pick? Is the $4 Droplet Worth It for Low-Traffic Sites? (With Full Plan Pricing and Setup Walkthrough)

If you've ever typed "cheap VPS for my blog" or "small cloud server for a side project" into a search box, you've almost certainly landed on a DigitalOcean Basic Droplet at some point. It's the server that quietly powers a ridiculous amount of the indie web — personal sites, hobby APIs, staging environments, Discord bots, the kind of stuff that doesn't need a Kubernetes cluster but does need a real Linux box you control.

This guide is about exactly that: the DigitalOcean Basic Droplet. What it is, what each tier costs, what you can realistically run on it, where it falls short, and how to set one up without overpaying. No marketing fluff, no "cloud-native synergy" — just the stuff you'd want a friend who's been running DO servers for years to tell you before you clicked "Create."

## What a Basic Droplet Actually Is

A Basic Droplet is DigitalOcean's entry-level Linux virtual machine. "Droplet" is just DO's brand name for a VPS — same idea, friendlier name. The defining trait of the Basic tier is that it uses **shared CPU**: the vCPUs assigned to your VM sit on hyper-threads that may also serve other customers' Droplets on the same physical host. When your workload is light, the hypervisor lets you burst onto idle cycles. When the host is busy, you might get fractions of a thread instead of a whole one.

That trade-off is the whole point. Shared CPU is cheap, and for workloads that mostly idle along with occasional spikes — a blog, a forum, a dev box, a small database — it's the most efficient use of silicon you can buy. DigitalOcean's own docs spell out the canonical use cases: low-traffic web servers, blogs, discussion forums, content management systems, small databases, dev/test servers, microservices, and repository hosting. If your app "would underuse dedicated threads," Basic is what you want.

If your app instead needs guaranteed, sustained CPU — video encoding, game servers, CI runners, anything where a CPU stall means a user notices — you want a dedicated-CPU tier (CPU-Optimized, General Purpose, Memory-Optimized, Storage-Optimized). We'll touch on that distinction later because it's the single most common reason people get burned on Basic.

## The Full Basic Droplet Lineup: Every Plan, Side by Side

DigitalOcean lists seven Basic Droplet configurations on their pricing page. Nothing is hidden in a "contact us" tab — these are the plans, full stop. Prices below are the monthly cap; effective January 1, 2026, billing is per-second with a 60-second (or $0.01) minimum, so short-lived workloads cost far less than the monthly figure.

| Plan | vCPU | Memory | Transfer | SSD | $/hr | $/mo | Get it |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Nano | 1 | 512 MiB | 500 GiB | 10 GiB | $0.00595 | $4.00 | [Start with the $4 Droplet](https://bit.ly/DigitaLocean) |
| Small | 1 | 1 GiB | 1,000 GiB | 25 GiB | $0.00893 | $6.00 | [Get the $6 Droplet](https://bit.ly/DigitaLocean) |
| Medium | 1 | 2 GiB | 2,000 GiB | 50 GiB | $0.01786 | $12.00 | [Choose the $12 Droplet](https://bit.ly/DigitaLocean) |
| Medium 2-vCPU | 2 | 2 GiB | 3,000 GiB | 60 GiB | $0.02679 | $18.00 | [Pick the $18 Droplet](https://bit.ly/DigitaLocean) |
| Large | 2 | 4 GiB | 4,000 GiB | 80 GiB | $0.03571 | $24.00 | [Go with the $24 Droplet](https://bit.ly/DigitaLocean) |
| XLarge | 4 | 8 GiB | 5,000 GiB | 160 GiB | $0.07143 | $48.00 | [Select the $48 Droplet](https://bit.ly/DigitaLocean) |
| 2XLarge | 8 | 16 GiB | 6,000 GiB | 320 GiB | $0.14286 | $96.00 | [Take the $96 Droplet](https://bit.ly/DigitaLocean) |

A few things worth pointing out before you scroll past the table:

- **Transfer is outbound only, and it's pooled.** Inbound is always free. Outbound allowance scales with plan size, and if you run multiple Droplets, their transfer allowances pool together — handy if one server is chatty and another is quiet.
- **The 512 MiB plan is a real plan, not a teaser.** $4 a month, 10 GiB of SSD, 500 GiB of transfer. It's enough for a static site, a tiny cron job, a Tailscale exit node, or a status page. It is *not* enough for a WordPress site with plugins. Pick your poison.
- **The jump from 1 vCPU to 2 vCPUs happens at $18.** If you've been on the $12 plan and you're hitting load average spikes, the $18 plan is usually the cheapest fix — you double your CPU threads for $6 more, before you start throwing RAM at the problem.
- **Backups cost extra.** Weekly backups add 20% to the Droplet price, daily backups add 30%. There's also a usage-based backup option starting at $0.01/GiB/month with custom retention. Snapshots are billed at $0.06/GB/month. None of this is included by default — it's the "unmanaged" part of "unmanaged VPS."

## Reading the Pricing: Per-Second Billing and the Monthly Cap

The per-second billing change that took effect January 1, 2026 is genuinely useful and slightly underhyped. The way it works: you're billed for the seconds a Droplet exists and is powered on, with a 60-second minimum per charge event. There's a monthly cap equal to the listed monthly price, so you can never pay more than $4 / $6 / $12 / etc. for a given plan in a calendar month, no matter how many seconds that month contains.

Where this actually matters: batch jobs, CI test runners, ephemeral scratch servers, anything you spin up for an hour and tear down. A $24 Droplet running for 90 minutes costs roughly $0.05 instead of $24. A short-lived test matrix that used to cost a week of unused monthly billing now costs cents. The catch: storage and snapshots keep accruing while a Droplet is powered off, so "shut it down" isn't "free." To stop paying entirely you have to destroy the Droplet (and decide whether to keep its snapshot).

## What You Can Actually Run on a Basic Droplet

The marketing language says "bursty applications that can handle variable levels of CPU." That's accurate but abstract. Here's the concrete version, drawn from what people actually report running:

- **The $4 / 512 MiB plan.** Static site generators (Hugo, Astro, Eleventy) served via Caddy or Nginx. A Tailscale or WireGuard node. A tiny cron-driven scraper. A webhook receiver that talks to a managed database somewhere else. Not WordPress, not Ghost, not anything with a PHP-FPM pool and a database on the same box.
- **The $6 / 1 GiB plan.** A small WordPress site with caching, a low-traffic Ghost blog, a single-container app, a Discord or Slack bot, a small Postgres instance for a hobby project. This is the plan most people mean when they say "a $5 DO Droplet" — historically it *was* $5, now it's $6 with more transfer.
- **The $12 / 2 GiB plan.** The sweet spot for a single site that does something. WordPress with WooCommerce and a couple of plugins, a Django or Rails app with a modest database, a Node service with PM2, a small Mastodon or Pleroma instance. Reddit users repeatedly report a $12-ish Droplet comfortably handling a few thousand daily visitors on a cached WordPress setup.
- **The $24 / 2 vCPU / 4 GiB plan.** This is the plan DigitalOcean themselves use as the headline comparison against AWS and Azure — they publish a chart showing this configuration at $24, versus $30.37 on AWS and Azure before bandwidth, and over $340 once you factor in comparable transfer costs on those providers. It's the first plan where you have a second CPU thread, which matters for anything that benefits from parallelism (a web server plus a background worker, for example).
- **The $48 and $96 plans.** Real production workloads for a small business. Multiple sites behind a reverse proxy, a moderate-traffic e-commerce store, a SaaS MVP with a few hundred users. At this point you should be asking whether you've outgrown Basic entirely and should be on a General Purpose Droplet with dedicated CPU — more on that below.

## The Noisy Neighbor Question, Answered Honestly

This is the question that comes up in every Basic Droplet thread on r/digital_ocean, so let's deal with it directly. Shared CPU means your vCPU can be scheduled on a hyper-thread that another customer's Droplet is also using. If that neighbor pins the thread, you can experience steal time — your process is ready to run, but the physical core is busy with someone else's work.

Does it happen? Yes. Is it catastrophic? Almost never, in practice. A recent thread on the DigitalOcean subreddit asked exactly this — a user with a small blog getting ~500 visitors/month on a $12 Droplet. The consensus from long-time users: technically possible, practically a non-issue at that scale. One user reported ten years of running a multi-Droplet HA setup and never hitting a noisy-neighbor problem. Another reported occasional load-average spikes from 0.5 to 10 — real, but rare. DigitalOcean does internal monitoring and throttles or isolates abusive workloads, which is why most people never feel it.

The honest summary: if you're running a low-traffic site, a dev box, or anything where a 200ms latency blip is invisible, Basic is fine. If you're running a production API with a p99 latency SLO, or a game server where a CPU stall means players rubber-band, the few extra dollars for a CPU-Optimized Droplet are worth it. You're paying for *predictability*, not raw speed.

> "If you're running something mission-critical, it's worth paying a bit more for a dedicated CPU Droplet just to avoid surprises." — a sentiment echoed by nearly every experienced DO user in the subreddit threads.

## Regular vs Premium CPUs: A Quick Note

Basic Droplets come in two CPU flavors that the pricing table above doesn't show separately. **Regular CPU** Droplets run on a mix of older Intel Xeon Scalable and AMD EPYC processors with regular SSDs. **Premium CPU** Droplets are guaranteed to use one of the latest two CPU generations and ship with NVMe SSDs, which deliver materially faster disk I/O for transaction-heavy workloads.

Premium variants cost a little more — for example, a Basic Premium AMD 1 GiB / 1 vCPU plan is around $7/month versus $6 for the Regular equivalent, and the Premium Intel 4 GiB / 2 vCPU plan runs about $32 versus $24 for Regular. For most low-traffic use cases the Regular plan is plenty. For in-memory caches, databases with high write rates, or anything where disk latency shows up in your page load time, Premium AMD is the better-value upgrade path within the Basic family.

## How Basic Droplets Compare to the Obvious Alternatives

Three comparisons come up over and over, and they're worth knowing before you commit.

**DigitalOcean Basic vs AWS Lightsail.** Lightsail is AWS's "easy VPS" product and the closest direct competitor. On raw specs for the price, DO tends to win on transfer — a Basic Droplet includes 500 GiB of outbound at the $4 tier and scales up to 6,000 GiB at the top, while Lightsail's included transfer tops out at a few TB at the high end and starts at just 100 GiB on small plans. DO's control panel is also widely regarded as more developer-friendly, and the community tutorial library is genuinely huge. Lightsail wins if you're already in the AWS ecosystem and want VPC peering with your other AWS resources.

**DigitalOcean Basic vs Hetzner Cloud.** Hetzner is the price leader, full stop. A Hetzner CPX22 (2 vCPU / 4 GiB) costs roughly €7.99/month — about $9.49 — versus $24 for the equivalent DO Basic Droplet. If pure price-performance is your only criterion, Hetzner wins. Where DO still holds ground: datacenter coverage in regions Hetzner doesn't serve well (notably multiple US metros, Bangalore, Singapore, Toronto), a more polished UI, the one-click app marketplace, and the depth of community documentation. For a hobbyist in Europe running a personal project, Hetzner is hard to beat. For a US-based small business that wants a Singapore presence for APAC customers, DO's footprint matters.

**DigitalOcean Basic vs DigitalOcean General Purpose.** This is the comparison people skip and shouldn't. General Purpose Droplets start at $63/month for 2 vCPU / 8 GiB with dedicated CPU and a 4:1 memory-to-CPU ratio. If you're eyeing the $48 Basic plan and your workload is consistently CPU-bound, you're often better off jumping to General Purpose — you get guaranteed CPU threads and better memory performance for not much more money. The rule of thumb: if you're hitting the top of a Basic plan's CPU most of the time, move up a tier family, not just a size.

## Setting Up Your First Basic Droplet

The setup flow is genuinely fast — under a minute from "Create" to "SSH in." Here's the path most people take for a typical web project.

1. **Sign up through a referral link.** New accounts created through referral links have historically received a generous credit to test the platform — typically around $200 in account credit valid for 60 days, applied automatically with no promo code to fiddle with. (Offers change over time, so confirm the current deal when you sign up.) That credit is enough to run even the $96 Droplet for two months without spending a cent of your own money. You'll need to add a card or PayPal for identity verification, but you're not charged until the credit runs out or expires. 👉 [Grab the signup credit here](https://bit.ly/DigitaLocean).

2. **Pick an image.** Either a clean Linux distro (Ubuntu LTS is the default and the most documented, but Debian, Fedora, CentOS-stream are all there) or a 1-Click App from the marketplace — LAMP, LEMP, Docker, WordPress, Ghost, Django, Rails, Node, PostgreSQL, Redis, and dozens more. The 1-Clicks save you maybe 20 minutes of apt-installing and are maintained by DO.

3. **Pick the plan.** This is where you match the table above to your workload. For a first WordPress site on a personal domain, $6 or $12 is the default. For a Docker host running a couple of small containers, $12. For a static site or a Tailscale node, $4.

4. **Pick a datacenter.** Choose the one closest to your users. DO runs 14 regions across North America (NYC, San Francisco, Toronto, Atlanta, Kansas City, Richmond), Europe (Amsterdam, London, Frankfurt), and APAC (Bangalore, Singapore, Sydney). Latency matters more than you think for first-byte time.

5. **Authentication.** Use SSH keys, not passwords. Upload your public key during creation and you'll never have to deal with a root password email.

6. **Click Create.** Provisioning takes about 45 seconds per VPSBenchmarks' measurements. You'll get a public IPv4 immediately. SSH in, run `apt update && apt upgrade`, install Fail2ban and UFW, set up a non-root user, and you're done. The whole hardening sequence is documented step by step in DO's "Recommended Droplet Setup" guide.

For WordPress specifically, the 1-Click WordPress image gets you a working site in under five minutes; you then add your domain in the DNS panel, point the nameservers, install an SSL cert via Certbot, and you're live. The whole flow from "I have a domain" to "I have a HTTPS WordPress site on a $6 Droplet" is realistically a 20-minute job for someone who's done it before, an evening for someone who hasn't.

## The Bandwidth and Storage Picture

Bandwidth is where DigitalOcean quietly beats most competitors on small plans. The 500 GiB outbound allowance on the $4 tier is dramatically more than AWS Lightsail's 100 GiB at a comparable price point, and the pool-across-Droplets behavior means a chatty server can borrow from a quiet one. Overage pricing is a flat $0.01/GB — predictable, no tiered surprises.

Storage-wise, every Droplet includes local SSD (or NVMe on Premium plans). If you need more, you attach Block Storage Volumes at $0.10/GB/month — these are encrypted at rest, replicated, and resizable live. For object storage (backups, media, large static assets), Spaces starts at $5/month for 250 GiB with 1 TiB of transfer, CDN included. The pattern: keep hot data on the Droplet's local disk, push everything else to Volumes or Spaces.

## Who Should NOT Use a Basic Droplet

Worth being explicit about the cases where Basic is the wrong answer:

- **Production workloads with strict latency SLOs.** Shared CPU means variable performance. If you've promised a customer a p99 response time, you need dedicated CPU.
- **CPU-bound batch processing.** Video encoding, large compilations, ML inference on CPU. You'll get better throughput per dollar from CPU-Optimized.
- **Large in-memory databases.** Once you're past 16 GiB of working set, you're in Memory-Optimized territory — Basic's largest plan tops out at 16 GiB and it's shared CPU underneath.
- **Anything requiring DDoS protection at the network edge.** DO doesn't include it; they recommend Cloudflare in front. If you're a frequent attack target, factor that into your architecture.
- **Teams that need a managed control panel.** DO is unmanaged — you're root, you're responsible. If you want a cPanel-style UI on top, look at Cloudways (which runs on top of DO Droplets) or a managed VPS provider.

## The Verdict on the Basic Droplet

The DigitalOcean Basic Droplet is the cheapest, simplest way to get a real Linux server with a public IP, full root, and predictable billing. The $4 plan is genuinely useful for tiny workloads. The $6 to $24 range is where most personal and small-business sites live comfortably. The $48 to $96 range is fine but starts to overlap with General Purpose, which is usually the better call for production CPU-bound work.

The case for choosing DO over the alternatives isn't usually raw price — Hetzner wins that. It's the combination of global datacenter coverage, the cleanest control panel in the entry-level cloud space, a one-click app library that actually saves time, a community tutorial archive that's the closest thing the indie web has to canonical documentation, and per-second billing with a monthly cap that makes experimentation nearly free. Add the signup credit and your first two months of running a $12 Droplet cost you nothing.

If you've been on the fence, the lowest-risk way to find out is to spin up a $6 Droplet with the WordPress 1-Click, point a throwaway domain at it, and see how it feels. You'll know within an hour whether the DO workflow clicks for you, and you'll have spent roughly a cent in compute. 👉 [Start here with the referral credit](https://bit.ly/DigitaLocean).

## Frequently Asked Questions

**Is the $4 Droplet enough for WordPress?** Technically yes, practically no. WordPress with a couple of plugins and a database on the same box wants at least 1 GiB of RAM, ideally 2 GiB. The $4 plan is best for static sites, bots, and tiny services.

**How is the Basic Droplet billed?** Per second, with a 60-second (or $0.01) minimum, and a monthly cap equal to the listed monthly price. You never pay more than the monthly figure for a Droplet that runs the whole month, and you pay fractions of it for short-lived runs.

**Can I upgrade a Basic Droplet later?** Yes. You can resize to a larger Basic plan, or resize across plan families — for example, from Basic to General Purpose or CPU-Optimized. Powering off, resizing, and powering on takes a couple of minutes.

**Does each Droplet come with a dedicated IP?** Yes, every Droplet gets its own public IPv4. You can also assign Floating IPs for high availability.

**What's the uptime guarantee?** 99.99% SLA, with financial compensation if DO dips below it.

**What operating systems are supported?** Ubuntu, Debian, Fedora, CentOS Stream, and a marketplace of 1-Click app images including Docker, WordPress, LAMP, LEMP, Node, Django, Rails, Ghost, and more.

**Where are the datacenters?** NYC, San Francisco, Toronto, Atlanta, Kansas City, Richmond, Amsterdam, London, Frankfurt, Bangalore, Singapore, Sydney — 14 regions across three continents.

**Is there a free trial?** New accounts created through referral links have historically received a large credit (commonly around $200) valid for 60 days, applied automatically. You add a payment method for verification but aren't charged until the credit is exhausted or expires. Current offer details vary, so confirm at signup. 👉 [Claim the signup credit](https://bit.ly/DigitaLocean).

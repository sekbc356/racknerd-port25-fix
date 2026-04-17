# RackNerd Port 25: Open by Default, Clean IPs, From $11.29/Year

If you've spent any time shopping around for a VPS to run your own mail server, you've probably run into the same wall: *port 25 is blocked.* DigitalOcean blocks it. Vultr blocks it by default. Linode used to be fine but now requires approval. And most budget hosts? They just quietly firewall SMTP outbound and hope you don't notice until you've already paid.

This is the article for people who are done with that nonsense — specifically, for people who want to know whether **RackNerd port 25** is actually open, and whether the VPS is worth building an email server on.

Short answer: yes, port 25 is open by default on RackNerd. They don't block it, they don't charge extra for it, and their support team has confirmed this in tickets and public forums multiple times. The longer answer involves understanding *what kind of user you are*, because a VPS for email isn't one-size-fits-all.

---

## Why Port 25 Matters More Than People Realize

Port 25 is the original SMTP port — the one mail servers use to talk to each other. When a hosting provider blocks it, you can't send email directly from your server to other mail servers. You'd be forced to relay through a third-party service like SendGrid or Mailgun, which adds cost, limits control, and creates a dependency.

For most cloud providers, the logic for blocking port 25 is simple: spam. Shared IP pools get abused by bad actors, and the easiest fix is to just shut the port down entirely. The side effect is that legitimate users building mail servers for transactional emails, cold outreach, or self-hosted company email get caught in the crossfire.

RackNerd took a different approach. They leave port 25 open by default and rely on abuse monitoring and IP reputation management to deal with bad actors after the fact — rather than penalizing everyone upfront.

That's either a feature or a risk depending on how you look at it. For people who know what they're doing with a mail server, it's a feature. For people who just want something simple, it means you need to be responsible about how you use it.

---

## Different People, Different Needs: Who Should Use RackNerd for Email?

This is where it gets interesting. "I want to run an email server" means very different things depending on who's asking.

---

### User Type 1: The Solo Developer or Personal Project

**The scenario**: You want to self-host your own email — maybe you're running a personal domain, a small app that sends transactional notifications, or you just like owning your infrastructure. You're not sending mass emails, just regular traffic for one domain.

**What you need**: A VPS that doesn't block port 25, has a clean IP (not pre-blacklisted), supports rDNS configuration, and costs less than your morning coffee per month.

**How RackNerd fits**: This is arguably the perfect use case. The **1 GB KVM VPS at $11.29/year** (👉 [Order the 1 GB plan](https://my.racknerd.com/aff.php?aff=16470&pid=903)) runs Mail-in-a-Box or iRedMail without breaking a sweat. Port 25 is open. You request rDNS via support ticket and they update it within 24 hours. The IP comes clean — worth verifying on MXToolbox immediately after provisioning, but most users report zero blacklists out of the box.

The catch for this user type is IPv6, which you want for modern email deliverability (especially to Gmail). RackNerd currently offers free IPv6 only in their **Los Angeles** and **France** locations, so if email deliverability is important to you, pick one of those two data centers.

**Recommended plan**: 1 GB or 2 GB KVM, Los Angeles or France datacenter.

---

### User Type 2: The Small Business or Startup

**The scenario**: You run a company with 5–20 employees, you're sending automated emails from your CRM or app, and maybe running cold outreach campaigns for your sales team. You don't want to depend on managed email services that charge per-email at scale.

**What you need**: More reliable RAM (at least 2–4 GB), enough bandwidth for meaningful volume, good IP reputation, and PTR record support. You'll likely be running something like mailcow, Postal, or CyberPanel with full email stack.

**How RackNerd fits**: The **2 GB plan at $18.29/year** (👉 [Order the 2 GB plan](https://my.racknerd.com/aff.php?aff=16470&pid=904)) is a reasonable starting point, but for a real production mail server handling company email and outreach, the **3.5 GB "Most Popular" plan at $32.49/year** (👉 [Order the 3.5 GB plan](https://my.racknerd.com/aff.php?aff=16470&pid=905)) is the sweet spot. Two vCPUs, 65 GB storage, and 7 TB monthly transfer. That handles a Postfix + Dovecot setup with CyberPanel at comfortable headroom.

One practical note: if you're doing cold email outreach, you need to warm up the IP before sending at volume. A fresh IP — even a clean one — will land in spam if you just blast 10,000 emails on day one. Use a warmup service for the first 2–4 weeks. This is true with any provider.

The RackNerd port 25 advantage here is that you're *actually sending from your own IP* rather than a shared relay pool. When your IP builds a good reputation, it stays good. You control it.

**Recommended plan**: 3.5 GB KVM ($32.49/year), with Los Angeles or France for IPv6.

---

### User Type 3: The Email Power User or Agency

**The scenario**: You're managing email infrastructure for multiple clients, running a high-volume sending operation, or building a SaaS product that needs to send email at scale. You need more resources, potentially multiple IPs, and consistent uptime.

**What you need**: Dedicated resources (not shared), more RAM and storage, ideally multiple IP addresses for IP rotation or client separation, and infrastructure that won't flinch at sustained SMTP load.

**How RackNerd fits**: At this tier, you're looking at either the **4 GB or 6 GB KVM VPS plans**, or stepping up to one of RackNerd's **dedicated servers**. The 4 GB plan at $43.88/year (👉 [Order the 4 GB plan](https://my.racknerd.com/aff.php?aff=16470&pid=906)) gives you 3 vCPUs and 105 GB storage — enough to run a proper multi-domain mail server with spam filtering and webmail. The 6 GB plan at $59.99/year (👉 [Order the 6 GB plan](https://my.racknerd.com/aff.php?aff=16470&pid=907)) adds another 35 GB of storage and bumps transfer to 12 TB monthly.

For agencies managing email infrastructure for multiple clients who each need a clean, dedicated IP environment, the **dedicated server options** are worth considering. The entry-level Intel Xeon E3-1240 V3 at $64.95/month (👉 [Order the dedicated E3](https://my.racknerd.com/aff.php?aff=16470&pid=908)) comes with 32 GB RAM, 1Gbps unmetered bandwidth, and a /28 IP block — that's 13 usable IPs. For an email operation, having multiple IPs for rotation is genuinely useful.

**Recommended plan**: 6 GB KVM for a single high-volume setup, or the Dedicated E3 / Ryzen 7600 if you're managing multi-tenant email infrastructure.

---

## Full Plan Comparison Table

Here's the complete current RackNerd lineup, with plan specs and direct purchase links:

| Plan | RAM | vCPU | Storage | Bandwidth | Price | Buy |
|---|---|---|---|---|---|---|
| KVM VPS 1 GB | 1 GB | 1 core | 24 GB SSD | 2 TB/mo | $11.29/yr |  [Order Now](https://my.racknerd.com/aff.php?aff=16470&pid=903) |
| KVM VPS 2 GB | 2 GB | 1 core | 40 GB SSD | 3.5 TB/mo | $18.29/yr |  [Order Now](https://my.racknerd.com/aff.php?aff=16470&pid=904) |
| KVM VPS 3.5 GB ⭐ | 3.5 GB | 2 cores | 65 GB SSD | 7 TB/mo | $32.49/yr |  [Order Now](https://my.racknerd.com/aff.php?aff=16470&pid=905) |
| KVM VPS 4 GB | 4 GB | 3 cores | 105 GB SSD | 9 TB/mo | $43.88/yr |  [Order Now](https://my.racknerd.com/aff.php?aff=16470&pid=906) |
| KVM VPS 6 GB | 6 GB | 4 cores | 140 GB SSD | 12 TB/mo | $59.99/yr |  [Order Now](https://my.racknerd.com/aff.php?aff=16470&pid=907) |
| Dedicated: Intel Xeon E3-1240 V3 | 32 GB | 4c/8t | 1 TB SSD + 3 TB HDD | Unmetered 1Gbps | $64.95/mo |  [Order Now](https://my.racknerd.com/aff.php?aff=16470&pid=908) |
| Dedicated: AMD Ryzen 7600 | 64 GB | 6c/12t | 1 TB NVMe | Unmetered 1Gbps | $109.95/mo |  [Order Now](https://my.racknerd.com/aff.php?aff=16470&pid=909) |
| Dedicated: Dual Xeon E5-2683 v4 | 256 GB | 32c/64t | 2x 2 TB SSD | Unmetered 1Gbps | $209.00/mo |  [Order Now](https://my.racknerd.com/aff.php?aff=16470&pid=910) |

All KVM VPS plans include: 1 Gbps network port, full root access, 1 dedicated IPv4, KVM/SolusVM control panel, DDoS protection, RAID-10 SSD storage, and 24/7 support. Every plan is instantly provisioned — you get your credentials within minutes of ordering.

---

## What You Actually Need to Set Up Email on RackNerd

Here's a quick practical checklist, because the VPS is just the starting point:

**Step 1 — Pick the right datacenter.** For email, Los Angeles or France are the top choices because they support free IPv6 (up to 100 addresses via support ticket). IPv6 matters for Gmail deliverability.

**Step 2 — Check your IP reputation immediately.** Run your assigned IPv4 through MXToolbox Blacklist Check before you do anything else. Most users report clean IPs, but this takes 30 seconds and saves headaches later.

**Step 3 — Set up rDNS.** Open a support ticket asking for your rDNS (reverse DNS / PTR record) to be set to your mail server's hostname. RackNerd typically responds in under 10 minutes and the change propagates within 24 hours. This is non-negotiable for email deliverability.

**Step 4 — Install your mail software.** Popular options that work well on RackNerd: Mail-in-a-Box (simplest, self-contained), mailcow (Docker-based, feature-rich), iRedMail, or CyberPanel with the email stack enabled.

**Step 5 — Configure DNS.** You need SPF, DKIM, and DMARC records at minimum. Most modern mail server software generates these for you — you just have to add them at your DNS provider (Cloudflare works well here).

**Step 6 — Warm up before sending volume.** Even with a clean IP, send gradually at first. Start with 50–100 emails per day and build up over 2–4 weeks before attempting high-volume campaigns.

---

## Promo Codes Worth Knowing

RackNerd runs recurring promo codes that stack on top of their already-low pricing:

- **INTENSEINVESTOR** — 30% recurring discount on KVM VPS plans (applies to both monthly and annual billing, valid for the lifetime of the service)
- **DRWOOKIEE** — Another 30% recurring discount on monthly and yearly VPS plans
- **15OFFDEDI** — 15% off dedicated servers for the lifetime of service
- **WIN-30OFF** — 30% off Windows VPS plans

One code per order. Apply at checkout and verify the discount appears before completing payment. The "recurring" part is the unusual thing — most hosting promos are first-bill-only. These keep applying on renewal.

👉 [Browse all current RackNerd plans and apply your promo code here](https://my.racknerd.com/aff.php?aff=16470)

---

## The Honest Take

RackNerd with port 25 open is genuinely useful for anyone who wants to run their own mail server without fighting their hosting provider. The combination of open SMTP, rDNS support, clean IPs, and prices that start under $12 per year is rare. Most providers at this price point either block the port or have IP pools so abused that email deliverability is a coin flip.

The things to go in clear-eyed about: this is unmanaged infrastructure, so you're responsible for your server's configuration and security. If it gets compromised and starts sending spam, RackNerd will null-route it — same as any other provider would. That's not a criticism, that's just how unmanaged VPS works everywhere.

For solo developers, small businesses, and email power users who know what they're doing, RackNerd is one of the most sensible choices in the market for self-hosted email. The port 25 situation is settled, the pricing is hard to argue with, and the infrastructure is solid enough that the community has been renewing for years.

Pick your plan, pick France or Los Angeles if you want IPv6, and open that support ticket for rDNS on day one.

👉 [Get started with RackNerd — New Year 2026 pricing from $11.29/year](https://my.racknerd.com/aff.php?aff=16470&pid=903)

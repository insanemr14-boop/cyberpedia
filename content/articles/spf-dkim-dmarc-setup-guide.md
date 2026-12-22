---
title: 'SPF, DKIM and DMARC Explained: How to Set Them Up and Stop Email Spoofing'
slug: 'spf-dkim-dmarc-setup-guide'
excerpt: 'Anyone can send an email that claims to come from your domain unless you publish SPF, DKIM and DMARC. What each record does, example DNS records, and a safe path from monitoring to p=reject.'
description: 'A practical guide to SPF, DKIM and DMARC: what each one checks, how to write the DNS records, how to read DMARC reports and how to move safely from p=none to quarantine and reject.'
seoTitle: 'SPF, DKIM and DMARC Setup Guide: Stop Email Spoofing'
seoDescription: 'How SPF, DKIM and DMARC work together, example DNS records, common mistakes such as the SPF 10-lookup limit, and a step-by-step rollout to DMARC p=reject.'
author: 'editorial-team'
category: 'network-security'
type: 'guide'
tags: ['email-security', 'spf', 'dkim', 'dmarc', 'phishing', 'dns']
publishDate: 2026-12-22
featured: false
draft: false
faq:
  - question: 'What is the difference between SPF, DKIM and DMARC?'
    answer: 'SPF lists the servers allowed to send mail for your domain. DKIM adds a cryptographic signature that proves a message was not altered and was signed by a key published in your DNS. DMARC ties the two to the address the recipient actually sees in the From line, tells receivers what to do when checks fail, and sends you reports.'
  - question: 'Do I need all three?'
    answer: 'Yes. SPF and DKIM on their own do not stop someone forging the visible From address, because neither has to match it. DMARC adds that alignment check and the enforcement policy. Google and Yahoo also require SPF, DKIM and a DMARC record from senders of large volumes of mail.'
  - question: 'Will DMARC p=reject block my real emails?'
    answer: 'It can, if a legitimate service sends mail as your domain without aligned SPF or DKIM. That is why you start at p=none, read the reports for a few weeks, fix every legitimate sender, then move to quarantine and finally reject.'
  - question: 'What is the SPF 10 DNS lookup limit?'
    answer: 'The SPF standard (RFC 7208) limits evaluation to 10 DNS lookups, counting include, a, mx, ptr, exists and redirect. If your record needs more, SPF returns a permanent error and can fail. Remove unused includes or rely on DKIM alignment for some services.'
heroImage: "/images/articles/spf-dkim-dmarc-setup-guide-hero.jpg"
heroAlt: "SPF, DKIM and DMARC setup guide: header illustration"
---

**SPF, DKIM and DMARC** are three DNS records that let receiving mail servers check whether an email that claims to be from your domain really is. **SPF** lists which servers may send for you, **DKIM** signs each message with a key published in your DNS, and **DMARC** checks that at least one of them matches the visible **From** address and tells receivers to **monitor, quarantine or reject** mail that fails. Without all three, anyone can send convincing phishing as your domain.

![In this article: Why email spoofing works; SPF; DKIM; DMARC; Rollout from p=none to p=reject; Reading reports; Common mistakes](/images/articles/spf-dkim-dmarc-setup-guide-outline.webp)

## Why can attackers send email "from" your domain?

Email was designed without sender verification. The address in the **From** line is just text the sending server writes, much like the return address on a paper envelope. Business email compromise and invoice fraud often rely on exactly this: a message that appears to come from your finance team or your CEO.

The three standards close that gap:

| Record | Standard | Question it answers |
| --- | --- | --- |
| SPF | [RFC 7208](https://datatracker.ietf.org/doc/html/rfc7208) | Is this server allowed to send mail for this domain? |
| DKIM | [RFC 6376](https://datatracker.ietf.org/doc/html/rfc6376) | Was this message signed by the domain, and is it unchanged? |
| DMARC | [RFC 7489](https://datatracker.ietf.org/doc/html/rfc7489) | Does SPF or DKIM match the visible From domain, and what should happen if not? |

Large mailbox providers now expect them. Google's [email sender guidelines](https://support.google.com/a/answer/81126) require SPF and DKIM for all senders to Gmail, and a DMARC record for anyone sending more than 5,000 messages a day to Gmail accounts.

## How does SPF work?

SPF is a single TXT record on your domain listing the servers and services allowed to send for it. A typical record looks like this:

```
example.com.  TXT  "v=spf1 include:_spf.google.com include:sendgrid.net ip4:203.0.113.10 -all"
```

- `include:` pulls in a provider's list of servers (your email host, newsletter tool, CRM).
- `ip4:` / `ip6:` lists your own sending servers.
- `-all` means "everything else fails". `~all` (softfail) is a gentler option while you are still finding senders.

Two rules trip people up:

1. **Only one SPF record per domain.** Two `v=spf1` records cause a permanent error. Merge them.
2. **The 10-lookup limit.** Each `include`, `a`, `mx`, `ptr`, `exists` and `redirect` costs DNS lookups, and nested includes count too. Over 10 and SPF fails. Remove services you no longer use.

SPF checks the hidden **envelope sender** (Return-Path), not the From line the reader sees, and it often breaks when mail is forwarded. That is why it is not enough on its own.

## How does DKIM work?

With DKIM, your sending service signs each message with a private key. The matching public key is published in DNS under a **selector**:

```
s1._domainkey.example.com.  TXT  "v=DKIM1; k=rsa; p=MIIBIjANBgkqh..."
```

The receiver reads the `d=` domain and selector from the message's DKIM-Signature header, fetches the public key and verifies the signature. A valid signature proves the message was signed by that domain and that the signed headers and body were not changed in transit.

Practical points:

- **Enable DKIM in every service that sends as your domain**: your mailbox provider, marketing platform, helpdesk and billing system. Each gives you its own selector record to publish.
- **Use 2048-bit RSA keys** where the provider allows it.
- **Sign with your own domain**, not the provider's default domain, or DMARC alignment will fail.
- DKIM usually **survives forwarding**, which makes it the more reliable half for DMARC.

## How does DMARC work?

DMARC is a TXT record at `_dmarc.yourdomain`:

```
_dmarc.example.com.  TXT  "v=DMARC1; p=none; rua=mailto:dmarc-reports@example.com; adkim=r; aspf=r"
```

A message **passes DMARC** if either SPF or DKIM passes **and** that passing domain **aligns** with the domain in the visible From address. Relaxed alignment (`r`, the default) accepts subdomains of the same organisational domain; strict (`s`) needs an exact match.

The policy tag `p=` tells receivers what to do with failures:

- `p=none`: deliver as normal, just report. Use it to learn.
- `p=quarantine`: treat as suspicious, usually the spam folder.
- `p=reject`: refuse the message. This is the goal.

`rua=` is where daily aggregate reports are sent. `pct=` lets you apply the policy to a percentage of failing mail while you ramp up, and `sp=` sets a policy for subdomains.

## How do you roll out DMARC safely?

Going straight to `p=reject` can block your own invoices or newsletters. Use a staged rollout:

1. **Inventory senders.** List every system that sends mail as your domain: mailbox provider, website forms, CRM, marketing, helpdesk, payroll, monitoring alerts.
2. **Publish SPF** covering them, ending in `~all` for now.
3. **Turn on DKIM** with your own domain in each service.
4. **Publish DMARC at `p=none`** with a `rua` address, and collect reports for two to four weeks.
5. **Fix every legitimate source** that fails alignment, using the reports.
6. **Move to `p=quarantine`**, optionally with `pct=25`, then raise to 100.
7. **Move to `p=reject`** once reports show only unknown or malicious sources failing. Tighten SPF to `-all` if you like.
8. **Protect domains that send no mail.** Publish `v=spf1 -all` and a DMARC `p=reject` record on parked domains so they cannot be spoofed either.

## How do you read DMARC reports?

Aggregate reports are XML files, one per receiver per day, listing sending IP addresses, message counts and SPF, DKIM and alignment results. Reading raw XML is painful, so most teams send `rua` to a DMARC reporting tool or a parser that groups results by source.

What to look for:

- **High-volume sources that fail alignment** are usually your own services missing DKIM or using their own domain. Fix them before enforcing.
- **Unknown IPs failing everything** are often spoofing attempts. These are what enforcement will stop.
- **Forwarders** (mailing lists, auto-forwarding) may fail SPF but pass DKIM. That is fine.

## Common mistakes

- **Two SPF records**, or one over the 10-lookup limit.
- **DKIM signed with the provider's domain**, so DMARC alignment fails.
- **Stopping at p=none forever.** Monitoring alone protects nobody.
- **Forgetting subdomains and parked domains.**
- **No owner for the reports.** Assign someone to review them monthly, and whenever a new tool starts sending email.

## The bottom line

Publish SPF, enable DKIM in every sending service, start DMARC at `p=none`, fix what the reports show, and move to `p=reject`. Together they make your domain far harder to impersonate. Pair this with the steps in [how to check if your email or password leaked](/articles/how-to-check-if-email-password-leaked-data-breach/) and [secure authentication beyond passwords](/articles/secure-authentication-beyond-passwords/) to protect the accounts behind your mail too.

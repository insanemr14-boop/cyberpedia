---
title: 'Post-Quantum Cryptography Migration: A Practical Checklist as Deadlines Move to 2027'
slug: 'post-quantum-cryptography-migration-checklist-2027'
excerpt: 'Cloudflare has pulled its full post-quantum deadline forward to 2027 after AI-assisted lattice research and a joint NSA, ONCD and CISA statement. Here is what changed and a step-by-step migration checklist for your organisation.'
description: 'Post-quantum cryptography migration checklist for 2027: why timelines moved, the difference between post-quantum encryption and authentication, and the steps to inventory, prioritise and migrate your systems.'
seoTitle: 'Post-Quantum Cryptography Migration Checklist for 2027'
seoDescription: 'Post-quantum migration checklist: why Cloudflare moved to 2027, harvest now decrypt later, ML-KEM vs ML-DSA, and step-by-step actions to inventory and migrate your crypto.'
author: 'compliance-desk'
category: 'nist'
type: 'guide'
tags: ['post-quantum-cryptography', 'ml-kem', 'ml-dsa', 'crypto-agility', 'tls', 'cloudflare']
publishDate: 2026-12-05
featured: false
draft: false
faq:
  - question: 'What is post-quantum cryptography?'
    answer: 'Post-quantum cryptography (PQC) is encryption and signature algorithms designed to resist attacks from future quantum computers. NIST has standardised ML-KEM for key exchange and ML-DSA for digital signatures to replace RSA and elliptic curve cryptography, which a large quantum computer could break.'
  - question: 'Why did post-quantum deadlines move to 2027?'
    answer: 'Cloudflare moved its own target to be fully post-quantum from 2029 to 2027 on 3 December 2026. It cited AI-accelerated research, including lattice papers Anthropic published on 30 November, and a joint statement from the NSA, the Office of the National Cyber Director and CISA calling for a faster upgrade. The research itself does not break current post-quantum standards.'
  - question: 'What is harvest now, decrypt later?'
    answer: 'An attack where someone records encrypted traffic today and stores it until a quantum computer can decrypt it. It is why post-quantum encryption for key exchange matters now for data that must stay secret for many years, even though no such quantum computer exists yet.'
  - question: 'Where should a company start its post-quantum migration?'
    answer: 'With a cryptographic inventory: list every place RSA and elliptic curve cryptography are used, including TLS, VPNs, SSH, code signing, certificates and tokens. Then prioritise systems that protect long-lived secrets, enable hybrid post-quantum key exchange where your software supports it, and ask vendors for dated migration plans.'
heroImage: "/images/articles/post-quantum-cryptography-migration-checklist-2027-hero.jpg"
heroAlt: "Post-quantum cryptography migration checklist: header illustration with a key"
---

**Post-quantum cryptography (PQC)** is the set of new algorithms, mainly **ML-KEM** for key exchange and **ML-DSA** for signatures, that replace RSA and elliptic curve cryptography before quantum computers can break them. The timeline just got shorter. On 3 December 2026 Cloudflare moved its target to be fully post-quantum from 2029 to **2027**, after AI-assisted lattice research and a joint NSA, ONCD and CISA statement urging a faster upgrade. If your organisation has not started, this checklist shows where to begin.

![In this article: What changed this week; Encryption vs authentication; Harvest now, decrypt later; The migration checklist; What to ask vendors; Common mistakes](/images/articles/post-quantum-cryptography-migration-checklist-2027-outline.webp)

## What changed this week?

Three things happened in four days:

- **30 November:** Anthropic published four theoretical papers on lattice cryptography, based on findings from an internal AI research model. [Cloudflare's analysis](https://blog.cloudflare.com/pq-is-still-safe/) concluded the work is "purely theoretical" and does not show a fundamental flaw in ML-KEM or ML-DSA. Our sister site AI Insider has [a full explainer on the papers](https://aiinsider.dpdns.org/articles/anthropic-lattice-cryptography-papers-post-quantum-safe/).
- **2 December:** the NSA, the Office of the National Cyber Director and CISA issued a joint statement. As quoted by Cloudflare, it says recent advances "do not present an immediate and widespread threat," but that the government "has further accelerated the move to post-quantum cryptography."
- **3 December:** [Cloudflare announced](https://blog.cloudflare.com/project-quantum-leap/) it will be fully post-quantum in 2027, two years earlier than planned, and will require critical vendors to use post-quantum cryptography.

The message for everyone else: the standards are sound, but the margin for waiting has shrunk.

## What is the difference between post-quantum encryption and authentication?

This distinction decides what you do first.

| | Post-quantum encryption (key exchange) | Post-quantum authentication (signatures) |
| --- | --- | --- |
| Algorithm | ML-KEM, usually in a hybrid with a classical algorithm | ML-DSA and related signature schemes |
| What it protects | Confidentiality of data in transit | Proof of who you are talking to; integrity of software and tokens |
| Main threat | Harvest now, decrypt later | Forged certificates, signatures and tokens once quantum computers exist |
| Status today | Widely deployed in browsers and CDNs | Early: certificates, PKI and tokens are still mostly classical |

Cloudflare says 73% of human traffic to its network already uses post-quantum encryption, yet those same connections "still use classical certificates to prove who's on the other end." Its 2027 plan is mostly about closing that authentication gap: post-quantum certificates, tokens and SSH.

## Why does harvest now, decrypt later matter today?

An attacker can record encrypted traffic now and decrypt it years later when a capable quantum computer exists. That makes key exchange urgent for any data that must stay secret for a long time: health records, legal files, trade secrets, government data, long-term credentials.

A simple test: if a piece of data would still cause harm if exposed ten years from now, the traffic carrying it should use post-quantum key exchange as soon as your software allows.

## The post-quantum migration checklist

**1. Build a cryptographic inventory.** List every place you use RSA or elliptic curve cryptography:

- TLS on websites, APIs and internal services
- VPNs and remote access
- SSH keys and certificates
- Code signing and software update signing
- Internal PKI and certificate authorities
- Tokens such as JWTs, SAML assertions and API signatures
- Encrypted backups and archives
- Hardware such as HSMs, smart cards and IoT devices

**2. Rank by data lifetime and exposure.** Systems that carry long-lived secrets over the internet go first.

**3. Turn on hybrid post-quantum key exchange where it is already available.** Current versions of major browsers, CDNs and TLS libraries support hybrid ML-KEM key exchange. Often this is a configuration change, not a project. If your sites sit behind Cloudflare, visitor connections are already covered by default; check the connection from Cloudflare to your origin too.

**4. Build crypto-agility.** Make algorithms a setting, not a hard-coded choice. Centralise TLS termination, use libraries that support PQC, and avoid embedding algorithm choices in application code.

**5. Plan the authentication move.** Talk to your certificate authority and PKI vendor about post-quantum certificate timelines, and identify systems, like embedded devices, that will be hard to update.

**6. Choose the strongest parameters you can.** An independent group of cryptographers reviewing the Anthropic work recommends choosing the highest security level your applications can support.

**7. Test performance.** Post-quantum keys and signatures are larger than classical ones. Test handshakes on constrained networks and devices before rolling out widely.

**8. Track it as a programme.** Assign an owner, set dates, and report progress the way you would for any compliance requirement. Our guide to [zero trust architecture](/articles/zero-trust-architecture-implementation/) shows how this fits a wider security programme.

## What should you ask vendors?

- Which of your products support hybrid post-quantum key exchange today?
- When will you support post-quantum certificates and signatures?
- Can algorithms be changed by configuration, or does it need a new release?
- What is your plan for hardware and devices already deployed?

Write the answers down with dates. Cloudflare's move to require post-quantum crypto from critical vendors is a sign of where procurement is heading.

## What are the most common mistakes?

<!-- UNIQUE INSIGHT -->
**Our take:** the biggest mistake is treating post-quantum as one future cutover. It is two migrations on two timelines. Key exchange is largely a configuration change you can make this quarter, and it protects against the only quantum threat that is already happening: recording traffic for later. Authentication is the slow, hard part, because it touches certificates, devices and every system that checks a signature. Start the easy one now so you can spend your effort on the hard one.

Other mistakes we see:

- **Waiting for the inventory to be perfect** before enabling post-quantum key exchange where it is already supported.
- **Forgetting internal traffic.** Service-to-service and admin traffic often carries the most sensitive data.
- **Ignoring backups.** Archives encrypted today with classical keys may need re-protection.
- **Hard-coding algorithms** in new code, which recreates the problem for the next transition.

For related groundwork, see our guides to [secure authentication beyond passwords](/articles/secure-authentication-beyond-passwords/) and [VPN vs ZTNA](/articles/vpn-vs-ztna-remote-access/), since remote access is one of the first places post-quantum key exchange is worth enabling.

---
title: 'How to Use the CISA KEV Catalog to Prioritise Patching (With a Simple Workflow)'
slug: 'how-to-use-cisa-kev-catalog-prioritize-patching'
excerpt: 'CVSS tells you how bad a flaw could be. The CISA Known Exploited Vulnerabilities catalog tells you which ones attackers are actually using. How KEV works, how to match it against your assets automatically and how to combine it with CVSS and EPSS.'
description: 'A practical guide to the CISA Known Exploited Vulnerabilities (KEV) catalog: what qualifies a CVE, the fields in the JSON feed, how to match it to your asset inventory, and a patch priority workflow combining KEV, EPSS and CVSS.'
seoTitle: 'How to Use the CISA KEV Catalog to Prioritise Patching'
seoDescription: 'Use CISA KEV to patch what attackers exploit: what qualifies, the JSON feed fields, matching KEV to your assets, and a simple KEV + EPSS + CVSS priority workflow.'
author: 'compliance-desk'
category: 'cybersecurity'
type: 'guide'
tags: ['cisa-kev', 'vulnerability-management', 'patch-management', 'epss', 'cvss', 'risk-prioritization']
publishDate: 2026-12-06
featured: false
draft: false
faq:
  - question: 'What is the CISA KEV catalog?'
    answer: 'The Known Exploited Vulnerabilities (KEV) catalog is a public list maintained by the US Cybersecurity and Infrastructure Security Agency of vulnerabilities with reliable evidence of exploitation in the wild. Each entry has a CVE ID, a required action and a due date. It is free for anyone to use as a patching priority list.'
  - question: 'What does it take for a vulnerability to be added to KEV?'
    answer: 'CISA uses three criteria: the vulnerability has a CVE ID, there is reliable evidence that it has been actively exploited, and there is clear remediation guidance such as a vendor update.'
  - question: 'Do private companies have to follow KEV deadlines?'
    answer: 'No. Binding Operational Directive 22-01 requires US federal civilian agencies to fix KEV entries by their due dates. Private organisations are not bound by it, but CISA recommends everyone use the catalog to prioritise patching, and many cyber insurers and auditors now ask about it.'
  - question: 'How is KEV different from CVSS and EPSS?'
    answer: 'CVSS rates how severe a vulnerability could be. EPSS, from FIRST, estimates the probability it will be exploited soon. KEV records that it has already been exploited. A practical order is: KEV entries first, then high EPSS scores, then high CVSS scores on exposed systems.'
heroImage: "/images/articles/how-to-use-cisa-kev-catalog-prioritize-patching-hero.jpg"
heroAlt: "How to use the CISA KEV catalog to prioritise patching: header illustration with a checklist chart"
---

The **CISA Known Exploited Vulnerabilities (KEV) catalog** is a free, public list of vulnerabilities that attackers are **confirmed to be exploiting**. To use it, **download the JSON feed daily, match it against your asset and software inventory, and fix any match first**, ahead of higher-scoring CVEs nobody is attacking. Combine it with **EPSS** for likely-next targets and **CVSS** for severity, and you have a patch order you can defend.

![In this article: What KEV is; What qualifies; The KEV feed; Matching KEV to your assets; A priority workflow; Mistakes to avoid](/images/articles/how-to-use-cisa-kev-catalog-prioritize-patching-outline.webp)

## What is the CISA KEV catalog?

CISA launched the [KEV catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) in November 2021 alongside **Binding Operational Directive 22-01**, which requires US federal civilian agencies to fix listed vulnerabilities by set due dates. Anyone can use it.

The value is focus. Tens of thousands of CVEs are published each year, and most are never exploited. KEV is the short list of the ones that are. This week alone, entries for [PingIDM](/articles/pingidm-cve-2026-80325-80326-exploited/) and [Azure API Management Classic](/articles/azure-api-management-classic-cve-2026-139934-rotate-secrets/) joined it, and five Mitel MiCollab flaws were added in late November (see our [MiCollab coverage](/articles/mitel-micollab-misa-2026-0015-exploited/)).

## What qualifies a vulnerability for KEV?

CISA's three criteria:

1. **It has a CVE ID.**
2. **There is reliable evidence of active exploitation.**
3. **There is clear remediation guidance**, usually a vendor patch.

Point 3 means some exploited flaws reach KEV late or not at all, for example while no fix exists. Point 2 means a flaw with a public exploit but no confirmed attacks, like [vBulletin2Shell](/articles/vbulletin-cve-2026-137330-vbulletin2shell-rce/) at the time of writing, is not yet listed. KEV is a floor, not a ceiling.

## What is in the KEV feed?

CISA publishes the catalog as CSV and JSON. Each entry includes:

| Field | What it tells you |
| --- | --- |
| cveID | The CVE identifier to match against scanners |
| vendorProject, product | Who makes the affected software |
| vulnerabilityName, shortDescription | What the flaw is |
| dateAdded | When CISA listed it |
| requiredAction | What to do, usually apply the vendor update |
| dueDate | Federal deadline, a useful benchmark for everyone |
| knownRansomwareCampaignUse | Whether it is known to be used by ransomware groups |
| notes | Links to vendor advisories |

The **knownRansomwareCampaignUse** field deserves attention: entries marked "Known" should jump the queue even within KEV.

## How do you match KEV against your assets?

1. **Get an inventory with versions.** Your vulnerability scanner, endpoint agent or CMDB must report installed software and versions, including appliances and internet-facing services.
2. **Pull the feed automatically.** Fetch the JSON once a day:

```bash
curl -s https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json \
  | jq -r '.vulnerabilities[] | [.cveID, .vendorProject, .product, .dateAdded, .dueDate, .knownRansomwareCampaignUse] | @tsv'
```

3. **Join on CVE ID** against your scanner's findings. Most commercial scanners already tag KEV entries; check that the tag is on and current.
4. **Alert on new matches.** A new KEV entry that matches your estate should open a ticket automatically, not wait for the weekly report.
5. **Track time to fix** for KEV matches separately. It is one of the clearest security metrics you can show leadership.

## What is a good patch priority workflow?

| Priority | Condition | Target |
| --- | --- | --- |
| 1 | In KEV, on an internet-facing system, or ransomware use known | Days |
| 2 | In KEV, internal system | Within the KEV due date, about two weeks for new entries |
| 3 | Not in KEV, high EPSS score | Next patch cycle |
| 4 | High CVSS, low EPSS, not exposed | Normal schedule |
| 5 | Everything else | Routine maintenance |

**EPSS** (Exploit Prediction Scoring System, run by [FIRST](https://www.first.org/epss/)) estimates the probability a CVE will be exploited in the next 30 days. It fills the gap before a flaw reaches KEV. **CVSS** still matters for impact, but on its own it ranks too many CVEs as critical to be useful.

## What mistakes should you avoid?

<!-- UNIQUE INSIGHT -->
**Our take:** the most common failure with KEV is not ignoring it, it is matching it against an incomplete inventory. Organisations diligently patch every KEV entry their scanner finds, while the edge appliance, forum or communications server that nobody scans sits exposed. Many of the most damaging KEV entries sit in exactly those systems: VPNs, gateways, identity platforms and collaboration tools, as this month's PingIDM and MiCollab entries show. Start by making sure every internet-facing system is in the inventory, then let KEV drive the order.

Also avoid:

- **Treating "not in KEV" as safe.** Public proof-of-concept code often appears days before CISA confirms exploitation.
- **Patching without hunting.** By the time a flaw is in KEV, attackers may already be inside. Check for compromise on systems that were exposed.
- **Ignoring end-of-life products.** Some KEV entries' required action is to stop using the product. Plan replacements.

KEV works best as part of a wider programme. Our guides to [threat intelligence that actually works](/articles/threat-intelligence-that-actually-works/) and [DevSecOps](/articles/devsecops-shifting-security-left/) show where it fits, and our [monthly Patch Tuesday outlook](/articles/november-2026-patch-tuesday-outlook-zero-day/) flags which Microsoft fixes are already exploited.

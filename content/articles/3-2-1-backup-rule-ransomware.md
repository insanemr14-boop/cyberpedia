---
title: 'The 3-2-1 Backup Rule: How to Build Backups That Survive Ransomware'
slug: '3-2-1-backup-rule-ransomware'
excerpt: 'Ransomware goes after your backups first. What the 3-2-1 rule means, the 3-2-1-1-0 upgrade, how to make one copy immutable or offline, and how to prove you can actually restore.'
description: 'The 3-2-1 backup rule explained for ransomware protection: three copies, two media, one offsite, plus immutable or offline copies, restore testing and a setup checklist for small teams.'
seoTitle: 'The 3-2-1 Backup Rule Explained for Ransomware'
seoDescription: 'The 3-2-1 backup rule explained: three copies, two media, one offsite, plus the immutable and tested copies you need to recover from ransomware without paying.'
author: 'editorial-team'
category: 'cybersecurity'
type: 'guide'
tags: ['backups', 'ransomware', 'disaster-recovery', 'business-continuity', 'data-protection']
publishDate: 2026-12-23
featured: false
draft: false
heroImage: "/images/articles/3-2-1-backup-rule-ransomware-hero.jpg"
heroAlt: "The 3-2-1 backup rule for ransomware: header illustration"
faq:
  - question: 'What is the 3-2-1 backup rule?'
    answer: 'Keep three copies of your data (the original plus two backups), on two different types of storage, with one copy kept offsite. It protects you against a single failure, such as a dead disk, a fire or a stolen laptop, wiping out every copy.'
  - question: 'Is the 3-2-1 rule enough to protect against ransomware?'
    answer: 'Not on its own. Ransomware often finds and deletes or encrypts backups it can reach over the network. Add at least one copy that is offline or immutable, and test restores regularly. That upgrade is often called 3-2-1-1-0.'
  - question: 'Is cloud sync the same as a backup?'
    answer: 'No. Sync services such as a shared drive copy changes everywhere, including deletions and files encrypted by ransomware. A backup keeps older versions you can go back to. Some sync services keep version history, but check how long, and whether an attacker with your account could delete it.'
  - question: 'How often should backups be tested?'
    answer: 'Test a small restore at least monthly and a full restore of a critical system at least once or twice a year. CISA advises regularly testing that backups are available and intact in a disaster recovery scenario.'
  - question: 'How long should backups be kept?'
    answer: 'Long enough to go back before an attack started. Attackers can sit in a network for days or weeks before encrypting, so keep daily copies for a few weeks and weekly or monthly copies for several months, adjusted to your legal and business needs.'
---

**Quick answer:** The **3-2-1 backup rule** means keeping **three copies** of your data, on **two different types of storage**, with **one copy offsite**. Against ransomware, extend it to **3-2-1-1-0**: one copy **offline or immutable** so attackers cannot delete or encrypt it, and **zero errors** when you test a restore. Backups you have never restored are a hope, not a plan.

![In this article: What the 3-2-1 rule means; Why ransomware targets backups; The 3-2-1-1-0 upgrade; Immutable vs offline copies; How long to keep backups; Testing restores; A setup checklist](/images/articles/3-2-1-backup-rule-ransomware-outline.webp)

## What does the 3-2-1 backup rule mean?

The rule is a simple way to avoid a single point of failure:

| Part | Meaning | Protects against |
| --- | --- | --- |
| **3 copies** | The live data plus two backups | One backup being corrupt or missing |
| **2 types of storage** | For example a local disk or NAS plus cloud storage | A fault that hits one kind of media |
| **1 offsite** | At least one copy in another location | Fire, flood, theft or a site-wide outage |

For a small office, that might be the files on the server, a nightly backup to a NAS in the building, and an encrypted copy to cloud backup storage. For a single laptop, it might be the laptop, an external drive and a cloud backup service.

## Why does ransomware go after backups first?

Because backups are what let you recover without paying. CISA's [#StopRansomware Guide](https://www.cisa.gov/stopransomware/ransomware-guide) warns that "many ransomware variants attempt to find and subsequently delete or encrypt accessible backups to make restoration impossible unless the ransom is paid."

Attackers who have admin rights on your network can usually reach anything those rights can reach: a NAS mapped as a drive, a backup server joined to the domain, or a cloud backup console that uses the same password. Our guide to the [ransomware attack lifecycle](/articles/ransomware-attack-lifecycle-explained/) shows how they spend days quietly gaining that access before they encrypt anything.

The results show up in the data. Sophos's [State of Ransomware 2025](https://www.sophos.com/en-us/blog/the-state-of-ransomware-2025) survey found that only about 54% of organisations hit by encryption restored data from backups, the lowest share in six years of the survey. Backups that exist but cannot be used do not help.

## What is the 3-2-1-1-0 rule?

It is 3-2-1 with two additions aimed at ransomware:

- **The extra 1: one copy offline or immutable.** At least one copy that cannot be changed or deleted from your normal network, even by an attacker with admin rights. CISA's core advice is to "maintain offline, encrypted backups of critical data."
- **The 0: zero errors on restore.** Backups are verified and test restores succeed, so you know the copies are complete and usable.

| Rule | Copies | Media | Offsite | Offline or immutable | Tested |
| --- | --- | --- | --- | --- | --- |
| 3-2-1 | 3 | 2 | 1 | Not required | Not required |
| 3-2-1-1-0 | 3 | 2 | 1 | 1 | Zero errors |

## Immutable or offline: which copy do you need?

Both meet the extra 1. Choose based on your size and how you work.

- **Offline (air-gapped) copy:** an external drive or tape that is disconnected after each backup and stored safely. It is cheap and very hard to attack remotely, but it relies on someone rotating it, and it is only as recent as the last rotation.
- **Immutable copy:** backup storage that refuses changes or deletion for a set retention period, such as object storage with a retention lock, or a backup appliance with a hardened, immutable repository. It updates automatically, which suits businesses that need daily or hourly copies.

Whichever you choose, protect the backup system itself:

1. Use **separate credentials** for backup consoles and storage, not your normal domain admin accounts.
2. Turn on **multi-factor authentication** for every backup and cloud storage console. See our guide to [secure authentication beyond passwords](/articles/secure-authentication-beyond-passwords/).
3. Keep backup servers on a **separate network segment** with tight firewall rules, as in our [network segmentation guide](/articles/network-segmentation-practical-guide/).
4. **Encrypt** backups, and store the encryption keys somewhere that does not depend on the systems being backed up.
5. Alert on **unusual deletions** or retention changes in the backup system.

## Is cloud sync a backup?

No. File sync services such as shared cloud drives copy every change to every device, including deletions and files that ransomware has encrypted. A real backup keeps older versions you can return to.

Some sync and SaaS services keep version history or a recycle bin, which helps, but check how long they keep it and whether an attacker who takes over your account could delete it. Email, CRM and office suites in the cloud are covered by the [shared responsibility model](/articles/cloud-security-shared-responsibility-model/): the provider keeps the service running, but protecting your data from deletion is often your job.

## What should you back up besides files?

Recovery needs more than documents. After an attack, teams often find they backed up the data but not the things needed to run it. Include:

- **Whole systems or images** of servers, so you can rebuild quickly instead of reinstalling by hand.
- **Databases**, using the database's own backup method, so copies are consistent and not half-written.
- **Cloud and SaaS data** such as email, shared drives, CRM and accounting, which may need a separate backup service.
- **Configurations**: firewall, router and switch settings, plus DNS and domain records.
- **Your website** files and database, with a copy stored away from the web host.
- **Password vault exports and recovery keys**, kept encrypted and offline, so you can still log in to rebuild. Our [enterprise password manager guide](/articles/password-managers-enterprise-guide/) covers emergency access.
- **Licence keys and installers** for software you would need to reinstall.

Without these, a clean backup can still leave you unable to restore it for days.

## How long should you keep backups?

Long enough to reach a clean copy from before the attacker got in. Intruders may be inside for days or weeks before they encrypt, so a backup set that only goes back three days may be infected or incomplete.

A common starting point for a small business:

| Backup type | How often | Keep for |
| --- | --- | --- |
| Daily | Every night | 2 to 4 weeks |
| Weekly | Once a week | 2 to 3 months |
| Monthly | Once a month | 6 to 12 months |

Adjust this for legal retention rules in your industry and for how much storage you can afford.

## How do you test that backups really work?

Testing is the step most teams skip, and the one that decides whether recovery works. CISA advises that you "regularly test the availability and integrity of backups in a disaster recovery scenario."

- **Monthly:** restore a few files and a folder to a separate location and open them.
- **Quarterly:** restore one complete system, such as a file server or a database, to an isolated machine and check it works.
- **Yearly:** run a recovery exercise. Time how long a full restore of your critical systems takes, and compare it with how long the business can be down.
- **After any change:** re-test when you add systems, change backup software or move storage.

Write down the restore steps while you test. During a real incident, stress is high and the person who set up the backups may not be available.

## What is a practical backup checklist for a small team?

1. List the systems and data that matter most, including cloud services.
2. Back up each one at least daily to local storage you control.
3. Send a second, encrypted copy offsite or to cloud backup storage.
4. Make one copy immutable or offline.
5. Protect backup consoles with separate accounts and MFA.
6. Keep enough history to reach a point before an intrusion.
7. Test restores monthly and run a full recovery drill at least once a year.
8. Document how to restore, and store that document where you can reach it if your network is down.

Good backups will not stop an attack, but they turn ransomware from a business-ending event into an expensive bad week. Pair them with the basics that stop attacks early, such as patching the vulnerabilities in [CISA's KEV catalog](/articles/how-to-use-cisa-kev-catalog-prioritize-patching/) and training staff to [spot phishing emails](/articles/how-to-spot-a-phishing-email/).

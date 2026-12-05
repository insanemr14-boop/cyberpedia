---
title: 'How to Check if Your Email or Password Was Leaked in a Data Breach (and What to Do Next)'
slug: 'how-to-check-if-email-password-leaked-data-breach'
excerpt: 'Free tools can tell you in a minute whether your email address or passwords have appeared in a known data breach. Here is how to check safely, how to read the results and the exact steps to take if you are affected.'
description: 'Check if your email or password was leaked using Have I Been Pwned, Google Password Checkup, Apple Passwords and your password manager. How these tools work safely and a step-by-step plan if you find a breach.'
seoTitle: 'How to Check if Your Email or Password Was Leaked'
seoDescription: 'Find out if your email or password was leaked in a data breach with free tools like Have I Been Pwned and Google Password Checkup, then follow this step-by-step fix plan.'
author: 'editorial-team'
category: 'password-managers'
type: 'guide'
tags: ['data-breach', 'have-i-been-pwned', 'password-security', 'account-security', 'mfa']
publishDate: 2026-12-05
featured: false
draft: false
faq:
  - question: 'How do I check if my email was in a data breach?'
    answer: 'Enter your email address at haveibeenpwned.com, a free service run by security researcher Troy Hunt. It lists the known breaches your address appears in and what types of data were exposed. You can also sign up for free alerts about future breaches.'
  - question: 'Is it safe to type my password into a breach checker?'
    answer: 'Only use checkers built into trusted tools, such as your browser, your phone or your password manager, or the Pwned Passwords service, which use a privacy technique so your full password never leaves your device. Never type a password into an unknown website that claims to check it.'
  - question: 'My email was in a breach. Does that mean I was hacked?'
    answer: 'Not necessarily. It means a company you used lost data that included your email address, and sometimes other details such as passwords or phone numbers. The risk is that criminals use that data for phishing or try the same password on your other accounts, so change any reused passwords and turn on two-factor authentication.'
  - question: 'What should I do first if my password was leaked?'
    answer: 'Change that password immediately on the affected site and on every other site where you used the same or a similar password. Start with your email account, because it can reset all your other passwords. Then turn on two-factor authentication or passkeys wherever possible.'
heroImage: "/images/articles/how-to-check-if-email-password-leaked-data-breach-hero.jpg"
heroAlt: "How to check if your email or password was leaked: header illustration with a magnifying glass"
---

To check if your email was leaked, enter it at **[Have I Been Pwned](https://haveibeenpwned.com/)**, a free service that lists the known data breaches your address appears in. To check your passwords, use the breach checker built into your **browser, phone or password manager**, which compares them against leaked password lists without revealing them. If anything shows up, change reused passwords, starting with your email account, and turn on two-factor authentication.

![In this article: Check your email address; Check your passwords safely; Read the results; What to do if you were exposed; Protect yourself going forward; Mistakes to avoid](/images/articles/how-to-check-if-email-password-leaked-data-breach-outline.webp)

## How do you check if your email address was leaked?

**Have I Been Pwned** (HIBP) is a free breach notification service created by security researcher Troy Hunt. It collects data from public breaches and lets you search by email address.

1. Go to [haveibeenpwned.com](https://haveibeenpwned.com/).
2. Type your email address and search.
3. Read the list of breaches. Each entry shows the company, the date and which data types were exposed, such as passwords, phone numbers or addresses.
4. Sign up for the free notification service so you get an email if your address appears in a future breach.

Check every address you use, including old ones. Old accounts on forgotten sites are exactly where breaches tend to hide. **Mozilla Monitor**, from the makers of Firefox, offers a similar free email scan and alerts.

## How do you check your passwords safely?

Never type a password into a random website that offers to check it. Use one of these instead:

| Where you keep passwords | Built-in breach checker |
| --- | --- |
| Google Chrome or Android | Google Password Manager, Password Checkup (passwords.google.com) |
| iPhone, iPad or Mac | Passwords app or Settings, security recommendations for compromised passwords |
| 1Password | Watchtower |
| Bitwarden | Reports, including exposed passwords and data breach reports |
| Firefox | Saved logins, alerts for breached websites |

These tools are designed so your full password is never sent anywhere. HIBP's **Pwned Passwords** service, which many tools use, works on a technique called **k-anonymity**: your device sends only the first few characters of a hash of your password, receives back a list of matching hashes, and checks for a match locally. The service never learns which password you checked.

## How do you read the results?

Not every result means the same level of risk:

- **Email address only:** expect more phishing and spam. Be suspicious of messages that mention the breached company.
- **Password exposed:** treat it as urgent if you used that password anywhere else. Even if the site stored passwords hashed, weak passwords can be cracked.
- **Phone number exposed:** watch for scam calls and texts, and be alert to SIM swap attempts.
- **Personal details such as address or date of birth:** these help criminals impersonate you, so be careful with calls claiming to be your bank or a government agency.
- **Financial data:** contact your bank, watch statements and consider a credit freeze where your country offers one.

## What should you do if your data was exposed?

Work through this in order:

1. **Secure your email account first.** Whoever controls your email can reset your other passwords. Give it a new, unique password and turn on two-factor authentication.
2. **Change every reused password.** If the leaked password, or a close variation, protects any other account, change those too. Attackers routinely try leaked email and password pairs on other sites, an attack called **credential stuffing**.
3. **Turn on two-factor authentication or passkeys** for banking, shopping, social media and work accounts. App-based codes or passkeys are stronger than text messages. Our guide to [secure authentication beyond passwords](/articles/secure-authentication-beyond-passwords/) explains the options.
4. **Review account activity.** Check recent logins, connected devices, mail forwarding rules and recovery details on important accounts. Remove anything you do not recognise.
5. **Watch for targeted phishing.** Breached data makes scam messages more convincing. If a message references a real company and asks you to "verify" details, go to the company's site directly instead of clicking.

## How do you protect yourself going forward?

- **Use a password manager** to create a different strong password for every site. That turns any future breach into a single password change. Our [password manager guide](/articles/password-managers-enterprise-guide/) covers how to choose one for a team.
- **Prefer passkeys** where sites offer them. A passkey cannot be reused or phished like a password.
- **Keep breach alerts on** with HIBP or your password manager.
- **Delete accounts you no longer use.** An account that does not exist cannot be breached.

## What mistakes should you avoid?

<!-- UNIQUE INSIGHT -->
**Our take:** the dangerous moment after a breach is not the breach itself, it is the next few weeks of reuse. Most people who check HIBP find a hit, change the one password on the one site, and stop. The leaked password is then tried against their email, bank and shopping accounts by automated tools within days. The single most effective fix is not a better password, it is never reusing one, which in practice means a password manager.

Also avoid:

- **Panic-buying "identity protection" services** before doing the free steps above.
- **Clicking links in "your data was breached" emails.** Scammers send fake breach alerts. Go to the service directly.
- **Changing passwords to small variations** like adding a number. Cracking tools try those first.
- **Ignoring work accounts.** If your work email appears in a breach, tell your IT or security team, because it may be the start of an attack on your company. For businesses, our guide to the [ransomware attack lifecycle](/articles/ransomware-attack-lifecycle-explained/) shows how stolen credentials are often the first step.

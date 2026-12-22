---
title: 'How to Spot a Phishing Email: 12 Warning Signs and What to Do Next'
slug: 'how-to-spot-a-phishing-email'
excerpt: 'Phishing is still the most reported cybercrime. The 12 warning signs that give a fake email away, how to check a sender and a link without clicking, and exactly what to do if you already clicked.'
description: 'Learn how to spot a phishing email: 12 warning signs, how to check the real sender and links safely, examples of common lures, and the steps to take if you clicked or typed your password.'
seoTitle: 'How to Spot a Phishing Email: 12 Warning Signs'
seoDescription: 'How to spot a phishing email: 12 warning signs, how to check the sender and links without clicking, and what to do right away if you already clicked a phishing link.'
author: 'editorial-team'
category: 'cybersecurity'
type: 'guide'
tags: ['phishing', 'email-security', 'social-engineering', 'security-awareness', 'account-security']
publishDate: 2026-12-22
featured: false
draft: false
faq:
  - question: 'What is the easiest way to spot a phishing email?'
    answer: 'Check the real sender address, not the display name, and hover over every link to see where it really goes. Most phishing emails fail one of these two checks: the address is from an unrelated or look-alike domain, or the link points somewhere other than the company it claims to be.'
  - question: 'Can I get hacked just by opening a phishing email?'
    answer: 'Opening an email in a modern, updated mail app is very rarely enough on its own. The danger comes from clicking a link, typing a password or code into a fake page, opening an attachment, or replying with information. Keep your mail app and operating system updated to close the rare exceptions.'
  - question: 'What should I do if I clicked a phishing link?'
    answer: 'If you typed a password, change it at once on the real site and on any site that shares it, then turn on multi-factor authentication. If you opened a file, disconnect from the network and run a full antivirus scan. At work, tell your IT or security team straight away, because minutes matter.'
  - question: 'How do I report a phishing email?'
    answer: 'Use the Report phishing or Report spam button in Gmail, Outlook or your mail app, then delete the message. At work, use your company report button or forward it to IT. In the United States you can also report to the FBI at ic3.gov; in India, report at cybercrime.gov.in or call 1930.'
  - question: 'Are phishing emails always badly written?'
    answer: 'No. Poor spelling is now one of the weakest signs, because attackers use templates and AI writing tools. Judge an email by the sender, the links and what it asks you to do, not by its grammar.'
heroImage: "/images/articles/how-to-spot-a-phishing-email-hero.jpg"
heroAlt: "How to spot a phishing email: header illustration"
---

To **spot a phishing email**, check three things before you act: **who really sent it** (the address, not the display name), **where its links really go** (hover or long-press, do not click) and **what it wants you to do**. A message that pushes you to log in, pay, open a file or share a code under time pressure is phishing until you prove otherwise through a channel you already trust.

![In this article: Why phishing still works; 12 warning signs; How to check a sender; How to check a link; Common lures; If you clicked; Reporting](/images/articles/how-to-spot-a-phishing-email-outline.webp)

## Why does phishing still work so well?

Phishing works because it attacks people, not software. A patched laptop does not help if its owner types a password into a fake login page.

The numbers show how common it is. The FBI's [2024 Internet Crime Report](https://www.ic3.gov/AnnualReport/Reports/2024_IC3Report.pdf) lists phishing and spoofing as the most reported type of internet crime, with about 193,400 complaints, out of 859,532 complaints in total and $16.6 billion in reported losses. Verizon's 2025 [Data Breach Investigations Report](https://www.verizon.com/business/resources/reports/dbir/) found a human element in about 60% of breaches, and social actions such as phishing and pretexting are one of its main parts.

Attackers also no longer depend on clumsy writing. Templates and AI tools produce clean, polite text, so the old advice to look for spelling mistakes catches far fewer fakes than it used to. The checks below still work, because they look at things an attacker cannot easily fake.

## What are the 12 warning signs of a phishing email?

No single sign proves an email is fake, and a real email can show one or two. Treat **three or more** as a strong reason to stop and verify.

| # | Warning sign | What it looks like |
| --- | --- | --- |
| 1 | Display name and address do not match | "Microsoft Support" sent from `alerts@ms-secure-help.net` |
| 2 | Look-alike domain | `paypa1.com`, `amaz0n-billing.com`, `micros0ft.co` |
| 3 | Urgency or a threat | "Your account will be closed in 24 hours" |
| 4 | A request for credentials or codes | "Confirm your password", "Send the code we texted you" |
| 5 | A link that goes somewhere else | The text says `bank.com`, the real link is a random domain |
| 6 | An unexpected attachment | An invoice, a voicemail or a "scanned document" you did not ask for |
| 7 | A payment or bank-detail change | "Our bank details have changed, please pay the new account" |
| 8 | A generic greeting | "Dear customer" from a company that knows your name |
| 9 | Too good to be true | A refund, a prize or a parcel fee you did not expect |
| 10 | Secrecy or a request to bypass process | "Keep this between us", "Do not call, I am in a meeting" |
| 11 | A reply-to address that differs from the sender | You reply, and it goes to a free webmail account |
| 12 | Mail-app warnings | "This sender failed our fraud checks" or an external-sender banner |

[CISA's guidance on recognising phishing](https://www.cisa.gov/secure-our-world/recognize-and-report-phishing) groups these the same way: urgent or emotional language, requests for personal or financial information, unexpected attachments, suspicious links and sender addresses that do not match the organisation. Its advice for what to do next is short: recognise it, report it and delete it.

## How do I check who really sent an email?

The name you see first is only a label, and the sender can type anything into it. The address behind it is what matters.

1. **Show the full address.** On desktop, hover over or click the sender name. On a phone, tap the name to expand it.
2. **Read the domain from the right.** In `support@account.microsoft.com.verify-login.net`, the real domain is `verify-login.net`, not Microsoft.
3. **Check the reply-to.** Click Reply and look at the address before you type anything.
4. **Read the warning banners.** Gmail and Outlook flag mail from outside your organisation and mail that fails authentication checks. Do not ignore them.
5. **Verify through another channel.** Call the person or company on a number you already have, or log in by typing the address yourself.

Senders who protect their domains with [SPF, DKIM and DMARC](/articles/spf-dkim-dmarc-setup-guide/) make exact spoofing of their address much harder. That is why many attacks now use look-alike domains instead, so the domain check in step 2 matters more than ever.

## How do I check a link without clicking it?

A link has two parts: the text you see and the address it really opens. Phishing relies on the gap between them.

- **Desktop:** hover your mouse over the link and read the address that appears at the bottom of the window or in a tooltip.
- **Phone:** press and hold the link until a preview shows the full address, then dismiss it.
- **Read the domain**, the part just before the first single `/`. `https://login.microsoftonline.com/` is Microsoft; `https://microsoftonline.login-secure.co/` is not.
- **Be wary of shorteners and QR codes**, because they hide the destination. If an email gives you only a QR code to scan, treat it as suspicious.
- **When in doubt, do not use the link.** Open your browser, type the company's address yourself and log in there. If the alert is real, you will see it in your account.

## What do common phishing lures look like?

Most phishing emails reuse a handful of stories. Knowing them makes the next one easier to recognise.

| Lure | The story | The giveaway |
| --- | --- | --- |
| Account problem | "Unusual sign-in, verify your account" | A link to a login page on the wrong domain |
| Delivery fee | "Your parcel is held, pay a small fee" | You expected nothing; the payment page is not the courier's site |
| Invoice or payment | "Overdue invoice attached" | An attachment or a link to a file-sharing page that asks you to sign in |
| CEO or boss request | "Are you at your desk? I need gift cards" | Urgency, secrecy and a new or personal email address |
| Bank detail change | "Please update our account for future payments" | A payment change by email alone, with no call to confirm |
| Shared document | "A file has been shared with you" | A login page that asks for your email password to view it |
| Tax or refund | "You are owed a refund" | Tax offices do not ask for card details by email |

The bank-detail lure deserves special care at work. Agree a rule that any change to payment details is confirmed by a phone call to a number already on file, never to a number in the email.

## What should I do if I already clicked?

Act quickly and calmly. What you do depends on how far you got.

1. **Clicked but typed nothing:** close the page. Run a scan if your device behaved strangely. The risk is usually low.
2. **Typed a password:** change it now on the real site, and on every site where you used the same password. A [password manager](/articles/password-managers-enterprise-guide/) makes unique passwords practical.
3. **Turn on multi-factor authentication** for that account, preferably an authenticator app, a passkey or a security key, as explained in our guide to [authentication beyond passwords](/articles/secure-authentication-beyond-passwords/).
4. **Shared a one-time code:** sign out of all sessions from the account's security settings and change the password, because the attacker may already be signed in.
5. **Opened an attachment:** disconnect from Wi-Fi or the network and run a full antivirus scan before you reconnect.
6. **Entered card or bank details:** call your bank on the number on your card and ask them to block the card and watch for fraud.
7. **At work:** report it to IT or security immediately, even if you feel embarrassed. A fast report can stop the same email reaching colleagues.

Afterwards, check whether your email has appeared in other leaks with our guide on [how to check if your email or password was leaked](/articles/how-to-check-if-email-password-leaked-data-breach/).

## How do I report a phishing email?

Reporting helps your mail provider block the sender for everyone, and it gives your security team a warning.

- **Gmail:** open the message, tap the three-dot menu and choose **Report phishing**.
- **Outlook:** select the message and choose **Report**, then **Report phishing**.
- **At work:** use the company's report button, or forward the email to IT as an attachment.
- **United States:** report fraud to the FBI at [ic3.gov](https://www.ic3.gov/).
- **India:** report at the [National Cyber Crime Reporting Portal](https://cybercrime.gov.in/) or call the helpline 1930, especially if money was lost.

Then delete the email. Do not reply, unsubscribe or forward it to friends to ask what they think.

## How can a small business cut phishing risk?

People will always make some mistakes, so good defences assume a click will happen and limit the damage.

- Turn on multi-factor authentication for every email and admin account.
- Publish [SPF, DKIM and DMARC](/articles/spf-dkim-dmarc-setup-guide/) so criminals cannot send mail as your exact domain.
- Add a one-click report button and thank people who use it.
- Run short, regular training with real examples rather than one long annual session.
- Require a phone check for any payment or bank-detail change.
- Apply [zero trust](/articles/zero-trust-architecture-implementation/) principles so one stolen password does not open everything.

Phishing will not disappear, but three habits defeat most of it: check the real sender, check the real link, and verify any unusual request through a channel you already trust.

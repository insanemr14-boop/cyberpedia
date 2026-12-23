---
title: 'How to Secure Your Home Router: 12 Settings to Check Today'
slug: 'how-to-secure-your-home-router'
excerpt: 'Your router guards every device in the house, and attackers know it. The 12 settings to check, from admin passwords and firmware to WPS, remote management and end-of-life hardware.'
description: 'How to secure your home router step by step: change default passwords, update firmware, use WPA3, disable WPS and remote management, set up a guest network and replace end-of-life routers.'
seoTitle: 'How to Secure Your Home Router: 12 Settings to Check'
seoDescription: 'How to secure your home router: change the default admin password, update firmware, use WPA3, disable WPS and remote access, and replace end-of-life models.'
author: 'editorial-team'
category: 'cybersecurity'
type: 'guide'
tags: ['router-security', 'home-network', 'wifi-security', 'iot-security', 'remote-work']
publishDate: 2026-12-23
featured: false
draft: false
heroImage: "/images/articles/how-to-secure-your-home-router-hero.jpg"
heroAlt: "How to secure your home router: header illustration"
faq:
  - question: 'How do I know if my router has been hacked?'
    answer: 'Warning signs include admin settings you did not change, a new admin password you cannot log in with, unknown devices on the network, DNS settings pointing to unfamiliar servers, and browsers redirecting to odd sites. If you suspect it, reset the router to factory settings, update the firmware and set new passwords.'
  - question: 'Should I turn off WPS on my router?'
    answer: 'Yes. CISA recommends disabling Wi-Fi Protected Setup because it increases the chance that an attacker can get onto your Wi-Fi. Connecting devices with the Wi-Fi password is only slightly less convenient.'
  - question: 'Is WPA2 still safe for home Wi-Fi?'
    answer: 'WPA2 with AES and a strong password is still acceptable if your devices do not support WPA3. Use WPA3-Personal, or a WPA2/WPA3 mixed mode, where your router and devices allow it, and avoid the older TKIP and WEP options.'
  - question: 'How often should I update my router firmware?'
    answer: 'Check at least every few months, or turn on automatic updates if your router supports them. Install security updates promptly. If the manufacturer no longer releases updates for your model, plan to replace it.'
  - question: 'Should I use my internet provider router or buy my own?'
    answer: 'Either can be secure if it receives regular updates and you can change the key settings. Provider routers are often updated remotely; bought routers give you more control. What matters most is that the device is still supported with security updates.'
---

**Quick answer:** To **secure your home router**, change the **default admin password**, install **firmware updates** (or turn on automatic updates), use **WPA3** or WPA2-AES encryption with a long Wi-Fi password, and turn off **WPS, UPnP and remote management** unless you really need them. Put smart devices and visitors on a **guest network**, and **replace routers that no longer get security updates**: the FBI warned in 2025 that attackers were taking over end-of-life routers.

![In this article: Why routers are targeted; Admin password and firmware; Wi-Fi encryption; WPS, UPnP and remote access; Guest networks; End-of-life routers; Signs of a hacked router](/images/articles/how-to-secure-your-home-router-outline.webp)

## Why do attackers target home routers?

Your router sits between every device in your home and the internet. If an attacker controls it, they can redirect your browsing to fake sites, watch unencrypted traffic, attack other devices on your network, or quietly use your internet connection to hide their own activity.

That last use has become a business. In its May 2025 public service announcement, the FBI warned that [end-of-life routers were being compromised](https://www.ic3.gov/PSA/2025/PSA250507) with variants of TheMoon malware and sold as proxies, so criminals could route their traffic through ordinary homes. The owners often had no idea.

Routers are attractive because they run all the time, are rarely updated, and many still use settings chosen at the factory. Remote and hybrid work makes this a business problem too: a compromised home router sits on the path to company email and systems.

## What are the 12 router settings to check?

Most of these take a few minutes in your router's admin page, usually reached by typing its address (often printed on a label underneath) into a browser.

| # | Setting | What to do |
| --- | --- | --- |
| 1 | Admin password | Change it from the default to a long, unique password |
| 2 | Firmware | Update now and turn on automatic updates if available |
| 3 | Wi-Fi encryption | Use WPA3-Personal, or WPA2/WPA3 mixed, with AES |
| 4 | Wi-Fi password | At least 15 characters, not used anywhere else |
| 5 | Network name (SSID) | Change it so it does not reveal the router model or your name |
| 6 | WPS | Turn it off |
| 7 | Remote management | Turn it off unless you truly need it |
| 8 | UPnP | Turn it off, or check which devices use it |
| 9 | Guest network | Use it for visitors and smart home devices |
| 10 | DNS | Check it points to your provider or a resolver you chose |
| 11 | Connected devices | Review the list and remove anything you do not recognise |
| 12 | End-of-life status | Check the model still receives security updates |

## How do you lock down the admin password and firmware?

**Change the admin password first.** CISA's [home network security guidance](https://www.cisa.gov/tips/st15-002) points out that default router details may be publicly available, so anyone can look up the default login for your model. Use a long, random password and store it in a password manager; see our guide to [password managers](/articles/password-managers-enterprise-guide/). If your router supports it, change the admin username too.

**Then update the firmware.** Router updates fix security holes that attackers actively exploit. Look for a firmware or update section in the admin page, install the latest version and turn on automatic updates if offered. Many routers from internet providers update automatically, but check rather than assume.

## Which Wi-Fi security setting should you use?

Use **WPA3-Personal** if your router and devices support it. If some older devices do not, a **WPA2/WPA3 mixed (transition) mode** keeps them working while newer devices use WPA3. If WPA3 is not available at all, use **WPA2 with AES**.

Avoid **WEP**, **WPA (version 1)** and anything labelled **TKIP**: they are outdated and much easier to break.

Encryption is only as strong as the password. Use a passphrase of 15 characters or more, such as several unrelated words, and do not reuse it elsewhere. Change it if you have shared it with lots of people over the years.

## Why turn off WPS, UPnP and remote management?

These features trade security for convenience:

- **WPS (Wi-Fi Protected Setup)** lets devices join with a button or PIN. CISA advises disabling it because it increases the chance an attacker can get onto your Wi-Fi.
- **UPnP** lets devices on your network open ports to the internet automatically. Malware on one device can use it to expose others. Turn it off unless a game console or app clearly needs it, and re-test those devices afterwards.
- **Remote management** lets the admin page be reached from the internet. The FBI advised owners of affected routers to disable remote administration. If you need to manage the router away from home, use the manufacturer's secure app instead.

Exposed admin pages and legacy services are a common way in; our guide to [finding and disabling exposed legacy services](/articles/find-and-disable-exposed-legacy-services-telnet-ftp/) explains the same principle for business networks.

## Why use a guest network for smart devices?

Smart TVs, cameras, plugs and doorbells often get fewer security updates than laptops and phones. Putting them on a separate **guest or IoT network** means that if one is compromised, it cannot easily reach your computers, phones or work laptop.

Use the guest network for visitors as well, and turn on any option that stops guest devices from seeing each other. This is the home version of [network segmentation](/articles/network-segmentation-practical-guide/), one of the most effective defences in business networks too.

## When should you replace your router?

Replace it when the manufacturer stops releasing security updates. An end-of-life router will never be patched again, however careful you are with settings. The FBI's 2025 warning specifically recommended replacing end-of-life routers with updated models.

To check, find your exact model number on the label and search the manufacturer's website for its support or end-of-life status. If the last firmware update was years ago, treat the router as unsupported. Routers supplied by your internet provider can usually be swapped by asking the provider.

## Should you change your router's DNS settings?

DNS turns website names into addresses. If an attacker changes your router's DNS servers, every device on your network can be sent to fake versions of real sites, even when you type the address correctly. That makes the DNS setting worth checking, even if you never plan to change it.

Look in the router's internet or WAN settings. The DNS servers should either be set to automatic, meaning your internet provider's, or to a resolver you deliberately chose. Some public resolvers can also block known malicious domains, which adds a cheap layer of protection for every device, including smart devices you cannot install security software on.

If you see addresses you do not recognise and did not set, treat it as a sign of compromise and follow the reset steps below.

## How can you tell if your router has been hacked?

Look for these signs:

- settings you did not change, or an admin password that no longer works;
- DNS servers pointing to addresses you do not recognise;
- unknown devices in the connected-devices list;
- browsers redirecting to strange sites or showing certificate warnings on familiar ones;
- unusual slowness or data use with nothing running.

If you see them, **reset the router to factory settings**, install the latest firmware before reconnecting your devices, and set new admin and Wi-Fi passwords. Then change passwords for important accounts used on the network, starting with email; our guide on [checking whether your email or password has leaked](/articles/how-to-check-if-email-password-leaked-data-breach/) helps you decide what to change first.

## What extra steps help people who work from home?

- Keep work devices on the main network and smart devices on the guest network.
- Use your company's VPN or zero-trust access app for work systems; see [VPN vs ZTNA](/articles/vpn-vs-ztna-remote-access/).
- Turn on automatic updates for the router, laptop and phone.
- Tell your IT team if you suspect the router was compromised, since it may have seen work traffic.

A router takes ten minutes to secure and then mostly looks after itself. Change the defaults, keep it updated, switch off what you do not use and replace it when support ends.

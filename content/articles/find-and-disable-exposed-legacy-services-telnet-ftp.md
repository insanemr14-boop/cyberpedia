---
title: 'How to Find and Shut Down Exposed Legacy Services (Telnet, FTP, SMBv1 and More)'
slug: 'find-and-disable-exposed-legacy-services-telnet-ftp'
excerpt: 'Old clear-text and unauthenticated services keep turning up on networks long after anyone needs them, and new flaws keep landing in them. A practical guide to finding Telnet, FTP, SMBv1, rsh and friends, deciding what to keep and switching them off safely.'
description: 'Find and disable legacy network services such as Telnet, FTP, SMBv1, rsh and SNMPv1/v2c: the ports to scan, how to see your external exposure, safe replacement options and how to stop them coming back.'
seoTitle: 'How to Find and Disable Telnet, FTP and Legacy Services'
seoDescription: 'Find exposed legacy services like Telnet (23), FTP (21), SMBv1 and SNMPv2c with nmap and internet scanners, replace them with SSH, SFTP and SNMPv3, and block them for good.'
author: 'cloud-security-desk'
category: 'network-security'
type: 'guide'
tags: ['attack-surface', 'telnet', 'ftp', 'smbv1', 'network-scanning', 'hardening']
publishDate: 2026-12-06
featured: false
draft: false
faq:
  - question: 'Which legacy services should be disabled?'
    answer: 'Telnet, FTP without TLS, rsh, rlogin and rexec, SMBv1, SNMP versions 1 and 2c, TFTP, and unauthenticated remote desktop or VNC. They either send passwords in clear text, lack proper authentication or have a long history of serious vulnerabilities. Each has a modern replacement.'
  - question: 'How do I find Telnet and FTP on my network?'
    answer: 'Scan your address ranges for the relevant ports, for example with nmap -sV -p 21,23,69,161,445,512-514,5900 against your subnets, and check internet-facing addresses with an external scanner or an internet search engine such as Shodan or Censys. Then check hosts directly for installed packages and inetd entries.'
  - question: 'Is it safe to just turn off Telnet?'
    answer: 'Usually, as long as you first confirm another management path works, such as SSH with key-based login. For network devices or appliances that only support Telnet, move them to an isolated management network reachable through a jump host instead of turning it off blindly.'
  - question: 'What replaces FTP and Telnet?'
    answer: 'SSH replaces Telnet, rsh and rlogin. SFTP or FTPS replaces FTP, and HTTPS-based file transfer works for many uses. SNMPv3 with authentication and encryption replaces SNMPv1 and v2c, and SMBv2 or later replaces SMBv1.'
heroImage: "/images/articles/find-and-disable-exposed-legacy-services-telnet-ftp-hero.jpg"
heroAlt: "How to find and shut down exposed legacy services like Telnet and FTP: header illustration with a magnifying glass"
---

To find and shut down **legacy services**, **scan your networks for their ports** (Telnet 23, FTP 21, SMB 445, SNMP 161, rsh 512 to 514 and others), **check what the internet can see** with an external scan, **confirm a modern replacement works** (SSH, SFTP, SNMPv3), then **remove or isolate** the old service and **block its port** at the edge. The newly disclosed [telnetd flaw CVE-2026-141380](/articles/netkit-telnetd-cve-2026-141380-pre-auth-rce/) is a reminder of why this matters.

![In this article: Why legacy services are dangerous; Which services to look for; How to scan; Your external exposure; Shutting them down safely; Stopping them coming back](/images/articles/find-and-disable-exposed-legacy-services-telnet-ftp-outline.webp)

## Why are legacy services dangerous?

Three reasons:

- **Clear-text credentials.** Telnet, FTP and rsh send usernames and passwords unencrypted. Anyone on the path can read them.
- **Weak or no authentication.** SNMPv1 and v2c rely on a shared "community string", often left as `public`. TFTP has no authentication at all.
- **Old code.** These services get little security attention, so serious bugs keep appearing. SMBv1 was the route for WannaCry in 2017, and this month a pre-authentication root flaw was disclosed in the Debian telnetd.

Most organisations do not run them on purpose. They survive on old servers, appliances, printers, lab kit and devices whose owners left.

## Which legacy services should you look for?

| Service | Port | Problem | Replace with |
| --- | --- | --- | --- |
| Telnet | TCP 23 | Clear-text login, aging daemons | SSH |
| FTP | TCP 21 | Clear-text login and data | SFTP, FTPS or HTTPS |
| TFTP | UDP 69 | No authentication | SFTP or HTTPS, or isolate |
| rsh, rlogin, rexec | TCP 512 to 514 | Host-based trust, clear text | SSH |
| SNMPv1 / v2c | UDP 161 | Shared community strings, clear text | SNMPv3 with auth and privacy |
| SMBv1 | TCP 445 | Known critical flaws | SMBv2 or later |
| VNC without auth | TCP 5900+ | Remote control without login | VNC with auth over a VPN, or RDP via gateway |

## How do you scan for legacy services?

Start inside the network. With [nmap](https://nmap.org/), scan your subnets for these ports and identify what answers:

```bash
nmap -sV -p 21,23,445,512-514,5900-5910 10.0.0.0/16 -oA legacy-tcp
sudo nmap -sU -p 69,161 10.0.0.0/16 -oA legacy-udp
```

Scan only networks you own or are authorised to test. UDP scans are slow; run them during quiet hours or per subnet.

For SMBv1 specifically, nmap's `smb-protocols` script reports which SMB dialects a host accepts. On Windows, `Get-SmbServerConfiguration | Select EnableSMB1Protocol` shows whether SMBv1 is enabled on a server.

Then check hosts directly. On Linux, look for installed packages (`telnetd`, `vsftpd`, `rsh-server`) and inetd or xinetd entries. Configuration management or endpoint tools can report this across a fleet.

## How do you see what the internet can see?

Attackers do not scan your internal network first; they look at what is exposed. Check your public IP ranges from outside:

- **Run an external scan** from a cloud host against your own public addresses.
- **Search internet scanners** such as Shodan or Censys for your IP ranges and domains. They show which services they have already indexed.
- **Include cloud assets.** Security groups opened "temporarily" are a common source of exposed Telnet, FTP and SMB.

Any legacy service reachable from the internet is priority one.

## How do you shut legacy services down safely?

1. **Identify the owner** and what depends on the service. Ask before switching off a file transfer that runs a nightly business process.
2. **Set up the replacement first** and test it: SSH with key-based login, SFTP accounts, SNMPv3 credentials in your monitoring tool.
3. **Disable and remove** the old service, not just stop it, so a reboot does not bring it back.
4. **Block the port** at host firewalls and the network edge.
5. **Isolate what cannot change.** Old network gear or industrial devices that only speak Telnet or SNMPv2c belong on a separate management network reachable only through a jump host. See our [network segmentation guide](/articles/network-segmentation-practical-guide/).
6. **Rotate credentials** that were ever used over clear-text protocols, since they may have been captured.

## How do you stop legacy services coming back?

<!-- UNIQUE INSIGHT -->
**Our take:** one-off clean-ups fail because legacy services come back through new appliances, restored images and "temporary" fixes. The control that sticks is a default-deny rule for these ports at the internet edge, plus a scheduled scan that alerts when any of them appears inside. That turns a project into a guardrail. It costs almost nothing and means that the next time a CVE like the telnetd flaw lands, your answer is "we have nothing listening," not an emergency weekend.

Also:

- **Bake hardening into images** so new servers start without these packages.
- **Add the checks to procurement.** Ask vendors whether appliances need Telnet, FTP or SNMPv2c, and prefer ones that do not.
- **Log and alert** on connections to these ports in your [SIEM](/articles/siem-log-management-best-practices/).

Removing legacy services is one of the cheapest steps toward [zero trust architecture](/articles/zero-trust-architecture-implementation/). It also shrinks the list of systems you have to rush to patch when the next [actively exploited vulnerability](/articles/how-to-use-cisa-kev-catalog-prioritize-patching/) is announced.

---
title: "What is a VPN? Network security for remote staff and branch offices"
description: "What is a VPN, how does it protect your business, and do you need one? A plain guide to network security for remote staff and branches in Nigeria."
date: 2026-12-16 08:00:00 +0100
category: Networking
author: Veltriq Alliance Team
---

A manager working from home needs to open a file on the office server. A branch in another city needs to reach the accounting system at head office. A sales rep wants to check stock from a hotel in Abuja. All three need to get into your business network from outside, and the internet was never designed to do that safely. This is the problem a VPN solves, and it is a core part of network security for any business with remote staff or more than one location.

This guide explains what a VPN is, the two main ways businesses use one, where VPNs fall short, and how to decide what your organisation needs.

## What is a VPN?

A **VPN (virtual private network)** creates a protected connection, often called a tunnel, between two points across the public internet. Everything that travels through the tunnel is **encrypted**, which means scrambled so that anyone intercepting it sees only unreadable data. Only the device at the other end can unscramble it.

Think of sending cash between two offices. You could hand it to a courier in an open envelope, or you could place it in a locked box that only the receiving office can open. A VPN is the locked box.

A VPN also makes a remote device behave as if it were plugged into the office network. A laptop in Port Harcourt can reach the same file server, printer or internal application as a desk in Ikeja, without those systems being exposed directly to the internet.

## The two common types of business VPN

### Remote access VPN

This connects an individual user to the office. The user starts a small program on their laptop or phone, signs in, and the tunnel opens to your firewall. It suits staff who work from home, travel often or need access while off site.

### Site-to-site VPN

This permanently links two networks, for example head office and a branch, or your office and a cloud environment. Staff do nothing: the firewalls or routers at each location keep the tunnel up, and the branch simply sees head office systems. It is a common, affordable way to connect remote branches that have ordinary internet links.

For businesses with many branches, larger networks sometimes move to SD-WAN, which manages several links centrally, but a site-to-site VPN is often the right starting point.

## Why a VPN matters for network security

- **Protection on untrusted networks.** Hotel, airport and cafe Wi-Fi can be watched or imitated by others. A VPN keeps your traffic unreadable on those networks.
- **No need to expose internal systems.** Without a VPN, the only way to reach an internal server from outside is to open it to the internet, which attackers constantly scan for.
- **One controlled entry point.** Access goes through your firewall, where you can require a login, apply rules and keep logs.
- **Support for compliance.** If staff handle personal data remotely, encrypted access is one reasonable safeguard under the Nigeria Data Protection Act 2023 (NDPA). Our [NDPA compliance checklist](/blog/ndpa-compliance-checklist-small-medium-businesses/) covers the wider picture.

## What a VPN does not do

A VPN is often oversold. Be clear about its limits:

- **It does not make a device safe.** If a laptop already has malware, the VPN may carry that infection straight into your network.
- **It does not stop stolen passwords.** If an attacker has a staff member's VPN login, the tunnel works just as well for them. This is why a second sign-in step matters; see our guide to [multi-factor authentication](/blog/multi-factor-authentication-for-business/).
- **It usually gives broad access.** A traditional VPN often places the user inside the whole network, rather than only the systems they need.
- **It is not a privacy tool for your staff's personal browsing.** Consumer VPN apps sold to individuals are a different product and are not a substitute for a business setup.

Poorly maintained VPN equipment is a favourite target for attackers, so the device needs regular updates like any other firewall. See our explanation of [what a firewall is](/blog/what-is-a-firewall-firewall-installation-lagos/) for what to check.

## Does your business need a VPN?

You probably do if any of these apply:

1. Staff regularly work from home or travel and need internal systems.
2. You have branches that must reach servers or applications at head office.
3. You run software on a server in your own office or server room that is not meant to be public.
4. You connect to a cloud environment and want the link kept private.

You may need less if almost everything you use is already in the cloud, such as Microsoft 365 and online accounting, and is protected by strong sign-in with multi-factor authentication. In that case, staff are not reaching into your network at all, and a VPN adds cost without much benefit.

## A VPN checklist before you buy

- **Count real users.** Check how many people will connect at the same time, and that your firewall is rated for that load.
- **Check your internet links.** A VPN is only as reliable as the connection beneath it. Fibre cuts and unstable links at a branch will break tunnels, so consider a backup link for important sites.
- **Insist on multi-factor authentication** for every remote user.
- **Limit access.** Give people only the systems their job needs, not the whole network.
- **Check device health.** Where possible, allow only company-managed laptops with up-to-date protection.
- **Plan for power.** A branch firewall or router that loses power also drops the tunnel, so put it on a UPS.
- **Assign an owner.** Someone must apply updates, review logs and remove access when staff leave.

## Beyond the traditional VPN

Many organisations are now moving towards zero-trust access, where each user is checked for each application, rather than being trusted once they are inside. Firewall vendors such as Sophos, Cisco and Huawei, and cloud providers such as Cloudflare and Microsoft, offer versions of this. It is worth considering as you grow, but a well-run VPN with multi-factor authentication remains a sound, practical choice for most small and medium businesses today.

## Getting it set up properly

A VPN is straightforward in principle but easy to configure badly. If you want remote access or branch connections that are secure and dependable, talk to our team about [networking and connectivity](/services.html#networking), or see how we approach [cyber security](/services.html#security). You can also [contact us](/contact.html) to discuss your branches and remote working needs.

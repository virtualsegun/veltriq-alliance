---
title: "Internet redundancy: keeping your business online when a fibre link fails"
description: "Internet redundancy keeps your office working when a fibre link fails. Learn how dual links, failover and SD-WAN protect Nigerian businesses from downtime."
date: 2026-12-23 08:00:00 +0100
category: Networking
author: Veltriq Alliance Team
---

It is a Tuesday morning and nobody can load the accounting system. Card payments are failing at the till, video calls have frozen and the phones, if they run over the internet, have gone quiet. The cause is rarely something inside your office. More often, a contractor digging a road has cut a fibre cable, or your provider has a fault upstream that nobody can fix for hours.

**Internet redundancy** is the practice of having more than one way to reach the internet, so that when one link fails, another takes over. For businesses in Lagos and across Nigeria, where fibre cuts, road works and power problems at provider sites are a fact of life, it is one of the most sensible investments in business continuity. This guide explains how it works and how to plan it without overspending.

## Why a single internet link is a single point of failure

Most small offices have one provider and one connection. That connection depends on a chain of things: the cable into your building, the provider's local equipment, its backbone links, and the power supply at each point. A failure anywhere in the chain takes you offline, and you cannot fix it yourself.

Ask what an hour offline costs you. Add up staff who cannot work, sales or card transactions you cannot process, cloud systems you cannot reach and customers you cannot answer. Many organisations find that a few hours of downtime costs more than a year of a backup link.

## The main ways to build redundancy

### 1. A second link from a different provider

The simplest approach is two connections from two providers. If one provider has an outage, the other usually does not. Ask each provider where its cable enters your building and which route it takes. Two providers that share the same duct, or lease capacity from the same upstream carrier, can fail together.

### 2. Mixing link types

Combining different technologies reduces shared risk. A common pairing is a fibre primary link with a fixed wireless or licensed radio link, or a 4G/5G mobile connection as a backup. A mobile backup is usually slower and may have data limits, but it can keep essential systems working while the main link is repaired.

### 3. Failover and load balancing

Two links only help if your equipment can use them intelligently. A **router or firewall with dual WAN** support (WAN simply means the connection out to the wider internet) monitors each link. There are two common modes:

- **Failover.** One link carries all traffic. If it fails, traffic switches automatically to the backup, usually within seconds.
- **Load balancing.** Both links are used at once, with traffic shared between them, and either one can carry the load alone if the other fails.

Many business firewalls and routers from vendors such as Cisco, Huawei, Sophos and Ruijie include dual WAN features, so you may not need extra equipment, only the right configuration.

### 4. SD-WAN for multiple branches

If you have several branches, **SD-WAN** (software-defined wide area network) software can manage several links at each site and choose the best path for each type of traffic, for example sending voice calls over the healthiest link. It is worth considering once you have more than a couple of branches, and we will cover it in more detail in a later post.

## Planning your redundancy: a practical checklist

Before you buy a second link, work through these points:

- **Identify critical services.** Which systems must stay up: payments, email, cloud accounting, VoIP, remote access for staff?
- **Decide what the backup must carry.** Often the backup link only needs to support essential work, not everyone streaming video.
- **Check physical routes.** Ask providers about separate cable entry points and routes where possible.
- **Check the power.** A backup link does not help if the router, switch or radio equipment loses power. Place network equipment on a UPS, as discussed in our guide to [choosing a UPS](/blog/choosing-a-ups-power-protection-sizing-runtime-batteries/).
- **Plan for security.** A second link means a second path into your network. Keep the same firewall rules and monitoring on both.
- **Review your IP addresses and services.** Services hosted in your office, such as a VPN or a web server, need extra planning so they stay reachable when traffic switches links.
- **Watch the cost in naira.** Compare monthly fees, installation costs and data caps. A modest mobile backup plan is often a cost-effective starting point.

## Testing: the step most people skip

A backup link that has never been tested is a guess. Once it is installed:

1. Unplug the primary link during a quiet period and confirm that traffic switches over.
2. Check that key applications, such as payments, VoIP and your VPN, still work on the backup.
3. Plug the primary link back in and confirm that traffic returns.
4. Repeat the test every few months, and after any change to the network.

It is also worth setting up alerts, so that you are told when a link is down rather than discovering it later. Our post on [signs your business network needs an upgrade](/blog/signs-your-business-network-needs-an-upgrade/) covers other warning signs to watch for, and monitoring tools can report on link health around the clock.

## Common mistakes to avoid

- **Two providers, one route.** Redundancy on paper that shares the same cable path is not redundancy.
- **No power protection.** The links are fine, but the router has lost power.
- **Backup too small.** A very slow backup may technically work but be unusable for real tasks.
- **Forgetting remote branches.** Small branches often have a single link and are left out of planning, even though they handle customers.
- **Never reviewing.** Needs change as you add cloud systems and staff. Review your design at least once a year.

## Getting started

You do not need to solve everything at once. Start by listing your critical services, find out how much an hour of downtime costs, and add a second link or a mobile backup for the most important site first. Then test it.

Veltriq Alliance designs and supports business networks, including multi-link internet connections, failover and network monitoring, as part of our [networking services](/services.html#networking). If you would like us to review how resilient your connection is today, [contact us](/contact.html?service=networking).

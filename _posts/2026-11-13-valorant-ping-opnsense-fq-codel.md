---
layout: post
title: "Fixing My Valorant Ping with FQ-CoDel in OPNsense"
date: 2026-11-13 00:00:00 +1100
categories: [Homelab, Networking]
tags: [opnsense, networking, bufferbloat, qos, gaming, valorant]
seo_title: "Fixing Valorant Ping Spikes with OPNsense FQ-CoDel"
description: "How I fixed Valorant ping spikes during uploads with a 19 Mbit/s FQ-CoDel shaper in OPNsense, and checked latency while the connection was saturated."
image:
  path: /assets/img/headers/valorant-ping-opnsense-fq-codel.webp
  alt: "Valorant and OPNsense logos beside a green Wi-Fi icon, with the text Valorant, OPNsense and Ping"
---

Valorant was lagging whenever my internet upload was busy. I have a homelab running in the same house, so there is usually something moving data around. Having to think about what is uploading while we play gets annoying quickly.

My connection has 20 Mbit/s of upload bandwidth. Filling that was enough to push latency into the hundreds of milliseconds. On 7 November, I added an FQ-CoDel traffic shaper in OPNsense and set the upload pipe to 19 Mbit/s. The lag cleared up, and the upload could keep running while we played.

## What was happening to the ping

The problem was bufferbloat. When traffic arrives faster than a link can send it, packets wait in a queue. If that queue gets too deep, new packets spend far too long waiting to leave. A busy upload can put the game's traffic in that queue too.

The connection could still move plenty of data while the game felt awful. Its small packets were waiting too long to get through. The [OPNsense bufferbloat guide](https://docs.opnsense.org/manual/how-tos/shaper_bufferbloat.html) describes this exact problem, including the effect on games and voice calls.

## The change in OPNsense

I already use OPNsense as my router and have written about [sending its logs to Loki and Grafana](/posts/opnsense-logging-loki-grafana/). For this fix, I went to **Firewall → Shaper** and configured the upload pipe and rule:

| Setting | My configuration |
|---|---|
| Upload pipe bandwidth | 19 Mbit/s |
| Scheduler | FlowQueue-CoDel |
| Rule interface | WAN |
| Rule direction | Out |
| Rule target | The upload pipe |

The rule matters because creating a pipe alone does not put traffic through it. In this case, the rule catches traffic leaving through WAN and sends it through the upload shaper.

The bandwidth setting puts the limit slightly below my 20 Mbit/s upload capacity. That gives OPNsense room to manage the queue before traffic piles up at the upstream bottleneck. I am giving up a little peak upload throughput to keep the connection responsive while it is busy.

19 Mbit/s is the value that worked here. If your upload capacity is different, that number needs to be different too. The [OPNsense guide includes the setup and tuning procedure](https://docs.opnsense.org/manual/how-tos/shaper_bufferbloat.html); measure your connection and check latency under load when choosing the rate.

## What FQ-CoDel does for the game

FQ-CoDel separates traffic into flow queues and schedules packets between them. A large transfer can keep moving without making every small flow wait behind its entire backlog. CoDel handles persistent queue delay by dropping packets, or marking them when ECN is enabled and supported, to signal congestion. The algorithm is described in [RFC 8290](https://www.rfc-editor.org/rfc/rfc8290.html).

FQ-CoDel does not need to recognise Valorant to help. It keeps small flows responsive while a bulk transfer is using the connection, so I did not need a Valorant port list.

## Checking it with the upload still running

I checked latency with the upload still saturated. An idle connection would miss the condition that caused the lag.

With the shaper enabled, the recorded TCP handshake latency stayed around 10 ms under that load. Without shaping, the same load pushed latency into the hundreds of milliseconds.

That 10 ms came from a TCP connection check. I did not record a before-and-after series from Valorant's ping counter, but the upload-related lag we were feeling in the game stopped too.

The distance to a game server and the route through the ISP still affect in-game ping. Shaping fixed the extra delay from a busy upload on my connection; it cannot guarantee 10 ms to every server.

## The short version

- A full upload was causing bufferbloat and making Valorant lag.
- A 19 Mbit/s FQ-CoDel pipe on my 20 Mbit/s upload, matched by a WAN/out rule, fixed that problem.
- The recorded connection check stayed around 10 ms with the upload saturated. That measurement is separate from Valorant's in-game ping.
- Test while the connection is busy. That is when this problem shows up.

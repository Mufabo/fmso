---
title: "Cloud Gaming and Remote Desktop Streaming: Rent the Frames or Stream Your Own PC"
date: 2026-12-09
draft: false
description: "How cloud gaming and low-latency remote desktop streaming work, what changed in 2026 (hour caps on GeForce NOW, Xbox Cloud Gaming and Shadow), and how to self-host your own game streaming with Steam Remote Play, Sunshine and Moonlight, Apollo, Parsec or Wolf in containers."
summary: "Cloud gaming spent 2026 putting a meter on the clock: GeForce NOW, Xbox Cloud Gaming and Shadow all introduced hour caps. Meanwhile, self-hosted streaming with Sunshine, Moonlight and friends has never been better. Here is how game streaming works under the hood, what the commercial services offer now, and how to turn your own PC into a private cloud gaming server."
tags: ["cloud gaming", "game streaming", "remote desktop", "sunshine", "moonlight", "parsec", "geforce now", "xbox cloud gaming", "self-hosting", "docker", "linux"]
---

"Cloud gaming" and "remote desktop" sound like two different things. One is a consumer subscription that lets you play Cyberpunk on a phone; the other is what IT uses to fix your laptop. Under the hood they are the same idea: a powerful computer somewhere renders frames, compresses them into a video stream, and sends them to a thin client that sends keyboard, mouse and controller input back.

The difference is who owns the powerful computer. You can **rent the frames** from a service like GeForce NOW or Xbox Cloud Gaming, **rent a whole machine** from someone like Shadow, or **stream from a PC you already own** with tools like Sunshine and Moonlight, Steam Remote Play or Parsec.

2026 made that choice more interesting. The big cloud services all started metering playtime, while the open source self-hosting tools had one of their best years. This post covers how game streaming actually works, where the commercial services stand at the end of 2026, and how to build your own.

## How game streaming works

Every game streaming system, commercial or self-hosted, runs the same loop dozens of times per second:

1. **Render.** The host GPU renders a frame of the game.
2. **Capture.** The streaming host grabs that frame, ideally straight from GPU memory without a copy through the CPU.
3. **Encode.** The GPU's hardware video encoder (NVENC on NVIDIA, AMF/VCN on AMD, Quick Sync on Intel) compresses the frame with H.264, HEVC (H.265) or AV1.
4. **Send.** The compressed frame goes over the network, usually over UDP, because a late packet is worse than a lost one.
5. **Decode.** The client's hardware decoder turns it back into a picture.
6. **Display.** The client shows it on screen.
7. **Input.** Meanwhile the client sends your inputs back to the host, which feeds them into the game as if a local controller were plugged in.

The quality of the experience is almost entirely about **latency**: the time between pressing a button and seeing the result. Each step above adds a few milliseconds. On a good wired home network, the streaming overhead on top of the game's own latency can be in the region of 10 to 20 ms, which most people can't feel outside of competitive shooters. Over the internet to a data centre, network round-trip time is added on top, and that depends mostly on how far away the server is and how good your connection is.

A few rules of thumb fall out of this:

- **The network matters more than the GPU.** A wired Ethernet connection, or a clean 5 GHz / 6 GHz Wi-Fi link, makes far more difference than a faster graphics card.
- **Codec choice is a trade-off.** H.264 decodes on anything. HEVC gives better quality at the same bitrate. AV1 is better still, but needs a recent GPU on the host (NVIDIA RTX 40 series, AMD RX 7000, Intel Arc or newer) and an AV1 hardware decoder on the client.
- **Bitrate is cheap on a LAN and expensive over the internet.** At home you can push 50 to 150 Mbit/s for near-lossless 4K. Remotely you're limited by your upload speed.

### Game streaming vs. classic remote desktop

Classic remote desktop protocols like RDP and VNC were designed for office work: they send drawing commands or changed screen regions, and they're very efficient when most of the screen stays still. That falls apart when the whole screen changes 60 or 120 times per second, as it does in a game.

Game streaming tools take the opposite approach: they treat the screen as video, always. That's wasteful for a spreadsheet, but it gives consistent latency and frame pacing for anything that moves. It's also why tools like Parsec and Apollo have become popular for **non-gaming** work too: video editing, 3D work, and anyone who wants a remote desktop that feels local.

## The commercial services in late 2026

### The theme of the year: hour caps

The headline story of 2026 is that "unlimited" cloud gaming ended.

**GeForce NOW** started it. From 1 January 2026, almost all Performance and Ultimate subscribers are limited to 100 hours of play per month, with paid top-ups beyond that[^1]. New subscribers had been under the cap since early 2025; existing ones had a 12-month exemption that ran out at the start of 2026[^2]. Only long-time Founders members with continuous memberships are exempt[^2].

**Xbox Cloud Gaming** followed in November. Microsoft announced on 3 September 2026 that Game Pass would switch to monthly cloud allowances from November: 15 hours on Ultimate, 10 on Premium and 5 on Essential[^3][^4]. Microsoft says the change affects about 4% of Game Pass subscribers[^5]. Xbox also started selling cloud playtime packs to people without Game Pass, tested first with Xbox Insiders in October at introductory prices of $3.99 for 10 hours, $7.99 for 25 hours and $11.99 for 50 hours[^6].

**Shadow**, the French cloud PC provider, introduced cheaper "Lite" plans on 23 July 2026 with a 120-hour monthly cap. Its standard plans have a 210-hour cap for new subscribers[^7].

The reason is simple economics. A cloud gaming session ties up a real GPU in a data centre for as long as you play. A small number of heavy users can cost far more than they pay, and the hour caps are the services admitting it.

### GeForce NOW: rent the frames

GeForce NOW doesn't sell games. You connect your own libraries from Steam, Epic, Ubisoft Connect and other stores, and NVIDIA runs the supported games on its servers. It comes in three tiers: Free (with ads), Performance at $9.99/month and Ultimate at $19.99/month[^8]. Since a rollout that began in September 2025, Ultimate runs on Blackwell RTX 5080-class hardware with the full DLSS and frame generation feature set[^9]. Session length also grows with the tier, from one hour on Free up to eight hours on Ultimate[^10].

**Good for:** people who own games on PC storefronts but not a gaming PC, and who play less than about 100 hours a month.

### Xbox Cloud Gaming: part of Game Pass

Xbox Cloud Gaming streams games from the Game Pass catalogue rather than from your own library. After a price cut in April 2026, Game Pass Ultimate costs $22.99/month in the US[^11]. With the new 15-hour monthly allowance, cloud gaming is now clearly a side feature of Game Pass rather than a way to replace a console.

**Good for:** Game Pass subscribers who want to play a bit on a phone, tablet or TV away from the console.

### Shadow: rent the whole machine

Shadow is different from the services above: you don't get a game catalogue, you get a full Windows PC in a data centre with a dedicated GPU, and you can install anything you like on it, including games from any store, mods, emulators or work software[^12]. That flexibility costs more. Even the capped Lite plans launched at an effective $22.49 (Neo Lite) to $32.99 (Power Lite) a month, and that was with a year paid upfront at a launch discount. The standard plans cost more again[^7].

**Good for:** people who want a real Windows PC they can do anything with, without buying the hardware.

### Others

**Boosteroid**, a Ukrainian-founded service, competes on price with its own data centre network[^13]. **PlayStation Plus Premium** includes cloud streaming of parts of the PlayStation catalogue. And everyone still remembers **Google Stadia**, which launched in November 2019 and shut down on 18 January 2023[^14]. Google refunded hardware and game purchases[^14], but the lesson stuck: if the service goes away, so does your access.

## Self-hosted streaming: your own cloud

If you already own a capable gaming PC, you can stream from it to any other screen in the house, or anywhere with a decent internet connection. The only recurring cost is electricity, there are no hour caps, and every game you own works, including mods and emulators.

### Steam Remote Play: zero setup

If all your games are on Steam, start here. Remote Play is built into the Steam client, and the free Steam Link app acts as the client on phones, tablets, TVs and other PCs. It can stream up to 4K and supports HEVC as well as H.264[^15]. Non-Steam games can be streamed too, once you add them to your library as shortcuts. The trade-off is fewer tuning options than the dedicated tools below.

Steam also has **Remote Play Together**, which is the easiest way to play local co-op games with friends over the internet. Only the host needs to own the game. Friends join from their own Steam client, or from a browser link without a Steam account, and up to four players are supported (more on fast connections)[^16].

Valve is betting heavily on this kind of streaming. Its **Steam Frame** VR headset, which launched on 14 September 2026, is explicitly "streaming-first": it ships with a dedicated 6 GHz Wi-Fi 6E adapter for the PC, and uses eye tracking for **foveated streaming**, sending the highest quality only to where you're looking[^17][^18]. That also applies to ordinary flat-screen Steam games played inside the headset, not just to VR titles.

### Sunshine and Moonlight: the open source standard

The most popular self-hosted setup is a pair of open source projects:

- **Moonlight** is the client. It started life as an open source reimplementation of NVIDIA's GameStream protocol, the technology behind the NVIDIA Shield, and runs on Windows, macOS, Linux, Android, iOS, Apple TV, the Steam Deck and more[^19].
- **Sunshine** is the host. It started under the LizardByte project, and its repository now lives in the `SunshineStream` organisation on GitHub. It runs on the gaming PC, captures the screen, encodes with the GPU and streams to Moonlight. Unlike NVIDIA's original GameStream, it supports AMD, Intel and NVIDIA GPUs, with software encoding as a fallback. It's GPL-3.0 licensed[^20].

When NVIDIA retired GameStream in early 2023, Sunshine became the default replacement, and it has kept improving since. The May 2026 release alone brought Vulkan-based encoding and PipeWire and KWin capture on Linux, ARM64 support and signed installers on Windows, a signed macOS package with audio capture, a modernised web UI with per-client access control, and split-frame encoding on GPUs with more than one NVENC unit[^21].

Both projects also had a busy year for security. Sunshine published security advisories in May and September 2026, among them an authentication bypass through improper client certificate validation, and an out-of-bounds heap write from malformed input packets[^22]. Moonlight Qt 6.2.0 fixed a heap buffer overflow that a malicious host could trigger in versions 6.1.0 and earlier[^23]. Keep both ends updated.

### Apollo and Artemis: virtual displays

The most annoying thing about classic game streaming is resolution. If your PC is plugged into a 4K monitor and you stream to a 1080p phone in portrait mode, you either get letterboxing or end up fiddling with display settings every time.

**Apollo**, a Sunshine fork by ClassicOldSong, solves this with a built-in virtual display. When a client connects, Apollo creates a virtual monitor that matches the client's resolution, refresh rate and HDR setting, and removes it again when you disconnect[^24]. It pairs with **Artemis**, the same author's Moonlight fork for Android, which adds matching client-side controls. Features like the virtual display, OTP pairing and clipboard sync only work against an Apollo host[^25]. The catch is that the virtual display relies on the SudoVDA driver and works only on Windows[^24]. The author has also said Apollo and Artemis will eventually stop being compatible with upstream Sunshine and Moonlight[^24].

The fork has itself been forked: **Helios** is a community fork of Apollo whose main goal is a native virtual display on Linux and Wayland[^26], and there are smaller scripts that replicate the same behaviour on KDE Plasma or Hyprland with a headless monitor[^27].

### Parsec: polished, but proprietary

**Parsec**, owned by Unity since 2021, is a proprietary peer-to-peer remote desktop and game streaming tool. It's known for low latency, easy NAT traversal (no port forwarding needed) and a good experience for remote co-op, where friends connect to your PC to play local multiplayer games over the internet. Unlike Steam's Remote Play Together, that works for any game, not just Steam games. Hosting is only supported on Windows and macOS; on Linux, Parsec is a client only[^28]. The free Personal plan is licensed for personal, non-commercial use only; commercial use needs a Teams or Enterprise plan[^29].

### Wolf and Games on Whales: streaming from containers

This is the option that will appeal to the Kubernetes crowd. **Games on Whales** is a project to stream games and other graphical applications running in Docker containers with hardware acceleration[^30]. Its streaming server, **Wolf**, speaks the Moonlight protocol, but instead of streaming a single desktop it starts a preconfigured container (Steam, Firefox, RetroArch and others) for each client and streams that[^31].

That means **one machine can serve several players at once**, each in their own isolated session, with games running as low-privilege containers[^32]. You can even encode on an integrated GPU while the game runs on the dedicated one[^33]. Configuration lives in a single file that controls the encoding pipelines, GPU settings and Docker or Podman details[^32]. Wolf's management API only listens on a Unix socket by default, and its documentation warns that exposing it is highly dangerous, since the API can pair clients and run arbitrary commands[^34].

It's a natural fit for a homelab: a single beefy GPU server in a rack, and every TV, laptop and handheld in the house as a thin client.

## Comparison

| | Type | Cost | Your own games? | Hour cap | Open source |
| --- | --- | --- | --- | --- | --- |
| **GeForce NOW** | Cloud, rent the frames | Free / $9.99 / $19.99 per month | Yes, from supported stores | 100 h/month (paid tiers) | No |
| **Xbox Cloud Gaming** | Cloud, catalogue | Part of Game Pass ($22.99 for Ultimate) | Game Pass catalogue | 5 / 10 / 15 h/month | No |
| **Shadow** | Cloud, rent a PC | Lite from ~$22–33/month (annual); standard plans more | Anything you install | 120 h (Lite), 210 h (standard) | No |
| **Steam Remote Play** | Self-hosted | Free | Steam library, plus added shortcuts | None | No |
| **Sunshine + Moonlight** | Self-hosted | Free | Anything on your PC | None | Yes (GPL-3.0) |
| **Apollo + Artemis** | Self-hosted | Free | Anything on your PC | None | Yes (GPL-3.0) |
| **Parsec** | Self-hosted (Windows/macOS host) | Free for personal use | Anything on your PC | None | No |
| **Wolf / Games on Whales** | Self-hosted, containers | Free | Containerised apps | None | Yes (MIT) |

## Setting up self-hosted streaming well

Whatever host you choose, the same handful of things decide whether it feels local or laggy:

- **Wire the host.** The gaming PC should always be on Ethernet. Ideally the client is too; otherwise use 5 GHz or 6 GHz Wi-Fi close to the access point.
- **Use hardware encoding.** Make sure the host is using NVENC, AMF/VCN or Quick Sync, not software encoding. Software encoding eats CPU and adds latency.
- **Pick the best codec both sides support.** AV1 if host and client can do it in hardware, otherwise HEVC, with H.264 as the fallback.
- **Match resolution and frame rate to the client.** Streaming 4K to a 7-inch handheld wastes bandwidth and encoder time. Apollo's virtual display, or a dedicated headless display on Linux, makes this automatic.
- **Don't open ports for remote access.** Rather than port-forwarding Sunshine to the internet, put host and client on the same WireGuard-based VPN: Tailscale (or its self-hosted control server Headscale), or plain WireGuard. You get encryption and authentication for free, and only devices you control can reach the host. Sunshine's 2026 authentication bypass is a good reason not to rely on its own login alone[^22].
- **Keep both ends updated.** Sunshine and Moonlight have both shipped security fixes this year[^22][^23].
- **Enable Wake-on-LAN, and plan how to send it.** Moonlight can wake a sleeping host on the same network, so the PC doesn't need to run all day. The magic packet is a local broadcast, though, and doesn't cross a routed VPN like Tailscale. To wake the PC from outside, you need an always-on device on the home network to send the packet for you, such as a Raspberry Pi or your router, which you reach over the VPN[^35].

## Which one should you pick?

- **You don't own a gaming PC and play casually:** GeForce NOW, as long as you stay under 100 hours a month.
- **You already pay for Game Pass Ultimate:** use Xbox Cloud Gaming for the odd session away from the console; 15 hours a month won't replace it.
- **You need a full Windows machine, not just games:** Shadow.
- **You own a gaming PC and play mostly Steam games at home:** Steam Remote Play.
- **You own a gaming PC and want the best quality and flexibility:** Sunshine and Moonlight.
- **You stream mostly to phones, tablets or handhelds from Windows:** Apollo and Artemis, for the automatic virtual display.
- **You want friends to join your local co-op games remotely:** Steam Remote Play Together for Steam games, Parsec for everything else.
- **You run a homelab and want several people on one GPU server:** Wolf and Games on Whales.

## Closing thoughts

Cloud gaming in 2026 has settled into what it probably always had to be: a good way to play occasionally without the hardware, priced by the hour like any other cloud resource. That's a reasonable product, but it's not the "end of the gaming PC" that Stadia promised in 2019.

The more interesting development is on the other side. Your own PC is now a perfectly good cloud gaming server, the software to run it is free and open source, and it keeps getting better: virtual displays, AV1, container-based multi-user hosting, and even dedicated hardware like the Steam Frame built around streaming from a PC you own. If you have a gaming PC sitting idle while you're on the couch, in bed or away from home, it's worth an afternoon to set it up.

## References

[^1]: [GeForce Now's 100-hour monthly game streaming limit kicks in for (almost) everyone in 2026](https://9to5google.com/2025/12/23/nvidia-geforce-now-100-hour-limit-2026/), 9to5Google.
[^2]: [Nvidia imposes 100-hour monthly cap to GeForce Now users](https://respawn.outlookindia.com/amp/story/gaming/gaming-news/nvidia-imposes-100-hour-monthly-cap-to-geforce-now-users), Outlook Respawn.
[^3]: [Upcoming Changes to Xbox Cloud Gaming](https://news.xbox.com/en-us/2026/09/03/xbox-cloud-gaming-changes/), Xbox Wire, 3 September 2026.
[^4]: [Xbox to cap cloud gaming hours for Game Pass subscribers](https://www.gamedeveloper.com/cloud/xbox-to-cap-cloud-gaming-hours-for-game-pass-subscribers), Game Developer.
[^5]: [Microsoft's recent decisions paint a clear picture: Xbox Cloud Gaming is no longer the future the company once promised](https://windowscentral.com/gaming/xbox/microsoft-clearly-doesnt-see-much-of-a-future-for-xbox-cloud-gaming), Windows Central.
[^6]: [Xbox Previews Pay-As-You-Go Cloud Gaming Starting At 10 Hours For $3.99](https://hothardware.com/news/xbox-previews-pay-as-you-go-cloud-gaming), HotHardware; see also [Xbox Reveals Prices for Cloud Gaming Packs as Game Pass Subscribers Face Monthly Limits](https://beebom.com/xbox-cloud-gaming-pack-prices-revealed/), Beebom.
[^7]: [Shadow PC Lite launches with lower prices and 120 monthly hours](https://clouddosage.com/shadow-pc-lite-launches-with-lower-prices-and-120-monthly-hours/), Cloud Dosage, 24 July 2026; caps also in [What is fair use on Shadow PC?](https://support.shadow.tech/hc/en-us/articles/49466532218385-What-is-fair-use-on-Shadow-PC), Shadow support.
[^8]: [NVIDIA GeForce Now at GDC 2026](https://www.windowscentral.com/hardware/nvidia/nvidia-geforce-now-new-gdc-2026), Windows Central.
[^9]: [GeForce NOW Brings RTX 5080 Power to the Ultimate Membership](https://blogs.nvidia.com/blog/geforce-now-thursday-gamescom-2025), NVIDIA blog.
[^10]: [GeForce NOW memberships](https://www.nvidia.com/en-us/geforce-now/memberships/), NVIDIA.
[^11]: [Xbox Game Pass Ultimate with cloud gaming gets a price cut](https://9to5google.com/2026/04/21/xbox-game-pass-ultimate-price-cut/), 9to5Google; official announcement on [Xbox Wire](https://news.xbox.com/en-us/2026/04/21/xbox-game-pass-update/).
[^12]: [Shadow PC](https://shadow.tech/), Shadow.
[^13]: [Boosteroid](https://boosteroid.com/), Boosteroid.
[^14]: [Stadia Announcement FAQ](https://support.google.com/stadia/answer/9810862?hl=en), Google; launch date from [Google confirms Stadia is shutting down](https://www.nme.com/news/google-confirms-stadia-is-shutting-down-3319876), NME.
[^15]: [Steam Remote Play](https://store.steampowered.com/remoteplay), Valve; 4K and HEVC streaming from Valve's [Steam Link app listing](https://apps.apple.com/gb/app/steam-link/id1246969117) on the App Store.
[^16]: [Remote Play Together](https://store.steampowered.com/together), Valve.
[^17]: [Valve Steam Frame: release date, price, specs](https://vr.org/steam-frame), VR.org.
[^18]: [Valve's Steam Frame VR headset is finally official](https://www.engadget.com/ar-vr/valves-steam-frame-vr-headset-is-finally-official-and-its-coming-in-2026-181909387.html), Engadget.
[^19]: [Moonlight Game Streaming](https://moonlight-stream.org/), Moonlight project.
[^20]: [SunshineStream/Sunshine](https://github.com/SunshineStream/Sunshine), GitHub.
[^21]: [Sunshine game streaming tool adds Vulkan encoding plus XDG PipeWire and KWin direct screencast capture](https://www.gamingonlinux.com/2026/05/sunshine-game-streaming-tool-adds-vulkan-encoding-plus-xdg-pipewire-and-kwin-direct-screencast-capture/), GamingOnLinux.
[^22]: [Sunshine security advisories](https://github.com/SunshineStream/Sunshine/security/advisories), SunshineStream on GitHub.
[^23]: [GHSA-5rvh-v25g-vrgv: Remote heap buffer overflow in Moonlight Qt H.264 SPS fixup path](https://github.com/moonlight-stream/moonlight-qt/security/advisories/GHSA-5rvh-v25g-vrgv), moonlight-stream on GitHub (CVE-2026-41210).
[^24]: [Apollo](https://github.com/ClassicOldSong/Apollo), ClassicOldSong on GitHub.
[^25]: [Artemis Android](https://github.com/ClassicOldSong/moonlight-android), ClassicOldSong on GitHub.
[^26]: [Helios](https://github.com/unjordi/Helios), GitHub.
[^27]: [sunshine-virtual-display](https://github.com/ImStillBlue/sunshine-virtual-display) and [sunshine-hyprland-virtual-display](https://github.com/jhonsnake/sunshine-hyprland-virtual-display), GitHub.
[^28]: [Parsec App for Linux](https://support.parsec.app/hc/en-us/articles/32381494397332-Parsec-App-for-Linux), Parsec support.
[^29]: [Parsec pricing](https://parsec.app/pricing), Parsec.
[^30]: [games-on-whales/gow](https://github.com/games-on-whales/gow), Games on Whales on GitHub.
[^31]: [Wolf: Apps](https://games-on-whales.github.io/wolf/stable/apps/index.html), Games on Whales.
[^32]: [Wolf documentation](https://games-on-whales.github.io/wolf/stable), Games on Whales.
[^33]: [Wolf README](https://github.com/games-on-whales/wolf), games-on-whales on GitHub.
[^34]: [Wolf API](https://games-on-whales.github.io/wolf/stable/dev/api.html), Games on Whales.
[^35]: [Making a Wake-on-LAN server using Tailscale, UpSnap, and Raspberry Pi](https://tailscale.com/blog/wake-on-lan-tailscale-upsnap), Tailscale blog.

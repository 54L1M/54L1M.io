---
short: network
title: "A street door and a staff corridor: how my laptop, desktop and server are wired"
date: 2026-12-21
author: Salim
summary: My server has one public door, nginx, for websites, and my three machines share a private corridor, Tailscale, that only they have keys to. What is reachable, by whom, and why.
categories: Config
tags:
  - tailscale
  - nginx
  - nixos
  - self-hosting
  - networking
cover:
  alt: A shop front with a highlighted street door that visitors walk up to, and a smaller staff door joined by dashed lines to a Tailscale hub, a laptop and a desktop
  caption: Visitors use the street door. My laptop and desktop come in by the staff door, through Tailscale.
  hidden: false
  hiddenInList: false
  hiddenInSingle: false
  image: network-cover.png
  relative: true
  responsiveImages: true
---

My VPS has one public door, nginx, that strangers use for websites. My three machines share a private corridor, Tailscale, that only they have keys to. Everything else is closed. That is the whole design, and the rest of this post is what follows from it.

[The previous post](/2026/12/one-nix-flake-for-my-laptop-my-desktop-and-my-server/) was about how the three machines are described, in one Nix flake. This one is about how they reach each other, and how the rest of the internet reaches them.

## The problem

Three machines in three places. A MacBook that moves around. A desktop at home, behind the router, with no public address. A VPS with one.

What I wanted from them was short: SSH into any of them from a café, websites that anyone can open, a nightly backup from the server to the desktop, and nothing else reachable from outside.

The old setup did about half of that. I reached the VPS by its public IP. The desktop was unreachable the moment I left the house. Every service on the VPS had its own port, and I had opened them one at a time and forgotten which.

The question this post answers is the one I could not answer then: what is open, to whom, and why.

## The mental model: a shop

The VPS is a shop. It has a **street door** that anyone can walk up to. Behind it stands a **receptionist** who reads the name you ask for and sends you to the right **counter**. The counters have no door of their own. The only way to one is past the receptionist.

Separately, my three machines share a **staff corridor**. Only they have a key to it, and the corridor goes with them wherever they are. Behind the shop, off the corridor, is a **back office** with a few things only staff use.

| In the shop | In my setup |
|---|---|
| The street door | The VPS's public address, ports 80 and 443 |
| The receptionist | nginx. Reads the domain name, forwards to the right app |
| The counters | The blog, my Git server (Gitea), a dashboard, an RSS bridge, visitor stats. Each listens on `127.0.0.1` only |
| The staff corridor | Tailscale, a private network between the Mac, the PC and the VPS |
| The staff key | My SSH key. Password login is off everywhere |
| The back office | Shell history sync, a page-change watcher, a subscription tracker. Reachable over Tailscale only |
| My house | The PC. No street door at all |

Two consequences fall out of this, and they decide everything else:

- **Websites use the street door.** A visitor never touches Tailscale and never needs to know it exists.
- **Everything I do to my own machines uses the corridor.** SSH to the PC from a café, the backup from the VPS to the PC, my shell history syncing between the Mac and the PC.

![A map of the three machines: a visitor on the internet reaching nginx on the VPS, nginx forwarding to the apps behind it, and dashed lines joining the Mac, the PC and the VPS over Tailscale](network-map.png)
*The blue line is the public internet. Dashed lines are the corridor.*

## What it does

Four journeys, from my side.

**A visitor opens the blog.** The browser asks DNS for `54l1m.io`, gets the VPS's address, and nginx answers on 443 with a Let's Encrypt certificate and serves the files. `git.example.com`, `example.net` and the others work the same way, except nginx forwards to an app on a local port. A request for a name nginx doesn't know gets no answer at all: no page, no TLS handshake, nothing.

**I SSH into the PC from anywhere.**

```console
$ ssh salim@pc
```

Tailscale's DNS turns `pc` into its private address, the packets go down an encrypted tunnel, and the PC's sshd checks my key. At home the same tunnel runs straight across the LAN.

**I deploy the VPS.**

```console
$ just deploy
```

This goes over public port 22, on purpose; more on that below. The VPS builds the new system itself. Then it is switched on in two steps: try it without making it permanent, open a fresh connection, make it permanent. If the new config breaks SSH, that second connection fails and a reboot from the provider's panel brings the old system back.

**The Gitea backup.** Every night at half past four Gitea writes one archive with its database, repos and config. Once a day the PC pulls it over the corridor with `rsync`, and keeps the newest 14. If the PC was off or in Windows, the job runs at the next boot.

## How it's built

**Tailscale** is a group chat for machines. A central server knows who is in the group and where they are, but the messages themselves go phone to phone, encrypted.

Each machine joins once with `tailscale up` and gets a fixed private address and a name. The coordination server hands out the public keys and current locations of the others. The machines then build WireGuard tunnels straight to each other; Tailscale's servers never see the traffic. If two routers refuse to let a tunnel through, traffic falls back to an encrypted relay, slower but still private.

In Go terms: the coordination server is service discovery, the control plane. The data plane is peer to peer.

This is why the PC needed it. Nothing on the internet can start a connection to a machine behind a home router. With Tailscale the PC connects outward, and the tunnel stays open.

**nginx** is one site file per app. Each app binds to `127.0.0.1`, so nginx is the only way in, and TLS, certificates and logs live in one place. In the flake, a service's file holds both the app and its nginx site, so adding a public service is one file.

**The back office** is newer, and I like it. Three services exist only for me: Atuin, which syncs shell history between the Mac and the PC; changedetection, which watches pages for changes; and Wallos, which tracks subscriptions. None of them has an nginx site or a firewall port. Instead, Tailscale Serve publishes each one on the VPS's tailnet name, with a real certificate:

```console
$ tailscale serve --bg --https=8888 http://127.0.0.1:8888
```

`tailscaled` holds the certificate, terminates TLS on the private address and forwards to the app on loopback. It answers inside the Tailscale daemon, before the firewall is consulted, so there is nothing to open. In the flake, a service asks for this with one line, and a small unit replays the list on every boot.

**What is open where**, in full:

| Machine | Port | Who can reach it | For |
|---|---|---|---|
| VPS | 80, 443 | Everyone | Websites, via nginx |
| VPS | 22 | Everyone, key only | SSH and deploys |
| VPS | 2222 | Everyone, key only | Git over SSH |
| VPS | UDP 41641 | Everyone | Tailscale, so tunnels to it are direct |
| VPS | 8888, 5000, 8282 | Tailscale only | The back office |
| VPS | 3000, 8080, 1200, and the rest | The VPS itself | The apps behind nginx |
| PC | 22 | Home LAN and Tailscale | SSH |

fail2ban bans an address for an hour after five failed logins. A third group of services has no door at all: the Obsidian Sync client, the GitHub mirror job and the job hunt bot only ever connect outward.

All of this is a list in a file. The firewall on the VPS is three lines of Nix.

## The decisions worth explaining

**SSH on the VPS stays public.** The template I started from has a switch that closes every port and leaves the server reachable over Tailscale only. I left it off. A deploy must never depend on Tailscale being up, because the thing most likely to break Tailscale is a deploy. Key only, no root, fail2ban, and I accept the noise in the log.

**The apps bind to localhost.** Nothing is reachable by port number. If I want to rate limit, add a login or read an access log, there is exactly one place to do it.

**The PC pulls; the VPS never pushes.** The PC is the machine that is often off, so it should be the one asking. And the public server holds no key that opens my home PC. If the VPS is ever compromised, the attacker gets a backup target that isn't there.

**No Cloudflare Tunnel.** The template offered it. I already had nginx, certificates and the corridor, so a tunnel would have been a second front door with a third party in the middle. It is the right tool if you don't have a public server. I do.

**Private services get a certificate too.** The back office could have been plain HTTP over Tailscale, since the tunnel is already encrypted. But browsers and clients behave better with HTTPS, and Tailscale Serve gives a real certificate for free. The cost was one setting in the admin console.

## What bites

**The PC is only reachable when it is on and booted into NixOS.** Not Windows. Half the time I want it, it is in the other half.

**The backup has a gap it can't see.** The VPS keeps three days of dumps. If the PC is off for longer than that, the dumps from the gap are gone before it fetches them.

**The backup job has the VPS's Tailscale address written into it.** Remove the VPS from Tailscale and add it again, and the address changes. The job then fails every ten minutes until I notice.

**Key expiry.** Tailscale keys expire after 180 days unless you switch that off per machine. I did for the PC and the VPS. A new machine will drop off the corridor quietly if I forget.

**Nobody has restored a Gitea dump yet.** Same confession as in the flake post, and it is still true.

## What it costs

Tailscale's free plan covers three machines with plenty to spare. The VPS I already pay for. No Cloudflare account, no second domain for private things, no VPN server of my own.

Time: joining the three machines was an afternoon in mid-November. Each public service is one file; each back-office service is one line.

## What I'd change

Test the restore.

The next thing I want is services at home. The plan is already written, and it is the same two questions. Private things, dashboards and file sync, go on the corridor and are never published. Anything public goes through the VPS: one more nginx site that forwards over Tailscale to the machine at home. The receptionist walks the visitor down the staff corridor to my house, and my home address never appears in DNS.

I would switch to Cloudflare Tunnel only if I dropped the VPS, or wanted their login gate in front of an app. It is the wrong tool for SSH to my own machines. That is what the corridor is for.

## Decide the groups first

The useful part of this is not Tailscale or nginx. It is the two questions I now ask about anything new on the server: is this for strangers, or for me? If for strangers, it gets a name and an nginx site. If for me, it gets a line in the back-office list and no port. The only other kind is a service that never listens at all, and that needs no door.

The nix repo is private because it holds addresses and names I'd rather not publish. The flake post has the shape of it, and [Tailscale's docs](https://tailscale.com/kb) have the rest.

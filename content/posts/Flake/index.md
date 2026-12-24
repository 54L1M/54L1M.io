---
short: flake
title: One Nix flake for my laptop, my desktop and my server
date: 2026-12-14
author: Salim
summary: How one Git repo of about 2,000 lines of Nix describes a MacBook, a NixOS desktop and a VPS, what I took from the template it started from, and what broke on the way from Ansible.
categories: Config
tags:
  - nix
  - nixos
  - nix-darwin
  - self-hosting
  - tailscale
cover:
  alt: The Nix snowflake logo in the middle, joined by dashed lines to a desktop computer, a laptop and a rack of servers
  hidden: false
  hiddenInList: false
  hiddenInSingle: false
  image: flake-cover.png
  relative: true
  responsiveImages: true
---

My MacBook, my desktop PC and my VPS are now described by one Git repo of about 2,000 lines of Nix. Adding a user, a package or a whole service to any of them is an edit and one command.

Two years ago I wrote [why Nix and nix-darwin are great for macOS](/2024/12/why-nix-and-nix-darwin-are-great-for-macos/). That post was about one machine and why. This one is about three machines and how.

It was not my idea. The setup started from a template by Dreams of Code, [dreamsofcode-io/nixos-vps](https://github.com/dreamsofcode-io/nixos-vps), and the video that goes with it, [Why I'm no longer using Docker (on a VPS)](https://youtu.be/zCzQ88aXV4g). Further down I compare the two honestly: what I took, what I left out and what I added.

## The problem

After that first post, the Mac was the only machine I could rebuild from a file.

The server was Ubuntu with Ansible playbooks. Ansible describes steps, not the result. The box drifted, and I was never sure what was actually on it.

The desktop was the third machine and had no setup I could reproduce at all.

Three machines, three ways of managing them, and the same facts written down three times: my user, my SSH keys, my shell tools. I wanted to write a fact once and have it be true everywhere.

The template is what made me start. It showed that the server could be done in an afternoon. Once the server was Nix, the other two were the obvious next step.

## What it does

Three examples, each a real change.

**A new SSH key works everywhere.** One line in `settings.nix`:

```nix
sshKeys = [
  "ssh-ed25519 AAAA... laptop"
  "ssh-ed25519 AAAA... desktop"
  "ssh-ed25519 AAAA... new-device"   # this line
];
```

After a rebuild, the laptop, the desktop and the server all accept it.

**A package on every machine.** One line in the shared package list:

```nix
environment.systemPackages = with pkgs; [
  neovim git ripgrep fd bat eza htop
  jq   # this line
];
```

**A new service on the server.** Last week I added a service that mirrors all my GitHub repos to my own Git server. It was one new folder in `services/` and one name in a list:

```nix
services = [
  "blog"
  "gitea"
  "gitea-mirror"   # this line
  "gitea-runner"
];
```

Remove the name and the service is gone on the next deploy.

The commands are `just mac`, `just pc` and `just deploy`. A fourth, `just check`, evaluates all three machines without building anything, which catches most mistakes in a few seconds.

![A terminal running just check: three nix eval commands, one for the Mac, one for the desktop and one for the server, each printing the path of the system it would build](just-check.png)
*`just check`: all three machines evaluated in about half a minute, nothing built.*

## Where it came from

The template is a starting configuration for a NixOS VPS on Hostinger, with encrypted secrets and optional Tailscale and Cloudflare Tunnel. I started from it. The server went from Ubuntu to NixOS in a day because of it, not because of me.

**What I took**

| From the template | In my repo |
|---|---|
| The hardware and boot config for this provider | Kept almost unchanged: 4 lines differ out of 76. I don't touch it |
| A helper that imports every `.nix` file in a folder | Identical, and now used for all three machines |
| `settings.nix` with hostname, SSH keys and password hash | Same idea, split in two: one shared by every machine, one for the server |
| An admin user with key-only SSH and no root login | Same rules, shared by the server and the desktop |
| Secrets with sops-nix, encrypted for my key and the server's own host key | Same. The bootstrap script is nearly untouched: 8 lines differ |
| A deploy script: build, copy, activate | Kept and extended, from 48 lines to 73 |
| A `modules/` folder and a `services/` folder | Same split |
| The stable NixOS channel for the server | Same |

**What I left out**

- Cloudflare Tunnel. My services sit behind nginx with their own certificates.
- The switch that closes every public port and leaves the server reachable over Tailscale only. I keep public SSH so that a deploy never depends on Tailscale.
- Joining Tailscale automatically with a key from the secrets file. I join each machine by hand, once.
- A Linux builder on the Mac. I build on the server.
- The tests. The template has them, for admin access, the secrets bootstrap, the deploy and module discovery. My repo has none. That is a step backwards.

**What I added**

- Two more machines in the same flake: the MacBook with nix-darwin, and the desktop with NixOS, Hyprland, an NVIDIA card and a declared disk layout.
- Shared modules in three layers, and one identity file for all machines. The template is one machine, so sharing was the new problem.
- Two channels in one flake: unstable for the machines I sit at, stable for the server.
- Twelve services, each its own file: this blog, a Git server with a CI runner, the GitHub mirrors, [the job hunt bot](/2026/11/i-built-a-bot-that-reads-job-postings-so-i-dont-have-to/), a dashboard, an RSS bridge and others.
- Services that stay off, with a warning, until their secret exists.
- A nightly dump of the Git server, pulled by the desktop.
- `just check`.

The parts that were hard to get right, booting on this provider, the secrets bootstrap and the deploy, are the parts I didn't write.

## How it's built

![A diagram of layers: settings.nix and modules/common span all three machines, modules/desktop spans the MacBook and the desktop, modules/nixos spans the desktop and the server, and each machine has its own hosts folder](layers.png)

```
flake.nix        three outputs: one nix-darwin config, two NixOS configs
settings.nix     the identity all three share: user, SSH keys, timezone
modules/
  common/        every machine
  desktop/       the two I work on
  nixos/         the two that run NixOS
hosts/
  mac/  pc/  vps/    only what is unique to each
```

It comes to about 50 files and 2,000 lines of Nix for all three machines.

The server's secrets are one encrypted file in the repo. Two keys can read it: mine, and the server's own SSH host key. Tailscale joins the three machines, so they reach each other by name from anywhere.

## The decisions worth explaining

**Layers by audience, not by topic.** The question for any line is "which machines need this?", and the folder structure answers it. I never have to choose between a `networking/` folder and an `ssh/` folder.

**Stable on the server, unstable where I sit.** I want new tools on the machines I use and no surprises on the one that serves things. One flake can hold both. The price is that a shared package has to exist on both channels.

**A service switches on when its secret exists.** sops keeps the names of the keys readable, so a module can check whether its token is in the file. If it isn't, the service stays off and the build prints a warning. A half-configured service never breaks a deploy.

**Build on the server.** A Mac can't build Linux packages for this server. The template's answer is a Linux builder on the Mac or a separate build machine. I changed the deploy script's default to build on the server itself and then activate. There is no build farm and no cross-compiling, and two cores are enough.

## What went wrong

**Flakes only see files that Git knows about.** A new file that isn't `git add`ed doesn't exist, and the error doesn't say so.

**The server kept the hostname `nixos`.** The provider's image holds on to it whatever the config says, so Tailscale needed its name set another way.

**A reinstalled server can't read its own secrets.** It gets a new host key, and the file has to be encrypted again for that key from the laptop.

**Tailscale keys expire after 180 days.** Servers drop off the network quietly unless you switch that off for them.

**The old Ansible repo had secrets in its Git history.** Moving to sops fixed the present, not the past. The old ones have to be rotated.

**Locking down the Git server broke a build.** When I made it login-only last week, a flake input that fetched from it anonymously stopped working. `just check` caught it before a deploy did.

**It needed a clean reinstall.** Moving from Ansible meant wiping the server. That was only possible because nothing on it was worth keeping. That is not always true.

## What it costs

Time, first. The server took a day on 11 November, thanks to the template. The three-machine flake came the day after, and the desktop followed within the week.

There is a learning curve that my first Nix post undersold. Nix errors are still hard to read.

Every change to the server is a deploy that asks for my password. That is slower than SSH and an editor, on purpose.

And state is the one thing the repo can't rebuild. For me that is the Git server's data, which is why there is a nightly dump and a pull to the desktop. I have not tested a restore yet.

## What I'd change

Test the restore. An untested backup is a hope.

Write tests, like the template has.

My dotfiles are still two systems, stow on the Mac and Home Manager on the desktop. One of them should win.

I'm not planning more machines. Three is where this pays off. I wouldn't do it for one.

## Several machines, one project

My first post said Nix makes one machine reproducible. The better claim is that it makes several machines one project.

The test I use now: if any of the three died today, how long until it's back? For two of them the answer is one command and a coffee.

My repo is private, because it holds addresses and names I'd rather not publish. The place to start is the same place I did: [dreamsofcode-io/nixos-vps](https://github.com/dreamsofcode-io/nixos-vps) and [the video](https://youtu.be/zCzQ88aXV4g).

*The Nix snowflake on the cover is by the NixOS project, used under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) and recoloured.*

---
short: p4
title: Ten small scripts that run my working day
date: 2026-12-01
author: Salim
summary: The bash scripts I wrote to start work, switch environments and check servers in one command each, how they became one tool, and what broke along the way.
categories: Config
tags:
  - bash
  - tmux
  - fzf
  - dotfiles
  - nixos
cover:
  alt: A pocket multi-tool with ten blades fanned open, one of them highlighted, and a command prompt on its handle
  hidden: false
  hiddenInList: false
  hiddenInSingle: false
  image: p4-cover.png
  relative: true
  responsiveImages: true
---

Every time I caught myself typing the same five commands to start work, switch a project's environment or check a server, I turned it into a small bash script. Four years later those scripts are one tool called `p4`, and I use it every day.

None of the scripts is clever. This post is about what they do, how they fit together, and the bugs that sat in them for years without me noticing.

## The problem

Starting work at my day job used to be a ritual. Open tmux. Make four windows: one for the editor, one for a shell, one for the server, one for the database. Activate the Python virtualenv in each of them. Load the env file in each of them. Start the database proxy. Then start working.

My own projects are the same ritual without the Python parts. The window setup has become a constant for me. I always want the same few windows in the same order, whatever the project is.

Switching context was worse than starting. Which cloud project am I pointed at? Which cluster? Which `.env` file is active in this pane? Getting one of those wrong is how you run something against the wrong place.

None of this is hard. All of it is friction, and friction is where mistakes come from. So I made a rule: the third time I type something, it becomes a script.

## What it does

A morning now looks like this.

```bash
p4m work
```

That one command builds the whole tmux session from a YAML file: the windows, the editor, the env file, the virtualenv, the database proxy.

![A tmux session named blog with four windows called code, shell, server and db, the editor open in the first one](p4m-session.png)
*One command later: four windows, the editor open, the status bar filled in.*

The first versions of `p4m` were fixed to my own preference, a set number of windows with set names. It was a script for one person with one habit. Later I rewrote it to read any layout from the config, and that's when it became useful for every project and not only the first one:

```yaml
x-layouts:
  dev: &dev
    - { name: code, editor: true }
    - { name: shell }
    - { name: server }
    - { name: db }

work:
  path: ~/work/project
  env_file: ~/work/project/.env
  global_commands:
    - "source ./.venv/bin/activate"
  windows: *dev

blog:
  path: ~/projects/blog
  windows:
    - { name: code, editor: true }
    - { name: shell }
```

Most of my sessions still point at the same layout. The difference is that it's now a choice in a config file and not a decision baked into the script.

Everything after that goes through one tmux menu on `prefix + Space`: switch environment, switch cloud project, switch cluster, start a proxy, tail logs. The status bar answers the questions I used to have to ask: which environment is active in this pane, which cluster I'm on and how many pods it has, whether I'm logged in, which proxies are up.

![A small menu in the middle of the terminal listing session manager, window manager, SQL proxy, Kubernetes context, cloud project, environment, logs and dotfiles](tmux-menu.png)
*The menu on `prefix + Space`. The status bar below shows the cluster and pod count, the cloud login, a running proxy and the active environment.*

At the end of the day `p4s` commits each changed file on its own and pushes. And this post reached the blog with `p4b publish`, which copies it out of my notes, sets the date and pushes. The push is the whole deploy: GitHub tells my server, the server pulls the repo and rebuilds the site, and the post is live about fifteen seconds later.

The whole list:

| Tool | What it does |
|---|---|
| `p4m` | Builds a tmux session from a YAML layout |
| `p4e` | Switches a project's `.env` profile |
| `p4g` | Switches cloud project and account |
| `p4k` | Switches Kubernetes context and namespace, browses pods |
| `p4p` | Starts and stops database proxies in the background |
| `p4l` | Tails logs from proxies, pods and server windows |
| `p4v` | Read-only status dashboard for a server |
| `p4s` | Commits each changed file separately and pushes |
| `p4n` | Scaffolds a new project with a Nix flake |
| `p4b` | Publishes a blog post from my notes |

![The output of the p4 command: ten tools with a one-line description each, then four meta commands](p4-list.png)
*`p4` with no arguments lists everything.*

## How it's built

![A diagram: p4 m blog and p4m blog both lead to bin/p4, which runs libexec/p4m.sh; that file reads its config, uses the shared helpers, and calls tmux, git, ssh and cloud command line tools](layout.png)

It's plain bash, about 4,400 lines across ten tools, a shared library and the tmux scripts.

- **One entry point.** `p4 m` and `p4m` are the same thing. The short names are symlinks to `p4`, which looks at the name it was called by and runs the matching tool. `git` and `busybox` do the same.
- **One file per tool**, in a folder that isn't on the PATH. Drop a new file in and it shows up in `p4`, with its description read from a comment at the top of the file.
- **A small shared library**: colours, "is this command installed", "write a starter config", "find `kubectl`".
- **`fzf` is the whole interface.** Every picker is `fzf`, most with a preview.
- **Config in one folder**, kept in my dotfiles. The files that hold server addresses or account names stay out of git.
- **Two install paths from one repo**: symlinks on the Mac, Home Manager on the NixOS machine.

![A picker listing the ten tools with p4m highlighted, and its help text shown in a pane below](p4-fzf.png)
*`p4 fzf`: pick a tool, with its help as the preview.*

## The decisions worth explaining

**Bash, not Go.** Go is my favourite language for command line tools, and I did consider a rewrite. But these scripts are glue around `git`, `tmux`, `ssh` and cloud command line tools, and bash is the language of glue. In Go, every `git push` becomes a process call with error handling around it. The code would double to do the same thing, and I'd gain a build step.

**Edit and it's live.** The installed commands are symlinks into the repo, so saving the file is the deploy. This matters more than it sounds. Tools I can change in ten seconds get changed. Tools that need a build get tolerated.

**Prune before you restructure.** When the suite started to feel too big, my first instinct was a redesign. What actually helped was deleting. One helper file went from 296 lines to 12, because 43 of its functions had no callers anywhere. An older copy of the sync tool was still sitting next to its replacement. Only after that did I reorganise, and the reorganising was small.

**Starter configs instead of documentation.** On first run, a tool writes a commented example config and stops. Nobody reads a README for their own tools, including me six months later.

## What went wrong

**The preview that never worked.** `p4 fzf` is a picker for the tools, with a preview pane. That preview was broken from its first implementation. The path it looked up had literal quote marks in it, so it never found a file. It didn't error. It showed an empty pane, and I used it that way without fixing it. A bug that fails silently can live forever.

**The sync tool broke on a rename.** `p4s` commits file by file. The first time it met renamed files was in the middle of the commit that reorganised the suite itself. One commit named "sync README" quietly swallowed ten renames, and then the tool stopped with an error. The fix had its own hole, which I found the same day when the tool failed again on a different kind of change.

**It assumed no file name has a space in it.** True in my dotfiles. False nearly everywhere else.

**It said "success" right after failing.** `p4s` syncs a submodule first, and that step ran inside an `if`. Bash ignores `set -e` in anything an `if` tests, so a failing `git push` in there was skipped over, and the tool printed "Successfully synced" directly under git's error. If you rely on `set -e`, know where it switches itself off.

**No tests, for years.** Every change was checked by running the tool and looking at it. There's now a `p4 check` that parses every script and asks each tool for its help text. It takes a second, and it would have caught half of this list.

**A template with real data in it.** One starter config, in a public repo, had real email addresses in it as the example. Check what your templates contain.

**Copy and paste.** The dependency check, the config loading and the editor fallback existed in four tools, each with slightly different wording. They're one function each now.

## What it costs

Nothing to run. There are no services and no daemons, and nothing sits in the background except what tmux already does. The one piece that does run all the time is on the server: the small webhook that rebuilds the blog after a push. That belongs to the blog, not to these scripts.

The real cost is upkeep. Two machines mean two install paths, and there's a list in a Nix file that has to match the folder of tools. When I add a tool and forget the list, one machine doesn't have it.

## What I'd change

The three biggest tools, sessions, environments and the server dashboard, are where bash starts to strain. They parse config and hold state, and that's not what bash is good at. If one of them keeps hurting, that one gets rewritten on its own. The rest stay as they are.

It's also built for me. The paths and the assumptions are mine, and I'm not packaging it. If you want something like it, the scripts are a better thing to read than to install.

Nothing is planned next. It grows when something annoys me three times.

## The rule is the useful part

Each of these scripts removes a small decision or a small chance to get something wrong. Together they turn starting work into one command.

What I'd pass on isn't the scripts. It's two habits. The third time you type something, script it. And when the pile of scripts feels too big, delete before you redesign.

The code is on GitHub, in my dotfiles: [github.com/54L1M/shenfiles](https://github.com/54L1M/shenfiles), under `scripts/`.

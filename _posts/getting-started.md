---
name: "Corral"
short_name: "Corral"
title: "Getting started: install corralctl and organise your repositories | Corral"
description: "Install corralctl with mise, Homebrew, the AUR, Nix, Go or Docker, then use corralctl init to check your credentials, clone your repositories and connect a coding agent."
keywords: "install corralctl, corralctl homebrew, corralctl quick start, clone all repositories github"
author: "Sebastien Rousseau"
date: "2026-12-27"
news_publication_date: "2026-12-27"
layout: "page"
language: "en-GB"
schema: "page"
changefreq: "monthly"
eyebrow: "Getting started"
headline: "Install corralctl and organise your repositories"
lead: "You need git 2.31 or newer. Installing takes one command, and corralctl init walks you to an organised workspace with an agent connected."
nav_docs: "true"
brand_name: "Corral"
form_origin: "https://formspree.io"
app_id: "corralctl"
app_name: "corralctl"
app_alternate_name: "Corral"
app_description: "Command-line tool and MCP server that clones repositories from GitHub, GitLab, Gitea, Forgejo, Codeberg and Bitbucket into an organised local layout."
app_os: "macOS, Linux, Windows"
app_language: "Go"
repo_url: "https://github.com/sebastienrousseau/corralctl"
download_url: "https://github.com/sebastienrousseau/corralctl/releases/latest"
docs_url: "https://docs.corrallib.com/"
app_license_url: "https://www.gnu.org/licenses/gpl-3.0.html"
author_type: "Person"
author_name: "Sebastien Rousseau"
author_url: "https://sebastienrousseau.com/"
author_same_as: "https://github.com/sebastienrousseau"
brand_word: "Corral"
nav_feature_1_path: "features/#organised-layout"
nav_feature_2_path: "features/#smart-syncing"
nav_feature_3_path: "features/#mirror-to-other-forges"
nav_feature_4_path: "mcp-server/"
nav_feature_1_desc: "Public, Private and Forks, sorted by language."
nav_feature_1_title: "Organised layout"
nav_feature_2_desc: "Skips the pull when nothing was pushed."
nav_feature_2_title: "Smart syncing"
nav_feature_3_desc: "Push the organised tree to GitLab, Gitea and more."
nav_feature_3_title: "Mirror to other forges"
nav_feature_4_desc: "Your local clones, read-only, for AI agents."
nav_feature_4_title: "MCP server"
nav_doc_1_path: "getting-started/"
nav_doc_2_path: "documentation/"
nav_doc_3_path: "examples/"
nav_doc_4_path: "architecture/"
nav_doc_1_desc: "Install, then clone and organise."
nav_doc_1_title: "Getting started"
nav_doc_2_desc: "Every subcommand and the flags that matter."
nav_doc_2_title: "Command reference"
nav_doc_3_desc: "Forges, profiles, exec and mirroring."
nav_doc_3_title: "Examples"
nav_doc_4_desc: "One run, from forge API to worker pool."
nav_doc_4_title: "How it works"
nav_use_case_1_path: "use-cases/#many-repositories"
nav_use_case_2_path: "use-cases/#ai-coding-agents"
nav_use_case_3_path: "use-cases/#moving-between-forges"
nav_use_case_4_path: "use-cases/#unattended-syncs"
nav_use_case_1_desc: "One command for every clone you own."
nav_use_case_1_title: "Hundreds of repositories"
nav_use_case_2_desc: "Cross-repository symbol and code search."
nav_use_case_2_title: "AI coding agents"
nav_use_case_3_desc: "Keep a mirror on every host you use."
nav_use_case_3_title: "Moving between forges"
nav_use_case_4_desc: "cron and systemd runs that never hang."
nav_use_case_4_title: "Unattended syncs"
footer_feature_1_label: "Organised layout"
footer_feature_1_path: "features/#organised-layout"
footer_feature_2_label: "Smart syncing"
footer_feature_2_path: "features/#smart-syncing"
footer_feature_3_label: "Exec mode"
footer_feature_3_path: "features/#exec-mode"
footer_feature_4_label: "Mirror to other forges"
footer_feature_4_path: "features/#mirror-to-other-forges"
footer_feature_5_label: "MCP server"
footer_feature_5_path: "mcp-server/"
footer_feature_6_label: "Symbol lookup"
footer_feature_6_path: "features/#cross-repository-symbol-lookup"
footer_doc_1_label: "Command reference"
footer_doc_1_path: "documentation/"
footer_doc_2_label: "Examples"
footer_doc_2_path: "examples/"
footer_doc_3_label: "How it works"
footer_doc_3_path: "architecture/"
footer_doc_4_label: "Performance"
footer_doc_4_path: "benchmarks/"
docs_label: "User manual"
repo_label: "Source on GitHub"
copyright_year: "2026"
copyright_url: "https://sebastienrousseau.com/"
copyright_holder: "Sebastien Rousseau"
licence_note: "corralctl is free software under the GNU General Public License v3.0."
footer_tagline: "Made with ❤️ in London."
nav_install_label: "Install"
nav_install_href: "getting-started/#install"
slug_made_with: "made-with-ssg/"
logo_url: "/logo.svg"
app_price_currency: "GBP"
docs_nav: "true"
cur_start: "true"
crumb_label: "Getting started"
edit_url: "https://github.com/sebastienrousseau/corrallib.github.io/edit/main/_posts/getting-started.md"
issue_url: "https://github.com/sebastienrousseau/corrallib.github.io/issues/new"
next_href: "examples/"
next_label: "Examples"
---
## Install

Pick the method that matches how you manage tools.

**mise (macOS and Linux)**

```bash
mise use -g github:sebastienrousseau/corralctl
```

**Homebrew (macOS)**

```bash
brew install sebastienrousseau/tap/corralctl
```

**Arch Linux (AUR)**

```bash
yay -S corralctl-bin
```

**Nix (any platform)**

```bash
nix profile install github:sebastienrousseau/corralctl
```

**Go toolchain**

```bash
go install github.com/sebastienrousseau/corralctl/cmd/corralctl@latest
```

**Docker**

```bash
docker pull ghcr.io/sebastienrousseau/corralctl:latest
```

A binary built with `go install` reports its version as `dev`; use a release
build if you need `--version`. On Linux you can also install the `.deb` or
`.rpm` packages attached to each
[release](https://github.com/sebastienrousseau/corralctl/releases/latest).

## Quick start

```bash
# Sign in to the GitHub CLI once (or set GITHUB_TOKEN)
gh auth login

# Check credentials and preview the first run: this changes nothing
corralctl init my-username

# Create the workspace and clone into it
corralctl init my-username --yes
```

Clones land under `~/Code` by default, in `Public/`, `Private/` and `Forks/`,
then by language. `init` ends by printing the command that connects a coding
agent, which for Claude Code is:

```bash
claude mcp add corral -- corralctl mcp --root ~/Code
```

Later, `corralctl clone my-username` clones only what is new and pulls only
what changed.

## If you already have clones

Point `corralctl mcp --root` at the directory they are in; they do not have to
move. There are guides for coming from
[ghq](https://github.com/sebastienrousseau/corralctl/blob/main/docs/migrating/from-ghq.md),
[a clone script](https://github.com/sebastienrousseau/corralctl/blob/main/docs/migrating/from-a-script.md),
[a code index](https://github.com/sebastienrousseau/corralctl/blob/main/docs/migrating/from-a-code-index.md)
and
[an unsorted directory](https://github.com/sebastienrousseau/corralctl/blob/main/docs/migrating/from-an-unsorted-directory.md).

## If you have several accounts or organisations

Give each its own directory with `--layout by-owner`:

```bash
corralctl clone my-username --layout by-owner
corralctl clone my-company
```

The second command follows the layout it finds. A workspace that already uses
the default layout can be [moved to it](/features/#several-owners-or-forges).

## What to run next

| Command | Does |
| :--- | :--- |
| `corralctl plan <owner>` | Preview a run without touching disk |
| `corralctl status` | Inventory the clones and their state |
| `corralctl search <pattern>` | Search file contents in every clone |
| `corralctl exec "<cmd>"` | Run a command in every clone |
| `corralctl sync --to <forge>` | Mirror the tree to another forge |
| `corralctl prune <owner>` | Remove clones gone upstream, refusing unpublished work |
| `corralctl mcp` | Serve the workspace to AI agents |

Other forges take `--forge`, for example
`corralctl my-group --forge gitlab`. The full list of commands and flags is in
the [command reference](/documentation/), and `man corralctl` works offline
once it is installed.

---
name: "Corral"
short_name: "Corral"
title: "Corral compared with ghorg, ghq, mani, gita, git-xargs and multi-gitter | Corral"
description: "How corralctl compares with ghorg, ghq, mani, gita, git-xargs and multi-gitter: what each tool does, its licence and latest release, and when each is the better choice."
keywords: "corralctl vs ghorg, ghorg alternative, ghq alternative, mani vs gita, clone all repositories tools, multi-repo tools comparison"
author: "Sebastien Rousseau"
date: "2026-12-27"
news_publication_date: "2026-12-27"
layout: "page"
language: "en-GB"
schema: "page"
changefreq: "monthly"
eyebrow: "Compare"
headline: "Corral compared with other multi-repository tools"
lead: "Six open-source tools work across many repositories. They do different jobs, and for some jobs another tool is the better choice. Releases and stars were read from GitHub on 27 December 2026; the other tools' features come from their READMEs as read on 25 October 2026."
nav_compare: "true"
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
---
## Key facts about corralctl

| Field | Value |
| :--- | :--- |
| Repository | [sebastienrousseau/corralctl](https://github.com/sebastienrousseau/corralctl) |
| Language | Go, with no C dependencies |
| Licence | GPL-3.0 |
| Latest release | 0.0.68, 27 December 2026 |
| Forges it lists from | GitHub, GitLab, Gitea, Forgejo, Codeberg, Bitbucket |
| Platforms | macOS, Linux; Windows binaries, less tested |
| Install | mise, Homebrew, AUR, Nix, `go install`, `.deb`/`.rpm` |
| MCP server | Yes, read-only by default |
| GitHub stars | 2 (a young project; the others below are far more established) |

## The tools side by side

| Tool | What it does |
| :--- | :--- |
| [corralctl](https://github.com/sebastienrousseau/corralctl) | Clones every repository an owner has into an organised layout, keeps it in sync, mirrors it to other forges and serves it over MCP |
| [ghorg](https://github.com/gabrie30/ghorg) | Clones or backs up every repository of an org or user into one directory |
| [ghq](https://github.com/x-motemen/ghq) | Clones single repositories into a `host/user/project` tree |
| [mani](https://github.com/alajmo/mani) | Runs tasks across repositories listed in a `mani.yaml` file |
| [gita](https://github.com/nosarthur/gita) | Shows the status of many repositories side by side and runs git commands on them |
| [git-xargs](https://github.com/gruntwork-io/git-xargs) | Makes the same change across many GitHub repositories and opens pull requests |
| [multi-gitter](https://github.com/lindell/multi-gitter) | Runs a script in many repositories and opens pull requests with the result |

| Tool | Language | Licence | Latest release | Stars |
| :--- | :--- | :--- | :--- | ---: |
| corralctl | Go | GPL-3.0 | 0.0.68, 2026-12-27 | 2 |
| ghorg | Go | Apache-2.0 | 1.11.19, 2026-12-20 | 2,183 |
| ghq | Go | MIT | 1.12.0, 2026-11-03 | 3,870 |
| mani | Go | MIT | 0.36.0, 2026-12-18 | 813 |
| gita | Python | MIT | none on GitHub | 1,980 |
| git-xargs | Go | Apache-2.0 | 0.1.19, 2026-12-02 | 1,147 |
| multi-gitter | Go | Apache-2.0 | 0.64.0, 2026-10-22 | 1,258 |

Stars are GitHub's count on 27 December 2026.

## corralctl or ghorg?

Both list an owner's repositories on a forge and clone them all, and both are
written in Go. They differ in what they protect and what they add:

- **Local work.** Re-running a ghorg clone runs `git pull` and `git clean`
  on repositories it already has, so local changes in its directory are
  overwritten unless you pass `--no-clean`; its separate `ghorg pull`
  command skips any repository with local changes. corralctl's normal run
  pulls with `--rebase --autostash`, only when the forge reports a new push,
  and its prune refuses any clone with unpublished work.
- **Backups.** ghorg's `--backup` makes `git clone --mirror` copies and can
  include wikis. corralctl clones working copies and is not a backup tool:
  **for backups, choose ghorg.**
- **Forges.** ghorg covers every forge corralctl does (GitHub, GitLab,
  Bitbucket, Gitea, and Codeberg and self-hosted Forgejo through its Gitea
  backend) and Sourcehut as well, which corralctl does not.
- **Layout.** ghorg puts an org's repositories in one directory. corralctl
  sorts them into Public, Private and Forks, then by language, with a
  directory for each owner or forge if you want one, and adds Finder tags on
  macOS.
- **Beyond cloning.** corralctl mirrors the tree out to other forges and
  serves it to AI agents over MCP. ghorg can be triggered by cron or its own
  HTTP server and tracks clone metrics over time.

## corralctl or ghq?

ghq clones one repository at a time, by URL, into a tree named after the
host, user and project, and supports Mercurial and Subversion as well as git.
Its README describes no command that lists an owner's repositories on a
forge. **Choose ghq** to clone repositories
one by one into a URL-shaped tree, or if you use version control systems other
than git; choose corralctl to fetch everything an owner has in one run.

## corralctl or mani and gita?

mani and gita manage repositories you already have: mani runs tasks
defined in a `mani.yaml`, and its `mani sync` clones the repositories that
file lists; gita shows branch and status for many repositories side by side
and runs git commands across them. corralctl's `exec` runs one command across
every clone and `status` inventories them, but it has no task file like
mani's. **Choose mani or
gita** for day-to-day work across a fixed set of repositories, and corralctl
to build and keep that set from a forge. They can be used together.

## corralctl or git-xargs and multi-gitter?

These two make changes: they run a script in many repositories and open a
pull request with the result (git-xargs on GitHub; multi-gitter on GitHub,
GitLab, Gitea and Bitbucket). corralctl does not open pull requests.
**Choose them** to roll out the same change across many repositories.

## What does only corralctl do?

Of the seven READMEs read for this page, only corralctl's describes:

- an **MCP server** that gives AI coding agents every local clone, with
  cross-repository symbol and code search;
- **mirroring** the organised tree out to other forges, creating the
  destination repositories with matching visibility. (ghorg's `--backup`
  makes local `git clone --mirror` copies; it does not push to another
  forge.)

## How this comparison was made

Each tool's description, licence, latest release and star count come from
its GitHub repository; its capabilities come from its README. Where a README
does not mention a capability, this page says the README does not name it,
rather than that the tool lacks it. Spotted something wrong or out of date?
[Tell us](/contact/).

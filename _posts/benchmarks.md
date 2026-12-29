---
name: "Corral"
short_name: "Corral"
title: "Performance: what makes corralctl fast, and what was measured | Corral"
description: "What corralctl's common operations cost, how that was measured, how often its lookups are right, and the settings that change how long a run takes."
keywords: "corralctl performance, fast git clone many repositories, cross-repository symbol lookup speed"
author: "Sebastien Rousseau"
date: "2026-12-27"
news_publication_date: "2026-12-27"
layout: "page"
language: "en-GB"
schema: "page"
changefreq: "monthly"
eyebrow: "Performance"
headline: "What makes corralctl fast"
lead: "Eight operations are measured, on a named machine and commit, and the comparison is repeated every week. This page claims nothing more."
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
cur_benchmarks: "true"
crumb_label: "Performance"
edit_url: "https://github.com/sebastienrousseau/corrallib.github.io/edit/main/_posts/benchmarks.md"
issue_url: "https://github.com/sebastienrousseau/corrallib.github.io/issues/new"
prev_href: "examples/"
prev_label: "Examples"
next_href: "architecture/"
next_label: "How it works"
---
## What has been measured?

| Operation | Time |
| :--- | ---: |
| Check one path against the sandbox | 4.5 µs |
| Find one repository in a scanned workspace | 5.6 µs |
| Scan a workspace of 10 repositories | 88.6 µs |
| Find a symbol, extraction cached | 571.9 µs |
| Scan a workspace of 100 repositories | 611.1 µs |
| Scan a workspace of 1,000 repositories | 5.8 ms |
| Find a symbol, nothing cached | 8.2 ms |
| Search all code for text that is absent | 13.2 ms |

Measured on 26 December 2026 with Go 1.27.5 on an AMD Ryzen AI 9 HX 370
running Linux: the fastest of five runs. The workspaces are synthetic, so read
these as the cost of the code and not of your disk. Another machine gives other
numbers.
[docs/performance.md](https://github.com/sebastienrousseau/corralctl/blob/main/docs/performance.md)
has the memory figures as well.

## How is it kept fast?

Every week, a workflow times the last release and the current code on one
machine, and fails when an operation is more than 25% slower. The size of the
Linux binary has a budget too.

## How often are lookups right?

Each release publishes `eval-report.json`, which says how often symbol lookup
and search found the right thing on a fixed set of questions. For
[0.0.68](https://github.com/sebastienrousseau/corralctl/releases/tag/v0.0.68),
precision and recall were both 1.000 on that set.

## What changes how long a run takes?

| Setting | Effect |
| :--- | :--- |
| `--concurrency` | More workers clone and pull at once; the default is 4 to 8, by CPU count |
| `--no-sync` | Skips pulls entirely, for a clone-only run |
| `--clone-depth` | Shallow clones transfer less history |
| `--blobless` | Fetches file contents only when they are first needed |
| `--api-request-timeout` | Caps a single forge API request (30 s by default) |

Listing an owner's repositories is already concurrent: after the first page,
corralctl fetches up to five pages at once.

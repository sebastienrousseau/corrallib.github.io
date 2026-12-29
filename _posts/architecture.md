---
name: "Corral"
short_name: "Corral"
title: "How corralctl works: from forge API to worker pool | Corral"
description: "What happens in one corralctl run: the git pre-flight, authentication, concurrent paginated listing, layout rendering, the worker pool, smart-sync decisions and the state sidecar."
keywords: "corralctl architecture, how corralctl works, git clone worker pool, smart sync pushed_at"
author: "Sebastien Rousseau"
date: "2026-12-27"
news_publication_date: "2026-12-27"
layout: "page"
language: "en-GB"
schema: "page"
changefreq: "monthly"
eyebrow: "How it works"
headline: "What happens in one corralctl run"
lead: "A run is a fixed sequence of steps, and each one can be seen with --dry-run or --log-level debug."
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
cur_architecture: "true"
crumb_label: "How it works"
edit_url: "https://github.com/sebastienrousseau/corrallib.github.io/edit/main/_posts/architecture.md"
issue_url: "https://github.com/sebastienrousseau/corrallib.github.io/issues/new"
prev_href: "benchmarks/"
prev_label: "Performance"
next_href: "security/"
next_label: "Security"
---
## The steps of a run

1. **Pre-flight.** corralctl checks that `git` is on `PATH` and stops with a
   clear error if not.
2. **Authenticate.** It resolves credentials: an explicit token, the
   environment, or the `gh` CLI.
3. **List repositories.** It fetches the first page from the forge API, and
   if there are more, fetches the rest concurrently, up to five pages at once.
4. **Filter and select.** Visibility, language, fork and archive filters
   apply; with `-i`, you pick in the terminal dashboard.
5. **Render paths.** The layout template turns each repository into its
   `Collection/Bucket/Name` path, or the layout you chose. A second owner or
   forge that the layout has no place for stops the run here.
6. **Dispatch to workers.** A pool of `--concurrency` workers takes each
   repository and decides: clone it, skip it, or sync it.
7. **Smart sync.** For an existing clone, the worker compares the forge's
   `pushed_at` with the value stored in `.git/corral-state.json`, and runs
   `git pull --rebase --autostash` only if it advanced.
8. **Record and clean up.** Each worker stamps the sidecar file; at the end,
   empty folders left from an older flat layout are removed, and with
   `--orphans`, clones that no longer exist upstream are reported.

## Why it is a single static binary

corralctl is written in Go with no C dependencies (`CGO_ENABLED=0`), so a
release binary carries no libc coupling and runs as one file. The same
binary is the CLI, the terminal dashboard and the MCP server.

## Where to read more

The design decisions are recorded as architecture decision records in the
[repository](https://github.com/sebastienrousseau/corralctl/tree/main/docs/adr),
and [docs/ARCHITECTURE.md](https://github.com/sebastienrousseau/corralctl/blob/main/docs/ARCHITECTURE.md)
covers the packages.

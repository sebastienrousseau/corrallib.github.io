---
name: "Corral"
short_name: "Corral"
title: "Use cases: many repositories, AI agents, forge migration and unattended syncs | Corral"
description: "Four jobs corralctl does: keeping hundreds of repositories cloned and current, giving AI coding agents the whole workspace, mirroring between forges, and running syncs from cron or systemd."
keywords: "clone all github repositories, manage many git repositories, MCP for coding agents, migrate github to gitlab, git sync cron"
author: "Sebastien Rousseau"
date: "2026-12-27"
news_publication_date: "2026-12-27"
layout: "page"
language: "en-GB"
schema: "page"
changefreq: "monthly"
eyebrow: "Use cases"
headline: "Four jobs corralctl does well"
lead: "And, at the end, the jobs it is the wrong tool for."
nav_use_cases: "true"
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
<h2 id="many-repositories">Keeping hundreds of repositories cloned and current</h2>

If you own or work across hundreds of repositories, the hard part is not
cloning them once but keeping the copies right. `corralctl clone <owner>`
clones what is missing, pulls what changed and skips the rest, so a daily run
is cheap. `--concurrency` raises the number of workers, and `--languages`,
`--visibility` and `--include-forks` narrow what is fetched. If the
repositories belong to several accounts or organisations,
[`--layout by-owner`](/features/#several-owners-or-forges) gives each its own
directory.

<h2 id="ai-coding-agents">Giving an AI coding agent the whole workspace</h2>

A coding agent usually sees the one repository it was opened in.
`corralctl mcp` exposes every clone on the machine over the Model Context
Protocol, so the agent can ask which repository declares a symbol, search
code across all of them, and read a repository's shape before opening files.
It is read-only unless you opt in, and deletion asks a person to approve each
clone. Agents working at the same time can each have
[their own checkout](/features/#separate-checkouts-for-agents). See the [MCP server page](/mcp-server/).

<h2 id="moving-between-forges">Moving or mirroring between forges</h2>

Clone from GitHub, GitLab, Gitea, Forgejo, Codeberg or Bitbucket, then run
`corralctl sync --to <forge>` to mirror the organised tree onto any of the
others, with each repository's visibility preserved. Start with `--dry-run`
to see every repository that would be created or pushed.

<h2 id="unattended-syncs">Running syncs from cron or systemd</h2>

corralctl runs every git call without prompts, so an unattended run that hits
a credential problem fails instead of hanging. Results go to stdout as text,
JSON or NDJSON, diagnostics go to stderr, and the exit code is non-zero when
any repository failed, which is what a scheduler needs to alert on.

## When not to use corralctl

- **For a full backup.** It clones working copies; use `git clone --mirror`
  or a purpose-built tool for archival copies.
- **For a forge it does not list from.** Clones from any host work with the
  index and the MCP server, but listing an owner works only on the six forges.
- **If your repositories must stay where they are.** Its value is a
  consistent layout; `--layout` can match your tree, or another tool may suit.
- **For code intelligence.** It finds declarations, not references or types.
- **On Windows without WSL.** Binaries are published, but Finder tags do
  nothing there and it is less tested than on macOS and Linux.

The [comparison page](/compare/) shows which tool fits each of these jobs.

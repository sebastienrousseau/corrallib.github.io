---
name: "Corral"
short_name: "Corral"
title: "Changelog: recent corralctl releases | Corral"
description: "What changed in the latest corralctl releases, with links to the full changelog and the signed release artefacts."
keywords: "corralctl changelog, corralctl releases, corralctl version history"
author: "Sebastien Rousseau"
date: "2026-12-27"
news_publication_date: "2026-12-27"
layout: "page"
language: "en-GB"
schema: "page"
changefreq: "monthly"
eyebrow: "Changelog"
headline: "corralctl releases up to 27 December 2026"
lead: "The five newest releases on 27 December 2026. Newer ones, and the full history of every change, are in CHANGELOG.md and on the releases page."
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
cur_changelog: "true"
crumb_label: "Changelog"
edit_url: "https://github.com/sebastienrousseau/corrallib.github.io/edit/main/_posts/changelog.md"
issue_url: "https://github.com/sebastienrousseau/corrallib.github.io/issues/new"
prev_href: "mcp-server/"
prev_label: "MCP server"
nav_changelog: "true"
---
## 0.0.68, 27 December 2026

**Upgrade to this release from any earlier version.** It closes a way past the
check that stops a program named in a clone's own git configuration from
running. The [security page](/security/#which-version-should-i-run) explains
who is affected.

New:

- `corralctl init` checks credentials, previews the first run and prints how to
  connect a coding agent.
- `--layout by-owner` and `by-forge` make room for several owners or forges,
  and `corralctl migrate` moves an existing workspace.
- `corralctl worktree create --isolation shared` makes a checkout with its own
  hooks, configuration, branches and stash.
- `--workspace-manifest` writes a list of the workspace for agents.
- The MCP server supports Tasks, so a long clone can be followed and cancelled.
- Lean 4 proofs of the decisions that protect your work.

Changed:

- A run that would bring a second owner or forge into the default layout is
  refused, and names the `migrate` command that makes room for it.
- `prune` now sees unsaved work in a clone's worktrees, and gitignored files
  such as `.env`.

Coming later: `--blobless` becomes the default for new clones. Pass
`--full-clone` to keep every file on disk.

## 0.0.67, 20 December 2026

- A linked Git worktree is no longer taken for a second clone, which had stopped
  its repository from syncing.
- Moving a clone no longer breaks its linked worktrees.

## 0.0.66, 9 December 2026

- `corralctl sync --dry-run` reads each destination, so it reports the same
  refusals a real run would.

## 0.0.65, 9 December 2026

- `corralctl sync` no longer skips a repository whose default branch was renamed
  on the forge.

## 0.0.64, 9 December 2026

- `corralctl worktree prune` and its MCP tool leave ordinary worktrees alone.

## Full history

- [CHANGELOG.md](https://github.com/sebastienrousseau/corralctl/blob/main/CHANGELOG.md)
- [Signed releases on GitHub](https://github.com/sebastienrousseau/corralctl/releases)

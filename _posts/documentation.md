---
name: "Corral"
short_name: "Corral"
title: "Command reference: corralctl commands and flags | Corral"
description: "Every corralctl subcommand, the flags that change what a run does, sync options, multi-owner profiles, and where the full manual and Go API reference live."
keywords: "corralctl commands, corralctl flags, corralctl sync options, corralctl profiles, corralctl manual"
author: "Sebastien Rousseau"
date: "2026-10-25"
news_publication_date: "2026-10-25"
layout: "page"
language: "en-GB"
schema: "page"
changefreq: "monthly"
eyebrow: "Command reference"
headline: "corralctl commands and flags"
lead: "The commands you will use, the flags that change what they do, and where to find the rest."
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
docs_url: "https://doc.corrallib.com/"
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
---
## Commands

| Command | Does |
| :--- | :--- |
| `corralctl clone <owner>` | Clone what is missing and pull what is stale, into the organised layout |
| `corralctl plan <owner>` | Preview that reconciliation without touching disk |
| `corralctl status` | Inventory local clones and their state |
| `corralctl doctor <dir>` | Audit workspace hygiene, worktrees, disk budget and Finder tags |
| `corralctl prune <owner>` | Remove clones no longer upstream, refusing any with unpublished work |
| `corralctl adopt <dir>` | Find untracked local repositories and link them to a forge |
| `corralctl exec "<cmd>"` | Run a command across every clone |
| `corralctl sync --to <forge>` | Mirror the organised tree to other forges |
| `corralctl profile <name>` | Run a saved multi-owner profile |
| `corralctl mcp` | Serve the workspace to AI agents |

`corralctl <owner>` on its own is the same as `corralctl clone <owner>`.

## Flags that change a run

| Flag | Default | Effect |
| :--- | :--- | :--- |
| `--base-dir` | `$HOME/Code` | Root directory for clones |
| `--concurrency`, `-c` | `1` | Number of workers |
| `--dry-run`, `-n` | off | Show what would happen, change nothing |
| `--protocol`, `-p` | `https` | Clone over `https` or `ssh` |
| `--forge` | `github` | `gitlab`, `gitea`, `forgejo`, `codeberg` or `bitbucket` |
| `--visibility` | `all` | `public` or `private` only |
| `--languages` | | Comma-separated languages to include |
| `--include-forks` | on | Include forks, under `Forks/` |
| `--include-archived` | on | Include archived repositories |
| `--no-sync` / `--force-sync` | off | Never pull, or always pull |
| `--interactive`, `-i` | off | Pick repositories in the terminal dashboard |
| `--output` | `text` | `text`, `json` or `ndjson` |
| `--log-level` | `info` | Diagnostics on stderr: `error`, `warn`, `info`, `debug` |

Results go to stdout and diagnostics to stderr, so `--output json` stays
pipeable however noisy the run.

## Credentials

GitHub uses an explicit token, then `GITHUB_TOKEN`, then the `gh` CLI. Other
forges read `GITLAB_TOKEN`, `GITEA_TOKEN`, `FORGEJO_TOKEN`,
`CODEBERG_TOKEN` or `BITBUCKET_TOKEN`, each also accepted with a `CORRAL_`
prefix.

## Multi-owner profiles

Profiles live in `~/.config/corral/config.json` and run with
`corralctl profile <name>`. A profile sets its owners, base directory,
concurrency and, if needed, its own forge, so one config covers owners on
several hosts.

## Full documentation

- **User manual:** [doc.corrallib.com](https://doc.corrallib.com/)
- **Man pages:** `man corralctl`, and one per subcommand such as `man corralctl-mcp`
- **Go package reference:** [pkg.go.dev](https://pkg.go.dev/github.com/sebastienrousseau/corralctl)
- **Source and README:** [GitHub](https://github.com/sebastienrousseau/corralctl)

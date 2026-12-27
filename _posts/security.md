---
name: "Corral"
short_name: "Corral"
title: "Security: how corralctl protects your workspace and credentials | Corral"
description: "corralctl's security model: credentials kept out of argv and .git/config, non-interactive git, deletions that refuse unpublished work, a sandboxed MCP server, and signed, reproducible releases."
keywords: "corralctl security, git credentials safety, MCP server sandbox, cosign signed releases, SLSA provenance"
author: "Sebastien Rousseau"
date: "2026-12-27"
news_publication_date: "2026-12-27"
layout: "page"
language: "en-GB"
schema: "page"
changefreq: "monthly"
eyebrow: "Security"
headline: "Built to limit the damage a mistake can do"
lead: "corralctl runs with your own credentials on your own machine, so its job is to keep a mistake small: in its commands, in its MCP server and in its releases."
nav_security: "true"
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
cur_security: "true"
crumb_label: "Security"
edit_url: "https://github.com/sebastienrousseau/corrallib.github.io/edit/main/_posts/security.md"
issue_url: "https://github.com/sebastienrousseau/corrallib.github.io/issues/new"
prev_href: "architecture/"
prev_label: "How it works"
next_href: "documentation/"
next_label: "Command reference"
---
## Which version should I run?

**0.0.68 or newer.** Every earlier version could be made to run a program named
in a clone's own git configuration, if an attacker could write that file, for
example through an archive or a shared directory. A plain `git clone` never
copies it. The details are in the
[security advisory](https://github.com/sebastienrousseau/corralctl/security/advisories/GHSA-32mg-jg66-g5f7).

## How are my credentials handled?

- **Never in `argv` or `.git/config`.** The GitHub token is passed to git as
  an `http.extraheader` scoped to `https://github.com/`, so a submodule on
  another host cannot see it.
- **Never in logs.** Clone errors leave out their arguments, so a token
  embedded in a URL cannot reach a log.
- **Never prompted for.** Git always runs non-interactively, so an
  unattended run fails instead of hanging on a password prompt.

## Can a repository I cloned run something?

Not through corralctl. Git hooks are switched off while it works, and a clone
whose own configuration names a program, such as a filter or a credential
helper, is refused until you trust it.

## Can corralctl delete my work?

Only clones that pass every check can go. `prune` and the MCP delete tool refuse
any clone with working-tree changes, commits on a branch no remote has, stashes,
local-only tags, gitignored files such as `.env` or local databases, or
submodules with unpublished commits, and they name the reason for each refusal.
Work in the clone's linked worktrees and shared clones counts too.

The decisions behind this are also modelled and proved in Lean 4, and Go tests
compare the models with the real functions.
[proofs/README.md](https://github.com/sebastienrousseau/corralctl/blob/main/proofs/README.md)
says what that covers and what it does not.

## How is the MCP server contained?

It is read-only by default, writes need `--enable-mutations`, deletion needs a
second flag and a person's approval for each clone, and every path is checked
against one sandbox root. The [MCP server page](/mcp-server/) has the detail.

## How do I know a release is genuine?

- Releases are signed with **keyless cosign**.
- They carry **SLSA build provenance**, and each archive has an **SPDX SBOM**.
- Builds use `-trimpath` and a commit-pinned timestamp, so two builds of the
  same commit are byte-identical.
- Every GitHub Action is pinned by commit SHA, and `govulncheck` runs on
  every push.

## Is it fuzz-tested?

Yes, at the boundaries that parse input or resolve paths: layout evaluation,
language normalisation, remote-URL parsing and the sandbox check. The fuzz
targets run on every push. corralctl is not enrolled in OSS-Fuzz.

## Who else has checked it?

These results come from the services themselves, read on 27 December 2026:

| Check | Result |
| :--- | :--- |
| [OpenSSF Best Practices](https://www.bestpractices.dev/projects/13455) | Passing badge |
| [OpenSSF Scorecard](https://scorecard.dev/viewer/?uri=github.com/sebastienrousseau/corralctl) | 8.4 out of 10 |
| [Official MCP Registry](https://registry.modelcontextprotocol.io/) | Listed as `io.github.sebastienrousseau/corralctl` |
| [Glama MCP directory](https://glama.ai/mcp/servers/sebastienrousseau/corralctl) | Listed |

## How do I report a vulnerability?

Privately, never in a public issue: follow
[SECURITY.md](https://github.com/sebastienrousseau/corralctl/security/policy)
in the repository. For this website, use [GitHub private reporting](https://github.com/sebastienrousseau/corrallib.github.io/security/advisories/new).

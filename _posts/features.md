---
name: "Corral"
short_name: "Corral"
title: "Features: layouts, setup, exec, mirroring and symbol lookup | Corral"
description: "What corralctl does: an organised layout with room for several owners and forges, guided setup, smart syncing, exec, mirroring, separate checkouts for agents, and symbol lookup across every clone."
keywords: "corralctl features, smart sync git, git exec all repositories, mirror git forges, cross-repository symbol search"
author: "Sebastien Rousseau"
date: "2026-12-27"
news_publication_date: "2026-12-27"
layout: "page"
language: "en-GB"
schema: "page"
changefreq: "monthly"
eyebrow: "Features"
headline: "What corralctl does for your repositories"
lead: "Each section answers what the feature does, the command that runs it and where it stops. The MCP server has a page of its own."
nav_features: "true"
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
## Organised layout

**corralctl puts every clone at a predictable path:**
`Collection/Bucket/Name`. The collection is `Public`, `Private` or `Forks`; the
bucket is an ecosystem name such as `Go`, `Rust`, `Python` or `Web`.
Repositories with no primary language go to `Other`, and `.github.io`
repositories always go to `Web`.

```text
~/Code/
├── Public/
│   ├── Go/corralctl/
│   └── Web/project.github.io/
├── Private/Python/internal-tool/
└── Forks/Rust/upstream-project/
```

If a fixed path matters to you, `--layout` takes a template built from the
placeholders `.Collection`, `.Bucket`, `.Visibility`, `.Language`, `.Host`,
`.Namespace`, `.Owner`, `.Path`, `.Name` and `.FullName`.

On macOS, corralctl also writes native Finder tags (lifecycle colours plus
visibility, ecosystem, owner, fork, archive, template and mirror metadata)
without replacing tags you added yourself. Turn it off with
`--finder-tags=false`.

## Several owners or forges

**Two built-in layouts make room for more than one account, organisation or
hosting service.**

| Layout | A clone's path |
| :--- | :--- |
| default | `Public/Go/tool` |
| `by-owner` | `acme/Public/Go/tool` |
| `by-forge` | `Public/Go/gitlab.com/acme/platform/tool` |

The default layout has no place for the owner or the forge, so bringing a
second one into it is refused before anything is cloned. `corralctl migrate`
makes the room:

```bash
corralctl migrate --layout by-owner --dry-run
corralctl migrate --layout by-owner --yes
```

It works from the clones on disk, contacts no forge, and checks every move
before making the first: if two clones would share a directory, nothing moves.
Linked worktrees keep working. Later runs recognise a workspace arranged by
owner; for any other layout, pass the same `--layout` or set it in the
configuration.

## Guided setup

**`corralctl init` takes you from nothing to a connected agent.** It checks
which forges have a credential, proposes a workspace, lists what a first run
would clone, and prints how to connect Claude Code, Cursor, Cline or another
MCP client. Without `--yes` it creates and clones nothing.

```bash
corralctl init my-username
corralctl init my-username --yes
```

## Smart syncing

**corralctl skips `git pull` when nothing new was pushed.** Inside each clone,
`.git/corral-state.json` records when the forge last saw a push. When the forge
reports the same time on the next run, the pull is skipped entirely.

- `--force-sync` pulls every clone regardless.
- `--no-sync` clones what is missing and updates nothing.

## Smaller downloads

**`--blobless` fetches a repository's history without every old version of
every file,** and downloads file contents when they are first needed. Today it
is a choice. A later release makes it the default for new clones, so if you
need every file on disk, for example to work offline, pass `--full-clone` or
set `"full-clone": true` under `"defaults"` in the configuration now.

## Exec mode

**`corralctl exec` runs one shell command across every clone concurrently.**
Narrow it with the same filters as cloning:

```bash
corralctl exec "git status -s" --languages go,rust --visibility private
```

## Separate checkouts for agents

**`corralctl worktree create` gives an agent, or a second task, its own
checkout of a repository.**

| Isolation | What it is |
| :--- | :--- |
| `worktree` (default) | A linked Git worktree. The fastest, and it shares the repository's branches, hooks, configuration and stash |
| `shared` | A clone that borrows the repository's objects but has its own hooks, configuration, branches and stash |

```bash
corralctl worktree create my-tool feat/parser
corralctl worktree create my-tool feat/parser --isolation shared
```

A repository cannot be pruned or deleted while a shared clone of it exists,
and unsaved work in either kind of checkout stops the removal too.

## A list of the workspace for agents

**`--workspace-manifest` writes `CORRAL.md`,** a list of the workspace's
repositories that an agent can read, and an `AGENTS.md` that points to it if
there is none. Later runs keep the list current.

## Mirror to other forges

**`corralctl sync` pushes the organised tree out to other forges.** For each
repository and destination it creates the remote repository if needed, with
the visibility its folder says (`Public/` or `Private/`), then pushes every
branch and tag in one round trip.

```bash
corralctl sync --to gitlab --to gitea@https://git.example.com --dry-run
```

By default branches are never force-pushed: a destination that has moved on
is refused and reported. `--exact` makes the destination a replica instead,
forcing branches as well as tags and naming every ref it overwrote, and
`--verify` checks afterwards that every branch and tag matches. `--check`
pushes nothing: it confirms each destination's token works and that git can
reach it, which catches a forge whose SSH port has moved. Two local repositories with the same name, a push back to a
repository's own origin, and a destination with the other visibility are all
refused rather than guessed at. Results come as text, JSON or NDJSON, and the
exit code is non-zero if any repository failed.

## Interactive selection

**`corralctl -i <owner>` opens a terminal dashboard** to search, sort and pick
the repositories to clone before anything runs. Space toggles a repository,
`/` enters command mode (`/sort language`, `/all`, `/none`), and Enter starts
the run.

## Dependabot triage

**`corralctl deps` reads every open Dependabot pull request across an owner's
repositories** and sorts them by how risky the update is. `deps inventory` lists
them, `deps plan` tiers them, and `deps apply` folds the low-risk ones into each
repository's next release branch. `apply` is a dry run unless you pass `--live`,
and it never merges into `main`.

## Cross-repository symbol lookup

**corralctl answers where something is declared across every clone on the
machine,** not only in the repository an editor has open. Through the
[MCP server](/mcp-server/), `corral_find_symbol` returns the repository, file,
line and kind of a declaration; `corral_search_code` finds where text is
written; `corral_repo_overview` summarises one repository in a single call.
From the shell, `corralctl search` looks for text and `corralctl graph` shows
which repositories depend on which.

- **Indexed languages:** Go, Python, TypeScript, JavaScript, Rust, C, C++,
  Java, Kotlin, Swift and Protocol Buffers.
- **Measured:** each release says how often lookups were right on a fixed set
  of questions, and [what they cost](/benchmarks/).
- **Limits:** it does not resolve types, find references or rename. A
  language server does that, one project at a time.


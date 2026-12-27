---
name: "Corral"
short_name: "Corral"
title: "MCP server for AI coding agents | Corral"
description: "corralctl mcp serves your local clones to Claude Code, Cursor, Cline and other MCP clients: read-only by default, sandboxed to one root, with cross-repository symbol and code search."
keywords: "corralctl mcp, MCP server git repositories, model context protocol workspace, claude code mcp repositories, cross-repository code search"
author: "Sebastien Rousseau"
date: "2026-12-27"
news_publication_date: "2026-12-27"
layout: "page"
language: "en-GB"
schema: "page"
changefreq: "monthly"
eyebrow: "MCP server"
headline: "Your local workspace, served to AI coding agents"
lead: "corralctl mcp gives an agent every clone on the machine to search and read, without contacting the GitHub API and without writing anything unless you allow it."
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
cur_mcp: "true"
crumb_label: "MCP server"
edit_url: "https://github.com/sebastienrousseau/corrallib.github.io/edit/main/_posts/mcp-server.md"
issue_url: "https://github.com/sebastienrousseau/corrallib.github.io/issues/new"
prev_href: "documentation/"
prev_label: "Command reference"
next_href: "changelog/"
next_label: "Changelog"
---
## What does the MCP server do?

`corralctl mcp` is a Model Context Protocol server over the repositories
corralctl has cloned. Where a forge's own MCP server covers the remote API
(issues, pull requests, search), corralctl covers the local copies, organised
by visibility and language. **In its default read-only mode it makes no
network calls at all.**

## Which tools does it offer?

Eleven read-only tools:

| Tool | Answers |
| :--- | :--- |
| `corral_list_repos` | Local clones filtered by visibility, language, name or sync state |
| `corral_find_repo` | One clone from a fuzzy name, or the candidates |
| `corral_get_repo_metadata` | Full metadata for one clone, including its branch |
| `corral_status_summary` | Counts by visibility and language |
| `corral_workspace_index` | The whole workspace in one structured call |
| `corral_find_symbol` | Where a symbol is declared, across every clone |
| `corral_search_code` | Where text appears, across every clone |
| `corral_repo_overview` | One repository's shape in a single call |
| `corral_graph_dependencies` | Which local repositories depend on which |
| `corral_doctor` | What needs attention in the workspace |
| `corral_discover_repos` | Repositories on disk that corralctl does not manage yet |

With `--enable-mutations`, six more: `corral_clone_repo`, `corral_sync_repo`,
`corral_adopt_repo`, `corral_create_worktree`, `corral_release_worktree` and
`corral_prune_worktrees`. Only with `--enable-destructive-mutations` as well,
an eighteenth: `corral_delete_repo`.

`corral_find_symbol` covers Go, Python, TypeScript, JavaScript, Rust, C, C++,
Java, Kotlin, Swift and Protocol Buffers.

## What happens during a long clone?

A client that supports MCP Tasks (protocol 2026-07-28) gets an answer from
`corral_clone_repo` and `corral_sync_repo` straight away, then follows the work
and can cancel it. Cancelling stops git and removes what a clone had made so
far; on Windows, a partial clone has to be removed by hand. Other clients wait
for the result, as before.

## Can each agent have its own checkout?

Yes. `corral_create_worktree` makes a linked worktree or, with `isolation` set
to `shared`, a clone with its own hooks, configuration, branches and stash. See
[separate checkouts](/features/#separate-checkouts-for-agents).

## How do I add it to Claude Code or Cursor?

Claude Code:

```bash
claude mcp add corral -- corralctl mcp --root ~/Code
```

Cursor or Cline, in `mcp.json` (`corralctl init` prints this with your own
path):

```json
{
  "mcpServers": {
    "corral": { "command": "corralctl", "args": ["mcp", "--root", "/home/me/Code"] }
  }
}
```

A container image, `ghcr.io/sebastienrousseau/corralctl`, runs the same
server against a read-only mount of your workspace; the
[MCP guide](https://docs.corrallib.com/mcp/) has the configuration.

## What stops an agent doing damage?

- **Read-only by default.** Writes need `--enable-mutations`; deletion needs
  a second flag.
- **Deletion fails closed.** A clone with uncommitted, unpushed, stashed,
  submodule or gitignored work is refused, with the reason written to the
  audit log.
- **A person approves each deletion** over MCP elicitation, unless you pass
  `--no-confirm-deletes` for a workspace you are willing to lose.
- **Confined paths and files.** Requests outside the root are refused, no
  symlink in a repository is followed, and credential files are never served.
- **Audited.** Every mutation writes an intent record before it runs and a
  completion record after, to `~/.local/state/corral/mutations.log`.
- **Local by default.** The standard transport is stdio. The HTTP transports
  bind loopback only and refuse `0.0.0.0` unless you pass `--allow-remote`.

---
name: "Corral"
short_name: "Corral"
title: "Privacy: what corrallib.com collects | Corral"
description: "What happens to your data on corrallib.com: hosting, the contact form, the theme preference stored in your browser, and the analytics script the hosting proxy adds."
keywords: "corrallib privacy, corrallib.com privacy policy"
author: "Sebastien Rousseau"
date: "2026-10-25"
news_publication_date: "2026-10-25"
layout: "page"
language: "en-GB"
schema: "page"
changefreq: "monthly"
eyebrow: "Privacy"
headline: "What this site collects"
lead: "Very little, and nothing that identifies you unless you send a message."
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
## What does the site itself store?

Only your choice of light, dark or system theme, saved in your browser's
local storage so the next page uses it. No cookies are set by the site.

## Who hosts it?

The site is served by Cloudflare Workers. Cloudflare processes the technical
data any web request carries, such as your IP address, under its own privacy
policy.

## What about analytics?

Cloudflare's proxy adds its Web Analytics script to each page. The site's
content security policy only allows scripts from corrallib.com itself, so
browsers that enforce the policy do not load it.

## What happens to a message I send?

The contact form posts to Formspree, which delivers it by email. Your name,
email address and message are used only to reply to you.

## Does corralctl send data anywhere?

The corralctl binary talks to the forges you point it at, with your own
credentials. Its MCP server, in its default read-only mode, makes no network
calls at all.

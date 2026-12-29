---
name: "Corral"
short_name: "Corral"
title: "Frequently asked questions about corralctl | Corral"
description: "Answers about corralctl: what it is, which forges it supports, whether it deletes anything, running it unattended, Windows, backups, the MCP server and the licence."
keywords: "corralctl faq, corralctl questions, does corralctl delete repositories, corralctl windows"
author: "Sebastien Rousseau"
date: "2026-12-27"
news_publication_date: "2026-12-27"
layout: "page"
language: "en-GB"
schema: "page"
changefreq: "monthly"
eyebrow: "FAQ"
headline: "Frequently asked questions"
lead: "Short answers first; each links to the page with the detail where there is one."
nav_faqs: "true"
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
## What is corralctl?

corralctl is a free, open-source command-line tool and MCP server, written in Go under the GPL-3.0, that clones your repositories from six forges into one organised local layout and keeps them in sync.

## Which forges does it work with?

GitHub, GitLab, Gitea, Forgejo, Codeberg and Bitbucket. Repositories cloned by hand from any other host still work with the index, the MCP server and symbol lookup.

## I have several accounts or organisations. Can one workspace hold them all?

Yes. Use --layout by-owner, which gives each owner a directory with the usual layout inside. corralctl migrate --layout by-owner moves an existing workspace, after checking every move first.

## Which version should I run?

0.0.68 or newer. Earlier versions have a security problem that 0.0.68 fixes; the security page explains it.

## Does it delete repositories that were deleted on the forge?

Not during a normal run. --orphans reports them, and the explicit prune command removes only those that pass the unpublished-work checks, after you confirm with --yes.

## Can I run it from cron or a systemd timer?

Yes. It runs non-interactively by default and every git credential prompt is turned off, so a scheduled run never hangs waiting for input.

## Where do repositories with no primary language go?

Into the Other ecosystem folder, for example Public/Other/my-repo.

## Does it work on Windows?

Binaries are published for Windows, but macOS Finder tags do nothing there and it is less tested than on macOS and Linux; WSL is the better-tested route.

## Is it a backup tool?

No. It clones working copies to read and edit. For archival copies that keep every ref, use git clone --mirror or a purpose-built backup tool.

## Does the MCP server send my code anywhere?

Not in its default read-only mode: it makes no network calls and never contacts the GitHub API. Only the opt-in clone and sync tools reach the network, through git.

## How much does it cost?

Nothing. corralctl is free software under the GNU General Public License v3.0.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What is corralctl?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "corralctl is a free, open-source command-line tool and MCP server, written in Go under the GPL-3.0, that clones your repositories from six forges into one organised local layout and keeps them in sync."
      }
    },
    {
      "@type": "Question",
      "name": "Which forges does it work with?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "GitHub, GitLab, Gitea, Forgejo, Codeberg and Bitbucket. Repositories cloned by hand from any other host still work with the index, the MCP server and symbol lookup."
      }
    },
    {
      "@type": "Question",
      "name": "I have several accounts or organisations. Can one workspace hold them all?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. Use --layout by-owner, which gives each owner a directory with the usual layout inside. corralctl migrate --layout by-owner moves an existing workspace, after checking every move first."
      }
    },
    {
      "@type": "Question",
      "name": "Which version should I run?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "0.0.68 or newer. Earlier versions have a security problem that 0.0.68 fixes; the security page explains it."
      }
    },
    {
      "@type": "Question",
      "name": "Does it delete repositories that were deleted on the forge?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Not during a normal run. --orphans reports them, and the explicit prune command removes only those that pass the unpublished-work checks, after you confirm with --yes."
      }
    },
    {
      "@type": "Question",
      "name": "Can I run it from cron or a systemd timer?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. It runs non-interactively by default and every git credential prompt is turned off, so a scheduled run never hangs waiting for input."
      }
    },
    {
      "@type": "Question",
      "name": "Where do repositories with no primary language go?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Into the Other ecosystem folder, for example Public/Other/my-repo."
      }
    },
    {
      "@type": "Question",
      "name": "Does it work on Windows?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Binaries are published for Windows, but macOS Finder tags do nothing there and it is less tested than on macOS and Linux; WSL is the better-tested route."
      }
    },
    {
      "@type": "Question",
      "name": "Is it a backup tool?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. It clones working copies to read and edit. For archival copies that keep every ref, use git clone --mirror or a purpose-built backup tool."
      }
    },
    {
      "@type": "Question",
      "name": "Does the MCP server send my code anywhere?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Not in its default read-only mode: it makes no network calls and never contacts the GitHub API. Only the opt-in clone and sync tools reach the network, through git."
      }
    },
    {
      "@type": "Question",
      "name": "How much does it cost?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Nothing. corralctl is free software under the GNU General Public License v3.0."
      }
    }
  ]
}
</script>

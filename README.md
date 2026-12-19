# CWE-Wise-Skills

[![CWE Directories](https://img.shields.io/badge/CWE%20Directories-374-blue.svg)](#repository-statistics)
[![SKILL.md Files](https://img.shields.io/badge/SKILL.md%20Files-28%2C086-green.svg)](#repository-statistics)
[![Root License](https://img.shields.io/badge/Root%20License-MIT-lightgrey.svg)](#licensing-and-attribution)

A curated, provenance-tracked collection of cybersecurity skills for AI coding and security agents, organized around the Common Weakness Enumeration (CWE) taxonomy.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Purpose and Goals](#purpose-and-goals)
- [Key Features](#key-features)
- [Repository Statistics](#repository-statistics)
- [CWE Directory Structure](#cwe-directory-structure)
- [Skill Organization and Naming Convention](#skill-organization-and-naming-convention)
- [How to Browse and Find Skills](#how-to-browse-and-find-skills)
- [How to Use These Skills](#how-to-use-these-skills)
- [Example Skill Directory and File Structure](#example-skill-directory-and-file-structure)
- [Supported File Types](#supported-file-types)
- [Licensing and Attribution](#licensing-and-attribution)
- [Security and Responsible Use](#security-and-responsible-use)
- [Contribution Guidelines](#contribution-guidelines)
- [Quality and Duplicate-Checking Policy](#quality-and-duplicate-checking-policy)
- [Disclaimer](#disclaimer)
- [Acknowledgments](#acknowledgments)

---

## Project Overview

**CWE-Wise-Skills** aggregates, normalizes, and organizes cybersecurity skills (`SKILL.md` playbooks, secure code review guides, vulnerability hunting workflows, and helper Python scripts) by the primary software or security weakness they address.

Rather than scattering security prompts across unrelated repositories, CWE-Wise-Skills maps weakness-specific skills to **CWE** identifiers and preserves upstream commit provenance, per-skill `LICENSE` files, and `ATTRIBUTION.md` records wherever applicable.

## Purpose and Goals

- **Taxonomy-first organization**: Group vulnerability discovery, SAST review, and remediation skills by CWE ID so practitioners and AI agents can locate relevant guidance quickly.
- **Supply-chain transparency**: Maintain verifiable upstream repository URLs, immutable source commit SHAs, original file paths, and license notices.
- **Safe curation**: Filter out unverified, unlicensed, duplicate, or unsafe content before integration.

## Key Features

- **Broad CWE coverage** across **374** CWE-organized top-level directories (**122** `CWE-<id>/` directories and **252** descriptive `CWE-<id> <Name>/` directories).
- **Structured skill format** centered on `SKILL.md` instructions, optional `references/`, and optional `.py` helper scripts.
- **Per-skill provenance & licensing** with **2,244** `LICENSE` files and **1,372** `ATTRIBUTION.md` records across the repository.
- **Classification index** in [`classification/`](classification/README.md) for browsing CWE counts and source mappings.

## Repository Statistics

Measured on `main` (`4329402846965df7109e4fc59d4766be58e4b27b`):

| Metric | Verified Count |
|---|---:|
| Total tracked files | 41,431 |
| Total `SKILL.md` files | 28,086 |
| `SKILL.md` files in `CWE-<id>/` directories | 1,323 |
| `CWE-<id>/` top-level directories | 122 |
| `CWE-<id> <Name>/` top-level directories | 252 |
| Total CWE-organized top-level directories | 374 |
| Per-skill `LICENSE` files | 2,244 |
| Per-skill `ATTRIBUTION.md` files | 1,372 |

## CWE Directory Structure

The repository contains both standardized CWE-ID directories and earlier descriptive CWE-named folders, plus general/classification directories:

- `CWE-<id>/` (122 directories, e.g., `CWE-79/`, `CWE-89/`, `CWE-639/`, `CWE-918/`, `CWE-1427/`) — standardized CWE-ID directories used for curated and newly integrated skills.
- `CWE-<id> <Name>/` (252 directories, e.g., `CWE-22 Path Traversal/`, `CWE-89 SQL Injection/`) — baseline descriptive CWE folders indexed in [`classification/CWE-folders.md`](classification/CWE-folders.md).
- `GENERAL/`, `Cross-cutting/`, `HIGH/`, `MEDIUM/`, `No-CWE/` — non-CWE or multi-weakness methodology, recon, and triage skills.
- [`classification/`](classification/README.md) — CWE folder index (`CWE-folders.md`), counts (`cwe-counts.csv`), and source coverage (`source-coverage.csv`).

## Skill Organization and Naming Convention

All newly integrated CWE-mapped skills follow the standardized directory format:

```text
CWE-<id>/cwe-<id>-<slug>/
├── SKILL.md
├── LICENSE
├── ATTRIBUTION.md
├── references/        # optional supporting .md documentation
└── scripts/           # optional .py helper scripts
```

Legacy imports inside `CWE-<id>/` may use `<CWE-id>/<source-repo>/<slug>/` or `<CWE-id>/<slug>/`.

## How to Browse and Find Skills

1. **By CWE number**: Open the corresponding `CWE-<id>/` directory directly (for example, [`CWE-89/`](CWE-89/) for SQL Injection, [`CWE-639/`](CWE-639/) for IDOR/BOLA, or [`CWE-1427/`](CWE-1427/) for LLM Prompt Injection).
2. **By CWE index**: Browse [`classification/CWE-folders.md`](classification/CWE-folders.md) for the 252 baseline CWE folder list or [`classification/cwe-counts.csv`](classification/cwe-counts.csv) for counts.
3. **By search**: Search for `SKILL.md` files or CWE identifiers (`CWE-79`, `CWE-918`, etc.) using GitHub search or `git grep`.

## How to Use These Skills

1. **Select a skill** matching the weakness or review task you are working on.
2. **Inspect the complete `SKILL.md`** and any files in `references/` or `scripts/` before using them.
3. **Check `LICENSE` and `ATTRIBUTION.md`** in that skill's directory to confirm applicable redistribution and attribution terms.
4. **Load the `SKILL.md`** into your AI coding/security assistant (such as Claude Code, Antigravity, Gemini CLI, or Codex) as a skill or reference prompt within an **authorized** testing or code-review scope.

## Example Skill Directory and File Structure

Example from [`CWE-1427/cwe-1427-ai-agent-redteam/`](CWE-1427/cwe-1427-ai-agent-redteam/):

```text
CWE-1427/cwe-1427-ai-agent-redteam/
├── ATTRIBUTION.md
├── LICENSE
├── SKILL.md
├── references/
│   ├── agent-redteam-tooling.md
│   ├── automated-jailbreak-multiturn.md
│   ├── excessive-agency-tool-abuse.md
│   ├── indirect-prompt-injection.md
│   ├── mcp-tool-poisoning.md
│   └── memory-context-poisoning.md
└── scripts/
    └── ... (.py helper scripts)
```

Example single-file SAST skill from [`CWE-89/cwe-89-sast-sqli/`](CWE-89/cwe-89-sast-sqli/):

```text
CWE-89/cwe-89-sast-sqli/
├── ATTRIBUTION.md
├── LICENSE
└── SKILL.md
```

## Supported File Types

Newly imported skill directories are restricted to:

- `.md` — skill instructions (`SKILL.md`) and supporting documentation (`references/*.md`).
- `.py` — Python helper or analysis scripts (`scripts/*.py`).
- `LICENSE` / `ATTRIBUTION.md` — per-skill licensing and provenance records.

Binaries, compiled executables, archives, shell scripts (`.sh`), `node_modules/`, and unrelated assets are excluded from new skill imports.

## Licensing and Attribution

- The repository root [`LICENSE`](LICENSE) is the **MIT License** (covering repository-level scaffolding).
- **Individual skills do not all share a single license.** Third-party imported skills carry their own per-skill `LICENSE` file (such as MIT or Apache-2.0) and `ATTRIBUTION.md` documenting the upstream repository URL, original source path, immutable commit SHA, author/organization, and applicable license.
- Additional upstream license texts preserved at the repository root include `LICENSE-AI_SECURITY_SKILLS`, `LICENSE-Anthropic-Cybersecurity`, `LICENSE-Claude-BugHunter`, `LICENSE-DevelopersCoffee`, `LICENSE-SnailSploit-claude-red`, `LICENSE-hack23`, `LICENSE-trailofbits`, and `LICENSE_CyberStrike`.
- Always check the `LICENSE` and `ATTRIBUTION.md` inside each skill directory before redistributing or modifying that skill.

## Security and Responsible Use

- **Authorized use only**: Use these skills strictly for authorized security testing, defensive code review, vulnerability research, and educational purposes.
- **Review before execution**: Never blindly execute scripts, payloads, or commands from any skill. Read and validate all `.py` scripts and `.md` instructions in an isolated environment before running them.
- **No guarantees**: Skills are curated from diverse public upstream repositories; neither safety nor effectiveness is guaranteed for every target or environment.

## Contribution Guidelines

Contributions of new, high-quality, CWE-mapped skills are welcome provided they meet repository standards:

1. **Verifiable provenance**: Include exact upstream repository URL, original file path, and immutable commit SHA in `ATTRIBUTION.md` (if third-party).
2. **Permissive licensing**: Include the exact upstream `LICENSE` file confirming redistribution and modification are permitted (e.g., MIT, Apache-2.0, BSD). Do not submit skills without clear redistribution rights.
3. **Accurate CWE mapping**: Place the skill in `CWE-<id>/cwe-<id>-<slug>/` only when the skill clearly addresses that primary weakness.
4. **Allowed files only**: Include only `.md`, `.py`, `LICENSE`, and `ATTRIBUTION.md`.
5. **One skill per commit**: Keep each new skill import or remediation isolated in its own commit for clean auditability.

## Quality and Duplicate-Checking Policy

Before accepting new skills:

- **Duplicate prevention**: Candidates are checked against existing destination `SKILL.md` hashes, normalized content hashes, and slugs to avoid exact or redundant duplicates.
- **Security screening**: Candidates are statically screened for unsafe automation, credential theft, malware/backdoor patterns, hidden Unicode/control characters, and prohibited binaries.
- **Actionability**: Empty stubs, generic wrappers, and skills lacking substantive technical guidance are held or rejected.

## Disclaimer

This repository is an independent community curation of cybersecurity skills and is **not** affiliated with, endorsed by, or officially maintained by MITRE or the CWE™ program. Upstream examples, fixes, and scripts are provided as-is without warranty; always verify findings and code independently.

## Acknowledgments

Thank you to the open-source security researchers, tool authors, and skill maintainers whose permissively licensed work is attributed in the per-skill `ATTRIBUTION.md` files and root `LICENSE-*` notices across this repository.

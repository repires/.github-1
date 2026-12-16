# Open Horizon Community Health Files

This directory contains GitHub Community Health Files that apply as defaults to all repositories in the `open-horizon` organization.

## Purpose

GitHub looks for certain files in the `.github` repository (this repo) to provide organization-wide defaults:

- **SUPPORT.md** - Displayed in the right-hand sidebar of Issues and PRs across all org repositories
- **Issue templates** (`.github/ISSUE_TEMPLATE/`) - Default templates used when a repository doesn't have its own
- **PR templates** (`.github/PULL_REQUEST_TEMPLATE/`) - Default PR template used when a repository doesn't have its own
- **CONTRIBUTORS.md** - Project-wide contributor recognition

## How It Works

When a repository in the `open-horizon` organization doesn't have its own:
- Issue templates → GitHub falls back to templates in this directory
- PR template → GitHub falls back to template in this directory
- SUPPORT.md → GitHub displays this file's content in the support sidebar

Repositories can override any of these by adding their own files in their local `.github/` directory.

## Files

| File | Purpose |
|------|---------|
| `SUPPORT.md` | Support resources shown in issue/PR sidebar |
| `.github/ISSUE_TEMPLATE/bug_report.md` | Default bug report template |
| `.github/ISSUE_TEMPLATE/feature_request.md` | Default feature request template |
| `.github/ISSUE_TEMPLATE/config.yml` | Issue template configuration (disables blank issues, adds contact links) |
| `.github/PULL_REQUEST_TEMPLATE/pull_request_template.md` | Default PR template |
| `CONTRIBUTORS.md` | Project-wide contributor recognition |

## Updating

To update these defaults:
1. Edit the relevant file in this directory
2. Open a PR against the `master` branch of this repository
3. Once merged, changes apply to all org repositories without their own overrides

## Repository-Specific Overrides

To override in a specific repository, create the corresponding file in that repository's `.github/` directory:
- `.github/ISSUE_TEMPLATE/bug_report.md` - Custom bug report template
- `.github/PULL_REQUEST_TEMPLATE/pull_request_template.md` - Custom PR template
- `SUPPORT.md` - Repository-specific support resources
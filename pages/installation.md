---
title: Installation
layout: page
nav_enabled: true
nav_order: 5
last_modified_date: 17-12-2026
---
<style>
h2 {
color: #f77e7e; /* $red-000 */
 }
</style>
# CellRex Installation Guide
{: .no_toc }
<details closed markdown="block">
<summary>
 Table of contents
</summary>
 {: .text-delta }
- TOC
{:toc}
</details>
-----

# System Requirements

Before installing CellRex, please ensure your system meets the following requirements:

- **Memory**: Minimum 8GB RAM (16GB recommended for large datasets)
- **Storage**: At least 2GB free disk space for installation
- **Containerization**: Docker with Compose v2 (`docker compose`) or Podman with `podman compose`
- **Network**: Internet connection for initial setup and dependencies

# Compatibility Matrix

The *Last tested* column shows the CellRex version each entry was verified with. Since v1.1.0, every change is also tested automatically on Linux (build and start of the Docker stack, API and frontend tests).

## Server Operating Systems (FastAPI Backend)

| Operating System | Version | Status | Last tested | Notes |
|------------------|---------|--------|-------------|-------|
| **Linux Ubuntu** | 26.04 | ✅ **Tested & Working** | v1.1.0 | Automated CI (GitHub Actions); recommended for production |
| **Linux Ubuntu** | 22.x, 24.x | ✅ **Tested & Working** | v1.0 | Recommended for production |
| **macOS** | 26.x | ✅ **Tested & Working** | v1.1.0 | Docker Desktop; development environment |
| **macOS** | 14.x, 15.x | ✅ **Tested & Working** | v1.0 | Development environment |
| **Windows** | 10 | ✅ **Tested & Working** | v1.0 | - |

## Client Web Browsers (Streamlit Frontend)

| Browser | Version | Status | Last tested | Notes |
|---------|---------|--------|-------------|-------|
| **Google Chrome** | - | ✅ **Tested & Working** | v1.1.0 | Recommended browser; light and dark theme checked |
| **Mozilla Firefox** | - | ✅ **Tested & Working** | v1.0 | Fully supported |
| **Safari** | - | ✅ **Tested & Working** | v1.0 | macOS/iOS compatible |
| **Brave** | - | ✅ **Tested & Working** | v1.0 | Likely compatible (Chromium-based) |

# Updating CellRex

New versions are published on the [GitHub releases page](https://github.com/cellrex/cellrex/releases), each with update instructions. Typically:

```bash
git pull
docker compose build --no-cache
docker compose up -d
```

Back up your SQLite database file (in `LOCAL_PATH_SQLITE`) before updating.

## Legend

- ✅ **Tested & Working**: Fully tested and confirmed compatible
- ⚠️ **Not Tested**: Expected to work but not yet verified
- ❌ **Known Issues**: Tested but has compatibility problems

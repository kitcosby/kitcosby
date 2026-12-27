# Installation Guide

This is the front door to everything in these repositories. It tells
you how to install **Lampy** — the self-hosted forum stack with AI
features that most of this work runs on — and then maps the companion
repositories: the Lampy family itself, the connectors and tools the
AI team works through, and the content projects (R Theory, the Bible
database, the genealogy) that Lampy serves.

## 1. Install Lampy (Windows)

Lampy runs a full Linux server stack on Windows through WSL2 — no
Docker required. One install gives you a forum, a local LLM, a mail
server, a PostgreSQL database with vector search, a browser-based
code editor, and local copies of the R Theory and Bible websites.

### Requirements

- Windows 10 version 2004+ or Windows 11 (64-bit)
- 30 GB free disk space (the install is ~25 GB)
- 8 GB RAM minimum, 16 GB recommended
- Administrator rights (for the install only)
- Internet access (for the initial download)

### Steps

1. Go to **[lampy-installer](https://github.com/kitcosby/lampy-installer)**
   and download **install-v2.ps1** (or clone the repo).
2. Right-click PowerShell → **Run as administrator**.
3. Allow the script to run, then start the installer:
   ```powershell
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser -Force
   .\install-v2.ps1 -ReleaseTag v2.0.0
   ```
4. The installer asks you to set a password for the Lampy services
   (typed twice, never echoed, stored in a locked file). It then:
   - Downloads the Lampy system image (13 GB, in 14 chunks from
     GitHub Releases) and verifies every chunk's SHA256 — on a
     re-run it skips verified chunks and re-downloads only corrupt
     or missing ones
   - Enables WSL2 if it isn't already (it may ask you to reboot
     once, then re-run the installer)
   - Imports the Lampy system as a WSL distro named `lampy`
   - Compiles PostgreSQL 16.10, TimescaleDB 2.17.2, pgvector 0.8.0,
     and pgvectorscale 0.9.1 from source (10–15 minutes)
   - Starts all services and registers Lampy to start automatically
     when Windows boots

> **Already have the image on disk?** Skip the download:
> ```powershell
> .\install-v2.ps1 -ReleaseTag v2.0.0 -TarballPath "C:\path\to\lampy-new.tar"
> ```

### After the install

Open your browser:

- **Forum:** http://localhost/app/ — the first visit asks you to
  create the forum's admin account
- **R Theory site:** http://localhost/r-theory/
- **Bible site:** http://localhost/bible/
- **code-server** (VS Code in the browser): http://localhost:8080/
- **Ollama** (the local LLM): http://localhost:11434/

What you get:

| Program | Role |
|---|---|
| PostgreSQL 16 | Database (TimescaleDB, pgvector, pgai) |
| Apache 2 | Web server; serves the forum and the two websites |
| Ollama | Local LLM runtime |
| Apache James | Mail server |
| code-server | VS Code in the browser (:8080) |
| pgai-worker | Vectorizer worker (semantic search) |
| Forum | Flask app — the discussion forum itself |

The install is per-user, under `%LOCALAPPDATA%\Lampy\`. A Scheduled
Task named `Lampy` starts the services at boot. Ports used: 80, 443,
5432 (PostgreSQL), 8080 (code-server), 11434 (Ollama), and the mail
ports 2525/2465/2587/1143/1993/1110.

**Managing it:**

```powershell
# Service status
wsl -d lampy -u root -- supervisorctl -c /etc/supervisor/conf.d/lampy.conf status

# Stop / start Lampy
Stop-ScheduledTask -TaskName "Lampy"; wsl --terminate lampy
Start-ScheduledTask -TaskName "Lampy"

# Uninstall
.\uninstall.ps1 -DistroName lampy -InstallDir "$env:LOCALAPPDATA\Lampy"
```

Full details, password management, backups, and troubleshooting
live in the
**[lampy-installer README](https://github.com/kitcosby/lampy-installer#readme)** —
that document governs if anything here and there ever disagree.

## 2. The Lampy family of repositories

Lampy itself is five repositories with distinct jobs. You only need
the first one to install; the rest are for building, administering,
and understanding the system.

| Repository | What it is | How you use it |
|---|---|---|
| [lampy-installer](https://github.com/kitcosby/lampy-installer) | The Windows installer (Section 1) | Download `install-v2.ps1` and run it |
| [lampy-single](https://github.com/kitcosby/lampy-single) | The all-in-one stack as a single Docker image — the source the WSL system is built from | `docker pull kitcosby/lampy-single:latest`, or build it yourself (below) |
| [lampy-deps](https://github.com/kitcosby/lampy-deps) | Build dependencies: the Python wheelhouse and the Ollama distribution mirror | Its README links the `build-deps-v1` parts (currently hosted on the legacy mirror — the repo's own release is still empty); download all `.partNN` files, concatenate in order, verify the MD5; needed only to build lampy-single from source |
| [lampy-admin](https://github.com/kitcosby/lampy-admin) | The administration console — service health, logs, restarts, database browser, mail admin, Gwen chat, Ollama model management; also home of the VM watcher | Ships inside the Lampy image and runs in the distro (web on `127.0.0.1:8090`, SSH admin on `8022`) — no separate install; the repo holds its source and docs |
| [lampy-temp-backup](https://github.com/kitcosby/lampy-temp-backup) | A verified backup/reference copy of the forum-stack codebase | Reference only — don't install from it; active development is in lampy-single, lampy-installer, and lampy-admin |

**Building the image from source:** clone lampy-single, place the
`wheelhouse/` and `ollama-donor/` directories from lampy-deps next
to its Dockerfile, then `docker build -t lampy-single .` — see
[BUILD.md in lampy-installer](https://github.com/kitcosby/lampy-installer/blob/main/BUILD.md)
for the full pipeline from Docker image to released WSL tarball.

## 3. Connectors and tools in the other repositories

These are the working tools of the project — the connectors the AI
team uses to reach Lampy, and the quality tooling everything passes
through. Most run against a Lampy install from Section 1.

- **[ai-team-intake](https://github.com/kitcosby/ai-team-intake)** —
  the AI team's public workbench. It holds the **artifact ledger**
  tooling (`register_artifact.py` and `verify_ledger.py` under
  `ai-team/artifact-ledger/`, with the PostgreSQL schema that creates
  the ledger database inside a Lampy install), a copy of the
  **deploy gate** (`tools/deploy_gate.py`), the system-analysis and
  cause-effect design documents, and the graded DeepSeek claim
  manifests for the R Theory audit. Clone it and start from its
  README; the ledger tools expect a running Lampy PostgreSQL.
- **[rad-pipeline](https://github.com/kitcosby/rad-pipeline)** — the
  QA pipeline for the Lampy platform, including the deploy-gate
  tooling that ships changes to Lampy's MCP gateway — the connector
  that lets the AI team query Lampy's databases — through
  pre-flight checks, an atomic swap, and post-flight verification.
- **[qa-ceg](https://github.com/kitcosby/qa-ceg)** — the
  cause-effect graphing QA system: AND-only `.ceg` graphs, exhaustive
  input-state enumeration, and generated test suites. This is the
  tooling behind the design documents in ai-team-intake. Clone it
  and follow its README.
- **[gwen-training](https://github.com/kitcosby/gwen-training)** —
  the training program for Gwen, the AI administrator of the Lampy
  stack: curriculum, exercises, and grading, run against the Ollama
  service of a Lampy install.

## 4. The content projects

Lampy serves two of these locally; all of them are public and can
also be read or cloned on their own.

- **[r-theory-rewrite](https://github.com/kitcosby/r-theory-rewrite)** —
  the public, intuition-first rewrite of R Theory (Volumes 0–IV),
  published via GitHub Pages. The Lampy installer bundles the latest
  copy at http://localhost/r-theory/.
- **[bible-project](https://github.com/kitcosby/bible-project)** —
  the Hebrew Bible database: the full Tanakh word-by-word with
  morphology, KJV and Young's Literal alignment, and a Strong's
  crosswalk. **[bible-platform](https://github.com/kitcosby/bible-platform)**
  holds the database, study app, and offline app together;
  **[BibleApp-pwa](https://github.com/kitcosby/BibleApp-pwa)** is
  the installable offline reader. The Lampy installer bundles the
  Bible site at http://localhost/bible/. (The older
  [Bible](https://github.com/kitcosby/Bible) and
  [BibleApp](https://github.com/kitcosby/BibleApp) repos are earlier
  copies — current work is in bible-project and bible-platform.)
- **[geometry-first](https://github.com/kitcosby/geometry-first)**
  and **[euclid-proofs](https://github.com/kitcosby/euclid-proofs)** —
  the geometry-first unification work and the claim-by-claim Euclid
  evaluations behind the R Theory audits.
  **[R-Theory](https://github.com/kitcosby/R-Theory)** is a backup
  mirror of the rewrite site's research pages.
- **[genealogy](https://github.com/kitcosby/genealogy)** — the
  verified-from-scratch family tree build.

## 5. Where to start

- **Just want Lampy?** Section 1 — one script, one password, done.
- **Want to build or change Lampy?** lampy-single + lampy-deps,
  then lampy-admin for how the running system is administered.
- **Want the team's tools and records?** ai-team-intake, with
  rad-pipeline and qa-ceg behind it.
- **Want the research itself?** r-theory-rewrite for R Theory,
  bible-project for the Bible database.

Questions and problems belong in the Issues of the repository they
concern — the installer repo for install problems.

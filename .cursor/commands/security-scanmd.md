# Security Scan (Repo + Container Images)

You are running a security workflow for vulnerability scanning. Follow these steps **in strict order** and do not skip any. Explain your plan first, then execute.

## Workflow input (n8n integration)

**The workflow input comes from the previous execution nodes in n8n**, which is a loop of repositories to be scanned. For each execution:

- **Repo to scan**: Use the **current loop item** as the workflow input. The repo path is provided as:
  - `repoPath` (required): absolute path to the repository directory to scan.
  - Optionally `repoName` (for report filenames), `scanContainers`, `allowInstall`.
- **Where input is read from** (in order of precedence):
  1. **Prompt/context**: If the user or n8n invocation includes a repo path (e.g. "Scan repo: `c:\path\to\repo`"), use that.
  2. **Environment**: `SECURITY_SCAN_REPO_PATH`.
  3. **File**: `workflow/input.json` in this workspace (n8n can write the current loop item here before invoking this workflow).
- **Output for n8n**: Write the report to `reports/security_scan_<repoName>_<date>.md` and a summary to `workflow/output.json` (report path, finding counts) so the next n8n node can consume it.
- Run **one repo per execution**; n8n’s loop drives multiple repos.

## 0) Safety & Scope
- NEVER run destructive commands (rm -rf, force pushes, etc.).
- ALWAYS ask for approval before any terminal command that modifies files, installs packages, or runs scans.
- Keep changes minimal, reversible, and clearly explained.
- Scope: Only touch files related to dependencies, Dockerfiles, manifests, or code mentioned in the prompt.

## 1) Discover & Analyze
- Identify the primary language(s) and build system (package.json → npm/yarn/pnpm, go.mod → Go, requirements.txt/Pipfile → Python, etc.).
- Search for container-related files: Dockerfile, docker-compose.yml, *.yaml/*.yml in k8s/helm, Chart.yaml, image references.
- List discovered images/tags/references.

## 2) Scan Source & Dependencies
- If tools like `npm audit`, `pip check`, `go mod tidy`, `safety`, `trivy`, `grype`, or `semgrep` are available/installed: run them.
- Otherwise, propose installing a lightweight scanner (e.g., via npm install -g snyk or similar) and ask for approval.
- Run dependency scans and static analysis if configured.

## 3) Scan Container Images (if applicable)
- If Dockerfile or image refs exist:
  - Build the image locally only if explicitly approved (docker build ...).
  - Run a container vulnerability scanner (grype, trivy, snyk container).
  - Generate SBOM if possible (syft or similar).

## 4) Report Generation
- Create or update a file: `reports/security_scan_<repoName>_<date>.md` (e.g. `security_scan_my-app_2025-02-17.md`) so each n8n loop item has its own report; use current date in `YYYY-MM-DD` format.
- Include:
  - Summary table: Finding | Severity | Location | Affected Package/Image | Fix Suggestion
  - Prioritized fixes (top 5 critical/high)
  - Exact commands run + summarized outputs
  - Next steps if fixes need manual decisions

## 5) Optional Fix & Verify
- If fixes are simple & safe (e.g., bump dependency version):
  - Propose patches/edits.
  - Ask for approval to apply.
  - Re-run scans and append "before/after" comparison to the report.
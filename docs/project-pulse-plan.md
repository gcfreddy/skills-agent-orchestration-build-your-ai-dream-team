# Project Pulse implementation plan

## Summary

Build Mona's lightweight, static Project Pulse dashboard so contributors can scan multiple projects, their owners, current status, recent activity, priority or risk, and a short summary. The page must open as a dashboard (not a directory listing) from the VS Code **Run Project Pulse Dashboard** configuration.

The repository has no existing application framework, package manifest, or app implementation to extend. Keep this dependency-free: static HTML, CSS, JSON, and a small browser-side renderer; use the Codespace's Python 3 HTTP server for previewing JSON over HTTP. Follow the project brief and the Designer and Coder agent file-scope rules.

## Ordered implementation steps and file assignments

### 1. Agree on the shared interface contract

The Orchestrator shares this plan's requirements with both specialists before implementation. This is a coordination step, not a file-editing task.

- Data is a top-level `projects` array in `app/project-data.json`.
- Every project has `name`, `owner`, `status`, `recentActivity`, and `priority`. Include a concise `summary` as well to meet the contributor-friendly summary requirement.
- Use consistent, human-readable status and priority values. Sample entries should be clearly illustrative rather than claims about Mona's actual projects.
- The HTML uses `.dashboard` for the main dashboard region, `.project-card` for each rendered project, and clear hooks for status and priority badges. It displays all required fields plus the summary.
- Use these hooks and data fields as the integration contract; the Designer and Coder should not edit one another's files.

### 2. Implement presentation and application in parallel

Once the contract is agreed, these assignments can run in parallel because the file scopes do not overlap and the markup/data hooks are fixed:

- **Designer — `app/styles.css` only.** Deliver a polished, responsive dashboard style, including `.dashboard` and `.project-card`; clear information hierarchy; readable spacing and typography; rounded cards and subtle shadows; distinct status and priority treatments that do not rely on color alone; visible keyboard focus; and layouts that work on narrow screens. Keep styles aligned to the agreed HTML hooks.
- **Coder — `app/index.html`, `app/project-data.json`, and `.vscode/launch.json` only.**
  - `app/index.html`: set the exact page title to “Project Pulse”; link `styles.css`; load `project-data.json`; provide semantic headings and a dashboard container; render one `.project-card` per project, showing name, owner, status, recent activity, priority, and summary. Include readable loading, empty, and data-load error states.
  - `app/project-data.json`: provide a valid top-level `projects` array with multiple clearly illustrative records and all agreed fields.
  - `.vscode/launch.json`: use strict JSON with no comments. Add a configuration named **Run Project Pulse Dashboard** that runs `python3 -m http.server 5500` with `cwd` set to `${workspaceFolder}/app`; configure `serverReadyAction` to open `http://localhost:%s/index.html` when the server is ready. This serves the app directory while opening `index.html`, rather than opening a directory listing.

### 3. Integrate and validate sequentially

After both specialists finish, the Orchestrator reviews the four assigned files together against the shared contract. Resolve integration issues with the owner of the affected file (Designer for CSS, Coder for HTML/data/launch); then perform the full validation below. This step is sequential because it depends on both parallel deliverables.

## Dependencies and ordering decisions

- **Runtime/build dependencies:** none to install; no framework, bundler, or package manager is needed. The preview requires Python 3 and VS Code's launch/debug support, available in the Codespace environment.
- **Data-to-UI dependency:** the agreed JSON schema and field names must be fixed before the Coder implements the renderer. The page must fetch the JSON from the served app directory; do not rely on opening the HTML as a `file://` URL.
- **Markup-to-style dependency:** the shared selectors and badge hooks above must be agreed before parallel work. The Coder owns markup; the Designer owns CSS.
- **Parallel work:** after that contract is fixed, Designer CSS and Coder HTML/data/launch work can proceed concurrently. Their file assignments are disjoint.
- **Sequential work:** contract alignment comes first; integrated review and end-to-end checks follow both implementations. Any follow-up edit remains with the owning specialist.

## Edge cases and risks

- Handle a missing, invalid, or empty `projects` list with a useful visible state rather than a blank dashboard or uncaught failure.
- Render JSON-provided values as text (for example, with DOM `textContent`), not interpolated HTML, so project data is displayed safely.
- Make status and priority understandable in text as well as color, and preserve legibility, focus visibility, and usable card layout at small viewport widths.
- Ensure the launch working directory is exactly `app/`, the server command uses the specified port, the ready pattern matches Python's server-start output, and the URL ends in `/index.html`.
- No official project names, status taxonomy, priority scale, or brand assets are given. Avoid presenting invented sample records as real team commitments; keep labels consistent and simple.

## Validation expectations

1. Parse both JSON files with `python3 -m json.tool app/project-data.json` and `python3 -m json.tool .vscode/launch.json`.
2. Inspect `app/index.html` to confirm the exact “Project Pulse” title, references to `styles.css` and `project-data.json`, `.project-card` rendering, and visible name, owner, status, `recentActivity`, priority, and summary fields. Confirm `.dashboard` and `.project-card` selectors plus responsive rules, `border-radius`, and `box-shadow` in `app/styles.css`.
3. Use the existing `scripts/validate-exercise.sh` once all exercise outputs exist; it checks repository exercise conventions and required output files/phrases in addition to JSON validity.
4. In VS Code Run and Debug, select **Run Project Pulse Dashboard**. Confirm it starts the server from `app/`, opens `http://localhost:<port>/index.html`, shows project cards rather than a directory listing, and loads the JSON without browser-console or network errors. Stop the server after the smoke test.
5. Check the rendered page at desktop and narrow viewport widths; verify keyboard focus and that status/priority remain readable without color. If feasible, exercise empty and failed-data-load states.

## Open questions and assumptions

- The brief does not provide authoritative project records or a formal status/priority vocabulary. Use clearly illustrative records and concise, consistent labels until Mona supplies real data.
- The required five project fields are explicit; `summary` is an additional field to satisfy the brief's contributor-friendly summary requirement.
- No extra interactions (search, filtering, editing, or persistence) are requested; keep the first version read-only and static.

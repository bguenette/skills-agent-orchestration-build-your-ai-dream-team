# Project Pulse implementation plan

## 1. Summary

Project Pulse is a small static dashboard. It shows Mona's team which projects are active, who owns each one, its status, its recent activity, its priority or risk, and a short summary for contributors. It is built from four files:

| File | Purpose |
| --- | --- |
| `app/index.html` | Page markup plus one inline `<script>` that fetches `project-data.json` and renders the project cards |
| `app/styles.css` | All visual design: layout, cards, badges, responsive behavior, accessibility styling |
| `app/project-data.json` | Sample data with a top-level `projects` array |
| `.vscode/launch.json` | The **Run Project Pulse Dashboard** launch configuration. It serves `app/` with `python3 -m http.server 5500` and opens `http://localhost:%s/index.html` |

Requirements gathered from the repository:

- **Brief and step 3 instructions** (`.github/project-pulse-brief.md`, `.github/steps/3-step.md`):
  - Page title is exactly `Project Pulse`.
  - Cards use `project-card`.
  - CSS includes `.dashboard`, `.project-card`, `border-radius`, `box-shadow`, and a responsive layout.
  - Data uses a top-level `projects` key.
  - `launch.json` is strict JSON with no comments.
- **Coder agent rules** (`.github/agents/coder.agent.md`): `cwd` is `${workspaceFolder}/app` and the launch opens `index.html`.
- **Grader** (`.github/workflows/3-step.yml`): checks keyphrases and JSON validity only. It never runs the app.

Nothing exists in `app/` yet. `.vscode/` contains only `tasks.json`, which must not be modified. No agent stages, commits, or pushes; the learner controls git.

## 2. File assignments

| File | Owner | Notes |
| --- | --- | --- |
| `app/index.html` | **Coder** | Only the Coder edits this file. It implements the markup and render script using the class names in the shared contract (section 5). The Designer's needs (class hooks, the stylesheet link, ARIA and semantic structure) are written into the contract, so the Designer never edits this file. If the Designer wants markup changed after review, the Orchestrator passes the request to the Coder. |
| `app/styles.css` | **Designer** | Only the Designer edits this file. It styles only the class names in the contract. |
| `app/project-data.json` | **Coder** | Follows the schema in section 5. |
| `.vscode/launch.json` | **Coder** | Strict JSON, no comments. |

Out of scope for both agents: `.vscode/tasks.json`, everything under `.github/` and `.devcontainer/`, `scripts/`, and `docs/` (except this plan, which the Orchestrator saves). Do not add any other files, such as a separate `app.js`. The script stays inline in `app/index.html`.

## 3. Designer responsibilities (`app/styles.css`)

- Build a polished dashboard frontend, not a plain page. The first view should clearly read as "Project Pulse".
- Lay out the page:
  - `.dashboard` is a centered container with a max-width of about 1200px and comfortable padding.
  - The header has a clear title hierarchy and a summary strip with status counts.
  - `.project-grid` uses CSS Grid: `repeat(auto-fill, minmax(280px, 1fr))` with a gap, which gives one column on small screens.
- Style the cards. `.project-card` needs `border-radius`, `box-shadow`, padding, a clear order (name → owner → badges → summary → activity), and a subtle hover or focus-within lift.
- Style the status badges (`.status-badge` plus modifiers) and priority badges (`.priority-badge` plus modifiers):
  - Each badge shows a text label, so meaning never depends on color alone.
  - Text contrast is at least 4.5:1, and badge borders or backgrounds at least 3:1.
  - Include neutral styling for the `-unknown` modifiers.
  - Give high priority a stronger visual cue, such as a left accent border on the card via `.project-card.priority-high`.
- Style the message states: `.dashboard-message` with `.is-loading`, `.is-empty`, and `.is-error`.
- Accessibility styling:
  - Visible `:focus-visible` outlines.
  - A `.visually-hidden` utility class.
  - `@media (prefers-reduced-motion: reduce)` turns off transitions.
  - Text stays readable at 200% zoom.
- Long text: use `overflow-wrap: anywhere` on names, owners, and activity so long text wraps instead of overflowing. Do not truncate the text that carries the meaning.
- Responsive behavior: check widths of 320px, 768px, and 1280px or more. Use a `@media` breakpoint for header and summary stacking.
- Optional: `prefers-color-scheme: dark` support (see open questions).
- Report the design decisions and tradeoffs to the Orchestrator, and recommend any markup changes for the Coder rather than making them.

## 4. Coder responsibilities

**`app/project-data.json`**

- Valid JSON with a top-level `projects` array of 4–6 realistic projects.
- Cover every status and priority value, including at least one long `recentActivity` string to test wrapping.

**`app/index.html`**

- `<!doctype html>`, `lang="en"`, the viewport meta tag, `<title>Project Pulse</title>`, and `<link rel="stylesheet" href="styles.css">`.
- Semantic structure as defined in the contract: `header`, `main.dashboard`, an `h1` reading "Project Pulse", and a list of cards.
- Inline script:
  - `fetch("project-data.json")`, check `response.ok`, then parse the JSON.
  - Validate the shape: `data.projects` must be an array.
  - Render one `.project-card` per project, showing `name`, `owner`, `status`, `recentActivity`, `priority`, and `summary` if present.
  - Build elements with `textContent` and `createElement`, never `innerHTML` with data, to prevent injection.
  - Normalize status and priority (trim, lowercase, spaces to `-`). Map known values to labels and classes; anything else falls back to the `-unknown` classes and shows the raw text.
  - Fill in the summary counts.
  - Show the loading, empty, and error states in `.dashboard-message`.
- The literal tokens `status`, `recentActivity`, `priority`, `project-card`, and `project-data.json` must appear in the file. The grader checks for them, and the render code naturally includes them.

**`.vscode/launch.json`**

- Exactly this content (strict JSON, no comments, no trailing commas):

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Run Project Pulse Dashboard",
      "type": "node-terminal",
      "request": "launch",
      "command": "python3 -m http.server 5500",
      "cwd": "${workspaceFolder}/app",
      "serverReadyAction": {
        "action": "openExternally",
        "pattern": "Serving HTTP on .* port ([0-9]+)",
        "uriFormat": "http://localhost:%s/index.html"
      }
    }
  ]
}
```

- Report what changed, what was validated, and any remaining risks.

## 5. Shared contract (dependencies both agents rely on)

The Designer and Coder both work from this contract. Changing it after Phase 2 starts requires the Orchestrator to coordinate both agents.

### 5.1 `app/project-data.json` schema

```json
{
  "updatedAt": "2026-12-11",
  "projects": [
    {
      "id": "pulse-api",
      "name": "Pulse API",
      "owner": "Mona",
      "status": "on-track",
      "priority": "high",
      "recentActivity": "Merged pagination support for the projects endpoint.",
      "summary": "Backend service that powers the Project Pulse dashboard."
    }
  ]
}
```

| Field | Type | Required | Allowed values |
| --- | --- | --- | --- |
| `projects` | array | yes (top level) | — |
| `name` | string | yes | — |
| `owner` | string | yes | — |
| `status` | string | yes | `on-track`, `at-risk`, `blocked`, `paused`, `completed` |
| `priority` | string | yes | `high`, `medium`, `low` |
| `recentActivity` | string | yes | — |
| `summary` | string | optional | Short summary for contributors |
| `id` | string | optional | Used for stable `aria-labelledby` ids; the Coder falls back to the array index |
| `updatedAt` | string | optional (top level) | ISO date, shown in the header if present |

Status display labels: On track, At risk, Blocked, Paused, Completed.
Priority display labels: High, Medium, Low.

### 5.2 Markup structure and CSS class names

```
body
└─ div.dashboard-shell
   ├─ header.dashboard-header
   │  ├─ h1.dashboard-title            "Project Pulse"
   │  ├─ p.dashboard-subtitle
   │  └─ ul.dashboard-summary          (li.summary-item > span.summary-count + span.summary-label)
   └─ main.dashboard  (id="main")
      ├─ div.dashboard-message  role="status" aria-live="polite"  (+ .is-loading | .is-empty | .is-error)
      └─ ul.project-grid  aria-label="Projects"
         └─ li
            └─ article.project-card.status-<value>.priority-<value>  aria-labelledby="<id>-name"
               ├─ header.project-card-header
               │  ├─ h2.project-name  id="<id>-name"
               │  └─ p.project-owner   ("Owner: " + owner)
               ├─ div.project-badges
               │  ├─ span.status-badge.status-<value>      (visible text label)
               │  └─ span.priority-badge.priority-<value>  ("Priority: High")
               ├─ p.project-summary            (only if summary present)
               └─ div.project-activity
                  ├─ h3.project-activity-label  "Recent activity"
                  └─ p.project-activity-text
```

- Modifier classes:
  - `status-on-track`, `status-at-risk`, `status-blocked`, `status-paused`, `status-completed`, `status-unknown`
  - `priority-high`, `priority-medium`, `priority-low`, `priority-unknown`
- Utility class: `.visually-hidden`.
- The selectors `.dashboard` and `.project-card` must appear literally in `styles.css`.

### 5.3 Step dependencies

- Step 1 (this contract) → Steps 2a, 2b, 2c.
- Step 2a (data) + Step 2b (HTML) + Step 2c (CSS) → Step 3 (integration review).
- Step 2d (`launch.json`) → Step 3 (needed to preview the app).
- Step 3 → Step 4 (fixes) → Step 5 (final validation).

## 6. Ordered implementation steps and parallel work decisions

| Step | Work | Agent | Files | Mode |
| --- | --- | --- | --- | --- |
| 1 | Confirm the shared contract (section 5). The Designer may suggest class or ARIA changes before work starts. | Orchestrator, with Designer input | none (this plan) | **Sequential**: everything depends on it |
| 2a | Create the sample data | Coder | `app/project-data.json` | **Parallel** with 2c |
| 2b | Build the markup and render script | Coder | `app/index.html` | **Parallel** with 2c |
| 2c | Build the visual design | Designer | `app/styles.css` | **Parallel** with 2a, 2b, 2d |
| 2d | Create the launch configuration | Coder | `.vscode/launch.json` | **Parallel** with 2c |
| 3 | Integration review: run the app; the Designer reviews the rendered result against the design intent and accessibility | Orchestrator + Designer (read-only) | none | **Sequential**: needs all of Phase 2 |
| 4 | Apply fixes: markup fixes by the Coder, style fixes by the Designer | Coder / Designer | each agent's own files only | Parallel only if fixes stay within each agent's own files; otherwise the Coder goes first, then the Designer |
| 5 | Final validation (section 8) and report to the learner | Orchestrator | none | **Sequential** |

**Why Phase 2 can run in parallel:**

- The Designer's file (`styles.css`) and the Coder's files (`index.html`, `project-data.json`, `launch.json`) don't overlap.
- The only link between them, the class names and data fields, is fixed in advance by the contract.

**Why some work is sequential:**

- The contract must come first. Without it, CSS selectors and generated markup would drift apart.
- The integration review needs real rendered output from both agents.
- Any change to the contract during Phase 2 or 4 must pause both agents. The Orchestrator updates the contract, then reassigns the work.

Within the Coder's own tasks, 2a → 2b is the natural order, because the render script uses the data's field names. Both are fixed by the contract, so the order isn't strictly required.

## 7. Edge cases

| Case | Handling |
| --- | --- |
| JSON fails to load (404, network error, bad JSON) | Catch the error. Show `.dashboard-message.is-error` with plain-language text, for example "Couldn't load project data. Start the dashboard with **Run Project Pulse Dashboard**." Log details to the console. Never show a blank page. |
| Opened via `file://` | Browsers block `fetch` on `file://`, so this falls into the error state above, and the message points to the launch config. No inline fallback copy of the data (see open questions). |
| `projects` missing or not an array | Treat as a load error and show the "invalid data format" message. |
| Empty `projects` array | `.is-empty` message ("No projects to show yet."); summary counts show 0. |
| Project missing a required field | Render the card with a placeholder such as "Not set" or "No recent activity"; don't drop the card. |
| Unknown or mis-cased status or priority | Normalize the value; unknown values get the `-unknown` class and show the raw text, styled neutrally. |
| Long names, owners, or activity text | `overflow-wrap: anywhere`; the grid cards grow taller instead of overflowing. |
| Text that looks like HTML or script in the data | Set it with `textContent` only, so it displays as text and never runs. |
| Small screens (320px) | Single column, no horizontal scrolling, tap targets at least 44px wherever interactive. |
| Accessibility | Semantic headings (one `h1`, an `h2` per card), list semantics, `aria-live` message area, text labels on badges (not color alone), WCAG AA contrast, visible focus, reduced-motion support, `lang="en"`. |
| Port 5500 already in use (for example by the Live Server extension) | `http.server` exits with an error. Document it: stop the other server or change the port in both `command` and the expected URL. |
| `serverReadyAction` doesn't fire | Fallback: open `http://localhost:5500/index.html` manually, or from the Codespaces Ports tab. |
| Browser caching stale data | Optional: `fetch("project-data.json", { cache: "no-store" })`. |

## 8. Validation expectations

1. **JSON validity:**
   - `python3 -m json.tool app/project-data.json` succeeds.
   - `python3 -m json.tool .vscode/launch.json` succeeds (this also proves there are no comments or trailing commas).
   - `.vscode/tasks.json` is unchanged.
2. **Data schema:** a quick check (for example a one-line `python3`) confirms that `projects` is a non-empty list and that every item has `name`, `owner`, `status`, `recentActivity`, and `priority`.
3. **Grader keyphrases are present:**
   - `app/index.html`: `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, `priority`.
   - `app/styles.css`: `.dashboard`, `.project-card`, `border-radius`, `box-shadow`.
   - `.vscode/launch.json`: `Run Project Pulse Dashboard`, `index.html`, `${workspaceFolder}/app`, `python3 -m http.server 5500`, `http://localhost:%s/index.html`.
4. **The page renders cards from the data:**
   - From `app/`, start `python3 -m http.server 5500`.
   - `curl -sf http://localhost:5500/index.html` and `curl -sf http://localhost:5500/project-data.json` both succeed.
   - In a browser, the number of `.project-card` elements equals `projects.length`, and every field is visible.
   - Stop the server afterward.
5. **Launch configuration:** in Run and Debug, **Run Project Pulse Dashboard** opens the dashboard UI at `/index.html`, not a directory listing.
6. **Error and empty states:**
   - Temporarily point the fetch at a missing file, or test an empty array, and confirm the messages appear.
   - Restore the code afterward. Any such temporary edits are made only by the Coder.
7. **Responsive layout:** at 320px, 768px, and 1280px there's no horizontal scroll, and the grid goes from 1 column to multiple columns.
8. **Accessibility:**
   - Heading order is correct.
   - Badges have text labels.
   - Contrast passes AA (check with a contrast checker or the DevTools Lighthouse accessibility audit).
   - Keyboard focus is visible.
   - The `aria-live` region announces the states.
9. **Scope check:** `git status` shows changes only to the four assigned files, plus `docs/project-pulse-plan.md`. Nothing is staged, committed, or pushed by any agent.

Don't use `scripts/validate-exercise.sh` to validate the app. It checks the template itself and reports a failure once learner files are tracked.

## 9. Open questions

1. **Inline fallback data:** should `index.html` embed a fallback copy of the data so the page also works on `file://`? The recommendation is no, to keep one source of truth; the error message points to the launch config instead.
2. **Status and priority values:** are the proposed sets (`on-track`/`at-risk`/`blocked`/`paused`/`completed` and `high`/`medium`/`low`) acceptable, or does Mona's team use different terms, such as a separate "risk" field?
3. **Optional fields:** should `summary` (which the brief asks for) be required rather than optional? Should `recentActivity` stay a string, or become an object with a date?
4. **Interactivity:** are filtering or sorting controls wanted, such as by status? The current plan is a read-only view.
5. **Dark mode:** in scope (`prefers-color-scheme`) or deferred?
6. **Port 5500:** acceptable given possible conflicts with the Live Server extension? The step instructions require this exact command.

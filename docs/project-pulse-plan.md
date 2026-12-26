# Project Pulse dashboard implementation plan

## Summary

Build a lightweight static dashboard that lets Mona's contributors scan active projects, owners, status, recent activity, and priority or risk. Keep project records in JSON, render them in accessible responsive cards, and provide a VS Code launch configuration that serves the `app/` directory and opens the dashboard page.

## Ordered implementation steps

### 1. Agree on the integration contract

- **Owner:** Orchestrator, with Designer and Coder.
- Confirm shared filenames, the `projects` JSON shape (`name`, `owner`, `status`, `recentActivity`, `priority`), and markup/CSS hooks before parallel implementation.
- Use `.dashboard` for the main dashboard region and `.project-card` for each project card. Agree on any additional hooks needed for status and priority styling.
- **Dependency:** This contract must be settled before Designer and Coder work in parallel.

### 2. Design and implement the dashboard in parallel

- **Designer — `app/styles.css`:** Define the visual hierarchy, typography, spacing, responsive layout, status and priority treatments, and accessible contrast. Deliver polished project cards with rounded corners and shadows; keep styles aligned with the agreed class hooks.
- **Coder — `app/index.html`, `app/project-data.json`:** Create the semantic page titled “Project Pulse,” load and render multiple project records from the JSON, and display each required field in its card. Include clear loading and data-load error states.
- **Dependencies:** Both assignments depend on Step 1's shared contract. The file scopes do not overlap, so they can proceed concurrently.

### 3. Add the runnable VS Code configuration

- **Coder — `.vscode/launch.json`:** Add a strict-JSON launch configuration named `Run Project Pulse Dashboard`. Set its working directory to `${workspaceFolder}/app`, serve with `python3 -m http.server 5500`, and configure `serverReadyAction` to open `http://localhost:%s/index.html`.
- **Dependency:** Can proceed alongside Step 2 after the launch requirements are confirmed; final validation depends on all app files being present.

### 4. Integrate and verify

- **Orchestrator:** Review the HTML/CSS hooks and JSON fields together, check the launch configuration, run the focused validations below, and report any remaining issue.
- **Dependency:** Requires Steps 2 and 3 to be complete. Resolve any integration mismatch before handoff.

## Dependencies and parallel work

- The project brief and agreed HTML/CSS/data contract are prerequisites for all implementation.
- Designer's CSS and Coder's HTML/data can run in parallel after the contract is agreed because their file assignments are separate.
- Coder can create `.vscode/launch.json` during that implementation phase as a separate file assignment.
- Integration and validation are sequential and happen only after all implementation files are ready.

## Edge cases

- Ensure every project has all required fields and that status and priority remain understandable without color alone.
- Handle an empty project list and JSON loading/parsing failures with clear page-level messages.
- Fetching JSON requires serving the app over HTTP; the launch configuration must not open the page as a directory listing or rely on `file://`.
- Keep cards usable at narrow viewport widths and preserve readable contrast and semantic heading order.

## Validation expectations

- Confirm `app/index.html` has the exact title “Project Pulse,” references `styles.css` and `project-data.json`, and renders visible `.project-card` elements with status, recent activity, and priority.
- Confirm `app/styles.css` defines `.dashboard` and `.project-card`, includes responsive layout, and provides polished card styling with `border-radius` and `box-shadow`.
- Parse `app/project-data.json` as JSON; verify it has a top-level `projects` array and each record includes `name`, `owner`, `status`, `recentActivity`, and `priority`.
- Parse `.vscode/launch.json` as strict JSON; verify the launch name, `app/` working directory, `python3 -m http.server 5500` command, and browser URL ending in `/index.html`.
- Run **Run Project Pulse Dashboard** and verify the browser shows the dashboard UI rather than a directory listing. Check responsive layout and keyboard/accessibility basics, and stop the preview server after verification.

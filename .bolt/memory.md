# Project memory

## Product intent & audience

- Web app with a login/welcome flow; includes a streaming/video-watching feature.
- Free video stream page (`video-streamfree.html`) planned — not yet confirmed as existing in the project.

## Brand personality & voice

- Not yet established; UI copy is simple and direct (e.g., "Login Here", "Watch AAA 2026 Here").

## Visual design & UX direction

- Welcome page has a stacked vertical button layout; new CTAs are added below existing ones with matching styling.
- Multiple action buttons (Login, Watch stream) appear on the welcome screen; streaming is accessible without login.

## Decisions, constraints & rationale

- Added a "Watch AAA 2026 Here" button under the "Login Here" button, linking to `video-streamfree.html` (user-specified filename and text, kept verbatim).
- Streaming is intentionally available without authentication.
- Deployment: project pushes to GitHub repo **twswithcrew009-lgtm/trri** (main branch) via a `push-github.js` script; a GitHub Pages deployment is already configured in the repo and publishes automatically.
- Push requires a `GITHUB_TOKEN` secret that lives in Replit secrets (not available in the Bolt workspace); `video-streamfree.html` was added to the script's file list.

## Open questions & assumptions

- `video-streamfree.html` may not exist yet; button could 404 until created. Await user confirmation or request to build the page.
- "AAA 2026" appears to be an event name (possibly sports/entertainment); exact meaning unconfirmed.
- Actual push to GitHub must be run by the user (via Replit shell: `node push-github.js`) or done by manual upload; unconfirmed whether the user has completed this.
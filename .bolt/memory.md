# Project memory

## Product intent & audience

- Web app with a login/welcome flow; includes a streaming/video-watching feature.
- Free video stream page (`video-streamfree.html`) hosts an embedded live stream — no login required to watch.
- "AAA 2026" appears to be an event name (possibly sports/entertainment); exact meaning unconfirmed.
- User now wants visitor/click analytics for the site.

## Brand personality & voice

- Not yet established; UI copy is simple and direct (e.g., "Login Here", "Watch AAA 2026 Here").

## Visual design & UX direction

- Welcome page has a stacked vertical button layout; new CTAs are added below existing ones with matching styling.
- Multiple action buttons (Login, Watch stream) appear on the welcome screen; streaming is accessible without login.
- Stream page uses a full-size (100% width/height) iframe embed with fullscreen allowed.
- Site has a "Live Viewers" indicator, but it currently displays a random (fake) number, not real data.

## Decisions, constraints & rationale

- "Watch AAA 2026 Here" button sits under "Login Here", linking to `video-streamfree.html` (user-specified filename and text, kept verbatim).
- Streaming is intentionally available without authentication.
- Stream source: Nimo TV embed (channel 91092672), replacing a previous OK.ru video. User-provided snippets may contain malformed HTML — fix syntax while preserving intent.
- Deployment: GitHub repo **twswithcrew009-lgtm/trri** (main branch) via `push-github.js`; GitHub Pages publishes automatically. `video-streamfree.html` is in the script's file list.
- Push requires a `GITHUB_TOKEN` secret in Replit secrets (not available in the Bolt workspace).
- Analytics: GitHub Insights → Traffic only shows repo traffic, not site visits; told user real tracking requires adding analytics/visitor counter (pending user's choice between a private admin-dashboard counter vs. full analytics).

## Open questions & assumptions

- Whether the user has pushed latest changes to GitHub (via Replit shell: `node push-github.js`) is unconfirmed; user must run the push themselves.
- Exact meaning/branding of "AAA 2026" still unconfirmed.
- Awaiting user's decision: private visitor counter on admin dashboard vs. full analytics (pages/visits/referrals).
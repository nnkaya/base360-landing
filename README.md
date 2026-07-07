# Base360 — Landing Page Design Case

A world-class landing page concept for **Base360**, one system that unifies every
B2C conversation (social comments, DMs, WhatsApp, SMS, calls, email), automates
the work with AI agents, and turns each conversation into a tracked, closed lead.

Built as a single self-contained `index.html` (HTML/CSS/JS, no build step).

## What's inside
- **Hero** — headline plus a live flow visual: channel comments fan into an AI
  agent and out to a revenue dashboard, with animated connector lines.
- **The one-comment journey** — a sticky scrollytelling deck. One pinned mockup
  cross-fades through the whole story as you scroll:
  1. a realistic TikTok post + a customer comment
  2. the AI reply appears in the comment sheet
  3. Instagram DM conversation
  4. an auto-created, scored CRM lead
  5. an AI voice call
  6. lifecycle emails ending in a paid order

Responsive: a sticky cross-fade deck on desktop, a natural text-then-card flow on
mobile, from the same markup.

## Preview locally
```powershell
powershell -ExecutionPolicy Bypass -File serve.ps1 -Port 4360
# then open http://localhost:4360/
```
`preview.html` wraps the page in an iframe with a Desktop / Mobile view switch.

## Files
- `index.html` — the landing page
- `preview.html` — desktop/mobile preview switch
- `serve.ps1` — tiny static file server for local preview
- `PRODUCT.md` / `DESIGN.md` — product brief and design system notes

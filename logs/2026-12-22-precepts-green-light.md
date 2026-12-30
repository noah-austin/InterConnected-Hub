# 2026-12-22 · home base · Precepts green light

**Told (Noah):** "I met with Bryan and got the green light."

**Done:** `company/direction.md` item 4d marked GREEN LIGHT and made the top priority, with next steps (pilot terms, then the build decision). `company/decisions.md`: pilot approved (Noah). Asked Noah for the meeting details and how he wants the real app built.

**Later (same day):** Noah decided to run Men's Precepts as a standalone project (own repo, sessions, hosting). Recorded in direction 4d and decisions. Advised on setup: private GitHub repo, Claude Code cloud sessions on that repo (no self-managed server), app on Railway with staging and production plus Postgres, and an email provider for sign-in links.
- Scope note (Dec 22): it may go to all 22 Men's Precepts groups, 15–30 men each (about 400–600 men). Added to direction 4d.
- Hosting decided (Dec 22): one rented server with Claude Code installed; nightly and pre-change encrypted backups to the Interconnected Google Drive. Recorded in decisions and direction 4d, with the safeguards that go with it.
- No repo (Dec 22): Noah chose server plus backups only. Gave Noah a plain-language draft of the setup instructions to refine before writing the server version.
- Dec 30: sent Noah the demo file (index.html) to hand to the new server, and walked him through creating the DigitalOcean droplet and installing Claude Code (steps checked against the current Claude Code docs: native installer, headless login, tmux, Remote Control).
- Dec 30: wrote the handover doc for the server's Claude: work/product/precepts-handover.md (current decisions only, server rules, build order, open questions). The server downloads it from the public repo.
- Dec 30: the server is running; Claude Code is installed as noah in ~/bible-study-web-app and connected to Noah's Claude app via Remote Control. Direction 4d updated: development moves to that session.
- Dec 30: handover doc edited per Noah: removed the product-rules section; sign-in method and email sending marked NOT DECIDED (decision logged).

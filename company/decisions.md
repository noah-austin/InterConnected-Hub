# Decisions

> The consolidated decision log, for product and company. One line per decision, with its owner. Don't relitigate without new information. New decisions get appended to the right section with a date.
> Sources: Dex Sep 24 handoff §4 · Sonny Sep 24 handoff §3–4 · June Sep 24 handoff §1 · Mack Sep 24 handoff §7 · the build instructions' decision record and addendum.

## Company and governance
| Date | Decision | Owner |
|---|---|---|
| 2026-08-24 | Name is **Interconnected**. Never "Believers In Business," never "Interconnect." The rename was considered and closed; it reopens only from Noah. | Noah |
| 2026-08-24 | The Aug 24 domain scout found joininterconnect.com taken by a live product and interconnect.com unbuyable. The keep decision is vindicated, not just preferred. The trademark knockout on "Interconnected" stays parked backlog (Ada). | Noah / Mack |
| 2026-09-24 | The company runs from one public repo with ALL company information included, pipeline and contact data too. Buford recommended private; Noah overrode with full knowledge of the tradeoff. Settled. | Noah |
| 2026-09-24 | Growth rules: two active roles (Sonny, Dex). Add a role only after ~2 weeks of clean runs. No inter-agent messaging, orchestration dashboards, manager agents, databases, send-automation, or cron until a routine has run manually for two weeks. *(The cron clause was overridden by Noah on Oct 3 for Sonny's daily run, see the BD section.)* | Noah |
| 2026-09-24 | Least-privilege connectors: BD sessions get Gmail read/draft, never send. Product and IT sessions get no inbox access. No session that reads inbound email may send anything externally. | Noah / Buford |
| 2026-10-02 | Phase -1 resolved: the brain and the site's future home live in a new repo on the Claude-connected account (`noah-austin/InterConnected-Hub`, public, used as-is rather than renamed). The old repo `noahaustin15/interconnected-demo` keeps serving the live site until a separate domain-cutover day. No GitHub ownership transfer. Mack's Org recommendation stays on file as a future option. | Noah |
| 2026-10-02 | Interim deploy rule: live deploys go to the old repo, done manually by Noah. `/docs/` here is the forward copy. CNAME held out of the repo until cutover. | Noah |
| 2026-10-02 | ~~BD drafts are staged in the repo, not in Gmail drafts.~~ Superseded Oct 3: drafts go to Gmail Drafts with a repo copy (BD section). | Noah |
| 2026-10-02 | Noah steers by telling any session in plain words; the session updates `direction.md` (plus `decisions.md` and role files as needed), commits, and logs. Noah never edits files by hand. | Noah |
| 2026-10-02 | **Positioning: the whole-app solution.** Interconnected is the one app for a member's whole church life, covering both member↔member (needs and help, people, groups, messages) and member↔church (a home for official and unofficial groups, schedule, announcements, reaching staff, church resources). Needs-and-help is one part, not the headline. The staff back office stays out (member-complete, not staff-complete). | Noah |
| 2026-10-05 | **Company dashboard ("Interconnected HQ").** Noah chose a full dashboard over a plain TODAY.md, overriding the build instructions' "no web dashboard" rule. It's generated from the repo by `tools/dashboard.py` (no hand-kept data), published as a private page, and refreshed weekdays 7:27am, 12:27pm and 5:27pm Central plus at the end of sessions. See `skills/dashboard-refresh.md`. | Noah |
| 2026-10-06 | Dashboard moved from claude.ai to Railway (`interconnected-hq.up.railway.app`, no login), built from the repo on every push to `main`. The three-times-a-day refresh routine is retired. The brain stays in GitHub; Railway only displays it. The website stays on GitHub Pages until it needs a backend (pilot-form capture or the product). | Noah |
| 2026-10-24 | **Men's Precepts at Austin Ridge is the first test platform.** Noah offered its leader, Bryan Bailey, a demo of a ministry-sized version (announcements, group feed, prayer chain). Demo first; a real build only after Bryan says yes. Noah handles all Austin Ridge contact personally; it stays his lane. | Noah |
| 2026-10-24 | **One working session.** Noah: "Forget the other agents. We'll just do everything from here." Role files stay as reference (how to do BD, product and IT work well), but Noah works from a single session rather than separate role sessions. Sonny's scheduled 6:47am run is still on pending Noah's call. | Noah |
| 2026-11-14 | **Precepts app: one app for everyone.** Leaders see the same screens as members plus a few in-place buttons (Post an update, Add files, Make new pairs / Text partners, Manage group). No separate leader view. Two leader levels: group leader (his groups) and ministry coordinator (can post to all groups). Men in more than one group switch groups from the header; everyone else never sees a switch. Simplicity is the test for every addition. | Noah |
| 2026-11-14 | **Precepts app: no texting system.** Partner reminders go out as push notifications, not SMS. Leaders are in the prayer chain too. | Noah |
| 2026-11-14 | **Precepts app: the prayer chain is opt-in, default No.** Men choose at sign-up and can change anytime in their profile; leaders can also add or remove a man. Every member has a simple profile (photo, name, cell, email, prayer chain); groups are changed only by leaders. | Noah |
| 2026-11-14 | **Precepts prayer chain is a calling chain, not pairs.** Each week the order is set; each man calls the next man; the last calls the first (working assumption). Corrects the Oct 25 "one to one" pairs build. | Noah |
| 2026-11-14 | **Precepts prayer chain runs itself.** The chain moves automatically every Saturday morning and every man is notified who he calls; leaders get no "new order" or "notify" button. Joins and leaves wait for that Saturday move. | Noah |
| 2026-11-15 | **Precepts lesson schedule.** One schedule for the ministry, owned by the coordinator, under Files. This Week follows it and switches every Saturday morning; a skipped week is handled by moving that lesson's date. We enter it for them at launch. | Noah |
| 2026-11-15 | **Precepts moderation.** Leaders can delete any post or reply in their group's Feed and remove a man from the group; every man can delete his own. Leaders can't see private messages. A removal is immediate; the prayer-chain gap closes (his caller calls his callee) until Saturday, so every man is always accounted for. | Noah |
| 2026-11-15 | **Precepts week runs Sunday to Saturday; the switch-over is Sunday morning.** The Thursday group does each lesson before the Saturday group, so This Week and the prayer chain both move Sunday morning (replaces "every Saturday morning"). | Noah |
| 2026-11-15 | **Precepts notifications fall back to email.** Every man gets his weekly name by push notification, or by email if he hasn't turned notifications on. | Noah |
| 2026-11-15 | **Precepts leaders can delete** announcements, files and lessons (with a confirm). One pinned announcement per group. A man's number is shown only to the man who calls him that week, and to his leaders. | Noah |
| 2026-11-15 | **Precepts design stays Navy classic** (navy header and lesson card, white cards on grey). Four alternatives were reviewed (Clean white, Bold blue, Warm paper, Compact); sheets kept in `work/product/precepts-demo/design-options/`. | Noah |
| 2026-11-16 | **Precepts Feed is a group chat with threads** (Option 5 of five reviewed). One chat per group for banter; any message can grow a thread so a request's replies stay together; "also send to the group chat" for replies everyone should see. Replaces the posts-with-replies Feed. | Noah |
| 2026-12-22 | **Men's Precepts pilot approved.** Bryan Bailey gave Noah the green light after their meeting. Austin Ridge Men's Precepts becomes Interconnected's first pilot. Austin Ridge stays Noah's personal lane. | Noah |
| 2026-12-22 | **Men's Precepts is a standalone project.** Its own private repo, Claude Code sessions and hosting, focused on Noah's group and church for now. Real member data never goes in this public brain repo. | Noah |
| 2026-12-22 | **Men's Precepts hosting: one rented server with Claude Code on it** (Noah's choice over a managed host, after hearing the tradeoffs). Nightly backups, plus one before any major change, go encrypted to a folder in the Interconnected Google Drive. Code lives in a private GitHub repo. Safeguards to set up: staging and production kept apart on the box, production changes only on Noah's OK, backup runs before every deploy, Claude runs as a limited user. | Noah |
| 2026-12-22 | **Men's Precepts: no GitHub repo.** The code lives on the server only, kept with local version history there, and is included in the encrypted Google Drive backups. (Noah, after hearing the case for a repo.) | Noah |
| 2026-12-30 | **Precepts sign-in method and email reopened.** Noah isn't sure yet how men sign in or whether the app sends email (sign-in links, announcement emails, notification fallback). Both are now open; this replaces the emailed-link sign-in and the Nov 15 email-fallback decision until he decides. | Noah |
| standing | Feedback governance: collect for a week, act on patterns of 3+, treat single opinions as taste unless strategically compelling. Noah's wife is the visual taste check ("premium, not busy"). | Noah |
| standing | Detailed financial projections are deferred until field pricing and dev quotes exist. Nothing produced is legal or investment advice. | Noah |

## Product — founding (pre-Aug 24)
| Decision | Owner |
|---|---|
| **Member-complete, not staff-complete.** This is the vision test for every feature. | Noah |
| No reputation scores / gamification. Trust is pre-established; rankings poison it. | Noah |
| No algorithmic feed. Members choose toggles. | Noah |
| Mentorship matching removed. It emerges through posts and groups. | Noah |
| **Member-led groups, admin oversight only.** Admins badge "Official" or remove, never approve. | Noah |
| **No pressure mechanics.** The "3 needs match your skills" banner was built and removed. | Noah |
| **Aggregate-only insights**, with one scoped exception (care signals, below). | Noah |
| Emoji-free, icon-based UI. | Noah |
| Mobile app first, web for admins. | Noah |
| AI moderation rejected. Community reporting plus human judgment. | Noah |
| Honest FAQ about prototype stage. | Noah |
| **Groups as headquarters.** Files and resources make groups a home; ministry-level switching costs are the moat. | Noah |

## Product — Aug 24–26 (Noah, Dex recommendations accepted)
| Decision | Owner |
|---|---|
| Calendar scope = church-wide + groups you've joined, anchored to fixed `DEMO_TODAY` (2026-04-15), never the real clock. | Noah / Dex |
| Confidential circles are listed in Ministries (existence visible; membership, posts, files, events never). | Noah / Dex |
| Confidential enforcement is one flag + one gate function (`canSee`/`adminCanSee`) on every render path, with planted test cases. No second code path. | Dex |
| Any member can add group resources; leaders pin/remove. | Noah |
| **Storage quotas are per church, never per member.** | Noah (flagged to Gus) |
| Splash button is "Take the tour" (tour-first). | Noah |
| Per-group line icons replace letter monograms (brand-system change). | Noah |
| Landing page leads with concrete product: plain-language lede, real screen crops, roofer story. | Noah / Dex |
| Every landing crop is a door into the one live demo (`demoJump`), not a mini-app. | Dex |
| "Why churches subscribe" shows real Insights panels, not text cards. | Dex |
| Admin frame is fixed-height with internal scroll. | Dex |
| Pilot CTA is an in-page form → prefilled email + copy fallback. | Dex |
| Volunteer sign-up module refused (staff workflow). | Noah |
| Give button is a deep-link placeholder only. We never handle payments. | Noah |
| Sample-data honesty fixes: care-signal line implies no attendance tracking; Year in Review says 8 groups. | Dex |
| **Traffic analytics paused** by Noah. The recommendation stays on file (Dex handoff §6.5). | Noah |
| Tour is 9 steps (group-HQ step added). | Dex |
| Care signals stay individual-level but metadata-only, and we say so precisely: "Every insight is aggregate except one, quiet-member care signals, and that one uses activity dates only, never content." Never claim 100% aggregate. | Noah / Dex |

## Brand (June, Noah-approved Aug 24) — full canon in `brand-guidelines.md`
| Decision | Owner |
|---|---|
| Canonical URL is the www host; bare domain redirects. | June |
| Logo: gathered dot-cross. Full 47-dot mark ≥48 px; 13-dot variant <48 px only. No redesign proposals unprompted. | Noah |
| og:title name-first; og:description two-sided; card = mark/wordmark/tagline on solid #2563EB. theme-color #F7FAFF. | June / Noah |
| Competitors unnamed in writing ("a group text and a shared drive"); Planning Center always named, as a complement. The confidential business plan's competition table is an allowed exception. | June / Buford |
| Light mode only. No emoji anywhere, ever. Site stays dependency-free (Google Fonts only). | Noah |

## BD (Sonny, ratified by Buford Aug 24; Noah additions Aug 26)
| Decision | Owner |
|---|---|
| **Re-approach, not "bump."** At five weeks of silence, rewrite as one honest re-approach with real news. | Sonny / Buford |
| Church-side value belongs in cold email as one clause only ("There's a part built for pastors too"). | Sonny / Buford |
| **One thread per church at a time.** | Sonny / Buford |
| Subject line stays "Could I get your wisdom on something?" Revisit at 20 sends. | Sonny / Buford |
| **Template v3.1** (Aug 26) is in force. Construction rules in `skills/cold-email-template.md`. | Noah / Buford |
| Every ask is a meeting with that person, never access to a group, event or newsletter. | Noah |
| Never send the demo link in cold outreach. | Noah |
| Austin Ridge is Noah's personal lane. No lane contacts anyone there without his explicit instruction. | Noah |
| The LOI is introduced only after a meeting goes well. Ada's lawyer review is not a gate on conversations. | Noah |
| BD captures pricing reactions; it never changes prices (Gus owns pricing). | Noah |
| Kill rule: a channel with near-zero replies over 20 touches gets replaced, not repeated. | Sonny |
| **Oct 3, 2026:** the 21 silent cold threads get one honest re-approach each, closing with a referral ask, sent about 7 a day after DMARC. No reply in 7 days means Dormant. Walt Lengel (Austin Stone Downtown) goes Dormant so Austin Stone keeps one thread (Ryan Perenchio). | Noah / Sonny |
| **Oct 3, 2026:** BD drafts go into Gmail Drafts (in-thread where possible), with a copy in `work/bd/outbox/`. Replaces "drafts in the repo, not Gmail." Still never send. | Noah |
| **Oct 3, 2026:** Sonny runs daily on a schedule (weekdays 6:47am Central, read-and-draft only). Overrides the two-weeks-manual growth rule. *(Oct 5: moved from a fresh session each run to firing into the original Sonny session, which has Gmail and push; see direction.md.)* | Noah |
| **Oct 3, 2026:** BD mandate from Noah: "Be creative. Your job is to get me in front of people." Sonny proposes new room-getting plays every day, inside the guardrails. | Noah |

## IT (Mack, on record Sep 24)
| Decision | Owner |
|---|---|
| GitHub Pages stays for the marketing site. Revisit only on a concrete trigger. | Noah / Mack |
| joininterconnected.com never lapses, rename or not. | Noah |
| Never-touch DNS: MX (`1 smtp.google.com`), SPF TXT, DKIM (`google._domainkey`). DMARC joins the change-controlled set once created. | Mack |
| Never toggle the Pages custom domain / Enforce HTTPS while a cert is provisioning. | Mack |
| Deploy filename is `index.html` exactly (the `.html.html` trap). Contents are Dex's; deployment is mechanical. | Mack / Dex |
| The future product stack belongs to the eventual technical co-founder. | Noah |

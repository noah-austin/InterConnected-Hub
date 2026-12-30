# Men's Precepts App: Handover

**For:** the Claude Code session on Noah's server (`~/bible-study-web-app`).
**From:** the Interconnected home-base session, Dec 30, 2026.
**Read this first, then study the demo.** Everything below is decided unless marked open. If something here seems wrong, ask Noah; don't quietly change it.

---

## 1. What this is

A real app for **Men's Precepts at Austin Ridge Bible Church** (Austin, TX): an inductive Bible study ministry for men.

- **Owner:** Noah Austin. He's a member of the Saturday group, not technical, and works mostly from an iPad.
- **Leader who approved it:** Bryan Bailey, who leads a Saturday group (in person) and a Thursday group (on Zoom). He gave the green light in December 2026.
- **Today** the ministry runs everything by email. This app replaces that.
- **Scale:**
  - **Pilot:** Bryan's group or groups, about 25–50 men, for about a month.
  - **Then:** possibly the whole ministry, **22 groups of 15–30 men (about 400–600 men)**.
  - Build it as one ministry with many groups from the start, so adding groups never needs a rebuild.
- **The study rhythm:** each week the men do homework on their own (currently the Gospel of Matthew). Then their group meets for discussion and a lecture. The Thursday group does each lesson **before** the Saturday group in the same week.
- This is a standalone project. It's related to Noah's company, Interconnected, but for now it exists to serve his group and church. A small "Powered by Interconnected" on the sign-in screen is fine.

## 2. The demo (the spec for how it should look and behave)

- **Live:** https://mens-precepts.up.railway.app
- **Source:** https://raw.githubusercontent.com/noah-austin/InterConnected-Hub/main/work/product/precepts-demo/index.html. It's one HTML file with inline CSS and JS, sample data, and nothing saved.
- **Demo-only, don't carry over:**
  - the "Demo: you're Noah, a member · Switch to Bryan" bar
  - the "Demo only: skip ahead to next Sunday morning" button
  - the fake sign-in email
  - every name except Bryan's, all sample phone numbers (555-01xx), and all sample content
- **Keep the look:** "Navy classic" (navy header and lesson card, white cards on light grey), font Inter, brand blue `#2563EB`, navy `#0F1B33`. Light mode only, **no emoji anywhere**, icons instead. Noah reviewed four other looks and chose to keep this one.

## 3. How the app works (current decisions)

**One app for everyone.** Leaders see the same screens as members, plus a few extra buttons in place. There's no separate admin app.
- **Roles:**
  - **member**
  - **group leader**: manages his own group or groups
  - **ministry coordinator**: Bryan in the demo. He can post to all groups and owns the lesson schedule.
- A man in more than one group switches groups from the header. Everyone else never sees a group switcher.
- With 22 groups, the coordinator's switcher becomes a searchable list.

**Sign-in: NOT DECIDED YET.** Noah hasn't chosen how men sign in (the demo shows an emailed link, but that's only a mock-up). Don't build sign-in until he picks; lay out the options for him in plain words when you get there.
- Decided: the first time, a welcome step confirms name and cell. The group is shown read-only, since only leaders change groups. It also asks "Join the weekly prayer chain?" with **No** preselected. After the first time, it's skipped.
- Decided: men get added by their leader (for example from a roster spreadsheet). How the invite reaches them depends on the sign-in choice.

**Tabs:** This Week · Announcements · Feed · Prayer Chain · Files. Private messages live behind the chat icon in the header, and the profile behind the avatar.

**This Week:**
- The lesson for the current week (number, title, passage) and the group's own class date and time, for example "Sat, Nov 21 · 8:00 AM" or "Thu, Nov 19 · 7:00 PM". Zoom groups get a "Join on Zoom" button; in-person groups get Directions.
- The pinned announcement, or the newest one if nothing is pinned.
- "You call [name]" with a Call button, if he's in the prayer chain.
- This week's files.
- A week with no lesson shows "No class this week · Next class: Sat, Dec 5 · Lesson 8…" and no meeting row.

**Announcements:**
- Leaders post to their group or to all groups. (Whether announcements are also emailed is not decided; see Email in section 4.)
- **One pinned announcement per group.** Pinning one unpins the previous one for that group only.
- Leaders can unpin, and can delete with a confirm step.
- Members see no buttons.

**Feed = a group chat with threads.** Noah chose this out of five options.
- One running chat per group, with bubbles, newest at the bottom, a message box pinned above the tabs, and day separators.
- **Tap any message → "Reply in thread"**, plus "Delete" if it's his own message (leaders can delete any).
- A message with replies shows "3 replies · last 9:40 AM" with the repliers' faces, and tapping it opens the thread.
- In a thread, "Also send to the group chat" posts the reply to the main chat too, with a small quote of the original.
- Deleting a message deletes its thread, with a confirm step. A half-typed message survives taps.
- A leader's "Manage" button sits in the chat's top strip.

**Prayer Chain (a calling chain, not pairs):**
- Opt-in, default No. Each week every man in the chain calls one man and is called by one man: "This week, you call Mark" (with number, Call and Text) and "Steve will call you." The full list reads "A calls B / B calls C / …".
- **Rotation:**
  - The left column stays in a fixed order. Each week the right column shifts up one, skipping any shift where a man would call himself.
  - Over a full cycle every man calls every other man once.
  - Proven: sizes 1–40, odd and even, with 0 self-calls. The demo's `tests/rotation-test.js` covers it.
- **It runs itself every Sunday morning.** There's no leader button.
- **Joins and leaves wait for Sunday.** A joining man sees "You're in, starting Sunday, [date]." A leaving man keeps this week's call.
- **Remove from group** (leader, in Manage) takes effect immediately and **closes the gap**: the man who was calling him calls the man he would have called, until Sunday, and only those two get notified. If closing the gap would leave a man calling himself (tiny chains only), rebuild the chain instead.
- **Every man is always accounted for:** each man calls exactly one other man and is called by exactly one.
- **Notifications:** push notification. Whether email is the fallback for men who haven't turned notifications on is not decided (see Email in section 4). There's no texting system. The Call and Text buttons just open his own phone apps.
- **Privacy:** a man's number goes only to the man who calls him each week, and to his leaders.

**Lesson schedule** (the coordinator's "Lessons" button on the Files tab):
- One schedule for the whole ministry. Each lesson is stored by its **Saturday** class date; the Thursday group meets two days earlier.
- **A lesson week runs Sunday to Saturday**, and This Week switches every Sunday morning, at the same moment as the prayer chain.
- Any date picked snaps to that week's Saturday. Two lessons can't share a week, and a lesson can't be moved before the previous one.
- Moving a date shifts the later lessons by the same number of whole days, which is how a skipped week is handled. It must be daylight-saving safe.
- Gaps show as "No class · Nov 26 & 28". "Add a lesson" is available.
- A lesson can be deleted, but not while it still has files.
- Noah enters the real lesson list at launch.

**Files:** grouped by lesson, newest lesson first. Leaders add files (choosing the lesson and the audience: this group or all groups) and can delete a file with a confirm step.

**Manage group** (leaders; from the Feed strip, or "Manage prayer chain" on the Prayer Chain tab):
- Add a man (how the invite reaches him depends on the sign-in choice).
- Every man listed with his number and a prayer chain chip (In prayer chain / Joins Sunday / Leaves Sunday / Not in chain).
- "Remove" with a confirm step.
- The leader is listed with a Leader tag.

**Profile:** photo, name, cell, email, group(s) read-only, and prayer chain I'm in / Not now (applies on Save). Sign out.

**Private messages:** one-to-one. **Leaders can't read them.**

## 4. How the server is run (Noah's decisions)

- **Everything runs on this one DigitalOcean server** (Ubuntu 24.04, 2 CPU / 4 GB). Claude Code runs here as the user `noah`, never as root.
- **There's no GitHub or any other remote repo.** Keep change history locally (for example git on the server) so any change can be undone, and include the code and its history in the backups.
- **Two copies of the app:** **staging**, where you build and test, and **production**, the real one. Production changes only when Noah says **"ship it."**
- **Backups:**
  - **nightly**, and **automatically before every production change**
  - **encrypted**, uploaded to a **"Precepts Backups" folder in Noah's Interconnected Google Drive** (for example with rclone and crypt), with access scoped to that folder only
  - the encryption key lives in **Noah's password manager**, never on the server in plain text and never in code
  - keep 30 nightly backups plus 1 a month for a year
  - **practice a restore before launch, and monthly after that**
  - DigitalOcean's own weekly droplet backups are a second safety net (Noah may still need to turn them on)
- **Ask Noah before you:** touch production, delete data, send email or notifications to real people, or install anything new.
- **Secrets** (Google Drive access, any service keys, and so on) go in environment or config files outside the code, never in code or anywhere public.
- **Real members' data is private.** Names, phone numbers, emails and messages never go in code, logs Noah might share, or anything public.
- **A weekly scheduled job** runs the Sunday-morning switch-over: the new lesson, the prayer chain rotation (applying pending joins and leaves), and notifying every man.
- **Email: NOT DECIDED YET.** Noah hasn't decided whether the app sends email at all (sign-in links, announcement emails, a fallback for notifications) or which service. Don't set up an email service until he decides. If he chooses email, it needs a sending service he creates the account for, and a full all-groups announcement at scale is about 500 emails, past most free tiers.
- **Phone notifications:** web push from an installable web app (added to the home screen). No app store. Fallback for men without notifications: not decided.
- **Web address:** to be decided. Likely something like `precepts.joininterconnected.com`. Noah adds the DNS record in Squarespace and must touch nothing else there (the email records must not change).
- **Hardening still to do** (Noah set up the basics by hand): switch login to SSH keys and turn off password login, automatic security updates, keep the firewall to SSH plus web, HTTPS. The server currently has password login; fix that early.

## 5. Suggested build order (Noah can change it)

1. Server setup: hardening, web server with HTTPS, database, staging and production, backups to Drive and a tested restore.
2. Sign-in (method to be decided with Noah first), profiles.
3. Ministry, groups and leaders, roster import from a spreadsheet.
4. Group chat with threads.
5. Announcements, with one pin per group.
6. Prayer chain with the Sunday job.
7. Lesson schedule and files.
8. Notifications (fallback to be decided).
9. Pilot with Bryan's group(s) for about a month, then open to all 22 groups.

## 6. Still open (ask Noah)

- Keep or cut private messages?
- Who coordinates all the groups? Can group leaders post to "All groups," or only the coordinator?
- Real meeting times and places for each group, and the real lesson list.
- Should leaders be able to post an announcement by sending an email?
- Pilot start date, and which group(s).
- **How men sign in** (emailed link, text code, password, or something else).
- **Whether the app sends email at all**, and if so which service.
- Web address.
- Do they record lectures (audio files can be large; plan storage)?

## 7. How to work with Noah

- Plain words, short. He's not technical, and he's usually on an iPad or phone.
- Propose before building, and show him what changed in plain language.
- He steers by conversation. When he decides something, write it down in a decisions file in the project so the next session knows.
- Never send anything to real people without his OK.

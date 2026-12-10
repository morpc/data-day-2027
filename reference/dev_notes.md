# Dev Notes

## 2026-12-10 11:37 — Dev notes timestamp fix
- Two Dec 9 entries had estimated times (15:20, 15:35) that postdated the newer 13:16 entry; set them to their commit times (13:03, 13:05) so the newest-first order reads correctly.

## 2026-12-09 13:16 — Ignore agenda draft PDF
- Local agenda PDF lists presenter names; kept out of the public repo like its Markdown source.

## 2026-12-09 13:05 — README timeline through Dec 9
- Noted the draft schedule and agenda, per-session folders, JR's proposal received, Reece's details pending, folder READMEs, and the 2028 plan refresh. No items checked off.

## 2026-12-09 13:03 — 2028 project plan refresh
- Reviewed PROJECT_PLAN.md against the 2027 cycle so far and applied all suggested changes: 16 breakouts and Room 420 as 45-min interactive sessions; paid registration and speaker comp; corrected CFP timing lesson (open ~5 weeks, Oct 26–Nov 30); new lessons (two-wave speaker notices, invited-session fields, description quality, public-repo privacy, registration timing, morning keynote).
- Data handling and handoff now list every local-only file; folder table mentions READMEs and dev notes.
- Assets not built yet (Champion tracker, registration promo kit, run-of-show, cheat sheet) marked "build in 2027"; Appendix C gained 22 assets.
- Agenda prompts now describe the 2027 tag-spreading method and agenda format.

## 2026-12-09 14:40 — Morning keynote research kept local
- Candidate research and the scoring tracker (researched Oct 16, 2026) live in a git-ignored `Keynotes/Morning/` folder; the Keynotes README points to it.
- Kept off the public repo because it scores named people as possible speakers.

## 2026-12-09 14:10 — Per-session folders
- One local folder per accepted session in `Breakouts/Sessions/` (`<Speaker>_<Short-Title>`), each with `proposal.pdf`. Headshots and slides will be added as they arrive.
- Proposal PDFs are single pages split from `Data Day 2027 Proposals.pdf`; JR's is his separate submission PDF. `Reece_TBD/` is empty until he sends a proposal.
- Folder names avoid times and rooms so they survive schedule changes.
- All of `Breakouts/Sessions/` except its README is git-ignored (contact details, unconfirmed speakers).

## 2026-12-09 13:40 — Draft agenda
- Added `Logistics-Venue/agenda-draft.md`, following the 2026 agenda draft's layout (time block, then room, then title / description / speakers / facilitator) in Markdown.
- Opens with an at-a-glance breakout grid: speaker last names, short title, topic tags, and skill level per cell. Built from the draft schedule in the local `sessions.csv`.
- Each session lists its short description (proposal "Session description"; lunch panel from its session summary draft).
- Facilitators, morning keynote, and Reece's session are TBD.
- Git-ignored: the repo is public and the lineup is unconfirmed; declined applicants have not been notified yet.

## 2026-12-09 13:05 — Draft breakout schedule
- Assigned timeslots and rooms in the local `sessions.csv` for all 16 sessions.
- Grid: Room 420 runs four 45-min sessions instead of two 90-min workshops (the draft schedule's uniform fallback), since 16 sessions are locked and none was proposed as a workshop.
- Goal: spread topic tags so every block offers a different mix. GIS and Data Management appear once per block; only one repeat (Data Visualization in Block 3), the minimum with 5 Viz sessions.
- Room 420 gets the small-group / interactive formats; the Ballroom gets broad draws. Reece kept out of Block 3 (right after his lunch panel); a presenter traveling from outside Central Ohio kept out of Block 1.

## 2026-12-09 12:10 — Accepted sessions list
- Added `Breakouts/Sessions/sessions.csv` with the 16 locked sessions, including topic tags (14 CFP + 2 invited: JR Diaz-Hernandez in full, Jason Reece as a placeholder). Timeslot, room, and notes left blank for scheduling.
- JR's invited proposal added to the local `proposals.md` (page 27) and the selection sheet, so the build picks it up like the CFP rows.
- Git-ignored because it holds submitter emails and the repo is public. Built from the selection sheet and `proposals.md` in `Breakouts/Proposals/`.

## 2026-12-09 11:53 — Folder READMEs for navigation
- Added a short README with a file table to every top-level folder and their subfolders, so non-technical staff can find materials on GitHub.
- Existing READMEs kept as-is; a file table was added under their intro.
- Root README "Folder structure" is now a linked folder table.
- Skipped Archive/ and Breakouts/Proposals/ (git-ignored), Breakouts/Sessions/ (empty), and .claude/ (tooling).

## 2026-12-07 11:43 — Decline email drafted
- New `Breakouts/decline-email.md` template; 7 individual emails (rows 5, 7, 10, 12, 17, 18, 22) in the git-ignored Proposals folder. Held until alternates are settled.
- Declined applicants are invited to attend at regular price and to submit for 2028.

## 2026-12-07 11:40 — Acceptance emails sent
- 14 CFP acceptance emails sent Dec 7 (replies and headshots due Dec 18). Template status and README timeline updated.
- morpc.org/dataday in the template is now a link; pasted into Outlook as plain text otherwise.

## 2026-12-07 11:00 — Acceptance email: Dave's review edits
- Applied Dave's wording edits to the template and all 14 individual emails: subject, "submitting a proposal," "speaker(s) for your session," "reply to this email," "pre-load," registration line, exclamation close.
- Submitted title and description shown inline under item 3 so presenters can confirm without looking them up.
- Folded the "Day of" bullet into Schedule; added headshots (due Dec 18) for C&E's "I'm Speaking" social graphics.
- Schuessler (Dayton) in-person item now states we can't cover travel. CC Dave and Amanda on every send.

## 2026-12-07 10:00 — READMEs brought current (Dec 7 status)
- Lunch README: current panelist titles, Robyn Stewart as moderator, final title and hook, and checked off moderator, title, and bios/headshots. Written confirmations and session length stay open.
- Keynotes/README.md, previously just a heading: added a status table for both plenary slots.
- Main README timeline: noted that lunch panel bios and headshots are done; the item stays open until the morning keynote is set.
- Main README: last-reviewed date, lunch panel status under Finalize keynotes, and acceptance emails ready under Confirm/notify speakers (not yet sent). Lunch README timeline gained Dec 3 and Dec 7 entries and a panelist-review open item.

## 2026-12-07 09:58 — Lunch panel: new Chaney Jones headshot and title
- Sheri Chaney Jones sent a new photo and bio. Cropped the photo to 300x300 as docs/assets/keynotes/chaney-jones.jpg, which the Keynotes page and both lunch graphics share. The original is in Keynotes/Lunch/Headshots/.
- Updated her title to "Founder & CEO, SureImpact" (from her bio) on the page, both graphics, and the session summary draft. Re-rendered both PNGs.
- Added her bio to Keynotes/speaker-bios.md.

## 2026-12-07 09:05 — Breakout acceptance emails
- Resolved most of the acceptance template's open items: comp code for presenters (code "Speaker"), reply by Dec 18, slides by Feb 5, and a softer day-of line in place of the facilitator promise, since facilitators aren't confirmed.
- Added a "speakers listed as" line so presenters confirm the roster against what we have.
- Generated individual emails for the 14 locked CFP sessions in a git-ignored file under Breakouts/Proposals/ (it contains contact emails). Added per-session asks from the selection notes: in-person confirmation for Schuessler, a fuller description from Sanders.
- Invited presenters (Reece, JR) are not drafted yet.

## 2026-12-07 08:49 — Reece bio typo fixes
- Fixed two typos carried over from the source text of Reece's bio ("in in co-creating", "he manage").

## 2026-12-07 08:45 — Lunch panel: new Reece headshot and title
- Jason Reece sent a new photo. Cropped it to 300x300 as docs/assets/keynotes/reece.jpg, which the Keynotes page and both lunch graphics share, so they all update together. The original is in Keynotes/Lunch/Headshots/.
- Updated his title from his new bio to the short form "Vice Provost and Professor, The Ohio State University" on the page, both graphics, and the session summary draft. Re-rendered both PNGs.
- Added Reece's bio to Keynotes/speaker-bios.md.

## 2026-12-04 16:26 — Breakout selection and acceptance email
- Selection meeting finalized the program: 16 sessions locked (14 CFP + 2 invited), 4 alternates, 8 declines. Decisions live in the git-ignored proposals notes CSV.
- Added Breakouts/acceptance-email.md, a merge-field draft for selected presenters. Open items (speaker registration, reply and slide deadlines, facilitator line, invited-presenter opener) are listed in its header and left unresolved.
- Alternate and decline emails are held until alternates are settled.

## 2026-12-03 10:12 — Lunch panel promo slide and social image
- Added Keynotes/Lunch/graphics/: a 1920x1080 slide and a 1080x1080 social image, HTML sources plus rendered PNGs. Render commands are in each file's header comment.
- Slide mirrors the CFP slide (Champions/Engagements/CFP/artifact/exports/cfp-slide.png): left Fog panel is the registration call-out (date pill, QR card to Eventbrite, day facts, Data Day + MORPC logos); right Dark Blue panel is the panel promo, set like the social square. Divider moved left (820px) to give the panel room.
- Social image follows the brief's social spec (Dark Blue field, White lockup, White headline, Navy 200 detail), with the homepage hero lockup top right. Uses "Register at morpc.org/dataday" instead of a QR code, since a QR code doesn't help in a feed.
- Both reuse the site's cropped headshots (docs/assets/keynotes/), so re-crops there carry over on re-render.

## 2026-12-03 10:06 — Site: Keynotes page with lunch panel (not yet live)
- Keynotes page is now two sessions: a morning keynote "Coming soon" placeholder and the lunch panel (title, ~50-word description trimmed from the summary draft, four round headshots, moderator labeled). The "What makes a strong keynote" and "Suggest a keynote" sections were removed on request.
- Hero has a short description plus the date and both keynote times. Times come from Logistics-Venue/program-schedule-draft.md, which is still a working draft.
- Headshots are 300px square web copies in docs/assets/keynotes/, hand-cropped from Keynotes/Lunch/Headshots/ so faces match in size and headroom.
- PR left unmerged: panelists haven't reviewed the copy yet, and merging deploys the site.
- what-people-say.html "Speak at Data Day" buttons now email Jordan instead of linking here, since this page no longer has a speaking call.

## 2026-12-03 10:06 — Lunch panel: Reece title, speaker bios
- Jason Reece's title updated in the session summary draft. Added Keynotes/speaker-bios.md (Stewart and Klaben so far). Removed the stale Word copy of the summary draft.

## 2026-12-03 09:25 — Lunch panel: moderator, title, headshots
- Session summary draft: lead title is now "Does It Work? Will It Last?" (formerly an alternate). Moderator is Robyn Stewart, City Manager, City of Worthington.
- Added panelist and moderator headshots in Keynotes/Lunch/Headshots/. Filenames follow the name spellings in the draft (Klaben, Chaney Jones).
- Committed the Word version of the summary draft (from Nov 18), which had been left untracked.

## 2026-12-01 12:58 — Site: link-preview image matches the hero
- Rebuilt docs/assets/og-image.png as the homepage hero minus the description (lede) and the buttons, on request. Buttons dropped because they look clickable but are not in an image. The card source (Design/og-image/og-image.html) now copies the hero markup and loads docs/styles.css, so it renders the hero exactly as the site does.
- If the hero changes, re-copy its markup into the card source and re-render.

## 2026-12-01 12:30 — Site: link-preview image
- Added a 1200x630 Open Graph card (docs/assets/og-image.png), so shared links on LinkedIn, Teams, Slack, etc. show an image. Uses the hero trend mark, theme, date, and venue. Stopgap until a save-the-date graphic exists.
- Card source is Design/og-image/og-image.html; the re-render command is in its header comment.
- Every page that already had OG tags now also has og:url, og:image, and twitter:card. The 2025/2026 agenda archive pages are left out on purpose: they're unlisted, and a 2027 card would mislabel them.

## 2026-12-01 11:43 — README: CFP closed, screening started
- Checked off closing the CFP (26 proposals) and added a "retire CFP website content" item (PR #77).
- Noted the screening columns in the local, git-ignored proposals CSV under "Vet and select sessions."

## 2026-12-01 11:32 — Site: CFP closed, registration call-outs
- CFP closed Nov 30. Banner's CFP item replaced with "Registration is open" (Eventbrite link) on every page; sponsor item kept. New banner id so visitors who minimized the old one see it.
- Homepage Get Involved: "Present a session" card replaced with "Register now"; intro line updated.
- Removed the Breakouts page content, its QR code, and the Breakouts nav link on all pages. docs/breakouts.html is now a noindex redirect to the homepage Get Involved section, so the URL in sent CFP emails still works.
- README timeline: Breakouts page link replaced with a retired note.

## 2026-11-23 10:51 — Champions CFP last-call email as a follow-up
- The launch CFP email had been sent after all; the repo status was out of date. Marked it sent.
- Reworked cfp-last-call-email.md as a follow-up to everyone who got the launch email: references the earlier ask, thanks those who already helped, same nudge note and last-call post.
- Updated the kit status in Champions/CLAUDE.md.
- Follow-up sent Nov 23. Checked off "Promote the CFP" (incl. Summit on Sustainability) in the README timeline.

## 2026-11-23 10:23 — Champions CFP last-call email
- Added Champions/Engagements/CFP/cfp-last-call-email.md: Ask 2 reframed as a last call (nudge individuals, post on socials) since the launch email was never sent and the CFP closes Nov 30.
- Kept the launch email as a reusable template; its status now points to the last-call version.
- Updated the CFP kit status in Champions/CLAUDE.md.
- Promo kit: moved the nudge-by date from Fri, Nov 20 to Wed, Nov 25 (md, PDF, artifact page); rebuilt and republished the artifact.
- Promo kit: added a "Last-call post (final week)" template above the launch LinkedIn post (md, PDF, artifact page), matching the last-call email.

## 2026-11-20 13:49 — Unlisted past agenda pages
- Added docs/agenda-2024.html, agenda-2025.html, agenda-2026.html, transcribed from the printed programs in Archive/.
- Unlisted by design: no links from nav or other pages, and `noindex, nofollow`. Share by direct URL.
- 2023 skipped (brochure is image-only). 2026 includes descriptions, speakers and skill-level dots as printed; 2024/2025 programs list titles only.
- Added a small "Past agendas" block to styles.css.

## 2026-11-17 09:48 — CLAUDE.md plan status
- Marked the 2027 theme as decided ("Plotting What's Next") in CLAUDE.md, linking the theme concept doc.
- Updated the rest of the broader-plan list: master timeline (README) and CFP marked done; marketing plan still open, with the full calendar moved to 2028.
- Pointed the master_timeline.xlsx source entry and date convention at the archived copy; README is the 2027 timeline.

## 2026-11-17 09:46 — Lunch panel session summary
- Added Keynotes/Lunch/session-summary-draft.md: title, objectives, description and abstract in CFP field format. This is the version sent to the panelists for review.

## 2026-11-17 09:04 — Lunch panel summary
- Added Keynotes/Lunch/README.md: concept, story arc, panelists, format, timeline and open items, built from the Sep 9 recruitment email and Oct 8 meeting notes.
- Committed the Oct 8 meeting notes; corrected "Cheri" to "Sheri" (Sheri Chaney Jones).
- Added a git-ignored Families Flourish background file for panel prep (contains non-public details).

## 2026-11-12 10:42 — Sponsorship meeting outcomes and registration launch
- Recorded Nov 12 sponsorship meeting leads and owners in Sponsors/README.md.
- Registration is paid; Eventbrite is live. Updated the README timeline, CLAUDE.md open decisions and Registration/README.md.
- Site footers now link to Eventbrite instead of "Registration details coming soon."
- Checked off the November internal team meeting (held as the Nov 12 sponsorship meeting).

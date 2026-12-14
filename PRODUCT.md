# Skool, Product Log

Sets up and runs a Skool community, one step at a time, with Virgil's Skool affiliate link.

---

## Purpose

Takes someone from no community to a running Skool group, one click per message, and then runs it
week by week. Every new Skool account goes through Virgil's Skool affiliate link.

## Who it is for

- Virgil, in his own Claude (the skill `skool`), for running The Launch Room.
- Launch Room members, through Nelly (the Members Area connector), as the tool `set_up_my_skool`.

## The problem it solves

Members asked how to set up a community and nothing walked them through it. Skool has no connector
and no API, so Claude could not do it for them, and a list of steps loses people (the Kit setup
showed that: one member got stuck on Kit's design screen when she got every step at once).
Virgil wanted the Skool suggestion, his affiliate link, the setup and the running in one system.

---

## How it works

### Trigger
- Virgil's Claude: "skool", "set up my Skool", "start a community", "membership", "classroom",
  "run my Skool", "approve members", "Skool post".
- Nelly: whenever a member mentions Skool, a community, a membership, a classroom or a group for
  their members, Nelly calls `set_up_my_skool` first. It is not a step in the first-chat tree
  (steps 0 to 6 stay as they are); it starts when the member brings it up.

### The affiliate link
https://www.skool.com/signup?ref=2be0cfc8195d4468a4ac3db005e6e1b0
Skool, Settings, Affiliates, "Skool platform": 40% commission for life on everyone who starts a
Skool community through it. Read from Virgil's Skool on 2026-12-14 08:40 Bali.

### Part 1: Set it up (one step per message, wait for "done")
1. The account: "Do you already have a Skool community?" No: sign up through the affiliate link.
2. Name, description and look: Settings, General: Group name (30 characters), Group description
   (150 characters), icon, cover.
3. Pricing: Settings, Pricing, Freemium ("Free to join with 1-2 paid upgrade tiers"), monthly and
   yearly price, + Add benefit per level.
4. Who gets in: Private or Public (General tab), Instant approval (Plugins tab, Pro plan).
   Optional membership questions (Plugins).
5. The classroom: Start Here first, Virgil's block layout as the model (structure only), access per
   block: Open, Time unlock (30, 60, 90 days), Level unlock, Buy now, Private with the paid tier,
   cohorts added by hand.
6. Feed categories: Settings, Community, Categories (10 at most).
7. The weekly call: Calendar, +, recurring weekly, Zoom.
8. The auto DM (Plugins, Auto DM new members) and the pinned welcome post.
9. The checklist: one line each, done or open.

### Part 2: Run it
- Approve new members who match the owner's rule; never decline.
- Post each call recording in Call Recordings.
- A Skool post for every new email, lesson or call, shown first, posted on a yes.
- Add micro lessons and courses.
- Check the locks on paid and cohort blocks once a month.
- Keep the welcome post pinned, 3 pins at most.

### Hard rules
One click per message. Screenshot when lost. Everything goes live. Never delete. Never decline a
member. No WhatsApp links in Skool (Skool blocks chat.whatsapp.com). No dashes as punctuation.

### How Claude works on Skool
Skool has no connector and no API. With Claude in Chrome (or another browser tool) in the person's
own logged-in browser, Claude opens each page and does the clicks with them watching. Without it,
the person clicks by hand, one click per message.

---

## Sources

- `Projects/virgilbrewster.com/The Launch Room/Skool/Skool master structure.md` (classroom blocks,
  access, cohort path, auto DM, description)
- The Skool session notes in the same folder and the Daily notes, 15 Oct to 11 Dec 2026 (setup on
  22 Oct, classroom build on 6 Dec, Freemium and the paywall on 7 Dec, categories and the cohort
  auto-approve on 8 Dec)
- Skool help center: articles 215 (pricing), 23 (course access), 144 (course access by hand), 67
  (categories), 146 (events), 64 (auto DM), 76 (links), 38 (pin a post), 57 (membership questions)
- Virgil's own Skool Settings, read on 2026-12-14 (General, Plugins, Pricing, Community tabs)

---

## Where it lives

| Copy | Place |
|---|---|
| Virgil's skill | My Drive, Claude Skills, skool, SKILL.md (loads in his Claude as `skool`) |
| Product log | My Drive, Claude Skills, skool, PRODUCT.md (this file) |
| Nelly tool | repo www.virgilbrewster.com (branch launch-os-routing): `src/lib/connector/skills.ts` (tool entry `set_up_my_skool`), `src/lib/connector/skill-files.ts` (key `skool/SKILL.md`, same text), `src/lib/connector/tools.ts` (trigger line) |
| Public GitHub | https://github.com/yours2grab/skool |
| Skills repo | https://github.com/yours2grab/claude-skills, folder skool |
| Members Area product doc | Projects/virgilbrewster.com/Tools/Members Area/PRODUCT.md, section 16 |

Changing the method: edit SKILL.md here, then copy the same text into `skill-files.ts` (key
`skool/SKILL.md`), typecheck, commit on launch-os-routing, deploy with `~/bin/virgilbrewster-deploy --prod`,
and check with Nelly's `read_method_file("skool/SKILL.md")`.

---

## Session Log

### 2026-12-14, v1.0 built and live
- Found the affiliate link in Virgil's Skool (Settings, Affiliates, Skool platform), 08:40 Bali.
- Read the sources above, showed the outline, Virgil said build it.
- Wrote SKILL.md (Part 1 setup, Part 2 running), checked it for dashes and banned words.
- Added it to Nelly: tool `set_up_my_skool`, method in `skill-files.ts`, trigger line in the
  connector instructions. Typecheck clean. Commit 7f9feb0, live 08:50 Bali
  (dpl_J27PtYJBcH2GfSDyvkAt5pzrbCpg).
- Checked live: `read_method_file("skool/SKILL.md")` returns the full method; the affiliate link
  opens Skool's sign-up page (HTTP 200).
- Read Virgil's Skool Settings (nothing changed): Private or Public sits in General, Instant
  approval in Plugins (Pro), Freemium is "Free to join with 1-2 paid upgrade tiers" with
  + Add benefit. Corrected Steps 2, 3 and 4. Commit ce37838, live 08:57 Bali
  (dpl_GGcADUPnbcpZqypXpGeNzNHYvMBD), checked live again.
- Public repo https://github.com/yours2grab/skool created with SKILL.md, 08:58 Bali.

### 2026-12-14, member chat test (09:10 to 09:23 Bali)
- Test harness: fresh Claude chats on the Mac with only the live Nelly connector, no CLAUDE.md, Claude playing
  a member. Three chats: a new member who wants a community, a member who has Skool and wants paid levels,
  a member with 5 people waiting to join. Checks: set_up_my_skool called first, affiliate link at sign-up,
  one step per message, no dashes.
- Round 1: new member and running green; the member with Skool got a long guide from general knowledge.
- Fixes (commits 7ca99bb and 6e16b28, live 09:21:58 Bali): Skool added to NELLY FIRST with the route to
  set_up_my_skool at the top of the connector instructions (the end of the instructions gets cut off in the
  chat apps); HAND STEPS now cover Skool; the method got "YOUR FIRST MESSAGE" (one question or one click)
  and the existing-group branch goes straight to the asked step.
- Round 3, every tool visible (as claude.ai loads a connector): 6 of 6 chats green, twice each.
- With the test chat's tool search on (tools hidden until searched), Nelly is sometimes skipped on the first
  message; the Kit setup, already in use by members, is skipped the same way (1 of 2), so this comes from
  the test chat, not from the Skool method.

### 2026-12-14, test until all green (09:25 to 09:40 Bali)
- Fixes, each deployed and retested with 12 member chats (3 member types x 2 runs x 2 modes: tools visible, tools behind search): Skool route in the first lines of the connector instructions (b6a1877); set_up_my_skool description leads with when to call it (04e48b9; the first deploy timed out at Vercel, redeployed 09:32); rules 8 (sign-up link always Virgil's) and 9 (one question or click in every message) (df55686); approvals one click per message (8fa3bc7, live 09:38:55).
- Test opener "Hi Nelly" before the Skool question, as members talk to Nelly inside The Launch Room project. Cold questions to a Claude that never met Nelly skip the tool now and then; the Kit setup does the same.
- Final run 09:40 Bali: 12 of 12 chats green, 36 of 36 Skool turns green, set_up_my_skool called on the Skool question 12 of 12, affiliate link given at sign-up 4 of 4.

---

## Open

- The Kit sign-up step promises a reward (a Kit Loom audit). The Skool step has none. Add one line
  only when Virgil names a reward.
- Not yet tried by a real member in the claude.ai app.

# Meeting Agenda — 2026-12-11 (Friday Hackathon)

**Project:** rc-cc-vote (Reel Critics cult-classics ballot)
**Attendees:** organizer + designer
**Goal:** Decide how club members submit film nominations directly to the site, replacing the current WhatsApp-text-compiled slate.

---

## 1. Background — where the project is today

- Single self-contained `index.html` ballot (31 KB), no backend, deployed via Netlify Drop.
- Copy-back design: voter ranks 15 films on their phone, copies a plain-text ballot, sends it back via WhatsApp. Organizer parses text ballots into an RCTab CVR CSV and tabulates STV (3 winners).
- The just-completed December 2026 poll: 13 ballots (spec said 9 — discrepancy to resolve separately), winners **The Fall (2006), Be Kind Rewind (2008), Coherence (2013)**.
- The slate of 15 candidate films is currently built **by hand** from WhatsApp text conversations — this is the pain point we're addressing.

## 2. The core question

How do we let club cinephiles submit their nominations to the site directly, so the organizer stops transcribing WhatsApp chats into the slate JSON?

## 3. Approaches considered

| # | Approach | Infra added | Tradeoff |
|---|----------|-------------|----------|
| 1 | **Copy-back nominations** — a Nominate page that emits structured copyable text sent via WhatsApp, same pattern as the ballot. | None | Stays true to the ethos; still needs the organizer in the loop to paste into the slate. Standardizes format only. |
| 2 | **Netlify Forms** — `data-netlify="true"` on a `<form>`; submissions collect in the Netlify dashboard, export to CSV. | Minimal (Netlify is already the deploy platform) | Submissions collect themselves; free tier (100/mo) is plenty. The spec's "no Formspree" ban applied to the *ballot*'s copy-back contract, which nominations don't have. |
| 3 | Google Form / Typeform | None to build | Zero effort but off-brand — routes data through Google, lives outside the site. |
| 4 | Serverless function (Netlify Functions / Cloudflare Worker) writing to CSV-in-repo or KV | More | Full control, auto-dedupe possible; overkill for a monthly 9-person club and you're now maintaining server code. |

**Working recommendation:** #1 if we want to keep the "one self-built file" pride; #2 if the organizer wants submissions to accumulate without transcription. Netlify Forms (#2) is the smallest jump from where we already are.

## 4. Decisions so far (working assumptions, not final — designer has input)

- **Films per member:** 1 required, 2nd optional.
- **Required fields:** `title`, `year`, `director`, `nominatedBy`; `guideMaterial` must be ≥1 sentence, no blanks (this round had 5 null-pitch films — requiring it fixes that).
- **Dedup:** first-come wins; both nominators credited on the slate row.
- **Slate cap:** 15 unique films, hard stop after that. (15 is already a high bar for 9 active members.)
- **Nomination window:** opens, then closes one week later.
- **Editing submissions:** none for simplicity — resubmit via Netlify Forms, organizer takes the latest.

## 5. Warnings / interaction points to raise at the meeting

These rules brush against each other; worth deciding explicitly before building:

1. **First-come vs. resubmit-for-edits.** A resubmit to fix a bad year is a new timestamped row. Does it reset the member's "first-come" position for dedup? **Proposal:** dedup keys on *film* (first person to nominate a title locks it); a correction by that same person replaces the canonical entry without losing the original timestamp.
2. **"Both nominators credited" needs a shape.** Dedup picks one canonical row; credit is a *list* field on that row (`nominatedBy: ["Karen","Jackie"]`), not two rows. The current slate JSON has `nominatedBy` as a single string — schema grows to an array. Note this for whoever builds the slate compiler.
3. **Cap counts unique films, not submissions.** Duplicates must not push toward 15, or a dup could close the window early. State explicitly.
4. **Hard stop at 15 can lock out a member who hasn't nominated yet.** With 9 members and a 15 cap it's unlikely, but the fairer rule: close when (15 unique *and* every member has nominated ≥1) *or* the week elapses — whichever first. Flag as a choice, not a prescription.
5. **Netlify Forms has no built-in close date.** Either close it manually at the deadline or have the page hide/replace the form client-side after the window. Don't expect it to auto-shut.
6. **"≥1 sentence" is only enforceable as "non-empty."** Form validation can't judge sentence-ness; the organizer still reviews. Fine — just name it.

## 6. Separate project-hygiene items (not blocking, but worth a mention)

- Spec still says "9 voters"; actual run was 13. Update the stale line so doc and reality don't drift further.
- `rctab-contest-conf.json` hardcodes `/home/sway-dev/src/git/...` paths — wrong on this machine; fix or document before re-tabulating.
- `rctab-output/` has two runs (11:48 and 21:08); 21:08 is final. Mark it clearly so nobody mistakes the 11:48 run for the result.
- README is "first line." 20 lines pointing at the spec + re-tabulation steps would pay off next cycle.

## 7. Next steps after the meeting

- Lock the decisions in §4 and §5 with designer input.
- Pick approach #1 vs #2.
- If #2: spec the Netlify form fields, then build the nomination page (single file, same constraints as the ballot).
- Update this agenda's decisions section with the finalized answers, or write a short `decisions-12-11-2026.md` follow-up.

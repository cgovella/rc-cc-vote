# Cult Classics Ballot Website — Specification

For the coding agent building the ballot page. Everything needed is in this document.

## 1. Project Summary

A friend group ("Reel Critics") is selecting **3 winners** from a slate of **15 cult-classic films** by ranked-choice vote. There are **9 voters**. Each voter ranks **all 15 films** 1–15 on a mobile phone. The output of the page is a **plain-text ballot** the voter copies and sends back to the organizer via WhatsApp (copy-back design — the page has NO backend). The organizer later parses these exact text ballots and tabulates them with BrightSpots RCTab (see §6).

Build target: **one self-contained HTML file**, deployed via Netlify Drop as a static site.

## 2. Constraints (hard requirements)

- Single `.html` file: HTML + inline CSS + inline vanilla JavaScript. **No frameworks, no CDNs, no external assets, no fonts, no tracking, no build step.**
- Fully functional offline after first load (no network calls at all).
- Mobile-first. Must work well on **iOS Safari** and **Chrome on Android** at 360px width. Desktop is a nice-to-have.
- Touch-first interaction. **Do NOT use HTML5 drag-and-drop or any drag-sortable library** — touch dragging is error-prone on phones. Reordering is tap-based (see §4).
- Dark theme is fine; keep contrast readable and text ≥ 16px (prevents iOS input zoom).
- Total payload target: under 100 KB.

## 3. Data — Candidate Slate (15 films)

Slate is **final at 15** (a 16th nomination was pending but the slate locks 2026-11-25; if a 16th lands, the organizer will supply it — code against a data array, not 15 hardcoded rows).

Each candidate has: `title`, `year`, `director`, `nominatedBy`, and `guideMaterial` (raw anecdote to condense; may be `null`).

Use this exact JSON as the data source inside the page:

```json
[
  {"title":"Brick","year":2005,"director":"Rian Johnson","nominatedBy":"Karen","guideMaterial":"Johnson's directorial debut; indie neo-noir that flies under the radar. Joseph Gordon-Levitt plays a stoic, secretive high schooler unraveling a mystery involving a dead girl at his school. Fans especially praise the dialogue and music; described as haunting and quirky. Early work for Johnson and Gordon-Levitt makes it lesser known except to devoted repeat viewers."},
  {"title":"Death to Smoochy","year":2002,"director":"Danny DeVito","nominatedBy":"Karen","guideMaterial":"One of Karen's favorite comedies. Box-office underperformer now known for its ridiculous premise: a kids' TV mascot tries to off his wholesome replacement. Noted for many quotable Robin Williams lines, including 'I've been shot! Salmonella!' Appeals to viewers who want to see childish, awful adults in an industry meant to set an example for kids."},
  {"title":"The Cat in the Hat","year":2003,"director":"Bo Welch","nominatedBy":"Jackie","guideMaterial":"Negative reviews and box-office disappointment; criticism targeted the humor and the Cat's appearance; grossed $134M against a $109M budget; Audrey Geisel's dissatisfaction blocked further live-action Seuss adaptations. It received eight nominations at the 24th Golden Raspberry Awards. Jackie liked it as a kid and still sees mixed reviews online."},
  {"title":"Snowpiercer","year":2013,"director":"Bong Joon-ho","nominatedBy":"Jackie","guideMaterial":"Released in Korea, did not have a wide US release, and became popular after release. She randomly watched it and was surprised by how much it hooked her, loved weird Tilda Swinton, and liked the mix of comedy, cool action scenes, and weird vibe."},
  {"title":"The Gamers: Dorkness Rising","year":2008,"director":"Matt Vancil","nominatedBy":"Alex n","guideMaterial":"A Tacoma legend, filmed in the Tacoma area. Almost nonexistent budget, no formal advertising/promotion, and limited distribution. It is the sequel to the 50-minute original 'The Gamers,' a homemade passion project. Hook: 'Hide behind the mound of dead bards!!!' Pitch: 'If you know, you know' — a love letter to the awkward nerd in all of us; not high quality, but viewers are bonded for life, and in early YouTube/chat-forum/AIM days having it sent to you felt like an invitation into a weird, nerdy community."},
  {"title":"The Love Witch","year":2016,"director":"Anna Biller","nominatedBy":"Haley","guideMaterial":"Patriarchy and the film's length limit widespread appeal. Password: tampon. Pitch: 60s aesthetic witchiness; love potions and death; stellar eye makeup."},
  {"title":"Bubba Ho-tep","year":2002,"director":"Don Coscarelli","nominatedBy":"Andy","guideMaterial":"Roadshowed by the director across the country: only 32 prints circulated through festivals, but it earned critical success and won the Bram Stoker Award for Best Screenplay; by the DVD release it had cult status from positive reviews, lack of access, and Bruce Campbell's inclusion. Hook: Bruce Campbell's Elvis impersonation. Campbell and Ossie Davis play retirement-home residents who think they're Elvis and JFK and have to fight a mummy; recommended for fans of Widow's Bay or other comedy-horror."},
  {"title":"Coherence","year":2013,"director":"James Ward Byrkit","nominatedBy":"Andy","guideMaterial":"Made on a small budget without wide marketing or release. The appeal is imagining how you would act in the situation while paying attention to the script's logic and how the pieces connect. Premise: a dinner party turns upside down when strange things start happening outside the house."},
  {"title":"The Fall","year":2006,"director":"Tarsem Singh","nominatedBy":"Shea","guideMaterial":null},
  {"title":"Under the Skin","year":2013,"director":"Jonathan Glazer","nominatedBy":"Shea","guideMaterial":null},
  {"title":"Night Watch","year":2004,"director":"Timur Bekmambetov","nominatedBy":"Chris","guideMaterial":null},
  {"title":"The Boondock Saints","year":1999,"director":"Troy Duffy","nominatedBy":"Nate","guideMaterial":"Starring Norman Reedus, Sean Patrick Flanery, and Willem Dafoe. After the 1999 Columbine massacre, distributors would not touch the film due to graphic vigilante violence, limiting its US theatrical release to 5 theaters in January 2000 before it became a cult classic on home video. Password: Veritas Aequitas. Pitch: two devout Irish-Catholic brothers in Boston become vigilantes after believing they have a divine calling to rid the city of criminals; as they execute mobsters, eccentric FBI agent Dafoe investigates and grows conflicted about their methods."},
  {"title":"The Faculty","year":1998,"director":"Robert Rodriguez","nominatedBy":"Nate","guideMaterial":"Starring Josh Hartnett, Elijah Wood, Jordana Brewster, Clea DuVall, Famke Janssen, Robert Patrick, and Jon Stewart. Released Christmas Day 1998 amid stiff holiday competition, opened fifth despite an expensive marketing campaign, grossed around $40M domestically, and later developed a cult following. Password: 'Guaranteed to jack you up!' Pitch: small-town high school students discover teachers are being taken over by alien parasites; teenage outcasts band together to stop the invasion, mixing Breakfast Club and Body Snatchers with 90s vibes, ensemble cast, and legendary soundtrack."},
  {"title":"Kiss Kiss Bang Bang","year":2005,"director":"Shane Black","nominatedBy":"Rebecca","guideMaterial":null},
  {"title":"Be Kind Rewind","year":2008,"director":"Michel Gondry","nominatedBy":"Rebecca","guideMaterial":null}
]
```

## 4. Functional Requirements

### 4.1 Layout & ranking interaction
- Single vertical column of candidate rows. **Minimum tap target 44px.**
- **Tap-to-rank:** tapping a candidate appends it to the voter's ranked list (rank number appears on the row). Tapping a ranked candidate removes it and renumbers the list.
- **Up/down (▲ ▼) buttons** on each ranked row to fine-tune order (also tap-to-rank order may be edited this way).
- **Progress counter** always visible (e.g., sticky header): "7 of 15 ranked".
- Randomize initial display order per visit (see §7.1 note) OR alphabetical — pick alphabetical if unsure, but make order assignment a one-line config constant.

### 4.2 Voters guide
- Each row has an **ⓘ toggle** that expands a blurb: **"Nominated by <nominatedBy>"** + a one-sentence film-fact synopsis + a condensed anecdote (rewrite `guideMaterial` down to ≤2 sentences).
- For candidates with `"guideMaterial": null` (The Fall, Under the Skin, Night Watch, Kiss Kiss Bang Bang, Be Kind Rewind): one-sentence film-fact synopsis only — write these from film knowledge.
- Blurbs collapsed by default; provide an "Expand all / Collapse all" control.
- Blurbs must NOT push the ranking UI off-screen for long; keep expanded blurbs compact.

### 4.3 Voter name
- A "Your name" text input, **required**. Placeholder: e.g. "First name (or nickname)".

### 4.4 Output (the actual deliverable of the page)
- A **"Copy my ballot"** button, disabled until: all 15 films ranked AND name field non-empty.
- Copy via the Clipboard API with a `document.execCommand('copy')` fallback for older iOS Safari; show a clear "Copied ✓" confirmation.
- A **"Share via WhatsApp"** button (same enable rules) opening `https://wa.me/?text=<URL-encoded ballot text>` in a new tab.
- The copied text must be EXACTLY this format — this is the machine-parse contract (see §6):

```
CULT CLASSICS BALLOT
Name: <name as typed>
1. <Title> (<Year>)
2. <Title> (<Year>)
...
15. <Title> (<Year>)
```

Rules for the output text:
- Exactly 15 numbered lines, ranks 1–15, contiguous, in ranked order.
- `<Title> (<Year>)` must be byte-identical to the candidate data (do not reformat, translate, or add director names to these lines).
- No other text before, between, or after the lines.
- Newlines `\n` only (no `\r` — strip them if present).

### 4.5 State persistence (nice-to-have)
- Auto-save name + current ranking to `localStorage` and restore on revisit; offer a "Reset ballot" button that clears it.

## 5. Accessibility & quality bar

- Semantic buttons (real `<button>`s), visible focus states, no color-only state indication.
- Tap feedback on row press.
- No keyboard traps; page fully usable touch-only.

## 6. Tabulation integration (context + contract)

After voting closes (Saturday 2026-11-28), the organizer collects the 9 WhatsApp text ballots and tabulates them with **RCTab** (BrightSpots, https://github.com/BrightSpots/rcv), the open-source ranked-choice tabulator:

- Contest: **single transferable vote (STV), 3 winners, 9 ballots, 15 candidates**.
- Winning threshold is RCTab's default integer **Droop quota**: floor(votes / (winners + 1)) + 1 = floor(9/4) + 1 = **3 votes**.
- The organizer converts each copied text ballot into one row of an RCTab **CVR CSV** (one row per ballot, first column a ballot ID = voter name, then one column per candidate containing that voter's rank).
- The coding agent does NOT interact with RCTab directly. The agent's obligation is strictly the §4.4 output contract: machine-parseable text with exact titles, contiguous ranks, and a name line. Keep any visible on-page formatting strictly separate from the copied text (previews showing directors are fine; the copied text does not include them).

## 7. Non-goals / do-not-build

- No server, database, analytics, cookies, or third-party form services (Formspree etc.).
- No drag-and-drop sorting.
- No authentication, no duplicate-vote detection on-page (single-device honesty + named ballots suffice for 9 friends).
- No dark-pattern urgency UI, no confetti-by-default gimmicks; a simple celebratory state after copying is fine but optional.

### 7.1 Explicits to confirm with the organizer if uncertain
- Random vs alphabetical starting order (§4.1).
- Whether blurbs may mention the nominator's name (spec says yes).

## 8. Acceptance criteria (test account: any name)

1. Loads as a single HTML file with network disabled; zero console errors.
2. On a 360px-wide viewport: all 15 rows reachable, tap-to-rank works, up/down reorder works, counter updates.
3. Copy button stays disabled until name + all 15 ranks present; copied text matches §4.4 byte-for-byte for a known ranking.
4. WhatsApp button opens wa.me with encoded text identical to the clipboard payload.
5. ⓘ blurbs expand/collapse per-row and all-at-once; the 5 no-anecdote films show synopsis-only.
6. iOS Safari: copying works (fallback path OK). Android Chrome: copying works.
7. localStorage restore works; Reset clears it.
8. No external network requests appear in DevTools.
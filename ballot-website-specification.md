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
  {"title":"Brick","year":2005,"director":"Rian Johnson","nominatedBy":"Karen","guideMaterial":"1. “Brick” - 2005, dir. by Rian Johnson.  This was Johnson’s directorial debut, so it flies under the radar a bit, and is regarded as an indie neo noir.  Joseph Gordon-Levitt leads the cast as a stoic and secretive high schooler trying to unravel a mystery involving a dead girl at his school.  One thing fans always talk about with this movie is the dialogue, and the music.  It’s haunting as it is quirky.  I think this film being early in the careers of Johnson and Gordon-Levitt makes it not as well known, except to those that sing its praises and watch it over and over again."},
  {"title":"Death to Smoochy","year":2002,"director":"Danny DeVito","nominatedBy":"Karen","guideMaterial":"2. \"Death to Smoochy\" - 2002, dir. Danny Devito.  One of my favorite comedies.  This film did not perform very well at the box office, but is now known for its ridiculous premise of a kid’s TV show mascot trying to off his wholesome replacement, as well as the many quotable Robin Williams lines (“I’ve been shot! Salmonella!”)  The lovers of this movie tend to like other cult classic Danny Devito films, like “Drowning Mona”, which is he also directed.  This film is for anyone that wants to see how childish and awful adults can be, even in an industry meant to set an example for kids 😅😂"},
  {"title":"The Cat in the Hat","year":2003,"director":"Bo Welch","nominatedBy":"Jackie","guideMaterial":"From the wiki:\n\"The film received largely negative reviews from critics with criticism going towards its humor and the Cat's appearance. It also underperformed at the box office, grossing $134 million against its $109 million budget. Seuss's widow, Audrey Geisel was dissatisfied with the film and prohibited any further live-action film adaptations of her husband's works, including a planned sequel based on The Cat in the Hat Comes Back.\n\nThe film was nominated for eight awards at the 24th Golden Raspberry Awards, including Worst Picture and Worst Director, as well as two awards at the 25th and 30th Golden Raspberry Awards.\" I liked it as a kid and I still see mixed reviews online."},
  {"title":"Snowpiercer","year":2013,"director":"Bong Joon-ho","nominatedBy":"Jackie","guideMaterial":"I randomly watched it one day and was surprised about how much it hooked me throughout the movie. I love weird tilda swinton, she did great haha. I like that it mixed comedy with cool action scenes and just a weird vibe overall."},
  {"title":"The Gamers: Dorkness Rising","year":2008,"director":"Matt Vancil","nominatedBy":"Alex n","guideMaterial":"This one is a Tacoma legend.\n\nThe Details\nThe Gamers: Dorkness Rising\n2008\nMatt Vancil\n*Filmed in the Tacoma area.\nThe Wound\nAn almost non-existent budget, no formal advertising or promotion, and limited options for distributing the movie put this gem of a film at a disadvantage.\nThis is a sequel to the 50-minute original, The Gamers. The original was very much a Home-Made passion project, but did have good reviews from a small audience. Its popularity led to the sequel, a more traditional indie film in terms of quality.\nThe Hook\n\"Hide behind the mound of dead bards!!!\"\nThe Pitch\nIf you know, you know.\nThis film is a love letter to the awkward nerd in all of us who is just trying to feel alive in the soul-crushing pressure or reality.\nIt is not a high quality movie, but those who have experienced it are bonded for life.\nWhen YouTube was just getting off the ground, you REALLY had to work to find quality content.\nGood videos spread through chat forums, chain emails, and AIM messages from friends.\nHaving this movie sent to you was an invitation to a new family, a community that embraced the weird and nerdy."},
  {"title":"The Love Witch","year":2016,"director":"Anna Biller","nominatedBy":"Haley","guideMaterial":"The love witch (2016) by Anna Biller.  Wound: patriarchy and its length limits widespread appeal. \nPassword: tampon\nThe pitch: 60s aesthetic witchiness. Love potions and death. Stellar eye makeup."},
  {"title":"Bubba Ho-tep","year":2002,"director":"Don Coscarelli","nominatedBy":"Andy","guideMaterial":"*Bubba Ho-tep, 2002, Don Coscarelli*\n\n\"Originally the film was \"roadshowed\" by the director across the country. Only 32 prints were made and circulated around various film festivals, though this garnered critical success, and it went on to win the Bram Stoker Award for Best Screenplay. By the time it was released on DVD, it had already achieved cult status due to positive reviews, lack of access, and the inclusion of Campbell.\"\n\nBruce Campbell's Elvis impersonation \n\nBruce Campbell and Ossie Davis play characters living in a retirement home who think they're Elvis and JFK, respectively, and they have to fight a mummy. If you like Widow's Bay or other comedy-horror media, you'll love this."},
  {"title":"Coherence","year":2013,"director":"James Ward Byrkit","nominatedBy":"Andy","guideMaterial":"*Coherence, 2013, James Ward Byrkit*\n\nIt was made with a small budget and did not get a wide marketing or release.\n\nThe feeling that arises in asking yourself how you would act in this situation. Paying attention to the logic of the script and how it all connects.\n\nA dinner party turns upside down when strange things start to happen outside the house."},
  {"title":"The Fall","year":2006,"director":"Tarsem Singh","nominatedBy":"Shea","guideMaterial":"An injured 1920s Hollywood stuntman befriends a young girl in a Los Angeles hospital and spins her a sprawling fantasy tale, visualized with jaw-dropping imagery shot across dozens of real-world locations."},
  {"title":"Under the Skin","year":2013,"director":"Jonathan Glazer","nominatedBy":"Shea","guideMaterial":"An alien disguised as a woman cruises Scotland seducing men into a horrific trap, told through icy minimalism and hidden-camera naturalism."},
  {"title":"Night Watch","year":2004,"director":"Timur Bekmambetov","nominatedBy":"Chris","guideMaterial":null},
  {"title":"The Boondock Saints","year":1999,"director":"Troy Duffy","nominatedBy":"Nate","guideMaterial":"Nomination 1:\nThe Boondock Saints - 1999 - Directed by Troy Duffy - Starring Norman Reedus, Sean Patrick Flanery, and Willem Dafoe\n\nThe Wound: Following the 1999 Columbine massacre, distributors would not touch the film due to its graphic vigilante violence, limiting its US theatrical release to just 5 theaters in January 2000, before going on to become a cult classic on home video. \n\nThe Password: Veritas Aequitas\n\nThe Pitch: Two devout Irish-Catholic brothers in Boston become vigilantes after believing they’ve received divine calling to rid the city of criminals. As they systematically execute mobsters, an eccentric FBI agent (Dafoe) investigates their killings and finds himself increasingly conflicted about their methods."},
  {"title":"The Faculty","year":1998,"director":"Robert Rodriguez","nominatedBy":"Nate","guideMaterial":"Nomination 2:\nThe Faculty - 1998 - Directed by Robert Rodriguez - Starring Josh Hartnett, Elijah Wood, Jordana Brewster, Clea DuVall, Famke Janssen, Robert Patrick, and Jon Stewart\n\nThe Wound: Released on Christmas Day 1998 amid stiff holiday competition, it opened to a disappointing fifth place despite and expensive marketing campaign. It grossed around $40 million domestically and subsequently developed a cult following. \n\nThe Password: “Guaranteed to jack you up!”\n\nThe Pitch: When students at a small-town high school discover their teachers are being taken over by alien parasites, a ragtag group of teenage outcasts must band together to stop the invasion. A little bit of Breakfast Club and a little bit of Body Snatchers, this sci-fi horror flick is drenched in 90s vibes and features an incredible ensemble cast backed by a legendary soundtrack."},
  {"title":"Kiss Kiss Bang Bang","year":2005,"director":"Shane Black","nominatedBy":"Rebecca","guideMaterial":"A petty thief stumbles into a Hollywood acting gig, trains with a wry private detective, and gets pulled into a real murder mystery in this fast-talking neo-noir comedy."},
  {"title":"Be Kind Rewind","year":2008,"director":"Michel Gondry","nominatedBy":"Rebecca","guideMaterial":"After a video store's entire tape stock is magnetically erased, two clerks recreate the rentals themselves with homemade, lovestruck 'sweded' versions to save the store."}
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
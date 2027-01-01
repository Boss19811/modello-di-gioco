# Changelog

All notable changes to the `modello-di-gioco` skill (called `modello-di-gioco-4231` up to
version 1.6.8). Versions follow
[semantic versioning](https://semver.org/): a new minor version adds features, a patch fixes.

## [Unreleased]

## [2.0.7] - 2027-01-01

### Changed
- Wording for the opponent who goes to press the ball carrier: "come out and press" (before:
  "commit"); in Italian «esce in pressione» (before: «si impegna»). Same term as in the book,
  updated in English, in Italian, in example 04 and in the ChatGPT and Gemini packs. The principles
  do not change.

## [2.0.6] - 2026-12-31

### Changed
- Youth load rule: "at least about two-thirds of the match" played (before: more than about
  two-thirds), in line with the "at least 60′" of version 2.0.5. Updated in English, in Italian and
  in the ChatGPT and Gemini packs.

## [2.0.5] - 2026-12-31

### Changed
- Load rules: the threshold is now "at least 60′" played (before: more than 60′), so a player with
  exactly 60′ counts among those who recover. Same rule as in the book, updated in English, in
  Italian, in the examples and in the ChatGPT and Gemini packs.
- Bib colours: "about 1 man in 12" with colour-vision deficiency now says "in Europe", because the
  share differs between populations. Updated in the text and in the warning of the interactive board.

## [2.0.4] - 2026-12-30

### Changed
- Rondos and keep-ball without goals: allowed only as activation, at the start of the session,
  for up to 10′, preferably with a direction; never to train a principle. Before, they were
  excluded even as a warm-up. Same rule as in the book, updated in English, in Italian and in the
  ChatGPT and Gemini packs.
- ChatGPT and Gemini guides (English and Italian): menu names and upload steps aligned with the
  official help pages checked on 29 December 2026. The skill itself is unchanged.

## [2.0.3] - 2026-12-29

### Changed
- New subtitle of the book, in both languages: "Building, Training and Testing Your Team's
  Identity, from the Ninth to the Fourth Tier of Italian Football" / «Costruire, allenare e
  verificare l'identità di gioco nel calcio, dalla Terza Categoria alla Serie D». Updated in the
  closing line, the boards, the examples, the images, the demo video, the Italian copy and the
  ChatGPT and Gemini packs.
- Who the skill is for: first teams from Terza Categoria to Serie D, and youth teams. The week for
  professional teams stays available on request.
- Default week for a Serie D team: five days, Tuesday to Saturday, with the double session on
  Wednesday (before: three sessions). No drill has changed.

## [2.0.2] - 2026-12-27

### Fixed
- Interactive board: opened inside another page (a claude.ai artifact, a chat preview), the save and
  print buttons did nothing. There the board now hides them and says to download the file and open
  it in the browser. In a file opened directly nothing changes.

## [2.0.1] - 2026-12-27

### Changed
- The skill no longer assumes a 1-4-2-3-1 when the coach does not name a formation: it asks before
  preparing a session, a week or a principle board. A single drill needs no formation. If the coach
  wants no questions, it works with numbers, zones and lines only.
- The header of sessions and weeks names the formation, and the assumptions line also opens every
  file the skill delivers (PDF, page).

### Fixed
- A session says what to move or take off the pitch between two drills, and whether the sides also
  swap ends when they swap tasks.
- The README links to the claude.ai steps opened with the first step hidden under the top bar.

### Added
- `tools/check_answer.py` checks that the header names the formation; new behaviour test
  `it-modulo-non-indicato`.

### Removed
- The copies of the ChatGPT and Gemini packs under the old name in `docs/guides/`.

## [2.0.0] - 2026-12-27

### Changed
- New name: the skill, its folder and the repository are now `modello-di-gioco`. The old GitHub
  address leads to the new one. An installed copy with the old name keeps working but does not
  update by itself: remove it and install this one, so that the two do not overlap.
- The skill, the README, the guides, the web page and the images now talk about the team's game
  model. The method still starts from a positional 1-4-2-3-1 and says so where a coach needs it.
- `references/sistema-4231.md` is now `references/sistema-di-gioco.md`; the packs for ChatGPT and
  Gemini are `modello-di-gioco-chatgpt.zip` and `modello-di-gioco-gemini.zip`.

### Added
- Formation in the default values: the one the coach names; if none is named, 1-4-2-3-1, stated in
  the assumptions line. The principles, the drills and the week have not changed.

## [1.6.8] - 2026-12-27

### Changed
- New subtitle of the book, in both languages: "Building, Training and Testing Your Team's
  Identity, from Amateur to Professional Football" / «Costruire, allenare e verificare l'identità
  di gioco nel calcio, dalla Terza Categoria ai professionisti». Updated in the closing line, the
  boards, the examples, the images and the demo video, the Italian copy and the ChatGPT and Gemini
  packs.
- Who the skill is for: first teams from the lowest regional divisions to the professionals, and
  youth teams. The model and the method stay the same, the week changes. No drill has changed.

## [1.6.7] - 2026-12-26

### Fixed
- The other files now follow the 1.6.6 rule on three strikers: 3-2-5 in attack against two or three
  strikers, 4+2 against three with slow centre-backs, "plus one" wherever the count is named, and the
  holding midfielder who marks the third striker does not join the counter-press.
- The 3+2 of the build-up and the 3+2 of the rest defence are told apart.
- Tactical board: with `"lang": "it"` the arrow legend is in Italian by default.

## [1.6.6] - 2026-12-26

### Changed
- Rest defence against three strikers, as in the book: the 3+2 stays, with a holding midfielder
  marking the third striker and one defender free, if the three are already marked, the nearest
  players counter-press at once and the centre-backs can match their speed. The 4+2 is for when a
  condition is missing or to defend a lead. Updated in `references/principi.md`, in the Italian copy
  and in the ChatGPT and Gemini packs.
- Example 2 (three-session week) rebuilt on the same rule.

## [1.6.5] - 2026-12-26

### Added
- Sources: the README and the top of `references/principi.md` name A. Cervera for the order of
  choices after winning the ball and for the response to a failed counter-press.

### Changed
- README: the drills the skill writes are no longer called "original". Many have forms that coaches
  have long used, so a similar one may already be published elsewhere.

## [1.6.4] - 2026-12-26

### Added
- Sources: the README ("Where the method comes from", in English and Italian) and the top of
  `references/linguaggio-comune.md` name the authors whose vocabulary the method uses:
  R. Verheijen, R. Marić and M. Lucassen, with J. Tamboer, F. Seirul·lo and J. Couto Reis.

### Changed
- README animations, demo video and social preview image: the closing line shows the new subtitle of
  the book (*The Game Model* in the English animation).

## [1.6.3] - 2026-12-26

### Fixed
- Tension day: the space is about 150 m² per player, no longer under 80, as in the book. The drill
  table, the weeks, the match-analysis module and two example answers follow it.
- 3-session week: the minutes now include changeovers, water and explanations.
- 2-session week: speed comes before duration, while the legs are fresh. The note no longer says
  that the book has no 2-session week.

### Changed
- English answers count the days from matchday (MD+2, MD-1), as in *The Game Model*; Italian
  answers keep G+2, G-1.
- One table and some sentences that were too close to the wording of the book are rewritten.

### Added
- Behaviour tests on the space of the tension block, in English and Italian.

## [1.6.2] - 2026-12-26

### Changed
- The book has a new subtitle. The closing line of every card, the example answers, the example
  boards and the checks now use it; English answers cite the English edition, *The Game Model*.
- README: the note about the free version announces the book, no longer a complete edition of the skill.

## [1.6.1] - 2026-12-24

### Added
- Guides for Gemini and ChatGPT in `docs/guides/` (English and Italian), with a three-file pack
  for ChatGPT accounts that cannot upload skills, and a version for Gemini without the tactical
  boards, because Gemini refuses skills that contain a script.
  Both guides follow a test with a free account; uploading the skill to ChatGPT is still untested.

### Changed
- Interactive board: the side without the ball no longer stands still. Its block slides with the
  ball, the closest dot goes towards the ball carrier and the dots left behind run back. No arrows
  or labels are added, existing JSON boards need no change, and `"react": false` switches it off.

## [1.6.0] - 2026-12-19

### Added
- README: a note that this is the free version, with a complete edition planned
  alongside the book, and a Substack link to be notified.
- Install from claude.ai (web and desktop app) with the skill-only zip of each release.
- One-line install with `npx skills add Boss19811/modello-di-gioco-4231`, and a Claude Code
  plugin marketplace (`.claude-plugin/`).
- Paths for Codex, Gemini CLI, OpenCode and Amp in the installation table.
- Drill cards: an **Equipment** line and a **With 2 fewer / 2 more** line (Italian: «Materiale»,
  «Con 2 in meno / 2 in più»).
- Optional team file (`assets/squadra.md`): the skill reads `squadra.md` or `team.md` and asks
  fewer questions.
- Generic season map (`references/mappa-stagione.md`), an adaptation of the skill.
- Privacy, minors and health rules in the skill and in the README.
- "Where the method comes from" section in the README.
- Behaviour tests in `evals/` for `claude plugin eval`, and `tools/check_answer.py`, which
  checks a saved answer against the skill's rules. `check_repo.py` now also checks the example
  answers, the plugin files and this changelog.
- Release workflow: pushing a `v*` tag builds the skill-only zip and publishes a GitHub release.
- CONTRIBUTING, issue templates, social preview image, short demo video.

### Changed
- Themed matches describe the next opponent's shape and rules of one side, never who plays as
  the opponent (examples updated).

## [1.5.0] - 2026-12-19

### Added
- Match analysis and opponent adaptation (`references/analisi-partita-e-avversario.md`): a
  compact two-line input, symptom → solution → day table, corrective week, counter-moves,
  absences and rotation.
- Interactive board: touch dragging on tablets and phones, bib colour selector for each team,
  Undo button.

## [1.4.0] - 2026-12-18

### Added
- Interactive board: "one step" and Print buttons; `--sheet` writes one printable page with all
  the boards; several files and globs in one run; title-length check.
- Animated boards at the top of the README (English and Italian).

### Changed
- Neutral colour names in board legends; wording on original drills, goalkeepers without a
  goalkeeper coach and the game-plan walk-through.

## [1.3.2] - 2026-12-18

### Added
- Geometric checks of every board (overlaps, covered numbers, hidden arrowheads, runs that move
  nobody, player counts) with `--check` and `--strict`.
- `tools/check_repo.py` and the GitHub workflow that runs it at every push.

## [1.3.1] - 2026-12-18

### Added
- Animated runs and dribbles on drill boards (unlabelled dots, at most three).

## [1.3.0] - 2026-12-17

### Added
- Tactical board: `scripts/lavagna.py` writes a static SVG and an interactive HTML board.

## [1.2.0] - 2026-12-17

### Changed
- External review applied: block formats, closing-line reminders, filled-in example card,
  minutes sums, odd numbers, assumed category, role codes never in drill card fields.

## [1.1.0] - 2026-12-15

### Added
- Professional teams: 5-session week with the Wednesday double session.

## [1.0.0] - 2026-12-15

- First release: skill, references, Italian reading copy, bilingual README, CC BY-NC-ND 4.0.

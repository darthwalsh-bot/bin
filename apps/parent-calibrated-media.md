#ai-slop

# Parent-calibrated media: my catalog, my guardrails, my kid

Written 2026-12-13, after YouTube Music's Ask Music (Gemini) ranked a 95-song NF
playlist by profanity and then by age recommendation. This note is the shared
idea underneath several projects, so the next slop app / AI skill in this vein
doesn't re-derive it. When a theme below gets its own app, split it out and
link back here.

Instances so far:

- [[kid-movies.PLAN]] — calibrate from known movies, filter a catalog
- [screen-scene](https://github.com/darthwalsh/screen-scene) — that plan as a
  repo; [PR #1](https://github.com/darthwalsh/screen-scene/pull/1) (draft,
  2026-09-23) is editorial scores + rubric, no app yet
- Music filtering (this note) — filter my own playlist for co-listening
- [[youtube.kids]] — approve-content-yourself containment

Where things live: broad ideas and comparisons go in bin `apps/` (here).
Throwaway HTML code goes in the slop repo, not bin. A project with its own
users/domain/editorial data (screen-scene's scores) keeps its own repo.

## The common problem

Ratings answer the wrong question. An explicit/clean flag or a PG label says
what an *average* kid can handle, one title at a time, on dimensions the
platform chose. The parent's question is comparative, personal, and
multi-dimensional:

> As a dad, I want to listen to my favorite songs around my N-year-old kid.
> I want to be in charge of guardrails. Then filter out good/bad.

Same shape for movies: not "is this PG?" but "my kid handled *Luca*, fell
apart at *Finding Nemo* — what else is under that line, on the dimensions I
care about?"

## Common themes

1. **Parent owns the threshold, platform owns nothing.** Age brackets
   (YouTube Kids 5–8, Common Sense "age 7+") are population averages.
   The product is letting a parent locate *their* kid's line, and *their
   family's* weights — e.g. swearing tuned up, sad tuned down — without
   raising everything else.
2. **Dimensions, not a score.** Scary ≠ violence ≠ heavy ≠ language ≠ crude
   (screen-scene's five, 0–5). For music: language ≠ themes. NF is the proof:
   almost no profanity ("hell" a few times, no "damn"), but *Hate Myself* is
   suicidal ideation and *How Could You Leave Us* is parental overdose.
   A single max() is an OK uncalibrated sort and a bad filter — *Up* and
   *Toy Story 3* both max to 5 for opposite reasons.
3. **Calibration anchors beat surveys.** 2–4 known items marked "fine" /
   "too much" infer per-dimension thresholds better than a values quiz.
   Scores describe what's *in* the work; thresholds are the parent's job.
4. **The catalog is personal.** My 95-song playlist, the movies my kid
   already saw. No database rates *that set as a set*, and per-title lookup
   across 95 songs is the friction that kills manual review.
5. **"That one scene / that one line" is the unit of regret.** The barracuda
   opening, the incinerator, one word repeated at daycare. Surface the peak
   moment and cite it, don't average it away.
6. **LLMs collapsed the classification cost.** Ask Music found the dark
   themes unprompted and ranked them sensibly. What used to need editorial
   scores (CSM, Kids-In-Mind — neither copyable, no hobbyist API) is now a
   prompt. Accuracy is still the open risk: ordering looks right, absolute
   ages (MOTTO 10+, Hate Myself 15+) are uncalibrated.
7. **Output is a filtered set, not a review.** Hide/remove/copy-playlist.
   A review site with sliders is the weaker version of the same idea.

## Where strategy and goals differ

|  | Movies (screen-scene) | Music (Ask Music / Frankenstein) | YouTube Kids |
|---|---|---|---|
| Job | Discover what's safe next | Keep listening to *my* favorites | Contain a kid alone with a device |
| Catalog | Unknown, curated ~50, two cohorts | Known, mine, 95 songs | Platform's, age-bracketed |
| Who's present | Parent choosing | Dad co-listening (car) | Kid solo, parent steps away |
| Guardrail | Inferred from anchor films | Word cut point + theme thresholds | Allowlist, search off |
| Score source | Original editorial judgment, gold set of 5 first | LLM over lyrics, spot-checked | Platform / parent approval |
| Strategy | Build the calibration product; data is the moat | Prompt first, app only if prompt isn't enough | Use the platform's containment as-is |
| Failure mode | Wrong score → traumatized kid at minute 5 | One word repeated at daycare; dark theme under clean flag | Tap-tap to something weird |

The movie version must *build* scores because no LLM sits inside the movie
catalog with my kid's history. The music version may not need an app at all:
Gemini already sits inside the playlist and can act on it ("Remove MOTTO"
was a suggested chip). Different goal, different strategy — don't merge them
just because the themes match.

## Music v1: word list with a cut point, as a prompt

Don't paste a taxonomy into Gemini. Generate the sorted list once, pick the
line, then prompt with only the few words around it:

1. Ask an LLM (e.g. Grok): "Use your judgement for [ethnic slurs / profanity /
   blasphemy], rate and sort them by acceptability, then present the list
   with a cut point where you think a 4-year-old is."
2. Move the cut point to where *I* think it is. That edit is the guardrail.
3. Prompt Ask Music with the boundary, not the whole list, e.g.:
   "In this playlist, flag any song with words at or above [X, Y] on my
   scale. [A, B] and milder are fine. Cite the exact line, include featured
   artists, then offer to make a copy without the flagged songs."

Why this shape: the ranking is LLM judgement (cheap, arguable), the cut is
mine (the actual values decision), and enforcement over a known playlist is
near-deterministic for words. Featured artists are the loophole — NF doesn't
swear, Tech N9ne might.

## Music v2: calibrate dark themes

The surprise on 2026-12-13 was how easy theme-finding was: suicide,
overdose, grief, hell-as-metaphor, all surfaced and ranked without being
asked. So v2 is calibration, not detection:

- Score language and themes **separately**; never let clean words launder a
  heavy theme, or a heavy theme ban a clean song by accident.
- Anchor it like the movies: two songs fine, one too much, "we weight
  swearing higher than sad" — then check whether the ages move sensibly.
- Treat the age number as an output to argue with, not a fact. Ask for the
  cited line behind every flag so a wrong call is cheap to spot.
- Re-run when the playlist changes. Ask Music has no persistent guardrail:
  new songs, autoplay, and fresh sessions aren't covered unless re-prompted.

## What exists today (researched 2026-12-13)

Nobody shipping does the whole story: my playlist → my word cut point → my
theme thresholds → filtered playlist out, enforced at playback. Three shapes
exist, each missing a piece:

**Platforms: binary flag, age catalog, or manual list — mostly on the kid's
account, not a "kid in the car" mode on dad's.**

- YouTube Music Restricted Mode skips Explicit-marked songs; labels mark
  them "based on their own guidelines," so the threshold is the label's.
  Supervised accounts pick Explore / Explore More / Most of YouTube.
  Ask Music (Premium, rolling out Nov 2026) is the only surface that applies
  parent-defined words/themes to a personal playlist — conversationally,
  with no persistent enforcement.
  <https://support.google.com/youtube/answer/174084> ·
  <https://9to5google.com/2026/11/18/youtube-music-ask-gemini-2/>
- YouTube Kids "Approve content yourself": kid watches only approved
  videos/channels, search off. A parent can share individual videos in, but
  there's no import of a YouTube Music playlist as a playlist — hand-approve
  track by track, in a kids' video app. <https://support.google.com/youtubekids/answer/7554914>
- Spotify is closest: explicit filter (grayed out, auto-skipped, clean
  versions found manually, no auto-swap); managed accounts block
  explicit-labeled tracks in shared playlists at playback, plus manual
  per-song/artist blocks. Spotify Kids shares your playlists in with *no*
  filtering — explicit songs play. <https://support.spotify.com/uk/article/managed-accounts/>
- Apple Music / Amazon / Tidal / Deezer: same binary explicit toggle or
  kid catalog. Amazon Kids on Echo auto-filters explicit per device;
  unflagged mature themes still play.

**Cleaners: free, Spotify-only, E-flag only.** Cleanify, AutoSort
(open-source, synced clean playlist), NoBadWordsPlaylists, Playlistation
(freemium) all read the label's mark and never the lyrics — so a clean-flagged
song about overdose sails through, and damn/hell/g-d distinctions don't
exist. E-flag filtering alone is worth $0. Platform risk: since Feb 2026
Spotify dev-mode apps need Premium, cap at 5 users, and read only
user-created playlists; YouTube Music has no official API (`ytmusicapi` is
unofficial, cookie-auth).

**Theme checkers: per-song, no playlist in/out.** LyricsRay (free, AI,
multi-dimension + age per song), Plugged In (per-album editorial, Christian
framing), Safe Song 360 (dance studios, $49/mo — proof theme vetting charges
real money, B2B). KidSafeTube is closest to the full story — 8 categories,
per-child thresholds, saves kept songs as a YouTube playlist — but
waitlist/pre-launch, YouTube-only, $5–24.50/mo listed. <https://kidsafetube.ai/>

**Real-time muters: keep the song, silence the word.** Verso: Clean Music AI
silences profanity/slurs/blasphemy in your own library, per-category toggles,
$39.99/yr, ~1.3K ratings — the strongest willingness-to-pay signal, including
"I care more about not hearing deity's name… clean versions don't filter
that." VidAngel/ClearPlay are video-only. Nofanity (2021) is abandoned.

**Lyrics data:** LRCLIB is free, no key, plain + synced lyrics — scan it
yourself; crowdsourced/unlicensed, fine for personal/OSS, shaky commercial.
Musixmatch is licensed but $49/mo+ with a binary explicit flag. Genius API
has no full lyrics.

## Market speculation: would a Frankenstein app have users?

Yes, but a segment, not "parents." The r/daddit split is the market
structure: a large camp does transparency talks and doesn't shield; a large
camp is satisfied by the explicit toggle + a hand-built family playlist; the
wedge is the middle-strict group who refuse kids' music, have thresholds
finer than the E flag (blasphemy, slurs, once-vs-repeated, dark themes in
clean songs), and co-listen in the car. Co-listening is mass behavior
(Spotify: more than half of users share listening with their children), and
Verso proves the wedge pays $40/yr.

- As a free slop tool: plausible hundreds–thousands of happy users.
- As a paid standalone: hard. Verso's real-time silencing is a stronger
  product than filtering; KidSafeTube is aiming at the same cell; incumbents
  are absorbing the simple version (Spotify "Clean Mode" idea, Ask Music).
- Churn is by design: the age window per family is a few years. Teachers,
  coaches, youth groups, and babysitters may retain better than dads.
- The defensible niche is exactly the v1→v2 split: parent-set word cut
  point first (deterministic, LRCLIB-scannable), calibrated theme
  thresholds second. Not playlist cleaning — that's commoditized.

Frankenstein sketch, if the prompt version stops being enough: playlist in
(YTM via `ytmusicapi`, Spotify bring-your-own-key) → LRCLIB lyrics → word
scan against my cut point → LLM theme score with anchors → review list with
cited lines → filtered copy out. Every piece exists; the guardrail UX is the
product.

## Open questions

- Does Ask Music actually remove/create playlists reliably, or only suggest?
- How wrong is "never uses damn" across 95 songs including features?
  One verification pass with cited lines would tell.
- Is the age number stable across re-prompts, or does it drift?
- If more instances appear (podcasts? audiobooks? games?), split themes
  into their own notes and keep this as the index.

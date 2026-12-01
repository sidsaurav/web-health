# Keyword Research — Round 2 Run Plan

> **How to use this file:** open Claude Code in this repository on a machine/session where the **OpenSEO** connector is connected, then say:
> **"Run the plan in KEYWORD-RESEARCH-ROUND2-PLAN.md."**
> Everything needed is in this file. Round 1 results are in `niche-research-full.md` (don't re-research those winners).

---

## 0. Instructions for the orchestrating agent

1. Load the OpenSEO tools with ToolSearch (`OpenSEO keyword`), then call `list_projects` and use the project named **"Micro-Tools Niche Research"** (US market, location 2840, `en`). If it doesn't exist, create it with that name and US defaults.
2. The user has authorised roughly **7,000–8,000 OpenSEO credits** for this round. Don't waste credits on off-topic lookups.
3. Run the 10 category agents (§4) **and** the competitor-mining agent (§5) in parallel, one subagent each, each given the brief in §7 plus its own task block. Run the carry-over check (§6) yourself.
4. Combine the results into `niche-research-round2.md` (§8), save keyword clusters in OpenSEO (§7 step 7), commit and push.
5. In the final chat message, present the **Top 10 Overall Ranked Master Table** (§8).

---

## 1. Goal

Find low-competition, high-intent **browser tools Google does not answer itself on the results page**. They must be buildable as fast, 100% client-side Astro static sites (zero backend/API costs; a tiny free backend is acceptable) and monetised with Google AdSense on US traffic.

The key difference from round 1 is to **skip anything Google serves directly in search** (calculators, timers, converters …). Target tools where the user brings their own input or leaves with an output that Google can't provide: they upload a file, use their camera, sensors or screen, enter their own letters/names/data, or take away a printout, image or file.

---

## 2. Filters (apply to every candidate)

**Kept from round 1**
- US monthly search volume **1,000–50,000**
- Keyword difficulty **KD < 20** (KD null = unknown → keep but flag)
- Buildable client-side: JS, Canvas, WebAudio, WebAssembly (e.g. ffmpeg.wasm, pdf-lib, pdf.js), browser APIs (camera, sensors, File API). No paid APIs.

**New in round 2**
1. **Google-served check (reject):** page 1 shows a Google widget, answer box or built-in tool for the query. Known Google-served tools:
   - every calculator (incl. loan, mortgage, BMI, tip, percentage)
   - unit and currency converters
   - timers, stopwatches, countdowns, "days until"
   - metronome, tuner, color picker
   - random number generator, coin flip, dice roller, spinner
   - translate, dictionary/definitions, thesaurus
   - weather, time in/time zones, sunrise/sunset
   - flight status, sports scores, stock quotes
   - internet speed test, "what's my IP"
   - breathing exercise, Emoji Kitchen, function graphing, solving equations
   - Google's built-in games: solitaire, minesweeper, snake, tic-tac-toe, Pac-Man, the dinosaur game
   Use the SERP feature types returned by `get_serp_results` (answer box, knowledge graph, calculator/converter-style widgets, etc.) plus this list.
2. **Intent check (reject):** page 1 is mostly YouTube/Spotify/stock-media/sound-effect download results, meaning people want to *watch, listen to or download content*, not use a tool. This is what sank "432 hz", "brown noise" and "high pitch sound" in round 1.
3. **AI-answer check (deprioritise):** questions an AI Overview fully answers in text (e.g. "how many pages is 1000 words"). Prefer queries that need an interaction or produce an artifact.
4. **Artifact/interaction bonus:** prefer keywords where the user uploads, records, prints or downloads something.
5. **Safety (reject):** "fake" document generators (fake receipt/ID/text/tweet/doctor's note), impersonation, and AdSense-restricted topics (weapons, adult, gambling, drugs).
6. **Seasonality:** it's December. For seasonal terms (e.g. Secret Santa, printable calendars, Christmas word searches), use monthly trend data and judge them by the **12-month average**, not the current peak.

**High-Opportunity flag (same as round 1):** at least 2 of these are true:
- (a) Reddit/Quora/forum thread on page 1
- (b) top tool pages are dated or have weak backlink profiles (measure with `get_backlinks_overview` on 2–3 top-5 tool domains)
- (c) no exact-match `.com` in the top 3

---

## 3. What's already covered (don't redo)

Round 1 winners and specs:
- Sound test hub → `SOUND-TEST-SITE-BUILD-SPEC.md`
- Fee calculators → `FEE-CALCULATOR-SITE-BUILD-SPEC.md`
- Dead pixel/screen tests, heic→png converter matrix, tap tempo, board foot, Discord timestamp, TikTok safe zone, JSON↔CSV → `niche-research-full.md`

Avoid re-researching these clusters.

---

## 4. Category agents (10) — seeds

Each agent runs `research_keywords` on its 6 seeds (2 calls), plus 2–4 broader or adjacent seeds of its own choosing if the seeds come back thin.

| # | Category (OpenSEO tag) | Why Google can't serve it | Seeds |
|---|---|---|---|
| 1 | Craft pattern makers (`r2-craft-patterns`) | Turns your photo into a chart you stitch or build | cross stitch pattern maker · pixel art maker · perler bead pattern · knitting chart maker · crochet graph generator · photo to mosaic |
| 2 | Printables & worksheets (`r2-printables`) | Produces a PDF you print | graph paper printable · word search maker · bingo card generator · worksheet generator · handwriting practice sheets · printable calendar |
| 3 | Photo-to-spec tools (`r2-photo-spec`) | Crops/resizes your photo to an official spec | passport photo maker · id photo online · visa photo · resize photo for print · add border to photo · photo print layout |
| 4 | Word & puzzle solvers (`r2-word-solvers`) | Needs your letters or board | word unscrambler · wordle solver · anagram solver · scrabble word finder · sudoku solver · crossword solver |
| 5 | Music tools, no tuner/metronome (`r2-music-tools`) | Interactive instrument, diagram or audio | virtual piano · chord transposer · guitar chord chart · drum machine online · piano chords · sheet music maker |
| 6 | Private PDF tools (`r2-pdf-tools`) | Works on your own file in the browser | remove pages from pdf · add page numbers to pdf · sign pdf online · pdf to image · watermark pdf · booklet maker |
| 7 | Audio & video editing (`r2-av-editing`) | Works on your own media (ffmpeg.wasm/WebAudio) | mp3 cutter · audio joiner · video trimmer · change audio speed · subtitle editor · audiogram maker |
| 8 | Group & event organisers (`r2-organizers`) | Produces brackets, draws and charts | tournament bracket maker · round robin generator · secret santa generator · random team generator · seating chart maker · chore chart maker |
| 9 | Phone camera & sensor tools (`r2-device-tools`) | Uses your device's camera, sensors or screen | bubble level · online compass · online mirror · magnifying glass online · document scanner online · camera test |
| 10 | Text & design generators (`r2-design-generators`) | Produces an image or file | signature generator · text to handwriting · word cloud generator · venn diagram maker · ascii art generator · svg pattern generator |

Category notes for the agents:
- **#2 Printables:** strong programmatic potential (paper sizes, grid sizes, themes, grade levels). Check whether Canva/Teachers Pay Teachers dominate the results.
- **#3 Photo-to-spec:** programmatic by country/document ("passport photo size {country}", "{country} visa photo"). Check whether competitors are paid apps.
- **#4 Word solvers:** a huge long tail ("5 letter words ending in …", "words with q no u"). Check incumbent strength (e.g. WordFinder, Merriam-Webster). A word list of a few MB can be loaded client-side.
- **#6 PDF:** iLovePDF/Smallpdf/Adobe own the head terms. Look for long-tail gaps and the "private, no upload" angle.
- **#8 Organisers:** "secret santa" is at its seasonal peak now, so apply the seasonality rule.
- **#10:** avoid any "fake …" generators (safety rule).

---

## 5. Competitor-mining agent — discover seeds from what already ranks

Run `get_ranked_keywords` on each domain with `maxRank: 20`, `minSearchVolume: 1000`, `limit: 100`, sorted by search volume (scope `domain`):

`ezgif.com` · `pinetools.com` · `10015.io` · `pdf24.org` · `stitchfiddle.com` · `printablepaper.net` · `unscramblex.com` · `virtualpiano.net` · `persofoto.com` · `brackethq.com`

Then:
1. Pool all keywords and remove brand/navigational terms (e.g. "ezgif").
2. Apply §2's filters.
3. Classify the survivors into §4's categories, or into new ones if there's a cluster that the seeds missed.
4. Run `get_keyword_metrics` on the survivors to get KD/CPC/trends.

Deliver a ranked list of the 20–40 best keywords found by mining, each marked "NEW" if no category agent would have found it. Write it to `round2/mining.md`. If a domain returns nothing useful, say so and move on. Budget about 1,500–3,000 credits.

---

## 6. Carry-over check (orchestrator does this directly)

These were strong in round 1 but not picked, and none is a calculator. For each, run one `get_serp_results` call (all 7 in one batch) to apply the Google-served and intent checks, plus backlinks for the top tool domain if it looks weak:

| Keyword | Vol | KD | CPC |
|---|---|---|---|
| touch screen test | 5,400 | 0 | $7.52 |
| image splitter | 14,800 | 5 | $2.66 |
| printer test page | 27,100 | 0 | — ("print a test page" $4.93) |
| pitch detector | 12,100 | 0 | $1.86 |
| svg viewer | 6,600 | 11 | $7.88 |
| uuid generator | 18,100 | 15 | $10.20 |
| markdown to html | 1,900 | 6 | $39.00 |

Include them in the final ranking alongside the new finds.

---

## 7. Brief for each category agent (copy this into each subagent prompt)

```
GOAL: Find low-competition, high-intent browser tools that Google does NOT answer itself on the results page,
buildable as 100% client-side Astro static sites (JS, Canvas, WebAudio, WebAssembly, browser APIs; a tiny free
backend is OK, NO paid external APIs), monetised with AdSense on US traffic.

OpenSEO: load tools via ToolSearch "select:mcp__OpenSEO__research_keywords,mcp__OpenSEO__get_keyword_metrics,
mcp__OpenSEO__get_serp_results,mcp__OpenSEO__get_backlinks_overview,mcp__OpenSEO__save_keywords,mcp__OpenSEO__list_projects".
Use the project named "Micro-Tools Niche Research" (US, en) — projectId from list_projects.

FILTERS: US volume 1,000–50,000; KD < 20 (null = flag); client-side feasible.
REJECT: Google-served queries (calculators, converters, timers, metronome, tuner, color picker, random/coin/dice/
spinner, translate, dictionary, weather, time zones, speed test, IP, built-in games, equation solving/graphing);
pages 1 dominated by YouTube/Spotify/stock media (content intent, not tool intent); "fake document" generators and
AdSense-restricted topics. DEPRIORITISE questions an AI Overview fully answers in text.
SEASONALITY: it's December — for seasonal terms use includeMonthlyTrends and judge by the 12-month average.

PROCEDURE
1. research_keywords on your 6 seeds (2 calls of ≤5 seeds); expansions are noisy — ignore off-topic rows. If thin,
   add 2–4 broader seeds of your own.
2. ONE big get_keyword_metrics call (includeMonthlyTrends:true only if seasonal, else false) on 100–300 curated
   on-topic candidates incl. variants you think of (sizes, platforms, formats, "online", "free", "printable", "maker").
3. Filter → qualifying candidates; keep near-misses (vol 500–999 or KD 20–29) separately.
4. get_serp_results (one call) for your top 4 candidates (+1–2 alternates if a pick looks brand-dominated).
   For each: Google-served? (widget/answer box/known list) · intent check (videos/music/stock?) · AI Overview?
   · criteria (a) forum on p1 (b) weak/dated top tools — use get_backlinks_overview on 2–3 tool domains in the top 5
   (≤ 8 lookups) (c) no exact-match .com in top 3. Flag HIGH-OPPORTUNITY if ≥ 2 of (a)(b)(c) AND not
   Google-served AND tool intent. State clearly what is measured vs inferred.
5. For your best 2: programmatic sub-page plan (10–30 concrete slugs, validate volumes with get_keyword_metrics),
   5–8 secondary keywords (vol/KD/CPC), 5–8 FAQ questions (mark source: keyword data / SERP / editorial),
   build stack (which browser APIs/libraries), monetisation notes (CPC, session length, repeat use).
6. Note any Google-served or intent rejections you made (keyword → reason) — this is useful evidence.
7. save_keywords for each of your best 2 clusters (primary + secondaries + validated sub-page keywords) with metrics
   copied from tool rows and tags ["<your category tag>", "cluster-<slug-of-primary>", "r2-top-pick"].
8. Do NOT touch the git repo except writing your section file: round2/<category tag>.md

SECTION FILE TEMPLATE
## <Category name>
### 1. Seed metrics (table: seed, vol, KD, CPC, intent, note)
### 2. Qualifying candidates (table: keyword, vol, KD, CPC, intent, client-side build approach)
### 3. Near misses & rejections (incl. Google-served / intent rejections with reasons)
### 4. Live SERP check (per keyword: compact top-10 list, Google-served?, intent, AI Overview?, (a)(b)(c) with
       evidence, backlink numbers, verdict HIGH-OPPORTUNITY / Moderate / Avoid)
### 5. Top 2 opportunities (primary + metrics, competitor gap, build stack, sub-page plan with volumes,
       secondary keywords, FAQs, monetisation)
### 6. Category verdict (2–4 sentences)

RETURN (≤ 700 words): path of section file; table of SERP-checked keywords (kw | vol | KD | CPC | Google-served? |
intent ok? | (a)(b)(c) | verdict | one-line gap); best 2 with sub-page angle and count; credits used; what you
couldn't verify. Budget ≈ 1,000–1,500 credits.
```

---

## 8. Deliverables

1. **`niche-research-round2.md`** (repo root):
   - Executive summary.
   - **Top 10 Overall Ranked Master Table**, with columns:
     - Rank & category
     - Primary keyword & US monthly volume
     - KD & estimated CPC
     - Competitor gap (why we can outrank page 1)
     - Programmatic sub-page angle
     - 2–3 available, brandable `.com` domain ideas
   - Honourable mentions, Google-served/intent rejections list (evidence for future rounds), method & caveats, the saved-cluster index, then all 10 category sections + the mining section + the carry-over results.
2. **Domain ideas:** check availability via Verisign RDAP (`curl -s -o /dev/null -w '%{http_code}' https://rdap.verisign.com/com/v1/domain/<name>.com` → 404 = unregistered, 200 = taken). Only list unregistered ones, and say the check date.
3. **OpenSEO:** clusters saved with `r2-*` tags (≈ 20 clusters).
4. Commit and push to the current working branch; final chat message = Top 10 table + short summary + credits used + anything unverified.

---

## 9. Credit estimate

| Step | Credits |
|---|---|
| 60 seed expansions (+ some extra seeds) | ≈ 3,300–3,800 |
| Competitor mining (10 domains) | ≈ 1,500–3,000 |
| Metrics calls | small (≈ 100–300) |
| ~45 SERPs (40 + 7 carry-overs) + ~30 backlink lookups | ≈ 1,700 |
| **Total** | **≈ 7,000–8,000** |

# Provenance audit + rewrite spec for README.md

Written 2026-08-09 at the end of a long session. **Do not push README.md until this file is worked
through.** One error has already been found by reading (Angular, not React Native), which means the rest
should be assumed unchecked rather than assumed fine.

---

## Part 1: where every claim came from

Three tiers. Only tier A is safe to publish as-is.

### A. Verified against source THIS session

| Claim | How it was checked |
|---|---|
| Trading bot: parses instrument / direction / entry zone / SL / multiple TPs from free-form multilingual Telegram messages | Read `/home/claude/go-global-AI-trading/README.md` directly |
| Trading bot: 1% risk per trade regardless of SL distance; validation layer before execution | Same file, including the worked lot-size table |
| Trading bot: virtual clock, fake MT5 server, fault injection | File listing of `/home/claude/trading-test-forge` (`virtual_clock.py`, `fake_mt5_server.py`, `test_fail_injection.py`) |
| Telegram messages are multilingual | `live_messages.jsonl` contains English and Arabic in one message |
| No MongoDB or Redis anywhere in the stack | Scanned every non-node_modules `package.json` and `requirements.txt`; zero hits |
| `zanmocnik.com` apex returns 200, `www.` returns 522 | `curl` today |
| WhatsApp service is FastAPI + Playwright, not Node | `requirements.txt` |
| 319 JS/TS files in the WhatsApp service | `find`, excluding node_modules |

**Note that the last two contradict the dossier**, which lists FastAPI as a Tier 3 gap while he is in fact
running it in production. The dossier is out of date in his favour there.

### B. From `06-skills-dossier.md`, NOT re-checked

Everything below is a dossier claim. The dossier is itself a secondary source, and it is now **proven to
contain at least one error**, so none of this should ship unverified.

- InstantInvoice: 84s to 22s, ~90 hours/month, 11 agents, the four operators
- InstantInvoice: 121,000 lines of C#, 1,777 files, 252 Razor views, 265 test files
- FairReplay: **"roughly 90% of the viewer"** — softest number on the page, hardest to defend if probed
- FairReplay: ran live at judo world championships in Serbia and Hungary, shown at IBC 2023
- IJF: data-comparison algorithm cut hours to seconds
- Logistics CRM: **WAS WRONG.** Dossier says React Native; Zan says Angular, mobile plus front and back
  end. **Fix `06-skills-dossier.md` line ~103, it is the origin of the error.**
- Entire "Stack, honestly" section, including the tier boundaries
- "Sold telecom door to door" — dossier itself flags this as appearing in no dated document

### C. From the memory index only, never opened

Weakest tier. Written from one-line summaries, so wording may be imprecise even where the substance holds.

- Dinstar: `algorithm="MD5"` rejected by .NET and curl, accepted by Python; gateway on its own subnet
- Gated PR merger behaviour
- GURS: city/postcode in the query returns zero hits; 37 rows alphabetical so city must filter client-side
- Session replay: rrweb, record-to-replay verified
- Cold email: eight inboxes, warmup-pool filtering, reply-triggered halt; CF real-IP and bot filtering
- Speech: Speechmatics realtime STT, Edge TTS with EN/SL auto-detect
- Corpus: 5,772 scenarios; 20 units per call ~9x cheaper than agent-per-unit
- EU arbitrage: 7.6% EU spread, +20% Serbian median, 35-40% break-even, ~43% name-match false positives
- Calendar: 89-second median poll, gaps explained by a sleeping machine
- ~15 always-on services

**Method for clearing tier C:** each memory file names its evidence. Open the file, follow it to the code
or the measurement, confirm the number, then promote to tier A or correct it.

---

## Part 2: the structure each project needs

Zan's framing, and it is the right one: **the reader arrives with zero context and gets one pass.** The
page has to leave them with an accurate picture, not an impressive one.

Every project entry gets the same four parts, in this order.

### 1. One line, plain
What it is, for someone non-technical. No stack names.
> A quoting tool for telecom salespeople.

### 2. The problem, with a concrete example
A specific scene, not an abstraction. This is what makes it real to a stranger.
> A salesperson sits with a customer who wants to compare four operators. They open a spreadsheet, copy
> tariffs by hand, and take about a minute and a half per quote. Sometimes they copy the wrong row and the
> customer gets a price that doesn't exist.

### 3. What I did and what changed
The action, then the measurable outcome. Numbers here, and only numbers that survive Part 1.
> Rebuilt the flow around what actually slowed them down, which I found by selling on the floor myself.
> Quote time went from 84 seconds to 22. The team gets back about 90 hours a month.

### 4. Technical detail
For the engineer reading. Architecture, hard problems, real constraints. This is where the stack, the
scale and the interesting bug go.
> ASP.NET Core and Blazor, EF Core over MySQL, deployed through GitHub Actions. Around 121,000 lines of C#
> across 1,777 files. Tariff comparison resolves against the regulator's data so pricing stays correct when
> operators change their lists.

**Why both registers:** a recruiter or founder reads parts 1 to 3 and understands the value. An engineer
skips to part 4. Writing only part 4 loses the first reader; writing only parts 1 to 3 loses credibility
with the second.

**Rules that apply throughout**
- No claim that isn't tier A by the time it ships.
- Where a number is soft, say so plainly ("roughly", "about") or drop it. A hedge costs less than a figure
  that collapses in an interview.
- Keep the voice from the Slovenian applications: uneven paragraphs, plain verbs, no em-dashes, no
  "not just X but Y", no rule-of-three padding.
- The "Things I measured, then killed" section is the most distinctive part of the page. Its claims need
  the strictest verification, because being wrong there destroys the exact quality it demonstrates.

---

## Part 3: order of work for the next session

1. Fix `06-skills-dossier.md`: Angular, not React Native.
2. Fix the same claim on the live mojedelo profile, in the Datastat description and the CRM project entry.
3. Clear tier B: open CalculatorPlatform and confirm the line/file counts and the 84/22/90 figures. Pin
   down what "90% of the viewer" on FairReplay actually means before it stays on the page.
4. Clear tier C by following each memory file to its evidence.
5. Rewrite all six projects into the four-part structure above.
6. Only then push, and split into per-project repos.

# Žan Močnik

Full-stack engineer in Ljubljana. C#/.NET underneath, agents on top.

I started writing production code at 15, while still in secondary school, and stayed almost five years at
Datastat before going out on my own in March 2025. I'm 22.

Most of what I've built is private: client code, or my own product. So this page is the index. What I
built, what it actually did, and where you can watch it running.

---

## Shipped

### InstantInvoice / CalculatorPlatform
Compare-and-quote platform for telecom brokers. Founder and only engineer.

It started as one broker's internal tool. The floor was quoting Telekom Slovenije, Telemach, T2 and A1
tariffs by hand out of spreadsheets, around 84 seconds a quote and often wrong. I sat on that floor and
sold the product myself, which is how I found out what was actually slowing people down instead of
guessing. Quote time is now 22 seconds, which gives the team back roughly 90 hours a month. Eleven agents
use it every day.

Then I generalised the one-customer build into a product any broker can buy. That move matters more to me
than the code.

About 121,000 lines of C# across 1,777 files, 252 Razor views, 265 test files.
ASP.NET Core, Blazor, EF Core, MySQL, deployed through GitHub Actions.

Live: [tryinstantinvoice.com](https://tryinstantinvoice.com)

### FairReplay
Video replay for referee decisions in live sport. I hand-built roughly 90% of the viewer.

Synchronised multi-camera playback in real time, frame-accurate, with no tolerance for lag because a
referee is deciding mid-match. It ran live at the judo world championships in Serbia and Hungary, and was
shown at IBC 2023 in Amsterdam.

.NET, WPF, Avalonia, SQLite.

Live: [fairreplay.com](https://www.fairreplay.com)

### International Judo Federation
Match administration for the world governing body of judo. The core of it was a data-comparison algorithm
that cut hours of manual checking down to seconds. Full stack, from the data model through the API to the
interface.

ASP.NET Core, Blazor, EF Core, MySQL.

Live: [ijf.org](https://www.ijf.org)

### mobi-tel.si
Public site that compares Slovenian mobile plans. Design, build and deploy are mine.

The data isn't hand-maintained. It runs off the regulator's (AKOS) data plus cached pricing from my own
platform, so the comparison stays correct when operators change their price lists.

Live: [mobi-tel.si](https://www.mobi-tel.si)

### Logistics CRM
Mobile app and backend for a haulage company: fleet management, driver tracking, job dispatch. Database
through REST API through to the app.

React Native.

### Telegram to MT5 signal bridge
Reads trading signals out of a Telegram channel and turns them into structured orders on MetaTrader 5.

The interesting part isn't the trading, it's the messy input. Messages are hand-written, multilingual and
have no fixed shape. The parser pulls out instrument, direction, entry zone, stop-loss and multiple
targets, and it tracks follow-up messages that close or modify positions already open.

Position size is deterministic: every trade risks exactly 1% of the account regardless of stop distance. A
validation layer runs before anything executes.

For testing I built a separate harness with a virtual clock, a fake MT5 server and fault injection, so
time-dependent logic can be checked without a live market and without waiting on real time.

Python, MetaTrader5 API, Telegram API.

---

## Smaller pieces, still real

**SMS gateway integration.** A Dinstar GSM gateway needed HTTP digest auth. The device quotes the value in
`algorithm="MD5"`, which .NET's handler and curl both reject as malformed, so neither would authenticate
against it. Python's request layer accepts it. I hand-rolled the digest flow rather than swapping the
hardware. The gateway also sat on its own subnet, invisible to a normal LAN scan, which is why it took a
while to find at all.

**Gated PR merger.** A skill that merges pull requests only when the PR is still open, GitHub says it's
mergeable, and a fresh test-merge onto the base branch builds green. It can be scheduled for off-hours,
and it reports the outcome on Telegram either way. Written because a green deploy badge doesn't mean the
merge is safe.

**Address geocoding against Slovenian registries.** Coverage lookups resolved against AKOS and the GURS
address register. The interesting constraint: GURS full-text search returns nothing if you include the
city or postcode in the query, and caps results alphabetically, so the city has to be a client-side filter
applied before the row cut rather than part of the search.

**Session replay.** rrweb-based recording and playback of user sessions, record-to-replay verified.

**Cold email infrastructure.** An eight-inbox send rotation for my own SaaS, with deliverability
monitoring, warmup-pool noise filtering and reply-triggered auto-halt. Plus first-party analytics behind
Cloudflare with real-IP resolution and bot filtering, because the off-the-shelf numbers were counting
crawlers.

**Speech services.** Realtime browser speech-to-text via Speechmatics, and a text-to-speech server that
auto-detects English or Slovenian. Both run as always-on services.

**Corpus mining at scale.** 5,772 scenarios extracted from a large transcript archive. The useful finding
was operational rather than technical: batching 20 units per model call instead of spawning one agent per
unit came out roughly 9x cheaper for the same output.

---

## Things I measured, then killed

Worth as much as the shipped list, and rarer.

**A cross-border price arbitrage idea.** The premise was buying in one EU market and selling in another.
I measured it instead of building it: EU spread came in at 7.6%, Serbian median at +20%, against a
break-even of roughly 35-40%. Two separate hypotheses disproved. I also found that name-based product
matching ran about 43% false positives, so any version of this needs EAN matching to even be measurable.
Dead, and I stopped.

**A reported bug that didn't exist.** Users said leads were "appearing all at once" in a calendar view. I
instrumented the poll before touching the code: median interval was 89 seconds, and every apparent gap
lined up with the machine being asleep. There was nothing to fix. The fix would have been the bug.

**A backtest I wanted to be true.** My own eval harness killed it three rebuilds running because it kept
surfacing a look-ahead bug. "The model said it worked" is not a defence.

---

## How I work

I run Claude Code as a production tool, not as an autocomplete. Scheduled jobs shell into `claude -p`, and
an agent runs as a systemd service on my own box. I write my own skills rather than collecting prompts:
one of them only merges a pull request if a fresh test-merge builds green, and it tells me on Telegram
either way.

About 15 always-on services run on that server: messaging APIs, transcription, text-to-speech, scheduled
agent jobs.

Five years of production code underneath is why this works. I know when the agent is wrong.

The thing I'm proudest of isn't a feature. My own eval harness killed a backtest result I badly wanted to
be true, three rebuilds in a row, because it kept finding a look-ahead bug. "The model said it worked" is
not a defence.

---

## Stack, honestly

**Deep, years of production use**
C# / .NET (ASP.NET Core, Blazor, EF Core, WPF, WinForms, Avalonia) · MySQL, SQL Server, SQLite · schema
design, migrations, query tuning · full-stack ownership from data model to UI, solo

**Shipped real things with it**
TypeScript / JavaScript · React, React Native · Python · Node.js · FastAPI · Tailwind · Linux, systemd,
nginx, Docker · GitHub Actions · PostgreSQL

**Would need ramp-up, and I'd rather say so**
Next.js · AWS beyond the basics

**No** Go, Rust, Ruby or Elixir. I'd rather rule myself out than bluff.

---

## Also

Sold telecom door to door on the same floor my software runs on. That's the part almost no engineer has,
and it's why I build product instead of tickets.

---

Ljubljana, Slovenia (CET). EU citizen, no sponsorship needed. Open to employment or contract through my
s.p.

[zanmocnik.com](https://zanmocnik.com) · zanmocniksp@gmail.com · 040 305 464 ·
[LinkedIn](https://www.linkedin.com/in/%C5%BEan-mo%C4%8Dnik-3b0293347/)

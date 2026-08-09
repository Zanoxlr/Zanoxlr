# Žan Močnik

Full-stack engineer in Ljubljana. C#/.NET underneath, agents on top.

I started writing production code at 15, while still in secondary school, and stayed almost five years at
Datastat. Then I spent nine months selling: first websites, then telecom. Since August 2025 I've been
building full time under my own s.p. I'm 22.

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
Mobile app, front end and back end for a haulage company: fleet management, driver tracking, job dispatch.
Database through REST API through to the interface.

Angular.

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

## How I work

I run Claude Code as a production tool, not as an autocomplete. Scheduled jobs shell into `claude -p`, and
an agent runs as a systemd service on my own box. Five years of production code underneath is why this
works. I know when the agent is wrong.

The thing I'm proudest of isn't a feature. My own eval harness killed a backtest result I badly wanted to
be true, three rebuilds in a row, because it kept finding a look-ahead bug. "The model said it worked" is
not a defence.

---

## Stack, honestly

**Deep, years of production use**
C# / .NET (ASP.NET Core, Blazor, EF Core, WPF, WinForms, Avalonia) · MySQL, SQL Server, SQLite · schema
design, migrations, query tuning · full-stack ownership from data model to UI, solo

**Shipped real things with it**
TypeScript / JavaScript · Angular · React · Python · Node.js · FastAPI · Tailwind · Linux, systemd, nginx,
Docker · GitHub Actions · PostgreSQL

**Would need ramp-up, and I'd rather say so**
Next.js · AWS beyond the basics

**No** Go, Rust, Ruby or Elixir. I'd rather rule myself out than bluff.

---

## Work history

| | | |
|---|---|---|
| **Žan Močnik s.p.** | Founder, full-stack engineer | Aug 2025 to now |
| **LBS TIM** | Telecom sales, Telemach call centre | Mar 2025 to Jul 2025 |
| **Positiva** | Website sales | Nov 2024 to Feb 2025 |
| **Datastat d.o.o.** | Software engineer | Jun 2020 to Nov 2024 |

The nine months of sales in the middle are the part almost no engineer has, and they're why I build
product instead of tickets.

I worked the same kind of floor my software now runs on: customer on the line, quote built by hand, and
you feel every second it takes. Then I built the thing that cut it to 22 seconds, and sold that too.

---

Ljubljana, Slovenia (CET). EU citizen, no sponsorship needed. Open to employment or contract through my
s.p.

[zanmocnik.com](https://zanmocnik.com) · zanmocniksp@gmail.com · 040 305 464 ·
[LinkedIn](https://www.linkedin.com/in/%C5%BEan-mo%C4%8Dnik-3b0293347/)

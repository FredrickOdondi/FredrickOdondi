# Fredrick Odondi

**AI & software engineer** building production systems for recruiting, architecture, agents, and automation.  
Based in Nairobi · working on [RecruitScout](https://github.com/FredrickOdondi/RecruitScout-Master), [ScoutReach](#scoutreach), [AchLabs](#achlabs), [Rudi](#rudi) and [Python DSA bench](#python-dsa-bench).

[LinkedIn](https://www.linkedin.com/in/fredrick-odondi-15b4452/) · [Email](mailto:fredrickodondi95@gmail.com) · [GitHub](https://github.com/FredrickOdondi)

---

## ScoutReach

**RecruitScout's outreach platform for email and LinkedIn: it runs the campaigns, reads every reply and drafts the answer.**

![A lead's reply in the ScoutReach inbox, with the AI assistant's summary and a drafted answer](scoutreach/inbox.png)

Outreach tools are good at sending. The work starts when people write back: someone is interested, someone is away, someone has left and names a colleague. ScoutReach sends through each client's own mailboxes, stops the moment a person replies, sums up what they want and has an answer ready. A person always clicks send. We built it in-house to replace an off-the-shelf tool, and client campaigns run on it in production.

| | |
| --- | --- |
| ![A campaign's sequence of emails and waits](scoutreach/sequence.png) Build a sequence and see how it performs | ![Sending volume, reply rate and open rate over a month](scoutreach/analytics.png) Live analytics, shareable by link |

**The engineering calls behind it**

- **Boring infrastructure on purpose.** Postgres is the database, the job queue and the live-update channel, so there's no Redis or message broker to run.
- **A gap is better than a duplicate.** If a send is interrupted, it's flagged, never sent again on a guess.
- **The AI proposes; people decide.** The assistant uses the same API and permissions as the person asking, and needs approval before it sends, launches or deletes anything.
- **A backup counts once it restores.** Every nightly backup is encrypted and read back, and I've tested a full restore.

`TypeScript` · `React 19` · `Node 22` · `Hono` · `Postgres` · `Docker` · `OpenAI API`

In production. The source is private, and the screenshots use sample data.

---

## AchLabs

**Practice management for architects, joined to a live 3D room where the client walks the building and approves it.**

![A house in live 3D in the AchLabs presentation room](achlabs/presentation-room.webp)

Architects lose money in the gap between a conversation and the record of it. A client changes a finish in a meeting, the drawings go out of date, and the redrawing is never charged. In AchLabs a decision carries its cost, its delay, the drawings it affects and the fee for redrawing them. When the client approves, all of it moves together.

| | |
| --- | --- |
| ![A cladding choice taking the job over budget](achlabs/finishes-budget.webp) Change a finish and see the budget move | ![The decision register](achlabs/decisions.webp) Who agreed what, when, and on which revision |

**The engineering calls behind it**

- **Rules written once.** Browser and server run the same code for permissions and changes, so the page is instant and the server still has the final say.
- **The server never trusts the browser.** It sets names, dates and fees itself, and sends each person only what they may see.
- **SQLite on purpose.** One process and one file suit a practice of a few dozen people, and leave no database to run.
- **Baked light.** A ray tracer in C++ works out the lighting ahead of time, so an ordinary browser can show believable interiors.

`TypeScript` · `React 19` · `Three.js` · `Node 24` · `SQLite` · `WebSockets` · `C++`

In active development. The source is private, and the screenshots use sample data.

---

## Rudi

[![Rudi: "A child is missing. Start here."](https://raw.githubusercontent.com/FredrickOdondi/rudi/main/docs/screenshots/home.png)](https://github.com/FredrickOdondi/rudi)

**[Rudi](https://github.com/FredrickOdondi/rudi)** is a response platform for missing children in Kenya. The name is Swahili for "come back".

When a child disappears, a panicking parent has to run the first hours of the search alone. Rudi asks up to five questions, fills in the report, estimates what most likely happened, plans the search, makes the poster and opens a case that a team can follow.

- **Evidence first.** I built a pipeline that turned 5,810 Kenyan news articles into 770 unique cases across all 47 counties.
- **The AI talks; the statistics decide.** Every number comes from an interpretable model (naive Bayes, survival analysis, space-time cluster detection, search theory), never from the language model.
- **The agent proposes; the parent approves.** No change reaches the form without a tap, and no agency is contacted until a person has reviewed the case.
- **Privacy is part of the design.** No accounts for families, tracking links stored only as hashes, case data the browser can't read, and a dataset of real children that stays out of the public repo.

It's a working prototype. Next come partners who can validate it: police, child-protection teams and search-and-rescue. If that's you, [write to me](mailto:fredrickodondi95@gmail.com).

---

## Python DSA bench

**Learn Python, algorithms and data science by watching real programs run on small machines.**

[![A binary search tree drawn as a machine, beside the code that builds it](https://raw.githubusercontent.com/FredrickOdondi/python-dsa-bench/main/docs/algorithm.webp)](https://dsa.72-60-215-34.sslip.io)

Beginners rarely get stuck on syntax. They get stuck because they can't see what the program is doing. This app shows them, one line at a time: a list is a shelf, a loop is a tag that moves along it, a function is a machine with a tray. One path runs from the first `print` to scikit-learn, through 96 lessons and 176 practice tasks.

| | |
| --- | --- |
| ![A groupby lesson: rows of a sales table sorted into coloured piles](https://raw.githubusercontent.com/FredrickOdondi/python-dsa-bench/main/docs/data.webp) See `groupby` deal rows into piles | ![A function drawn as a machine with a screen and a tray](https://raw.githubusercontent.com/FredrickOdondi/python-dsa-bench/main/docs/by-hand.webp) Find out why `print` isn't `return` |

**The engineering calls behind it**

- **A wrong lesson can't ship.** The build runs the content through real Python and stops if an answer, error message or explanation is off.
- **Learner code never touches the server.** Python runs in the browser, and the machines are drawn from a trace of what really ran.
- **No framework.** The app itself is about 280 KB compressed, and the server is one file with no dependencies.
- **The AI tutor has context and a ceiling.** It sees the code, the current line and the failing tests, and its use is capped per visitor and per day.

`JavaScript` · `SVG` · `Python` · `WebAssembly` · `Node` · `Docker` · `OpenAI API`

**[Open the live app](https://dsa.72-60-215-34.sslip.io)** · **[Read the code](https://github.com/FredrickOdondi/python-dsa-bench)**

---

## Featured work

### Agentic systems

**[Alpine](https://github.com/FredrickOdondi/alpine)**, a software factory run by agents. A bug report goes in, and a tested pull request comes out.

[![Alpine's pipeline board: tickets moving from triage to merge, with three waiting for a person](https://raw.githubusercontent.com/FredrickOdondi/alpine/main/apps/web/screenshots/after/02-board-dark.png)](https://github.com/FredrickOdondi/alpine)

| | |
| --- | --- |
| ![A ticket with its evidence, budget and agent runs](https://raw.githubusercontent.com/FredrickOdondi/alpine/main/apps/web/screenshots/after/03-ticket-pr-open-dark.png) Every ticket shows its evidence, turns and cost | ![The pull request inbox, sorted by risk](https://raw.githubusercontent.com/FredrickOdondi/alpine/main/apps/web/screenshots/after/05-pr-inbox-dark.png) Pull requests are sorted by how much they could break |

- **Checks first, opinions second.** Lint, types and tests run on every change, and failures go back to the agent.
- **No agent marks its own work.** The reviewer must be a different model from the one that wrote the code.
- **Agents run on a leash.** Turns, tokens and cost are capped, code runs in a sandbox with no network, and a stuck ticket goes to a person.
- **Risk decides who merges.** A page tweak and a database migration don't follow the same path.

`Go` · `Temporal` · `Postgres` · `React` · `Docker` · `OpenAI API`. An early build that runs end to end locally. The screenshots use sample data.

| More agents | What they do |
| --- | --- |
| [**Nimbus**](https://github.com/FredrickOdondi/agent-nexus) | A personal agent that lives on your computer, with the same chat on your phone over Wi-Fi. It can use files, the terminal, a browser and the screen, with subagents, skills, memory and permission rules. `TypeScript` · `Electron` · `SQLite` |
| [**martin-system**](https://github.com/FredrickOdondi/martin-system) | A supervisor and six specialist agents for the working groups of the ECOWAS Summit 2026. They schedule meetings, draft documents and track deals, and a person approves each email before it goes out. `LangGraph` · `FastAPI` · `Pinecone` |
| [**ucymachines**](https://github.com/FredrickOdondi/ucymachines) | A chain of agents that finds electronics manufacturers, checks they fit, finds the decision-makers and drafts the outreach. `LangGraph` · `FastAPI` · `React` |
| [**AI-Brain**](https://github.com/FredrickOdondi/AI-Brain) | Reads a property seller's email, works out their situation, picks a deal structure and drafts the reply. Deals outside the buyer's limits wait for a person. `n8n` · `OpenAI API` |

### Systems & infrastructure

| Project | What it is |
| --- | --- |
| [**RecruitScout-Master**](https://github.com/FredrickOdondi/RecruitScout-Master) | A swarm of browser workers that turns job boards into clean data. They share one queue, skip jobs another worker already has, and can read sites they've never seen. `TypeScript` · `Chrome extension` · `Supabase` |
| [**EdgeOps**](https://github.com/FredrickOdondi/EdgeOps) | Ships AI models to devices in the field and keeps them healthy: a model registry, deployments, drift detection and rollback. `Go` · `MQTT` · `Prometheus` |
| [**sovradb**](https://github.com/FredrickOdondi/sovradb) | A data platform for companies whose data must stay in its own country. A gateway routes by region and masks personal details before they reach the database. In development. `Rust` · `Postgres` · `Next.js` |

### Apps

| Project | What it is |
| --- | --- |
| [**eunify**](https://github.com/FredrickOdondi/eunify) | Gives Android owners what iPhone owners get with a Mac: a shared clipboard, mirrored notifications, the phone as a webcam and fingerprint unlock. [Download v1.0.0](https://github.com/FredrickOdondi/eunify/releases/tag/v1.0.0). `SwiftUI` · `Flutter` · `WebRTC` |
| [**bloodline**](https://github.com/FredrickOdondi/bloodline) | Lists blood donation drives you can search by hospital or place, and keeps track of donations. `Flutter` · `Firebase` |

---

## Stack I use most

`TypeScript` · `Python` · `Go` · `React` · `Postgres` · `Supabase` · `Firebase` · `LangChain` / `LangGraph` · `Docker` · `n8n`

---

## Currently

- Shipping RecruitScout (matching workforce to open roles)
- Running and extending [ScoutReach](#scoutreach), RecruitScout's outreach platform
- Taking [Rudi](#rudi) from prototype to pilot, and looking for child-protection partners in Kenya
- Building AchLabs (practice management and live 3D client approvals for architects)
- Growing [Python DSA bench](#python-dsa-bench), a visual way into Python and data science
- Hardening GitPath / Shiftly Terminal (Electron + Flutter attendance)
- Building agent workflows and scrapers that hold up in production

---

## Contact

Open to thoughtful collaborations and engineering conversations.  
**fredrickodondi95@gmail.com**

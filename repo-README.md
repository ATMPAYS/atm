<p align="center">
  <img src="assets/hero-banner.png" alt="ATM — The Holder Machine" width="100%">
</p>

<p align="center">
  <img src="assets/logo.png" alt="ATM logo" width="140">
</p>

<h1 align="center">ATM — The Holder Machine</h1>

<p align="center"><strong>The ATM on Robinhood Chain. Every fee goes in. Every 72 hours it pays its holders.<br>
Untouched by everyone. Paid to holders only — directly.</strong></p>

<p align="center">
  <img src="assets/atm-paying.gif" alt="The ATM dispensing a payout and printing the receipt" width="720">
</p>

<p align="center"><em>The machine paying out, end to end — concept preview footage, sample data.</em></p>

---

## What it is

ATM is a fee machine built on Robinhood Chain (4663). Every trade of the token pays a 4% fee. Three quarters of that fee enters the machine in ETH and stays there, untouched, until the machine pays it out to holders at the end of each 72-hour epoch.

There is no other product and no other promise. Fees go in. Holders get paid. The machine's books are open: a read-only audit API and an MCP server let anyone — a holder, a third party, an autonomous agent — recompute every number the page shows.

## How it works

1. **Insert card.** Connect a wallet on the landing and the card goes into the machine. That starts your session.
2. **Session.** The machine's screen shows the live pot, the running epoch, the countdown to the next payout, and what your position at the snapshot would pay.
3. **WITHDRAW.** One gold button. It carries the countdown to the epoch close; when the countdown reaches zero and the snapshot is taken, the button dispenses your share and the machine prints a receipt with the full payout math.

The landing is not a picture of the machine. The landing is the machine.

## The fee split

| Fee | Where it goes |
| --- | --- |
| 4% on every trade | Collected at the trade |
| 1% | Pons (launch platform) |
| 3% | Into the machine, in ETH, untouched |
| 0% | The team |

Every ETH that enters the machine is paid back out to holders. The team takes nothing from the machine — that is the whole design.

## Epochs and snapshots

- One epoch = **72 hours**.
- At epoch close, a **snapshot** of holder balances is taken.
- The pot is divided **pro-rata** across the snapshot and paid to holders.
- Sell before the snapshot and you are not in that epoch.
- **Unclaimed shares roll into the next epoch.** They are never redirected, burned into a team wallet, or kept.

<p align="center">
  <img src="assets/scene-day.jpg" alt="The machine on its terrace, golden hour" width="100%">
</p>

## Audit API

Read-only, public, no key required. If the page says it, the API proves it.

| Endpoint | What it returns |
| --- | --- |
| `GET /api/status` | Machine state: current epoch, live pot (ETH), payout countdown, fee split |
| `GET /api/flow` | The fee flow: every fee event into the machine, as it lands |
| `GET /api/epochs` | Epoch history: snapshots, pots, totals paid |
| `GET /api/entitlement` | What a given wallet can withdraw for the current epoch |
| `GET /api/audit` | The full audit bundle: inputs, the math, the outputs — everything needed to recompute a payout |
| `GET /api/openapi.json` | OpenAPI description of the surface above |

In the concept preview, the API serves the same simulated engine as the page, and every response is labeled sample data. When the machine goes live, the same surface reads the contract.

## MCP server

Agents should not have to scrape a landing page. ATM ships an MCP server whose tools mirror the audit API one-to-one:

| Tool | Mirrors |
| --- | --- |
| `atm_status` | `GET /api/status` |
| `atm_flow` | `GET /api/flow` |
| `atm_epochs` | `GET /api/epochs` |
| `atm_entitlement` | `GET /api/entitlement` |
| `atm_audit` | `GET /api/audit` |

Point any MCP client at the server and an agent can watch the pot, track the epoch countdown, check an entitlement, and verify a payout before reporting back to its owner — notices and amounts included, straight from the machine.

## Don't trust the page — recompute it

A landing page can say anything. ATM is built so you never have to believe it:

- The pot on the screen is the pot the API reports.
- The payout on the receipt is reproducible from `/api/audit`: pot at snapshot, your share of the snapshot, your amount.
- The epoch history is complete — no epoch is skipped, no payout is edited after the fact.

If the numbers ever disagree, the machine is wrong and the API is the evidence. That is the point of building it this way.

<p align="center">
  <img src="assets/scene-night.jpg" alt="The machine at night" width="100%">
</p>

## Status

> **Concept preview — not yet live.** The machine is built and the payout flow runs end to end in a preview with a simulated wallet and sample data. No token is live yet, and there is no contract address to buy. Anything claiming otherwise is not ATM.

**Built and verified**

- The machine: attract screen with the live pot and epoch countdown, card-in connect, one session screen, gold WITHDRAW with the payout countdown on the button, dispensing, printed receipt with the payout math, epoch reset.
- The identity: landing-style machine portrait as logo — the machine with ETH WITHDRAWN on its screen — across X, GitHub, and the landing itself.
- The audit surface: read-only API + MCP server, part of the preview, serving labeled sample data.

**What's next**

- Token and contract on Robinhood Chain.
- The audit API and MCP switch from the simulated engine to the live contract — same endpoints, same tools.
- First live epoch: 72 hours, first snapshot, first payout.

## Links

- X: [@the_atm_pays](https://x.com/the_atm_pays)
- Chain: Robinhood Chain (4663)

## Changelog

### 2026-12-19

- Payout cadence set to 72 hours across every surface — landing, X bio, docs, and the WITHDRAW button countdown.
- Audit API + MCP v1 added to the preview surface: read-only status, flow, epochs, entitlement and audit endpoints, with matching MCP tools — sample data, clearly labeled.
- Final identity set: the landing-style machine portrait with ETH WITHDRAWN on its screen as logo, X avatar and banner, and the landing's header and favicon.
- Preview build 4 live: the machine in its own world — golden-hour light, a stone and brass bank terrace, deep-green glass panels with gold labels. The full payout flow runs on the machine's screen, verified end to end.
- Second post published from @the_atm_pays: "Tired of fees that never pay you back?" with the machine paying out.
- The composite scene went live in the preview: the full machine in its alcove, warm light, wet floor, with the live interface inside the real screen.
- First post published from @the_atm_pays with a production capture of the machine paying out.

### 2026-12-18

- Concept preview built and verified: attract screen with the live pot and epoch countdown, card-in connect, one session screen, gold WITHDRAW, printed receipt, epoch reset.
- X and GitHub profiles opened to build in public from day one.

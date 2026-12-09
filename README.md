# Klau — a QR and voice ordering system for small restaurants, built and operated end-to-end

Technical case study · Jose L. Cobo · October 2026 · [LinkedIn](https://www.linkedin.com/in/joselcobo)

This repository holds the case study (this file), the architecture diagram, screenshots and ticket photos, the sanitised Postgres schema and two sanitised n8n workflow exports. See [Repository contents](#repository-contents).

## TL;DR

Klau turns a table QR code into a printed kitchen ticket. A diner orders from their own phone — menu in Spanish and English, modifiers, notes, or by voice — and the order is written to Postgres and sent to the right station's thermal printer in about a second of workflow time.

- **Stack:** self-hosted n8n on a Hetzner VPS (Docker + Caddy), Supabase Postgres (EU), Mistral on its EU endpoint for voice interpretation, PrintNode + ESC/POS thermal printers, a static HTML/JS order page and staff panel.
- **Scale of the build:** 266 documented build sessions between March and October 2026; 13 production workflows plus 29 archived ones; 12 tables, all with row-level security on; about 490 test and demo orders processed.
- **Measured:** a QR order executes end-to-end in about 2 s on the workflow side (session validation, guards, DB writes, printer check, print job submission; 1.15 s before the printer check was added). Tap to printed ticket, hand-timed over 10 orders: about 1.5 s on the USB printer, 2–2.5 s on the WiFi printer.
- **Status:** built, deployed and operated on real hardware; demoed on-site to restaurant owners in Lanzarote; one commercial offer sent. No paying customers: the business was paused in October 2026 for financing reasons, with the system kept live and a review set for April 2027.
- **My role:** solo technical founder — architecture, workflows, schema, front end, printers, deployment, documentation, on-site demos. Built AI-assisted (Claude) under the gated engineering protocol described below.
- **Looking for:** remote work as an Implementation / Solutions Engineer for a SaaS product, or as an n8n / AI automation contractor. Profile: [LinkedIn](https://www.linkedin.com/in/joselcobo).

<p align="center">
  <img src="docs/screenshots/01-order-page-es.jpg" alt="Order page on the phone, Spanish and English inline" width="30%">
  <img src="docs/screenshots/08a-ticket-modifier-note.jpg" alt="Kitchen ticket with a modifier and a note" width="30%">
</p>
<p align="center"><em>Left: the order page a diner sees after scanning the table code. Right: the ticket the kitchen printer produces about two seconds later — modifier and note included.</em></p>

## The problem and who it's for

Small restaurants and cafés take orders on paper or from memory, walk them to a till and a kitchen, and lose time and accuracy at every hand-off. Tables wait to order and wait again to pay; mixed tourist tables struggle with a Spanish-only menu; the kitchen reads handwriting.

The target venue is defined by how orders travel, not by its size: up to about 40 tables, one or two preparation stations (kitchen, bar), and **no integrated handheld order-taking system**. Venues that already run handhelds wired to their till are declined — Klau is not a second channel for them. The first market was Arrecife, Lanzarote (Canary Islands). The reference deployment is a sandbox tenant built on a real bakery-restaurant's menu (72 items in 7 categories) and run on my own hardware; that restaurant was sold before go-live and never operated the system.

What Klau changes for each side:

| Who | Before | With Klau |
| --- | --- | --- |
| Diner | Waits for a waiter; Spanish-only menu; asks for the bill | Scans the table QR, orders from their phone in Spanish or English, sees a running total, asks for the bill with one tap |
| Kitchen / bar | Handwritten or shouted orders | A printed ESC/POS ticket per station, with modifiers, notes and table number |
| Staff | Walks orders and bills around | A panel in any browser: active orders, table status, bill requests, sold-out dishes |
| Owner | Pays a per-order commission to delivery or ordering platforms | Flat monthly fee, no commission, hardware owned by the venue |

Commercial packaging (for context): two packs, one printer (Base) or two printers with station routing (Terraza), each an installation fee plus hardware plus a flat monthly fee. Pricing is not the subject of this case study.

## What Klau does

Everything below is live on the reference deployment as of October 2026 and was verified on real hardware (phone, panel, thermal printers) before being called done.

| Area | What it does | Notes |
| --- | --- | --- |
| QR table ordering | Scan the table sticker → bilingual menu (ES/EN inline, photos optional) → categories, inline quantity stepper, modifier groups with price deltas, 120-char special instructions → order → printed ticket | Several diners at one table order from their own phones; orders group by table on the panel. Session = 2 h sliding window per scan |
| Voice ordering | Diner speaks (browser Web Speech API) or types; Mistral interprets the text against the venue's menu and returns a structured proposal; the diner hears it read back and confirms in two steps | Proposal only — the voice path writes nothing; the normal order path commits. No match → explicit "didn't find", never a nearest guess |
| Takeaway / remote ("Klau Llevar") | Entry page with an opening-hours gate read from the venue's config row; pickup name and phone; order status tracked on the phone; up to 3 concurrent orders | Status read is stateless per request: the phone re-attaches to its orders after a reload or a PWA re-entry |
| Bill flow | "See the bill" aggregates every open session at the table; "Ask for the bill" records card/cash intent, prints a no-amounts notice at the bar, shows a banner on the panel; staff mark it paid | Payment itself never touches the app |
| Printing | ESC/POS tickets via PrintNode: venue name, table, order number, items, modifiers, notes; takeaway banner; cancellation slip; pre-bill ("not an invoice"); bill-request notice | Station routing: drinks/bakery at the bar, food in the kitchen; a mixed order prints a split ticket at each station with subtotal, order total and an "also at" cross-reference |
| Staff panel | Browser page (tablet, PC, phone): active orders, table ladder (free → ordered → preparing → served → bill), history by day, bill requests, mark paid with informed close, cancel whole order, waiter-initiated bill, close table without payment | Light theme chosen after demos in bright rooms; staff identity by opaque token, separate from the diner token |
| "Sold out today" | Staff toggle dishes off from a phone page (staff QR); the diner page greys the dish; the server rejects stale carts (409); voice excludes it; a 06:00 cron resets availability daily | Day state (`available`) is separate from menu membership (`active`) so the reset can never resurrect a retired dish |
| Error alerting | One shared error workflow emails every failure from every workflow |  |
| Multi-tenant design | Per-client clone set of workflows, per-client tables and config row (hours, timezone), shared error workflow and shared LLM credential; provisioning follows a written SOP | One build serves one or two printers: upgrading a venue from one station to two is data only, no new workflow |

**In pictures**

<p align="center">
  <img src="docs/screenshots/02-order-page-en.png" alt="Order page with the running total" width="24%">
  <img src="docs/screenshots/03-modifier-sheet.png" alt="Modifier sheet with price deltas" width="24%">
  <img src="docs/screenshots/04-voice-readback.png" alt="Voice order read back for confirmation" width="24%">
  <img src="docs/screenshots/05-sold-out-card.png" alt="A sold-out dish greyed on the diner page" width="24%">
</p>
<p align="center"><em>Diner side: menu with running total · modifier sheet · voice proposal read back before confirming · a dish marked sold out for the day.</em></p>

<p align="center">
  <img src="docs/screenshots/06-staff-panel.png" alt="Staff panel: active orders and bill requests" width="49%">
  <img src="docs/screenshots/06b-tables-board.png" alt="Staff panel: table board" width="49%">
</p>
<p align="center"><em>Staff side: the panel in a browser — active orders and bill requests, and the table board (free → ordered → preparing → served → bill).</em></p>

<p align="center">
  <img src="docs/screenshots/07-staff-availability.png" alt="Staff availability page on a phone" width="30%">
</p>
<p align="center"><em>The staff availability page, opened from the staff QR: one switch per dish, plus the takeaway and delivery channel switches.</em></p>

<p align="center">
  <img src="docs/screenshots/08d-split-kitchen.jpg" alt="Split ticket, kitchen part" width="19%">
  <img src="docs/screenshots/08e-split-bar.jpg" alt="Split ticket, bar part" width="19%">
  <img src="docs/screenshots/08f-cancel-slip.jpg" alt="Cancellation slip" width="19%">
  <img src="docs/screenshots/08g-bill-notice.jpg" alt="Bill request notice, no amounts" width="19%">
  <img src="docs/screenshots/08h-prebill.jpg" alt="Pre-bill, marked not an invoice" width="19%">
</p>
<p align="center"><em>What the printers produce: a mixed order split across kitchen and bar with the "also at" cross-reference and the order total · a cancellation slip · the bill-request notice (no amounts, by design) · the pre-bill.</em></p>

## What it deliberately does not do

The boundaries below are design decisions, not gaps I ran out of time for. Each one kept the system small enough for one person to build, verify and support.

- **No payments.** The app never touches money. Bills are settled at the venue's own till; the pre-bill slip is printed as "not an invoice". Zero PCI scope, zero processor fees, no fiscal-invoice obligations inside the product.
- **Not a POS.** Klau does not replace the till, do accounting or issue fiscal invoices. The planned next step was integrating with the POS each venue already has, not becoming one.
- **No diner accounts and no marketing capture.** Scan, order, done. The only personal data collected is the pickup name and phone for takeaway orders, kept 30 days.
- **No WhatsApp today.** The product started as a WhatsApp ordering bot (see the timeline). That channel was retired in July 2026 to focus on QR and takeaway; it is dormant, not deleted.
- **No waiter-operated order entry.** Orders come from the diner's phone. A waiter mode was debated and parked.
- **No delivery.** Takeaway means the customer collects.
- **No self-serve onboarding.** Provisioning a venue is a documented manual procedure (schema, workflows, config row, tokens, printer), not a signup form.
- **Scale is unproven beyond one venue.** The architecture hosts all tenants on one VPS and one n8n instance, with one Supabase project per client by design. It ran one reference deployment; it was never load-tested with several.

## Architecture and the path of an order

One VPS and four managed services. The browser reads the menu straight from Postgres and sends every write to an n8n webhook; n8n is the only thing that writes to the database or talks to the printers.

![Architecture — who calls what](docs/architecture.png)

The phone loads the page from the VPS and the menu straight from Postgres with a read-only key; everything else — orders, bills, voice, staff actions — enters through an n8n webhook, and only n8n writes to the database or queues a print job.

| Component | Role | Detail |
| --- | --- | --- |
| Hetzner VPS (Ubuntu 24.04) | Hosts everything that is not a managed service | Docker running n8n; Caddy reverse proxy with automatic TLS, HSTS and security headers; static files for the order page, the staff panel, the staff availability page and the public site |
| n8n, self-hosted | Every write and every print job | 13 published workflows: session init, order, bill read, bill request + settle, cancel order, staff bill, takeaway entry, takeaway status, voice interpretation, set availability, daily availability reset (cron), panel data, error alert |
| Supabase (Postgres 17, eu-west-1) | Data | 12 tables: menu, modifier groups and options, orders, order items, sessions, table tokens, staff tokens, bill requests, restaurant config. Row-level security on all 12; the anonymous key can read the three menu tables and one settings row, nothing else |
| Mistral (`api.eu.mistral.ai`, mistral-small) | Voice interpretation | Strict JSON-schema responses; EU data residency; the voice workflow retains no execution data |
| PrintNode | Print transport | Cloud print API → PrintNode client on the venue PC → USB and WiFi thermal printers (AVPos K-90W) |
| Browser pages | Order page, staff panel, staff availability page | Static HTML/JS, no framework, no build step, self-hosted fonts; venue branding only, no platform attribution |
| Microsoft 365 SMTP | Error emails from the shared error workflow |  |

**The path of a table order**

1. The table sticker opens the session-init webhook with an opaque 10-character table token. n8n looks the token up in the table registry (service role only), mints a session (UUID, 2-hour sliding window) and redirects to the order page with the session in the URL. An unknown token gets a branded "code not valid" page; the table number never appears in any URL.
2. The order page loads the menu, modifier groups and options in one PostgREST request with the publishable key. n8n is not in the read path.
3. The order POST hits the order workflow: static webhook token → session validated with a count aggregate → table number read from the session row, never from the client → availability guard (409 if a dish sold out while the cart was open) → order number → insert order and items (unit price already includes modifier deltas) → session extended → response to the phone.
4. A Code node formats the ESC/POS ticket — venue name, table, items, notes wrapped at 32 characters, Atlantic/Canary time, 12 line feeds before the cut, bold banners — and posts one job per station to PrintNode.
5. The staff panel polls the panel workflow every 15 s with the staff token. Mark paid, cancel and staff bill are separate token-gated webhooks that take table and order identity from the database row, never from the browser.
6. Voice: the spoken or typed text goes to the voice workflow, Mistral returns a structured proposal, the diner confirms, and the commit goes through step 3 unchanged.

![The order workflow in n8n, 32 nodes](docs/screenshots/10-n8n-order-canvas.png)
*The order workflow (32 nodes): token → session → table from the session row → order number → customer, channel and availability guards, each with its own deny response → insert → respond → one ticket per station → printer preflight → print or e-mail fallback. A sanitised export is in [`workflows/qr-order.json`](workflows/qr-order.json).*

![The 13 published workflows in n8n](docs/screenshots/09-n8n-workflows.png)
*The 13 published workflows, tagged by surface (app-mesa, app-llevar, kitchen, infra).*

**Security model**

- Two kinds of token, neither in code: diner sessions (minted per scan, expiring) and staff tokens (a registry row; rotation = insert a row, deactivate the old one, reprint the staff QR).
- Postgres access: all writes through one service-role credential held in n8n's credential store, so key rotation is a one-field edit; the publishable key in the browser can only read the menu tables and one settings row; every other table is RLS-on with zero policies (deny-all to anonymous). Grants are verified per privilege, because a table can have SELECT without UPDATE.
- Webhooks: every write endpoint checks the static token plus the session or staff token and answers 400/401/403/409 with a body. Tests validate the body, never the status alone — an n8n workflow that fails before its respond node returns HTTP 200 with an empty body.
- Exports: no credential material sits in any node, so workflow JSON exports are shareable after a secret scan.

![The 12 tables in the Supabase table editor](docs/screenshots/11-supabase-tables.png)
*The twelve tables. The sanitised DDL, with the RLS statements and the four policies, is in [`schema/klau_schema.sql`](schema/klau_schema.sql).*

## Design principles

Eight properties of the diner experience are kept as written invariants. Every change to a customer-facing surface (order page, ticket layout, ordering flow) is checked against them before it ships, and trading one away must be recorded as a decision, never a side effect.

1. **Price transparency at every step.** A running itemized total is always visible while browsing, and a full breakdown before commit. No total revealed only at bill time.
2. **Branded instant first paint.** The order page shows the venue's branding immediately: a static page, no spinner, no unbranded loading state.
3. **Full venue branding, zero platform attribution.** No "powered by" on any screen or printed ticket.
4. **Content-level bilingualism.** Spanish and English live inside the menu content (names, descriptions), so a mixed table reads one page with zero taps. A language toggle may be added on top, never instead.
5. **One-tap add.** Items without modifiers are added and adjusted in place with a stepper. A sheet opens only for items that have modifier groups.
6. **Intentional no-photo design.** Text-first cards look designed without images; a half-photographed menu never looks broken.
7. **Account-free ordering.** Scan, order, done. No signup, no consent boxes, no audience built off the venue's dining room.
8. **Session-derived identity.** Table identity comes from the session token and a server-side registry lookup, never from anything the diner types or the browser sends. The same rule was later applied to staff actions.

Two more rules shaped the backend: **the printer informs, the screen decides** (bill notices print without amounts; money lives in the panel, the history and the database), and **voice proposes, the cart commits** (the LLM path never writes).

## How it evolved

The product went through three architectures in ten months: a no-code chatbot on spreadsheets, a Zapier pipeline, and finally self-hosted n8n with Postgres. Each step was taken because the previous one hit a ceiling I could name. Oldest first.

| When | Milestone | What changed |
| --- | --- | --- |
| Aug–Dec 2025 | Chatbot prototyping | Tidio flows (lead capture, FAQ, human hand-off) — the exercise that became the product |
| Dec 2025 – Mar 2026 | WhatsApp ordering bot, version 0 | Tidio conversation flows on the WhatsApp Business Platform (Tidio as the BSP) with Google Sheets as the datastore, for a small bakery-restaurant |
| Late Mar 2026 | Session 1 of the numbered build log | Zapier becomes the logic layer: new order, add item, cancel; order IDs, totals; Orders, OrderItems and Menu tabs in Sheets |
| Apr 2026 | First kitchen printing | A 31-step Zap across four paths; PrintNode prints order, add-item and cancel tickets on an office laser printer |
| 28–29 Apr 2026 | Migration to n8n + Supabase | Decision: a robust system before go-live. Supabase project (Ireland), Hetzner VPS, Docker, n8n, Caddy with automatic TLS; the Zap rebuilt as a 17-node workflow imported from JSON; by 2 May every Code-node `fetch()` replaced by native nodes |
| May 2026 | Dynamic menu, master template | Shared menu table in Postgres, menu workflows for the chatbot, E.164 phone normalization, a master template for cloning. The reference restaurant is sold and becomes the permanent sandbox |
| Jun 2026 | QR table ordering | Static order page and a dedicated order workflow; session tokens with sliding expiry; kitchen panel with table board and history; public site; thermal printer replaces the laser printer. I relocate to Lanzarote |
| Jul 2026 | Bills, takeaway, security | See-the-bill and ask-for-the-bill flows; takeaway entry with an hours gate and remote status; opaque table tokens; WhatsApp/Tidio channel retired (19–21 Jul); credentials moved out of nodes and legacy keys revoked (21 Jul); a security audit finds and closes one live exposure (22 Jul); a production incident root-caused and fixed (25 Jul) |
| Aug 2026 | Commercial kit | Contracts, annexes and invoices generated by a Python CLI with deterministic PDFs; a deployment SOP; two pricing packs |
| Sep 2026 | Voice ordering, then a sprint | Mistral voice interpretation with strict JSON schema; 20 build sessions between 20 and 30 Sep: bill notice slip, sold-out-today, cancellation slip, staff bill and pre-bill, staff/diner token separation, site v3 |
| 3 Oct 2026 | Station routing | Two printers, split tickets with cross-reference, per-station cancellation; VPS maintenance and a snapshot policy |
| 6–8 Oct 2026 | First sales day, panel light theme | Five venues visited in Arrecife, one offer sent; the panel moves to a light theme after demos in bright rooms |
| 12–14 Oct 2026 | Pause | Project paused for financing reasons; every workflow exported, the database dumped, the VPS snapshotted, all hashed; the system stays live; review on 12 Apr 2027 |

## Engineering practice

A no-code stack does not come with version control, staging or tests, so I wrote the discipline down and ran every session under it. The rules below are the ones that caught real mistakes.

- **Restore point before any change.** VPS files: copy to a `.bak` and compare md5 before overwriting, with the backup gate kept separate from the destructive move. n8n: download the published workflow JSON before editing (the plan's version history keeps one day, so the export is the only durable rollback). Supabase: write the reverse DDL before the forward DDL; snapshot affected rows before any UPDATE or DELETE.
- **Live first.** Enumerate from the running instance, then diff the documents against it — never the other way round. This caught a workflow running two versions ahead of its documentation, unnoticed for five sessions.
- **Verify by effect.** Webhook workflows are tested with `curl` against the live URL, never on the canvas; a test validates the response body, not the status code; a print change is verified on paper; a deploy is verified by line count, byte count and md5 against the source.
- **Exit gate on real hardware.** A feature is done when a numbered checklist passes on the phone, the panel and the printers (for example 14/14 for multi-order takeaway, 11/11 for the voice certification, 7/7 for the light theme), not when the code looks right.
- **Two-attempt rule.** The same step failing twice the same way stops the session: declare it, switch approach, or roll back. Nothing is "tried once more".
- **Trust audit every ~15 sessions.** Five documented claims picked at random (versions, hashes, key states, counts) are checked against the live system; misses are corrected in the records. The last two audits scored 5/5.
- **Invariants walk.** Every customer-surface change is checked against the eight design principles above and the result recorded.
- **Secrets stay out of files.** Credentials live in n8n's store; tokens live in registry tables and printed QR codes; a secret scan runs before any file is archived or shared.
- **Documentation as a system.** An Active Context (what is true now), a technical hand-off and a business summary, plus reference documents for architecture, schema, onboarding and per-venue config, all versioned per session and archived — 266 sessions, 116 archive volumes. Permanent learnings are recorded with the session that produced them.

**AI-assisted, not AI-generated.** I used Claude throughout as a design partner and code generator: specs, workflow JSON, the order page's JavaScript, SQL, PowerShell deployment blocks, document surgery. The protocol above is what made that safe: the model proposes, the gates decide, and I verify on the real system. Where the model was wrong — and it was, repeatedly, about n8n expression syntax and about what a Tidio export contains — the gates caught it before production did.

## Verified results and commercial status

The numbers below come from execution records, audit logs and exit gates on the reference deployment. They describe a system that was built and operated, not one that was sold: there were no paying customers when the business was paused.

| Measure | Value | Source and date |
| --- | --- | --- |
| QR order, workflow execution end-to-end | 1.15 s in July 2026 (session validation, DB writes, print job submission, response); 1.4–2.5 s in October 2026, median 2.0 s over 10 orders, after a per-printer online check was added before printing | n8n execution records, 25 Jul and 17 Oct 2026 |
| Ticket on paper after tapping "order" | Median 1.75 s, max 6 s over 10 orders (5 food items to the USB kitchen printer: 1.5 s each; 5 drinks to the WiFi bar printer: 2–2.5 s, one 6 s outlier on the first job). Hand stopwatch, home WiFi, approximate to about half a second | Measured 17 Oct 2026 |
| Orders processed on the reference deployment | ≈490 in total, all test and demo use (no customer traffic): about 220 before the 25 Jul data reset, then 267 between 25 Jul and 12 Oct 2026 | Order IDs before the reset; SQL count on the orders table, 15 Oct 2026 |
| Production workflows at the pause | 13 published, 29 archived versions | n8n export, 14 Oct 2026 |
| Schema | 12 tables, RLS enabled on 12/12, 4 read-only policies in the whole schema (three menu tables and one public settings row) | Supabase, 14 Oct 2026 |
| Voice interpretation certification | 11/11 cases against the live webhook | Sep 2026 |
| Sold-out-today backend | 5/5 live checks (bad token 401, list, set off/on, unknown dish 404); daily reset idempotent twice | 23 Sep 2026 |
| Staff panel light theme | 24/24 static gates, 16/16 browser checks, text contrast ≥ 4.71:1, 7/7 live exit gate | 8 Oct 2026 |
| Trust audits | 5/5 and 5/5 documented claims matched the live system | 28 Sep and 6 Oct 2026 |
| Security | Legacy JWT material removed from every node and the legacy keys disabled (21 Jul); one live exposure found by audit — a sessions table readable with the public key — revoked the same day and verified three ways (22 Jul); staff and diner tokens separated (28 Sep) | Audit records |
| Production incidents | One: every order failing on both channels while executions read "succeeded" (25 Jul 2026). Root cause: a select that returned zero rows after a table clear-down silently ended the branch. Fixed with one setting, verified by a live order and a printed ticket | Incident record (see What I learned) |
| Documented build sessions | 266, Mar–Oct 2026 | Session log |

**Commercial status, in one paragraph.** Built, deployed and operated end-to-end on real hardware. Demoed on-site to restaurant owners in Lanzarote; one commercial offer sent. No paying customers: the business was paused in October 2026 for financing reasons, with the system kept live and a review set for April 2027.

## What I built, what I used, how AI helped

I was the only engineer on the project. Everything in the first column I designed, specified, built or integrated, verified on the real system and support. Sales, marketing and the legal paperwork were my co-founder's.

| I built | Third-party services I integrated | AI-assisted (Claude), under my gates |
| --- | --- | --- |
| The architecture: which component owns which responsibility, the read/write split, the token model, the multi-tenant clone set | n8n (self-hosted) — the workflow engine | Workflow JSON generated from my specs, then imported, edited node by node and verified live |
| 13 production workflows and their node chains, guards, deny paths and print formatting | Supabase — Postgres, PostgREST, RLS | The order page's JavaScript (sessions, stepper, modifiers, availability, bill state, voice read-back) generated and patched from my specs |
| The Postgres schema: 12 tables, RLS posture, grants per privilege, reverse DDL for every change | Mistral — the language model behind voice | SQL, reverse DDL and the compact-menu prompt for the voice path |
| The order page, staff panel and staff availability page (static HTML/JS, ~140 KB order page) | PrintNode — print transport to USB and WiFi printers | PowerShell and bash deployment blocks with md5 gates |
| ESC/POS ticket layouts, station routing, printer setup (USB, WiFi, cut and feed sequences) | Caddy, Docker, Hetzner — hosting and TLS | Document generation and the assertion-guarded edits to the records |
| The VPS: provisioning, hardening, monthly maintenance, snapshots, the restore runbook | Tidio and Zapier — the retired first architecture | Diagnosis partners during incidents; the gates decided what shipped |
| Deployment and rollback procedures; the test and exit-gate method | Microsoft 365 — SMTP for alerts, tenant and mailboxes |  |
| The commercial kit generator (Python CLI, deterministic PDFs) and the deployment SOP |  |  |
| On-site demos, site surveys and the installation checklist |  |  |

## What I learned

Ten lessons from production, each with the rule it left behind. Most of them cost a session; one cost a blank public website for a few minutes.

1. **In n8n, "zero items" is a silent terminator, not an error.** A select that legitimately returns no rows ends the branch: no error, no error-workflow trigger, and the execution still reads "succeeded". The 25 July incident was exactly this — an empty orders table after a clear-down, a correct fallback one node downstream that never ran. Rule: every HTTP node is asked at design time "can this return nothing, and what runs next?" and gets Always Output Data or a `count` aggregate.
2. **Editor badges are not runtime truth, in either direction.** Nodes flagged with credential warnings authenticated fine; a green publish can carry a dead credential. Rule: verify by running the path and reading the result.
3. **The expression-mode marker is a trap with two shapes.** In n8n a leading `=` is the marker that turns a field into an expression — required in JSON, forbidden inside a field already toggled to expression mode, and fatal after a PostgREST operator (`eq.={{ }}`). Three distinct bugs, three sessions. Rule: a field's content starts with `https://` or `{{`; compare the first character against a known-good sibling.
4. **Postgres grants are per privilege, not per table.** A table had SELECT but not UPDATE for the service role; the first PATCH failed with 403. Rule: every new write path verifies its specific privilege and records the matching REVOKE in the reverse DDL.
5. **A locked table needs both headers.** With Supabase, `apikey` alone resolves to the anonymous role; service-role-only tables need `Authorization: Bearer` as well. Older, over-granted tables had hidden this for months.
6. **Keep one source of truth for configuration.** Opening hours lived in two places (a dedicated workflow and an inline schedule) that disagreed; a venue would have been shown one answer and experienced the other. Rule: config is a database row per venue, read live.
7. **Don't filter an LLM's catalogue by omission.** Hiding a sold-out dish from the menu sent to the model made it substitute the nearest neighbour instead of saying "not found". Rule: availability is enforced in the client and by a server guard, never by what the model sees.
8. **Deploy transport is part of the system.** Piping a file into `ssh` from PowerShell mangled encodings, truncated mid-stream, and once wrote a 0-byte `index.html` that served a blank page with HTTP 200. Rule: byte-exact transport, md5 gate before and after, backup kept separate from the move, never re-run a backup-and-move block on retry.
9. **Documentation drifts unless it is read off the machine.** A live workflow was two versions ahead of its record for five sessions. Rule: enumerate from the instance, then diff the documents; audit five random claims every ~15 sessions.
10. **Every clear-down ends with a smoke order.** Verifying the read path (empty history, free tables) proved nothing about the write path. One real order at the end of any data reset proves it and becomes the row the next reset leaves behind.

Smaller ones worth keeping: a thermal printer wants exactly 12 line feeds before the cut; timezone and locale must be set explicitly in every ticket-formatting Code node or tickets print an hour off in summer; a Tidio export never contains the API-call URLs, so it is not a backup; a Zapier spreadsheet lookup matches exact cell content only.

## Status and what's next

The project is paused since 12 October 2026 and the system is deliberately kept running: the VPS, the workflows, the database and the order page are live, and a full restore package (workflow exports, database dump, web roots, a VPS snapshot, all hashed) was taken on 14 October. The review date is 12 April 2027 — reactivate, extend or close.

If it reactivates, the roadmap had three items I consider the right next steps, in this order:

1. **Integrate with the POS each venue already has** instead of becoming one; double keying between Klau and the till is the product's biggest operational limitation.
2. **Printers that poll the cloud** (Star CloudPRNT, Epson Server Direct Print) to remove the on-site PC, Windows and PrintNode from the venue — the panel would run on a tablet.
3. **Rent the hardware inside the monthly fee** rather than selling it, to lower the entry price.

Two product ideas were examined and parked: a waiter-operated order mode, and adjacent markets (all-inclusive hotels, room service) where the no-payment, no-account model fits better than in restaurants.

## What I'm looking for

I am looking for remote work building and running systems like this one — for US companies as a contractor or employee, or for teams anywhere that work in English or Spanish.

- **Implementation / Solutions / Onboarding Engineer for a SaaS product:** I have run the whole cycle — integration, hardware on site, written procedures, on-site demos, support — bilingually.
- **n8n / AI automation engineer, as a contractor:** workflows, webhooks, REST integrations, LLM calls with structured output, printers and other physical endpoints, with the verification discipline described above.

What you should know: I am a US citizen based in Lanzarote, Spain (UTC+0, five hours ahead of US Eastern), native Spanish, fluent English. Four years of IT and Microsoft 365 support in MSPs before this (certified MD-102, MS-700 and MS-721; the certifications have since expired). I read and debug JavaScript, Python and SQL and ship them AI-assisted under gates; I am not a from-scratch application developer, and I have not worked with Make.com or LangChain-style frameworks yet.

[LinkedIn](https://www.linkedin.com/in/joselcobo) · jose@m365prosolutions.com

## Repository contents

| Path | What it is |
| --- | --- |
| `README.md` | This case study |
| `docs/architecture.png` | The architecture diagram above |
| `docs/screenshots/` | Screenshots of the diner page, the staff panel, n8n and Supabase, and photos of printed tickets, taken on the reference deployment in October 2026 |
| `schema/klau_schema.sql` | The 12-table Postgres schema with row-level security and grants, read from the live instance and sanitised (venue slug → `CLIENT`) |
| `workflows/qr-order.json` | The order workflow, 32 nodes, sanitised export |
| `workflows/set-availability.json` | The staff availability switch, 21 nodes, sanitised export |
| `workflows/README.md` | What each workflow does node by node, the placeholders to fill after import, credentials and settings to restore |
| `LICENSE` | MIT for the code and workflow exports; CC BY 4.0 for the text and the diagram |

The exports were sanitised by script (tenant name, project URL, static token, alert address, credential and instance ids replaced by placeholders) and scanned for secrets before publishing. They are reference material for reading alongside this document, not a one-click install; the workflow README says what to fill in.

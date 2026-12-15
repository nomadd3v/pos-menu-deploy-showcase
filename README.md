# POS Menu Deploy: the engine behind a restaurant POS setup

A pipeline that takes a restaurant's menu, modifiers, table layout, branding and images from a design on a screen to a **live point-of-sale terminal**, safely and repeatably, without anyone re-keying it by hand.

**In short**

- Takes a restaurant menu designed in a web app and puts it onto a live POS terminal without re-keying.
- Every deploy is planned and dry-run first; the full change set is previewed and nothing is written.
- Writes happen behind an exclusive lock, an allow-listed target and a verified backup, in one transaction.
- Any failed statement rolls the whole run back, so the target is left unchanged.
- Afterwards the POS is restarted and the end state is verified.

![Dry run and rollback](docs/screenshots/06-dry-run-and-rollback.png)

*Illustrative, synthetic output (fictional restaurant, generic table names): a dry-run diff, then a failed apply that rolls back.*

> **Source is private.** The engine is tied to a POS vendor's proprietary system, so the code cannot be published. This repository is a code-free showcase: a description of what the engine does and guarantees, plus screenshots of the web designer on **invented data (a fictional "Harbor Grill")**. No customer data appears anywhere.

## Why it exists

Setting up a restaurant on a POS means entering hundreds of menu items, modifier choices (steak temperature, sides, extras), table layouts, colours and item images, one screen at a time on the terminal. It is slow and error-prone, and the system silently accepts some mistakes (things that save fine, report success, and then never appear on the screen). The hard part is not the designer; it is getting a design into a live system **correctly and reversibly**. That is the engine.

## The pipeline

```mermaid
flowchart TD
  subgraph IN[Inputs]
    I1[Design in the web app]
    I2[Existing store read back in]
    I3[Menu file / photo / phone capture]
  end
  I2 --> I1
  I3 --> I1
  I1 --> V[1. Validate the design]
  V --> G[2. Translate and generate<br/>placement checked against layout limits]
  G --> P[3. Plan and dry run<br/>full SQL generated and previewed, nothing written]
  P --> L{{Gate: exclusive write lock<br/>+ allow-listed target only}}
  L --> B[4. Verified backup<br/>row counts checked against a consistent snapshot]
  B -->|backup not verified| X1[Stop: nothing written]
  B --> A[5. Apply in ONE transaction]
  A -->|any statement fails| RB[(Automatic rollback<br/>target unchanged)]
  A --> IMG[6. Deliver images<br/>URL and path guards]
  IMG --> R[7. Restart POS and wait until live]
  R --> VF[8. Verify end state<br/>items present, order numbering works]
  VF -->|problem found| X2[Report + restore from verified backup]
  VF --> OK([Live])
  OK -.-> S[Simulator: replay a realistic<br/>day of orders for demo reports]
```

## Stage by stage

**Read an existing store back in.** The pipeline can lift a hand-configured store out of its live database and rebuild an editable design from it, so a store that was never built through the tool can still be edited and redeployed. It is read-only. It collapses the many near-identical modifier copies the POS keeps per item into shared templates, and it preserves links that would otherwise be dropped rather than silently losing them.

**Translate the design into the POS's data model.** A generator turns the design (groups, items, prices per order channel, modifier templates, forced-choice levels, rooms and tables, branding) into the exact set of database changes the POS expects. Output is idempotent: re-running a deploy converges on the same state instead of duplicating rows. The generator encodes conventions learned by comparing against real stores (for example which fields must be left unset rather than zero, because handheld devices tolerate less than desktop terminals).

**Respect the POS's layout limits.** Modifier sections live on a fixed-size grid. A button placed outside it saves successfully, reports success, and is never drawn on the terminal. The generator detects overflow, reports it as a warning (or fails the build under a strict flag), and recognises the deliberate "parked" slot as legitimate.

**Validate and plan.** The design is checked before generation. A planner reads the target's current state and prints what would change before anything is written.

**Dry run.** Any deploy, simulator run or mode switch can be run in preview mode: the full change set is generated and returned for inspection, and nothing is written, no images are pushed and the POS is not restarted.

**Safety gates before any write.** Writes need an exclusive lock so two jobs cannot touch a store at once, and every target host is checked against an allow-list before a connection is opened. Targets are named by alias and resolved from a permission-locked local file (credentials never travel in requests); an unknown alias, a loose file or an inline password is refused. Provisioning is restricted to an allow-list of demo devices and database-name patterns, and never drops a database.

**Verified backup.** Before a change, a logical backup is taken inside one consistent snapshot. It only counts as a backup if it passes every check: the compressed file reads end to end, it has the completion trailer, the table count matches, and for every table the rows written equal the rows counted in the same snapshot. Restore is a single command.

**Apply: all or nothing.** The generated changes are split with a purpose-built statement scanner (not a naive split on semicolons, which once cut item names in half) and run in a single transaction. Any failure rolls the whole run back and reports the exact statement that failed. An earlier version counted failures but still committed; that class of bug is closed and tested. The batched path additionally refuses any statement that would silently commit mid-run and so break the guarantee.

**Deliver images.** Item and branding images are copied onto the terminal. Remote image URLs are rejected if they use the wrong scheme or resolve to private or loopback addresses, and destination paths are validated against traversal. A failed image push degrades the result (reported) without corrupting the menu.

**Restart and verify.** The POS is restarted and polled until its API and interface are actually live, not just launched. Post-run verification then checks that every designed item is present and that the terminal can really ring orders; a known failure mode (a fresh database that rings exactly one order and then stops) is detected and repaired automatically.

**Idempotent database provisioning.** A one-command tool creates a uniquely named demo database from a clean baseline, installs the supporting triggers, writes the menu, station and cash-drawer state in one transaction, and optionally activates it. Every step re-reads live state and skips what is already done, so a second run changes nothing. It has distinct exit codes for refused, lock busy, backup failed, step failed and verification failed.

**Self-service mode switch.** A station can be switched into self-service ordering mode and back. The preview is exactly the list of changes the apply executes, values are bound parameters, the apply snapshots the before-image, re-reads the end state, asserts it, and commits only if the assertions hold; it refuses (rather than silently doing nothing) when prerequisites are missing.

**Event-outbox simulator.** A simulator replays the POS's own write patterns (open drawer, orders, items, payments, no-sales, refunds, payouts, gift cards, store credit, close-out) to produce a realistic multi-day sales history, with configurable loss-prevention activity and a seed for reproducible output. A guard refuses to reset sales data while a kitchen display is attached and showing live tickets.

## Sanitized excerpt of a real deploy record

Audit record from the first end-to-end deploy to a demo terminal (field names generalized; values unchanged):

```
ok                           : True
phase                        : complete
error                        : None
sql_bytes                    : 611,295
categories                   : 3
groups                       : 25
menu_items                   : 304
per_item_modifier_clones     : 18
pending_image_transfers      : 0
sql_run.statements_attempted : 1,020
sql_run.statements_failed    : 0
sql_run.rows_affected        : 2,353
restart.pos_running          : True
restart.confirmed_after_s    : 5
total wall-clock             : 23 seconds
```

## By the numbers

*Figures come from the private repository; the code is not public, so they cannot be checked from here.*

- **304 menu items** (25 groups, 3 categories) deployed in **23 seconds**: 1,020 statements, **0 failed**, 2,353 rows written, then the POS restarted and confirmed.
- Time from pressing Send to a **live, usable terminal** across seven timed runs: about **68 to 81 seconds**. Most of that is the POS itself restarting, not the data write (in one breakdown, the data write took about 2 seconds).
- **More than 1,200 saved restaurant setups** carried over from the predecessor tools.
- **208 automated tests passing** (27 TypeScript, 108 service, 73 operator tooling), plus a separate simulator suite.
- Built in about 5.5 months (235 commits).

## The designer (synthetic data)

| | |
|---|---|
| ![Group view](docs/screenshots/02-menu-group-view.png) | ![Modifier templates](docs/screenshots/03-modifier-templates.png) |
| Keyboard-first menu editor, items with modifier templates | Modifier sections with min/max rules |
| ![Branding](docs/screenshots/04-branding-generator.png) | ![Item images](docs/screenshots/05-item-image-generator.png) |
| Branding: palette, sidebar and background art | Item image generation |

The deploy screen and its POS-style preview screens are not shown, because they depict the vendor's own system.

## Stack

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS, Zustand and Zod for the designer; Python / Flask for the deploy engine, importer, generator and simulator; SQL; Supabase (Postgres) for saved setups; Anthropic API and image-generation APIs for menu extraction, branding and item art; Node test runner and pytest.

## Development history

This public copy starts with a fresh history. The product was built in a private repository; this card is generated from that repository's git log (all branches) and GitHub's language stats on 2026-12-14.

![Development history](docs/development-history.svg)

## Licence

All rights reserved. This showcase is shown for portfolio review. Author: Aaron Neece.

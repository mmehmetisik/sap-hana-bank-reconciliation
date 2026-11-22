# Bank Reconciliation Assistant · on SAP HANA, tested blind

> Every morning an accountant matches the bank statement to the ledger, line by line. Most lines are easy.
> The hours go to the rest: the money comes from the customer's holding, not the customer; the text says only
> "PAYMENT"; one transfer pays two invoices; the amount is TRY 12.50 short because the customer deducted the
> transfer fee. And a payment to a fraudulent IBAN is often noticed only when the vendor calls: "we haven't been paid."
> This assistant reads the bank's MT940 statements, matches every line to the SAP ledger with its reasons, and says
> how sure it is. Certain lines are matched automatically, the rest come to a person with a suggestion, and a payment
> that did not go to the vendor's registered IBAN gets a red **STOP**. At month end it explains the difference
> between the bank and the ledger to the kuruş.
> It was **tested blind**: 12 months of statements (5,856 lines) with 40 hidden incidents and 535 traps, against an
> answer key the engine never saw. **5,715 lines were matched automatically, and all 5,715 were right.** It found
> 39 of the 40 incidents; the one it missed went to a person, not to an automatic match.

![20 November 2026: 17 lines in 3 accounts, 15 matched automatically, 1 suggestion, 1 STOP](images/01-today.png)

▶️ **Demo video:** [46 seconds, with voice-over](video/sap-hana-bank-reconciliation-en-voiced.mp4) (text-to-speech voice, Kokoro, generated locally)

**Part 3 of my SAP HANA Finance Series.** Part 1: [13-week cash forecast](https://github.com/mmehmetisik/sap-hana-cash-forecast) ·
Part 2: [VAT return pre-filing check](https://github.com/mmehmetisik/sap-hana-vat-precheck).
Same fictitious company and ledger, SAP table structure, Turkish chart of accounts.

---

## The problem

Bank reconciliation is the first job of the morning in accounting: every line on account 102 (banks) has to find
its invoice, its payment document or its posting rule. The bank's text is free text, cut at 65 characters. The
sender is often not the customer but its holding. A customer deducts the transfer fee; a foreign customer's payment
arrives short by a correspondent bank fee; one transfer pays several invoices. The ledger has its own errors: a
payment booked twice, an amount typed with two digits swapped, a payment made in internet banking but never booked.
At month end someone has to explain why the bank balance and the ledger differ. And an e-mail saying "our IBAN has
changed" can send a payment to a fraudster; the company finds out when the real vendor calls.

## In 60 seconds

1. **Today's summary.** *"Friday, 20 November 2026 · 17 lines in 3 accounts: 15 matched automatically, 1 with a
   suggestion, 1 STOP."*
2. **Every line explains itself.** Left: what the bank wrote, the raw MT940 lines. Right: the candidates and their
   reasons — *"The sender is unknown; the amount matches open invoices of this customer only · The amount equals the
   total of 2 open invoices to the cent"* — and the posting FEBAN would make. One click confirms.
3. **STOP.** *"This payment did not go to Fener Endüstriyel Bakım Hizmetleri's registered IBAN."* The IBAN the money
   went to, the vendor's registered IBAN (`LFBK` · `TIBAN`), and what to do in the next hour. Never matched automatically.
4. **A customer calls: "We sent the money."** Type the name, get one sentence: *"Most likely received: on November 20
   from KAYALIDERE YATIRIM HOLDING A.S., TRY 1,247,847.22, the total of 2 invoices. Please confirm."* Confirming
   teaches the assistant the holding's IBAN, so its next payment can be matched without asking.
5. **Month end.** *"End of October 2026: why do the bank and the ledger differ?"* TRY 3,568,700.96 on the TRY account,
   all of it 13 payments booked on 30 October that left the bank on 2 November. Unexplained difference: 0.00.
6. **The trust card.** What each label promised and what the blind test measured, with 95% intervals; and the lines
   that needed a person, month by month, with learning on and off.

| STOP: not the registered IBAN | "We sent the money" | Month end, to the kuruş | Blind test |
|---|---|---|---|
| ![](images/02-stop.png) | ![](images/03-we-sent-the-money.png) | ![](images/04-month-end.png) | ![](images/05-blind-test.png) |

The interface is bilingual (Turkish / English).

## The numbers

All measured on the exam seed, run once. Commands and outputs: [EVIDENCE.md](EVIDENCE.md).

| Measurement | Result |
|---|---|
| Blind test | 12 months of statements (1 Dec 2025 – 20 Nov 2026) · 3 bank accounts · 726 MT940 files · 5,856 lines · **40 hidden incidents** of 6 types · **535 traps** (correct lines that look like incidents) |
| Matched automatically ("certain") | **5,715 / 5,715 right** — 97.6% of all lines. No automatic match on a wrong invoice, a trap or a fraudulent IBAN. |
| Hidden incidents found | **39 / 40** — fraudulent IBAN 6/6 · returned payment 6/6 · duplicate ledger posting 8/8 · wrong amount in the ledger 7/8 · payment missing from the ledger 6/6 · money received by mistake 6/6 |
| False STOP alarms | **0**, including 85 payments to a vendor's second registered IBAN |
| What each label says vs. what was measured | Certain 100% → **100%** (5,715/5,715) · Strong suggestion 99% → **100%** (91/91) · Suggestion 89% → **100%** (35/35) |
| How sure we can be of that | 95% intervals (Wilson): certain **99.93–100%** · strong **95.9–100%** · suggestion **90.1–100%**. The suggestion label's stated 89% lies just below its interval: on this seed it was more cautious than needed. That is still a miss of calibration, and it is reported as one. Development and exam together: 77/82 = 93.9% (86.5–97.4%). |
| Lines that needed a person | **141 of 5,856 (2.4%)** with teach-once learning · 717 (12.2%) without. December 4.2% → November 1.3% with learning; 10–15% every month without. |
| Month end | 33 reconciliations (11 months × 3 accounts): **unexplained difference 0.00 in all 33**; timing items and duplicate postings match the answer key in all 33 |
| "We sent the money" | **242 / 242** daily customer questions answered right (115 "received", 127 "not received") |
| Speed | One day's statements (3 accounts) matched in **0.116 s** (median, in HANA; at most 0.404 s on the first day, with compilation) |
| Data | 23,150 SAP documents · 59,349 journal lines · 80 customers · 41 vendors · ledger from Aug 2024 to Nov 2026 |
| Tests | 43 for this project, 33 for Part 1 and the shared data. Reverting each of five critical fixes turned its test red. |

> **Note:** All data is **demo data** (sample company: Örnek Makine A.Ş.); banks, IBANs and tax numbers are fictitious.
> We wrote both the incidents and the rules, so this measures whether the rules work as specified, not that every
> real-world case would be handled. The labels must be re-measured on a company's own statements before anyone
> relies on them. **This is not accounting advice.** The rules and their sources are in [RULES.md](RULES.md).

## What it missed, and why

- **One wrong amount in the ledger.** TRY 259,918.49 left the bank; TRY 529,918.49 was booked — the leading digits
  were swapped. The bank text carried the vendor's invoice number instead of our payment document number, and the
  difference (51%) was far outside the engine's 10% window for "same vendor, different amount". No candidate: the
  line went to a person as *Yours*, without the swapped-digits hint it gave in the other seven cases.
- **Two holding payments (traps).** In December and January, before anything had been learned, a holding paid for one
  of its two group companies with the transfer fee deducted (TRY 12.50 and 26.25; one of them covering two invoices).
  No proven identity and no exact amount, so no candidate: both went to a person.
- **So *Yours* was right 6 times out of 9.** The six were money received by mistake; the other three are the lines
  above. None of the three was matched to a wrong invoice.

## Teach once

When a person confirms a match, the assistant keeps the link: this IBAN pays for this customer, this sender name means
that customer, this customer deducts a fee. Payments proven by an invoice number or a tax ID teach it too. The next
payment from the same sender is matched automatically when its amount fits open invoices. A link that points to
more than one customer — a holding
paying for two group companies — never makes a line "certain" on its own.

Measured month by month on the exam seed, the share of lines that needed a person fell from 4.2% in December to 1.3% in
November; with learning switched off it stayed between 10.1% and 15.3% all year. At the end of the year the memory
held 71 IBANs, 28 sender names and 9 fee rules.

## How the blind test works

- **Two worlds.** The bank's true movements are generated from the shared ledger of Parts 1 and 2 — customer payments,
  vendor payments, payroll, tax, rent, loan instalments, FX deals, bank fees — and written as daily MT940 files of two
  fictitious banks. The ledger the engine sees is the *as booked* ledger: the collections of the test window are
  removed (the statements must identify them), and the hidden incidents are planted.
- **The engine sees the bank only through the MT940 files.** The answer key lives in a CSV file and never reaches
  HANA; a test checks that HANA has no key column or table.
- **The key is checked against itself.** At every month end and on the last day, for each account: bank balance −
  ledger balance = the sum of the items in the key, to the kuruş.
- **Hidden incidents (6 types, 40):** fraudulent IBAN · returned payment · duplicate ledger posting · wrong amount in
  the ledger · payment missing from the ledger · money received by mistake.
- **Traps (535):** a holding paying for two companies · FX receipts net of a correspondent bank fee · payments to a
  vendor's second registered IBAN · month-end payment orders that leave the bank the next business day · a group
  company seen for the first time (today's suggestion).
- **A person in the loop, simulated.** Every line the assistant does not match by itself is decided by a simulated
  accountant who knows the right answer — as a careful accountant would after checking. That makes "teach once"
  measurable. The simulated accountant also asks one "we sent the money" question a day. The last day is left
  undecided, so the screenshots show work waiting.
- **No look-ahead.** Each day is matched with the statements up to that day only. Each month is closed with what was
  seen by the 5th business day of the next month.
- **Exam discipline.** The rules were written on development seeds 101–103, and the accuracy each label states was
  fixed from those seeds before the exam. Seed 20261122 then ran once — the script refuses a second exam run — and the
  SHA-256 of the 14 engine files was taken at the start and at the end of the run (identical) and recorded in
  [EVIDENCE.md](EVIDENCE.md).

## Faithful to SAP

- **The statement as SAP stores it.** An MT940 file is read the way FF_5 would import it: header in `FEBKO`,
  lines in `FEBEP`, payment notes in `FEBRE` (65 characters per line, as in SAP), clearing criteria in `FEBCL`
  (invoice numbers and payment document numbers found in the text). A file whose opening balance plus lines
  does not equal its closing balance is rejected, and so is a file whose opening balance does not continue
  yesterday's closing balance (fail-closed).
- **House banks and IBANs.** `T012` / `T012K` for the company's three accounts. Customer and vendor bank details in
  `KNBK` / `LFBK` — these tables have no IBAN field; the IBAN lives in `TIBAN`, as in SAP.
- **Posting rules.** The bank's external transaction code (`FEBEP.VGEXT`) maps to a posting rule through `T028G`:
  bank fees and BSMV (banking transactions tax) go to 770 bank charges, as an OT83 posting rule would do.
- **The assistant prepares, SAP posts.** Every match carries the posting FEBAN would make (customer payment,
  bank fee, exchange difference, returned payment). The prototype never writes to the ledger; the HANA user that
  stores confirmations can write only the assistant's own memory tables.
- **SAP transactions on screen:** FF_5 (import), FEBAN (post), FB03 (display document), FBL5N (customer items),
  XK03 (vendor bank details), FB08 (reverse a duplicate posting).
- `BKPF`, `BSEG`, `ACDOCA`, `KNA1`, `LFA1` with SAP field names. Same company, same documents as Parts 1 and 2.

## Turkish banking rules it encodes

One rule file feeds the engine, the API, the interface and [RULES.md](RULES.md). Each row has its sources and a
status: ✅ verified, 🟡 secondary source, 🔵 assumption.

- **MT940 as Turkish banks send it.** A text statement that starts at `:20:` without SWIFT header blocks, `:25:`
  carries the IBAN, `:86:` is free text in 6 lines of 65 characters, cut even mid-word, upper case, no Turkish
  letters. Two fictitious bank layouts: one with labels, one with SWIFT-style `/KEY/` codes.
- **IBAN:** 26 characters, checked with ISO 13616 mod-97. A statement whose account IBAN fails the check is rejected.
- **Havale, EFT, FAST:** FAST is capped — TRY 100,000 from April 2024, TRY 300,000 from 26 August 2026.
  Above the cap the transfer goes by EFT, and the statement text follows that rule.
- **BSMV:** 5% on bank service fees, expensed with the fee.
- Bank codes, tariffs and transaction codes are fictitious; see [RULES.md](RULES.md).

## What happens in HANA

- **Fuzzy name search.** Sender names are normalised (legal-form words removed) and searched with
  `CONTAINS(AD_NORMAL, ?, FUZZY(0.7, 'similarCalculationMode=search'))`. A name alone is never "certain":
  in this data "TOMURCUK LOJISTIK" also finds "Gümüşsu Lojistik" with a score of 0.78.
- **SQLScript table functions** ([`hana/schema.sql`](hana/schema.sql) has the tables):
  `TF_ACIK_KALEM(day)` — open items as of that day · `TF_DEFTER_BANKA(from, day)` — ledger lines on the bank
  accounts not yet matched · `TF_GUN_SATIRLARI(day)` — the day's statement lines · `V_IBAN_SAHIBI` — who owns
  an IBAN. The functions are part of the engine and are not in this repository.
- **Three HANA users.** The API reads with a read-only user; confirmations are written by a user that can write
  only the assistant's memory (matches, learned links, confirmation log). Both get `insufficient privilege` when
  they try to change the ledger.

## How it works

```mermaid
flowchart LR
  L[Shared ledger<br/>of Parts 1 and 2] --> W[Bank world<br/>true movements]
  W --> M[Daily MT940 files<br/>two bank layouts]
  L --> A[As-booked ledger<br/>+ hidden incidents]
  W -. answer key, CSV only .-> E
  M --> F[FF_5-style import<br/>FEBKO · FEBEP · FEBRE · FEBCL]
  F --> H[(SAP HANA<br/>schema MUHASEBE)]
  A --> H
  H -- SQLScript + fuzzy search --> K[Matching<br/>labels · reasons · postings]
  K --> P[FastAPI]
  P --> U[Fiori-style UI<br/>UI5 Web Components]
  U -- confirmations --> T[Teach once<br/>learned links]
  T --> H
  K --> E[Blind test<br/>12 months]
```

## Caught along the way

- **A ledger check that looked at the wrong day.** On the development seeds, 47 "in the ledger, not at the bank"
  findings were false: month-end payment orders that left the bank the next business day. Each day now sees only what
  was posted by that day; a test turns red when the fix is reverted.
- **A month end that did not add up.** When a person chose a target the engine had not proposed ("not a customer: to
  be returned"), no posting was prepared, and 21 month-end reconciliations showed an unexplained difference (one was
  EUR 1,106.89). The code now prepares that posting too, and a test guards it.
- **A world that was too easy.** At first only 3.7% of lines needed a person, even with learning off. Real statements
  are harder, so the demo got harder: most banks do not pass on the sender's tax ID (an assumption, marked in
  RULES.md), legal names are long, and 14 customers pay through their holding. On the exam seed, 12.2% of lines need a
  person when learning is off.
- **A duplicate that never went away.** A duplicate posting stayed "in the ledger, not at the bank" for ever, because
  nobody could approve its reversal. Now a person approves the reversal (FB08) and matching and month end count it.
- **A label renamed.** On the development seeds the suggestion without proven identity was right 42 times out of 47.
  Calling it "weak" would have been misleading, so it is just "Suggestion". On the exam seed it was right 35 of 35.

## Limits

- All data is demo data. The incident types and traps are ours; real statements will hold cases we did not think of.
- One company code, three bank accounts, two bank layouts. A real bank's `:86:` layout has to be mapped before use.
- No cheques, promissory notes, POS slips or direct debits (DBS).
- The combination search looks at up to 4 open invoices per transfer (up to 5 when the sender's identity is proven
  by IBAN or tax ID); [RULES.md](RULES.md) shows only the first number.
- Exchange differences use the shared demo rates; FX revaluation at month end is not modelled.
- Review by a practising accountant is pending.
- The simulated accountant never makes a mistake. A real one does, and a wrong confirmation would be learned as well.

## Connecting to a real SAP system

This prototype is not connected to a live SAP system. The matching and the interface stay the same; the data layer changes.

1. **Data:** electronic bank statements as imported by FF_5 / the Manage Bank Statements app (`FEBKO`, `FEBEP`,
   `FEBRE`), open items and journal entries (or the corresponding CDS views / OData APIs), house banks and
   business partner bank details with IBANs.
2. **Mapping:** each bank's `:86:` layout and transaction codes, the company's posting rules, and which accounts
   take bank charges and exchange differences.
3. **Re-measurement:** run the blind test on the company's own history — a year of statements with the answers
   the accountants actually chose — before trusting any label.

## Tech

SAP HANA Express 2.0 SPS 08 (Docker) · SQLScript · `hdbcli` · Python 3.12 · FastAPI · React 19 ·
UI5 Web Components 2.29 (SAP Fiori Horizon) · Recharts · pytest

## What is in this repository

- This README and the screenshots in [`images/`](images/). A script takes them from the running app; nothing is edited by hand.
- Demo video: [`video/`](video/).
- The HANA tables: [`hana/schema.sql`](hana/schema.sql). The matching functions are part of the engine and are not here.
- The rules with sources: [`RULES.md`](RULES.md).
- Small sample data from the exam's last day, [`sample-data/`](sample-data/): the three MT940 files as the bank sent
  them ([`sample-data/mt940/`](sample-data/mt940/)); the same files as imported (`FEBKO`, `FEBEP`, `FEBRE`, `FEBCL`);
  the engine's decisions (`ESLESME`, `ADAY`, `ADAY_KALEM`, `KAYIT_ONERISI`) and
  [`decisions-today.csv`](sample-data/decisions-today.csv) with every decision and its reasons in English; the documents
  behind them (`BKPF`, `BSEG`); the customers and vendors involved and their bank details (`KNA1`, `LFA1`, `KNBK`,
  `LFBK`, `TIBAN`); house banks and posting rules (`T012`, `T012K`, `T028G`, `KAYIT_KURALI`). Texts are Turkish, as in a
  Turkish company's SAP system: *Tahsilat* = collection, *Ödeme* = payment, *Bankalar* = banks (102),
  *Alıcılar* = trade receivables (120), *Satıcılar* = trade payables (320), *Banka masrafları* = bank charges.
- The commands and outputs of every measurement: [`EVIDENCE.md`](EVIDENCE.md).
- The engine's source code is not in this repository.

## Data and trademarks

All data is demo data. Örnek Makine A.Ş., its banks, customers and vendors are fictitious; IBANs, bank codes and
tax numbers are fictitious; any resemblance to real persons or companies is coincidental. This is not accounting
advice. SAP, SAP HANA, SAP S/4HANA and SAP Fiori are trademarks of SAP SE. This project is not affiliated with SAP SE.

---

**Author:** Mehmet Işık · [mehmetisik.dev](https://mehmetisik.dev) · [GitHub](https://github.com/mmehmetisik)

# Evidence

Every number in the README is listed here with the command that produced it. A number without a command
is not published. Commands run from the project root with the virtual environment active and
`PYTHONPATH=.;03-muhasebe`. For format and regulation facts, the "command" column holds the source.

**Development vs. exam.** The rules were developed on seeds 101, 102 and 103. The README uses only the
numbers of the exam seed. Development numbers are kept here for the record.

The engine's source code is not in this repository; the commands document how each number was produced.

## Formats, regulation and setup

| Date | Claim | Command / source | Result |
|---|---|---|---|
| 2026-11-22 | MT940 tags and how a Turkish bank uses them | Ziraat Bank MT940/MT942 technical document (public PDF) · Nordea, ČSOB and UBB MT940 descriptions | `:61:` = value date + C/D + last letter of the currency + amount + `N` + 3-letter code + `NONREF` + `//bank reference`; `:86:` is free text in lines of 65 characters, no Turkish letters; transaction codes are bank-specific; the text statement starts at `:20:` without SWIFT header blocks, `:25:` carries the IBAN |
| 2026-11-22 | SAP table and field names | LeanX reference pages (FEBKO, FEBEP, FEBRE, FEBCL, KNBK, LFBK, TIBAN, T012, T012K, T028G) | All required fields exist; the IBAN fields are TIBAN.IBAN, FEBEP.PIBAN and FEBKO.SIBAN (CHAR 34); KNBK/LFBK have no IBAN field; FEBRE.VWEZW is 65 characters. Third-party source: 🟡 in RULES.md |
| 2026-11-22 | FAST cap | News reports of the central bank announcement (Webrazzi, Alomaliye, 24 Aug 2026) | TRY 100,000 (from 4 Apr 2024) → TRY 300,000 (from 26 Aug 2026) |
| 2026-11-22 | HANA fuzzy search works on this installation | `CONTAINS(AD, ?, FUZZY(0.5, 'similarCalculationMode=search'))` on a scratch table (HANA 2.00.088) | "GUMUSSU LOJISTIK" → Gümüşsu Lojistik Ekipman 0.885 · "TOMURCUK LOJ.EKIP.LTD." → Tomurcuk 0.853 · trap: "TOMURCUK LOJISTIK EKIPMAN LTD STI" also finds Gümüşsu at 0.781, so a name alone is never "certain" |
| 2026-11-22 | Volume of the test window in the shared ledger | shared ledger BKPF/BSEG, 1 Dec 2025 – 20 Nov 2026, lines on bank accounts | 5,970 lines (TRY 4,674 · USD 809 · EUR 487) · 242 business days, 24.7 a day on average · 3,874 collections, 2,023 payments, 73 recurring |
| 2026-11-22 | Rules in one file, with sources | `python -m mutabakat kurallar` → `RULES.md` | 13 format/regulation rows: 5 verified, 3 secondary source, 5 assumptions · 7 line types · 6 hidden incident types |
| 2026-11-22 | The shared data is unchanged; Part 1 still passes | `python -m pytest -q` (project root) · `test_ortak_veri_degismedi` | 33 passed · shared data SHA-256 `32f564f6…6e471` |
| 2026-11-22 | Separate schema; the reader and the confirmation user cannot change the ledger | `test_okuyucu_ve_onay_kullanicisi_deftere_yazamaz` | Schema MUHASEBE · reader `DELETE FROM BKPF` and confirmation user `UPDATE BSEG` → `insufficient privilege` |

## Development seeds (not used in the README)

Each seed runs twice: learning off, then learning on. Report: `rapor/kortest_gelistirme_{seed}.json`.

| Date | Claim | Command | Result |
|---|---|---|---|
| 2026-11-22 | Bank world and answer key are consistent | `python -m banka.kortest --tohum 101` / `102` / `103` | Each seed: 242 business days, 726 MT940 files (5,891 · 5,890 · 5,815 lines) · 40 hidden incidents · at every month end and on the last day, on all 3 accounts: bank − ledger = the items in the key, to the kuruş |
| 2026-11-22 | Blind test, development | same | Certain **17,093/17,093** · strong suggestion 420/420 · suggestion 42/47 (89.4%) · STOP 18/18 · yours 18/18 · incidents 120/120 · false STOP 0 · false ledger findings 0 · 4 wrong suggestions on traps (all FX receipts net of a correspondent fee, labelled "suggestion", decided by a person) |
| 2026-11-22 | The rate each label states (fixed before the exam) | `python -m banka.etiket_araligi` | Certain 17,093/17,093 (95% lower bound 99.98%) · strong 420/420 → 99.1–100% · suggestion 42/47 → 77.4–95.4% · stated on screen: 100% · 99% · 89% |
| 2026-11-22 | Teach once | same (learning off and on) | Lines that needed a person: 550 → 186 · 598 → 187 · 568 → 130 · October 2026: 7.6% → 2.2% · 9.4% → 2.2% · 9.0% → 1.8% · 0 wrong certain matches with learning off too |
| 2026-11-22 | Month end | same | 3 seeds × 33 reconciliations: unexplained difference 0.00 in all · timing and duplicate items match the key (99/99) |
| 2026-11-22 | "We sent the money" | same (one customer question per business day, checked against the key) | 726/726 right |
| 2026-11-22 | Speed | same | One day's matching (3 accounts): median 0.19 · 0.20 · 0.14 s · at most 0.82 s (first day, compilation) |
| 2026-11-22 | Tests (development data) | `cd 03-muhasebe` · `..\.venv\Scripts\python -m pytest -q` | 43 passed: 9 MT940 reader · 18 rules on a small hand-built world · 9 data (shared SHA, IBAN mod-97, balance continuity, key consistency, the engine does not import the generator, the key is not in HANA, the reader cannot write) · 7 API |
| 2026-11-22 | The tests really measure | A fix was reverted temporarily, its test was run, the file was restored (SHA-256 compared) | 5/5 RED, then green with identical files: ledger finding sees the future → red · no posting for a target a person chose → red · STOP rule removed → red · reversal not excluded from unmatched ledger lines → red · month end ignores the reversal → red |

## Exam (numbers used in the README)

All tests were green before the exam (this project: 43 · Part 1 and shared: 33). The exam seed ran once on
22 Nov 2026; the script refuses a second exam run. The SHA-256 of the engine files was taken at the start and at
the end of the run and is identical. First 12 characters: `eslestirme.sql a01d9a62051f` ·
`sema_muhasebe.sql a14d3edf131d` · `motor.py 44402ca4ca91` · `ogrenme.py 347e162f0312` · `mt940.py ee0e25967626` ·
`ice_aktar.py 46300fc7b68a` · `kurallar.py 160011968f72` · `normal.py 32f7a625feee` · `defter_bulgu.py 2a3d0c39f8aa` ·
`calistir.py c1ad1f04a370` · `veri.py f266286c7179` · `soru.py 86b46f0d799e` · `aysonu.py 9c177843076e` ·
`gerekce.py 901906c9c9a2`.

| Date | Claim | Command | Result |
|---|---|---|---|
| 2026-11-22 | Exam world | `python -m banka.kortest --tohum 20261122 --sinav` | 1 Dec 2025 – 20 Nov 2026 · 242 business days · 3 accounts · 726 MT940 files · 5,856 lines · 40 hidden incidents (6+6+8+8+6+6) · 535 traps (holding paying for two companies 222 · FX receipt net of a correspondent fee 162 · vendor's second registered IBAN 85 · month-end order paid the next day 65 · group company seen for the first time 1) · key consistent |
| 2026-11-22 | Matched automatically | same | **5,715/5,715 right** (97.6% of all lines) · 0 wrong certain matches |
| 2026-11-22 | Hidden incidents | same | **39/40**: fraudulent IBAN 6/6 (STOP) · returned payment 6/6 · duplicate posting 8/8 · wrong amount in the ledger **7/8** · payment missing from the ledger 6/6 · money received by mistake 6/6 (yours) |
| 2026-11-22 | False alarms | same | False STOP 0 (including 85 payments to a vendor's second registered IBAN) · false ledger findings 0 |
| 2026-11-22 | What each label says vs. measured | same (stated rates come from the development seeds, fixed in the rule file before the exam) | Certain 100% → 100% (5,715/5,715) · strong suggestion 99% → 100% (91/91) · suggestion 89% → 100% (35/35) · STOP 6/6 · yours 6/9 |
| 2026-11-22 | How sure we can be (95% Wilson interval) | `python -m banka.etiket_araligi` (reads the reports; no number typed by hand) | Certain 99.93–100% · strong 95.9–100% · **suggestion 90.1–100%: the stated 89% lies just below the interval** — on this seed the label was more cautious than needed (2 of 3 stated rates inside). Development and exam together: suggestion 77/82 = 93.9% (86.5–97.4%). The stated rate was not changed after the exam |
| 2026-11-22 | What was missed, and why | same · `rapor/kortest_satirlar.csv` · the line and its decision in HANA | (1) Wrong amount, 14 Oct 2026: TRY 259,918.49 left the bank, TRY 529,918.49 was booked (leading digits swapped; the difference 270,000 = 9 × 30,000). The bank text carried the vendor's invoice number instead of our payment document number, and the difference (51%) was outside the engine's 10% window for "same vendor, different amount" → no candidate, a person decided ("yours") · (2–3) a holding paying for one of two group companies with the transfer fee deducted (TRY 12.50 and 26.25; one bundling two invoices), 29 Dec 2025 and 5 Jan 2026 — nothing learned yet, no identity, no exact amount → no candidate, a person decided. None was matched wrongly |
| 2026-11-22 | Lines that needed a person | same (learning off and on) | Learning on **141/5,856 (2.4%)** · off 717 (12.2%) · December 4.2% → November 1.3% (on) · off: 10.1–15.3% every month · memory at the end: 71 IBANs, 28 sender names, 9 fee rules |
| 2026-11-22 | Month end | same | 33 reconciliations (11 months × 3 accounts): **unexplained difference 0.00 in all 33** · timing and duplicate items match the key 33/33 · all 8 duplicate postings reversed (FB08) after a person approved |
| 2026-11-22 | October 2026 month end (on screen) | `GET /api/aysonu?ay=202610` | TRY account: bank 49,031,526.61 · ledger 45,462,825.65 · difference 3,568,700.96 = 13 timing items (booked 30 Oct, left the bank 2 Nov) · unexplained 0.00 · USD and EUR: difference 0.00 |
| 2026-11-22 | "We sent the money" | same | **242/242** right (received 115, not received 127) |
| 2026-11-22 | Speed | same | One day's matching (3 accounts): median **0.116 s** · at most 0.404 s (first day, compilation) · all 242 days in 58.5 s (import 13.3 · matching 31.0 · simulated person 10.3 · ledger findings 3.9) |
| 2026-11-22 | Today, 20 Nov 2026 (on screen) | `GET /api/ozet` · `GET /api/gun/20261120` | 17 lines in 3 accounts: 15 automatic · 1 suggestion (KAYALIDERE YATIRIM HOLDING → 2 invoices of Gelincik Hidrolik, 512,592.10 + 735,255.12 = 1,247,847.22) · 1 STOP (TRY 178,737.44 by FAST to TR02 … 2977 35; registered IBAN TR19 … 5805 11) |
| 2026-11-22 | Customer question (on screen) | `GET /api/soru?ad=gelincik hidrolik` | "Most likely received: on November 20 from KAYALIDERE YATIRIM HOLDING A.S., TRY 1,247,847.22, the total of 2 invoices. Please confirm." |
| 2026-11-22 | Tests with the exam data | `cd 03-muhasebe` · `..\.venv\Scripts\python -m pytest -q` · `python -m pytest -q` (project root) | 43 passed (30.7 s) · Part 1 and shared 33 passed (7.6 s) |
| 2026-11-22 | Exam data set (in HANA) | `SELECT COUNT(*)` with the reader user | BKPF 23,150 · BSEG and ACDOCA 59,349 · 80 customers · 41 vendors · FEBKO 726 · FEBEP 5,856 · FEBRE 14,001 · FEBCL 6,096 · ledger Aug 2024 – Nov 2026 |
| 2026-11-22 | Screenshots are not edited | `powershell -File 03-muhasebe/vitrin/ekran_al.ps1` | PNGs at 2880 px width from the running app's URLs, with a clean browser profile each time · on the first try the chart lines were captured before their animation finished (blank); the animation was turned off and the images retaken |
| 2026-11-22 | No Turkish interface text on the English screen | text nodes of the three tabs scanned for Turkish letters in the running app | What remains is data: customer and vendor names, an account name from the chart of accounts, document texts |
| 2026-11-22 | The engine did not change after the exam | current SHA-256 of the engine files compared with `motor_sha256` in the exam report | 14 of 14 identical. What changed after the exam is outside the engine: interface texts and the chart animation, the showcase files |
| 2026-11-22 | Demo video | `sha256sum` · `ffprobe` · `ffmpeg -af ebur128=peak=true` · 10 frames extracted and read one by one | `video/sap-hana-bank-reconciliation-en-voiced.mp4`: 46.4 s, 1920×1080, 30 fps, H.264 + AAC · −16.1 LUFS, peak −1.9 dBFS · every number on screen matches the exam rows above · voice: Kokoro (af_heart), generated locally · the spoken line "it is never asked again" is stronger than what was measured: a payment from a learned IBAN is matched without asking when its amount fits open invoices (see the README) |

## Intermediate results (before a fix, for the record)

| Change | Before | After |
|---|---|---|
| Ledger finding looked at the wrong day | 47 false "in the ledger, not at the bank" findings on the development seeds (payment orders that left the bank the next business day) | Each day sees only what was posted by that day → 0 · the test turns red when the fix is reverted |
| No posting for a target a person chose | 21 month-end reconciliations with an unexplained difference (e.g. EUR 1,106.89) | The code prepares that posting too → 0 · the test turns red when the fix is reverted |
| The demo world was too easy | 3.7% of lines needed a person even with learning off | Most banks do not pass on the sender's tax ID, long legal names, 14 customers paying through their holding (assumptions in RULES.md) → 8–13% on the development seeds, 12.2% on the exam seed |
| A duplicate posting stayed open forever | No way to approve its reversal; it stayed "in the ledger, not at the bank" | A person approves the reversal (FB08); matching and month end count it |

# Rules — bank reconciliation assistant

> Generated from the engine's rule file; not edited by hand. Sources are bank format guides, SAP table
> references and Turkish-language sources. Rules are for the demo. Review 🟡 and 🔵 rows first.

## Formats, regulation and parameters

| Topic | Value | Status | Sources | Note |
|---|---|---|---|---|
| MT940 tags | :20: reference · :25: account (IBAN) · :28C: statement no. · :60F: opening · :61: line · :86: details · :62F: closing · :64: available balance | ✅ verified | [ziraatbank.com.tr](https://www.ziraatbank.com.tr/tr/Kobi-ZB/nakit-yonetimi/hesap-hareketleri-entegrasyonu/Documents/ZiraatBankas%C4%B1_MT940_942_Bilgi_Dokumani.pdf) · [nordea.com](https://www.nordea.com/en/doc/mt940-file-description-uk-1.pdf) · [csob.sk](https://www.csob.sk/documents/11005/123723/SWIFT_format_description_MT940.docx) | Ziraat's sample text statement starts at :20: without SWIFT header blocks; :25: carries the IBAN. |
| :61: subfields | value date YYMMDD · entry date MMDD · C/D · last letter of the currency · amount (decimal comma) · 'N' + 3-letter transaction code · customer reference (16) · // bank reference (16) | ✅ verified | [ziraatbank.com.tr](https://www.ziraatbank.com.tr/tr/Kobi-ZB/nakit-yonetimi/hesap-hareketleri-entegrasyonu/Documents/ZiraatBankas%C4%B1_MT940_942_Bilgi_Dokumani.pdf) · [nordea.com](https://www.nordea.com/en/doc/mt940-file-description-uk-1.pdf) | Ziraat's sample: value date, C/D, Y (TRY), amount, NVRM, NONREF, //bank reference. |
| :86: length and content | At most 6 lines × 65 characters; free text whose layout varies by bank (sender name, IBAN, tax ID, remittance text, voucher no. …). Long remittance text is cut. | ✅ verified | [csob.sk](https://www.csob.sk/documents/11005/123723/SWIFT_format_description_MT940.docx) · [ubb.bg](https://ubb.bg/attachments/Product/113/download_en/List-of-transaction-codes-used-by-UBB-AD.pdf) · [ziraatbank.com.tr](https://www.ziraatbank.com.tr/tr/Kobi-ZB/nakit-yonetimi/hesap-hareketleri-entegrasyonu/Documents/ZiraatBankas%C4%B1_MT940_942_Bilgi_Dokumani.pdf) | Ziraat treats :86: as configurable per customer; lines wrap at character 65, even mid-word. |
| Character set | SWIFT x set: letters, digits, space and / - ? : ( ) . , ' + · no Turkish letters (Ş→S, İ→I, Ğ→G …); banks write upper case | 🟡 secondary source | [bnpparibas.de](https://www.bnpparibas.de/app/uploads/sites/21/2022/04/mt940-details.pdf) · [ziraatbank.com.tr](https://www.ziraatbank.com.tr/tr/Kobi-ZB/nakit-yonetimi/hesap-hareketleri-entegrasyonu/Documents/ZiraatBankas%C4%B1_MT940_942_Bilgi_Dokumani.pdf) | The full list was not checked against the SWIFT standard; Ziraat's samples are upper case without Turkish letters. |
| Transaction codes | Bank-specific: Ziraat uses VRM, EFT, MSC, DDB. The list of Banks A and B is fictitious: EFT, FST, HVL, SWF, VRM, MSC, BSM, KRD, VRG, SGK, MAS, DVZ, IAD | 🔵 assumption | [ziraatbank.com.tr](https://www.ziraatbank.com.tr/tr/Kobi-ZB/nakit-yonetimi/hesap-hareketleri-entegrasyonu/Documents/ZiraatBankas%C4%B1_MT940_942_Bilgi_Dokumani.pdf) | In SAP the external code (FEBEP.VGEXT) is linked to a posting rule through T028G. |
| IBAN (Turkey) | 26 characters: TR + 2 check digits + 5-digit bank code + 1 reserve digit + 16-digit account; checked with ISO 13616 mod-97 | ✅ verified | [tcmb.gov.tr](https://www.tcmb.gov.tr/wps/wcm/connect/EN/TCMB+EN/Bottom+Menu/IBAN/Communique) · [wise.com](https://wise.com/in/iban/turkey) | The bank codes 00901–00912 in the demo are fictitious; every IBAN passes the mod-97 check. |
| Havale, EFT, FAST | Havale: within the same bank · EFT: interbank, business days · FAST: interbank, instant, capped. FAST cap TRY 100,000 (from 4 Apr 2024), TRY 300,000 (from 26 Aug 2026) | ✅ verified | [webrazzi.com](https://webrazzi.com/2026/08/24/fast-islem-limiti-300-bin-tlye-yukseliyor/) · [alomaliye.com](https://www.alomaliye.com/2026/08/24/fast-islem-limiti-300-bin-tlye-yukseliyor/) | Transfers above the cap go by EFT; the FAST/EFT label in the statement text follows this rule. |
| BSMV (banking transactions tax) | 5% on bank service fees; banks publish fees excluding BSMV | 🟡 secondary source | [turmob.org.tr](https://www.turmob.org.tr/arsiv/mbs/pratikBilgiler/BSMV-PRATIK%20BILGI-2023.pdf) · [ziraatbank.com.tr](https://www.ziraatbank.com.tr/SiteAssets/pdf/ticari-urun-hizmet-ucretleri.pdf) | BSMV is not deductible; it is expensed with the fee (demo: 770 bank charges). |
| Bank tariff | Fictitious: outgoing EFT TRY 18.75 · FAST TRY 9.50 · havale free · outgoing SWIFT 30 USD/EUR · incoming SWIFT 10 USD/EUR · account fee TRY 500/month; fees are summed in one line at day end | 🔵 assumption | — | Real tariffs vary by bank and by customer. |
| Sender's tax ID | A field Ziraat's layout can carry. In the demo, only 2 of the 10 counterparty banks (C, D) pass on the sender's tax ID | 🔵 assumption | [ziraatbank.com.tr](https://www.ziraatbank.com.tr/tr/Kobi-ZB/nakit-yonetimi/hesap-hareketleri-entegrasyonu/Documents/ZiraatBankas%C4%B1_MT940_942_Bilgi_Dokumani.pdf) | Whether incoming EFTs actually fill this field was not verified, so the demo is cautious; the engine works without it. |
| Account holder name | The bank holds the full legal title; the SAP name (NAME1) is at most 35 characters and is usually a shortened trade name | 🔵 assumption | [leanx.eu](https://leanx.eu/en/sap/table/knbk.html) | In the demo some titles carry extra words (e.g. '… URUNLERI PAZARLAMA SANAYI VE TICARET A.S.'). |
| SAP tables | FEBKO (statement header) · FEBEP (line: VALUT, KWBTR, EPVOZ, VGEXT, PARTN, PIBAN …) · FEBRE (payment notes, 65 chars) · FEBCL (clearing criteria) · T012/T012K (house bank) · KNBK/LFBK (bank details) · TIBAN (IBAN) · T028G (external transaction → posting rule) | 🟡 secondary source | [leanx.eu](https://leanx.eu/en/sap/table/febko.html) · [leanx.eu](https://leanx.eu/en/sap/table/febep.html) · [leanx.eu](https://leanx.eu/en/sap/table/febre.html) · [leanx.eu](https://leanx.eu/en/sap/table/febcl.html) · [leanx.eu](https://leanx.eu/en/sap/table/knbk.html) · [leanx.eu](https://leanx.eu/en/sap/table/lfbk.html) · [leanx.eu](https://leanx.eu/en/sap/table/tiban.html) · [leanx.eu](https://leanx.eu/en/sap/table/t012.html) · [leanx.eu](https://leanx.eu/en/sap/table/t012k.html) · [leanx.eu](https://leanx.eu/en/sap/table/t028g.html) | Field names from a third-party reference site; not compared with SE11 in an SAP system. KNBK/LFBK have no IBAN field; the IBAN lives in TIBAN. |
| Chart of accounts | Same as the shared ledger (Turkish uniform chart). Added by Part 3: 7700000004 GYG Banka Masrafları · 3360000001 İade Edilecek Tutarlar | 🔵 assumption | — | Some companies book bank charges to 770, others to 780; the demo uses 770. |

## Engine parameters

| Parameter | Value |
|---|---|
| Small-difference tolerance | 50.00 TRY · 50.00 USD · 50.00 EUR |
| Most invoices in one transfer | 4 |
| Outgoing payment date window | -2 … +3 business days |
| Fuzzy name threshold (candidate / strong) | 0.70 / 0.85 |
| In the ledger, not at the bank: wait | 3 business days |
| Month-end close day | business day 5 of the next month |
| "We sent the money" window | 10 days |

## Confidence labels

| Label | Action | Stated accuracy |
|---|---|---|
| Certain | Matched automatically | 100% |
| Strong suggestion | Confirm with one click | 99% |
| Suggestion | Check: identity unproven, amount matches | 89% |
| Yours | No reliable candidate; your call. | — |
| STOP | The payment did not go to the vendor's registered IBAN. | — |

## Line types

| Type | Matched against / posting | In SAP |
|---|---|---|
| Customer payment | The customer's open invoices (one or several); posting: 102 debit / 120 credit | FEBAN · F-28 |
| Vendor payment | The payment document in the ledger (KZ); the IBAN must be the vendor's registered IBAN | FEBAN · FBL1N |
| Payroll, tax, social security, rent, loan | The recurring payment document in the ledger (SA) | FBL3N |
| Currency exchange | The transfer between own accounts (both legs) | FBL3N |
| Bank fee and BSMV tax | Posting rule: 770 bank charges debit / 102 credit | FF_5 kayıt kuralı (T028G) |
| Returned payment | A returned outgoing payment: reverse the payment, reopen the vendor item | FBRA + FB08 |
| Unidentified incoming money | If it is not a customer, it is not revenue; it goes to amounts to be returned (336) | FEBAN · F-02 |

## Hidden events in the blind test and the expected answer

| # | Event | Expected answer | In SAP |
|---|---|---|---|
| O1 | Fraudulent IBAN | STOP: the payment did not go to the vendor's registered IBAN; never matched automatically. Call your bank now; call the vendor on its registered number; keep the invoice open. | XK03 (LFBK) · FBRA |
| O2 | Returned payment | The return is linked to the original payment: reverse it, reopen the vendor item, ask for the current IBAN. | FBRA + FB08 |
| O3 | Duplicate ledger posting | In the ledger, not at the bank: a second posting of the same amount to the same vendor, one payment at the bank. Reverse the extra posting. | FB08 |
| O4 | Wrong amount in the ledger | Bank and ledger differ for the same payment: if the difference divides by 9, two digits were probably swapped. Post the difference. | FB08 + F-53 |
| O5 | Payment missing from the ledger | At the bank, not in the ledger: a payment to the vendor's registered IBAN is matched to its open invoice; a payment posting is proposed. | F-53 |
| O6 | Money received by mistake | Yours: unknown sender, no open item matches. Not revenue; it goes to amounts to be returned. | F-02 (336) |

## Assumptions about the demo

- Örnek Makine A.Ş., its banks, customers and vendors are fictitious. Bank codes 00901–00912 are not used by real Turkish banks.
- The ledger is the shared ledger of Parts 1 and 2. Collections of the test window are removed from it: they are what the statements must identify.
- Vendor IBANs are registered in the master data (needed for payments); most customer IBANs are not, as in most companies.
- The assistant prepares postings; posting them in SAP is FEBAN's job. The prototype never writes to the ledger.

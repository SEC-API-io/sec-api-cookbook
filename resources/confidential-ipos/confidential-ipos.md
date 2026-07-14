# Confidential IPOs: What They Are & How to Get the Data

A **confidential IPO** is a process in which a company submits a **draft registration statement (DRS)** — typically a draft **Form S-1** — to the SEC for **non-public review** before any portion becomes visible on EDGAR. The issuer and the SEC's **Division of Corporation Finance** exchange comment letters confidentially. The S-1 is filed publicly when the company is ready to market the offering.

Introduced for emerging growth companies by the **JOBS Act (2012)** under **Securities Act §6(e)**, and extended to **all issuers** by an SEC Division of Corporation Finance accommodation in **July 2017**, the confidential route is now a default first step for large IPOs. In June 2026 alone, **Anthropic** (June 1), **OpenAI** (June 9), and **SpaceX** (filed confidentially in April; [public S-1 on May 20](https://edgar-mirror.sec-api.io/1181412/000162828026021860/filename1.htm)) all used it.

## Purpose & Rules of Confidential IPOs

- **Confidential treatment defers disclosure; it does not replace it.** Upon public filing, the S-1 must contain audited financials, risk factors, MD\&A, use of proceeds, capitalization table, and voting-power breakdown — the full prospectus.
- The three stages carry distinct legal meaning:
  - **Submitted** — issuer _submits_ a _draft_ (DRS); non-public.
  - **Reviewed** — SEC issues comment letters; amendments filed as DRS/A; non-public.
  - **Published** — issuer _publicly files_ the S-1; financials become public.
- **Eligibility:** since the 2017 expansion, available to all issuers regardless of size or EGC status; 2024–25 accommodations extended it to de-SPAC targets and most follow-on offerings.
- **Rationale:** competitive protection (sensitive economics stay private until near-pricing), optionality (a DRS commits to no timeline and may be abandoned without ever disclosing financials), and reduced market-fluctuation exposure.

### How Confidential IPOs Differ From Traditional IPOs

The document set is identical; the distinction is the _timing_ of public disclosure.

|                          | Traditional IPO                   | Confidential IPO                             |
| ------------------------ | --------------------------------- | -------------------------------------------- |
| **First S-1 visibility** | Public from initial filing        | Confidential until ready to market           |
| **SEC review**           | Public (UPLOAD / CORRESP)         | Private (shared when company publicly files) |
| **Competitive exposure** | Extended public scrutiny          | Deferred until near pricing                  |
| **Commitment**           | Public filing signals firm intent | May be withdrawn, financials never disclosed |
| **Disclosure standard**  | Full S-1                          | **Identical full S-1** — timing only         |

### Registered Offering vs. Exempt Offering

Confidential IPOs are frequently conflated with exempt offerings; the two are opposites.

|                | Registered Offering (IPO)        | Exempt Offering                                   |
| -------------- | -------------------------------- | ------------------------------------------------- |
| **Basis**      | Securities Act of 1933           | Relies on an exemption from registration          |
| **Form**       | S-1 (or F-1 for foreign issuers) | Form D (Reg D), Form 1-A (Reg A), Form C (Reg CF) |
| **Disclosure** | Full prospectus mandatory        | Limited; defined by the exemption                 |
| **Audience**   | General public                   | Accredited / qualified investors                  |

A company's **Form D history is the public record of its private capital formation**; a confidential S-1 submission signals the transition from the exempt regime into the registered one. Anthropic's $65B Series H, for example, generates a Form D record while the company remains private.

**SpaceX** filed its [first **Form D** in 2019](https://edgar-mirror.sec-api.io/1181412/000118141219000001/xslFormDX01/primary_doc.xml) to raise approximately $500 million, well in advance of any public IPO process; numerous additional Form D filings followed thereafter. The pattern is instructive: capital formation through Form D private placements can precede a confidential IPO submission by years, making the Form D record an early indicator of an issuer's potential trajectory toward the public market. [Refer to the Form D registrations search for more examples.](https://sec-api.io/data-browser/form-d/million-dollar-plus).

## IPO Steps: From Offering to Traded Shares

### 1. Pre-Filing Phase

**What it is:** The private preparation and confidential-review period — the company organizes its corporate structure, assembles disclosure, and (in a confidential IPO) submits a draft registration statement for non-public SEC review before anything appears on EDGAR.

**Filings:**

- **[DRS](https://sec-api.io/data-browser/query-api?query=formType%3A%22DRS%22&from=0&size=50&sort=%5B%7B%22filedAt%22%3A%7B%22order%22%3A%22desc%22%7D%7D%5D)** — draft registration statement, confidentially submitted (non-public)
- **[DRS/A](https://sec-api.io/data-browser/query-api?query=formType%3A%22DRS%22&from=0&size=50&sort=%5B%7B%22filedAt%22%3A%7B%22order%22%3A%22desc%22%7D%7D%5D)** — amended drafts responding to SEC staff comments (non-public)
- **[8-K](https://sec-api.io/data-browser/query-api?query=formType%3A%228-K%22&from=0&size=50&sort=%5B%7B%22filedAt%22%3A%7B%22order%22%3A%22desc%22%7D%7D%5D)** (optional) — optional voluntary announcement of intent
- **[Form D](https://sec-api.io/data-browser/query-api?query=formType%3A%22D%22&from=0&size=50&sort=%5B%7B%22filedAt%22%3A%7B%22order%22%3A%22desc%22%7D%7D%5D)** (optional) — frequently filed years earlier for the private capital rounds that precede the IPO

**Actors:** Issuer management and board; lead underwriters/bookrunners (engaged early to structure); issuer and underwriter legal counsel; independent auditor (preparing audited financials); SEC Division of Corporation Finance (non-public review).

The **confidential vs. traditional IPO** distinction lives almost entirely in **Stage 1** — a traditional IPO has no private DRS sub-phase and goes public at the S-1 from day one. Stages 2–4 are essentially identical for both routes.

### 2. Public Phase & Review

**What it is:** The DRS filings, which includes the S-1, is released to the public, making the full prospectus visible on EDGAR. SEC comment-and-amendment process continues in public until the disclosure is cleared.

**Filings:**

- **[S-1](https://sec-api.io/data-browser/query-api?query=formType%3A%22S-1%22&from=0&size=50&sort=%5B%7B%22filedAt%22%3A%7B%22order%22%3A%22desc%22%7D%7D%5D)** — public registration statement (full prospectus: business, risk factors, MD\&A, audited financials, use of proceeds, capitalization)
- **[S-1/A](https://sec-api.io/data-browser/query-api?query=formType%3A%22S-1%2FA%22&from=0&size=50&sort=%5B%7B%22filedAt%22%3A%7B%22order%22%3A%22desc%22%7D%7D%5D)** — amendments; later amendments add the price range and the underwriting agreement (**Exhibit 1.1**); **Exhibit 5.1** legal opinion and **Exhibit 23** auditor consent are attached here
- **[UPLOAD / LETTER / CORRESP](https://sec-api.io/data-browser/query-api?query=formType%3ACORRESP+OR+formType%3ALETTER&from=0&size=50&sort=%5B%7B%22filedAt%22%3A%7B%22order%22%3A%22desc%22%7D%7D%5D)** — SEC comment letters, issuer responses (released publicly after review closes)
- **[FWP](https://sec-api.io/data-browser/query-api?query=formType%3AFWP&from=0&size=50&sort=%5B%7B%22filedAt%22%3A%7B%22order%22%3A%22desc%22%7D%7D%5D)** — free writing prospectus, supplemental marketing material during the roadshow

The registration statement must be public **at least 15 days before the roadshow** begins.

**Actors:** Issuer and counsel (drafting and responding); SEC staff (public comment letters); underwriting syndicate (finalizing terms); auditor (consent); the company's management on the roadshow.

### 3. Effectiveness & Listing

**What it is:** The SEC declares the registration effective, the offering is priced, the securities are registered for exchange trading, and the stock begins to trade.

**Filings:**

- **[8-A12B](https://sec-api.io/data-browser/query-api?query=formType%3A%228-A12B%22&from=0&size=50&sort=%5B%7B%22filedAt%22%3A%7B%22order%22%3A%22desc%22%7D%7D%5D)** (Form 8-A) — registers the class of securities under Exchange Act §12(b) for listing on the national exchange
- **[CERT](https://sec-api.io/data-browser/query-api?query=formType%3ACERT&from=0&size=50&sort=%5B%7B%22filedAt%22%3A%7B%22order%22%3A%22desc%22%7D%7D%5D)** — the exchange's certification that listing has been approved
- **[EFFECT](https://sec-api.io/data-browser/query-api?query=formType%3AEFFECT&from=0&size=50&sort=%5B%7B%22filedAt%22%3A%7B%22order%22%3A%22desc%22%7D%7D%5D)** — SEC notice that the registration statement is effective
- **[424B4](https://sec-api.io/data-browser/query-api?query=formType%3A424B4&from=0&size=50&sort=%5B%7B%22filedAt%22%3A%7B%22order%22%3A%22desc%22%7D%7D%5D)** — final prospectus, locking in the offering price and share count
- **[Form 3](https://sec-api.io/data-browser/query-api?query=formType%3A3+AND+NOT+formType%3AS&from=0&size=50&sort=%5B%7B%22filedAt%22%3A%7B%22order%22%3A%22desc%22%7D%7D%5D)** — initial beneficial-ownership statements by insiders, at effectiveness

The public filing must be on EDGAR at least 48 hours before the requested effective time (where there is no roadshow).

**Actors:** SEC (declares effectiveness); the exchange — NYSE or Nasdaq (certifies listing, assigns ticker, e.g. SpaceX → SPCX); lead underwriters (price the deal, allocate, exercise the greenshoe / over-allotment option); transfer agent (takes over the share register); insiders (Form 3).

### 4. Post-IPO & Ongoing Requirements

**What it is:** Once public, the company enters the continuous-reporting regime and registers shares for employee plans, while insiders begin reporting transactions and the lock-up runs its course.

**Filings:**

- **[S-8](https://sec-api.io/data-browser/query-api?query=formType%3A%22S-8%22&from=0&size=50&sort=%5B%7B%22filedAt%22%3A%7B%22order%22%3A%22desc%22%7D%7D%5D)** — registers shares underlying employee equity plans (immediately effective, filed soon after listing)
- **[Form 4](https://sec-api.io/data-browser/query-api?query=formType%3A4+AND+NOT+formType%3AS&from=0&size=50&sort=%5B%7B%22filedAt%22%3A%7B%22order%22%3A%22desc%22%7D%7D%5D)** — changes in insider ownership, within two business days of each transaction
- **[Form 24F-2NT](https://sec-api.io/data-browser/query-api?query=formType%3A%2224F-2NT%22&from=0&size=50&sort=%5B%7B%22filedAt%22%3A%7B%22order%22%3A%22desc%22%7D%7D%5D)** — shares sold and registration fees (for continuous offerings)
- **(ongoing requirements) 10-Q / 10-K** — quarterly and annual reports (20-F for foreign issuers)
- **(ongoing requirements) 8-K** — material event disclosures going forward

Begins immediately at listing and is continuous. The customary **180-day lock-up** restricts insider selling for the first \~6 months; first 10-Q follows the first full quarter as a public company.

**Actors:** Issuer (now a reporting company); insiders/officers/directors (Form 4); transfer agent (maintaining the register); auditor (ongoing); underwriters (lock-up enforcement, stabilization in the immediate aftermarket).

## Forms Filed in an IPO Process

| Form Type           | Primary Content / Purpose                                  | Phase   | Example SpaceX ([See all filings](https://sec-api.io/data-browser/query-api?query=ticker%3ASPCX&from=0&size=50&sort=%5B%7B%22filedAt%22%3A%7B%22order%22%3A%22desc%22%7D%7D%5D)) |
| :------------------ | :--------------------------------------------------------- | :------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **DRS**             | Draft registration statement, confidential submission      | Private | [View filing](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026021860/filename1.htm)                                                                      |
| **DRS/A**           | Amended draft responding to SEC comments                   | Private | [View](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162827926000583/filename1.htm)                                                                             |
| **8-K (Rule 135\)** | Voluntary announcement of confidential submission          | Public  | \-                                                                                                                                                                               |
| **S-1**             | Public registration statement — full prospectus            | Public  | [View](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026036936/spaceexplorationtechnologi.htm)                                                            |
| **S-1/A**           | Amendments; adds price range and underwriting agreement    | Public  | [View](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026039276/spaceexplorationtechnologi.htm)                                                            |
| **Exhibit 1**       | Underwriting agreement                                     | Public  | [View](https://edgar-mirror.sec-api.io/1181412/000162828026040364/exhibit11-sx1a2.htm)                                                                                           |
| **Exhibit 5 / 23**  | Legal opinion / auditor consent                            | Public  | [View](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026036936/exhibit51-sx1.htm)                                                                         |
| **FWP**             | Free writing prospectus — supplemental marketing materials | Public  | [View](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026040610/spacexfwp.htm)                                                                             |
| **8-A12B**          | Registration of securities on a national exchange          | Public  | [View](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026042107/spaceexplorationtechnologi.htm)                                                            |
| **CERT**            | Exchange certification of listing approval                 | Public  | [View](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000135445726000562/SPCX_8A_Cert_0001181412.pdf)                                                               |
| **EFFECT**          | Notice of effectiveness of the registration statement      | Public  | [View](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/999999999526001968/xslEFFECTX01/primary_doc.xml)                                                              |
| **424B4**           | Final prospectus — price and share count                   | Public  | [View](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026042639/spaceexplorationtechnologi.htm)                                                            |
| **Form 3**          | Initial insider ownership, at effectiveness                | Public  | [View](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026044455/xslF345X06/wk-form3_1781830397.xml)                                                        |
| **S-8**             | Registers shares for employee equity plans                 | Public  | [View](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026042832/spaceexplorationtechnologi.htm)                                                            |
| **Form 4**          | Changes in insider ownership — post-IPO transactions       | Public  | [View](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026044069/xslF345X06/wk-form4_1781740812.xml)                                                        |
| **Form 24F-2NT**    | Shares sold and registration fees (continuous offerings)   | Public  | \-                                                                                                                                                                               |

## Finding IPO Filings

### Monitor S-1 Publications in Real-Time Using the Stream API

The [Stream API](https://sec-api.io/docs/stream-api) delivers every new EDGAR filing over WebSocket within 300 milliseconds of publication, providing real-time detection of a confidential filer's transition to a public S-1.

### Find Most Recent S-1 and 424B4 Filings via Search API

The [Form S-1/424B4 Data Search API](https://sec-api.io/docs/form-s1-424b4-data-search-api) returns structured IPO data — offering amount, price range, share count, underwriters, auditor, use of proceeds, and selling shareholders — across all S-1 registration statements and 424B4 prospectuses. Queries may be filtered by form type and date to construct a current pipeline of recent offerings.

Example Query by Ticker:

```py
from sec_api import Form_S1_424B4_Api

formS1424B4Api = Form_S1_424B4_Api("YOUR_API_KEY")

formS1424B4Api.get_data({
  "query": "formType:\"S-1\" AND ticker:SPCX",
  "from": "0",
  "size": "50"
})
```

Example Query by Timeframe:

```
{
  "query": "formType:\"424B4\" AND filedAt:[2026-01-01 TO 2026-06-30]",
  "from": 0,
  "size": 10,
  "sort": [{ "filedAt": { "order": "desc" } }]
}
```

### All S-1 Filings as One-click Bulk Download

For bulk access, the complete historical archives are available as the [Form S-1 dataset](https://sec-api.io/datasets/form-s1-files) (all registration statements) and the [Form 424B4 dataset](https://sec-api.io/datasets/form-424b4-content) (all final prospectuses), each offering one-click download and daily synchronization.

### Find Most Recent S-1 and 424B4 using the Data Browser

Use the Data Browser, for example to [Search for all Registration Statements and Prospectuses filed in a specific year](https://sec-api.io/data-browser/form-s1-424b4/all-2022-filings). It includes all Form S-1, S-1/A and 424B4 filings — IPOs, registration statements, offerings (primary and secondaries) — disclosed between Jan 1 and June 6th 2026, sorted by filing date (most recent first).

```
filedAt:[2026-01-01 TO 2026-06-06]
```

You can see the example result below.

| Form  | Filed At           | Ticker | Issuer                                  | Exchange              | Lead Underwriter            | Filing                                                                                                                |
| :---- | :----------------- | :----- | :-------------------------------------- | :-------------------- | :-------------------------- | :-------------------------------------------------------------------------------------------------------------------- |
| S-1   | 6/6/2026, 3:39 AM  |        | Spring Valley Acquisition Corp. V       | Nasdaq                | CCM                         | [Link](https://edgar-mirror.sec-api.io/Archives/edgar/data/2138170/000121390026065988/ea0293739-01.htm)               |
| 424B4 | 6/6/2026, 1:59 AM  | AIB    | BlockchAIn Digital Infrastructure, Inc. | NYSE American         | Lucid Capital Markets, LLC  | [Link](https://edgar-mirror.sec-api.io/Archives/edgar/data/2070542/000121390026065972/ea0293489-424b4_blockchain.htm) |
| 424B4 | 6/5/2026, 11:26 PM | FTRA   | FutureCorp Space Acquisition 1          | NYSE                  | Cantor Fitzgerald & Co.     | [Link](https://edgar-mirror.sec-api.io/Archives/edgar/data/2131853/000121390026065927/ea0288862-06.htm)               |
| S-1/A | 6/5/2026, 11:26 PM | EWAV   | East West Ave Acquisition Corp.         |                       |                             | [Link](https://edgar-mirror.sec-api.io/Archives/edgar/data/2100704/000149315226027546/forms-1a.htm)                   |
| S-1   | 6/5/2026, 11:16 PM |        | Sinda Ltd.                              | NYSE                  | Morgan Stanley & Co. LLC    | [Link](https://edgar-mirror.sec-api.io/Archives/edgar/data/2096861/000114036126024304/ny20063495x4_s1.htm)            |
| F-1   | 6/5/2026, 10:53 PM |        | MSAV Holdings Ltd                       | Nasdaq                | ARC Group Securities LLC    | [Link](https://edgar-mirror.sec-api.io/Archives/edgar/data/2099338/000121390026065875/ea0266573-06.htm)               |
| S-1   | 6/5/2026, 10:53 PM | SHAZ   | SharonAI Holdings Inc.                  | Nasdaq Capital Market |                             | [Link](https://edgar-mirror.sec-api.io/Archives/edgar/data/2068385/000149315226027509/forms-1.htm)                    |
| S-1   | 6/5/2026, 10:52 PM |        | ITG, Inc./DE/                           | NASDAQ                | Morgan Stanley & Co. LLC    | [Link](https://edgar-mirror.sec-api.io/Archives/edgar/data/2110117/000119312526259828/d103576ds1.htm)                 |
| S-1/A | 6/5/2026, 10:06 PM |        | Alpex Acquisition Corp                  | NASDAQ                | D. Boral Capital LLC        | [Link](https://edgar-mirror.sec-api.io/Archives/edgar/data/2125551/000121390026065805/ea0285166-03.htm)               |
| 424B4 | 6/5/2026, 10:05 PM | LIQT   | LIQTECH INTERNATIONAL INC               | Nasdaq Capital Market | Konik Capital Partners, LLC | [Link](https://edgar-mirror.sec-api.io/Archives/edgar/data/1307579/000143774926019738/liqt20260605_424b4.htm)         |

### Find Filings by Ticker via the Data Browser

You can also [search filings by ticker](https://sec-api.io/data-browser/query-api?query=ticker%3ASPCX&from=0&size=50&sort=%5B%7B%22filedAt%22%3A%7B%22order%22%3A%22desc%22%7D%7D%5D) via the Data Browser, using the following query.

```
ticker:SPCX
```

You can see the example result below.

| Filed At            | Form Type | Ticker | Company               | Filing                                                                                                                    | Filing Details Page                                                                                                   | Complete Submission File                                                                                       | Period Of Report |
| :------------------ | :-------- | :----- | :-------------------- | :------------------------------------------------------------------------------------------------------------------------ | :-------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------- | :--------------- |
| 6/26/2026, 10:14 PM | 8-K       | SPCX   | SPACE EXPLORATION ... | [HTML](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026045763/spcx-closing8xkjune2026.htm)        | [HTML](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026045763/0001628280-26-045763-index.htm) | [TXT](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026045763/0001628280-26-045763.txt) | 2026-06-26       |
| 6/23/2026, 10:53 PM | 8-K       | SPCX   | SPACE EXPLORATION ... | [HTML](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026044955/spcx-pricing8xk.htm)                | [HTML](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026044955/0001628280-26-044955-index.htm) | [TXT](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026044955/0001628280-26-044955.txt) | 2026-06-23       |
| 6/22/2026, 2:06 PM  | 8-K       | SPCX   | SPACE EXPLORATION ... | [HTML](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026044489/spcx8-kxlaunchseniornotes.htm)      | [HTML](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026044489/0001628280-26-044489-index.htm) | [TXT](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026044489/0001628280-26-044489.txt) | 2026-06-22       |
| 6/19/2026, 2:53 AM  | 3         | SPCX   | SPACE EXPLORATION ... | [HTML](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026044455/xslF345X06/wk-form3_1781830397.xml) | [HTML](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026044455/0001628280-26-044455-index.htm) | [TXT](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026044455/0001628280-26-044455.txt) | 2026-06-16       |
| 6/18/2026, 2:00 AM  | 4         | SPCX   | SPACE EXPLORATION ... | [HTML](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026044069/xslF345X06/wk-form4_1781740812.xml) | [HTML](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026044069/0001628280-26-044069-index.htm) | [TXT](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026044069/0001628280-26-044069.txt) | 2026-02-02       |
| 6/17/2026, 10:01 PM | 8-K       | SPCX   | SPACE EXPLORATION ... | [HTML](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026043865/spaceexplorationtechnologi.htm)     | [HTML](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026043865/0001628280-26-043865-index.htm) | [TXT](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026043865/0001628280-26-043865.txt) | 2026-06-16       |
| 6/16/2026, 12:30 PM | 8-K       | SPCX   | SPACE EXPLORATION ... | [HTML](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026043411/spaceexplorationtechnologi.htm)     | [HTML](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026043411/0001628280-26-043411-index.htm) | [TXT](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026043411/0001628280-26-043411.txt) | 2026-06-16       |
| 6/15/2026, 11:01 PM | 8-K       | SPCX   | SPACE EXPLORATION ... | [HTML](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026043288/spaceexplorationtechnologi.htm)     | [HTML](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026043288/0001628280-26-043288-index.htm) | [TXT](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026043288/0001628280-26-043288.txt) | 2026-06-15       |
| 6/12/2026, 10:06 PM | S-8       | SPCX   | SPACE EXPLORATION ... | [HTML](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026042832/spaceexplorationtechnologi.htm)     | [HTML](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026042832/0001628280-26-042832-index.htm) | [TXT](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026042832/0001628280-26-042832.txt) | \-               |
| 6/12/2026, 12:04 PM | 424B4     | SPCX   | SPACE EXPLORATION ... | [HTML](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026042639/spaceexplorationtechnologi.htm)     | [HTML](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026042639/0001628280-26-042639-index.htm) | [TXT](https://edgar-mirror.sec-api.io/Archives/edgar/data/1181412/000162828026042639/0001628280-26-042639.txt) | \-               |

## Full Monitoring Stack for IPOs

| Layer         | API / Dataset                                                                                                                                                                                                                                                    | Purpose                                     |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| **History**   | [Form D API](https://sec-api.io/docs/form-d-xml-json-api) \+ [EDGAR Entities API](https://sec-api.io/docs/edgar-entities-database-api)                                                                                                                           | Pre-IPO capital trail and entity resolution |
| **Pipeline**  | APIs: [Form S-1/424B4 Data Search](https://sec-api.io/docs/form-s1-424b4-data-search-api) \+ [Filing Query](https://sec-api.io/docs/query-api)                                                                                                                   | Table of companies in registration          |
| **Real-time** | [Filing Stream API](https://sec-api.io/docs/stream-api)                                                                                                                                                                                                          | 300ms detection e.g. of the public S-1      |
| **Parsing**   | [Extractor API](https://sec-api.io/docs/sec-filings-item-extraction-api) \+ [XBRL-to-JSON API](https://sec-api.io/docs/xbrl-to-json-converter-api)                                                                                                               | Structured risk factors, MD\&A, financials  |
| **Non-Code**  | Databrowser: [Query API](https://sec-api.io/data-browser/query-api), [S-1/424B4 Data Search](https://sec-api.io/data-browser/form-s1-424b4)                                                                                                                      | Same as above but non-code                  |
| **Bulk**      | [Form DRS](https://sec-api.io/datasets/form-drs-files), [Form S-1](https://sec-api.io/datasets/form-s1-files), [Form F-1](https://sec-api.io/datasets/form-f1-files) \+ [Form 424B4](https://sec-api.io/datasets/form-424b4-content) one-click download datasets | Full historical archives, daily synced      |

## Resources

- [https://www.sec.gov/resources-small-businesses/going-public/what-registration-statement](https://www.sec.gov/resources-small-businesses/going-public/what-registration-statement) — What is a registration statement
- [https://sec.gov/manage-filings/forms-index/form-s-1](https://sec.gov/manage-filings/forms-index/form-s-1) — Official Form S-1 page
- [https://www.sec.gov/files/forms-1.pdf](https://www.sec.gov/files/forms-1.pdf) — Full Form S-1 instructions
- [https://www.sec.gov/about/divisions-offices/division-corporation-finance/voluntary-submission-draft-registration-statements-faqs](https://www.sec.gov/about/divisions-offices/division-corporation-finance/voluntary-submission-draft-registration-statements-faqs) — Confidential DRS FAQ
- [https://www.sec.gov/about/divisions-offices/division-corporation-finance/draft-registration-statement-processing-procedures-expanded](https://www.sec.gov/about/divisions-offices/division-corporation-finance/draft-registration-statement-processing-procedures-expanded) — DRS expansion announcement
- [https://www.investor.gov/introduction-investing/investing-basics/glossary/registration-statement](https://www.investor.gov/introduction-investing/investing-basics/glossary/registration-statement) — Registration statement glossary

# The Japan Breach Registry 2026

**The Autumn Wave of Personal-Data Breaches at Japanese Companies and Organisations — What a Ledger of Primary Notices Objectively Shows**

"Fourteen years produced three breaches of ten million records. The autumn of 2026 produced three in a month."

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Language](https://img.shields.io/badge/Language-Japanese%20%7C%20English-blue)](docs/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24243319.svg)](https://doi.org/10.5281/zenodo.24243319)
[![Rows](https://img.shields.io/badge/Rows-2163-informational)](data/registry.csv)
[![Last Updated](https://img.shields.io/badge/Last%20Updated-2026--12--27-brightgreen)](https://github.com/Leading-AI-IO/the-japan-breach-registry-2026)

<p align="left">
  <img src="./assets/ogp_design.png" width="80%">
</p>

*他の言語で読む: [日本語](README.md)*

---

> **Definition**
>
> **This registry**, by Satoshi Yamauchi (山内怜史), records personal-data breaches disclosed
> by Japanese companies and organisations on or after 1 September 2026 — **only those whose
> primary notice the author opened and read** — keeping each notice's own unit and wording.
> It never converts records into persons, never upgrades "possible" to "confirmed," and
> writes "not disclosed" where the notice is silent on the vector. Alongside the ledger, it
> sorts every claim that "attackers used AI" into four tiers — **evidence, trace,
> possibility, no mention** — with the speaker, date and original-language wording, and tests
> **eight candidate explanations** for why the autumn of 2026 concentrated in Japan on
> identical criteria. As of the first edition (31 rows), no Japanese case reaches the
> "evidence" tier and none of the eight explanations is supported for Japan. The book does not
> claim that AI caused the wave, that Claude Mythos was used, that Glasswing-disclosed
> vulnerabilities were exploited, or that the Japanese and Korean attackers are the same —
> because no primary source says so.
>
> (Corrected 10 November 2026)  
> From the fifth edition, the admission criterion is that the organisation's own primary notice was reached and its text confirms the case is in scope (a breach, or possible breach, of personal data through external unauthorised access). AI agents retrieve and check the notices, recording verbatim the sentences used as evidence; the author spot-checks notices and decides rows on the boundary of the criteria. The 300 rows up to the fourth edition are rows whose notice the author opened and read.
>
> Central question: **in a world where AI has collapsed the cost of finding vulnerabilities,
> does the defender's head start hold?** The book does not answer. It keeps the ledger that
> would.
>
> **Governance**: the author is the sole writer. Admission has one criterion — the author
> opened and read the primary notice — applied without discretion: anything meeting it is
> admitted, anything not meeting it is excluded however large. Readers verify, report errors,
> and point to primary sources.
>
> (Corrected 10 November 2026)  
> From the fifth edition, the admission criterion is that the organisation's own primary notice was reached and its text confirms the case is in scope (a breach, or possible breach, of personal data through external unauthorised access). AI agents retrieve and check the notices, recording verbatim the sentences used as evidence; the author spot-checks notices and decides rows on the boundary of the criteria. The 300 rows up to the fourth edition are rows whose notice the author opened and read.
>
> (Corrected 24 November 2026)  
> From the fifth edition, "applied without discretion" above is revised as follows: rows that meet the criterion are admitted without exception, and rows that do not are not admitted regardless of size; rows on the boundary of the criterion are decided by the author.
>
> *Author & full catalog: [github.com/Leading-AI-IO](https://github.com/Leading-AI-IO)*

---

## 📖 Overview

On 7 October 2026, two documents appeared on the same day.

One was Tokyo Shoko Research's "Listed-company personal-data breaches on a record pace." Breaches of one million records or more: ten in 2026 (six in all of 2025). Breaches of ten million or more: three in "the fourteen years to 2025," and three in 2026 alone.

The other was a CrowdStrike Intelligence report. In open directories on a server controlled by the actor who attacked South Korean financial institutions, CrowdStrike found "Claude Code session histories" and the configuration files of a penetration-testing tool called ARTEX. Evidence that the attacker used AI came from the attacker's own machine.

The two documents describe different events in different countries. From the next day, Japanese media began to tell them as one story: "AI-abusing cyberattacks surge; mass personal-data leaks follow."

**This book measures the distance between the two documents.**

### The ledger

Thirty-one breaches disclosed by Japanese companies and organisations since 1 September 2026, each one admitted only because the author opened and read the organisation's own primary notice, each one recorded in the notice's own unit and wording. Sixteen further cases known only through the press — including Bookoff, Murauchi.com and View Card, which would rank near the top by size — are held outside the ledger as "pending verification."

**Eight rows exceed one million in the notice's own unit. Fourteen notices state the vector; seventeen do not. Zero notices mention AI on the attacker's side.**

(Added 16 October 2026)  
Five pending cases (Bookoff, Daiwa Securities, Sagawa Express, Uzabase, White Essence) were admitted after the author read their primary notices. The ledger now has 36 rows and 11 pending. **Ten rows exceed one million; sixteen notices state the vector, twenty do not; zero notices mention attacker-side AI.** Follow-ups to seven existing rows (GMO Research & AI's confirmed count, IDC Frontier's judgement of no data exfiltration, and others) are recorded as dated additions or corrections in the notes column, without changing row values.

(Added 26 October 2026)  
Six pending cases (Shueisha, JAEA, Study Sapuri, Nikkei, Viewcard, JR Kyushu) and 29 cases disclosed on or after 16 October (SourceNext 22,519,960; Capcom 11,774,247; Yumirlink approx. 9 million cumulative; Trustbank 4,454,097; Lindt 3,147,469; and ST approx. 2.5 million; Nikkei approx. 1.83 million; the Digital Agency, MLIT, Osaka University, Tokyo Metropolitan Government and others) were admitted. The ledger now has 71 rows and 25 pending. **Twenty-one rows exceed one million and five exceed ten million; thirty-six notices state the vector, thirty-five do not; zero notices mention attacker-side AI.** Contractor chains grew from two to seven; all five new ones start at a mail-delivery or web-building SaaS (Studio, Yumirlink, blastmail, NEC, FutureShop). Follow-ups to fourteen existing rows (Times Mobility's final figures and first disclosure of the vector, Lawson's corrected data items, skyticket's card-data correction, Sagawa Express's 5th notice — unread, press: up to approx. 53.23 million) are recorded in the notes column.

(Added 3 November 2026)  
Fourteen pending cases and 215 cases disclosed 9 October – 2 November were admitted. The ledger now has 300 rows and 67 pending. Large new rows include Ryohin Keikaku (MUJI) up to approx. 27.26 million, Nojima approx. 7 million, Prestige International up to approx. 5.5 million, Club Tourism approx. 4.32 million, Hana Cupid 4,238,242, Recruit (Carsensor.net) up to 3,709,551, istyle approx. 3 million persons, Matsuya Foods 2,377,127 and So-net 2,141,986. **Thirty-eight rows exceed one million and six exceed ten million; 226 notices state the vector, 74 do not; 163 of the 229 new rows (71%) are contractor rows.** Contractor chains grew from seven to more than twenty (blastmail 29 rows, Studio 26, Commune 18, Yumirlink 18, Arara 11, NTT DATA's bond-perk service, Amadeus with seven airlines, and others). Follow-ups to nineteen existing rows are in the notes column (Yumirlink 51,628,280 cumulative across 49 systems; skyticket 32,341 bank-account records leaked; IDC Frontier's vector disclosed).

(Added 8 November 2026)  
Fourteen pending cases, 184 cases disclosed 3–7 November and 9 cases disclosed 8 October – 2 November that the fourth edition had missed were admitted. The ledger now has 507 rows and 91 pending. Large new rows include GMO Makeshop approx. 12.6 million; BK Japan (Burger King app) approx. 11.18 million; MOS Food Services 7,517,087; Plenus up to approx. 7 million; WILLs (NetMile) up to approx. 5.49 million persons; TKC up to 2,230,812; SignalTalk 1,855,578 members; Workman up to approx. 1.45 million. **Forty-nine rows exceed one million and eight exceed ten million; 418 notices state the vector, 89 do not. 177 of the 207 new rows (86%) are contractor rows, and 137 descend from a single intrusion at Arara's mail-delivery services ("Arara Message", "repica").** Arara's own 3rd notice (6 November) put the de-duplicated email addresses at "81,329,467 (approx. 81 million)" and the affected clients at "up to approx. 380 companies". Eighty-three rows were disclosed on 4 November alone, the ledger's largest single day. New chains: the SMBC Consumer Finance guarantee system (12 partner banks), Prestige International (JA Kyosai, Nissan Financial Services, KDDI and others), CBcloud "PickGo" (Seven-Eleven Japan, Demae-can), Securitize Japan, Arcadia "SpeeCAN RAIDEN". Follow-ups to nine existing rows (Rohto's confirmed 2,797,545 and vector, Paydon's up to 257,639, Ryohin Keikaku's 2nd notice and others) are recorded in the notes. The fifth edition does not revisit the Chapter 5 judgements or Chapter 7.

(Added 10 November 2026)  
Sixty-four cases disclosed 6–9 November, 8 cases disclosed 30 October – 5 November that the fourth edition and the 8 November addition had missed, and 5 pending cases were admitted. The ledger now has 584 rows and 110 pending. Large new rows include Nitori Holdings up to 37.62 million (the largest in the ledger); Sharefull up to approx. 7.5 million personal accounts; SEGA 2,196,044; Shogakukan 1,993,665; Hotelovers 1,578,779; Aioi Nissay Dowa Insurance approx. 444,000; OPEN DOOR (Travelko) 381,926; Sato Food Service 318,513. **Fifty-four rows exceed one million and nine exceed ten million; 482 notices state the vector, 102 do not. 60 of the 77 new rows (78%) came through a contractor.** The contractor rows break down into Arara (30), Prestige International's group company Prestige Core Solution (17; roadside-assistance intake for insurers and card issuers), the SMBC Consumer Finance guarantee system (5 rows, 7 banks) and others; LENDY Servicer is a new chain. Only 13 rows had been found for 6 November on 8 November; 47 were added, making 60. Gaps against the aggregator remain for 3–5 November and were not examined. Of the 284 fifth-edition rows, the author opened and read the primary notices of 9 (301–309); at the author's instruction, AI agents re-fetched and checked the notices of the other 275 (310–584), correcting values in 8 (procedure and results in Chapter 4). Follow-ups for 2 existing rows (275 Ryohin Keikaku, 055 Trust Bank) were added to the notes.

(Added 14 November 2026)  
128 cases disclosed 10–13 November, 108 cases disclosed 7 September – 9 November that earlier additions had missed, and 24 pending cases were admitted. The ledger now has 844 rows and 120 pending. Large new rows include Iris Plaza approx. 7.7 million people; Arcadia (disaster-alert service SpeeCAN RAIDEN) approx. 3.136 million email addresses (an estimate); the Japan Chamber of Commerce and Industry up to approx. 980,000 people (approx. 1.97 million records); Yeny 1,332,505; Kawajun 1,214,183; Osaka Metropolitan University approx. 170,000 people. **Sixty rows exceed one million and nine exceed ten million; 719 notices state the vector, 125 do not. 224 of the 260 new rows (86%) came through a contractor.** Beyond the Arara chain, disclosures followed from new chain origins: the logistics platform OPENLOGI, the e-ticketing service teket, and Fireworks AI as the processor of Notion's AI feature. Follow-ups were added to 20 existing rows (EDION's second notice found tampering of payment processing and withdrew its first notice's "no leak of card data or passwords"). Notices of 14 November were not yet captured at the time of the work.

(Added 21 November 2026)
260 cases disclosed 14–20 November and 128 cases from earlier notices and from pending were admitted. The ledger has 1,233 rows and 126 cases are pending. The largest new rows: DHC approx. 19.11 million records, JINS Holdings approx. 18.29 million accounts, Asoview 15,821,184 records, ZOZO approx. 15.18 million people, Rakuten Securities up to approx. 11.25 million accounts, Shimamura approx. 7 million records, Golf Digest Online up to 6,974,506 records, MUFG Bank approx. 6.5 million records. **Thirty-two new rows carry a figure of one million or more. 1,080 rows state the vector and 153 do not. Of the 389 new rows, 339 (87%) came through a contractor, 109 of them users of the CX platform KARTE (PLAID).**

(Added 24 November 2026)  
The 389 new rows break down as 260 disclosed 14–20 November, 128 from earlier notices and from pending, and 1 disclosed on 21 November (1181 Mercari). Pending cases went from 120 to 110 (55 moved into the ledger, 7 removed, 52 added); the first re-search moved 3, removed 3 and added 14, bringing them to 118; the second moved 2 and added 10, bringing them to 126 (Chapter 4).

(Added 26 November 2026)
32 cases disclosed 21–25 November and 50 cases from earlier notices and from pending were admitted. The ledger has 1,315 rows and 129 cases are pending. The largest new rows: Bic Camera, Kojima and Sofmap 15,204,757 records in total (via Arara; disclosed 2 November and missed through the seventh edition), Tower Records Japan approx. 11 million records (disclosed 21 November), Keio Corporation approx. 10.63 million people (possible leak; ransomware attack), Keisei Electric Railway up to approx. 3.37 million records (disclosed 13 November and missed through the seventh edition), Pal System Consumers' Co-operative Union 1,997,972 records in total, Mr Max Holdings up to 1,806,330 records, Uniform Next up to 1,701,006 records. **1,148 rows state the vector and 167 do not. 63 of the 82 new rows (77%) came through a contractor, 16 of them clients of KARTE (PLAID).** Eight of the 82 were found by cross-checking the aggregator after the search was finished and then checked against their primary notices. A new chain origin joined: the email delivery service "Mail Shonin" (EMZ). Notices whose leaked items are only internal management numbers or member IDs (Japan Post Insurance and three others) were placed in the pending list by the author's decision.

(Added 5 December 2026)
85 cases disclosed 26 November–3 December and 71 cases from earlier notices and from pending were admitted. The ledger has 1,471 rows and 114 cases are pending. The largest new rows: ZOZO up to approx. 5.94 million people (a vulnerability in a development environment), Premium Water 4,748,927 records (via KARTE), RAKSUL approx. 4.19 million records (via KARTE), Felissimo up to 1,662,210 records, Daimaru Matsuzakaya Department Stores 882,519 records. **1,271 rows state the vector and 200 do not. 104 of the 156 new rows (67%) came through a contractor.** 40 of the 156 were found by cross-checking the aggregator after the search was finished and then checked against their primary notices; they account for 38 of the 85 rows disclosed 26 November–3 December. Another 38 were checked on 5 December by reopening, in the author's browser (Claude in Chrome), pending pages that WebFetch could not read (YAMAP, Medical Note, 109 Cinemas, netkeiba, the Mainichi Shimbun and others). New chain origins joined: Akuru "ASUKA", Medical Note "Hospital Manager", Mizuno "BIZ MANAGER", R-bies "RUNNET", NTT DATA "Loan Digital Platform", and Internet Initiative Japan "MailSaaS solution for ISPs". Among follow-ups, Mitsui Fudosan gave approx. 3,119,000 people, World up to 9.32 million records, and Nojima a total of 7,179,818 persons. The scale figures of 1159 SBC Medical Group Holdings were not the main affected counts and were corrected in the notes. Notices whose leaked items are only internal management numbers, member IDs or hashed email addresses (New Balance Japan and 13 others) were placed in the pending list.

(Added 11 December 2026)
110 cases disclosed 4–10 December and 37 cases from earlier notices and from pending were admitted. The ledger has 1,618 rows and 124 cases are pending. The largest new rows: Pal Group Holdings approx. 9.6 million records (PAL CLOSET member information; number of accounts), mont-bell approx. 4.39 million records in total, Seibu Holdings / Seibu Prince Hotels Worldwide approx. 2.86 million people, Gakken Holdings up to 2,625,279 records, the Japan Football Association approx. 2.5 million records ("JFA Passport") and Ringbell approx. 1.77 million people (non-member data). **1,379 rows state the vector and 239 do not; 91 of the 147 new rows (62%) came through a contractor.** New chain origins: Activalues "talkappi" (19 rows of hotels and other clients that disclosed), Scala Communications "i-entry", manaable (13 rows of nursing associations and prefectures), Bears, ODK Solutions "KIZUNA-X", PARCO Digital Marketing "PICTONA", oRo "applog" and Value HR. Among follow-ups, Arara finalised the exfiltrated email addresses at 82,035,384 and stated that the attacks "originated in an SQL injection attack"; ZOZO (the KARTE case) gave approx. 15.24 million people, Nikkei 1,975,174 records and Hankoya.com up to approx. 2.91 million records, while Yamada Denki (renovation management system) narrowed the possible exfiltration to up to 999,557 records. Of the 147 rows, 19 were found by cross-checking the aggregator after the search was finished and then checked against their primary notices, and 14 were checked by opening, in the author's browser (Claude in Chrome), notices WebFetch could not read. Notices whose leaked items are only member IDs or internal management numbers (the KARTE cases of Mitsukoshi Isetan, Rakuten Securities, Mazda and others) were kept pending.

(Added 19 December 2026)
167 cases disclosed 10–18 December and 30 cases from earlier notices were admitted. The ledger has 1,815 rows and 124 cases are pending. The largest new rows: Yodobashi Camera 10,432,119 records, Goldwin up to 7,443,198 records, Pizza Hut Japan 4,074,382 records, Meitetsu Kanko Service up to approx. 4 million records, Tohan approx. 3 million people and Konami Digital Entertainment up to approx. 2.24 million records, possibly (11 rows of one million or more; one of ten million or more, Yodobashi Camera). **1,522 rows state the vector and 293 do not; 102 of the 197 new rows (52%) came through a contractor.** New rows came through chains such as manaable, eventos (bravesoft), talkappi, NTT West's certificate issuance service (universities), KARTE and Yotpo. Follow-ups were added to 67 existing rows (44 additions, 23 corrections). Of the pending cases, 6 moved into the ledger, 3 were removed and 9 were added (124 in all). 30 of rows 1619–1815 were re-checked against primary notices by another AI agent (one value corrected). None of the 197 new notices mentions attacker-side AI.

(Added 27 December 2026)
265 cases disclosed 18–26 December and 83 cases from earlier notices and from pending were admitted. The ledger has 2,163 rows and 142 cases are pending. The largest new rows: Nojima up to approx. 18.48 million records (Nojima Mobile members), Kentucky Fried Chicken Japan up to approx. 17.45 million people (the scale under investigation), Thirdwave 7,275,328 persons, Ride On Express Holdings up to about 6.5 million records, Tohoku Electric Power Network up to 6 million records and Sumitomo Mitsui Trust Bank approx. 3.6 million records (13 rows of one million or more; two of ten million or more). **1,791 rows state the vector and 372 do not; 225 of the 348 new rows (65%) came through a contractor.** The largest chain among them is companies, municipalities and others that ship through Sagawa Express (57 rows): Sagawa began notifying shippers in turn on 21 December, and their own notices followed. New chain origins include Alpha's campaign system, MindFree "GEPPY", Basic "ferret One" and Spinshell "LiveCall". Follow-ups were added to 57 existing rows (26 additions, 31 corrections), among them 034 Sagawa Express ("up to approx. 53.23 million [including duplicates]") and 1711 LivePocket ("10,399,360 in total"). None of the 348 new notices mentions attacker-side AI.

(Corrected 3 November 2026)  
**Chapter 1's "not the count, but the size" is corrected for October.** Trend Micro's own article of 16 October (primary) counts 52 incidents in 1–9 October alone (about 5.8 a day, 2.6 times the January–September average). But 170 of the ledger's 268 October rows are contractor rows: much of the rise is organisations disclosing one intrusion, not the number of intrusions. Collapsing contractor chains, the 300 rows correspond to roughly 144 independent intrusions, about a third with a disclosed vector. Tokyo Shoko Research counted eight 10-million-plus breaches at listed companies by 23 October (three as of 5 October). **H7's "leaning refuted for large rows" is withdrawn**: skyticket, Prestige International and Yumirlink describe abused credentials, though taken during the intrusion, not bought on a market.

### Four tiers of evidence

- **Evidence**: one case, the South Korean financial sector (CrowdStrike). Zero in Japan.
- **Trace**: the Trend Micro remark that Japanese media quoted reads, in Trend Micro's own text, "there is not necessarily evidence that these attacks used AI directly, but it is a fact that the logs alone show 'behaviour unlike before'."
- **Possibility**: statements attributed to Korean regulators (press-based); absent from the regulators' own releases.
- **No mention**: all 31 Japanese notices.

(Added 26 October 2026)  
**A Japanese case entered the evidence tier.** On 15 October JPCERT/CC, reporting on attack-source servers, wrote that it had confirmed attackers "using AI" to scan known vulnerabilities and attack via APIs (「攻撃者がAIを利用して、既知の脆弱性のスキャンやAPI経由での攻撃などを実施していたことを確認しました」). On 19 October NorForge reported exposed Cairn control panels whose targets included a Japanese retailer. The **trace** tier gained JPCERT/CC's 23 October alert update (attack attempts abusing "Cairn, CyberStrikeAI, ARTEX and other AI-driven penetration-testing platforms" confirmed), Secure Sky Technology (14 Oct) and GMO Cybersecurity by Ierae (19 Oct, press-based). **No mention**: all 71 Japanese notices. The evidence appeared on the attacker's side; the victims' notices still say nothing.

(Added 3 November 2026)  
**For the first time, a victim's notice mentions attacker-side AI.** 079 Chitose Group (via Commune) wrote that the attack, "many simultaneous operations in a short time from multiple IP addresses," was 「AI等を用いて自動化された攻撃であったと推定されます」 (presumed to be an automated attack using AI or similar). With only the attack's shape as basis and no stated author of the presumption, the book places it in Tier 3 (possibility). No mention: 299 of 300 notices.

(Added 16 October 2026)  
Including the five added rows, no mention covers all 36 Japanese notices.

(Added 8 November 2026)  
None of the 207 new notices mentions attacker-side AI about its own incident; no mention stands at 506 of 507 rows.

(Added 10 November 2026)  
None of the 77 notices added on 10 November mentions attacker-side AI about its own incident either; no mention stands at 583 of 584 rows.

(Added 14 November 2026)  
None of the 260 notices added on 14 November mentions attacker-side AI about its own incident either; no mention stands at 843 of 844 rows.

(Added 21 November 2026)
None of the 389 notices added on 21 November does either; no mention stands at 1,232 of 1,233 rows.

(Added 26 November 2026)
None of the 82 notices added on 26 November does either; no mention stands at 1,314 of 1,315 rows.

(Added 5 December 2026)
None of the 156 notices added on 5 December does either; no mention stands at 1,470 of 1,471 rows.

(Added 11 December 2026)
**Two victim-side notices now mention attacker-side AI.** Among the 147 rows added on 11 December, 1587 Japan Society for Occupational Health (contractor Atlas, "Confit"; 7 December) wrote that "it is believed that a third party from overseas exploited this flaw by a method of broadly searching for vulnerabilities using AI or similar". Like 079 it is an inference with no supporting trace stated, so the book places it in Tier 3 (possibility). No mention stands at 1,616 of 1,618 rows.

(Added 19 December 2026)
None of the 197 notices added on 19 December mentions attacker-side AI either; no mention stands at 1,813 of 1,815 rows.

(Added 27 December 2026)
None of the 348 notices added on 27 December mentions attacker-side AI either; no mention stands at 2,161 of 2,163 rows. Five notices, however, name as the vector the .NET Framework vulnerability Microsoft disclosed on 9 December, Japan time (CVE-2026-142748). Defenders found this vulnerability using an AI model. On 14 December JPCERT/CC wrote that attack frameworks driven by AI agents were used to exploit it and that damage had occurred at organisations in Japan. No primary source says AI was used in the intrusions behind the five rows (Chapters 3, 5 and 6). The share of contractor rows fell from 84% in November to 60% in December, to the 26th (Chapter 2).

### Eight explanations

Attacker-side AI, disclosure rules, Japan-specific weaknesses, a single actor, tool diffusion, defender-side AI disclosing vulnerabilities, credential markets, chance. Tested on identical criteria, **none is supported for Japan.** The book writes "undetermined" and leaves it there.

### Two timelines

The defender's (Project Glasswing: announced 7 April → initial update 22 May, "more than ten thousand" → 6 October, "at least 129,000 verified software vulnerabilities") and the attacker's (ARTEX: v0.1.0 on GitHub 26 July, 17 stars → used in Korea in late September). The defender handed an unreleased frontier model to chosen organisations; the attacker used a public tool and inexpensive models. The distance between these timelines is the book's question.

---

## 📊 Data

| File | Role | Contents |
| --- | --- | --- |
| [registry.json](./data/registry.json) | **Canonical** | Admission criteria, column definitions and rules at the top; 31 rows plus 16 pending cases (36 rows and 11 pending as of 2026-10-16; 71 rows and 25 pending as of 2026-10-26; 300 rows and 67 pending as of 2026-11-03; 507 rows and 91 pending as of 2026-11-08; 584 rows and 110 pending as of 2026-11-10; 844 rows and 120 pending as of 2026-11-14; 1,233 rows and 126 pending as of 2026-11-21; 1,315 rows and 129 pending as of 2026-11-26; 1,471 rows and 114 pending as of 2026-12-05; (Added 11 December 2026) 1,618 rows and 124 pending as of 2026-12-11; (Added 19 December 2026) 1,815 rows and 124 pending as of 2026-12-19; (Added 27 December 2026) 2,163 rows and 142 pending as of 2026-12-27) |
| [registry.csv](./data/registry.csv) | Derived | Spreadsheet-friendly (UTF-8 with BOM, 14 columns)<br>(Corrected 15 November 2026)<br>From v6.1, Japanese only, 12 columns (UTF-8 with BOM). The verbatim wording of the notices is in this file |
| [registry_en.csv](./data/registry_en.csv) | Derived | (Added 15 November 2026)<br>English only, 12 columns (UTF-8 with BOM). Quotations are translated from the Japanese notices; the verbatim wording is in registry.csv |
| [registry_en.json](./data/registry_en.json) | Derived | (Added 15 November 2026)<br>English-only JSON (844 rows and 120 pending cases) with English key names; pending cases are translated too. The canonical file is registry.json; this one is for reading<br>(Added 24 November 2026)<br>1,233 rows and 126 pending cases as of 2026-11-21<br>(Added 26 November 2026)<br>1,315 rows and 129 pending cases as of 2026-11-26<br>(Added 5 December 2026)<br>1,471 rows and 114 pending cases as of 2026-12-05<br>(Added 11 December 2026)<br>1,618 rows and 124 pending cases as of 2026-12-11<br>(Added 19 December 2026)<br>1,815 rows and 124 pending cases as of 2026-12-19<br>(Added 27 December 2026)<br>2,163 rows and 142 pending cases as of 2026-12-27 |
| [build_registry.py](./scripts/build_registry.py) | Generator | Builds the CSV files, the English-only JSON and the Chapter 4 table from the canonical file |

The table in the text and the two data files are updated in the same commit.

(Added 15 November 2026)  
From v6.1 there are two CSV files, the Japanese `registry.csv` and the English `registry_en.csv`, and the table in the text and the three data files are updated in the same commit. Both CSV files are generated from the canonical `registry.json`, and so is the English-only `registry_en.json`, updated in the same commit.

---

## 📄 Documents

| File | Language | Contents |
| --- | --- | --- |
| [the-japan-breach-registry-2026_JP.md](./docs/jp/the-japan-breach-registry-2026_JP.md) | 🇯🇵 Japanese | Full text |
| [the-japan-breach-registry-2026_EN.md](./docs/en/the-japan-breach-registry-2026_EN.md) | 🇺🇸 English | Full text |
| [UPDATE_RUNBOOK.md](./docs/UPDATE_RUNBOOK.md) | 🇯🇵 Japanese | Update procedure, published so readers can verify how the sole writer operates |
| [UPDATE_RUNBOOK_en.md](./docs/UPDATE_RUNBOOK_en.md) | 🇺🇸 English | English edition of the update procedure (added 15 November 2026) |

---

## 🔄 Changelog

| Date | Version | Contents |
| --- | --- | --- |
| 2026-10-10 | v1.0 | First edition. 31 rows, 16 pending |
| 2026-10-16 | v1.0 (addendum) | Follow-ups appended. Dated additions/corrections in the notes of 7 rows (018, 019, 023, 027 are corrections). Additions in Chapters 2 and 4. Reachability of the 16 pending cases updated. Five pending cases admitted (032 Bookoff, 033 Daiwa Securities, 034 Sagawa Express, 035 Uzabase, 036 White Essence). 36 rows, 11 pending |
| 2026-10-16 | v2.0 | Second edition. 36 rows, 11 pending. The 31 first-edition rows are unchanged; 032–036 added. Further additions are made to the second edition |
| 2026-10-26 | v3.0 | Third edition. 71 rows, 25 pending. The 36 second-edition rows are unchanged; 037–071 added (6 from pending, 29 disclosed on or after 16 Oct). Dated follow-ups in the notes of 14 rows (007, 025, 028 are corrections). Chapter 3: Japanese evidence tier (JPCERT/CC, 15 Oct) and trace tier (JPCERT/CC, 23 Oct and others) added. Chapter 5: H1, H3, H4, H5, H7 verdicts dated and appended. Chapter 6: Cairn and CyberStrikeAI timelines added |
| 2026-11-03 | v4.0 | Fourth edition. 300 rows, 67 pending. The 71 third-edition rows are unchanged; 072–300 added (14 from pending, 215 disclosed 9 Oct – 2 Nov). Dated follow-ups in the notes of 19 rows (023, 028, 047, 053, 070, 071 are corrections). Chapters 1, 2 and 4 appended. Chapter 3: row 079, the first Japanese notice to mention attacker-side AI about its own incident (Tier 3). Corrections: Chapter 1 (count in October), Chapter 2 (counting of vectors by independent intrusion), Chapter 5 H7, Chapter 7 statement 3; additions to the Prologue, H1, H3, H4 and the Epilogue |
| 2026-11-08 | v5.0 | Fifth edition. 507 rows, 91 pending. The 300 fourth-edition rows are unchanged; 301–507 added (14 from pending, 184 disclosed 3–7 Nov, 9 disclosed 8 Oct – 2 Nov missed by the fourth edition). Dated follow-ups in the notes of 9 rows (241, 004, 215 are corrections). Six pending entries already admitted in v4.0 removed from the list; 2 out-of-period and 14 out-of-criteria cases removed; 55 added. Additions to the Prologue and Chapters 1–4. Chapter 5 onward not revisited |
| 2026-11-10 | v5.0 (addendum) | Before publication of the fifth edition, disclosures up to 9 November added. 584 rows, 110 pending. The 207 rows added on 8 November are unchanged; 508–584 added (5 from pending, 64 disclosed 6–9 Nov, 8 disclosed 30 Oct – 5 Nov missed by the fourth edition and the 8 November addition). Follow-ups in the notes of 2 rows (275, 055). 5 pending cases admitted; 24 added. Additions to the Prologue and Chapters 1–4. Chapter 5 onward not revisited |
| 2026-11-14 | v6.0 | Sixth edition. 844 rows, 120 pending. The 584 fifth-edition rows are unchanged; 585–844 added (24 from pending, 128 disclosed 10–13 Nov, 108 disclosed 7 Sep – 9 Nov missed by earlier additions). Dated follow-ups in the notes of 20 rows (053, 119, 361, 445, 549 are corrections). All 110 pending cases retried: 23 moved, 2 removed, 35 added. Prologue and Chapters 1–4 appended; Chapter 5 onward not reviewed |
| 2026-11-15 | v6.1 | Revision of the sixth edition. The 844 rows and 120 pending cases are unchanged. Each row in `registry.json` gained English fields (data_en, dates_en, ai_mention_en, notes_en); `registry.csv` is now Japanese only (12 columns) and a new `registry_en.csv` is English only (12 columns; quotations translated from the Japanese notices), and an English-only `registry_en.json` is generated too (pending cases translated as well). The English edition of the update runbook, `UPDATE_RUNBOOK_en.md`, was added. A Japanese word left at the end of row 323's English status was removed, with a correction in its English notes (also in the Chapter 4 table of the English text). The date on the Last Updated badge, the pending count under Contributing, and the admission criterion in `llms.txt` were corrected, and `registry_en.csv`, `registry_en.json` and the English runbook were added to `llms.txt`. `.zenodo.json` and `CITATION.cff` added for Zenodo |
| 2026-11-21 | v7.0 | Seventh edition. 1,233 rows, 126 pending. The 844 sixth-edition rows are unchanged; 845–1233 added (260 disclosed 14–20 November; 128 from earlier notices and from pending). Follow-ups added to 17 rows. The 120 pending cases were retried: 55 moved into the ledger, 7 removed, 52 added. 14–20 November was then searched again from the routes of the organisations' own notices: 132 rows added (1102–1233); 126 pending |
| 2026-11-24 | v7.0 (addendum) | The 1,233 rows and 126 pending cases are unchanged. The breakdown of the 389 rows added in the seventh edition now includes the 1 row disclosed on 21 November (1181 Mercari), and the changes in the pending count up to 126 were added. "Applied without discretion" under Governance was corrected to match the admission criterion from the fifth edition. The date on the Last Updated badge, the counts by date in the Data table, and the pending count under Contributing were updated |
| 2026-11-26 | v8.0 | Eighth edition. 1,315 rows, 129 pending. The 1,233 seventh-edition rows are unchanged; 1234–1315 added (32 disclosed 21–25 November; 13 from pending; 37 disclosed on or before 20 November and missed through the seventh edition; rows 1307–1314 were found by cross-checking the aggregator after the search; 1315 Tower Records Japan was checked in the author’s browser and moved from pending). Follow-ups added to 23 rows (044 and 981 are corrections). The 126 pending cases were retried: 13 moved into the ledger, 6 removed, 22 added. Thirty of rows 1234–1306 were re-checked against the primary notices by AI agents that had not seen the drafts (no value changed). Additions to the Prologue (Japanese edition) and Chapters 1–4. Chapters 5 onward were not reviewed |
| 2026-12-05 | v9.0 | Ninth edition. 1,471 rows, 114 pending. The 1,315 eighth-edition rows are unchanged; 1316–1471 added (85 disclosed 26 November–3 December; 71 disclosed on or before 25 November, of which 35 from pending and 36 missed through the eighth edition; rows 1394–1433 were found by cross-checking the aggregator after the search, and rows 1434–1471 by reopening pending cases in the author's browser, Claude in Chrome). Follow-ups added to 35 rows (289, 589, 976, 1159, 1231 and 1308 are corrections). The 129 pending cases were retried: 42 removed, 27 added. Thirty of rows 1316–1393 were re-checked against the primary notices by AI agents that had not seen the drafts (one value changed). Additions to the Prologue (Japanese edition) and Chapters 1–4. Chapters 5 onward were not reviewed |

| 2026-12-11 | v10.0 | Tenth edition. 1,618 rows, 124 pending. The 1,471 ninth-edition rows are unchanged; 1472–1618 added (110 disclosed 4–10 December; 37 disclosed on or before 3 December [14 from pending, 23 missed through v9.0]; rows 1563–1604 (42) were found by checking leads and by cross-checking the aggregator after the search, and rows 1605–1618 (14) by opening notices WebFetch could not read in the author's browser [Claude in Chrome]). Dated follow-ups in the notes of 36 rows (26 corrections). The 114 pending cases were retried: 15 moved into the ledger, 5 removed, 30 added. 30 of rows 1472–1562 were re-checked against primary notices by AI agents that had not seen the drafts (no value corrected). A second notice mentioning attacker-side AI (1587 Japan Society for Occupational Health; Tier 3). Dated additions to the prologue, chapters 1–4, H1 of chapter 5 and chapter 7 |
| 2026-12-19 | v11.0 | Eleventh edition. 1,815 rows, 124 pending. The 1,618 tenth-edition rows are unchanged; 1619–1815 added (167 disclosed 10–18 December; 30 disclosed on or before 9 December; rows 1619–1700 [82] from the primary-route search, rows 1701–1781 [81] from checking leads and cross-checking the aggregator, rows 1782–1815 [34] checked by opening, in the author's browser [Claude in Chrome], notices WebFetch could not read). Follow-ups reflected in 67 rows (44 additions, 23 corrections). Pending: 6 moved into the ledger, 3 removed, 9 added. 30 of rows 1619–1815 were re-checked by another AI agent (1 value corrected). Still two notices mentioning attacker-side AI. Dated additions to the prologue, chapters 1–4, H1 of chapter 5 and chapter 7 |
| 2026-12-27 | v12.0 | Twelfth edition, covering notices through the end of 26 December. 2,163 rows, 142 pending. The 1,815 eleventh-edition rows are unchanged; 1816–2163 added (265 disclosed 18–26 December; 83 disclosed on or before 17 December; rows 1816–2069 [254] from the primary-route search and checking leads, rows 2070–2134 [65] from cross-checking the aggregator, rows 2135–2163 [29] checked by opening, in the author's browser [Claude in Chrome], notices WebFetch could not read). Follow-ups reflected in 57 rows (26 additions, 31 corrections). Pending: 11 moved into the ledger, 2 removed, 31 added. 46 rows of municipalities, universities and similar bodies were re-read in the original (values changed in 2), and 30 other rows were re-checked against primary notices by AI agents that had not seen the drafts (wording corrected in 6; no count wrong). Still two notices mentioning attacker-side AI. Dated additions to the prologue (Japanese edition), chapters 1–4, H1 of chapter 5 and chapter 7 |

---

## 📑 Contents

- Prologue: 7 October — two documents on the same day
- Chapter 1: The anomaly of scale — not the count, but the size
- Chapter 2: A map of vectors — not one hole, but many
- Chapter 3: Four tiers of evidence — who said what, and how far
- Chapter 4: The ledger
- Chapter 5: Eight explanations — supported, refuted, undetermined
- Chapter 6: The defender's bet — Glasswing's timeline and ARTEX's
- Chapter 7: Japan as an observation point — what can and cannot be said
- Epilogue: The ledger does not close

---

## 🤝 Contributing

**This book does not accept pull requests.** The author is the sole writer, by design. Keeping units unconverted, statuses unupgraded and vectors unfilled are constraints that drift as writers multiply, and a drifting ledger cannot be used for verification.

Issues are welcome, of two kinds: **corrections** (a figure or unit that does not match the notice, a wrong date, a dead URL, a vector classification that does not match the notice's wording — the author checks against the primary notice and appends a correction without deleting the original row, crediting the reporter), and **primary-source locations** for the eleven pending cases (the author reaches the source, verifies it, and admits the row without discretion).

(Corrected 15 November 2026)  
The pending cases number 120 as of the sixth edition (14 November 2026), not eleven.

(Added 24 November 2026)  
The pending cases number 126 as of the seventh edition (21 November 2026).

(Added 26 November 2026)
The pending cases number 129 as of the eighth edition (26 November 2026).

(Added 5 December 2026)
The pending cases number 114 as of the ninth edition (5 December 2026).

(Added 11 December 2026)
The pending cases number 124 as of the tenth edition (11 December 2026).

(Added 19 December 2026)
The pending cases number 124 as of the eleventh edition (19 December 2026).

(Added 27 December 2026)
The pending cases number 142 as of the twelfth edition (27 December 2026).

Issues that include a verdict — "AI caused this," "AI had nothing to do with it" — are accepted minus the verdict. The book records only what primary sources say.

---

## 🔗 Related Projects

This book is part of an interconnected ecosystem of open-source projects.

| Project | Description | Link |
| --- | --- | --- |
| **The AI Strategist**               | Defining the AI Strategist role with practical frameworks for the BTC intersection                              | [GitHub](https://github.com/Leading-AI-IO/the-ai-strategist)              |
| **Depth & Velocity**                | A methodology for new business development in the generative AI era                                             | [GitHub](https://github.com/Leading-AI-IO/depth-and-velocity)             |
| **The Silence of Intelligence**     | Systematizing Anthropic CEO Dario Amodei's philosophy — Industry Anatomy Series #2                              | [GitHub](https://github.com/Leading-AI-IO/the-silence-of-intelligence)    |
| **The Anatomy of Anthropic**        | A comprehensive dissection of Anthropic's strategy, products, research, and safety                              | [GitHub](https://github.com/Leading-AI-IO/the-anatomy-of-anthropic)       |
| **The Palantir Impact**             | Dissecting Palantir Foundry's ontology strategy — Industry Anatomy Series #1                                    | [GitHub](https://github.com/Leading-AI-IO/palantir-ontology-strategy)     |
| **What They Won't Teach You**       | What the AI-advantaged generation won't teach you about AI and the "Thinking OS"                                | [GitHub](https://github.com/Leading-AI-IO/what-they-wont-teach-you)       |
| **The Edge of Intelligence**        | When AI runs on your device: the end of cloud, the beginning of edge                                            | [GitHub](https://github.com/Leading-AI-IO/edge-ai-intelligence)           |
| **The Redesign of Design Strategy** | Redefining design strategy, including a structural analysis of IDEO's decline                                   | [GitHub](https://github.com/Leading-AI-IO/design-strategy-in-the-ai-era)  |
| **The Orchestrator**                | The first-ever definition of the rarest role in the AI era                                                      | [GitHub](https://github.com/Leading-AI-IO/the-orchestrator-in-the-ai-era) |
| **Advertising, Redesigned**         | An open-source book exploring the future of advertising in the AI era through strategic analysis of 7 companies | [GitHub](https://github.com/Leading-AI-IO/advertising-redesigned)         |
| **The AI Organization**             | The root cause of AI failure is not technology. Organizational theory for the AI era                            | [GitHub](https://github.com/Leading-AI-IO/the-ai-organization)  |
| **The Structural Shift from SaaS**  | SaaS Is Dead: The Structural Shift from SaaS to Service-as-a-Software                                           | [GitHub](https://github.com/Leading-AI-IO/saas-is-dead-the-next-ai-business-model)  |
| **The 10:80:10 Principle**          | The optimal balance for human-AI synergy:「10:80:10」in the AI era.                                             | [GitHub](https://github.com/Leading-AI-IO/the-10-80-10-principle)  |
| **A Trillion Dollars and a Firebomb** | The Parallel Realities of the AI Era | [GitHub](https://github.com/Leading-AI-IO/a-trillion-and-a-firebomb) |
| **The End of the Attention Economy** | The End of the Attention Economy. What Should the Next SNS Look Like? | [GitHub](https://github.com/Leading-AI-IO/the-attention-economy-is-over)  |
| **The Growth Engine of Anthropic** | Decoding the $1T Trajectory | [GitHub](https://github.com/Leading-AI-IO/the-growth-engine-of-anthropic)  |
| **The Agentic Commerce Economy** | When AI Agents Buy, the Advertising Model Paradigm Shift | [GitHub](https://github.com/Leading-AI-IO/agentic-commerce-economy)  |
| **Will ai break the planet** | The AI Infrastructure Boom and the Race Against the Climate's Point of No Return | [GitHub](https://github.com/Leading-AI-IO/will-ai-break-the-planet)  |
| **The-forward-deployed-shift** | The Forward Deployed Shift — Where Value Survives When "Building" Is Over | [GitHub](https://github.com/Leading-AI-IO/the-forward-deployed-shift)  |
| **Frontier-Grade Open Weights** | They Matched the Frontier. But No One Can Hold Them | [GitHub](https://github.com/Leading-AI-IO/frontier-grade-open-weights)  |
| **Earned-ai-model-optionality** | AI Models Are Switchable. But Only for Companies That Made Them So | [GitHub](https://github.com/Leading-AI-IO/earned-ai-model-optionality)  |
| **Us-china-ai-competition** | The Layers of US-China AI Competition — What is being decided is not who is stronger, but who writes the terms | [GitHub](https://github.com/Leading-AI-IO/us-china-ai-competition)  |
| **The China AI Registry** | The five Chinese AI models you can name are under 1% of the ones China counts | [GitHub](https://github.com/Leading-AI-IO/the-china-ai-registry)  |
| **The AI Forecast Registry** | The AI Forecast Registry — Recording What Was Predicted, Before It Resolves | [GitHub](https://github.com/Leading-AI-IO/the-ai-forecast-registry)  |
| **the Japan Breach Registry 2026** | The Japan Breach Registry 2026 | [GitHub](https://github.com/Leading-AI-IO/the-japan-breach-registry-2026)  |
| **Enterprise Security in The AI Era** | Where the Patch Ends — Reading Enterprise Security in the AI Era from the World’s Proposals | [GitHub](https://github.com/Leading-AI-IO/enterprise-security-in-the-ai-era)  |
| **Which Jobs Disappear First in the AI Era** | Which Jobs Disappear First in the AI Era — What the Evidence Says About AI and Employment | [GitHub](https://github.com/Leading-AI-IO/which-jobs-disappear-first-in-the-ai-era)  |

---

## 👤 Author

**Satoshi Yamauchi** (山内 怜史) — AI Strategist & Business Designer at Sun Asterisk Inc.; Founder / AI Strategist at [Leading.AI](https://www.leading-ai.io/). Fifteen-plus years across Business, Technology and Creative: IT consultant and PL/PM on 40 projects at Future Architect, business strategy and new-business development at Recruit, and at Sun Asterisk the author of "Depth & Velocity," a methodology for new-business development in the age of generative AI.

* [📒 Note](https://note.com/satoshi_yamauchi) · [🌐 Leading.AI](https://www.leading-ai.io/)

---

## 📝 License

Published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Quote, reproduce and adapt freely with attribution.

Copyright (c) 2026 Leading.AI

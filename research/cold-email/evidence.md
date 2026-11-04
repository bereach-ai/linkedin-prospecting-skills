# Evidence: every claim and how strong it is

Strength: **A** official rule or law; **B** large study with a sample size (vendor, observational); **C** small,
unclear method, or one practitioner; **D** untraced or contradicted. "Used" says whether the skill relies on it.

## Rules and law

| Claim | Source | Strength | Used |
|---|---|---|---|
| All senders to Gmail need SPF or DKIM, PTR, TLS, spam rate under 0.3% | Google 81126 | A | yes |
| Bulk = close to 5,000 a day to Gmail from one domain; status permanent | Google 14229414 | A | yes |
| Bulk senders need SPF, DKIM, DMARC (p=none) and alignment | Google, Yahoo | A | yes |
| Aim under 0.1% spam rate | Google 81126 | A | yes |
| Start low, grow volume slowly, no bursts | Google 81126 | A | yes |
| One-click unsubscribe for marketing and subscribed mail (bulk) | Google, Yahoo, RFC 8058 | A | yes |
| Honor unsubscribes within 2 days | Yahoo | A | yes |
| Outlook.com: over 5,000 a day need SPF, DKIM, DMARC; junk then 550 5.7.515 | Microsoft Postmaster | A | yes |
| Never retry a hard bounce | Microsoft Postmaster | A | yes |
| CAN-SPAM has no B2B exception; postal address, opt-out, 10 business days, no deceptive subject | FTC | A | yes |
| Up to $53,088 per violating email | FTC (2024 figure) | A | yes |
| France: B2B email without consent if job-related, informed of origin and purpose, easy opt-out | CNIL (June 2026, golden rules) | A | yes |
| France: a found work address kept only if first contact follows; drop on objection | CNIL (Oct 2026) | A | yes |
| France: EUR 240,000 fine for restricted contacts, retention, transparency | CNIL (Dec 2024) | A | yes |
| UK: corporate bodies no consent; sole traders need consent | ICO PECR | A | yes |
| GDPR legitimate interest for direct marketing is not automatic, needs a balancing test | EDPB 1/2024 via law-firm summary | A (read through B) | yes |
| Germany: B2B cold email needs prior consent (UWG 7) | IHK, vendor blogs | C | yes, as "risk, check a lawyer" |

## The email

| Claim | Source | Strength | Used |
|---|---|---|---|
| Interest CTA books meetings 30% vs 15% specific time vs 13% open-ended (cold) | Gong Labs, 304,174 emails | B | yes |
| Specific-time CTA wins inside live deals (37%) | Gong Labs | B | yes |
| 50 to 100 words best; sharp drop above 100 | Gong 2026, 1M+ cycles | B | yes |
| Subject 1 to 4 words opens best | Gong 2026 | B | yes |
| Subject 5 to 6 words best | Hunter 2025 | B | noted, conflicts |
| Subject 36 to 50 characters best | Backlinko 2019, link building | C for sales | no |
| 0 to 50 words +23% replies; 3rd to 7th grade reading 1.66x; no long sentences 1.57x; mobile formatting +24% | Lavender 2026, dataset not stated | C | yes, as direction |
| Under 50 words best per contact | Smartlead 2026, 850M | B | yes |
| Elite first emails under 80 words | Instantly 2025 data | B | yes |
| Word count alone weak (correlation small) | Hunter | B | yes |
| Two custom attributes 5.6% vs 3.6% none | Hunter 2025 | B | yes |
| Manually edited 5.2% vs automated 4.4% | Hunter 2025 | B | yes |
| 69% of US decision makers bothered by AI-written email | Hunter survey | B (self-report) | yes |
| 65% name pushy copy, 61% irrelevance as why cold email fails | Hunter survey | B (self-report) | yes |
| "Quick question" subject 2.5% vs 2.9% replies | Hunter 2025 | B | yes |
| Tracking off 7.4% vs on 4.4% replies | Hunter 2025 | B | yes |
| Images, attachments, emojis, weekday: no meaningful effect | Hunter 2025 | B | yes |
| Executives 30.2% less likely to reply | Gong 2026 | B | yes |
| Value offer (benchmark, peer story) beats meeting ask with executives | Gong 2026 | B (no number in text) | yes |
| Buzzwords and vague ROI cut replies | Gong 2026 | B (no number in text) | yes |
| Neutral to slightly formal tone +11% | Lavender 2026 | C | yes |
| Lowercase subjects open better | attributed to Gong, unverified; Reply.io says the opposite | D | no |
| Personalized subject lines +26% opens | attributed to Mailshake or Experian, untraced | D | no |
| Spam trigger words decide filtering | contradicted by deliverability experts | D | no |

## Sequence and timing

| Claim | Source | Strength | Used |
|---|---|---|---|
| 1 email 3.3% vs 3 emails 6.8% total replies | Hunter 2025 | B | yes |
| 58% of replies from step 1 | Instantly 2025 data | B | yes |
| 41% of replies from step 1, 59% from steps 2 to 6 | Belkins 2025, 7.5M | B | yes, shows datasets differ |
| Step 2 as a reply in thread about 30% better | Instantly | B | yes |
| Touches 3 to 4 days apart | Instantly | B | yes |
| 2 to 3 follow-ups optimal, 2 to 3 days apart | Woodpecker, method not described | C | yes |
| 3 to 5 steps | Belkins | B | yes |
| 4 to 7 touches | Instantly (sells sequences) | B, conflicted | no, we cap at 4 |
| 4 to 7 steps get 27% vs 9% | secondary write-ups of Instantly | D | no |
| One follow-up +65.8% | Backlinko 2019, link building | C | no |
| 16 touches over 30 days, multi-channel | Becc Holland | C | no, out of scope |
| Wednesday best day | Instantly, Backlinko | B, small gap | no |
| No day-of-week effect | Hunter | B | yes |
| 80% of sales need 5 follow-ups | 1942 survey or nothing | D | no |
| 44% of salespeople quit after one follow-up | no study | D | no |

## Volume and setup

| Claim | Source | Strength | Used |
|---|---|---|---|
| 20 to 49 a day per mailbox: 5.7% vs 4.5% | Hunter 2025 | B | yes |
| 21 to 50 recipients a campaign 6.2% vs 500+ 2.4% | Hunter 2025 | B | yes |
| Custom domain 5.2% vs free webmail 2.5% | Hunter 2025 | B | yes |
| 1 or 2 people per company 5.1% vs 3+ 3.5% | Hunter 2025 | B | yes |
| Multiple contacts per company +93% | Backlinko 2019, link building | C | no, conflicts with Hunter |
| Typical bounce 1.54%, danger 2% | Smartlead 2026 | B | yes |
| Bounce under 2% | Instantly | B | yes |
| Typical mailbox sends 13.9 a day, 50 safe | Smartlead 2026 | B | yes |
| Warm-up networks broke Gmail API terms | GMass, its own account of Google's demand | C | yes |
| Warm-up networks are fake engagement | Word to the Wise via Suped | C | yes |
| Lookalike (cousin) domains discouraged | M3AAWG 2026 | A (industry body) | yes |
| Apple is about 77% of tracked opens; MPP opens unreliable | Litmus Sep 2026 | B | yes |
| Reply rates differ up to 7.6x by definition | lemlist compilation | B | yes |

## Frameworks

| Claim | Source | Strength | Used |
|---|---|---|---|
| AIDA invented by Lewis in 1898 | repeated online | D (Iwamoto 2024 found no evidence) | no |
| Any framework beats another | none found | D | no |
| One premise reused across the sequence; never fake one | Becc Holland | C | yes |
| Relevance to the role beats compliment personalization | Jason Bay | C | yes |
| Short referral ask to a senior person | Aaron Ross | C | yes, as one option |
| French B2B: vous by default | practitioner consensus | C | yes |

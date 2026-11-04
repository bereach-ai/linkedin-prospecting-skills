# Cold email: what we studied and what holds

Research for the cold-email skill, done on 2026-10-29 from the web. Nothing was taken as given: every number
below was traced to the page that first published it, or marked untraced. Every URL is in `sources.md`; every
claim with its strength is in `evidence.md`.

## How to read the evidence

Four levels, used in every file here.

| Level | Means | Example |
|---|---|---|
| OFFICIAL | A mailbox provider, a regulator or a standard says it | Google: spam rate under 0.3% |
| STUDY | Measured, with a sample size. In cold email this is almost always a sending tool's own customer data, observational, not a controlled test. Marked "vendor study". | Hunter, 31M emails, 2025 |
| PRACTITIONER | A named expert's method or advice, no published data | Josh Braun's 4T |
| UNTRACED | Repeated everywhere, no primary source found | "80% of sales need 5 follow-ups" |

Two warnings that apply to every vendor number:

1. **"Reply rate" means different things.** The same year, one tool reports an average of 3.43% (all replies,
   per email sent), another a median of 0.74% (per contact, only senders with 500+ emails), another 0.45%
   (human replies only). Never compare numbers across vendors. Compare only inside one dataset.
2. **Open rates are dead as a measure.** Apple Mail opens are about 77% of all tracked opens (Litmus, Sep 2026),
   and Apple's Mail Privacy Protection loads every email whether read or not. Only replies count.

## 1. The rules of the road (OFFICIAL)

### Google (Gmail), from 1 February 2024

- **Every sender:** SPF or DKIM, valid forward and reverse DNS, TLS, RFC 5322 format, spam rate under 0.3% as
  Postmaster Tools reports it.
- **Bulk sender** (close to 5,000 messages a day to personal Gmail accounts from one primary domain): SPF and DKIM
  and DMARC (p=none is enough), the From domain aligned with SPF or DKIM, and one-click unsubscribe on
  "marketing and subscribed messages". Bulk status never expires.
- **Spam rate:** keep it under 0.1%, never reach 0.3%. Above 0.3% a sender is "ineligible for mitigation" until
  seven days below it.
- **Volume:** "Start with a low sending volume to engaged users, and slowly increase the volume over time."
  "Avoid sending email in bursts."
- **Enforcement** ramped up in November 2025 with temporary and permanent rejections.
- Google never says whether one-to-one cold email counts as "marketing". It says the recipients decide what kind
  of mail they receive. So the safe reading: a cold email is commercial, treat it as such.

### Yahoo, from February 2024

Same shape: SPF or DKIM for all; SPF and DKIM and DMARC (p=none, must pass) for bulk; spam rate under 0.3%;
one-click unsubscribe (RFC 8058 POST highly recommended) plus a visible unsubscribe link; **honor unsubscribes
within 2 days**.

### Microsoft (Outlook.com), from 5 May 2025

Domains sending over 5,000 a day to Outlook.com: SPF must pass, DKIM must pass, DMARC at least p=none aligned
with one of them. Non-compliant mail goes to junk first, then may be rejected with `550 5.7.515`. For everyone:
never retry a hard bounce, stop mailing an address that keeps failing, make unsubscribe easy to find.

### What this means for one salesperson

A person sending 20 to 50 cold emails a day is far below every bulk line. The rules that still bite at any
volume: authentication (SPF and DKIM, and DMARC because it is free and later rules assume it), spam complaints
(every "report spam" counts, and 0.3% is 3 reports in 1,000), and hard bounces (a sign of a bought or guessed
list). The bulk rules are the direction of travel: build to them now.

## 2. The law (OFFICIAL)

### United States: CAN-SPAM

"The law makes no exception for business-to-business email." No consent needed, but every commercial email
must: not lie in its headers, not mislead in its subject, say it is an ad (clearly), carry a valid postal
address, explain how to opt out, honor an opt-out **within 10 business days**, and the company whose product is
promoted is responsible for whoever sends. Up to $53,088 per email in violation (FTC, January 2024 figure).

### European Union: GDPR plus the ePrivacy rules

- A work email with a person's name in it is personal data. The legal basis for B2B prospecting is usually
  **legitimate interest** (GDPR art. 6.1.f). Recital 47 says direct marketing "may be regarded" as one. The EDPB
  (Guidelines 1/2024, 8 October 2024) insists it is not automatic: a three-part test (real interest, necessity,
  balancing against the person's reasonable expectations) must be passed and documented.
- The ePrivacy Directive leaves each country to decide for emails to businesses. So the rule differs by country:
  - **France (CNIL):** no prior consent for a professional if the message is "en rapport avec les fonctions
    exercées à titre professionnel" (selling accounting software to a CFO: yes; a holiday offer to a work
    address: no), the person is told where their data came from and why they get the message, and can refuse
    simply and for free in every message. The sender's identity must be clear.
  - **France, finding an address** (CNIL, 16 October 2026, "Reconstitution d'adresses électroniques
    professionnelles"): allowed on legitimate interest, "ni automatique ni systématique". Keep the address only
    if a real first contact happens within a reasonable time; drop it at once if the person objects; people who
    hide their contact details cannot reasonably expect it.
  - **France, enforcement:** in December 2024 the CNIL fined a French contact-data company (KASPR) EUR 240,000
    for collecting contact details people had restricted, keeping them too long, and not telling people the
    source. The lesson for a sender: know where each address came from and say so if asked.
  - **United Kingdom (PECR):** corporate bodies can be emailed without consent; sole traders and some
    partnerships count as individuals and need consent. Always identify yourself and offer an opt-out. UK GDPR
    still covers named work addresses. The ICO page is under review after the Data (Use and Access) Act.
  - **Germany (UWG section 7):** commercial email to a business generally needs prior consent. There is no B2B
    exemption for email as there is (narrowly) for phone calls. Cold email to German recipients is a legal risk;
    secondary sources only, check with a lawyer.

## 3. Writing frameworks: what each one is

None of these has a published controlled test showing it beats the others. They are shapes, not proof. The
evidence is about the ingredients (short, relevant, one soft ask), and any shape that keeps those works.

| Framework | Parts | Origin and status |
|---|---|---|
| AIDA | Attention, Interest, Desire, Action | Advertising model, usually credited to E. St. Elmo Lewis in 1898. A 2024 history paper (Iwamoto, Japan Marketing History Review) found no evidence for that date. Built for ads, too long for a cold email as is. |
| PAS | Problem, Agitate, Solve | Classic direct-response copy formula, no traceable inventor. "Agitate" easily turns pushy, the top reason decision makers give for ignoring cold email (Hunter survey, 65%). |
| BAB | Before, After, Bridge | Copywriting formula, no traceable inventor. Good when the change is easy to picture. |
| QVC | Question, Value, Call to action | Open on a question about their situation. Practitioner template, no traceable origin. |
| 3Ps | Praise, Picture, Push | Sincere specific praise, the outcome they want, a small ask. Practitioner template; only works with a real thing to praise. |
| 4T | Trigger (or Truth), Think, Third-party validation, Talk | Credited to Josh Braun. A plain fact about their world, a question that makes them think, how peers handle it, an invitation to talk. Secondary sources disagree on the first T ("Truth" or "Trigger"). |
| Premise, Hook, CTA, Push/Pull | Four lines | Becc Holland (Flip the Script). The premise is the "why now, why you" from research, 100% about them; reuse one premise across the whole sequence; if no real premise exists, fall back to persona relevance, never fake one. |
| Reason, Problem, Proof, Ask | Four parts | Jason Bay (Outbound Squad), per podcast summaries. Relevance over personalization: the message is about a problem the role has, not a compliment about their post. |
| JM Spear and clusters | Three sentences: pain or fear, solution, relevance; then two short bumps ("Thoughts?") | Justin Michael (Justin Michael Method). Very short, no greeting, specific numbers, binary ask. Clusters about four days apart. Deliberately odd formatting is part of his method; we do not adopt that part. |
| Cold Calling 2.0 referral email | Short plain email to a senior person asking who handles X | Aaron Ross, Predictable Revenue (2011), the Salesforce outbound team. The method's core is specialised prospecting roles and short plain referral asks. Results quoted online are vendor retellings. |
| Compliment, Case study, CTA | Three lines | Alex Berman (The Cold Email Manifesto). Agency outreach; problem-first openers beat product-first openers in his scripts. |

**What they share** (and what the skill keeps): one person, one reason they would care now, one proof, one small
question. Every framework collapses to "Why you, why now, why us, small ask".

## 4. What the data says about the email itself

All STUDY level, vendor data, observational. Read them for direction, not for exact numbers.

### Length

- Gong (1M+ executive sales cycles, 2026): replies "drop sharply" above 100 words; best 50 to 100.
- Lavender (dataset not stated, 2026): 0 to 50 words get 23% more replies; 3rd to 7th grade reading level 1.66x;
  no long sentences 1.57x; mobile formatting 24% more replies; neutral to slightly formal tone 11% more.
- Smartlead (850M+ emails, Jan to Jun 2026): under 50 words best (1.47% per contact against about 1.03% at 100
  to 149).
- Instantly (2025 data): top first emails under 80 words.
- Hunter (31M, 2025): word count alone barely matters; 61 to 80 and 181 to 200 both did fine.
- **Verdict:** short wins in every dataset that measures it, but length is a weak lever compared with
  relevance. Aim for 50 to 90 words for a first email, under 50 for follow-ups.

### Subject line

- Gong (2026): 1 to 4 words open best. Hunter: 5 to 6 words best. Backlinko (12M **link-building** emails, 2019,
  not sales): 36 to 50 characters best. Mobile shows about 30 to 40 characters.
- Hunter: a fake "quick question" subject did worse (2.5% replies against 2.9%).
- Lowercase subjects: claims both ways (one vendor says better, Reply.io measured 3.46% fewer opens). Untraced.
- **Verdict:** short, plain, about them, never deceptive (CAN-SPAM forbids misleading subjects; a fake "Re:" is
  one).

### Personalization

- Hunter (2025): two custom attributes 5.6% replies against 3.6% with none; manually edited emails 5.2% against
  4.4% fully automated; 67% of surveyed decision makers say public-information personalization makes them more
  likely to reply; 69% (US) are bothered by AI-written email.
- Backlinko (link building, 2019): personalized body +32.7%.
- Practitioners agree on the kind: relevance to their job and situation (Bay, Holland) beats a compliment about a
  post. Holland: research once, find one premise, reuse it in every step.

### Call to action

- Gong Labs (304,174 emails): a meeting followed within 10 days for 30% of "interest" asks ("Is this worth
  exploring?"), 15% of "specific time" asks, 13% of "open-ended" asks. In live deals the order flips (specific
  time 37%). STUDY, the strongest single CTA number in the field.
- Gong (2026, executives): offering something of value (a benchmark, how a peer solved it) beats asking for a
  meeting. Buzzwords and vague ROI claims cut replies.

### Tracking, links, format

- Hunter (2025): tracking off 7.4% replies, on 4.4%. Correlational, but large and consistent with the
  deliverability view that tracking pixels and wrapped links look like bulk mail.
- Hunter: images, attachments, emojis and day of the week showed no meaningful effect.
- Plain text from a person's own mailbox is the practitioner default.

## 5. Sequences and follow-ups

- Hunter (2025): one email 3.3% total replies, three emails 6.8%. Gains stop after about three or four.
- Instantly (2025 data): 58% of replies come from the first email; step 2 written as a short reply in the same
  thread about 30% better than a formal follow-up; touches 3 to 4 days apart; replies continue past step 10 at
  low rates; they recommend 4 to 7 touches (their own product sells sequences).
- Belkins (7.5M emails, 2025, an agency): step 1 0.59% reply, later steps 0.28% to 0.34%; 41% of replies from
  step 1 and 59% from steps 2 to 6; they recommend 3 to 5 steps.
- Smartlead (2026): typical sequence 3 emails; email 1 1.18% per contact, email 7 0.33%.
- Woodpecker (2025, method not described): 2 to 3 follow-ups optimal, at least 2 to 3 days apart.
- Backlinko (link building, 2019): one follow-up +65.8% replies.
- Becc Holland (practitioner): 16 touches over 30 days across channels; keep email 2 simple.
- **Verdict:** 3 to 4 emails over two to three weeks. The first email does most of the work, follow-ups roughly
  double the total. Every follow-up must add something (a new angle, a proof, an easy out), not "bumping this".
- **Folklore:** "80% of sales need five follow-ups" traces back to a 1942 survey of under 40 people, or to
  nothing; "44% of salespeople give up after one" has no study behind it.

## 6. Volume and the sending setup

- Hunter (2025): 20 to 49 emails a day per account 5.7% replies against 4.5% overall; campaigns of 21 to 50
  recipients 6.2% against 2.4% for 500+; custom domain 5.2% against free webmail 2.5%; contacting 1 or 2 people
  per company 5.1% against 3+ people 3.5%.
- Smartlead (2026): typical mailbox sends 13.9 a day; 50 cited as a safe limit; typical bounce 1.54%, 2% the
  danger line.
- Hunter average bounce 3.6%, unsubscribe 1.6%.
- Google Workspace caps a user at about 2,000 messages a day (the help page; Google says it can change). Far above
  what a cold sender should use.
- **Warm-up:** Google's own advice is to start low and grow slowly. Automated "warm-up networks" (inboxes that
  send each other mail and fake opens): GMass shut its network in January 2023 after Google said it broke the
  Gmail API terms; deliverability experts (Word to the Wise) call it fake engagement providers detect. No
  independent test shows it works. Real warm-up = real mail to real people, growing slowly.
- **Lookalike domains:** cold senders often send from a second domain to protect the main one. The M3AAWG sender
  best practices (2026) discourage cousin domains. Low volume from the real domain to well-chosen people is the
  cleaner path; a second domain does not fix bad targeting.

## 7. Timing

- Instantly: Tuesday and Wednesday best, Wednesday highest; Friday most auto-replies. Backlinko: Wednesday best,
  weekend worst, gap small. Hunter: no meaningful day-of-week effect.
- **Verdict:** weekdays, the recipient's working hours. Exact "best hour" claims are folklore.

## 8. French senders

- Vouvoiement is the default in French B2B cold email; tutoiement only when the person or their company writes
  that way (startup culture), and never on the first email to a large company. Practitioner consensus, no data.
- French subject lines run longer in characters; keep them under about 40 characters for mobile.
- The CNIL rules above (job relevance, say where the data came from, easy opt-out in every message) shape the
  footer of every French email.

## 9. Open questions

- No controlled test compares frameworks. Any claim that one framework "converts better" is untraced.
- No independent test of warm-up networks, of lowercase subjects, or of send hour.
- The Gong 85M-email guide is behind a form; its figures are not public and are not used.
- German law: only secondary sources read.


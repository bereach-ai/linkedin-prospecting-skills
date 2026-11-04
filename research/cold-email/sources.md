# Sources

Read on 2026-10-29 unless stated. Level: OFFICIAL, STUDY (vendor study unless said otherwise), PRACTITIONER,
SECONDARY (a summary of someone else's work, used only when the primary was not reachable).

## Mailbox providers and standards

- https://support.google.com/a/answer/81126 (OFFICIAL, Google): sender guidelines; all senders vs bulk, SPF/DKIM/DMARC, spam rate 0.1% and 0.3%, start low and grow slowly, no bursts.
- https://support.google.com/a/answer/14229414 (OFFICIAL, Google): guidelines FAQ; bulk = close to 5,000 a day, permanent status, one-click only for marketing and subscribed mail, enforcement ramp Nov 2025, 7 days below 0.3% to regain mitigation.
- https://senders.yahooinc.com/best-practices/ (OFFICIAL, Yahoo): requirements for all and bulk senders, RFC 8058, honor unsubscribes within 2 days.
- https://substrate.office.com/ip-domain-management-snds/postmaster/Policies (OFFICIAL, Microsoft): Outlook.com high-volume rules from 5 May 2025, junk then 550 5.7.515, never retry hard bounces.
- https://support.microsoft.com/en-us/outlook/fix-ndr-error-550-5-7-515-in-outlook-com (OFFICIAL, Microsoft): the 5.7.515 error explained.
- https://knowledge.workspace.google.com/admin/gmail/gmail-sending-limits-in-google-workspace (OFFICIAL, Google): Workspace sending limits, rolling 24 hours (daily total confirmed only by secondary pages).
- https://www.rfc-editor.org/rfc/rfc8058 (OFFICIAL, IETF): one-click unsubscribe.
- https://www.m3aawg.org/sites/default/files/doc_files/m3aawg-sender-best-common-practices-aug-27-2026.pdf (OFFICIAL, M3AAWG v4.0): cousin domains discouraged, warm-up by real mail.
- https://www.apple.com/legal/privacy/data/en/mail-privacy-protection/ (OFFICIAL, Apple): Mail Privacy Protection loads content regardless of engagement.
- https://www.litmus.com/email-client-market-share (STUDY, Litmus, Sep 2026, 1.5B opens): Apple 76.56%, Gmail 16.10%; MPP opens unreliable.

## Law

- https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business (OFFICIAL, FTC): no B2B exception, the requirements, 10 business days, $53,088 per email.
- https://www.cnil.fr/fr/node/84701 (OFFICIAL, CNIL): "Les règles d'or de la prospection par courrier électronique"; B2B rules, generic addresses, job relevance.
- https://www.cnil.fr/fr/communication-electronique-quelles-regles (OFFICIAL, CNIL, 10 June 2026): B2B without consent if job-related, informed of origin and purpose, simple opposition.
- https://www.cnil.fr/fr/reconstitution-adresses-professionnelles-quel-cadre (OFFICIAL, CNIL, 16 Oct 2026): finding a work address on legitimate interest, keep only if first contact happens, stop at objection.
- https://www.cnil.fr/fr/reconstitution-adresses-professionnelles-vos-droits (OFFICIAL, CNIL, 16 Oct 2026): the person's rights (cited by secondary; not read in full).
- https://cnil.fr/fr/aspiration-de-donnees-sanction-de-240-000-euros-lencontre-de-la-societe-kaspr (OFFICIAL, CNIL, Dec 2024): EUR 240,000 fine on a contact-data company; restricted contacts, retention, transparency.
- https://ico.org.uk/for-organisations/direct-marketing-and-privacy-and-electronic-communications/guide-to-pecr/electronic-and-telephone-marketing/electronic-mail-marketing/ (OFFICIAL, ICO): corporate subscribers vs sole traders, under review.
- https://www.jstage.jst.go.jp/article/jmhr/3/2/3_150/_article/-char/en (STUDY, academic, Iwamoto 2024): no evidence Lewis invented AIDA in 1898.
- https://www.morganlewis.com/blogs/sourcingatmorganlewis/2024/10/gdpr-when-can-data-controllers-rely-on-legitimate-interests-for-data-processing-new-guidelines-from-the-edpb (SECONDARY, law firm): EDPB Guidelines 1/2024, recital 47 not automatic.
- https://www.tensoria.fr/blog/cnil-reconstitution-email-professionnel-prospection-b2b (SECONDARY): summary of the CNIL Oct 2026 sheet; used to find the primary.
- https://www.leto.legal/news/cnil-communications-electroniques-prospection-regles-2026 (SECONDARY, Leto, June 2026): summary of the CNIL June 2026 sheet.
- https://www.ihk-muenchen.de/email-marketing/ (SECONDARY, chamber of commerce): Germany, presumed consent read strictly.
- https://overloop.com/blog/b2b-cold-email-germany-gdpr-compliance (SECONDARY, vendor): Germany, UWG section 7, email needs consent in B2B.

## Studies on the email itself

- https://www.gong.io/blog/this-surprising-cold-email-cta-will-help-you-book-a-lot-more-meetings (STUDY, Gong Labs, 304,174 emails): interest CTA 30%, specific time 15%, open-ended 13% (meeting in 10 days).
- https://www.gong.io/blog/do-execs-really-reply-to-cold-email-here-s-what-the-data-says (STUDY, Gong, 2026, 1M+ executive cycles): 50 to 100 words, subjects 1 to 4 words, value offer beats meeting ask, executives 30.2% less likely to reply.
- https://www.gong.io/resources/guides/how-to-master-cold-email-get-the-data-backed-guide-based-on-85-million-emails (STUDY, Gong, gated): figures behind a form, not used.
- https://hunter.io/the-state-of-cold-email (STUDY, Hunter, 31M emails 2025): reply 4.5%, tracking off 7.4% vs 4.4%, follow-ups, volume, custom domain, personalization, survey.
- https://lavender.ai/blog/6879935-lavender-best-practices (STUDY, Lavender, dataset not stated, Feb 2026): 0 to 50 words +23%, reading level 1.66x, mobile +24%.
- https://www.lavender.ai/blog/the-cold-email-benchmark-report (STUDY, Lavender, Will Allred, 231,818 emails, Mar 2026): reply lift by persona for high-scoring emails.
- https://instantly.ai/cold-email-benchmark-report-2026 (STUDY, Instantly, 2025 data): 3.43% average, 58% of replies from step 1, step 2 as a reply +30%, 3 to 4 days apart, under 80 words, bounce under 2%.
- https://www.smartlead.ai/benchmarks (STUDY, Smartlead, 850M+ emails Jan to Jun 2026): median 0.74% per contact, bounce 1.54%, 13.9 sends a mailbox a day, under 50 words best.
- https://belkins.io/blog/sales-follow-up-statistics (STUDY, Belkins agency, 7.5M emails 2025): reply by step, 3 to 5 steps.
- https://woodpecker.co/blog/follow-up-statistics/ (STUDY, Woodpecker, method not described, Jan 2025): 2 to 3 follow-ups, 2 to 3 days apart.
- https://lemlist.com/blog/cold-email-benchmarks/ (SECONDARY, lemlist, 2026): compiles other vendors; shows reply-rate definitions differ up to 7.6x.
- https://backlinko.com/email-outreach-study (STUDY, Backlinko and Pitchbox, 12M link-building emails, 2019): not sales; subject 36 to 50 characters, follow-up +65.8%.
- https://reply.io/reply-research-subject-lines/ (STUDY, Reply.io): lowercase subjects 3.46% fewer opens; replies fall at 5+ words.
- https://assets.mailshake.com/wp-content/uploads/2025/04/16091740/Cold-Email-Report-2025-Mailshake.pdf (STUDY, Mailshake survey 2025): most cold email under 5% reply (seen through secondary summary).
- https://www.gmass.co/blog/warmup-shutting-down/ (PRACTITIONER, GMass): warm-up network shut 31 Jan 2023 after Google's API demand.
- https://www.suped.com/email-deliverability/answers/are-auto-warmingdeliverability-improvement-services-for-email-marketing-sketchy (SECONDARY, quotes Word to the Wise): warm-up services are fake engagement.

## Practitioners and frameworks

- https://woodpecker.co/?p=13008 (PRACTITIONER, Woodpecker): the 4T format, Truth, Think, Third-party validation, Talk.
- https://app.thejuicehq.com/playlists/9zoUX9R3xChUAVsofrVvC1ZG/content/G4AJisX3ior8tTxE5v2VACqP (SECONDARY, The Juice 2021): Josh Braun's 4T template.
- https://www.skills.sh/sachacoldiq/coldiq-s-gtm-skills/josh-braun-copywriting (SECONDARY): 4T as Trigger, Think, Third-party, Talk.
- https://www.everand.com/podcast/589196076/31-Hooking-relevance-with-personalization-in-competitive-prospecting-Becc-Holland-CEO-Founder-Flip-the-Script-Becc-talks-about-hooking-person (SECONDARY, podcast notes): Becc Holland, Premise, Hook, CTA, Push/Pull; 16 touches in 30 days.
- https://www.antoinebuteau.com/lessons-from-becc-holland/ (SECONDARY): Holland, one premise reused, never fake it.
- https://podwise.ai/dashboard/episodes/4791902 (SECONDARY, podcast notes): Jason Bay, reason, problem, value or proof, CTA.
- https://www.getmagical.com/templates/jbays-cold-email-starter-pack (PRACTITIONER, Jason Bay templates).
- https://aisdr.com/blog/email-framework-justin-michael-method.md (SECONDARY, 2024): Justin Michael Method, Spears and clusters.
- https://anymailfinder.com/blog/predictable-revenue (SECONDARY): Aaron Ross Cold Calling 2.0 referral email.
- https://mdanishs.github.io/2024-09-02-book-notes-cold-email-manifesto (SECONDARY, book notes): Alex Berman, compliment then case study.
- https://saleshandy.com/blog/cold-email-frameworks (PRACTITIONER, vendor): AIDA, PAS, BAB, 3Ps definitions, no ranking data.
- https://en.wikipedia.org/wiki/E._St._Elmo_Lewis (SECONDARY): AIDA attribution.
- https://www.cirrusinsight.com/blog/sales-follow-up-statistics (SECONDARY): the "80% need 5 follow-ups" chain, 1942 survey origin.

## French practice

- https://www.ediware.eu/?p=38083 (PRACTITIONER): vous remains the norm in B2B.
- https://overloop.com/fr/blog/meilleures-lignes-objet-emails-vente (PRACTITIONER, vendor): vous for large accounts, tu for startups.
- https://www.mailjet.com/fr/blog/bonnes-pratiques-emailing/personnalisation-emailing-tutoiement/ (PRACTITIONER): writing without either form.


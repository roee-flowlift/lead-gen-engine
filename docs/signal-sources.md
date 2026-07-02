# Signal Sources — Israeli SMB Automation Leads
Ranked by signal quality for FlowLiftAI's ICP (rule-heavy ops, order flows, ERP).

## Tier 1 — Buying-intent signals (wire first)
1. **Job boards (AllJobs, Drushim, JobMaster, LinkedIn Jobs)** — SMBs posting for
   פקיד/ת הזמנות, מנהל/ת בק אופיס, מזכיר/ה תפעולית, קלדנ/ית. A company hiring a human
   for repetitive data entry is a company that can buy automation instead.
   Method: n8n schedule → search/RSS per keyword → dedupe by company.
2. **Priority ERP ecosystem** — companies listed as Priority users seeking help:
   Priority user forums/Facebook groups, partners' client showcases, job posts
   mentioning "פריוריטי". Your ACP case study speaks directly to them.
3. **Google Maps / business directories per vertical** — driving schools (for
   DriveschoolOS) and distribution/wholesale businesses (for order-agent offering):
   scrape name/phone/site, enrich, filter by review volume (proxy for activity).

## Tier 2 — Growth/change signals
4. **New company registrations (רשם החברות open data / data.gov.il)** — new LTDs in
   target SIC categories; new companies buy systems.
5. **Facebook groups for עסקים קטנים / verticals** — posts complaining about
   orders-by-WhatsApp chaos, invoicing pain, "מחפש המלצה לתוכנה ל...". Manual-assist:
   the workflow drafts a reply; you post from your profile.
6. **Israeli tech/business media (Geektime, Calcalist SMB sections)** — companies
   announcing growth/funding in distribution, retail, logistics.

## Tier 3 — Nurture pool
7. LinkedIn: owners/ops managers at Israeli SMBs 5–50 employees in wholesale,
   distribution, education services. Feed the lead-magnet content engine.

## Compliance guardrails (read before wiring)
- **חוק הספאם (תיקון 40 לחוק התקשורת):** unsolicited *marketing* email/SMS/WhatsApp
  requires prior consent. Practical route: cold outreach via **phone call or
  personalized one-to-one email that is genuine B2B correspondence, not a bulk
  template blast**; get consent, then automate the nurture. The engine therefore
  drafts everything but sends NOTHING without your explicit approval per message.
- WhatsApp cold outreach to non-opted-in numbers also violates Meta policy and
  risks your 360dialog number — use WhatsApp only after first contact/consent.
- Respect robots.txt and rate limits when scraping; prefer official APIs/RSS.

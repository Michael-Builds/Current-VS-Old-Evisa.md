# Armittage vs Current app — feature comparison

| | **Armittage (new)** | **Current app** |
|---|---------------------|-----------------|
| Repo | `evisa-armittage-frontend` | `E-Visa-Frontend` |
| Stack | Next.js — full platform | Angular — applicant portal only |
| API | `api-evdev` (Laravel) | `evisa-central-app` |

**How to read this:** Each table shows **Armittage** vs **Current**.  
**Armittage is the system running at the moment and E-Visa is what was abandoned**
**Yes / No** = does that app have the feature?

---

## Applicant (logged in)

| Feature | Armittage | Current |
|---------|-----------|---------|
| eVisa application (multi-step) | Yes | Yes |
| ETA application | Yes | **No** |
| Application list | Yes | Yes |
| Application detail / status | Yes | Yes |
| Pay for application | Yes | Yes |
| Profile | Yes | Yes |
| Notifications | Yes | Yes |
| Help / support page | Yes | Yes |
| Support ticket chat (open ticket, reply) | Yes | **No** |
| Download issued eVisa PDF | Yes | **No** |
| Respond to “more info requested” (RFI) | Yes | **No** |
| Delete draft application | Yes | **No** |
| 2FA on profile | Yes | **No** |
| Contact verification banner (email/phone) | Yes | **No** |

**Example:** Current has **visa application only** — no **ETA**.

---

## Public website (not logged in)

| Feature | Armittage | Current |
|---------|-----------|---------|
| Marketing homepage | Yes | Yes |
| ETA apply (public, no account) | Yes | **No** |
| Check visa / ETA eligibility | Yes | **No** |
| Visa requirements page | Yes | **No** |
| Application checklist (before you apply) | Yes | **No** |
| Track application | Yes | Yes |
| Help | Yes | Yes |
| Coming soon / password gate | Yes | **No** |
| Verify eVisa at border (QR lookup) | Yes | **No** |
| Register | Yes | Yes |
| Login | Yes | Yes |
| Forgot / reset password | Yes | Yes |

---

## Auth & account

| Feature | Armittage | Current |
|---------|-----------|---------|
| Sign up | Yes | Yes |
| Single-name passport (one of first or surname) | Yes | **No** — both names required |
| Passport name notice on register | Yes | **No** |
| Verify account | Email / phone | OTP at signup |
| Staff / admin / border login pages | Yes | **No** — applicant login only |

---

## Application rules (CG directive)

| Feature | Armittage | Current |
|---------|-----------|---------|
| 90-day max arrival date | Yes | **No** |
| 30-day max stay (eVisa) | Partial on UI | **No** |
| “Scheduled for processing” (archived) + banner | Yes | **No** |
| Deferral message (arrival > 30 days away) | Partial | **No** |
| Passport number format blocking on form | No | Different |
| Passport OCR scan on application | Yes | **No** |
| Sumsub / identity verification | Yes | **No** |
| Visa assistant chatbot | Yes | **No** |
| Service tier / express processing picker | Yes | Different |
| Pricing calculator before pay | Yes | **No** |

---

## Staff & government portals

**Current app:** applicant only — **none of these exist.**

**Armittage has all of:**

| Portal | Included in Armittage |
|--------|------------------------|
| GIS | Case queue, review, approve/deny, assign, SLA, payments, officers, ETA review |
| MFA | Escalations, missions, officers, payments, ETA review |
| Admin | Users, overrides, fraud, broadcasts, audit logs, visa types, settings |
| Border / verify | Search, operations, reports |
| Airline | Manifest, history |
| Helpdesk | Staff support ticket hub |
| Officer shift | Check-in / check-out (GIS/MFA) |
| Escalations | GIS / MFA / focal point review |

---

## Integrations & platform

| Feature | Armittage | Current |
|---------|-----------|---------|
| Real-time updates (Pusher/Reverb) | Yes | **No** |
| Push notifications | Yes | **No** |
| Intercom | Yes | **No** |
| Multiple languages (i18n) | Yes | **No** |
| Separate domains (applicant vs GIS vs MFA) | Yes | **No** |

---

## Legal / info pages

| Page | Armittage | Current |
|------|-----------|---------|
| Privacy policy | Yes | Minimal |
| Terms | Yes | Minimal |
| Data protection | Yes | **No** |
| Terms of use | Yes | **No** |

---

## One-line summary

**Current app has:** login, signup, dashboard, **visa application only**, list/detail, profile, notifications, help, home, tracking, payment.

**Armittage adds:**

1. **ETA** (Current has no ETA)  
2. **GIS, MFA, admin, border, airline, helpdesk** (Current has none)  
3. **CG directive UX** — archived status, 90-day arrival, single-name register  
4. **Richer applicant flow** — RFI, eVisa download, support tickets, OCR, KYC, chatbot, eligibility pages  
5. **Realtime, push, Intercom, multi-domain**

---

## Backend note (for Armittage)

Armittage already expects these even if Current never gets the screens:

1. ETA apply + GIS/MFA ETA review  
2. `archived` status + emails + daily job (30 days before arrival)  
3. Single-name register/profile  
4. 90-day arrival + 30-day stay validation on submit  
5. Full GIS/MFA case workflow  
6. Travel details saved and returned on application detail (fix blank section bug)

Current uses a **different API** today. Align backends or migrate Current to Armittage’s API if one product is the goal.

---

*May 2026*

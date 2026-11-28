# CLAUDE.md · Riche Apply (mayriche-apply)

Read this first. The founder's plain-English summary is in `HANDOVER.md` in `mayriche-business-os`
(this repo has no separate handover).

Last updated: 1 Nov 2026 (apply form v2 live) · documented 28 Nov 2026.

---

## 1. What this is

**Riche Apply** is the public application form the founder sends to prospective professionals:
https://apply.mayriche.co.uk. A single static page that walks the applicant through four
steps and writes one row to the `ladies` table in the shared Supabase project.

- **Audience:** independent professionals who want to be listed on Riche (massage / companionship),
  Mayfair-first, Marylebone-if-right.
- **Positioning rule (22 Oct 2026 Legal Foundation):** Riche is a private booking platform, not an
  agency. The applicant stays independent, sets her own prices, and signs the agreements she
  chooses (Platform Agreement, Agency Agreement with one of the VLVT brands, or both).

## 2. Repo shape

```
index.html             the whole form, one file (~1,650 lines), self-hosted, no bundler
manifest.webmanifest   PWA manifest (installable to Home Screen as "Riche")
icon.svg               R monogram icon (used for favicon, apple-touch-icon and manifest icon)
vercel.json            rewrites /* to index.html, caching headers
```

No build step, no package.json. Edit `index.html` directly, commit, Vercel deploys.

## 3. Hosting and services

| Service | Detail |
|---|---|
| Vercel | Project `mayriche-apply` (`prj_6WcHHA9NtorxuLCChDNFAeoRFHpD`), production domain **apply.mayriche.co.uk**, also reachable at `mayriche-apply.vercel.app`. |
| Supabase | Shared with `mayriche-business-os`: project **`tmbkfekyxwdveenwybwd`**. The apply form writes to `ladies` and uploads files to the private `applications` bucket via two edge functions. |
| Edge functions used (live in `mayriche-business-os/supabase/functions/`) | **`apply-intake`** — mints `{ ref, token }` for the submission session. **`sign-upload`** — mints per-file signed upload URLs. **`send-apply-email`** — fires the confirmation email through Resend. |

## 4. Environment variables (names only — values live in Vercel / Supabase)

- Client-side (hard-coded in `index.html`, publishable only):
  - `SUPABASE_URL`, `SUPABASE_ANON_KEY` — these are the publishable keys, intentionally public.
- Edge-function secrets (in Supabase, shared with the OS project):
  - `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`
  - `RESEND_API_KEY`, `APPLY_FROM_EMAIL`, `REPLY_TO`, `FOUNDER_EMAIL`

Nothing on the client reads a secret.

## 5. The form today (v2, live since 1 Nov 2026)

### Shape

1. **Opening** — "An invitation, not a contract." + three plain lines (independent, review required,
   building check up-front). An editorial charcoal hero panel sits between the wordmark and the
   headline (placeholder for a real Mayfair photograph — swap `.hero-image` background to `url(/hero.webp)`).
2. **Step 1 · About you** — legal name, working name, DOB (3-select, 18+ enforced), nationality,
   languages (dynamic rows with level), phone (Signal preferred), email.
3. **Step 2 · Location & availability** — area restricted to Mayfair / Marylebone (anything else
   stops the flow with a soft-rose banner and `apply@mayriche.co.uk`). Street, postcode, building,
   venue type (private flat owned/rented, serviced apartment, hotel suite). Mandatory walkthrough
   video (entrance → room → bathroom). Days/week, 7-day working hours grid (24h cell when from == to),
   London stay duration, short-notice toggle.
4. **Step 3 · Your work** — years, techniques multi-select (Tantric, Swedish, Deep tissue,
   Nuru, Aromatherapy, Thai, Lomi-lomi, Four-hands, Reflexology, Shiatsu), **one diploma upload
   per selected technique** (dynamic), optional hospitality training, services description in her
   own voice, rate table (30 / 60 / 90 min / 2h / overnight × in-house / mobile — she sets the
   prices, no tiers), right-to-refuse pre-ticked, other agencies textarea, portfolio (up to 8),
   3 full-body photos (front / back / side), 15-second natural self-video (verification only),
   optional intro video, face-blur toggle.
5. **Step 4 · Verification** — passport scan, bank statement (last 3 months — proof of a real
   payment account only, balances can be blacked out), selfie-with-passport (marked confidential,
   never public). Five plain-language consent lines (platform / photos / retention / deletion /
   **house rules: 60/40 split, Friday payments with proof, availability only through the
   receptionists**). Typed signature must match the legal name.
6. **Success overlay** — "Received.", ref, name, email line, "Download as PDF" (uses
   `window.print()`), "Start a new application". Overlay uses a soft sage halo at the top.

### Quality bar applied (28 Oct – 1 Nov)

- **Installable to the Home Screen** (`manifest.webmanifest`, `icon.svg`, apple-mobile-web-app
  meta tags).
- **Loading veil** — thin champagne arc rotating around the R monogram until DOM is ready.
- **First-run guide** — three-plate overlay (Welcome → Save and come back → After you send) on
  the first Begin. Replay / Back / Next / Get started, Esc + arrow keys, dot pager. Seen state
  stored in `localStorage` under `riche_apply_seen_guide_v2`.
- **Translucent sticky top bar** — back arrow (confirms before leaving), step title in small
  spaced capitals, info button that re-opens the guide. 72% bg + 14px backdrop blur.
- **iPhone touches** — 16px form inputs so iOS doesn't zoom on focus,
  `-webkit-overflow-scrolling: touch`, `overscroll-behavior-y: contain`, `overflow-x: hidden`.
- **beforeunload warning** if the applicant has typed anything into Step 1.
- **Autosave** — debounced ~700ms to `localStorage` under `riche_apply_draft_v2`. Soft "Saved"
  pill appears briefly at the bottom.
- **Dark/light theme toggle** (top-right, persisted under `riche_theme`).
- **Soft category tints on the four steps** — butter (01), powder blue (02), rose (03), sage (04).
  Progress bar segments carry them, the eyebrow stripe under each step title picks up the
  matching tint, the opening carries a soft butter halo, the success carries a soft sage halo,
  the Elsewhere stop banner uses soft rose instead of harsh red.
- **Editorial hero panel** on the opening — placeholder waiting for real Mayfair photography.

### Submit flow

```
startApply()            open the form from the opening screen, show first-run guide on first visit
goStep(1..4)            progress, validation per step, top bar title, smooth scroll
pickFile(key, input)    attach File to formData.files, mark upload tile as "filled"
submitApplication()     1. ensureIntakeSession() calls /functions/v1/apply-intake
                        2. for each file: uploadFileToStorage() → /functions/v1/sign-upload then
                           XHR PUT with real onprogress (0-100% on the submit bar)
                        3. insert the ladyRow into `ladies` via the supabase-js client
                        4. sendConfirmationEmail() calls /functions/v1/send-apply-email
                        5. success overlay + history.replaceState to `/<name-slug>-<ref>`
```

Files are uploaded under `<ref>/<type>_<nonce>.<ext>` to the `applications` bucket. The ref is
server-minted (`apply-intake` returns it) so the client cannot spoof.

### What the `ladies` row looks like

Columns kept for filter/search: `lady_name`, `work_name`, `profile_nickname`, `age`,
`date_of_birth`, `nationality`, `languages`, `languages_detail`, `email`, `phone`, `phone_code`,
`phone_local`, `city` (= area), `country_residence` ("United Kingdom"), `local_area`,
`in_house_address`, `years_experience`, `starting_rate` (60-min in-house), `starting_rate_currency`
(GBP), `provide_inhouse`, `provide_mobile`, `availability_schedule`, `availability_notes`,
`copy_id`, `file_bank_statement`, `file_selfie_kyc`, `file_location_check`, `file_fullbody_*`,
`file_video_intro`, `file_portfolio` (array), `profile_photo_url`, `gdpr_signed`, `consent_form`,
`consent_age_verified`, `consent_photo_release`, `signature_name`, `signature_signed_at`,
`stage` ("Just Applied"), `availability_status` ("Inactive"), `source` ("apply.mayriche.co.uk"),
`special_requests` (other agencies free text).

**Source of truth for the OS review view: the `application_payload` JSONB column**, which
carries the full form snapshot structured `{ version: 3, submitted_at, area, step1, step2, step3,
step4 }`. Writing started 4 Nov 2026 so earlier `ladies` rows have `application_payload = null`;
treat missing payloads as "legacy applicant" and fall back to the structured columns.

A sibling column `application_review` starts `{}`. Reserved for per-item flags
(e.g. `{ "step3.id_copy": "approved", "photo.fullbody_front": "declined" }`) added by the OS
reviewer. Nothing in this repo writes to it.

## 6. Database migrations applied (from this chat)

Applied against the shared Supabase project `tmbkfekyxwdveenwybwd`. Additive, no data loss.

| Migration | Adds |
|---|---|
| `ladies_application_review_workflow` | `gender` (text), `step{1,2,3}_decision` (text: 'accepted'/'declined'), `step{1,2,3}_decided_at` (timestamptz), `step{1,2,3}_decided_note` (text) |
| `ladies_application_payload` | `application_payload` (jsonb), `application_review` (jsonb default `'{}'`) |

These were applied before the OS was rebuilt into React in `app/`. The current React OS does
not yet read any of them — the Application review UI is still to be built (see §8 below).

## 7. Positioning and copy (Riche voice)

The form reads English, old-money quiet, "an invitation, not a contract." Direct quotes used
throughout, all inside `index.html`:

- "Riche is a private booking platform for independent professionals in Mayfair. We don't employ
  you. We don't promise bookings."
- "Riche does not set tiers and does not set prices. You write what you offer, you set your own
  rates."
- "By invitation" — the hero caption, flanked by two hairlines.
- "60% to me, 40% commission to Riche. Payments go out every Friday with proof of transfer.
  Daily availability is confirmed only through the receptionists, never direct with clients."
- Stop banner (when area = Elsewhere): "We don't currently list outside Mayfair or Marylebone. If
  you plan to move into one of those areas, write to us at apply@mayriche.co.uk and we'll keep
  your note on file."

Vocabulary in the UI is "professional" (not "lady"), "companion" (not "escort"). The word
"massage" stays only in service descriptions.

## 8. Known gaps, decisions deferred, next steps in order

### Top priority before anything else

1. **Repaint the apply form to the 28 Nov 2026 house style.** The current form uses the
   superseded palette (charcoal / ivory / chalk / butter / gold + Cormorant + Jost + 6px radii).
   The official tokens from `.designrules` and `app/src/styles/tokens.css` in the business-os
   repo are now ink blue `#415C72`, cerulean `#9BB7D4`, porcelain `#CFDDE8`, linen `#FAF8F4`,
   ivory paper `#F2E9DB`, saddle leather `#805C46`, espresso ink `#49362D`, with Pinyon Script
   (names + the M.), Cinzel (uppercase titles), Cormorant Garamond light (headings), Lato
   (body). Apply must match before any new feature work.

### Iteration 2 (next feature pass)

2. **Right-to-work check** per the Legal Foundation §11C (from 1 Oct 2026, up to £60,000 penalty
   per person):
   - UK / Irish → certified digital ID (Yoti / Onfido) on the passport already uploaded.
   - Everyone else → Home Office share code, checked online with DOB.
   - The bank statement is NOT right-to-work evidence; it stays as proof-of-account only.

### Iteration 3 (legal signing)

3. **DocuSign flow** for the three or four agreements, per Legal Foundation §12:
   - Platform Agreement (Riche) — if the applicant chose Platform or Both.
   - Agency Agreement (VLVT) — if the applicant chose Agency or Both.
   - NDA, Content Licence (photos / video / AI use), and a **separate signed Declaration of no
     illegal activity** — never a buried clause.
   - On submit, the signed bundle is emailed to the applicant, stored in the Mayriche platform,
     and stored in Google Drive (the founder keeps a mirror). Currently the success screen only
     offers `window.print()` — replace with a real PDF.

### Nice-to-have

4. Replace the hero placeholder panel with a real Mayfair photograph (swap `background` on
   `.hero-image` to `url('/hero.webp') center/cover`). The frame, aspect-ratio and caption stay.
5. The photoshoot / videoshoot sections on the form reference the existing offer ("we'll do a
   proper shoot after acceptance") — once the OS review UI lands, turn that into a real
   workflow (schedule the shoot, mark the row ready to list).

## 9. Known bugs / caveats

- The form uses the superseded palette (see §8.1). Reads correct, but out of brand.
- The hero on the opening is a placeholder, not a photograph. Looks intentional but a real image
  is still owed.
- Face-blur toggle is captured in `application_payload.step3.face_blur` but nothing downstream
  reads it yet.
- The signature match is case-insensitive but accent-sensitive. If the applicant's legal name
  on passport has diacritics the typed signature needs to match exactly.
- `window.print()` on the success screen renders OK but is not styled for A4; the printed page
  shows the overlay with the navigation faintly behind. Low priority.

## 10. Work NOT in this repo that belongs to this chat

- **Published artifact** — a plan + tappable prototype of the new apply form, used to walk the
  founder through the flow before I built it. Link: https://claude.ai/artifact/BRmn3W5Zjr8QK1oeM2Cn7G
  (Not committed anywhere; it lives in the founder's claude.ai gallery.)
- **Legal Foundation PDF (22 Oct 2026)** — the owner uploaded it for context. Not committed
  (private). The decisions it drives are documented above and tagged by section number.

## 11. Pull requests merged from this chat

- **#34** — `Apply: real upload %, scrollable summary with brand mark + map` (merged 2 Oct 2026).
- **#36** — `Riche Apply · v2 — OS design language, 4-step structure, Mayfair-only` (merged 1 Nov 2026).
- **#37** — `Riche Apply · soft step tints (butter, blue, rose, sage)` (merged 1 Nov 2026).
- **#38** — `Riche Apply · editorial hero + more air (Four Seasons polish)` (merged 1 Nov 2026).

The stale branch `claude/mayresh-os-form-sharing-VHniW` carries pre-v2 history; it can be
deleted at any time — everything landed on main through the PRs above.

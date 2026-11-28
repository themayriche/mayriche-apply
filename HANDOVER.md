# Handover · Riche Apply

A plain summary for the founder. The technical version is `CLAUDE.md`.

## Where everything lives

- **The apply site:** https://apply.mayriche.co.uk
- **Code:** github.com/themayriche/mayriche-apply (private), branch **main**
- **Database:** the same Supabase project as the OS, `tmbkfekyxwdveenwybwd` (table `ladies`,
  bucket `applications`)
- **Hosting:** Vercel, project `mayriche-apply`

Everything from the chat is saved on GitHub. Nothing lives only in the chat.

## What is done (v2, live since 1 Nov 2026)

- "An invitation, not a contract." — the opening, with a charcoal editorial hero panel
  (placeholder for a real Mayfair photograph) and three plain house rules under it.
- **Four short steps:**
  1. **About you** — legal name, working name, date of birth (18+), nationality, languages,
     phone (Signal preferred), email.
  2. **Location & availability** — area limited to **Mayfair / Marylebone**; anything else is
     politely stopped. Street, postcode, building, venue type, a mandatory walkthrough video
     (entrance → room → bathroom). Days per week, 7-day working hours grid, London stay,
     short-notice toggle.
  3. **Your work** — years of experience, techniques picked from a list, **one diploma upload
     per selected technique**, optional hospitality training, services description in her own
     voice, a rate table she fills herself (no tiers from Riche), the right-to-refuse already
     ticked, other agencies, portfolio, three full-body photos, a 15-second natural self-video,
     an optional intro video, a face-blur toggle.
  4. **Verification** — passport, bank statement (proof of a real payment account only),
     selfie-with-passport (confidential). Five plain-English consent lines — including the
     **60/40 split, Friday payments with proof and the receptionist-only availability**.
     Typed signature matched to the legal name.
- **Native app feel:** installable to the Home Screen as "Riche", a loading veil with the
  spinning R, a first-run guide on the first visit, a translucent top bar, autosave to the
  device every few seconds, a dark/light theme toggle, 16px inputs so iOS doesn't zoom.
- Every finished application lands in the `ladies` table with a complete snapshot in a JSON
  column, so the OS review screen can show every answer, Step 1 → 4.

## What is waiting for you

1. **Repaint to the new house style.** The apply form still carries the older palette
   (charcoal / butter / gold + Cormorant + Jost). The 28 November house style (ink blue,
   cerulean, porcelain, linen, Pinyon + Cinzel + Cormorant + Lato) needs to come across before
   anything new is built.
2. **A real Mayfair photograph** for the opening screen. The current image is an editorial
   placeholder with a thin champagne frame and the R monogram behind — a real photo is one
   line of code away.
3. **DocuSign** for the Platform Agreement, Agency Agreement, NDA, Content Licence and the
   separate signed Declaration. Right now the form captures a typed signature; the real signed
   PDF bundle is the next big round.
4. **Right-to-work check** (from 1 October 2026, platforms must check every professional):
   certified digital ID on the UK/Irish passport, or the Home Office share code for everyone
   else.

## What is NOT on GitHub (keep these yourself)

1. The **Legal Foundation PDF (22 Oct 2026)** you uploaded — real business terms, kept out of
   the repo. The decisions it drives are in `CLAUDE.md`, cited by section number.
2. The **tappable plan + prototype** of the new flow, published as a Claude artifact:
   https://claude.ai/artifact/BRmn3W5Zjr8QK1oeM2Cn7G — stays in your claude.ai gallery. If you
   want the new chat to see it, send the link.
3. **All secrets** (Supabase service role key, Resend API key, Gmail app passwords, WhatsApp
   tokens, Vapid keys) — only in Vercel and Supabase. Nothing to carry over.

## Next, in order

1. House-style repaint of the apply form (top priority before any new feature).
2. The **Application review screen** in the OS (Ladies module) that reads the snapshot from
   `ladies.application_payload` and lets you Accept or Decline Step by Step, then overall.
3. The right-to-work check inside the form.
4. DocuSign signing + the signed PDF emailed, stored and mirrored to Google Drive.

## Your rules (the new chat already has them in `CLAUDE.md`)

- I talk to you in Romanian. The app, documents and code are in English.
- No mention of Claude or AI anywhere public, or in the code or commits.
- No passwords or keys in chat.
- You approve once and I merge and deploy; anything that deletes data waits for your yes.
- One brick at a time, finished properly, tested on phone and desktop.

## What to tell the new chat

> Read `CLAUDE.md` and `HANDOVER.md` in `themayriche/mayriche-apply`, then continue with the
> repaint of the apply form to the new house style, followed by the Application review screen
> in the OS Ladies module.

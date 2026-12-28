# Shift Ready

A free training game for care workers in the UK. Players work shifts in a care home (Willow House), a supported living service (Maple Court), on home care visits (Elm Street) and in an office for paperwork. Each room is a training topic with scenario questions, and cartoon characters act out what happens after a right or wrong answer.

Live site: https://shift-ready-care-game.netlify.app (Netlify deploys automatically from `main`).

## Who it is for

- Care workers in care homes, supported living and home care, many using phones on breaks.
- Care managers and trainers who want evidence of practice for CQC.
- Business model: free for carers, always. Care providers will later pay for team features (manager dashboard, completion reports). Never paywall rooms for carers. No adverts.

## Current code

Everything is in one file, `www/index.html` (no build step, no dependencies except Google Fonts). Netlify publishes the `www` folder, and Capacitor uses the same folder as its `webDir`, so one file serves the website and both apps. Key parts of the script, in order:

- `ROOMS`: every room. Fields: `id`, `set` (`ch` care home, `sl` supported living, `dc` home care, `rec` office), `cc` (Care Certificate label), `art` (key into `ART`), `rb` (room colour), `place`, `topic`, `client`, `skin`, `hair`, `look`, `qs`.
- Question types in `qs`: multiple choice `{q, o, a, why}` (with optional `d` distress deltas), put-in-order `{t:'seq', q, items, why}`, and form fields `{label, o, a, why}` for office rooms, which also have `form: {title, where, kind, scen}`.
- Screens (`show(v)`): `intro` (how to play, first visit only, `save.seenIntro`), `pick` (choose carer), `world` (blocky pixel-art street, `drawWorld`, `BLD`, `goBuilding` walks the carer to a door), `home` (rooms of the building in `CURSET`), `play`, `done`.
- `SETS`: the four buildings. `MIXES`: the "Full shift" door per building.
- `CC` and `CCMAP`: the 16 Care Certificate standards and which room ids count toward each. Progress = stars earned / (3 × rooms) per standard.
- `ART`: small SVG drawings for room cards.
- Animation engine: `rigSVG` (articulated cartoon person), `pose`, `mood`, `ACT` (actors `me` carer, `pt` resident, `c2` second carer, `pa` paramedic, `mg` manager), `PLAYS` (one scene per scenario key with `set`, optional `idle`, `run(t, ok)` and `d` duration), `AK` (maps room id and question index to a play key), `playOut`, `endFx`, `bubble`.
- Sound: `SFX` (Web Audio, synthesised, no audio files), `PSND` (timed sounds per play), mute stored in `save.mute`.
- `mgrScene`: manager stamping the report at the end of office rooms.
- Progress is saved in `localStorage` under `shiftReady.v1`. Keep this key and its shape, or migrate it, so players don't lose progress.

## Rules for content

- UK English, sentence case, plain words. Write for care workers, not clinicians.
- Every answer needs a short `why` that teaches the reason.
- Law and guidance are for England unless stated: Care Act 2014, Mental Capacity Act 2005, Equality Act 2010, UK GDPR, Health and Safety at Work Act 1974, COSHH, RIDDOR, LOLER, the 16 Care Certificate standards (updated March 2025).
- Deprivation of liberty law changed after a Supreme Court ruling in June 2026: don't write detailed DoLS questions; tell players to follow employer guidance.
- The Mental Health Act 2025 became law in December 2025 but most changes are not yet in force; questions teach the 1983 Act as amended.
- Never claim the game is approved, accredited or official (Care Certificate, Skills for Care, CQC, NHS, Oliver McGowan). "Mapped to the 16 Care Certificate standards" is fine.
- Clinical content (stoma, catheter, PEG, diabetes, epilepsy, sepsis, medication) must be reviewed by a qualified nurse or care trainer before store release. Flag any new clinical question for review.
- Keep the disclaimer: practice only, does not replace accredited training or employer policies.

## Look and feel

- Fonts: Fredoka (titles), Nunito (body), Caveat (handwriting on forms).
- Warm, friendly cartoon style. Sky blue header, butter background, tomato accent `#d93a26`, teal carer uniform `#17647e`.
- Must work at 360px wide, with 44px tap targets, and respect `prefers-reduced-motion` (animations jump to their end state).
- Light and dark themes both need to read well.

## Testing

Before pushing, play every room headlessly (Playwright works well): open each `.room`, answer every question, and confirm there are no page errors. Check new animations by screenshotting the scene at the end of both the right and wrong outcome.

## App plan (next stage)

Goal: Google Play and the App Store, then team features for care providers. See the launch plan doc for business steps.

Apple rejects apps that are just a website in a wrapper (guideline 4.2), so the store version must add:

1. Offline play (all assets bundled).
2. Saved progress that survives app updates, with optional account sync later.
3. Practice certificate PDF (name, date, rooms, scores; clearly says it is practice, not a qualification).
4. Reminders (local notifications for streaks and refreshers).
5. Haptics on right and wrong answers.

Technology decision: **Capacitor** (decided 28 December 2026). It wraps the existing web game, so one codebase serves Netlify, Android and iOS and every animation is kept. Flutter was considered and rejected for now because it would mean rewriting the whole game.

Setup already in the repo: `capacitor.config.json` (appId `app.shiftready.game`, a placeholder that must be changed to a domain the owner controls before the first store upload, because it can never change after), `package.json` with `sync`, `android` and `ios` scripts, and `www/` as the web folder.

First steps on the owner's computer (ask before installing anything):

1. Install Node.js LTS, Git and Android Studio.
2. `npm install @capacitor/core @capacitor/cli @capacitor/android @capacitor/ios`
3. `npx cap add android` (and `npx cap add ios` on a Mac).
4. `npm run sync`, then `npm run android` to open Android Studio and run on an emulator or phone.
5. Bundle the Google Fonts locally in `www/` so the app works offline.
6. Then add the store features above, using official Capacitor plugins where possible (local notifications, haptics, filesystem or share for the certificate PDF, preferences for saved progress).

Build Android first. iOS needs a Mac with Xcode or a cloud build service.

## Owner preferences

- Explain steps in plain language; the owner is a carer, not a developer.
- Ask before installing tools, creating accounts or changing anything in app stores.

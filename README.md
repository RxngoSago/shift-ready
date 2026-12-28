# Shift Ready

A browser and mobile training game for care workers in the UK. Players work shifts in a care home, a supported living service and on home care visits, then practise paperwork in the office.

- 36 rooms covering moving and handling, infection control, fire safety, medication, safeguarding, dementia, autism, mental health, clinical skills and more
- Paperwork games: accident and incident reports, weekly wellbeing reports and SBAR handovers
- Cartoon characters act out each scenario: the right answer plays the safe outcome, a wrong one shows what goes wrong
- Progress bars for each of the 16 Care Certificate standards
- Progress saved in the player's browser

Shift Ready is a practice tool. It does not replace accredited training, the Care Certificate or employer policies.

## Run it

The game is a single file, `www/index.html`, with no build step. Open it in a browser, or deploy the `www` folder to any static host. The Android and iOS apps are built from the same folder with Capacitor (see CLAUDE.md).

## Deploy

Netlify publishes the `www` folder (see `netlify.toml`).

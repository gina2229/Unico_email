# UNICO · Grand Opening campaign

- `index.html` is the interactive web experience (orbit, spin game, registration form). Needs `logo-full.png` and `logo-mark.png` next to it.
- `email.html` is the email-safe version (tables, inline CSS, no JavaScript). Its buttons open `index.html`.
- `logo-full.png` (full lockup) and `logo-mark.png` (symbol only) are the official UNICO logo as white-on-transparent PNGs. They are cut from a small JPEG, so swap in your original high-resolution files (same names) if you have them.

## 1. Put it on GitHub Pages
1. Create a repository (e.g. `unico-email`) and upload all files in this folder to the repository root.
2. Settings → Pages → Source: "Deploy from a branch", Branch: `main`, folder `/ (root)` → Save.
3. After a minute the site is live at `https://YOUR-USERNAME.github.io/unico-email/`.

## 2. Fill in before sending
- In `email.html` find & replace `https://YOUR-USERNAME.github.io/unico-email/` with your real address.
- Replace `[Opening Date]`, `[Opening Time]`, `[Street address, City, Country]`, `unico.example` links and the Instagram link.
- Spin prizes are placeholders (see `S=[...]` in `index.html`). Match them to what you can really offer.

## 3. Collect sign-ups
`index.html` runs in demo mode and sends nothing. For real sign-ups create a free form at formspree.io and paste its URL into `FORM_ENDPOINT` near the bottom of `index.html`.

## 4. Send the email
Use an email service (Brevo, MailerLite or Mailchimp): create a campaign with "Custom HTML" and paste `email.html`. Replace `{{unsubscribe_url}}` with the service's unsubscribe tag (Mailchimp `*|UNSUB|*`, Brevo `{{ unsubscribe }}`). Send a test to Gmail, Outlook and your phone first. Send only to people who agreed to receive it.

## What works where
Email clients do not run JavaScript. The email shows the story and sends people to `index.html`, where the orbit, game, choice question and form work.

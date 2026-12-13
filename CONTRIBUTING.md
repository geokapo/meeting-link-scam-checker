# Contributing

Thanks for helping. The project is a single `index.html` file with no dependencies and no build step.

## Ways to help

- **Report a scam the tool missed** or a legitimate link it flagged: open an issue with the "New scam pattern" or "Bug report" template.
- **Add domains or phrases**: the lists are at the top of the `<script>` in `index.html`:
  - `OFFICIAL_DOMAINS`: real meeting and messaging domains.
  - `BRANDS`: keywords that mean impersonation when they appear on an unofficial domain.
  - `BRAND_EXCEPTIONS`: legitimate, unrelated companies whose names contain a brand keyword.
  - `SUSPICIOUS_TLDS`, `PHRASES`, `SENDER`: scoring weights.
- **Translations**: all text is in the `I18N` and `I18N_EXTRA` objects (English and Greek).

## Rules

- Keep it a single static file: no external scripts, fonts, analytics or backend.
- Nothing may be sent over the network unless the user clicks a lookup.
- Write domains in issues and pull requests defanged (`example[.]com`, `hxxps://`).
- Do not post personal data, private messages with names, or accusations against specific people. Describe the pattern instead.
- Add a domain to `OFFICIAL_DOMAINS` only with a source showing the service really owns it.

## Testing a change

Open `index.html` in a browser and check at least:

| Input | Expected |
|---|---|
| `https://huddle01.com/room/abc` | LOW |
| `https://us02web.zoom.us/j/123` | LOW |
| `https://discord.gg/abc` | LOW |
| `https://huddle01.online/download` | HIGH |
| `https://zoom.us.login-meet.app` | HIGH |
| `https://zoorn.us` | HIGH |
| The "Fake Huddle DM" example | HIGH |

Also check the page on a phone-sized screen and in both languages.

# Meeting Link Scam Checker

Paste a suspicious DM or meeting link and get a plain-language risk verdict, before you click or download anything.

**Live:** https://geokapo.github.io/meeting-link-scam-checker/

![Screenshot: a fake Huddle01 invite flagged as high risk](docs/screenshot.png)

Demo video (20 s, recorded on an earlier build): [docs/demo.mp4](docs/demo.mp4)

## Why

A common scam on X and Telegram: someone invites you to a podcast, interview or sponsorship call, then asks you to install "their" meeting app (a fake Huddle01, Zoom, Teams and so on). The app is malware that steals passwords and wallets. Real meeting services run in the browser or are downloaded from their official site, never from a link sent in a DM.

## What it checks

- **Lookalike domains**: brand names on unofficial domains (`huddle01.online`), official names used as fake subdomains (`zoom.us.login-meet.app`), small typos, look-alike characters (`zoorn.us`, Cyrillic letters, punycode).
- **Official domain allowlist** for Zoom, Google Meet, Teams, Huddle01, Riverside, StreamYard, Calendly, Discord, X and Telegram.
- **Suspicious endings** (`.online`, `.app`, `.xyz` and others), raw IP addresses, link shorteners, and links that point straight to installers (`.dmg`, `.exe`, `.pkg`, `.msi`, `.zip`).
- **Wording** typical of this scam, in English and Greek ("install our app", "AI translation", "fix your audio", a cold podcast invite followed by a download request), highlighted in red in your message.
- **Sender questions**: a verified or old account can still be hacked or bought, so a few yes/no questions (for example "they refused my own Google Meet link") raise the risk.
- **Domain age** on request, through a public RDAP lookup.
- **One-click lookups** on VirusTotal, urlscan.io and WHOIS.
- **Emergency checklist** for people who already ran the file.
- **Share card** and warning text with the link defanged (`hxxps://huddle01[.]online`) so it cannot be clicked.

It is a set of heuristics. It will miss some scams and may flag some legitimate links. If someone you don't know asks you to download an app, don't.

## Run it locally

Download or clone the repo and open `index.html` in a browser. There is nothing to install or build.

## Privacy

- Everything runs in your browser. No backend, no tracking, no analytics, no cookies, no wallet connection.
- The page loads no external scripts, fonts or images.
- Nothing is sent anywhere except the lookups you click: "Check domain age" sends only the domain name to rdap.org; the VirusTotal, urlscan.io and WHOIS buttons open those sites with the link or domain.
- "Copy result link" puts your message in the part of the URL after `#`, which browsers do not send to the server. Anyone you share that link with can read the message.

## Contributing

New scam domains, phrases and false positives are the most useful contributions. See [CONTRIBUTING.md](CONTRIBUTING.md). To report a security problem or a scam the tool missed, see [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE) © 2026 geokapo ([@tzogirl](https://x.com/tzogirl))

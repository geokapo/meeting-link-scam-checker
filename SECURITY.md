# Security

## A scam the tool missed (false negative) or a wrong warning (false positive)

These are not security vulnerabilities; please report them in public so others benefit:

1. Open an issue with the **New scam pattern** template (missed scam) or the **Bug report** template (wrong warning).
2. Defang every link (`hxxps://example[.]com`).
3. Remove names, handles and anything that identifies the victim.

If the scam is active and dangerous, also report the domain to the registrar or hosting provider and to Google Safe Browsing (https://safebrowsing.google.com/safebrowsing/report_phish/).

## A vulnerability in the page itself

For example: a way to run script through pasted text or a result link, or a way to make the page send data without the user clicking.

Please report it privately through GitHub: on the repository's **Security** tab, choose **Report a vulnerability**. Do not open a public issue for these. Include steps to reproduce and the browser you used.

This is a volunteer project. Reports are read and answered on a best-effort basis.

## Scope

The tool gives heuristic advice. It does not guarantee that a link is safe, and it cannot see where a link redirects or what a downloaded file does.

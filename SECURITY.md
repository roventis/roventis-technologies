# Security Policy

## Reporting a vulnerability

If you find a security issue in this repository, please report it
privately by email to
[roventistechnologies@gmail.com](mailto:roventistechnologies@gmail.com).
Do not open a public issue for a vulnerability. Include what you found,
where, and how to reproduce it if you can. We will acknowledge your
report and let you know what happens next.

## Scope

This repository is a **static company website**: one HTML page, one
stylesheet, one client-side script, and a zero-dependency Node static
file server used for local development. It has:

- no authentication, accounts, or sessions;
- no database, backend API, or server-side data processing;
- no analytics, tracking, or third-party scripts beyond Google Fonts;
- no user data collection. The project inquiry form is client-side
  only — it validates in the browser and shows a confirmation card; it
  does not transmit anything to a server.

## Notes

- The redaction demo in the Security section displays fabricated
  placeholder strings (fake API key, tax ID, bank account, and database
  URI). They are not real credentials.
- No secrets, keys, or tokens belong in this repository. If you spot
  anything that looks like one, report it as above.

# Security

This is a personal home-lab tool. The terminal endpoint gives shell access to the host, so run it only on a trusted local network, use a strong unique password and token, and do not expose it directly to the internet.

## Reporting a problem

Please do not include secrets, passwords, tokens, or personal data in a public issue. Open a GitHub issue describing the problem in general terms, or use GitHub private vulnerability reporting if it is enabled for this repository.

## Notes

- Secrets belong in a local `.env` file (see `.env.example`), never in committed files.
- Rotate the dashboard token, admin password, and Pi-hole password if they were ever committed or shared.

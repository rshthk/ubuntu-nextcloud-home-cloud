# Security policy

## Scope

This repository contains a deployment guide, not a hosted service or application codebase. Security reports should focus on guidance that could expose a home server, account, or private data when followed.

## Report a concern

Please do not publish tunnel tokens, passwords, private IP addresses, personal files, or live share links in a public issue. Contact the repository owner privately through GitHub to report a security concern. Include the affected section and a safe description of the issue; do not attach secrets.

## Handling secrets

- Never commit Cloudflare tunnel tokens, account credentials, recovery codes, private keys, or personal files.
- Use placeholders such as cloud.example.com in examples.
- If a token or password is accidentally committed, revoke or rotate it immediately. Removing it from the latest file does not remove it from Git history.
- Keep the Ubuntu host updated and maintain independent backups.

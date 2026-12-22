# Security Policy

## Supported versions

Security fixes are applied to the latest code on the `main` branch. There are no separately maintained older versions.

## Reporting a vulnerability

Please report security problems privately. Do not open a public issue.

1. If the **Report a vulnerability** button is available on the repository's [Security tab](https://github.com/Mahdi-hasan-shuvo/linkedin-scraper-no-selenium/security), use it.
2. Otherwise, email [shuvobbhh@gmail.com](mailto:shuvobbhh@gmail.com) with the subject line `Security: linkedin-scraper-no-selenium`.

Include:

- What the problem is and what an attacker could do with it
- Steps to reproduce it
- The commit or date of the code you tested

Remove your LinkedIn cookie and any personal data from everything you send.

You will get a reply from the maintainer. Please allow time for a fix before sharing details publicly.

## What counts as a security issue

- Code in this repository that exposes a user's LinkedIn cookie or other credentials, for example by logging or transmitting it somewhere unexpected
- A way for crafted input to make the script run code or write files outside the chosen output file
- Credentials or private data committed to the repository by mistake

Changes to LinkedIn's endpoints that stop the script working are ordinary bugs. Report those with the [bug report form](https://github.com/Mahdi-hasan-shuvo/linkedin-scraper-no-selenium/issues/new/choose).

## Keeping your own account safe

The script authenticates with the cookie of your logged-in LinkedIn session. Anyone who gets that cookie can act as you.

- **Never commit it.** Before pushing a fork, confirm that `cookies = ''` is empty in `Leade_generation.py`.
- **Never share it** in issues, pull requests, chats, screenshots or screen recordings.
- **If it leaks,** sign out of LinkedIn in the browser you copied it from, then review active sessions in your LinkedIn account settings and change your password.
- **Download the script only from this repository.** Read the code before you run a copy from anywhere else; it is short.

The script sends your cookie only to `www.linkedin.com`. It does not contact any other server.

## Data you collect

Output files contain personal data about other people. Store them securely, share them only with people who need them, and delete them when you no longer need them.

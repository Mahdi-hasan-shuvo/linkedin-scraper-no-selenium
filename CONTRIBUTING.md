# Contributing

Thanks for helping improve LinkedIn Scraper (No Selenium). This guide covers what is in scope, how to set up, and what a good pull request looks like.

## What you can contribute to

This repository holds the **free, open-source script** and its documentation. Contributions are welcome for:

- Bug fixes in `Leade_generation.py`
- Keeping the script working when LinkedIn changes its internal endpoints
- Documentation, examples and translations
- Small, focused features that keep the script simple and dependency-light

Premium builds and the paid API are developed privately and are not part of this repository. For those, [contact the author](README.md#-contact--hire-me).

## Before you start

- **Bug or broken endpoint?** Open an issue with the [bug report form](https://github.com/Mahdi-hasan-shuvo/linkedin-scraper-no-selenium/issues/new/choose).
- **New feature or larger change?** Open an issue first so the approach can be agreed before you write code.
- **Security problem?** Do not open a public issue. Follow [SECURITY.md](SECURITY.md).

## Set up

```bash
git clone https://github.com/<your-username>/linkedin-scraper-no-selenium.git
cd linkedin-scraper-no-selenium
python -m venv .venv
# Windows:      .venv\Scripts\activate
# macOS/Linux:  source .venv/bin/activate
pip install -r requirements.txt
```

To run the script you need your own LinkedIn cookie. See [docs/configuration.md](docs/configuration.md).

## Rules that protect you and other people

1. **Never commit a cookie.** The `cookies` variable must be empty (`cookies = ''`) in every commit. Check `git diff` before you push.
2. **Never commit scraped personal data.** Do not add new output files containing real people's details. Use placeholder data in examples and tests.
3. **Remove cookies, tokens and personal data** from logs and screenshots before posting them in issues or pull requests.

## Making a change

1. Fork the repository and create a branch:

   ```bash
   git checkout -b fix/short-description
   ```

2. Keep the change small and focused. One fix or feature per pull request.
3. Follow the existing style and [PEP 8](https://peps.python.org/pep-0008/). Keep the script readable for beginners.
4. Avoid new dependencies. If one is truly needed, explain why in the pull request and add it to `requirements.txt`.
5. Check that the script still starts:

   ```bash
   python -m py_compile Leade_generation.py
   ```

6. If you can, run it against a company page with your own cookie and say in the pull request what you tested.
7. Update the docs when behaviour changes: `README.md`, `docs/`, and an entry under **Unreleased** in `CHANGELOG.md`.
8. Commit with a clear message and open a pull request:

   ```bash
   git commit -m "Fix: handle results without a headline"
   git push origin fix/short-description
   ```

## Documentation standards

Documentation must describe what the code in this repository does today.

- Do not describe Premium features as part of the free script.
- Do not add performance figures, user counts or testimonials that are not backed by evidence.
- Keep existing images, the demo video and working links in place.

## Brand assets

| Asset | File | Use |
|---|---|---|
| Logo | `assets/logo.svg` | README, docs, avatars |
| Social preview | `assets/social-preview.png` (1280×640) | GitHub repository social preview |
| Social preview source | `assets/social-preview.svg` | Edit this, then export a new PNG |

Colours: blue `#0A66C2`, cyan `#00C8FF`, violet `#7B2FF7`, amber `#FF9F1A`, ink `#0B1220`.

Please do not use LinkedIn's own logo in project artwork. This is an unofficial tool.

## License

By contributing, you agree that your contributions are released under the project's [BSD 3-Clause License](LICENSE).

# Verification

From a clean checkout with CPython 3.14, run `python scripts/verify.py`.
Peaches runs syntax, lint, and the complete native unittest suite. Evok Build
rebuilds from the source archive and checks both independently installed
distributions. Standard tools are for independent local comparisons.

Dispatch **CI 🍑** on GitHub to start hosted checks. On GitLab, start a branch
pipeline on the web and play **CI 🍑**. Uploading to PyPI is a separate opt-in
GitHub dispatch on a protected version tag after exact-artifact qualification.

# Agent Instructions

## Repository state

- This repository is currently documentation and source-material only; no web application, package manifest, build system, or test runner exists yet.
- The primary product direction is a single-page editorial presentation of **Paupiette de Porc Bourgeoise**, not a generic recipe site or cost-calculation application. See `README.md` and `propuesta-pagina-web.md` before changing scope.
- Original visual references are under `doc/para la pagina  web/`; filenames contain spaces and inconsistent naming, so use the exact paths rather than guessing.

## Content constraints

- Treat the images as the only original source of recipe data until more authoritative material is added.
- Do not invent ingredients, quantities, preparation steps, times, temperatures, yield meaning, costs, currency, academic metadata, or provenance. Mark unclear values as pending or omit them.
- Remove or ignore accidental Spotify content and the unverified video concept; do not turn either into product requirements.
- Do not publish cost figures, especially the apparent `3.29` total, until currency and calculation inputs are verified.
- If an illustration is used as the final dish visual, identify it as a representation unless it is a verified photograph of the prepared dish.

## Working workflow

- Read `README.md`, `propuesta-pagina-web.md`, and `investigacion-proyecto-web.md` before implementing the page; they document the current decisions and unresolved questions.
- There are no repository-defined build, lint, typecheck, or test commands yet. Do not claim verification beyond the checks actually performed.
- Keep local tooling metadata out of commits: `.atl/` and `.codegraph/` are ignored by `.gitignore`.
- Preserve the supplied reference images under `doc/para la pagina  web/` unless the user explicitly asks to reorganize or remove them.

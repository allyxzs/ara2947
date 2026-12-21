# Contributing to ARA 2947 — Home Chronicler · Repairs

Thanks for helping improve this local-first, trilingual (EN/PT/ES) home and everyday agent for chronicling a home's repair history.

## Principles
- **Local-first:** `index.html` must work offline from a plain file or static hosting. No accounts, trackers, remote fonts, analytics, or required network calls. The chronicle—dates, costs, contacts, warranties—stays on the device unless the user exports it.
- **Faithful records:** entries must preserve dates, costs, model/serial numbers, and warranty terms exactly; never silently rewrite history.
- **Safety first:** distinguish safety risks (gas, electrical, flooding, structural) from comfort/cosmetic work and direct users to qualified professionals where appropriate.

## i18n parity
Every user-visible string, checklist, and scenario must exist in English, Portuguese (pt-BR), and Spanish with equivalent meaning. Update `README.md`, `README.pt-BR.md`, `README.es.md`, `docs/guide.md`, and in-page language data together. Keep dates, prices, placeholders, and safety warnings consistent across all three.

## Run the tests
```sh
node tests/run.mjs
```
All checks must pass before a pull request. The suite verifies required files, trilingual markers, local-first constraints, and no placeholder text. Add or extend a check in `tests/run.mjs` for new features.

## Making changes
1. Small, focused changes; one concern per commit with a clear message.
2. No dependencies or build steps; plain HTML/CSS/JS and Markdown only.
3. Test with the network disabled and in all three languages.
4. Update `CHANGELOG.md` for user-visible changes.
5. Describe what changed, why, and how you tested it.

## Português
Mantenha o projeto local-first, sem contas nem rastreadores; preserve a paridade EN/PT/ES; rode `node tests/run.mjs` antes de enviar.

## Español
Mantén el proyecto local-first, sin cuentas ni rastreadores; conserva la paridad EN/PT/ES; ejecuta `node tests/run.mjs` antes de enviar.

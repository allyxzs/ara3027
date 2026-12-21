# Contributing to ARA 3027 · Imaginary Cartographer · Mythology

Thank you for helping improve this local-first, trilingual (EN/PT/ES) dreams and fantasy agent.

## Principles
- **Local-first:** `index.html` must work offline in a browser, with no account, tracking or required network calls. Places, sheets, favorites, notes and oracle answers stay in browser storage under the `ara3027:` prefix.
- **Trilingual parity:** every generated name set, prompt, oracle line and user-facing string must exist in English, Portuguese and Spanish together. Keep `README.md`, `README.pt-BR.md` and `README.es.md` in sync, and mirror guide or scenario updates across EN/PT/ES.
- **Mythology and role fit:** contributions should serve the Imaginary Cartographer role — naming, mapping and sheeting imaginary places — and keep imaginary geography clearly distinct from real-world navigation.
- **Small, specific commits:** one clear change per commit, with a descriptive message.

## Before you commit
1. Open `index.html` locally; generate place names, build a sheet, favorite a place and consult the oracle in all three languages.
2. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

3. Fix any failure and re-run until the suite passes. CI runs the same command on push and pull requests.
4. Check that new text appears in EN, PT and ES with no placeholder wording.

## Pull requests
Describe what changed, which languages were touched, and how you tested it. Please do not add dependencies, build steps or external fonts/scripts; the page should remain a single self-contained file.

## Português
Contribua mantendo o princípio local-first, a paridade trilíngue EN/PT/ES e o foco do Cartógrafo Imaginário em nomear, mapear e fichar lugares imaginários. Antes de enviar, teste `index.html` nos três idiomas e execute `node tests/run.mjs` até passar.

## Español
Contribuye manteniendo el principio local-first, la paridad trilingüe EN/PT/ES y el enfoque del Cartógrafo Imaginario en nombrar, mapear y fichar lugares imaginarios. Antes de enviar, prueba `index.html` en los tres idiomas y ejecuta `node tests/run.mjs` hasta que pase.

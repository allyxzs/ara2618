# Contributing to ARA 2618

Thank you for improving this local-first, trilingual (EN/PT/ES) Seasons Chronicler · Forests agent.

## Principles
- **Local-first:** the core page must keep working from `index.html` without an account, server, tracking, or network dependency; seasonal diaries stay on the device.
- **Trilingual parity:** every user-facing string, README change, guide section, and scenario must be updated in English, Português (pt-BR), and Español in the same change.
- **Phenology honesty:** date observations, keep fixed routes or trees, state identification uncertainty, and separate weather, season, and climate.

## Before you submit
1. Open `index.html` locally and switch through EN, PT, and ES, checking seasonal terms in each language.
2. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

3. Keep commits small and descriptive, and update `CHANGELOG.md` for user-visible changes.
4. Do not add analytics, remote fonts, or third-party scripts without discussing the local-first impact first.

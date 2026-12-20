# Removed from A3-5 on 2026-12-20 — `PWAInstallButton`

This folder keeps the files cut from `AskKim/A3-5` on 2026-12-20:

- `PWAInstallButton.tsx` (from `src/components/`): the header install button and the `OfflineIndicator` offline banner.
- `pwaInstallDialog.render.test.tsx` (from `src/components/__tests__/`): the exclusive test for the iOS install dialog and card variant.
- `pwaInstallPort.render.test.tsx` (from `src/components/__tests__/`): the exclusive test for the install-prompt port.

Why they left: the R5 screen review (`docs/agent/findings/CODE_REVIEW_R5_SCREENS_2026-12-20.md`) found no production importer for `PWAInstallButton.tsx`. The live shell uses `PwaInstallBanner.tsx`. Only three test files imported it; the two exclusive tests moved here, and the shared `desktopTauriInstallPrompts.render.test.tsx` kept its live `PwaInstallBanner` cases.

These files come back to `AskKim/A3-5` only on Kim's word.

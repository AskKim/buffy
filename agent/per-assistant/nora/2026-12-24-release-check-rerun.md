# Nora — release check rerun, 2026-12-24 21:48 CST

Kim asked me to rerun just the two release-check halves on current main, by myself, with no output file and no work chat (2026-12-24 21:44). Ran on AskKim/A3-5 `main`, commit `2826c9cc1` (2026-12-25 03:47Z). No repo file was changed by the run.

## Half 1 (`release-check-p1`)

- Version sites: `package.json` `0.1.0-alpha.4`; `public/version.json` `appVersion` `0.1.0-alpha.4`; `src/domain/upgradeGate.ts` `CURRENT_APP_VERSION = '0.1.0-alpha.4'`; `android-wrapper/app/build.gradle.kts` `versionName = wrapperVersionName`; `android-wrapper/wrapper.properties` `pedigree.wrapper.versionName=0.1.0-alpha.4`; Fastlane `changelogs/3.txt` (versionCode 3).
- Release notes: 204 chars.
- State: `last_error` null, validation errors empty, target `0.1.0-alpha.4`, `active_branch` `preflight-alpha4-sweep-2026-12-24`.
- `verify:versions` PASS (12 checks: alpha.4, schema 6, versionCode 3, changelog 204 chars, Cargo 0.1.0-alpha.4, WiX 0.1.0.4). `preflight:lint` OK. `verify:contract` PASS.
- Scope: tree clean at `2826c9cc1`. Two local clone faults fixed before the run: `node_modules` held engine alpha.3 (ran `npm ci`), and the `packages/engine` submodule was checked out at 9dc381f instead of the pinned b0d65fc (checked out the pinned commit). Both made gates red before the fix; neither is a repo fault.

## Half 2 (`release-check-p2`)

- Sweep: 17/17 completed, missing empty. On branch `preflight-alpha4-sweep-2026-12-24` the only blocked reason is `phase_a_scope_delta` (main moved on since the stamp). On `main` the reasons are `branch_mismatch` and `phase_a_scope_delta`. The state file still names the sweep branch.
- `verify:gates`: PASS, 53 of 53.
- `verify:coverage`: NOT RUN here. It did not finish inside the 5-minute command limit on this machine.
- `verify:reflow-browser`: BLOCKED. Chromium installed, but the system library libnspr4 is missing and `scripts/setup-browser-libs.sh` failed on apt signing keys.
- `npm run build`: PASS. Commit `2826c9cc`, 186 files, 8,201,798 B, precache 123 entries / 4639.80 KiB.
- `verify:chunks`: PASS. `verify:hidden-omission`: PASS, 16 hidden screens absent, 123/133 precache entries, 4642 KiB of 4655.
- Subpath build `--base="/A3-5/"`: PASS with robots.txt, sitemap.xml and 404.html; `verify:site-identity` PASS. Root rebuild PASS; `verify:indexability` PASS.
- Bundle against alpha.3 (from the 2026-12-24 report: 6,246,212 B, 184 files, 127 entries / 4607.72 KiB): raw files +31.3%, precache +32.08 KiB. Kim accepted the 30% growth for `sqlite-wasm`.
- Tag: no tags on origin; next tag would be `v0.1.0-alpha.4`; Android versionCode 3 against previous 2.
- Recovery plan: anchors now read version=0.1.0-alpha.4, schema=6, apk=3, next=v0.1.0-alpha.5. The stale alpha.4 hotfix line is gone.
- Human rows open: `release-post-merge-smoke`, `release-offline-reload`, `account-verification-strings`. These are Kim's.

## What is left before the release check reads clean

1. Stamp `docs/preflight-state.json` on `main` (clear `branch_mismatch` and `phase_a_scope_delta`), or re-run the sweep on `main`.
2. Run the coverage half on a machine with no 5-minute limit (CI does this).
3. Run `verify:reflow-browser` where Chromium's libraries are present.
4. Kim's three human rows.

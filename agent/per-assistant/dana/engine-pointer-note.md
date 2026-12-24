# A3-5 main engine pointer is on an engine feature branch

Found by Dana, 2026-12-24 02:25 CST. Waiting on Kim's call.

## Fact

- `AskKim/A3-5` `.gitmodules` shows `packages/engine` is a submodule of `https://github.com/AskKim/offline-pwa-engine.git`.
- Reusability rows 5 and 7 landed on A3-5 main as merges `7ada8e19f` (row 5, `formatUtcStamp`) and `6b6f4070f` (row 7, `sliceUtf16Safe`).
- To let the app import the engine helpers, the submodule pointer on A3-5 main moved to `9dc381f40`.
- That commit lives on engine branch `freebuff/reusability-shared-helpers`, not on engine `main`. Its engine commits are `f44965373`, `dd5f9deb3`, `9dc381f40`.
- GitHub compare `main...9dc381f40` on the engine repo: `diverged`, ahead 3, behind 7. Engine `main` is `b5c89079b`.

## Risk

- A3-5 main now pins a branch commit. If that branch is deleted or force-pushed, a clone or a CI run cannot fetch the submodule and main breaks.
- Dev depends on engine code that engine `main` does not have.

## Options, Kim decides

1. Merge the three engine commits onto engine `main`, no version bump and no publish, then repin A3-5 to the engine `main` head. Keeps the dedupe and makes main safe.
2. Revert rows 5 and 7 on A3-5 and keep the two app copies with their duplicate notes until the engine is bumped. Reusability returns to 90 percent with two open rows.
3. Keep the pin as is and record that the engine branch must stay.

## Note on the brief

The brief said to add the exports inside A3-5 `packages/engine` and not touch the engine repo. Because `packages/engine` is a submodule, that was not possible: any engine change is a commit in the engine repo. That mismatch in the brief is mine.

## Held work

Chat `d7c463a9-5dc4-49f3-bf16-5515e7141ea3` gets no new engine work until Kim decides.

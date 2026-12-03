# PR 4042 verification

Before: `24e2e31b4`. After: `8a0287e19` (`web: Shape and hit-test odd-level runs right to left`), on top of
`50ee70080` (`web: Keep paragraph bidi levels on clamped lines`).
The before and previous-after revisions were built in scratch worktrees and checked through Playwright 1.62.0.
This after revision was packaged on this branch with `nsh package --target web` and checked in headless Chromium
157.0.8103.78 through the DevTools protocol. The same three-paragraph fixture and checks were used.

`cargo test --locked -p nsh-platform-web --test text_engine`: 20 passed, 2 ignored after this change (the original
18 tests plus two regressions). Both regressions fail against the unfixed logic: the override run lacks its RTL
flag, and the left-edge override hit returns logical offset 1 instead of 8. The previous RLO-into-clamp regression
also still passes. `cargo test --locked -p nsh-platform-web --test text`: 44 passed. The browser-backed
`web/text-browser.test.mjs`: 14 passed.

`cargo clippy -p nsh-platform-web --target wasm32-unknown-unknown --features compiler` passed; it reports
one existing `clippy::too_many_arguments` warning in `src/ffi.rs::fetch_start`.

## Paragraph layout timings

Command (three runs each for the before and previous-after revisions):
`cargo test --release -p nsh-platform-web --test text_engine paragraph_layout_timings -- --ignored --nocapture`

The Mac was under heavy, varying load. At the before runs (05:59:17 +03), `sysctl vm.loadavg` was
`36.23 29.28 31.11`; at the previous-after runs (06:03:47 +03), it was `22.05 27.43 29.92`. Treat those differences
as noisy, not as a demonstrated speedup. Each printed value is already the benchmark's median of 51 layouts.

| Revision | Mixed paragraph, 3 runs (ms) | Median | Pure LTR, 3 runs (ms) | Median |
|---|---|---:|---|---:|
| Before | 0.370, 0.545, 0.530 | 0.530 | 0.118, 0.059, 0.119 | 0.118 |
| Previous after | 0.224, 0.233, 0.466 | 0.233 | 0.059, 0.061, 0.121 | 0.061 |

The final-after benchmark was rerun once at 12:23:26 +03 with `vm.loadavg` `31.95 31.95 30.78`: mixed **0.487 ms**,
pure LTR **0.124 ms** (each the median of 51 layouts). No artificial load was running.

## Packaged Chromium check

Images are 1000 x 700: `before.png`, `after.png`, `before-selection.png`, and `after-selection.png`.
The fixture has an RLO paragraph wrapped after `abc`, an RLI paragraph spanning wraps, and an RLO paragraph
whose second and last shown line is ellipsized. The clamped line shows `def `, `ghi`, and `…`.

| Check | Expected | Before observed | After observed |
|---|---|---|---|
| Wrapped RLO `def`, character order | `fed` on screen; `f` left of `d` | `def` | `fed`; `f`=20.000, `d`=42.234 |
| Clamped run x positions | `ghi` left of `def`; ellipsis at the LTR paragraph's right end | `def`=20.000, `ghi`=68.031, `…`=86.047 | `ghi`=20.000, `def`=37.953, `…`=85.188 |
| Wrapped RLO `def`, left-edge click | logical offset 8 | 5 | 8 |
| RLI `2026`, left-edge click | logical offset 5 | 5 | 5 |
| RLI `אב`, left-edge click | logical offset 12 | 10 | 12 |
| Clamped RLO `def `, left-edge click | logical offset 9 | 5 | 9 |
| Clamped RLO `ghi`, left-edge click | logical offset 12 | 9 | 12 |
| RLO drag across wrap, NSH copy | `abc def` | `abc def` | `abc def` |
| RLI drag across wraps, NSH copy | `abc 2026 אב` | `abc 2026 אב` | `abc 2026 אב` |
| Clamped RLO drag across wrap, NSH copy | `abc def ghi` | `abc def ghi` | `abc def ghi` |

The browser's own selection strings omit the wrap spaces (`abcdef`, `abc2026אב`, `abcdef ghi`); NSH's copy path
restores them as expected. No page or console errors occurred.

**All expected checks pass.** Odd-level runs have `direction: rtl` and `unicode-bidi: bidi-override`, so the
screenshots show `cba` / `fed` and `ihg` / `fed…`. Their DOM text and offsets remain logical. Left-edge hits now
return the RTL runs' logical ends, and caret and selection rectangles use the same right-to-left cluster mapping.

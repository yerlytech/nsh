# PR 4042 verification

Before: `24e2e31b4`. After: `50ee70080` (`web: Keep paragraph bidi levels on clamped lines`).
Each revision was built in its own scratch worktree. The same three-paragraph fixture was packaged with
`nsh package --target web` and opened in headless Chromium 151.0.7922.34 through Playwright 1.62.0.

`cargo test --locked -p nsh-platform-web --test text_engine`: 18 passed, 2 ignored after the change.
The new RLO-into-clamp regression fails on the before revision (`def` precedes `gh`) and passes after.
`cargo clippy -p nsh-platform-web --target wasm32-unknown-unknown --features compiler` passed; it reports
one existing `clippy::too_many_arguments` warning in `src/ffi.rs::fetch_start`.

## Paragraph layout timings

Command (three runs per revision):
`cargo test --release -p nsh-platform-web --test text_engine paragraph_layout_timings -- --ignored --nocapture`

The Mac was under heavy, varying load. At the before runs (05:59:17 +03), `sysctl vm.loadavg` was
`36.23 29.28 31.11`; at the after runs (06:03:47 +03), it was `22.05 27.43 29.92`. Treat the difference as noisy,
not as a demonstrated speedup. Each printed value is already the benchmark's median of 51 layouts.

| Revision | Mixed paragraph, 3 runs (ms) | Median | Pure LTR, 3 runs (ms) | Median |
|---|---|---:|---|---:|
| Before | 0.370, 0.545, 0.530 | 0.530 | 0.118, 0.059, 0.119 | 0.118 |
| After | 0.224, 0.233, 0.466 | 0.233 | 0.059, 0.061, 0.121 | 0.061 |

## Packaged Chromium check

Images are 1000 x 700: `before.png`, `after.png`, `before-selection.png`, and `after-selection.png`.
The fixture has an RLO paragraph wrapped after `abc`, an RLI paragraph spanning wraps, and an RLO paragraph
whose second and last shown line is ellipsized. The clamped line shows `def `, `ghi`, and `…`.

| Check | Expected | Before observed | After observed |
|---|---|---|---|
| Clamped run x positions | `ghi` left of `def`; ellipsis at the LTR paragraph's right end | `def`=20.000, `ghi`=68.031, `…`=86.047 | `ghi`=20.000, `def`=38.016, `…`=86.047 |
| Wrapped RLO `def`, left-edge click | logical offset 8 | 5 | 5 |
| RLI `2026`, left-edge click | logical offset 5 | 5 | 5 |
| RLI `אב`, left-edge click | logical offset 12 | 10 | 10 |
| Clamped RLO `def `, left-edge click | logical offset 9 | 5 | 5 |
| Clamped RLO `ghi`, left-edge click | logical offset 12 | 9 | 9 |
| RLO drag across wrap, NSH copy | `abc def` | `abc def` | `abc def` |
| RLI drag across wraps, NSH copy | `abc 2026 אב` | `abc 2026 אב` | `abc 2026 אב` |
| Clamped RLO drag across wrap, NSH copy | `abc def ghi` | `abc def ghi` | `abc def ghi` |

The browser's own selection strings omit the wrap spaces (`abcdef`, `abc2026אב`, `abcdef ghi`); NSH's copy path
restores them as expected. No page or console errors occurred.

**Mismatch:** the layout change fixes the clamped runs' relative visual order, but the wrapped DOM runs still draw
their Latin characters left-to-right (`def`, not `fed`) and left-edge clicks return their logical starts instead of
their RTL ends. This is a remaining DOM-direction issue in the paragraph-wide wrapped-line path, not something the
clamped-line patch resolved. The selection-copy checks pass before and after.

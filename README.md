# InputCombo Lite — Free Input Buffer, Coyote Time, Combo Tree & 60fps Frame-Data Sandbox

**Live Demo:** https://junwen0521.github.io/inputcombo-lite/

InputCombo Lite is the free browser demo for **InputCombo Pro v1.0**. It is an interactive 60fps sandbox for tuning how a game *feels* to control: buffer attacks, forgive late jumps with coyote time and jump buffering, recognize fighting-game directional motions, build branching combo trees with cancel windows, and inspect every move frame by frame. Everything runs locally in your browser — no install, no account, no uploads, no external requests — and it also works offline from a downloaded `index.html` (`file://`).

[![InputCombo Lite demo: input buffering, coyote time, directional motions and the branching combo tree in the live 60fps frame-data sandbox](demo.gif)](https://junwen0521.github.io/inputcombo-lite/)

## Feature highlights
- **Input Buffer** — deterministic fixed-tick (60Hz) ring buffer with a configurable lifetime, so presses made slightly early still come out on the next valid frame
- **Coyote Time** — jump shortly after walking off a ledge, with a visible coyote-zone indicator and variable jump-cut
- **Jump Buffering** — press jump just before landing and the jump fires on the first grounded frame
- **Directional Motion Detector** — facing-aware numpad motions: **QCF (236)**, **QCB (214)**, **DP (623)**, **66** forward dash (plus backdash and charge), with automatic left/right mirroring and a leniency window
- **Branching Combo Tree** — chain moves into follow-up branches and trigger them from the keyboard, on-screen arcade controls or preset combo macros
- **Cancel Windows** — cancel into the next move only inside each move's cancel window, with hit-confirm rules
- **60fps Interactive Frame-Data Sandbox** — live stick-figure + training-dummy arena, scrolling input history tape, startup / active / recovery frame-data timeline, move editor, branch chips and an automated frame-data auditor
- **6 genre presets** — Hack & Slash, Metroidvania and 2D Fighter (QCF/QCB/DP/66) are unlocked in Lite; **Souls-Like**, **Twin-Stick Dash-Cancel** and **Parry & Riposte** are unlocked in Pro (Lite unlocks 3 of the 6 presets; Pro unlocks all 6)
- **Export** — JSON preview in Lite; Pro adds the full **CSV** frame-data table and **Unity C#** preset snippet exports

## Lite vs. InputCombo Pro

| Feature | Lite (free) | InputCombo Pro |
| --- | --- | --- |
| Input buffer, coyote time, jump buffering | ✅ | ✅ |
| Directional motion detector (QCF / QCB / DP / 66) | ✅ | ✅ |
| Branching combo tree and cancel windows | ✅ | ✅ |
| 60fps interactive frame-data sandbox and auditor | ✅ | ✅ |
| Genre presets | 3 of 6 (Hack & Slash, Metroidvania, 2D Fighter) | All 6 |
| JSON preview | ✅ | ✅ |
| Frame-Data CSV and Unity C# snippet export | ❌ | ✅ |
| 100% offline HTML5 Pro Studio | ❌ | ✅ |
| Unity 2022.3 LTS+ / Unity 6 pure C# runtime and Frame-Data Studio editor window | ❌ | ✅ |

## Get InputCombo Pro
- **Gumroad ($7.99):** https://wuyoung.gumroad.com/l/inputcombo-pro
- **Unity Asset Store ($9.99):** coming soon

Pro unlocks all 6 presets, full CSV / Unity C# exports, the Unity package (pure C# zero-dependency runtime + Frame-Data Studio editor window) and the offline HTML5 Pro Studio.

## License
See [LICENSE](LICENSE).

## Support
Zhang Jun Wen — https://junwen0521.itch.io/

Copyright (c) 2026 Zhang Jun Wen

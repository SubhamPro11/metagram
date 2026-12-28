# tdesktop → Materialgram UI Re-skin Plan

**Target repo:** `C:\Users\badbo\Downloads\tdesktop-dev\metgram-main` (official Telegram Desktop / tdesktop fork)
**Reference UI:** Materialgram (`C:\Users\badbo\Downloads\materialgram-main(2)\materialgram-main`)
**Goal:** Re-skin metgram-main's interface to match Materialgram's Material Design — clean code base, no regressions.

---

## 1. What differs (tdesktop today vs Materialgram)

| Design element | metgram-main (tdesktop) today | Materialgram (target) |
|---|---|---|
| Accent color (Day) | Blue `#40a7e3` | Teal `#3fc1b0` (`#2da192` buttons) |
| Accent color (Dark) | Blue `#5288c1` | Sage green `#b9cf7a` |
| Window bg (Day) | `#ffffff` | `#282e33` (slate) |
| Window bg (Dark) | `#17212b` | `#1b1c17` (warm near-black) |
| Main font | Open Sans | Google Sans (Arabic: Vazirmatn) |
| Icons | tdesktop default set | Material icons |
| Message bubbles | Tails present | Tails removed, paddings reverted |
| Uppercase | Used in places | Reduced / removed |
| Ripple | tdesktop default | Material Design 3 button ripple |
| Large emoji | Outline present | Outline removed |
| Min window size | Larger | Reduced |

Both ships `night-green` which already uses teal (`#3fc1b0` bg-active, `#2da192` button) — close to Materialgram Day. The Dark theme target is a warm sage (`#b9cf7a`), not tdesktop's existing night-green.

---

## 2. Change categories (in implementation order)

### A. Theme colors (`Telegram/Resources/*.tdesktop-theme`)
Each `.tdesktop-theme` is a zip containing `colors.tdesktop-theme` (+ background image). You must author **two new themes**:
- `Google Day.tdesktop-theme` — Materialgram Day palette (teal accents, slate bg)
- `Google Dark.tdesktop-theme` — Materialgram Dark palette (sage accents, warm dark bg)

Copy the ~200 color roles from the Materialgram `colors.tdesktop-theme` (already extracted earlier) into each. Keep `night-green` as-is (it's already close) or retune to match exactly.

### B. Typography (`Telegram/SourceFiles/core/`)
- `core_settings.cpp` / `core_settings.h` — font family defaults: switch default from Open Sans to Google Sans; Arabic → Vazirmatn.
- `settings_chat.cpp` — font-family setting UI list (add Google Sans option if not present).

### C. Icons (`Telegram/Resources/icons/`)
Replace the 367 default icons with Material-style icons. Materialgram's icon set lives in its own `Telegram/Resources/icons/`. You can copy Materialgram's icons over, keyed by the same filenames tdesktop expects (e.g. `search`, `send`, `attach`, `menu`, `back`, `check`, `clock`, `tick`, `pencil`, `trash`, `info`, `warning`, `search`, `attach_...`). Verify filename parity — tdesktop references icons by name in C++ (`icon{{ "gui/icons/name", color }}`).

### D. Message bubbles (`Telegram/SourceFiles/ui/chat/`, `history/view/`)
- Remove bubble tails: `bubble_tail.png` + `@2x`/`@3x` in `Resources/icons/` should no longer be painted.
- Revert message paddings to Materialgram values (see `.style` files in Materialgram's `ui/chat/` and `history/view/`).
- Remove large-emoji outline.

### E. `.style` files (the design system)
tdesktop generates `styles/style_<name>.h` from each `.style`. Values are read as `st::name.field`. You need to edit the `.style` files (not the generated headers) for:
- `ui/td_common.style` — shared base styles
- `ui/color_indices.style` — color index mapping
- `ui/chat/chat.style`, `ui/chat/chat_style.style` — chat bubble / message styles
- `ui/boxes/*.style` — dialog/box styles
- `ui/widgets/*.style`, `ui/controls/*.style` — reusable controls
- `dialogs/dialogs.style`, `dialogs/dialogs_widget.style` — chat list
- `history/view/*.style` — message history rendering
- `calls/calls.style` — call UI
- `intro/intro.style` — login screen
- `media/view/media_view.style`, `media/player/media_player.style` — media UI
- `info/info.style`, `info/profile/*.style` — profile UI
- `settings/*.style` — settings UI

For each, align: colors (from theme), margins/padding (no hardcoded px in `.cpp`), corner radii, icon names.

### E. C++ code (where style alone can't reach)
- `Telegram/SourceFiles/ui/` — widgets that paint custom borders/tails/shadows
- `Telegram/SourceFiles/history/view/` — message bubble geometry, tail painting
- `Telegram/SourceFiles/dialogs/` — chat list row layout
- `Telegram/SourceFiles/intro/` — login window
- `Telegram/SourceFiles/calls/` — call popup
- Remove any hardcoded `setFixedHeight(48)`, `drawText(10, 20, ...)`, etc. Replace with `st::` values (rule: never hardcode sizes).

### F. Casing / strings
- `Telegram/Resources/langs/lang.strings` — reduce uppercase in visible strings where Materialgram does.
- Any `.cpp` calling `.toUpper()` on UI labels — remove where Materialgram removed uppercase.

### G. Window chrome / app metadata
- `lib/xdg/io.github.kukuruzka165.materialgram.desktop` + `.metainfo.xml` — rename app to materialgram, update comment/description.
- `packaging/app.ico`, `packaging/installer.wxs`, `packaging/setup.iss` — Windows branding/icon.
- `Telegram/winrc/` — Windows version resources.

---

## 3. Color mapping reference (Day → Dark)

Materialgram Day (target for new `Google Day`):
- `windowBg` `#282e33`, `windowFg` `#f5f5f5`, `windowBgActive`/`accent` `#3fc1b0`
- `activeButtonBg` `#2da192`, `activeButtonFg` `#ffffff`
- `lightButtonFg` `#79e8da`, `sideBarBg` `#18191d`, `sideBarTextFgActive` `#24c9b9`
- `msgInBg` `#30312b`, `msgOutBg` `#45483d`

Materialgram Dark (target for new `Google Dark`):
- `windowBg` `#1b1c17`, `windowFg` `#e3e3d9`, `windowBgActive`/`accent` `#b9cf7a`
- `activeButtonBg` `#b9cf7a`, `activeButtonFg` `#23251a`
- `lightButtonFg` `#b9cf7a`, `sideBarBg` `#23251a`, `sideBarTextFgActive` `#b9cf7a`
- `msgInBg` `#30312b`, `msgOutBg` `#45483d` (same as Day bubbles)

Full ~200-role palettes were extracted earlier to `/tmp/theme_extract/` from the Materialgram `colors.tdesktop-theme` files.

---

## 4. Recommended implementation order (low-risk first)

1. **Create the two new theme zips** (`Google Day`, `Google Dark`) with Materialgram colors. Test that they load and switch without crashes.
2. **Swap icons** to Material set, verifying filename parity. Test icon rendering in chat list, boxes, settings.
3. **Change default font** to Google Sans. Test language switching and Arabic (Vazirmatn fallback).
4. **Edit `.style` files** starting with `td_common.style` and `color_indices.style`, then `chat.style`/`chat_style.style`, then boxes, dialogs, history, controls.
5. **Remove bubble tails** and adjust bubble geometry/padding in `history/view/` C++.
6. **Remove uppercase** from strings and `.toUpper()` call sites.
7. **Rebrand app metadata** (desktop file, metainfo, icon, packaging).
8. **Build Debug** after each group; fix compile errors immediately. Never build Release until the feature is complete (Release is extremely heavy).
9. **Test theme switching, font scaling, RTL/Arabic, window resize, and each screen** (chat list, chat view, settings, profile, calls, login).

---

## 5. Rules to avoid issues (from AGENTS.md / REVIEW.md)

- **Never hardcode sizes in C++.** All margins/padding/sizes come from `.style` files via `st::`. Raw `px` values scale at interface scale; raw integers in code do not.
- **Animation durations** go in `.cpp` as `constexpr auto kName = crl::time(N)` (anonymous namespace), not in `.style`.
- **New serialization fields** (if you add settings) must be appended at the **end** of `QDataStream`, never inserted in the middle. Guard reads with `!stream.atEnd()`.
- **Style includes last**, alphabetical, folders before files; `styles/style_*.h` always last and separated.
- **C++17 nested namespaces** `namespace A::B {`.
- **One-line comments only**, opening with `// WHY:` when explaining a reason. No `// what` comments.
- **No `static_cast<void>` / `(void)expr`** to silence `[[nodiscard]]`.
- **No line numbers** in comments or docs.
- **`Q_OS_LINUX` banned** in new code; use `!defined Q_OS_WIN && !defined Q_OS_MAC` or `Platform::IsLinux()`.
- **Build:** run `python3 .agents/skills/process-inbox/scripts/workspace.py build-wait` before any build; use `cmake --build out --config Debug --target Telegram`. Never clean `out/` on macOS.

---

## 6. Key files / areas to touch

```
Telegram/Resources/
  Google Day.tdesktop-theme          (NEW - Materialgram Day colors + bg)
  Google Dark.tdesktop-theme         (NEW - Materialgram Dark colors + bg)
  icons/*.png                        (Material icon set, 1x/2x/3x)
  bubble_tail.png*                   (remove usage, can keep file)
  langs/lang.strings                 (casing, strings)

Telegram/SourceFiles/core/
  core_settings.{cpp,h}              (default font family)
  settings_chat.cpp                  (font setting list)

Telegram/SourceFiles/ui/
  td_common.style, color_indices.style
  chat/chat.style, chat/chat_style.style
  boxes/*.style                      (dialogs/popups)
  widgets/*.style, controls/*.style  (reusable controls)

Telegram/SourceFiles/history/view/   (message bubbles, tails, geometry)
Telegram/SourceFiles/dialogs/        (chat list)
Telegram/SourceFiles/intro/          (login)
Telegram/SourceFiles/calls/          (call UI)
Telegram/SourceFiles/settings/       (settings screens)

Telegram/SourceFiles/AGENTS.md       (area atlas - read before touching an area)
Telegram/REVIEW.md                   (mechanical style rules)
```

---

## 7. How to verify "no issues"

After each change group:
- App launches in Debug, all five themes switch cleanly.
- Font changes apply live (language/font switch without restart).
- Icons render at 1×/2×/3× on all platforms.
- No missing-icon fallbacks (broken image icons) in chat list, boxes, settings.
- Bubble tails gone; paddings match Materialgram.
- No uppercase where Materialgram removed it.
- Debug build compiles with no new warnings.

---

## 8. What I can do next

Pick one and I'll execute:

1. **Author the two theme zips** (`Google Day`, `Google Dark`) with Materialgram's exact color palettes and drop them into `Telegram/Resources/`.
2. **Diff the icon sets** — list which metgram-main icons differ from Materialgram's and prepare a swap map.
3. **Edit a `.style` file** (e.g. `td_common.style` or `chat.style`) to align colors/margins with Materialgram.
4. **Remove bubble tails** from the history/chat C++.
5. **Change default font** to Google Sans in `core_settings`.

Which would you like to start with, or do you want me to begin with the theme files?
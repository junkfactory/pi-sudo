# Changelog

## [0.5.0]

- Upgrade pi deps to 1.9.1 (no code changes needed: neither the pi-tui `getShellConfig()`
  transport change nor the `SessionManager.open(path)` change touches this extension, which
  spawns `/bin/sh` itself and never opens sessions).
- The escalation confirmation now uses the approval dialog's frame: the risk sentence and the
  question are indented and wrapped at a readable measure instead of one full-width line, every
  row is padded so the screen reads as a box, and a divider separates the question from the
  options. It also names the rule the command was caught by (`This command edits sudoers rules…`)
  instead of reciting every category the gate covers — `escalationReason()` returns the label,
  `isEscalation()` stays as the boolean wrapper.
- Footer hints name your own keys instead of hardcoding them: the escalation screen and the
  approval screen resolve `tui.select.confirm`, `tui.select.cancel` and `tui.select.up`/`down`
  from `keybindings.json`, and the escalation footer wraps instead of being truncated.
- One keymap on both screens: `↑/↓` move between the escalation options (`Tab` no longer switches
  them, is swallowed, and no longer appears in the hint), `←/→` move the note's cursor once `No` is
  selected, and `Esc` still denies.
- Fixed a password entry bug on terminals that speak the Kitty keyboard protocol or xterm
  `modifyOtherKeys` (ghostty, kitty, WezTerm, foot): Shift-typed characters arrive as escape
  sequences and were dropped, so a password with an uppercase letter or a `:` could not be typed.
  They are decoded with pi-tui's `decodePrintableKey()`, and `shift+backspace` now deletes the
  last character instead of doing nothing.

## [0.4.0]

- Aligned dev dependencies with pi 1.5.0.

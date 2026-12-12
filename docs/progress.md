# Progress

## 2026-12-12 (home machine)

**Where it stands:** v2.7 switches the PyInstaller build from one file to folder mode (onedir) for faster startup.
`LedgerTimer.spec`, the version, `README.md` and `CLAUDE.md` are updated. The new spec has **not been built yet**:
PyInstaller is not installed on the home machine.

**Next steps (office machine):**

1. Build: `python -m PyInstaller LedgerTimer.spec --noconfirm`. Expect `dist/LedgerTimer/LedgerTimer.exe` and `_internal/`.
2. Start the exe and check that the window shows v2.7, the icon appears and the timer works.
3. Copy `dist/LedgerTimer/` to a permanent folder and put the existing `ledger.db` beside the exe. Do not use the app
   from `dist/`: each build deletes that folder, including any `ledger.db` in it.

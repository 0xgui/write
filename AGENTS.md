# Agent instructions: write

A small, quiet writing app for Linux in C++20 and GTK4. `README.md` describes every feature and shortcut.

## Commands

```sh
make          # build/write
make test     # storage, settings, essays, shortcuts and encoding
make run
```

## Where things are

- `src/ui.cpp`: the window and everything seen. `src/main.cpp` only starts it.
- `src/storage.*`, `src/positions.*`, `src/encoding.*`, `src/essays.*`: the user's text on disk.
- `src/shortcuts.h`: the shortcuts, also shown on the `Ctrl+/` sheet.

## Rules

- Never lose text. Saves go to a temporary file and are swapped in, and backups are kept. A change to how text
  is saved, opened or renamed needs a test.
- Keep it calm: no goals, counters or streaks, and no new visible controls. A feature gets a shortcut.
- A new or changed shortcut goes in `src/shortcuts.h` and in the README's table.
- Keep it warning-free with `-Wall -Wextra -Wpedantic`.
- Test with a scratch file, never in `~/Documents/Essays`.
- Changes go through a pull request with the sections Testing, Risk and How to revert (`.review-gate.yml`).
- The repository is public: no private details.

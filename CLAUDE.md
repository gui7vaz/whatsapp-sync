# CLAUDE.md

WhatsApp Sync: a local Mac app that reads the WhatsApp for Mac database
(read-only) and keeps chosen conversations as `.md` files. It never sends
WhatsApp messages and never writes to WhatsApp.

## Rule number one: this repository is public

- Never commit personal data: phone numbers, e-mail addresses, contact or
  group names, WhatsApp ids, invite links, personal folder paths (anything
  under the Mac home folder), real settings. Not in code, docs, tests, commit
  messages or old commits. Use fictional examples (`+55 11 91234-5678`).
- Never read, print or copy real messages or contacts unless the user asks
  for that specific task. Never commit anything from
  `~/Library/Application Support/WhatsApp Sync/` (config, state, logs).
- Turn on the hooks once per clone:
  ```bash
  git config core.hooksPath .githooks
  ```
  They run `scripts/privacy_check.py` on staged files (pre-commit), the
  commit message (commit-msg) and every tracked file (pre-push). Never
  bypass them with `--no-verify`. CI runs `--all` and `--history`.
- `.gitignore` ignores every `*.md` except `README.md` and `CLAUDE.md`, so
  exported chats never land here. Do not loosen it.

## Layout

- `whatsapp_export.py`: the whole backend (Python 3 standard library only,
  no pip packages). HTTP server on port 8765, sync, CLI (`--sync`,
  `--novidades`, `--marcar-lido`, `--port`, `--no-browser`).
- `app.html`: the whole UI (single file, served by the backend).
- `servico/`: macOS launcher (`launcher.c`) and service installer
  (`instalar.sh`).
- `scripts/privacy_check.py`: the privacy check.
- `docs/`: public landing page and screenshots.
- `config.example.json`: default settings. Keep it generic.
- Config keys and some identifiers are in Portuguese; UI text, README and
  commit messages are in English.

## Where to run what

- On the Mac (folder `~/Applications/WhatsApp Sync`): real sync and anything
  that needs the WhatsApp database or Full Disk Access.
- In a cloud session (Linux, no WhatsApp): edit code and UI, then check:
  ```bash
  python3 -m py_compile whatsapp_export.py
  ```
  ```bash
  python3 scripts/privacy_check.py --all
  ```
  ```bash
  python3 whatsapp_export.py --no-browser --port 8799
  ```
  The server starts with no data and `/` should answer 200.
- Do not use two sessions in the same folder at the same time.

## Commits

- Author `Gui <gui@users.noreply.local>` (anonymous on purpose).
- Short English title, then `-` bullets describing user-visible changes.
- Do not use `sudo`; nothing here needs it.

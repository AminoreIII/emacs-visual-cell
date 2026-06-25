# smooth-reading.el

A lightweight Emacs minor mode that makes reading documents, code, and web pages smoother and more focused.

## Features

- **Scrolling** – Scroll up/down by a custom number of lines with one key.
- **Smart anchors** – Quickly mark, jump to, delete, or convert temporary positions into persistent bookmarks.
- **Outline navigation** – Instantly view and jump to the structure of the current document (Org, Markdown, or programming languages).
- **Instant translation** – Translate the word under the cursor or selected region (English → Chinese) via Google Translate API.
- **Distraction-free reading** – Automatically blocks `self-insert-command` (so you won't accidentally type characters) and changes the cursor to a horizontal bar (`hbar`) for a reader‑like experience.
- **Built-in help** – View all key bindings at any time without leaving the mode.

## Installation

### Manual
1. Download `smooth-reading.el` and place it in your `load-path` (e.g. `~/.emacs.d/lisp/`).
2. `M-x package-install google-translate`
3. Add to your `init.el`:
```elisp
(use-package smooth-reading
  :load-path "~/.emacs.d/lisp/"
  :bind 
  ("C-c r" . smooth-reading-mode) ; No default is set. 
  :config 
  (setq s-r-scroll-line 4) ; Number of lines to scroll when using 'n' and 'p'. Default is 4.
  (setq s-r-special-cursor 'hbar) ; Cursor type used when the minor mode is active. Default is 'hbar'
  (setq s-r-anchor-number 8) ; The maximum of the number of anchors. Default is 8.
  )
```

## Key Bindings

When `smooth-reading-mode` is active, the following keys are available:

| Key | Action |
|-----|--------|
| n | Scroll down by `s-r-scroll-line` lines |
| p | Scroll up by `s-r-scroll-line` lines |
| f | Move forward one word |
| b | Move backward one word |
| v | Scroll up one page (`scroll-up`) |
| SPC | Set mark (`set-mark-command`) |
| m | Add an anchor at point |
| [ / ] | Jump to previous / next anchor in the buffer |
| / | Delete the last added anchor |
| u | Open the anchor management menu |
| o | Show outline (Org uses `org-goto`, others use `imenu`) |
| t | Translate the current word or selected region (EN → CN) |
| ? | Show help message |
| q | Exit `smooth-reading-mode` 

## Anchor Management

- Add anchor: Press `m` – the current position is recorded (maximum `s-r-anchor-number` anchors).
- Navigate: Press `[` or `]` to move between anchors in the current buffer.
- Management menu: Press `u` to open an interactive menu where you can:
  - Select and delete an anchor (with a preview of its surrounding text).
  - Convert an anchor into a persistent bookmark (using the built-in `bookmark-set`).
  - Clear all anchors at once.
- Delete last: Press `/` to quickly remove the most recently added anchor.

## Customization Options

| Variable | Default | Description |
|----------|---------|-------------|
| s-r-scroll-line | 4 | Number of lines to scroll with n/p |
| s-r-special-cursor | 'hbar | Cursor shape when the mode is active (hbar = horizontal bar) |
| s-r-anchor-number | 8 | Maximum number of anchors allowed |
| s-r-anchor-location | "~/.emacs.d/anchor.eld" | File path for anchor persistence (currently reserved for future use)

## Notes

- The mode **blocks character insertion** by default to prevent accidental typing. To enter text temporarily, press `q` to exit the mode, or use `C-g` to cancel the current action (mode remains active).
- Translation requires the `google-translate` package and a working internet connection.
- Anchors are **not persisted across Emacs sessions** (unless you extend the code). However, you can convert them to bookmarks for permanent storage.

## Feedback & Contributions

Issues and pull requests are welcome. For questions, contact the maintainer (or leave blank).

## License

GPLv3

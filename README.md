# KeyCheck

A minimal, single-file keyboard tester that runs locally in your browser. Plain HTML with inline CSS and JavaScript, with no dependencies, no network access, and no build step.

## Usage

Download `index.html` (or clone this repository) and open `index.html` in any modern web browser.

1. Press every key once. Keys that respond turn green.
2. Click a key to mark (or unmark) it as faulty by hand.
3. Click **Finish test** to mark any keys you did not press as not responding and show a summary report.
4. Click **Reset** to clear all keys and start over.

Because the app lives in `index.html` at the repository root, it can also be served directly with GitHub Pages without extra configuration.

## What it detects and limits

- Detects standard keyboard `keydown` and `keyup` events (so keys that only emit `keyup` in some browsers, such as `PrintScreen`, are also captured) and displays the last key code received.
- The on-screen grid represents a full-size ANSI layout (104 keys): the main block, the navigation cluster with the inverted-T arrow pad, and the numpad. Keys outside that set still appear in the "Last key" readout. Every key is drawn on a single 50px grid, so the three blocks line up on the same six rows.
- Clicking a key marks it faulty by hand. After **Finish test**, clicking an already-faulty key once puts it back in the "did not respond" list, so a finished report never holds an ambiguous state.
- Browsers cannot detect keys handled purely in hardware or firmware, such as `Fn`, as well as some vendor-specific or OS-reserved keys and shortcuts.

## Privacy

KeyCheck runs 100% locally in your browser and sends nothing over the network. The page sets a strict Content Security Policy (`default-src 'none'`) so no external requests can be made.

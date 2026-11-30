# KeyCheck

A minimal, single-file keyboard tester that runs locally in your browser. Plain HTML with inline CSS and JavaScript, with no dependencies, no network access, and no build step.

## Usage

Download `index.html` (or clone this repository) and open `index.html` in any modern web browser.

1. Pick your keyboard size, or leave **Keyboard** on *Auto-detect*.
2. Press every key once. Keys that respond turn green.
3. Click a key to mark (or unmark) it as faulty by hand.
4. Click **Finish test** to mark any keys you did not press as not responding and show a summary report.
5. Click **Copy report** to put the plain-text result on the clipboard, ready for a support ticket.
6. Click **Reset** to clear all keys and start over.

Because the app lives in `index.html` at the repository root, it can also be served directly with GitHub Pages without extra configuration.

## What it detects and limits

- Detects standard keyboard `keydown` and `keyup` events (so keys that only emit `keyup` in some browsers, such as `PrintScreen`, are also captured) and displays the last key code received.
- The grid covers a full-size board (104 ANSI keys, 105 ISO). It starts as ANSI and grows the extra key next to the left Shift the moment `IntlBackslash` or `IntlRo` fires, so an ISO board is not silently missing its most failure-prone key. Keys outside the drawn set still appear in the "Last key" readout and in the report. Every key is drawn on a single 50px grid, so the blocks line up on the same rows.
- **Layout detection.** Where the browser exposes `navigator.keyboard.getLayoutMap()` (Chromium-based browsers), the layout in use is named before you press anything, and every character key is relabelled with the character that layout actually produces — a Spanish board shows `ñ` where a US board prints `;`. In browsers without that API the same table is matched against the characters you type, so detection and relabelling fill in as the test proceeds. Spanish (Spain), Spanish (Latin America), Portuguese (ABNT2), German QWERTZ, French AZERTY, Italian, and US QWERTY are recognized.
- **Board shape detection.** The numpad, the 3x3 navigation block, the arrow cluster, the three system keys and Menu are scored separately, because a laptop legitimately has none of the first two. Under the default **Auto-detect**, a block that produced no key at all is reported as *not tested* rather than broken. Declare a size in the **Keyboard** menu to override the guess: full-size turns an untouched numpad into a real failure, and pressing a key from a block declared absent corrects the declaration.
- **Report.** **Finish test** produces a plain-text report with the browser, OS language, detected layout, declared board, which blocks were seen, totals, and the list of keys that did not respond. It is ready to paste into a support ticket, in English or Spanish.
- Clicking a key marks it faulty by hand. After **Finish test**, clicking an already-faulty key once puts it back in the "did not respond" list, so a finished report never holds an ambiguous state.
- Browsers cannot detect keys handled purely in hardware or firmware, such as `Fn`, as well as some vendor-specific or OS-reserved keys and shortcuts.

## Privacy

KeyCheck runs 100% locally in your browser and sends nothing over the network. The page sets a strict Content Security Policy (`default-src 'none'`) so no external requests can be made.

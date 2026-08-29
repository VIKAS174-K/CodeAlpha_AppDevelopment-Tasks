# Random Quote Generator — README

## 1. What This Is

A simple, single-page **Random Quote Generator**. It shows a random quote (text + author) as soon as the app loads, and a "New Quote" button swaps in a different random quote on every click.

Like the flashcard app, it's built as a single standalone `index.html` file with no build step — open it in a browser, or publish it directly with GitHub Pages.

---

## 2. Features (What It Does)

| Feature | Description |
|---|---|
| **Random quote on load** | A random quote is picked the moment the app opens — you never see the same starting quote in a fixed order. |
| **"New Quote" button** | Click it to swap in a different random quote. The app deliberately avoids repeating the quote you're currently viewing back-to-back, so clicking always feels like it did something. |
| **Text + author, clearly separated** | The quote text is large and centered; the author's name sits below it in a smaller, colored, clearly distinct style so the two are never confused. |
| **Clean, minimal UI** | A single centered card on a soft neutral background, one accent color, generous white space, and one clear action button — nothing competing for attention. |

---

## 3. How It Works (Technical Explanation)

### Tech used
- **React** (functional component + Hooks) — loaded via CDN, no npm/build tooling required.
- **`useState`** — the only state management needed, since the app just tracks "which quote am I currently showing."
- **Tailwind CSS** (via CDN) — for spacing, colors, and layout.
- **Babel Standalone** (via CDN) — compiles the JSX in the browser, so the whole app can live in one plain `.html` file.

### State
```
index → the array position of the quote currently on screen
```

### How the core logic works
- **`QUOTES`** is a fixed array of quote objects, each with a `text` and `author` field.
- On first load, `useState` is initialized with `Math.floor(Math.random() * QUOTES.length)`, so a random quote shows immediately — satisfying "display a random quote every time the user opens the app."
- **`getRandomIndex(excludeIndex, length)`** is a small helper that picks a new random index but re-rolls if it happens to match the quote currently showing. This guarantees "New Quote" always visibly changes the quote, rather than occasionally (by chance) reshowing the same one.
- Clicking **"New Quote"** calls `showNewQuote()`, which uses that helper to update `index`, which in turn re-renders the card with the new quote's text and author.

### Why it was built this way
- **No repeats on click** — a naive `Math.random()` call on every click can occasionally pick the same quote again, which feels like a bug to a user pressing the button. The exclude-and-reroll approach fixes that with minimal code.
- **One file, no dependencies to install** — matches the "clean and minimal" spirit of the brief in the code itself, not just the UI: nothing to set up, nothing to break.
- **Visual hierarchy** — a large quotation mark and quote text draw the eye first, with the author name intentionally smaller and set apart, so the two pieces of information ("what was said" vs. "who said it") are unambiguous at a glance.

---

## 4. How to Use It

1. Open the app — a random quote is shown immediately.
2. Click **New Quote** to see a different one.
3. Repeat as many times as you like — every click shows a fresh quote.

---

## 5. Possible Next Steps (Not Included, But Easy to Add)

- **"Copy quote" / "Tweet this quote"** buttons for sharing.
- **Category filters** (e.g., motivational, funny, tech) if you expand the quote list.
- **Fetch quotes from an API** instead of a fixed local list, for a larger and ever-changing pool.
- **Fade/slide transition** when the quote changes, for a more polished feel.

These were left out to keep the app focused exactly on the four requirements: random quote on open, a working "New Quote" button, clear text/author display, and a clean minimal UI.

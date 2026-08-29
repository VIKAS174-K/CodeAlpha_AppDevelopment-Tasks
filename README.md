# Flashcard Quiz App — README

## 1. What This Is

A simple, single-page **Flashcard Quiz App** for studying. It lets you flip through flashcards (question on the front, answer on the back) and fully manage your own deck — add new cards, edit existing ones, and delete cards you no longer need.

The app was built as a single self-contained React component, so it can be dropped into any React project or viewed directly as a Claude Artifact.

---

## 2. Features (What It Does)

| Feature | Description |
|---|---|
| **Flip card** | Click/tap anywhere on the card, or press the "Show answer" button, to reveal the answer. Click again to flip back to the question. |
| **Next / Previous navigation** | Two buttons let you move forward and backward through the deck. Navigation loops — after the last card, "Next" takes you back to the first one (and vice versa). |
| **Add a card** | The "Add card" button opens a small form with a Question field and an Answer field. Saving adds the card to the end of the deck and jumps to it. |
| **Edit a card** | The "Edit" button (shown below the currently viewed card) opens the same form pre-filled with that card's text, so you can correct or update it. |
| **Delete a card** | The "Delete" button removes the card currently being viewed. The app automatically shows a valid neighboring card afterward. |
| **Empty state** | If you delete every card, the app shows a friendly "no cards yet" message with a shortcut to add your first one, instead of breaking. |

---

## 3. How It Works (Technical Explanation)

### Tech used
- **React** (functional component + Hooks) — no external state library needed since the app's data is small and simple.
- **`useState`** — this is the only piece of state management used, kept intentionally minimal for readability.
- **Tailwind CSS utility classes** — for styling (spacing, colors, rounded corners, shadows, hover states).
- **`lucide-react`** — a small icon library, used for the arrow, plus, pencil, trash, and checkmark icons so buttons are easy to recognize at a glance.

### State variables (the "memory" of the app)
```
cards         → the array of all flashcards (each has id, question, answer)
index         → which card is currently being viewed
showAnswer    → whether the current card is flipped to show the answer
mode          → "study" | "add" | "edit"  → controls which screen is shown
formQuestion  → text currently typed into the Question field (add/edit form)
formAnswer    → text currently typed into the Answer field (add/edit form)
nextId        → counter used to give each new card a unique id
```

### How the core interactions are implemented
- **Flipping a card** just toggles the `showAnswer` boolean. The card's content (question vs. answer) is chosen based on that flag — no animation library needed, keeping the code simple and dependency-free.
- **Next / Previous** update `index` using modulo arithmetic (`(index + 1) % cards.length`), which makes the deck wrap around automatically without extra edge-case code. Flipping is reset to "question side" every time you navigate, so you never accidentally see a stale answer for the next card.
- **Add / Edit** share a single form and a single `mode` state. `mode` decides whether "Save" pushes a new card onto the `cards` array or updates the existing one that matches the current card's `id`. This avoids duplicating the form UI.
- **Delete** filters the deleted card out of the `cards` array, then recalculates a safe `index` so you never end up pointing at a card that no longer exists (e.g., if you delete the last card in the deck, it steps back to the new last card).
- **Validation** — the "Save" button is disabled unless both the question and answer fields have real (non-whitespace) text, preventing empty flashcards.

### Why it was built this way
- **One component, one file** — for a study tool like this, there's no need for routing, a backend, or complex state management. Everything the app needs fits comfortably in a handful of `useState` hooks, which makes the whole app easy to read top-to-bottom.
- **In-memory data only** — flashcards are stored in the component's state, not in a database. This keeps the app dependency-free and instantly usable, though it also means the deck resets if the page is refreshed (see "Possible Next Steps" below).
- **Clean, minimal UI** — soft neutral background, one accent color (indigo) for primary actions, generous spacing, and large touch targets, so the interface stays out of the way of actual studying.

---

## 4. How to Use It

1. Open the app — it starts with 3 example flashcards so you can see it working right away.
2. Click the card (or "Show answer") to flip between question and answer.
3. Use **Previous** / **Next** to move through your deck.
4. Click **Add card** to create a new flashcard, or **Edit** to change the one you're currently viewing.
5. Click **Delete** to remove the card you're currently viewing.

---

## 5. Possible Next Steps (Not Included, But Easy to Add)

- **Persistence**: save `cards` to `localStorage` (in a normal web app) so the deck survives a page refresh.
- **Shuffle mode**: randomize card order for more effective studying.
- **Categories/decks**: group flashcards into separate named decks (e.g., "Biology," "Spanish Vocab").
- **Progress tracking**: mark cards as "known" vs. "still learning" and filter by that.

These were intentionally left out to keep the app simple and focused on the four core requirements: show/hide answer, navigate, and add/edit/delete.

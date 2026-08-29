# Fitness Tracker App — README

## 1. What This Is

A simple, single-page **Fitness Tracker**. It lets you manually log daily fitness activity (workout type, duration, calories burned) and steps, then shows a dashboard with progress bars against daily goals and bar charts of your last 7 days.

Like the other apps, it's a single standalone `index.html`-style file — no build step, works by opening it in a browser or publishing via GitHub Pages.

---

## 2. Features (What It Does)

| Feature | Description |
|---|---|
| **Log workouts manually** | A form to log an activity: exercise type (dropdown — Running, Walking, Cycling, Strength Training, Yoga, Swimming, Sports, Other), duration in minutes, and calories burned. |
| **Update daily steps** | A separate quick input to set/update today's step count. |
| **Today's Progress dashboard** | Three progress bars — Steps, Calories Burned, Active Minutes — each showing today's value against a daily goal (10,000 steps / 500 kcal / 30 min), filling up visually as you log more. |
| **Weekly Overview** | Two simple bar charts showing steps-per-day and calories-per-day for the last 7 days, plus weekly totals, so you can see trends at a glance. |
| **Activity list + delete** | Every workout logged today is listed underneath the form, with a "Remove" option in case you log something by mistake. |
| **Data persistence** | All data (steps + activities, per date) is saved to the browser's `localStorage`, so it's still there the next time you open the app — no login or backend required. |
| **Clean, minimal UI** | White cards on a soft neutral background, one primary accent color per metric (indigo for steps, orange for calories, green for minutes), generous spacing, and no clutter. |

---

## 3. How It Works (Technical Explanation)

### Tech used
- **React** (functional components + Hooks), loaded via CDN — no npm/build tooling required.
- **`useState` / `useEffect`** — state holds all fitness data in memory; an effect writes it to `localStorage` every time it changes, so saving is automatic and invisible to the user.
- **Browser `localStorage`** — the persistence layer requested in the brief ("store using local storage (like SQLite)"). It's the simplest storage that meets that requirement without needing a server or database setup.
- **Tailwind CSS** (via CDN) — styling.
- **Babel Standalone** (via CDN) — compiles JSX in the browser so everything fits in one `.html` file.
- **Custom lightweight bar charts** — built with plain `<div>`s whose height is set as a percentage of the day's maximum value, rather than pulling in a charting library. This keeps the "visual elements like graphs" requirement met with zero extra dependencies or load time.

### Data model
Everything is stored under one `localStorage` key, `fitnessTrackerData`, as an object keyed by date:
```js
{
  "2026-08-29": {
    steps: 6234,
    activities: [
      { id: 1735499123456, type: "Running", duration: 30, calories: 250 },
      { id: 1735499200111, type: "Yoga", duration: 20, calories: 80 }
    ]
  },
  "2026-08-28": { ... }
}
```
Keying by date (`YYYY-MM-DD`) makes it trivial to compute "today's totals" and "last 7 days" without a database — it's just object lookups.

### How the core logic works
- **`todayKey()`** generates today's date string, used to read/write the current day's entry.
- **`dayTotals(dayEntry)`** takes one day's raw data and derives totals: total calories and total minutes are summed from the `activities` array; steps are read directly (steps are set once per day, not per-activity).
- **Logging an activity** appends a new object (with a unique `id` from `Date.now()`) to today's `activities` array. Deleting filters that array by `id`.
- **Updating steps** simply overwrites the `steps` field for today's entry.
- **The weekly chart** calls `getLastNDays(7)` to build an array of the last 7 date strings (oldest to newest, including today), then maps each date to its `dayTotals(...)` steps/calories to feed the bar chart.
- **Progress bars** compute `value / goal`, capped at 100%, and animate their width with a CSS transition — no extra library needed for a bar this simple.
- **Persistence** — a `useEffect` that depends on `data` calls `saveData()` (which writes to `localStorage`) every time any activity or step count changes, so nothing needs an explicit "Save" button; it just always stays in sync.

### Why it was built this way
- **`localStorage` over Firebase** — the brief explicitly allowed either option ("local storage... or...Firebase"). `localStorage` was chosen because it requires zero account setup, zero configuration, and zero cost, while still fully satisfying "save user records" for a single-user, single-device tracker. (See "Possible Next Steps" for how to move to Firebase later if multi-device sync is ever needed.)
- **Date-keyed object instead of a flat array** — makes "today's summary" and "weekly totals" cheap and simple to compute (direct key lookups) instead of filtering a long list every render.
- **Home-grown bar charts instead of a charting library** — for a dashboard this simple (two small bar charts), a full charting library would add complexity and load time without adding real value. Plain divs with percentage heights are easy to read, easy to modify, and dependency-free.

---

## 4. How to Use It

1. Open the app.
2. Under **"Update Today's Steps,"** type today's step count and click **Update**.
3. Under **"Log a Workout,"** pick an exercise type, enter duration and calories, and click **+ Log Activity**. Repeat for each workout of the day.
4. Watch the **Today's Progress** bars fill up as you log more.
5. Scroll to **Weekly Overview** to see your last 7 days of steps and calories as bar charts.
6. Close the app any time — your data is saved automatically and will be there when you come back.

---

## 5. Possible Next Steps (Not Included, But Easy to Add)

- **Editable goals** — currently the daily goals (10,000 steps / 500 kcal / 30 min) are fixed constants; a settings panel could let users set their own.
- **Edit an existing activity** (not just delete and re-add).
- **Firebase backend** — swap the `loadData()` / `saveData()` functions for Firestore reads/writes to sync data across devices and support multiple users with login.
- **Monthly view / longer history**, export data as CSV.
- **Charting library upgrade** (e.g., Chart.js) if you want smoother animations, tooltips, or line charts showing trends over time.

These were left out to keep the app focused exactly on the five requirements: manual logging of steps/workouts/calories, a daily+weekly dashboard, visual progress indicators, and local data persistence.

# Tezjol Scooters

A four-page website for a fictional electric scooter rental in Almaty. Riders can find a parking zone, save favourite stops, estimate the price of a ride and test their knowledge of the riding rules.

Exam project for CSE6624 Introduction to Web Programming, Satbayev University, 2026.

**Live site:** https://kossovm.github.io/CS-Lessons/w15/CSE6624_Exam_Kossov_Maksim/

| | |
| --- | --- |
| **Student** | Maksim Kossov |
| **ID** | 07********94 |
| **Group** | CS City U CSE6624 |
| **Contact** | kossovm@outlook.com |
| **Niche** | 15, electric scooter rental (city) |
| **Watermark** | `CSE6624 \| Maksim Kossov \| 07********94 \| niche-15` |

## How to run

There is no build step and nothing to install except a browser and the VS Code **Live Server** extension.

```bash
git clone https://github.com/kossovm/tezjol.git
```

1. Open the `tezjol` folder in VS Code.
2. Right-click `index.html` and choose **Open with Live Server**.

Use a local server rather than a double click: browsers block `fetch()` on `file://`. If `data/zones.json` cannot be loaded, the zones page shows a warning and uses a built-in list. `zones.html` loads Bootstrap from a CDN, so its styling needs an internet connection.

## Pages

| Page | What it does | Styling |
| --- | --- | --- |
| `index.html` | How it works, the fleet, a booking form with a price estimate, contacts | Custom CSS |
| `zones.html` | Six parking zones with a live filter and a list of saved stops | Bootstrap 5.3 + seed theme |
| `tips.html` | Riding checklists and a table of speed limits and tariffs | Custom CSS |
| `quiz.html` | Five-question rider test with a score and Play again | Custom CSS |

## JavaScript features

1. **Mobile menu** (`js/nav.js`): opens and closes the navigation and updates `aria-expanded`. `zones.html` uses the Bootstrap collapse instead.
2. **Booking form** (`js/booking.js`): checks the name, email, minutes (10 to 180) and the parking checkbox, lists every error and moves focus to the first wrong field. A valid form shows the price at 90 ₸ per minute.
3. **Parking zones** (`js/zones.js`): loads `data/zones.json` with `fetch()`, checks `res.ok`, and filters by name or district without regard to case.
4. **Saved stops** (`js/zones.js`): add, remove and clear stops. The list and the last filter stay in `localStorage` after a reload.
5. **Rider test** (`js/quiz.js`): marks each answer, explains it and counts the score.

`localStorage` keys: `tezjol-niche15-zone-filter` and `tezjol-niche15-saved-zones`. All reads and writes are inside `try/catch`, so the page still works when storage is blocked.

## Design and seed

The colours come from my personal seed (`ID2 = 94`, `M = 5`, `L = 11`):

| Value | Formula | Result |
| --- | --- | --- |
| Hue | `(94 × 7 + 5 × 13) mod 360` | 3, red |
| Accent | `(3 + 40 + 11) mod 360` | 54, mustard |
| Niche | `(94 + 5 + 11) mod 24 + 1` | 15 |

They are set once in `css/tokens.css`. Changing `--hue` recolours all four pages, including the Bootstrap components.

The layout uses Flexbox for rows and Grid for blocks. Custom breakpoints are at 900px and 600px; `zones.html` uses the Bootstrap `md` and `lg` breakpoints.

## Accessibility

- A skip link to the main content on every page
- A visible `:focus-visible` outline
- A label for every form field and alt text for the image
- Errors and quiz results given in text, not by colour alone, and announced with `role="alert"` and `aria-live`

## Project structure

```text
index.html  zones.html  tips.html  quiz.html
css/          tokens.css, styles.css, bootstrap-theme.css
js/           nav.js, booking.js, zones.js, quiz.js
data/         zones.json
images/       scooter.svg
screenshots/  home page, earlier version
```

Exam notes: [DEMO_SCRIPT.md](DEMO_SCRIPT.md), [DEFENCE_NOTES.md](DEFENCE_NOTES.md), [ANSWERS.md](ANSWERS.md).

## AI tools used

AI (Claude / Gemini) was used as a helper to draft boilerplate markup and scripts, check contrast ratios and write the documentation, including this README. I computed the personal seed, authored the Almaty Tezjol niche copy and parking dataset, structured the shared `tokens.css` layer across custom CSS and Bootstrap 5.3, verified all JS validation and `fetch`/`localStorage` flows, and can explain and modify every file live.

## Limitations

- There is no backend: the booking form only shows a confirmation in the browser and sends nothing.
- Saved stops stay in one browser and do not sync between devices.

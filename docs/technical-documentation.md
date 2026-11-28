# Technical Documentation — Assignment 4

This document explains how the portfolio website works: its structure, each feature, the data it stores, and how it was tested. Assignment 4 is the final version; the new features are explained in **section 5**, and the problems I solved while building them are in **section 11**.

---

## 1. Overview

The website is a **single-page application** made of three files:

| File | Role |
|---|---|
| `index.html` | Page structure: header, navigation, six sections (About, Projects, GitHub, Skills, Cyber Corner, Contact), and footer |
| `css/styles.css` | All styling: colors (CSS variables), layout, dark mode, animations, responsive design |
| `js/script.js` | All behavior: API, filtering, sorting, saved state, validation, timer, animations, password checker |

There is no framework and no build step. Only one page is loaded; the navigation buttons show and hide sections with JavaScript instead of loading new pages.

---

## 2. JavaScript Structure

`script.js` is split into numbered parts, each with a comment heading:

| # | Part | Main functions |
|---|---|---|
| — | Storage helpers | `saveValue()`, `loadValue()`, `removeValue()` |
| 1 | Dark mode | `applyTheme()` |
| 2 | Visitor name + greeting | `getTimeGreeting()`, `showGreeting()` |
| 3 | Switching sections | `showSection()` |
| 4 | Project details | show/hide with `aria-expanded` |
| 5 | Filter + level + sort | `updateProjects()` |
| 6 | GitHub API | `loadRepositories()`, `showRepositories()`, `createRepoCard()` |
| 7 | Contact form | `validateName()`, `validateEmail()`, `validateMessage()`, `setFieldError()` |
| 8 | Visit timer | `formatDuration()` |
| 9 | Typing animation **(new)** | `typeLoop()` |
| 10 | Staggered reveal **(new)** | `revealItems()` |
| 11 | Cyber Corner **(new)** | `looksCommon()`, `checkPassword()`, `estimateCrackTime()`, `updateStrength()` |
| — | Start-up | restores saved state when the page loads |

The file starts with `"use strict"` to catch common mistakes. Settings that may change (GitHub username, number of repos, cache time) are constants at the top of the file.

---

## 3. API Integration (GitHub REST API)

**Endpoint:**
```
GET https://api.github.com/users/joudaziz612/repos?sort=updated&per_page=30
```
No API key is needed because the data is public.

**Steps in `loadRepositories()`:**
1. If the repos are already on the page, or a request is already running, stop (avoids duplicate requests).
2. Check `sessionStorage` for saved data that is **less than 10 minutes old**. If found, show it without calling GitHub.
3. Show "Loading repositories…" and call `fetch()` with `async/await`.
4. If `response.ok` is false (for example `403` when the hourly limit is reached), throw an error.
5. Filter the data: remove forks and keep only repos whose name starts with `202338270-joudaziz-assignment`.
6. Save the result in `sessionStorage` with the current time.
7. Build one card per repo with `createRepoCard()`.

**Error handling:** everything is inside `try/catch`. If anything fails, the visitor sees:
> "Sorry, my GitHub projects couldn't be loaded right now. Please check your internet connection and try again."

plus a **Try Again** button that calls `loadRepositories()` again. The technical error is written to the console with `console.error` for debugging.

**Security:** repo names and descriptions are inserted with `textContent` (not `innerHTML`), so text from the API can never run as HTML or scripts. External links use `rel="noopener"`.

**Lazy loading:** the API is called only when the visitor opens the GitHub section, not when the page first loads.

---

## 4. Complex Logic

### 4.1 Filter + Level + Sort (`updateProjects()`)
Each project card stores its information in `data-` attributes:
```html
<article class="project-card" data-category="hardware" data-level="advanced"
  data-date="2023" data-name="Smart Solar Cleaning System">
```
When any of the three dropdowns changes, `updateProjects()` runs these steps:
1. **Filter** — a card is kept only if it matches the category **AND** the level (`"all"` matches everything).
2. **Sort** — by `data-date` (newest or oldest) or by `data-name` (A–Z with `localeCompare`). Dates are written as `YYYY` or `YYYY-MM`, so comparing them as text gives the correct order.
3. **Display** — all cards are hidden, then the matching cards are shown and moved into the new order with `appendChild()`.
4. **Messages** — the result count is updated ("Showing 2 of 3 projects"), a level message appears for Beginner/Advanced, and a "No projects match" message appears if the list is empty.

### 4.2 Contact Form Validation
The form uses `novalidate` so JavaScript controls all checks:

| Field | Rules |
|---|---|
| Name | not empty, at least 2 characters |
| Email | not empty, matches `/^[^\s@]+@[^\s@]+\.[^\s@]{2,}$/` |
| Message | not empty, at least 10 characters, maximum 500 |

- Each field is checked when the visitor leaves it (`blur`) and again on submit.
- On submit, **all three checks run** (not stopping at the first error), so every problem is shown at once.
- Errors appear under the field, the border turns red, and `aria-invalid` is set for screen readers.
- Only when all checks pass, a `mailto:` link opens the visitor's email app with the subject and message filled in.
- A live counter shows the number of characters typed.

### 4.3 Different Content Based on User Choice
- **Level filter:** Beginner and Advanced each show a different explanation message.
- **Greeting:** `getTimeGreeting()` checks the visitor's local hour: before 12 → "Good morning", before 18 → "Good afternoon", otherwise "Good evening".

### 4.4 Visit Timer
The start time is saved when the page loads. Every second, the difference from `Date.now()` is calculated and formatted by `formatDuration()` as `45s`, `3m 12s`, or `1h 5m 0s`. Using the real time difference (instead of adding 1 each second) keeps the timer accurate even if the browser tab was in the background.

---

## 5. New in Assignment 4

### 5.1 Typing Animation (`typeLoop()`)
The header shows my roles one after another, typed letter by letter:
`Junior Computer Science Student` → `Aspiring Cybersecurity Analyst` → `Problem Solver` → `Fashion & Design Lover` → (repeats).

**How it works:**
- `roles` is an array of sentences. Three variables remember the state: `roleIndex` (which sentence), `letterCount` (how many letters are visible), and `isDeleting` (typing or deleting).
- Each call adds or removes one letter and shows `currentRole.slice(0, letterCount)`.
- When a sentence is complete, the direction changes to deleting and the function waits `PAUSE_TIME` (2.2 s). When it is empty, `roleIndex` moves to the next sentence with `(roleIndex + 1) % roles.length`, so after the last one it goes back to the first.
- Typing speed is `TYPE_SPEED` plus a small random amount (`Math.random() * 60`), so it looks like a real person typing. Deleting is faster (`DELETE_SPEED`).
- The first sentence is already written in the HTML, so the visitor sees a full sentence even if JavaScript does not run.

**Why `setTimeout` and not `setInterval`:** the waiting time changes (typing, deleting, pause, next sentence). `setInterval` repeats at one fixed speed, so the function would have to be stopped and restarted every time the speed changes. With `setTimeout`, each call decides its own next delay and schedules itself again. The visit timer (section 4.4) uses `setInterval` because it always updates every 1 second.

**Accessibility:** the moving text and the cursor have `aria-hidden="true"`, so screen readers don't read half-written words. Instead, a `.visually-hidden` span contains one full sentence. That class hides the text from the eyes but not from screen readers (it makes the element 1px and clips it). `display: none` could not be used, because it hides the element from screen readers too. If the visitor turned on **reduce motion**, the animation does not start and the cursor is hidden.

### 5.2 Staggered Reveal (`revealItems()`)
Project cards, skill tags, GitHub cards, and the Cyber Corner checklist appear one after another instead of all at once. It runs when a section opens (`showSection()`), when a filter or sort changes (`updateProjects()`), and when GitHub cards arrive (`showRepositories()`). Using one function in three places avoids repeating code.

**How it works:**
1. JavaScript gives each item its position with `item.style.setProperty("--order", index)` (0, 1, 2, …).
2. CSS delays each item by its position: `animation-delay: calc(var(--order, 0) * var(--reveal-step))`. `calc()` is needed because CSS does not do math by itself; without it the whole line is ignored. The step is 120 ms for cards and 50 ms for skill tags, since there are many tags.
3. The `revealPop` animation fades the item in, moves it up 12 px, and grows it from 96% to 100%.

**Restarting the animation:** if the `reveal` class is removed and added again in the same moment, the browser only sees the final state ("nothing changed") and does not replay it. So the function removes the class from all items, reads `document.body.offsetWidth` to force the browser to apply that change now (a forced reflow), and then adds the class again. The reflow is done **once** for the whole list, not once per item, because a reflow is expensive.

**`backwards` instead of `both`:** with `both`, the last animation frame stays on the element and overrides its normal `transform`, which broke the hover effect on project cards. With `backwards`, the item is hidden only during its delay, and after the animation the normal styles (and the hover effect) come back.

### 5.3 Cyber Corner — Password Strength Checker
A new section connected to my interest in cybersecurity. As the visitor types, the `input` event runs `updateStrength()`, which updates everything immediately.

**1. Checking the rules (`checkPassword()`)** returns `true` or `false` for six rules, using regular expressions:

| Rule | Check |
|---|---|
| `length` | `password.length >= 12` |
| `lower` | `/[a-z]/` |
| `upper` | `/[A-Z]/` |
| `number` | `/[0-9]/` |
| `symbol` | `/[^A-Za-z0-9]/` (anything that is not a letter or a number) |
| `common` | `!looksCommon(password)` |

`looksCommon()` returns `true` if the password contains a word from `COMMON_PASSWORDS` (including ones common in Saudi Arabia, like `kfupm`, `riyadh`, and `vision2030`), the same character three times in a row (`/(.)\1\1/`), or a simple sequence like `1234`, `abcd`, or `qwer`.

**2. Updating the checklist:** the rule names in the JavaScript object are the same as the `data-rule` attributes in the HTML, so one line updates every item: `item.classList.toggle("met", checks[item.dataset.rule])`. CSS then changes ✗ into ✓ using `::before`.

**3. Score and level:** `Object.values(checks).filter(Boolean).length` counts the rules that passed (0–6). A common password is limited to a score of 1, because attackers try common passwords first. The array `SCORE_TO_LEVEL = [0, 0, 1, 1, 2, 3, 4]` turns the score into one of five levels (Very weak → Very strong). JavaScript sets `data-level` on the bar and its width (`(level + 1) * 20%`); CSS picks the color for each level.

**4. Crack time (`estimateCrackTime()`):**
- `poolSize` = how many different characters each position could be: 26 (lowercase) + 26 (uppercase) + 10 (numbers) + 33 (symbols), only for the types the password uses.
- Possible passwords = `poolSize ^ length`, and time = possibilities ÷ 10 billion guesses per second.
- These numbers can be huge (for example 95⁶⁴), so the calculation uses `log10` (the number of digits) instead: `length × log10(poolSize) − log10(10¹⁰)`.
- If the result is more than a million years, it shows "more than a million years". Otherwise it is turned back into seconds and shown in the largest fitting unit (years, days, hours, minutes, seconds), for example `"about 16 days"` for `Hello2024`.

**5. Privacy and security:**
- The password is never saved (no `localStorage`) and never sent (no `fetch`). This is stated to the visitor in the section.
- The input uses `autocomplete="off"` and `spellcheck="false"`, so the browser does not save it or send it to a spell checker.
- Results are written with `textContent`, so typed text can never run as HTML.
- A **Show/Hide** button switches the input `type` between `password` and `text`, with `aria-pressed` for screen readers.

---

## 6. State Management

| Key | Storage | Value | Purpose |
|---|---|---|---|
| `theme` | `localStorage` | `"dark"` / `"light"` | Remember the theme |
| `visitorName` | `localStorage` | e.g. `"Sara"` | Greeting + pre-fill the contact form |
| `lastSection` | `localStorage` | e.g. `"projects"` | Reopen the last viewed section |
| `repoCache` | `sessionStorage` | `{ time, repos }` | Avoid repeated API calls for 10 minutes |

- **localStorage** keeps data after the browser is closed. **sessionStorage** is cleared when the tab is closed, which suits temporary API data.
- All storage access goes through `saveValue()` / `loadValue()` / `removeValue()`, which use `try/catch`. Some browsers block storage (for example in some private modes); in that case the site still works, it just doesn't remember the choice.
- On start-up, the saved section is checked before use: if it doesn't match a real section, the site falls back to **About**.
- The Cyber Corner password is **not** stored anywhere, on purpose.

---

## 7. Performance

| Step | Before | After |
|---|---|---|
| Image format | PNG / JPG (6 files) | WebP (5 files) |
| Total image size | ~1.2 MB | ~140 KB |
| Duplicate image | `Picture1.png` and `Picture2.png` were the same file | Duplicate removed |
| Image loading | all at once | `loading="lazy"` + fixed `width`/`height` |
| Script loading | end of `<body>` | `<head>` with `defer` |
| Dark mode CSS | every rule written twice | only CSS variables change |
| API calls | — | only when GitHub section opens + 10-minute cache |
| Reveal animation | — | one forced reflow per update, not one per item |
| Animated properties | — | only `opacity` and `transform`, which the browser animates cheaply |

**Lighthouse (PageSpeed Insights) on the live site:**

| Device | Performance | Accessibility | Best Practices | SEO |
|---|---|---|---|---|
| Mobile | 100 | 100 | 100 | 100 |
| Desktop | 100 | 100 | 100 | 100 |

---

## 8. Accessibility

- Every input has a `<label>`.
- Buttons use `aria-pressed` (navigation) and `aria-expanded` / `aria-controls` (View Details).
- Status messages use `role="status"` and `aria-live="polite"`, so screen readers announce results, errors, and API status.
- A clear gold focus outline appears when using the keyboard (`:focus-visible`).
- Animations are turned off for users who choose reduced motion (`prefers-reduced-motion`).
- All images have descriptive `alt` text.
- The typing animation is hidden from screen readers (`aria-hidden`), and a `.visually-hidden` sentence is read instead (see 5.1).
- The Cyber Corner strength result uses `aria-live`, so the new level is announced while typing.
- Text colors meet the WCAG contrast ratio of at least **4.5:1** (see 11.4).

---

## 9. Responsive Design and Compatibility

- Layout uses Flexbox and Grid with `flex-wrap` and `auto-fill`, so items move to new lines on small screens.
- A media query at `600px` reduces padding and puts the prototype gallery in one column.
- The Cyber Corner checklist uses `repeat(auto-fit, minmax(230px, 1fr))`: three columns on a laptop and one column on a phone, without a media query. The password input has `min-width: 0` so it can shrink on small phones.
- Only standard features supported by all modern browsers are used (`fetch`, `async/await`, CSS variables, Grid).

| Browser / Device | Result |
|---|---|
| Google Chrome (Windows) | ✅ All features work |
| Microsoft Edge (Windows) | ✅ All features work |
| Safari (iPhone) | ✅ All features work |

---

## 10. Testing Checklist

| Test | Expected result | Result |
|---|---|---|
| Save a name, reload the page | Greeting still shows the name | ✅ |
| Click Change name | Name form appears again | ✅ |
| Turn on dark mode, reload | Still dark | ✅ |
| Open Projects, reload | Projects section opens | ✅ |
| Category = Hardware, Level = Beginner | "No projects match" message | ✅ |
| Sort = Oldest first | 2023 project first | ✅ |
| Open GitHub section | 4 assignment repos appear | ✅ |
| API failure (tested by simulating an error) | Friendly message + Try Again button | ✅ |
| Submit empty contact form | Error under every field | ✅ |
| Email `bad@x` | "Please enter a valid email" | ✅ |
| Message shorter than 10 characters | Error shown | ✅ |
| Valid form | Email app opens | ✅ |
| Wait on the page | Timer counts up | ✅ |
| Open the page | Roles are typed, deleted, and replaced in a loop | ✅ |
| Open My Skills | Tags appear one after another | ✅ |
| Change a project filter twice | Cards animate again each time | ✅ |
| Hover a project card after the animation | Card still lifts up | ✅ |
| Cyber Corner: `password123` | Very weak, "instantly" | ✅ |
| Cyber Corner: `Hello2024` | Medium, "about 16 days", 4 of 6 rules ✓ | ✅ |
| Cyber Corner: long password with all types | Very strong, "more than a million years" | ✅ |
| Cyber Corner: `Jood#Kfupm2026!` | Very weak (contains `kfupm`) | ✅ |
| Cyber Corner: clear the input | Back to the starting message, all ✗ | ✅ |
| Cyber Corner: Show / Hide | Password becomes visible / hidden | ✅ |
| Browser console on the live site | No errors | ✅ |

---

## 11. Challenges and Solutions

### 11.1 Hover effect stopped working
**Problem:** found during testing: after adding the reveal animation with `animation-fill-mode: both`, project cards no longer lifted on hover.
**Cause:** `both` keeps the last animation frame on the element, and that `transform` overrides the hover `transform`.
**Solution:** use `backwards`, which only applies the first frame during the delay.

### 11.2 Making the animation replay
**Problem:** the cards must animate again every time a filter changes, but removing and adding the same class at the same moment looks like "no change" to the browser, so the animation would not replay.
**Solution:** force one reflow (`void document.body.offsetWidth`) between removing and adding the class (see 5.2).

### 11.3 Very large numbers in the crack-time estimate
**Problem:** `poolSize ^ length` can be a number with more than 100 digits, which JavaScript cannot store exactly.
**Solution:** calculate with `log10` and stop early when the time is more than a million years (see 5.3).

### 11.4 Accessibility score dropped to 95
**Problem:** Lighthouse showed "Background and foreground colors do not have a sufficient contrast ratio" on mobile.
**Cause:** I colored the typing text with the gold accent (`#d5a75c`) on the green header, a contrast of only **3.39:1**. WCAG requires at least **4.5:1** for normal text.
**Solution:** a lighter gold (`#f2cf8f`, **5.03:1**) only for that text. The `--accent` variable was kept, because it is used elsewhere where contrast is fine. Accessibility went back to **100**.

### 11.5 New repository missing from the GitHub section
**Problem:** the repository was first named `202338270-Joudaziz-assignment4` with a capital **J**.
**Cause:** the filter uses `startsWith("202338270-joudaziz-assignment")`, and `startsWith` is case-sensitive.
**Solution:** renamed the repository to lowercase, the same as my other assignments.

---

## 12. Known Limitations and Future Work

- Without a key, the GitHub API allows **60 requests per hour** per visitor. The 10-minute cache reduces requests, and the error message covers the case when the limit is reached.
- The contact form does not send emails by itself; it opens the visitor's email app using `mailto:`.
- Project dates are shown by year when the exact month is not known.
- The crack-time estimate is a rough guide. It assumes 10 billion guesses per second and does not detect every pattern (for example dictionary words or names).
- `looksCommon()` searches for common words anywhere in the password, so a longer password that only *contains* a short word like `ksa` or `admin` is also rated very weak.

**Planned for future work:**
- Check passwords against a larger list of leaked passwords.
- Arabic version of the website with a language switch.
- A contact form that sends messages directly, without opening the email app.


# AI Usage Report — Assignment 4

**Student:** Joud Aziz Alqarni
**Student ID:** 202338270
**Course assignment:** Assignment 4 – Personal Web Application

---

## 1. Tools Used & Use Cases

I used **one AI tool** in this assignment: **Claude (model: Claude Opus 5.5)** through claude.ai. All of my AI use happened in **one conversation (C01)**, so the full process is in one place. The conversation was opened on a friend's claude.ai account, so it was exported as a PDF from her account and is included in the AI Evidence ZIP.

| Use case | How I used Claude |
|---|---|
| **Planning** | I shared the Assignment 4 instructions and asked Claude to explain every requirement, why it is needed, and to guide me step by step until submission. |
| **Repository setup** | Claude explained how to create the repository, clone it in VS Code, and move my Assignment 3 files into it without the old `.git` folder. |
| **Ideas for innovation** | Claude suggested five feature ideas based on my interests (cybersecurity and fashion). I chose three: typing animation, staggered reveal, and the Cyber Corner password checker. |
| **Code generation** | Claude generated the HTML, CSS, and JavaScript for the three new features and tested them in a browser on a copy of my site before giving them to me. |
| **Code explanation** | I asked Claude to explain the code line by line, and asked follow-up questions: why `setTimeout` instead of `setInterval`, how `.visually-hidden` works and why not `display: none`, why `calc()` is needed, what a reflow is, and how the crack-time calculation works. |
| **Testing & debugging** | Claude found that my repository name had a capital **J**, which stopped it from appearing in my GitHub section, and found the cause of the Accessibility score of 95 (low color contrast). |
| **Documentation** | Claude drafted the README, the technical documentation, and this report from my real code and test results. I reviewed and edited them. |

I did **not** use any other AI tool (no ChatGPT, Copilot, or others) for this assignment.

---

## 2. Benefits & Challenges

### Benefits
- **Understanding, not just code:** I asked for line-by-line explanations of every feature before using it, so I can explain how my code works.
- **Ideas:** Claude suggested features connected to my own interests, which helped me add something that feels like "me".
- **Testing:** Claude tested each feature before giving it to me, and it found bugs I had not noticed (the capital letter in the repository name and the low contrast).
- **Step by step:** breaking the assignment into small steps helped me not to get lost.

### Challenges
- **Wrong information:** at the start, Claude used my friend's name and student ID for the repository name, because the conversation was on her account. I corrected it, and later found I had also created the repository with a capital **J**, which had to be renamed.
- **Outdated view of my code:** when I asked about `transform: none`, Claude said my code did not contain it. It was actually in my own `revealPop` animation, which I had added after editing Claude's code. Claude only knew its original version, so I had to check my own files myself.
- **Long explanations:** some explanations were too long or too mathematical for me at first (for example the crack-time estimate). I had to ask Claude to explain again in a simpler way.
- **Format:** at first Claude gave me the Cyber Corner code in a file. I asked for the steps in the chat instead, so I could see exactly what to replace and where.

---

## 3. Learning Outcomes

- **Timers:** `setInterval` repeats at a fixed speed, while `setTimeout` lets each step choose its own delay. My typing animation needs different speeds, so it uses `setTimeout`.
- **Accessibility:** how `.visually-hidden` hides text from the eyes but not from screen readers, why `display: none` hides it from both, and how `aria-hidden` does the opposite.
- **Color contrast:** WCAG requires a contrast ratio of at least **4.5:1** for normal text. My gold text on the green header was only 3.39:1, so I used a lighter gold.
- **CSS animations:** CSS variables with `calc()` to delay each item, and the difference between `animation-fill-mode: both` and `backwards`.
- **How the browser works:** what a reflow is, why browsers group changes together, and how reading `offsetWidth` forces a reflow so an animation can replay.
- **Regular expressions:** checking for lowercase, uppercase, numbers, symbols, and repeated characters.
- **Math in code:** using `log10` to work with very large numbers without errors.
- **Case sensitivity:** `startsWith` is case-sensitive, so `J` and `j` are different.
- **Git & deployment:** renaming a repository, updating the remote with `git remote set-url`, and deploying with GitHub Pages.
- **Personal reflection:** I'm most proud of the Cyber Corner, because it was the first time my code felt connected to the field I actually want to work in. The hardest part was `estimateCrackTime`, and I honestly felt lost at first, but when the log10 idea finally clicked, I realized I can understand hard code if I take it one line at a time. I also didn't know that some people browse websites using screen readers, and now I think about accessibility whenever I build something.

---

## 4. Responsible Use & Modifications

- **Reviewed:** I asked for line-by-line explanations of all the new JavaScript and CSS, and asked follow-up questions until I understood each part.
- **Modified:**
  - **Typing animation:** changed the roles to my own four (`Junior Computer Science Student`, `Aspiring Cybersecurity Analyst`, `Problem Solver`, `Fashion & Design Lover`), changed the speeds, added a small random delay (`Math.random() * 60`) so the typing looks natural, added a `NEXT_ROLE_DELAY` constant, styled the typed text in gold, and changed the cursor to a pink `#e75480` with a softer blink.
  - **Staggered reveal:** created my own `revealPop` animation (fade, rise, and grow from 96% to 100%), and added a `--reveal-step` variable: 120 ms for cards and 50 ms for skill tags.
  - **Cyber Corner:** added passwords common in Saudi Arabia and among students (`kfupm`, `saudi`, `riyadh`, `ksa`, `vision2030`, `1q2w3e`, `000000`) and added emojis to the strength levels.
  - **Contrast fix:** after Lighthouse showed 95 for Accessibility, changed the typing text color from `--accent` to `#f2cf8f`. Accessibility went back to 100.
  - **Repository:** renamed it to lowercase so it matches my other assignments and appears in my GitHub section.
  - **Documentation:** reviewed every section and corrected it to match my real work and test results.
- **Verified:**
  - Tested every feature myself on the live website, using the testing checklist in the technical documentation.
  - Tested on **Chrome** and **Edge** on my laptop and on **Safari on my iPhone**.
  - Checked the browser console for errors.
  - Ran **PageSpeed Insights (Lighthouse)**: Mobile 100/100/100/100, Desktop 100/100/100/100.
- **Credited:** every commit that contains AI-assisted code or documentation ends with `Assisted-by: Claude (Opus 5.5)`. Commits with only my own changes (moving my Assignment 3 files, updating text and links, updating Lighthouse screenshots) do not have it.
- **Evidence:** the full, unedited conversation and the original AI outputs (before my edits) are in the AI Evidence ZIP submitted on Blackboard. They are not committed to this repository.

---

## 5. Usage Log

| ID | Tool (model) | Date | Purpose | Files affected | What I changed and how I verified it |
|---|---|---|---|---|---|
| C01 | Claude (Claude Opus 5.5) | 2026-11-28 | Full step-by-step guidance for Assignment 4: requirements, repository setup, feature ideas, code, explanations, testing, deployment, and documentation | All project files | Followed the steps and checked each one in VS Code, GitHub, and the browser. Asked many follow-up questions until I understood the code. Corrected the repository name (friend's name at first, then a capital J). |
| A01 | Claude (Claude Opus 5.5) | 2026-11-28 | Typing animation in the header | `index.html`, `css/styles.css`, `js/script.js` | Changed the roles, speeds, colors, and cursor, and added a random typing delay. Tested in Live Server and on the live site. |
| A02 | Claude (Claude Opus 5.5) | 2026-11-28 | Staggered reveal animation for cards, skills, and GitHub cards | `css/styles.css`, `js/script.js` | Created my own `revealPop` animation and a `--reveal-step` variable with a faster step for skills. Checked that the hover effect still works. |
| A03 | Claude (Claude Opus 5.5) | 2026-11-28 | Cyber Corner password strength checker | `index.html`, `css/styles.css`, `js/script.js` | Added Saudi common passwords and emojis. Tested with weak, medium, strong, and common passwords, Show/Hide, dark mode, and mobile size. |
| A04 | Claude (Claude Opus 5.5) | 2026-11-28 | Draft of the README for Assignment 4 | `README.md` | Checked the features, links, test results, and Lighthouse numbers against my real site. |
| A05 | Claude (Claude Opus 5.5) | 2026-11-28 | Draft of the technical documentation for Assignment 4 | `docs/technical-documentation.md` | Checked every section against my code and ran the tests in the testing checklist. |
| A06 | Claude (Claude Opus 5.5) | 2026-11-28 | Color contrast fix for the typing text | `css/styles.css` | Applied the lighter gold `#f2cf8f`, re-ran Lighthouse, and confirmed Accessibility is 100 on mobile. |
| A07 | Claude (Claude Opus 5.5) | 2026-11-28 | Draft of this AI usage report | `docs/ai-usage-report.md` | Reviewed every point, corrected it to match what really happened, and wrote my personal reflection myself. |

---

## 6. AI Use for the Presentation

I used Claude (C01) to plan the structure and timing of my video, to draft a script for each part, and to create a 4-slide presentation (A08). I rehearsed the script and rephrased it in my own words. I recorded the screen and narrated the video myself using Microsoft Teams. No AI was used for the voice or video editing.
---

## 7. AI Usage Declaration

I declare that this report and the attached evidence document all of my AI use in this assignment, with complete and unedited conversations, and that I understand and can explain all the code I submitted. I understand that undeclared AI use or a false declaration will be treated as plagiarism according to KFUPM regulations.

**Name:** Joud Aziz Alqarni
**Student ID:** 202338270
**Date:** November 28, 2026

# Joud Aziz — Personal Portfolio (Assignment 4)

A personal portfolio website built with **HTML, CSS, and JavaScript**. It introduces me as a junior Computer Science student and shows my projects, skills, GitHub work, and contact information.

This is the **final version** of the portfolio I built step by step across four assignments. Assignment 4 brings everything together into a polished, deployed application and adds three new features: a **typing animation**, **staggered reveal animations**, and the **Cyber Corner**, a password strength checker connected to my interest in cybersecurity.

🔗 **Live website:** https://joudaziz612.github.io/202338270-joudaziz-assignment4/

---

## 🆕 What's New in Assignment 4

| Feature | What it does |
|---|---|
| **Cyber Corner 🔐** | A password strength checker. As you type, it shows a colored strength bar, a strength level, an estimated time to crack the password, and a checklist of 6 rules. Common passwords (including ones common in Saudi Arabia, like `kfupm` or `vision2030`) are always rated very weak. The password never leaves the browser: it is not saved or sent anywhere. |
| **Typing animation** | My roles are typed under my name letter by letter, deleted, and replaced by the next one, with a blinking cursor. |
| **Staggered reveal** | Project cards, skills, GitHub cards, and the Cyber Corner checklist appear one after another when a section opens or a filter changes. |

---

## ✨ All Features

| Feature | What it does |
|---|---|
| **Cyber Corner** | Password strength checker with a live strength bar, crack-time estimate, checklist, and Show/Hide button. |
| **GitHub API integration** | Loads my portfolio assignment repositories live from GitHub. Shows a friendly error message and a **Try Again** button if loading fails. |
| **Filter + sort projects** | Filter projects by **category** and **level** at the same time, then sort them by **newest**, **oldest**, or **name**. Shows a message when nothing matches. |
| **Level messages** | Choosing *Beginner* or *Advanced* shows a different message that explains that group of projects. |
| **Visitor greeting** | Visitors can save their name. The site greets them by name and by time of day (morning, afternoon, evening). |
| **Dark / light mode** | The chosen theme is remembered, even after closing the browser. |
| **Remembers last section** | The site reopens on the last section the visitor viewed. |
| **Contact form validation** | Checks every field (name, valid email, message of at least 10 characters), shows errors under each field, and only then prepares the email. Includes a live character counter. |
| **Visit timer** | Shows how long the visitor has been on the site. |
| **Animations** | Typing animation in the header and staggered reveal of cards and lists. |
| **Responsive design** | Works on phones, tablets, and desktops. |

---

## 🛠️ Technologies

- **HTML5** — page structure, accessible forms, ARIA attributes
- **CSS3** — CSS variables, Flexbox, Grid, media queries, keyframe animations, `calc()`
- **JavaScript (ES6+)** — `fetch`, `async/await`, `localStorage`, `sessionStorage`, regular expressions, DOM manipulation
- **GitHub REST API** — public repositories data
- **GitHub Pages** — hosting

No frameworks or libraries are used.

---

## 📁 Project Structure

```
202338270-joudaziz-assignment4/
├── README.md
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── script.js
├── assets/
│   └── images/          # optimized WebP images + Lighthouse screenshots
├── docs/
│   ├── ai-usage-report.md
│   └── technical-documentation.md
├── presentation/
│   ├── slides.pdf
│   └── video-link.md
└── .gitignore
```

> **Note:** The assignment's suggested structure includes `presentation/slides.pdf`. My instructor confirmed that slides are not required for this assignment, so the presentation is the demo video only.

---

## 🚀 Setup Instructions (Run Locally)

No installation or build tools are needed.

### Option 1: Open the file directly
1. **Download the project**
   - Click the green **Code** button on GitHub → **Download ZIP**, then extract it, **or**
   - Clone it with Git:
     ```bash
     git clone https://github.com/joudaziz612/202338270-joudaziz-assignment4.git
     cd 202338270-joudaziz-assignment4
     ```
2. **Double-click `index.html`** to open it in your browser.

### Option 2: Use Live Server (recommended while editing)
1. Open the project folder in **Visual Studio Code**.
2. Install the **Live Server** extension (by Ritwick Dey).
3. Right-click `index.html` → **Open with Live Server**. The page reloads automatically when you save a file.

> **Note:** An internet connection is needed for the GitHub section, because it loads data from the GitHub API. Everything else works offline.

---

## 🧭 How to Use the Website

1. **Save your name:** type your name at the top and press **Save**. To change it, press **Change name**.
2. **Move between sections:** use the buttons **About Me**, **Projects**, **GitHub**, **My Skills**, **Cyber Corner**, and **Contact**.
3. **Explore projects:** in **Projects**, choose a **Category**, a **Level**, and a **Sort** order. Press **View Details** on a project to see more.
4. **See my GitHub work:** open **GitHub** to see my latest assignment repositories. If they don't load, press **Try Again**.
5. **Check a password:** open **Cyber Corner** and type a password. Watch the strength bar, the crack-time estimate, and the checklist update as you type. Press **Show** to see what you typed.
6. **Switch the theme:** press **Dark Mode** / **Light Mode**. Your choice is saved.
7. **Contact me:** fill in the form and press **Prepare Email**. If something is missing, a message appears under that field. When everything is correct, your email app opens with the message ready to send.

---

## ⚡ Performance

- Images converted to **WebP** and resized: total image size dropped from about **1.2 MB to 140 KB**.
- Images use `loading="lazy"` and have `width`/`height` set, so the page doesn't jump while loading.
- The script uses `defer`, so it doesn't block the page from showing.
- GitHub data is loaded only when the GitHub section is opened, and cached for 10 minutes.
- The reveal animation forces only **one** browser layout calculation per update, not one per item.
- Animations use `opacity` and `transform`, which are cheap for the browser to animate.

**Google PageSpeed Insights (Lighthouse) results:**

| Device | Performance | Accessibility | Best Practices | SEO |
|---|---|---|---|---|
| Mobile | 100 | 100 | 100 | 100 |
| Desktop | 100 | 100 | 100 | 100 |

![Lighthouse mobile results](assets/images/lighthouse-mobile.png)
![Lighthouse desktop results](assets/images/lighthouse-desktop.png)

---

## ♿ Accessibility

- All form fields have labels, and error messages are linked to their fields.
- Status messages (password strength, GitHub loading, form feedback) use `aria-live`, so screen readers announce them.
- The typing animation is hidden from screen readers; they read one full sentence instead of changing letters.
- Visitors who turn on **reduce motion** in their device settings get no typing or reveal animations.
- Every button and link can be used with the keyboard, with a visible focus outline.

---

## 🌐 Browser Compatibility

Tested on the live GitHub Pages website:

| Browser / Device | Result |
|---|---|
| Google Chrome (Windows laptop) | ✅ All features work |
| Microsoft Edge (Windows laptop) | ✅ All features work |
| Safari (iPhone) | ✅ All features work, layout fits the screen |

---

## 🎥 Presentation

A 5–7 minute video demonstration of the website:

- ▶️ [Watch online](https://drive.google.com/file/d/1akv1c5vaxWOxvrD5BfE32NHPpBjWaAwk/view?usp=sharing)
- 📁 [Download from the repository](presentation/demo-video.mp4)

---

## 🤖 AI Use (Summary)

I used **Claude (Claude Opus 5.5)** as a step-by-step guide during this assignment: to plan the remaining requirements, generate and explain the code for the three new features, test the site, and draft the documentation. I asked Claude to explain every part line by line before using it, and I edited the code myself. For example, I changed the typing roles and speeds, added a small random delay so the typing looks more natural, added Saudi-specific common passwords such as `kfupm` and `vision2030`, and added emojis to the strength levels.

Full details, the usage log, and my declaration are in [`docs/ai-usage-report.md`](docs/ai-usage-report.md).

---

## 📄 More Documentation

- [Technical Documentation](docs/technical-documentation.md) — how the code works
- [AI Usage Report](docs/ai-usage-report.md) — AI tools, usage log, and declaration

---

## 👩‍💻 Author

**Joud Aziz Alqarni** — Student ID: 202338270
GitHub: [@joudaziz612](https://github.com/joudaziz612)

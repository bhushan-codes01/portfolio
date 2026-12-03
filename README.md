<!-- ============================================================================
     Bhushan Wanere · Portfolio
     Custom high-definition README. Banner & assets live in ./assets (SVG, scalable).
     ========================================================================== -->

<p align="center">
  <a href="https://github.com/bhushan-codes01/portfolio">
    <img src="assets/banner.svg" alt="Bhushan Wanere — Aspiring Software Development Engineer" width="100%" />
  </a>
</p>

<h1 align="center">Bhushan Wanere</h1>

<p align="center">
  <strong>Aspiring Software Development Engineer</strong><br/>
  Building practical applications with Python, Flask &amp; JavaScript · Turning problem-solving into software people can use.
</p>

<p align="center">
  <a href="https://github.com/bhushan-codes01/portfolio"><img alt="Repo" src="https://img.shields.io/badge/Repo-portfolio-0a0a0f?style=for-the-badge&logo=github&logoColor=white"></a>
  <img alt="Open to SDE internships" src="https://img.shields.io/badge/Status-Open_to_SDE_internships-83d8c2?style=for-the-badge&labelColor=0a0a0f">
  <img alt="Based in India" src="https://img.shields.io/badge/Based_in-India-FF9933?style=for-the-badge&labelColor=0a0a0f">
  <a href="https://github.com/bhushan-codes01/portfolio/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/bhushan-codes01/portfolio?style=for-the-badge&color=b4a0ff&labelColor=0a0a0f"></a>
  <a href="https://github.com/bhushan-codes01/portfolio/network/members"><img alt="Forks" src="https://img.shields.io/github/forks/bhushan-codes01/portfolio?style=for-the-badge&color=80c7ff&labelColor=0a0a0f"></a>
  <a href="https://github.com/bhushan-codes01/portfolio/commits/main"><img alt="Last commit" src="https://img.shields.io/github/last-commit/bhushan-codes01/portfolio?style=for-the-badge&color=e5b389&labelColor=0a0a0f"></a>
</p>

<p align="center">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white">
  <img alt="CSS3" src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="Flask" src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white">
  <img alt="C++" src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white">
  <img alt="DSA" src="https://img.shields.io/badge/DSA-practice-6f42c1?style=flat-square">
  <img alt="No build step" src="https://img.shields.io/badge/Build-none_(static)-83d8c2?style=flat-square&labelColor=0a0a0f">
</p>

<p align="center">
  <a href="#-quick-start">Quick Start</a> ·
  <a href="#-live-demo">Live Demo</a> ·
  <a href="#-features">Features</a> ·
  <a href="#-tech-stack">Tech Stack</a> ·
  <a href="#-selected-projects">Projects</a> ·
  <a href="#-customization">Customization</a> ·
  <a href="#-deployment">Deployment</a> ·
  <a href="#-contact">Contact</a>
</p>

---

## 📑 Table of Contents

- [About](#-about)
- [Live Demo](#-live-demo)
- [Quick Start](#-quick-start)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Selected Projects](#-selected-projects)
- [Skills](#-skills)
- [Background](#-background)
- [What I Can Help Build](#-what-i-can-help-build)
- [Repository Structure](#-repository-structure)
- [Customization](#-customization)
- [Deployment](#-deployment)
- [Accessibility & Performance](#-accessibility--performance)
- [Contributing](#-contributing)
- [License](#-license)
- [Contact](#-contact)
- [Acknowledgements](#-acknowledgements)

---

## 👋 About

Hi, I'm **Bhushan Wanere**, an **aspiring Software Development Engineer** from **Thane, India**.

This repository contains my personal **portfolio website** — a single, self-contained HTML page that presents who I am, what I've built, and how to reach me. It is:

- 🧩 **Zero-dependency** — no framework, no package manager, no build step. Just `index.html`.
- 🎨 **Hand-crafted** — custom CSS, inline SVG icons, a custom gradient noise aesthetic, and a custom-made high-definition SVG banner for this README.
- ⚡ **Fast & lightweight** — styles, scripts, icons, and my photo are all inlined; nothing to compile.
- 🛠️ **Easy to customize** — every section, link, project, and skill is plain text you can edit in seconds.

I'm currently a **third-year B.Tech Computer Science & Engineering** student at **A. C. Patil College of Engineering (University of Mumbai)**, specializing in **IoT & Cyber Security including Blockchain Technology**, and I'm **open to SDE internships & collaborations**.

---

## 🌐 Live Demo

> **Open `index.html` in any browser.** There's nothing to install or build.

Because it's a fully static page, you can also view it served over HTTP. A great local preview with any static server:

```bash
# Option A — Python
python -m http.server 8000
# then open http://localhost:8000

# Option B — Node
npx serve .
# then open the printed local URL
```

The page loads two web fonts (**Inter** + **Space Grotesk**) from Google Fonts when online, and degrades gracefully to system fonts offline. The interactive **contact form** posts to **FormSubmit** and therefore needs a network connection; everything else works offline.

---

## 🚀 Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/bhushan-codes01/portfolio.git
cd portfolio

# 2. Open it — no install, no build
#    macOS:        open index.html
#    Windows:      start index.html
#    Linux:        xdg-open index.html
#    …or serve it (see "Live Demo" above)
```

That's it. There are **no dependencies to install** and **no build artifacts to generate**.

---

## ✨ Features

A polished, responsive single-page site with a dark, high-contrast aesthetic.

| Feature | Details |
| --- | --- |
| **Hero** | Greeting, dynamic typing role effect, availability badge, primary CTAs, social links, embedded photo. |
| **Smooth navigation** | Sticky responsive navbar, smooth scrolling, active-link handling, mobile menu. |
| **Scroll reveal** | Sections/cards animate in on scroll; **respects `prefers-reduced-motion`**. |
| **Magnetic buttons** | Subtle pointer-follow magnetic effect on primary actions. |
| **About** | Personal intro + photo + highlights. |
| **Skills** | Animated skill bars **and** a technology chip grid; page itself notes bars are *illustrative, not verified assessments*. |
| **Projects** | Card grid with **filtering** (All work / Web & AI / Analysis & tools / Data dashboards), tags, illustrative artwork, repo + live links. |
| **Experience** | Vertical timeline (building, education, learning in the open). |
| **Services** | What I can help build. |
| **Contact** | Details + **working form** via FormSubmit (name, email, message) + direct email/LinkedIn/GitHub. |
| **Footer** | Links, socials, back-to-top. |
| **Custom design system** | CSS custom properties (`--accent`, `--bg`, `--text`, …), gradients, glassmorphism, subtle animated orbs, film-grain overlay. |
| **Inline assets** | Inline SVG sprite icons + base64 photo → minimal requests. |

---

## 🧰 Tech Stack

| Layer | Technology | Notes |
| --- | --- | --- |
| **Structure** | HTML5 | Semantic sections, ARIA, accessible form labels. |
| **Styling** | CSS3 | Custom properties, Flexbox/Grid, responsive breakpoints, keyframes, `clamp()`. |
| **Behavior** | Vanilla JavaScript (ES6+) | No framework/library; typing effect, filtering, scroll reveal, mobile menu, magnetic buttons. |
| **Typography** | Inter · Space Grotesk | Via Google Fonts, with system fallbacks. |
| **Icons** | Inline SVG sprite | No icon font / external icon CDN. |
| **Media** | Base64-embedded photo + inline SVG | Works offline; project artwork is illustrative. |
| **Contact** | [FormSubmit](https://formsubmit.co/) | No backend required for this repo. |
| **Hosting** | Any static host | GitHub Pages, Netlify, Vercel, Cloudflare Pages… |

> The **projects** listed are separate apps (mostly Python/Flask, some Scapy/OpenCV/YOLO/Scikit-learn/Docker); **this repo itself is purely static front-end.**

---

## 🚀 Selected Projects

Four featured projects shown on the site. Each links to its repository under **[@bhushan-codes01](https://github.com/bhushan-codes01)**.

| # | Project | What it is | Stack | Repo | Live |
| --- | --- | --- | --- | --- | --- |
| 01 | **FinSight AI** | AI-powered personal finance: expense tracking, budgets, visual analytics, contextual AI assistant. | Python · Flask · Groq AI · SQLite | [FinSight-AI](https://github.com/bhushan-codes01/FinSight-AI) | [Live ↗](https://finsight-ai-7nhd.onrender.com) |
| 02 | **CipherSafe** | Intelligent file protection: encryption workflows, integrity checks, activity logging, anomaly detection. | Python · Flask · SQLite · Scikit-learn | [ai-hybrid-file-encryption](https://github.com/bhushan-codes01/ai-hybrid-file-encryption) | — |
| 03 | **Network Analyzer** | Defensive SOC toolkit: packet analysis, explainable threat detection, network discovery, tamper-evident audit trails. | Python · Scapy · SQLite · Docker | [Network-Analyzer-and-Security-Toolkit](https://github.com/bhushan-codes01/Network-Analyzer-and-Security-Toolkit) | — |
| 04 | **SafeMap AIoT** | Connected emergency monitoring: sensor data, webcam human detection, 2D range-zone visualization. | Python · Flask · OpenCV · YOLO | [IOT-project](https://github.com/bhushan-codes01/IOT-project) | — |

> Card artwork on the site is **illustrative**; project details mirror each project's own repository.

---

## 🎯 Skills

**Core (as listed on the site):**

- **Python & Flask** — web apps, APIs, dashboards, data flows.
- **C++ & data structures** — fundamentals, algorithms, **DSA practice**.
- **HTML, CSS & JavaScript** — responsive, accessible interfaces.
- **SQLite** — lightweight application storage.

**Also seen across my projects:** Scikit-learn · Scapy · OpenCV · YOLO · Groq AI · Docker · Git/GitHub.

> On the page, skill bars are **editable illustrative levels, not verified assessments** — kept honest on purpose.

---

## 🎓 Background

- **🎒 B.Tech, Computer Science & Engineering** — A. C. Patil College of Engineering, **University of Mumbai** · *Currently third year*.
- **🔐 Specialization** — IoT & Cyber Security **including Blockchain Technology**.
- **🛠️ 2026 — Present** — Building toward a career in software engineering; developing **CipherSafe**, **Network Analyzer & Security Toolkit**, **SafeMap AIoT**, **FinSight AI**; bringing classroom concepts into usable apps.
- **📚 Ongoing** — Practising data structures & algorithms in **C++ & Python**, refining fundamentals, documenting the journey in **public repositories**.

---

## 💡 What I Can Help Build

1. **Web applications** — Python/Flask apps with intuitive dashboards, practical APIs, data-driven features.
2. **Backend & APIs** — Flask APIs, application logic, SQLite storage, reliable data flows.
3. **Interactive dashboards** — Responsive HTML/CSS/JS interfaces that make data clear and explorable.

> **Open to SDE internships, collaborations, and conversations.** [Say hello](#-contact).

---

## 📁 Repository Structure

```text
portfolio/
├── index.html            # Complete single-file portfolio (HTML + CSS + JS, no build step)
├── assets/
│   └── banner.svg        # Custom high-definition vector banner used in this README
├── README.md             # You are here
└── .gitignore            # (if present) ignored local artifacts
```

There is **no `src/`, no `dist/`, no `node_modules/`, and no package.json** — by design.

---

## 🛠️ Customization

Everything is editable plain text. The most useful spots inside **`index.html`**:

| Want to change… | Look for… |
| --- | --- |
| **Name / tagline / role** | `<title>`, hero `<h1>`, `id="typed"`, `.intro`, navbar. |
| **Typing roles** | the strings used to populate `id="typed"`. |
| **Availability badge** | `.availability` text ("OPEN TO SDE INTERNSHIPS & COLLABORATIONS"). |
| **Skills** | `const skills=[…]` (bars) and `const technologies=[…]` (chips). |
| **Projects** | `const projects=[…]` — `title`, `subtitle`, `description`, `tags`, `repo`, `live`, `category`, `number`, `color`. |
| **Project filters** | the `data-filter` buttons + `category` values. |
| **Experience timeline** | the `.timeline` articles in `#experience`. |
| **Services** | the `.service` cards in `#services`. |
| **Contact** | `mailto:` links, LinkedIn/GitHub URLs, `id="contact-form"` `action`. |
| **Form recipient** | `https://formsubmit.co/<your-email>` + `_subject`. |
| **Colors / theme** | CSS custom properties in `:root` (`--accent`, `--accent-2`, `--bg`, `--text`, `--border`, …). |
| **Fonts** | the Google Fonts `<link>` + `--body` / `--display`. |
| **Your photo** | the base64 `src` on `.my-photo` images (swap for a real `<img src="…">`). |
| **SEO / sharing** | `<meta name="description">`, `<meta name="theme-color">`, Open Graph `og:*`. |

> Skill percentages are **illustrative**; the page says so. Please don't present them as verified assessments.

---

## 🌍 Deployment

This is a **static site** — deploy anywhere. The quickest is **GitHub Pages**:

1. Push this repo to GitHub (`main` branch).
2. **Settings → Pages → Build and deployment → Source: "Deploy from a branch"** → pick `main` / `/ (root)`.
3. Save. Your site publishes at `https://bhushan-codes01.github.io/portfolio/`.

Alternatives with zero config: **Netlify** (drag-and-drop or connect repo), **Vercel**, **Cloudflare Pages**, or any web server. No build command is required; publish the folder as-is.

---

## ♿ Accessibility & Performance

- Semantic HTML, ARIA attributes, accessible form labels, keyboard-friendly controls.
- Honors **`prefers-reduced-motion`**; smooth scrolling otherwise.
- **No JavaScript required for content** to be readable; JS enhances interactivity.
- **No build/transpile step**, minimal requests, inlined assets → fast first paint.
- Responsive down to small mobile widths; readable contrast on dark background.

---

## 🤝 Contributing

Contributions, issues, and suggestions are welcome!

1. **Fork** the repo.
2. Create a branch: `git checkout -b feature/your-idea`.
3. Make your changes (keep it dependency-free and consistent).
4. **Commit**: `git commit -m "feat: your idea"`.
5. **Push**: `git push origin feature/your-idea`.
6. Open a **Pull Request**.

Please keep content honest — don't present illustrative data as verified, and respect accessibility.

---

## 📜 License

No license has been added to this repository yet. Unless a `LICENSE` is added, default copyright applies and all rights are reserved by the author. If you'd like to reuse any part, please [ask](#-contact).

---

## 📬 Contact

- **👤 Name:** Bhushan Wanere
- **📧 Email:** [bhushanwanere@gmail.com](mailto:bhushanwanere@gmail.com)
- **💼 LinkedIn:** [linkedin.com/in/bhushan-wanere-78b571438](https://www.linkedin.com/in/bhushan-wanere-78b571438)
- **🐙 GitHub:** [@bhushan-codes01](https://github.com/bhushan-codes01)
- **📍 Location:** Thane, India
- **💬 Open to:** SDE internships · collaborations · software projects

> The on-page contact form uses **FormSubmit** to forward messages to the email above; no backend in this repo.

---

## 🙏 Acknowledgements

- **[Google Fonts](https://fonts.google.com/)** — Inter & Space Grotesk.
- **[Shields.io](https://shields.io/)** — README badges.
- **[FormSubmit](https://formsubmit.co/)** — no-backend contact form.
- **[Unsplash](https://unsplash.com/)** — illustrative project artwork referenced by the page (not bundled).
- Icons are hand-inlined **SVG**; README banner is a **custom-made scalable SVG**.

---

<p align="center"><sub>Made with care by <strong>Bhushan Wanere</strong> · <a href="#bhushan-wanere">back to top</a></sub></p>

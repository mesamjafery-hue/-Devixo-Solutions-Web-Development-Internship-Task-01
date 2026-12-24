# Meesam Abbas — Personal Portfolio Website

**Devixo Solutions — Web Development Internship, Task 01**

A modern, fully responsive personal portfolio website built with plain **HTML5** and **CSS3** — no frameworks, no templates.

## Repository

https://github.com/mesamjafery-hue/-Devixo-Solutions-Web-Development-Internship-Task-01

## Description

The site presents my profile, technical skills, education, projects and contact details on a single page divided into sections, in a clean layout with a dark glassmorphism theme, teal-to-indigo gradient accents and scroll-reveal animations.

## Technologies Used

- HTML5 (semantic elements: `header`, `nav`, `main`, `section`, `article`, `footer`)
- CSS3 (Flexbox, Grid, custom properties, transitions, media queries)

No Bootstrap, Tailwind, JavaScript libraries or templates were used.

## Features

- One page (`index.html`) with Home, About, Skills, Education, Projects and Contact sections
- Fixed navigation bar linking to every section, with a pure-CSS mobile hamburger menu that closes itself when a link is tapped
- Hero section with name, tagline, introduction, profile image and call-to-action buttons
- About section with academic background and career interests
- Skill cards with icons and progress bars
- Education & experience timeline (UMT Lahore, Assort Tech, U Devs)
- Featured Nodaly and SpendWise projects with large screenshots, plus project cards for Expense Tracker and The Self App landing page
- Contact details, social icons and a contact form UI (no backend)
- Every project card has a name, description, technologies, thumbnail image and GitHub/demo link
- Footer with name, quick links, social links and copyright
- Smooth scrolling between sections and a back-to-top button
- Subtle hover animations on buttons, nav links, cards and icons
- Responsive on desktop, laptop, tablet and mobile with no horizontal scrolling

## Project Structure

```
portfolio/
├── index.html        # the whole website (all sections)
├── style.css
├── README.md
├── images/
│   ├── favicon.svg
│   ├── profile.webp
│   ├── nodaly.jpg
│   ├── spendwise.jpg
│   ├── expense-tracker.jpg
│   └── self-app.jpg
├── screenshots/      # desktop-*.png, mobile-*.png and code-*.png
└── report/
    └── Portfolio-Report.pdf
```

## Screenshots

All screenshots are in the `screenshots/` folder. Desktop and code screenshots are real Windows captures of Chrome and VS Code (1920×1080 screen). Each desktop shot shows a complete section, with Chrome zoomed out where needed so the whole section fits; mobile shots show each complete section at 390px wide.

| Section | Desktop | Mobile |
|---|---|---|
| Home / Hero | ![Home / Hero on desktop](screenshots/desktop-home.png) | ![Home / Hero on mobile](screenshots/mobile-home.png) |
| About | ![About on desktop](screenshots/desktop-about.png) | ![About on mobile](screenshots/mobile-about.png) |
| Skills | ![Skills on desktop](screenshots/desktop-skills.png) | ![Skills on mobile](screenshots/mobile-skills.png) |
| Education | ![Education on desktop](screenshots/desktop-education.png) | ![Education on mobile](screenshots/mobile-education.png) |
| Projects | ![Projects on desktop](screenshots/desktop-projects.png) | ![Projects on mobile](screenshots/mobile-projects.png) |
| Projects: SpendWise | ![SpendWise on desktop](screenshots/desktop-projects-spendwise.png) | ![SpendWise on mobile](screenshots/mobile-projects-spendwise.png) |
| Project cards | ![Project cards on desktop](screenshots/desktop-project-cards.png) | ![Project cards on mobile](screenshots/mobile-project-cards.png) |
| Contact | ![Contact on desktop](screenshots/desktop-contact.png) | ![Contact on mobile](screenshots/mobile-contact.png) |
| Footer | ![Footer on desktop](screenshots/desktop-footer.png) | ![Footer on mobile](screenshots/mobile-footer.png) |

Extra view: [mobile menu open](screenshots/mobile-menu.png).

Code screenshots: [design tokens](screenshots/code-tokens.png), [navigation](screenshots/code-nav.png), [mobile menu CSS](screenshots/code-menu.png), [project card](screenshots/code-project.png) and [hover effect](screenshots/code-hover.png).

## Running the Website

1. Clone or download this repository.
2. Open `index.html` in any modern web browser and use the navigation bar to jump between sections.

No build step or server is required. To preview it over a local server instead, run `python -m http.server` in the project folder and open http://localhost:8000.

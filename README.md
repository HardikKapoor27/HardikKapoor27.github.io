# Hardik Kapoor | Portfolio

My personal portfolio website. It presents my projects, education, certificates and resume in a single responsive page.

I'm a B.Tech Computer Science and Engineering graduate based in Bangalore, with a PG Certificate in Advanced Computing from C-DAC Bangalore. I'm open to entry-level technical roles related to computer science.

## Features

- **Responsive layout** for phones, tablets and desktops, with a menu button on small screens
- **Light and dark mode**, which follows the device setting and can be switched with a button
- **Project galleries** with switchable screenshots that open in a larger view
- **Certificate gallery** with a larger view for each certificate
- **Resume section** with an on-page preview and PDF download
- **Quick contact** with a copy-email button and links to LinkedIn and GitHub

## Sections

| Section | Contents |
|---|---|
| Home | Introduction, photo, key highlights and project previews |
| Selected work | Three projects with screenshots, tech stacks, live demos and source code |
| About me | Background, project roles, career goal and skills |
| Education | C-DAC, B.Tech, Class XII and Class X |
| Certificates and training | Certificates, training, internships and a workshop |
| Resume | Preview and download |
| Contact | Email, LinkedIn and GitHub |

## Featured projects

### 1. AI-Powered Career Guidance System

A career guidance platform with an LLM-driven student assessment and AI-based guidance supported by mentor and live search data. Built as a C-DAC team project.

- **My role:** Team lead; worked on the machine learning part, which uses a trained XGBoost model
- **Tech stack:** React, Node.js, Express, Python, FastAPI, XGBoost, OpenRouter, Groq
- **Links:** [Live demo](https://career-guidance.ai-career-guidance.workers.dev/) · [Source code](https://github.com/CDAC-PROJECT-PGCP-AC-015/AI-POWERED-CAREER-GUIDANCE-SYSTEM)

### 2. University Management System

A full-stack system with separate dashboards for admin, faculty, student and accounts users.

- **My role:** Solo developer; handled all development, applying Spring Boot, which I also learned at C-DAC
- **Tech stack:** Java 21, Spring Boot 3, Spring Security (JWT), Spring Data JPA, MySQL, React, Vite
- **Links:** [Live demo](https://university-management-system-murex.vercel.app/) · [Source code](https://github.com/HardikKapoor27/University-Management-System)

### 3. House Price Prediction System

A web app that takes property details and shows a predicted house price. Built as a group project.

- **My role:** Team lead; worked on the machine learning part and some of the frontend
- **Tech stack:** Python, Flask, machine learning (regression)
- **Links:** [Live demo](https://hardikkapoor27.github.io/House-Price-Prediction-System/) · [Source code](https://github.com/HardikKapoor27/House-Price-Prediction-System)

## Built with

This section describes the portfolio website itself.

- HTML5
- CSS3 (Grid, Flexbox and custom properties)
- Vanilla JavaScript
- Google Fonts: Schibsted Grotesk and IBM Plex Sans

It has no framework, package installation or build step. The CSS and JavaScript are inside `index.html`.

## Project structure

```
.
├── index.html      # Page content, styles and scripts
├── favicon.svg     # Browser tab icon
├── resume.pdf      # Downloadable resume
├── img/            # Photo, project screenshots, certificates and resume preview
├── .nojekyll       # Tells GitHub Pages to skip Jekyll processing
└── README.md
```

## Run locally

Open `index.html` in a browser, or start a local server from the project folder (requires Python 3):

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy on GitHub Pages

1. Create a public repository named `HardikKapoor27.github.io`.
2. Upload all the files and the `img` folder to the top level of the repository.
3. Open **Settings > Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select the `main` branch and the `/ (root)` folder, then save.

Once deployment finishes, the site will be available at `https://hardikkapoor27.github.io/`.

## Update the site

| To change | Edit or replace |
|---|---|
| Text and links | `index.html` |
| Profile photo | `img/photo.webp` (square image, shown as a circle) |
| Resume | `resume.pdf` and its preview, `img/resume.webp` |
| Project screenshots | Files in `img/` starting with `career-`, `uni-` or `house-` |
| Certificates | Files in `img/` starting with `cert-`; add new entries in `index.html` |

Keep the same file names when replacing images or the resume. When adding or removing content, update `index.html` too.

## Contact

- **Email:** [hardik.kapoor6996@gmail.com](mailto:hardik.kapoor6996@gmail.com)
- **LinkedIn:** [hardik-kapoor-40930a209](https://www.linkedin.com/in/hardik-kapoor-40930a209)
- **GitHub:** [HardikKapoor27](https://github.com/HardikKapoor27)

---

© 2026 Hardik Kapoor

# Samuel Adelaja | Data Analytics, BI & Machine Learning Portfolio

A modern, interactive portfolio showcasing **20 data projects** across analytics, business intelligence, data science and machine learning, with case studies, verified credentials and live apps.

Built as a single static page with vanilla HTML, CSS and JavaScript. There is no framework and no build step.

> **Live site:** https://xenox36.github.io/main_portfolio/

---

## About

I turn data into clear decisions. My background is in Human Anatomy (B.Sc., FUTA Akure), and I work across SQL, Excel, Power BI, Tableau and Python, with a growing focus on machine learning and healthcare analytics. This site brings my projects, experience and credentials into one place.

## What's inside

| Section | What you'll find |
| --- | --- |
| **Hero** | A role switcher (Data Analyst, BI Analyst, Data Science, Machine Learning) that changes the headline, preview card and code snippet |
| **Work** | 20 projects with filters (Analytics, BI, Data Science, Machine Learning, Research & Others), pagination and a detail view for each |
| **Case studies** | 17 projects open with a headline plus Problem, Approach, Result and Why it matters |
| **Process** | How I approach a data project, from question to decision |
| **Experience** | Internships, job simulations and professional membership. Cards with documents open a credentials view with a description, achievements and the certificates |
| **Skills** | Toolkit grouped by field. Click a skill to filter the projects that use it |
| **Contact** | Email (copy or open), WhatsApp direct chat and LinkedIn |
| **Extras** | Interactive terminal, command menu (`Ctrl K`), light and dark theme |

## Featured projects

- **Retail Sales & Profitability Dashboard:** Power BI, 51K+ records, $12.64M in sales and $1.47M in profit
- **Quantium Retail Strategy & Analytics:** Python customer segmentation and trial-store evaluation
- **24-Hour-Ahead Electricity Demand Forecasting:** LightGBM, 2.16% MAPE, SHAP explainability
- **Heart Disease Prediction:** leakage audit (99.9% inflated vs about 81% honest), ensemble model, ROC-AUC 0.884
- **California Housing Price Prediction:** OLS regression and assumption diagnostics
- **Euro 2024 Shot Map & xG Analytics App:** Streamlit app on StatsBomb event data
- **Diabetes Risk Checker** and **Health Insurance Payment Predictor:** deployed Streamlit apps
- **Nigeria: Our Bloodiest Years:** Tableau data-storytelling project on 35 years of conflict data

Each project page links to its repository, and the Streamlit apps link to the live app.

## Tech

- HTML5, CSS3 (custom properties, glass-style theme, responsive grid) and vanilla JavaScript
- `<dialog>` elements for project and credential views
- No dependencies, bundlers or frameworks
- Optional privacy-friendly analytics (Plausible or GoatCounter)

## Project structure

```
.
├── index.html          # the whole site: markup, styles and data
├── img/                # project covers, screenshots, credential images, og-preview.png
├── certificates/       # certificate and ID PDFs linked from Experience
├── resume/             # resume PDF used by the Download CV button
└── README.md
```

## Run locally

No install needed.

1. Clone the repo:
   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   cd <your-repo>
   ```
2. Open `index.html` in a browser, or serve it locally:
   ```bash
   python3 -m http.server 8000
   ```
   then visit `http://localhost:8000`.

## Deploy with GitHub Pages

1. Push the files to your repository.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Your site will be live at `https://<your-username>.github.io/<your-repo>/`.

## Customize

All content is data inside `index.html`, so most edits need no layout changes.

| To change | Edit this |
| --- | --- |
| Name, email, location, tools | the `SITE` object |
| Hero roles | the `ROLES` array |
| Projects | the `PROJECTS` array (title, tags, blurb, highlights, images) |
| Case studies | the `CASES` and `HOOKS` objects, keyed by project `id` |
| Repo and live-app buttons | the `LINKS` object, keyed by figure number |
| Experience and credentials | the `JOBS` array |
| Skills | the `SKILLS` array |

### Before going live

- **Link previews:** the `<head>` already points to `https://xenox36.github.io/main_portfolio`. If the site moves, update the canonical, `og:url` and image URLs, and keep `img/og-preview.png` in place.
- **Resume button:** add your PDF to `resume/` and keep the filename in sync with the button's `href`.
- **Analytics (optional):** set `var ANALYTICS = { provider: "plausible", id: "yourdomain.com" }` or `{ provider: "goatcounter", id: "yourcode" }`. It is off by default, respects Do Not Track and does not run on localhost.

## Accessibility and performance

- Keyboard-friendly cards and dialogs, visible focus states and a reduced-motion setting
- Responsive from phone to desktop
- Single-file site with no external scripts, apart from the optional analytics

## Contact

- **Email:** adelajasamuel99@gmail.com
- **WhatsApp:** [+234 808 552 6159](https://wa.me/2348085526159)
- **LinkedIn:** [linkedin.com/in/adelajasamuel99](https://linkedin.com/in/adelajasamuel99)
- **GitHub:** [github.com/XeNoX36](https://github.com/XeNoX36)

---

&copy; Samuel Adelaja. Project content, certificates and images are my own work and records. Please do not reuse them without permission. The site code structure may be used as inspiration with credit.

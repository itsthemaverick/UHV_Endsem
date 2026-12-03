# UHV (VEC-232) Visual Exam-Cram Hub — SPPU 2024 Pattern

An offline-ready, zero-dependency static study site built for **Savitribai Phule Pune University (SPPU) S.E. Semester-III — Universal Human Values (`VEC-232`, 2024 Pattern)**. Designed for rapid end-semester revision, it transforms the 4-unit syllabus and SPPU question paper structure into exam-reproducible SVG diagrams, side-by-side comparison tables, memory hooks, and expandable 3M/4M/5M answer blueprints.

> **Live Site (GitHub Pages):** [https://itsthemaverick.github.io/UHV_Endsem/](https://itsthemaverick.github.io/UHV_Endsem/)

---

## Key Features

- **1-to-1 SPPU Paper Mapping (`[6582]-240`):** Every unit maps directly to its compulsory OR-question pair across the 35-mark, 2-hour paper.
- **Exam-Reproducible Inline SVGs:** Clean box-and-arrow flowcharts, hub-and-spoke diagrams, diagnostic matrices, and cycle diagrams crafted to be redrawn quickly in the answer booklet.
- **Interactive Pure-HTML Answer Blueprints:** Expandable `<details>` blocks under past-paper questions (`Q1`–`Q8`) break down mark allocation, definitions, diagrams, and real-life personal examples with zero JavaScript required.
- **Mnemonic & Last-Minute Cheat Sheet:** Quick-recall acronyms (`U-R-N-A-L`, `SVDD → SSDD → SSSS`, `D-T-E`, `T-R-A-C-G-R-G-G-L`, `R-P-F-C`) for 60-second pre-exam revision.
- **Print-Friendly Editorial Layout:** Sticky unit-themed navigation, responsive grid cards, and `@media print` rules for clean PDF export or physical handouts.

---

## SPPU Question Paper Pattern (`VEC-232`)

| Unit | Title | Teaching Hours | Exam Weightage | Question Pair | Core Topics Covered |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **Hub** | [Exam Hub & Pattern](index.html) | — | **35 Marks** | `Q1/2`, `Q3/4`, `Q5/6`, `Q7/8` | Paper breakdown SVG, 4 question archetypes, 4-step answer formula, master cheat sheet |
| **Unit I** | [Introduction to Value Education](unit1.html) | 07 Hours | **8 Marks** | `Q1 (5+3)` OR `Q2 (5+3)` | `U-R-N-A-L` guidelines, Self-Exploration flowchart, Happiness & Prosperity, `RU > R > PF`, `SVDD/SSDD/SSSS`, 4 Levels of Harmony |
| **Unit II** | [Harmony in the Human Being](unit2.html) | 07 Hours | **9 Marks** | `Q3 (5+4)` OR `Q4 (5+4)` | Self (`I`) vs. Body co-existence & attributes, Body as Instrument (`Seer / Doer / Enjoyer`), Imagination (`D-T-E`), Intention vs. Desire, `Sanyam` & `Swasthya` 6-step programme |
| **Unit III** | [Harmony in Family & Society](unit3.html) | 08 Hours | **9 Marks** | `Q5 (5+4)` OR `Q6 (5+4)` | Trust (`Intention vs. Competence` 2×2 matrix), Respect & 3 forms of Disrespect (`Over / Under / Otherwise`), 9 Feelings (`T-R-A-C-G-R-G-G-L`), Glory vs. Gratitude, 4 Goals (`R-P-F-C`) & 5 Dimensions |
| **Unit IV** | [Harmony in Nature & Professional Ethics](unit4.html) | 08 Hours | **9 Marks** | `Q7 (5+4)` OR `Q8 (5+4)` | 4 Orders of Nature cycle & master table, Existence as Co-existence (`Units in Space`), Ethical Conduct (`Values + Policy + Character`), Professional Ethics, Holistic Development & Universal Human Order |

---

## 4-Step Exam Answer Strategy

Every 4-mark and 5-mark blueprint in this kit follows a repeatable skeleton tailored to Instruction #2 of the SPPU question paper (*"Neat diagrams must be drawn wherever necessary"*):

1. **Core Definition (1–2 lines):** Exact UHV terminology (e.g., *"Respect is Right Evaluation"*, *"Human = Co-existence of Self & Body"*).
2. **Neat Diagram or Table:** Reproduce the unit's schematic flowchart, 2×2 matrix, or comparison table.
3. **4–5 Point Expansion:** Turn each node or keyword from the diagram into a bold heading with 2 concise lines.
4. **Real-Life Example + Conclusion:** Add 1–2 relatable student/family/engineering examples and connect back to Continuous Happiness & Prosperity.

---

## Repository Structure

```text
UHV_Endsem/
├── .github/
│   └── workflows/
│       └── pages.yml       # GitHub Actions workflow for GitHub Pages deployment
├── .nojekyll                # Disables Jekyll processing for pure static assets
├── index.html               # Exam Hub, VEC-232 paper pattern SVG, strategy & cheat sheet
├── unit1.html               # Unit I: Value Education, Self-Exploration & Aspirations
├── unit2.html               # Unit II: Self & Body, Imagination & Sanyam-Swasthya
├── unit3.html               # Unit III: Family Trust, Respect, 9 Feelings & Human Order
├── unit4.html               # Unit IV: 4 Orders of Nature, Co-existence & Prof. Ethics
├── nav.js                   # Lightweight progressive-enhancement mobile menu toggle
├── styles.css               # Shared editorial stylesheet, unit color themes & print rules
└── README.md                # Project documentation
```

---

## Running Locally

Because the site uses pure semantic HTML5, inline SVG, and CSS3 with zero build steps or external runtime dependencies, you can open it directly or serve it locally:

1. **Direct open:** Double-click `index.html` in any modern web browser.
2. **Local static server (optional):**
   ```bash
   python -m http.server 8080
   ```
   Then visit `http://localhost:8080`.

---

## GitHub Pages Deployment

Static deployment is automated via [`.github/workflows/pages.yml`](.github/workflows/pages.yml) on every push to `main`:

- Uploads the repository root as a GitHub Pages artifact via `actions/upload-pages-artifact@v3`.
- Deploys to the `github-pages` environment via `actions/deploy-pages@v4`.
- `.nojekyll` ensures all files are served as-is without Jekyll transformation.

---

## Authoritative References

- R.R. Gaur, R. Asthana, G.P. Bagaria — *A Foundation Course in Human Values & Professional Ethics* (3rd Ed., UHV Foundation)
- *Universal Human Values for Higher Education Monograph* (UHV Foundation)
- *AICTE NCC-IP UHV Handout 3 — Harmony in the Family & Nine Feelings*
- *AICTE Model Curriculum for Universal Human Values (UHV-II)*

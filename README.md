# Naeem Ahmed — Data Analyst & Business Analyst Portfolio

A static, multi-page, light 3D analytics portfolio built with **pure HTML5 and CSS3 (zero JavaScript, no frameworks, no build tools)**. Works directly by opening `index.html` and deploys cleanly to GitHub Pages.

## Project Structure

```text
.
├── index.html                    # Home page (Hero, About, Experience, Skills, Projects, Education, Contact)
├── styles.css                    # Complete theme, 3D animations, filters, responsive layout, popover styling
├── Naeem_Ahmed_Resume.pdf        # Downloadable resume PDF
├── Images/                       # Project dashboard screenshots (exact casing preserved for Linux/GitHub Pages)
│   ├── Excel Project1.jpg
│   ├── E_Commerce Dashboard.jpg
│   ├── Financial Analysis Dashboard.png
│   ├── Hospital Dashboard.png    # Currently withheld from display pending figure confirmation
│   ├── HR Analytics Dashboard.jpg
│   ├── IPL Analytics.jpg
│   └── Sales Performance Dashboard.jpg
├── projects/                     # 12 individual project detail pages (all marked Completed)
│   ├── crime.html                # Completed · Excel (Coral)
│   ├── hospital.html             # Completed · Power BI (Teal) — preview & figures withheld
│   ├── ipl-powerbi.html          # Completed · Power BI (Blue)
│   ├── ipl-sql.html              # Completed · SQL (Violet)
│   ├── financial.html            # Completed · Power BI (Blue)
│   ├── employee.html             # Completed · Python (Teal)
│   ├── sales-performance.html    # Completed · Power BI (Violet) — image & one-line summary only
│   ├── retail.html               # Completed · Excel + SQL (Amber)
│   ├── hr-attrition.html         # Completed · Power BI + Excel (Coral)
│   ├── ecommerce.html            # Completed · SQL + Python (Blue)
│   ├── insurance-claims.html     # Completed · SQL + Power BI (Teal)
│   └── forecasting.html          # Completed · Python (Violet)
└── README.md
```

## Key Features (Pure HTML5 + CSS3)

- **Zero JavaScript:** No `<script>` tags or inline event handlers anywhere in the site.
- **Centered Hero Layout:** Clean, airy centered hero with gradient display typography, call-to-action buttons with shine sweep, and key highlight pills.
- **Interactive Filtering:** Radio buttons + CSS `:has()` filtering across **All, Power BI, Excel, SQL, Python, Completed**.
- **Expand / Collapse Previews:** Native `<details>` / `<summary>` toggles on every project card and technical notes accordion.
- **Click-to-Enlarge Screenshots:** Native HTML5 `popover` API (`popovertarget` / `popovertargetaction="hide"`) for crisp keyboard-accessible lightboxes.
- **Progressive Enhancement:** Scroll progress bar & scroll-reveal wrapped in `@supports (animation-timeline: ...)`, `@view-transition` cross-page transitions, and full `prefers-reduced-motion` support.
- **Responsive & Accessible:** Tested for 360px, 768px, and 1440px with no horizontal overflow, skip link, semantic landmarks, visible focus rings, descriptive `alt` text, and lazy-loaded images.

## Deploy to GitHub Pages

1. Create or open a GitHub repository (for example, `naeem1105/naeem1105.github.io` or a project repo such as `portfolio`).
2. Push all files from this folder to the `main` branch, keeping `index.html`, `styles.css`, `Images/`, `projects/`, and `Naeem_Ahmed_Resume.pdf` at the repository root.
   - **Important:** Preserve the exact folder name `Images/` (capital `I`) because GitHub Pages runs on case-sensitive Linux servers.
3. In the repository on GitHub, go to **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose Branch: **`main`** and Folder: **`/ (root)`**, then click **Save**.
6. Wait 1–2 minutes for GitHub Pages to publish your live site URL.

## Missing Files, Unconfirmed Facts & Discrepancies to Review

Before sharing publicly with recruiters, review and update these items:

1. **Profile photo missing:** No portrait photo of Naeem Ahmed was found in `Images/`. The hero uses a clean centered text layout without a photo placeholder. Add a photo to `Images/` and include an `<img>` in the hero of `index.html` if desired later.
2. **No `project-files/` directory:** No `.sql`, `.py`, `.pbix`, `.xlsx`, sample output, or download files were supplied in the workspace, so code snippet and download blocks are omitted.
3. **Hospital Performance Analysis (`projects/hospital.html`):** Per your instructions, the dataset source/link, headline figures (`120.00K`, `33`, `6.85`, `822K`), admission-type percentages (`55.45%`, `31.54%`, `13.01%`), and `Images/Hospital Dashboard.png` (which displays them) are withheld until confirmed.
4. **Crime Analysis image mismatch (`projects/crime.html`):** `content.md` describes *Indian Crime Analysis – 2024* (Excel, Indian states and Union Territories), while `Images/Excel Project1.jpg` displays a crime dashboard with offender race, age-group, victim gender, and 6,638 cases (not Indian state data). Confirm whether the right screenshot should be uploaded.
5. **IPL match count mismatch (`projects/ipl-powerbi.html`):** `content.md` lists **1,169** matches (~374K runs, ~14K sixes, highest score 175), which are shown on the KPI cards, whereas `Images/IPL Analytics.jpg` displays **1,106** matches on the screenshot. Confirm which match count / season range is final.
6. **IPL SQL (`projects/ipl-sql.html`):** Techniques are listed from `content.md`, but no real `.sql` files were provided, so no SQL queries are shown.
7. **Sales Performance (`projects/sales-performance.html`):** Contains only the dashboard screenshot and a neutral one-line summary because no project write-up was included in `content.md`.
8. **GitHub URL discrepancy in `content.md`:** `content.md` listed `https://github.com/dashboard`; the site uses `https://github.com/naeem1105` as specified in your build prompt.
9. **Dataset metadata gaps:** Record counts, column counts, exact table counts, dataset sources, and repository links are omitted on pages where `content.md` had placeholders (`To be filled` / `verify` / `confirm`).
10. **Updated project status:** Retail Sales & Customer Analysis, HR Analytics & Employee Attrition (`Images/HR Analytics Dashboard.jpg`), E-Commerce Data Analysis (`Images/E_Commerce Dashboard.jpg`), Health Insurance Claims Analysis, and Business Sales Forecasting have been moved to **Completed** as requested. Written findings/KPI numbers remain omitted on pages where `content.md` did not supply verified figures.

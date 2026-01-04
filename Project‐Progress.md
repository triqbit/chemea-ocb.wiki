Below is an updated **Update-Wiki** page you can use to replace the current wiki content at `triqbit/chemea-ocb.wiki` (e.g., as `Home.md` or `Updates.md`). It reflects the current enterprise Hugo/Tailwind/Cloudflare implementation and GitHub-first workflows.[1]

***

# Chemea OCB Website – Engineering Update Wiki

_Last updated: 2026-01-04_

This wiki tracks architecture decisions, feature releases, and operational changes for the Chemea Oman Carbon Black (OCB) website and its GitHub‑centric delivery pipeline.

***

## 1. Stack and architecture

**Status: In production**

- Static site generator: **Hugo** (v0.154.1+) selected for speed, maturity, and Cloudflare Pages compatibility.[1]
- Frontend: **Tailwind CSS 4.x**, PostCSS, and minimal vanilla JS (no heavy SPA framework).[1]
- Hosting: **Cloudflare Pages**, using `hugo --minify` and `public/` as the output directory.[1]
- Structure: Multi‑page IA (Home, About, Products, Industries, Logistics, Quality, FAQ, Blog, Contact, Careers, Resources, Privacy, Terms) with semantic HTML and WCAG‑aligned components.[1]

Key principles:

- Chemea OCB is explicitly positioned as a **trading organization**, not a manufacturer.[1]
- Content and templates are optimized for Core Web Vitals (LCP, CLS, TTFB), low JS, and sustainable web performance.[1]

***

## 2. Repository layout (Hugo project)

**Status: Implemented**

Main directories and files:

- `/content`:  
  - `index.md`, `about/index.md`, `products/index.md`, `industries/index.md`, `logistics/index.md`, `quality/index.md`, `faq/index.md`, `blog/index.md`, `contact/index.md`, `careers/index.md`, `resources/index.md`, `privacy/index.md`, `terms/index.md`.[1]
  - `blog/post-1.md` … `blog/post-10.md` for long‑form articles.[1]

- `/layouts`:  
  - `default/baseof.html`, `default/list.html`, `default/single.html`, `index.html`.[1]
  - Partials: `head.html`, `header.html`, `footer.html`, `seo.html`, `breadcrumbs.html`.[1]
  - JSON‑LD partials: `jsonld/organization.html`, `jsonld/webpage.html`, `jsonld/article.html`, `jsonld/faq.html`.[1]

- `/assets`:  
  - `css/main.css` (Tailwind entrypoint + custom utilities).[1]
  - `js/main.js` (navigation, accordions, theme toggle, form validation, basic performance logging).[1]

- `/data`:  
  - `site.json` (organization profile, contact data, last‑updated timestamp).[1]
  - `navigation.json` (main/footer nav, CTAs, social/legal links).[1]
  - `i18n/en.json` (labels, RFQ fields, accessibility strings, Incoterms, industries).[1]

- `/static`:  
  - `headers` (CSP, HSTS, Referrer‑Policy, cache headers).[1]
  - `robots.txt`, `redirects`, `favicons/` (icons, `site.webmanifest`).[1]

***

## 3. GitHub workflows and governance

**Status: Enterprise-ready baseline**

### 3.1 Branching and protection

- Primary branches: `main` (production), `develop` (optional for integration).[1]
- Recommended:  
  - Protect `main` with required PR reviews, required status checks (CI jobs), and no direct pushes.  
  - Use feature branches (`feature/*`, `fix/*`, `content/*`) for all changes.[1]

### 3.2 CI/CD with GitHub Actions

Workflow: `.github/workflows/deploy.yml`.[1]

Stages (logical):

1. **Validate**  
   - Install Node dependencies with `npm ci`.  
   - Run ESLint (`npm run lintjs`) and Stylelint (`npm run lintcss`).  
   - Run accessibility tests via pa11y against local dev URLs (where configured).  

2. **Build & Test**  
   - Build CSS: `npm run cssbuild` (Tailwind, PostCSS, cssnano).  
   - Build Hugo site: `hugo --minify` with `HUGO_ENVIRONMENT=production`.  
   - Validate HTML (e.g., html-validate/htmlhint), check for critical files (index, sitemap, robots, CSS/JS).  
   - Capture build stats (total files, bundle sizes).[1]

3. **Security & Performance (optional job)**  
   - Run Trivy file-system scan over repo and upload SARIF to GitHub Security.  
   - Run `npm audit --audit-level=moderate` (non‑blocking but logged).[1]

4. **Deploy**  
   - On `main` pushes: deploy `public/` to Cloudflare Pages “production” project using Wrangler and repo secrets (`CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`).[1]
   - On PRs: deploy previews/staging and comment back with preview URL.[1]

5. **Reporting**  
   - Upload `public/` as artifact and attach a build report (sizes, file counts).  
   - Create deployment status in GitHub with link to environment URL.[1]

***

## 4. Content and SEO status

**Status: First full version complete**

- All primary pages carry SEO‑oriented front matter (title, description, keywords, canonical, lastmod).[1]
- JSON‑LD coverage: Organization, WebSite/WebPage, Article (blog), and FAQ.[1]
- Blog: 10 posts covering ASTM D8474, recovered carbon black, supply resilience, Incoterms and landed cost, N‑330 vs N‑550 selection, and Oman as a trading hub.[1]

Positioning guardrails:

- No claims of manufacturing; all specs/SDS/CoA are clearly attributed to third‑party producers.[1]
- Customers are reminded to verify suitability and regulatory compliance in their own applications.[1]

***

## 5. Roadmap (high level)

**Next recommended enhancements**

- Add **Pagefind** for static, low‑JS search across multi‑page content.[1]
- Introduce **scheduled Lighthouse/Observatory** checks via Actions with defined budgets (LCP, CLS, JS/CSS weight).[1]
- Extend **i18n** to additional languages (e.g., Arabic with RTL support) using the existing JSON scaffolding.[1]
- Add **CODEOWNERS**, Dependabot, and a formal **CHANGELOG** discipline integrated with PR templates.[1]

***

## 6. Change log (summary)

You can copy or link to the more detailed `UPDATE-WIKI.md` / `CHANGELOG.md` from the main repo, but at a high level:

- **2026‑01‑04 (v1.0.0)**: Complete Hugo + Tailwind + Cloudflare scaffold, 10 blog posts, CI/CD hardened, headers/security set, data/i18n configured.[1]
- **2026‑01‑03 (v0.5.0)**: IA, layouts, and initial content templates defined.[1]
- **2026‑01‑02 (v0.1.0)**: Tech selection (Hugo vs Astro), architecture and performance objectives agreed.[1]

***

You can paste this content into the wiki as the new `Home.md` (or `Engineering-Updates.md`) and adjust only dates or version labels as you promote future releases.

[1](https://[ppl-ai-file-upload.s3.amazonaws](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/collection_7100db38-6a14-4e5f-8386-b958ac161e9b/3a0a1319-1e01-4368-913c-ea636a22bc59/read-entire-content-from-https-qGN6SyRzQ.mFyoaxX2jCxQ.md).com/web/direct-files/collection_7100db38-6a14-4e5f-8386-b958ac161e9b/3a0a1319-1e01-4368-913c-ea636a22bc59/read-entire-content-from-https-qGN6SyRzQ.mFyoaxX2jCxQ.md)
[2](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/collection_7100db38-6a14-4e5f-8386-b958ac161e9b/72516bff-27ae-4a32-898d-4ce5f637ecc2/file-43-content-blog-post-7-md-AQ6Niu50SYy6g07q7rMwpw.md)
[3](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/collection_7100db38-6a14-4e5f-8386-b958ac161e9b/b9bfb7d9-192f-4ad0-bf7c-dcddf8871343/PhaseArea-KeyFilesExamples-Count-Status.csv)
[4](https://en.wikipedia.org/wiki/Pakistan_national_cricket_team)
[5](https://www.facebook.com/groups/1086802685037199/posts/2493044777746309/)
[6](https://en.wikipedia.org/wiki/2019_Pakistan_Super_League)
[7](https://jaipur.manipal.edu/foe/department-of-Computer-Science-Engineering.php)
[8](https://studylib.net/doc/25888415/2022-book-ictwithintelligentapplications)
[9](https://askcryp.to/latest?page=141)
[10](https://www.espncricinfo.com/cricketers/younis-khan-43652)
[11](https://repos.ecosyste.ms/hosts/GitHub/topics/pqc)
[12](https://lums.edu.pk/sites/default/files/2025-03/Alumni%20Annual%202022-2023.pdf)
[13](https://github.com/topics/ocb?l=go)
[14](https://www.youtube.com/channel/UCzlMsy46uESj-SKro7oFYJw)
[15](https://github.com/gitlabhq)
[16](https://tribit.com/pages/about)
[17](https://github.com/advantageous/qbit)
[18](https://webpages.charlotte.edu/sakella/courses/cloud/assign3/wiki-micro.txt)
[19](https://github.com/topics/ocb)
[20](https://www.reddit.com/r/netsecstudents/comments/1k993h9/deleted_by_user/)
[21](https://www.reddit.com/r/rust/comments/2to0i3/ocbaes_authenticryption_for_rust/)
[22](https://kmcallister.github.io/docs/ocb.rs/ocb/index.html)
[23](https://repos.ecosyste.ms/hosts/GitHub/topics/post-quantum-cryptography)
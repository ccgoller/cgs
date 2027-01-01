# Gordy–Goller Lab Onboarding & Technique Hub

[![Jekyll CI](https://github.com/ccgoller/cgs/actions/workflows/jekyll-docker.yml/badge.svg)](https://github.com/ccgoller/cgs/actions/workflows/jekyll-docker.yml)
[![Deploy Pages](https://github.com/ccgoller/cgs/actions/workflows/pages.yml/badge.svg)](https://github.com/ccgoller/cgs/actions/workflows/pages.yml)
[![License: CC BY 4.0](https://img.shields.io/badge/content-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![License: MIT](https://img.shields.io/badge/code-MIT-blue.svg)](LICENSE)

Onboarding and technique resources for the genetics and microbiology teaching labs of **Drs. Claire L. Gordy and Carlos C. Goller** at **NC State University**.

**Live site:** <https://ccgoller.github.io/cgs/> (the `/cgs/` path is required)

## Contents

| Area | Page |
| --- | --- |
| Safety training | `SAFETY_TRAINING_CHECKLIST.md` |
| Lab schedule & availability | `LAB_SCHEDULE.md` |
| Inventory search | `INVENTORY_SEARCH.md` |
| Common protocols | `COMMON_PROTOCOLS.md` |
| Electronic lab notebook (ELN) | `ELN_TEMPLATE.md` |
| Equipment tutorials & audio guides | `EQUIPMENT_TUTORIALS.md`, `assets/audio-guides/` |
| Glossary | `GLOSSARY.md` |
| Professional development | `PROFESSIONAL_DEVELOPMENT.md` |
| Lab maintenance | `LAB_MAINTENANCE.md` |
| Research | `research.md` |
| Contact & About | `contact.md`, `about.md` |
| Keyboard navigation | `KEYBOARD_NAVIGATION.md` |

## Repository layout

```text
.
├── *.md                 # Site pages (Jekyll front matter: nav_order, permalink)
├── index.md             # Home page
├── _layouts/            # Custom layouts (home)
├── _includes/           # Head, theme toggle, and shared includes
├── assets/              # CSS, SVGs, audio guides, and equipment placards
├── _config.yml          # Jekyll / Just the Docs configuration
├── .pa11yci.json        # Accessibility audit configuration
└── .github/workflows/   # CI (build + Pa11y) and GitHub Pages deployment
```

## Local development

Requires Ruby and Bundler.

```bash
bundle install
bundle exec jekyll serve
```

Then open <http://127.0.0.1:4000/cgs/>.

The site is built with [Jekyll](https://jekyllrb.com/) and the [Just the Docs](https://just-the-docs.com/) theme.

## Quality checks

- **CI** builds the site and audits the pages listed in `.pa11yci.json` against **WCAG 2.1 AA** using [Pa11y](https://pa11y.org/).
- **Pages deployment** also generates downloadable Markdown and PDF copies of key protocols under `/downloads/`.
- The site provides a skip link, visible focus styles, keyboard navigation, a light/dark theme toggle, and reduced-motion support.

## Contributing

Found a broken link or an error? [Open an issue](https://github.com/ccgoller/cgs/issues) or submit a pull request. Every site page includes an **Edit this page on GitHub** link.

## License

- **Educational content** is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **Site code and templates** are licensed under the [MIT License](LICENSE).

## Citation

Gordy, C. L., & Goller, C. C. (2026). *Gordy–Goller Lab Onboarding & Technique Hub: Genetics and Microbiology Teaching Labs*. Department of Biological Sciences, North Carolina State University. <https://ccgoller.github.io/cgs/>

## Contact

- Dr. Claire L. Gordy — clgordy@ncsu.edu
- Dr. Carlos C. Goller — ccgoller@ncsu.edu
- Thomas Hall 1512 & 1503, NC State University, Raleigh, NC

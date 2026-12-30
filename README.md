# RDM facile

> **EN** · Free structural calculation tools for engineering students and engineers. Pick a standard shape or type the coordinates of a cross-section, get its area, inertia and section moduli in seconds, on your phone or computer.
>
> **FR** · Outils gratuits de calcul de structures pour les étudiants et les ingénieurs. Choisissez une forme type ou saisissez les coordonnées d'une section, obtenez son aire, son inertie et ses modules en quelques secondes, sur téléphone ou ordinateur.

![Django](https://img.shields.io/badge/Django-DRF-092E20?logo=django) ![Vue](https://img.shields.io/badge/Vue_3-4FC08D?logo=vuedotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![Status](https://img.shields.io/badge/status-in_development-orange)

> **Showcase repository.** The source code is private; this page presents the product.
>
> **Dépôt vitrine.** Le code source est privé ; cette page présente le produit.

**Try it / Essayer :** [rdm-facile.pages.dev](https://rdm-facile.pages.dev) (early version / première version)

## Preview / Aperçu

![Desktop: input, section drawing and results on one screen, for an I-section](docs/screenshots/desktop-results.jpg)

| Home | Coordinates input | Results |
| :---: | :---: | :---: |
| ![Home screen: "Calculez une section en quelques gestes."](docs/screenshots/mobile-home.jpg) | ![Rectangular section entered by point coordinates, with a circular hole](docs/screenshots/mobile-coordinates.jpg) | ![Results: section drawing with centroid and principal axes, area, centroid, second moment of area](docs/screenshots/mobile-results.jpg) |

## English

### The problem
Computing the geometric properties of a cross-section (area, centroid, second moments of area, section moduli) is a daily task for civil-engineering students and engineers. It is usually done by hand or in spreadsheets: slow, error-prone, and painful for non-standard shapes with holes.

### What it does
- **Two input modes**: pick a standard shape (rectangle, T, I, rectangular or circular hollow section) and enter its dimensions, or enter the coordinates of the outline points
- **Holes supported**: polygonal holes, or circular holes (centre and diameter)
- **Live 2D drawing** of the section, with dimensions, point numbers, grid, axes and zoom
- **Results**: area, centroid, second moments of area and product of inertia, principal axes and moments, elastic and plastic section moduli, radii of gyration, and optionally the torsion constant
- **Units and export**: results in cm or mm, copied in one tap, ready to paste into a spreadsheet
- **Mobile first**, with a three-column desktop layout (input, drawing, results)
- **Free**, no account, no personal data collected

### Roadmap
1. Section properties calculator (current)
2. Load evaluation and beam calculators: reinforced concrete (EC2), timber (EC5), steel (EC3, IPE and HEA)
3. More structural tools for students and engineers

### How it is built
- **Backend**: Python, Django REST Framework, PostgreSQL; calculation engine in Python, checked against analytical reference cases
- **Frontend**: Vue 3, TypeScript, Vite, Pinia, Vue Router, TanStack Query, Tailwind CSS
- **Quality**: OpenAPI contract with generated TypeScript types, unit and component tests (pytest, Vitest, Testing Library), end-to-end tests (Playwright), continuous integration on every pull request
- **Hosting**: Cloudflare Pages (frontend), Render (API and database)
- **Process**: product requirements, user journeys and wireframes tested with students, frozen high-fidelity mockups, technical specification, then development with code review and tests

## Français

**Le problème :** calculer les caractéristiques d'une section (aire, centre de gravité, moments quadratiques, modules) se fait encore à la main ou sur tableur, ce qui est lent et source d'erreurs, surtout pour les formes non standard avec des trous.

**La solution :** deux modes de saisie (forme type : rectangle, T, I, tube rectangulaire ou circulaire ; ou coordonnées des points), prise en charge des trous polygonaux et circulaires, dessin 2D en direct, résultats immédiats en cm ou en mm (aire, centre de gravité, inerties, axes principaux, modules élastiques et plastiques, rayons de giration, inertie de torsion en option), copie en un geste vers un tableur. Pensé d'abord pour le téléphone, avec une version ordinateur sur trois colonnes. Gratuit, sans compte.

**Feuille de route :** calcul de sections (en cours), puis évaluation des charges et calculateurs de poutres en béton armé (EC2), bois (EC5) et acier (EC3).

---

Part of **CivilDev Africa** · Built by [Orlando DODAHO](https://github.com/Orney2009), civil engineer and fullstack / AI developer.

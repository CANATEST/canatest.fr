# Graph Report - .  (2026-07-19)

## Corpus Check
- Corpus is ~3,141 words - fits in a single context window. You may not need a graph.

## Summary
- 23 nodes · 31 edges · 4 communities
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 65,879 input · 0 output

## Community Hubs (Navigation)
- Page Structure & Navigation
- Company & Services Overview
- Interactive Map & Service Area
- Contact Form Flow

## God Nodes (most connected - your core abstractions)
1. `CANATEST (company)` - 5 edges
2. `Top navigation bar (<nav>)` - 5 edges
3. `Leaflet map init IIFE (#canatest-map)` - 5 edges
4. `Hero section (#accueil)` - 4 edges
5. `Intervention zone section (#zone)` - 4 edges
6. `Page footer (<footer>)` - 4 edges
7. `Scroll-reveal pattern via IntersectionObserver` - 4 edges
8. `Services section (#services)` - 3 edges
9. `Contact section (#contact)` - 3 edges
10. `handleSubmit() JS function` - 3 edges

## Surprising Connections (you probably didn't know these)
- `CANATEST (company)` --references--> `CANATEST address (19 route de Vignely, 77450 Isles-lès-Villenoy)`  [EXTRACTED]
  index.html → index.html  _Bridges community 1 → community 0_
- `CANATEST (company)` --conceptually_related_to--> `Zone d'intervention (Île-de-France, ~55km radius)`  [EXTRACTED]
  index.html → index.html  _Bridges community 1 → community 2_
- `Scroll-reveal pattern via IntersectionObserver` --references--> `Intervention zone section (#zone)`  [EXTRACTED]
  index.html → index.html  _Bridges community 2 → community 0_
- `Page footer (<footer>)` --references--> `contact@canatest.fr`  [EXTRACTED]
  index.html → index.html  _Bridges community 0 → community 3_

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Scroll-reveal animation applied across page sections** — index_intersectionobserver_reveal, index_section_services, index_section_pourquoi_nous, index_section_zone, index_section_contact [EXTRACTED 1.00]
- **CANATEST's three pôles d'expertise** — index_canatest, index_service_assainissement, index_service_controle, index_service_detection_georeferencement [EXTRACTED 1.00]
- **Contact form submission flow (mailto)** — index_theform, index_handlesubmit, index_contact_email, index_form_success [EXTRACTED 1.00]

## Communities (4 total, 0 thin omitted)

### Community 0 - "Page Structure & Navigation"
Cohesion: 0.36
Nodes (8): CANATEST address (19 route de Vignely, 77450 Isles-lès-Villenoy), Page footer (<footer>), Scroll-reveal pattern via IntersectionObserver, Top navigation bar (<nav>), Contact section (#contact), Why-CANATEST section (#pourquoi-nous), Services section (#services), toggleMenu() JS function

### Community 1 - "Company & Services Overview"
Cohesion: 0.47
Nodes (6): CANATEST (company), Google Fonts: Barlow / Barlow Condensed, Hero section (#accueil), Service Assainissement (sanitation/curage), Service Contrôle (inspection & tests de conformité), Service Détection & Géoréférencement

### Community 2 - "Interactive Map & Service Area"
Cohesion: 0.50
Nodes (5): Leaflet.js library (unpkg CDN), Leaflet map init IIFE (#canatest-map), OpenStreetMap tile layer, Intervention zone section (#zone), Zone d'intervention (Île-de-France, ~55km radius)

### Community 3 - "Contact Form Flow"
Cohesion: 0.50
Nodes (4): contact@canatest.fr, Form success message (#form-success), handleSubmit() JS function, Contact form (#theForm)

## Knowledge Gaps
- **6 isolated node(s):** `Contact form (#theForm)`, `toggleMenu() JS function`, `Form success message (#form-success)`, `Leaflet.js library (unpkg CDN)`, `OpenStreetMap tile layer` (+1 more)
  These have ≤1 connection - possible missing edges or undocumented components.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Page footer (<footer>)` connect `Page Structure & Navigation` to `Contact Form Flow`?**
  _High betweenness centrality (0.394) - this node is a cross-community bridge._
- **Why does `CANATEST (company)` connect `Company & Services Overview` to `Page Structure & Navigation`, `Interactive Map & Service Area`?**
  _High betweenness centrality (0.387) - this node is a cross-community bridge._
- **Why does `CANATEST address (19 route de Vignely, 77450 Isles-lès-Villenoy)` connect `Page Structure & Navigation` to `Company & Services Overview`, `Interactive Map & Service Area`?**
  _High betweenness centrality (0.320) - this node is a cross-community bridge._
- **What connects `Contact form (#theForm)`, `toggleMenu() JS function`, `Form success message (#form-success)` to the rest of the system?**
  _6 weakly-connected nodes found - possible documentation gaps or missing edges._
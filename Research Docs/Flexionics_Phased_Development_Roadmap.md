# Flexionics Website: Phased Development Roadmap

> **How to use this document:**  
> Work through phases sequentially. A phase only begins when all tasks in the previous phase are marked `[x]` complete. Each task references the exact document from which it gets its specification — read the linked document before starting that task to avoid hallucination.

---

## PHASE 0 — Environment & Global Foundation

**Goal:** A running Next.js skeleton with the global design system, Three.js background, and persistent Navbar/Footer baked in.  
**Why first:** Every subsequent phase builds on top of this shell. Nothing else can be coded without it.  
**⚠️ Dependencies:** None.

### Specification Documents

- `Flexionics_Implementation_Guide_Prompts_MCP.md` → Section 1 (Tech Stack Constraints), Prompt 1
- `Flexionics_Final_Strategic_Research_and_Website_Blueprint.md` → Section 0 (Global Components)
- `Claude Skills/flexionics-architect/SKILL.md` → Full document (rules for React/Next/Three)

### Tasks

- [ ] **P0-1: Project Initialization**
  - Run `npx create-next-app@latest flexionics-website --typescript --tailwind --app` to scaffold the Next.js 14 App Router project.
  - Install core dependencies: `gsap @gsap/react @react-three/fiber @react-three/drei three barba.js`.
  - Install Shadcn: `npx shadcn-ui@latest init` (use `shadcn-mcp` to verify component availability).
  - **DO NOT proceed until the dev server runs cleanly at `localhost:3000`.**

- [ ] **P0-2: Global Design Tokens (Tailwind)**
  - Extend `tailwind.config.ts` with brand colors: Midnight Blue (`#0B0F19`), Electric Teal (`#00E5FF`), Coral (`#FF6B6B`), and custom `fontFamily` for `Switzer` / `Inter`.
  - Define global CSS vars in `globals.css` for glassmorphism: `--glass-bg`, `--glass-border`, `--glass-blur`.
  - Self-host fonts using `next/font` in `layout.tsx`.
  - **Ref:** `SKILL.md` → "Fonts" and "CSS" constraints.

- [ ] **P0-3: Persistent Three.js Background Canvas**
  - Create `components/GlobalCanvas.tsx` as a `"use client"` component using `@react-three/fiber <Canvas>`.
  - Render a slow, floating particle network (200 nodes, connecting lines when within 1.5 unit radius).
  - Load it via `next/dynamic` with `ssr: false` into the root `layout.tsx` at `z-index: -1` behind all page content.
  - Add a `useMediaQuery('(max-width: 768px)')` check to reduce particles to 80 on mobile.
  - **Ref:** `SKILL.md` → "3D Context", "Mobile-First"; `SKILL.md` → Execution Protocol Step 3.

- [ ] **P0-4: Global Navbar Component**
  - Create `components/Navbar.tsx`.
  - Left: SVG Flexionics logo. Center: links (Home, Solutions, Technology, About, Careers, Resources). Right: `Contact Us` CTA button (Electric Teal background).
  - Hide on scroll-down / reveal on scroll-up using GSAP `useGSAP()` hook.
  - On mobile (< 768px): hamburger icon triggers fullscreen glassmorphism overlay menu.
  - **Ref:** `Blueprint.md` → Section 0.1. `SKILL.md` → animation rules.

- [ ] **P0-5: Global Footer Component**
  - Create `components/Footer.tsx`.
  - Content: Large CTA headline ("Ready to stabilize the grid?"), sitemap links, LinkedIn/Twitter icons, Zug office address, copyright, Privacy/Terms links.
  - CSS positioning: `position: sticky; bottom: 0; z-index: -1;` so page content slides over it on scroll ("curtain reveal").
  - **Ref:** `Blueprint.md` → Section 0.2.

- [ ] **P0-6: SEO, sitemap.xml, and robots.txt Foundation**
  - Create `app/sitemap.ts` and `app/robots.ts` using Next.js built-in route handlers.
  - Create a reusable `lib/metadata.ts` helper that generates the base metadata object.
  - Create a base branded OG image (1200×630px) and add to `public/og-image.png`.
  - **Ref:** `Blueprint.md` → Section 8.1, 8.4; `SKILL.md` → "SEO" constraint.

---

## PHASE 1 — Homepage

**Goal:** The main landing page, featuring the hero, mission, value props, and product teaser.  
**⚠️ Dependencies:** Phase 0 fully complete.

### Specification Documents

- `Blueprint.md` → Section 1 (Sections 1.1–1.5)
- `Implementation_Guide.md` → Prompts 2, 3, 4
- `SKILL.md` → Animation and MCP rules

### Tasks

- [ ] **P1-1: Interactive Video Hero (Section 1.1)**
  - Create `app/page.tsx` (Homepage).
  - Build a `<canvas>`-based GSAP ScrollTrigger frame-scrubber component: `components/HeroScrubber.tsx`.
  - Source: An AI-generated (RunwayML/Luma) 3D animation of abstract energy networks, exported as 120 sequential `.webp` frames stored in `public/hero-frames/`.
  - Scrub through frames based on `window.scrollY` position using `gsap.to({frame: 0}, {frame: 119, scrollTrigger: {...}})`.
  - Text: Tagline "Turning Compute Into Grid Intelligence." Subtext + "Explore the Platform" CTA.
  - **Ref:** `Blueprint.md` → Section 1.1.

- [ ] **P1-2: Mission Statement Scroll (Section 1.2)**
  - Build `components/MissionStatement.tsx`.
  - Use **Prompt 2** verbatim from `Implementation_Guide.md` as the coding directive.
  - Each word renders in its own `<span>`, scoped inside a `useGSAP()` container ref.
  - **Ref:** `Blueprint.md` → Section 1.2; `Implementation_Guide.md` → Prompt 2.

- [ ] **P1-3: Three Pillars Cards (Section 1.3)**
  - Build `components/ThreePillars.tsx` using Shadcn `<Card>` components.
  - Add 3D mouse-tilt perspective effect on hover using CSS `transform: perspective()` updated via `onMouseMove`.
  - Glowing Electric Teal border on hover.
  - Content: Demand Response, Energy Trading, Imbalance Management. Copy sourced from `Product_Features.md` → "Primary Service Offerings".
  - **Ref:** `Blueprint.md` → Section 1.3; `Product_Features.md` → Section "Primary Service Offerings".

- [ ] **P1-4: Dashboard Teaser (Section 1.4)**
  - Build `components/DashboardTeaser.tsx`.
  - Use **Prompt 3** verbatim from `Implementation_Guide.md`.
  - Use Shadcn `<Card>`, `<Table>`, `<Progress>` components.
  - Content draws from Iceberg and Compass feature specs in `Product_Features.md`.
  - **Ref:** `Blueprint.md` → Section 1.4; `Product_Features.md` → Sections 1 & 2.

- [ ] **P1-5: Partner Logo Marquee (Section 1.5)**
  - Build `components/Marquee.tsx`.
  - Pure CSS `animation: marquee 30s linear infinite` with `paused` state on hover.
  - **Ref:** `Blueprint.md` → Section 1.5.

- [ ] **P1-6: Homepage Metadata**
  - Export `metadata` from `app/page.tsx` using the `lib/metadata.ts` helper.
  - Title: "Flexionics | Grid Flexibility & Energy Intelligence Platform"
  - Description: "Swiss energy technology firm turning compute into grid intelligence through demand response, algorithmic trading, and real-time imbalance management."
  - **Ref:** `Blueprint.md` → Section 8.1.

---

## PHASE 2 — Technology Platform Page

**Goal:** The deepest technical page — sticky-scroll product ecosystem breakdown.  
**⚠️ Dependencies:** Phase 0, Phase 1 (reuses component patterns from P1).

### Specification Documents

- `Blueprint.md` → Section 3
- `Product_Features.md` → Full document (Iceberg, Compass, Northwatch, Polaris, Harbour)
- `Implementation_Guide.md` → Prompt 3

### Tasks

- [ ] **P2-1: Sticky-Scroll Layout Shell**
  - Create `app/technology/page.tsx`.
  - Build a two-column sticky-scroll layout: left column is sticky (3D visual panel), right column scrolls with product text blocks.
  - Use GSAP `ScrollTrigger.create()` to track scroll position and fire swap transitions on the left panel.
  - **Ref:** `Blueprint.md` → Section 3.1.

- [ ] **P2-2: Product Text Blocks (5 products)**
  - For each product (Iceberg, Compass, Northwatch, Polaris, Harbour), build a text block component with: Headline, Short Copy, Feature list (bulleted).
  - **All copy and feature bullets MUST be taken verbatim from `Product_Features.md` →** sections 1–5. Do not write new copy.

- [ ] **P2-3: 3D Morphing Product Visuals**
  - Build `components/ProductVisual.tsx` using `@react-three/fiber`.
  - Start with a single abstract 3D mesh. On product change (Iceberg → Compass etc.), morph it using GSAP `gsap.to(mesh.morphTargetInfluences, {...})`.

---

## PHASE 3 — Solutions & Services Page

**Goal:** The revenue/commercial page — audience segmentation and ROI calculator.  
**⚠️ Dependencies:** Phase 0, Phase 2 (the Bento Grid pattern from P2 is reused here).

### Specification Documents

- `Blueprint.md` → Section 2
- `Product_Features.md` → "Primary Service Offerings" & "Market Operations & Integration"
- `Implementation_Guide.md` → Prompt 4

### Tasks

- [ ] **P3-1: Audience Value Intro (Section 2.1)**
  - Create `app/solutions/page.tsx`.
  - 3 audience segments: Utilities, Data Centers, Independent Investors.
  - Subtle ambient Three.js orbs in the background (reuse global canvas or a localized one).

- [ ] **P3-2: Interactive ROI Calculator (Section 2.2)**
  - Build `components/ROICalculator.tsx`.
  - Shadcn `<Slider>` component (0–100 MW range). Numbers roll up via GSAP `gsap.to` targeting an object with a `value` property, formatted with `toLocaleString()`.
  - Estimated revenue calculation: `MW × €12,000/year` (placeholder formula — update with real data before launch).

- [ ] **P3-3: Bento Box Feature Grid (Section 2.3)**
  - Use **Prompt 4** verbatim from `Implementation_Guide.md`.
  - Content: 4 boxes — Market Participation, Sub-Second Execution, API Integration, Compliance Reporting.
  - Copy sourced from `Product_Features.md` → "Market Operations & Integration" section.
  - **Ref:** `Blueprint.md` → Section 2.3; `Product_Features.md` → Section "Market Operations".

---

## PHASE 4 — About Us Page

**Goal:** Build trust through origin story, Swiss credibility, and founder bios.  
**⚠️ Dependencies:** Phase 0. Does not require Phases 1–3.

### Specification Documents

- `Blueprint.md` → Section 4

### Tasks

- [ ] **P4-1: Swiss Heritage Section (Section 4.1)**
  - Parallax full-bleed image (Swiss Alps / Zug vista) at 50% scroll speed using GSAP ScrollTrigger `scrub: true`.
  - Text: Founding story, Zug HQ address, the mission of bridging institutional finance and digital energy assets.

- [ ] **P4-2: Founders & Team Section (Section 4.2)**
  - Portrait cards with founder names, titles, LinkedIn links.
  - On hover: black-and-white photo transitions to color + bio slides up using GSAP `gsap.to(bio, {yPercent: 0})`.
  - **⚠️ Real founder photos and bios must be provided by the user. Do not use placeholder stock images for launch.**

---

## PHASE 5 — Careers Page

**Goal:** Establish employer footprint and allow role discovery.  
**⚠️ Dependencies:** Phase 0. Independent of Phases 1–4.

### Specification Documents

- `Blueprint.md` → Section 5

### Tasks

- [ ] **P5-1: "Why Join Flexionics?" Culture Section (Section 5.1)**
  - Lifestyle/team image grid with slight parallax on each image at different rates (GSAP ScrollTrigger).

- [ ] **P5-2: Open Roles Accordion (Section 5.2)**
  - Shadcn `<Accordion>` component for each role.
  - Animate height from 0 → auto using GSAP inside `onOpenChange` callback.
  - **⚠️ Real job descriptions must be provided by the user before this page goes live.**

---

## PHASE 6 — Resources / Blog Page

**Goal:** Capture organic traffic with SEO-heavy case studies.  
**⚠️ Dependencies:** Phase 0. Independent of Phases 1–5.

### Specification Documents

- `Blueprint.md` → Section 6

### Tasks

- [ ] **P6-1: Featured Case Study (Section 6.1)**
  - Large "hero card" format for the featured article.
  - Magnetic "Read More" button: tracks cursor via `onMouseMove` and `gsap.to(button, {x: cursorX, y: cursorY})`.

- [ ] **P6-2: Article Grid (Section 6.2)**
  - CSS Grid masonry layout with filterable categories (Engineering, Market, Company).
  - Filter click: GSAP `gsap.to(item, {scale: 0, autoAlpha: 0})` for hiding, `{scale: 1, autoAlpha: 1}` for showing.
  - **⚠️ At least 3 real case study articles must be written before launch. Placeholder content is acceptable during build.**

---

## PHASE 7 — Contact Us Page

**Goal:** Convert qualified leads via an intelligent, segment-aware form.  
**⚠️ Dependencies:** Phase 0. Independent; best done after Phase 1 (reuses CTA patterns).

### Specification Documents

- `Blueprint.md` → Section 7

### Tasks

- [ ] **P7-1: Intelligent Contact Form (Section 7.1)**
  - Shadcn `<Select>` for inquiry type (Sales, Press, Careers, Partnership).
  - Shadcn `<Input>` and `<Textarea>` styled with glowing Electric Teal borders on `:focus`.
  - Success state: Submit button morphs into a checkmark (`gsap.to(button, {scale: 0})` then swap content).
  - Form submission routed via **Next.js Server Action** or **Vercel Edge Function** to prevent bot spam.

- [ ] **P7-2: Global Footprint Map (Section 7.2)**
  - Mapbox GL JS, dark-mode map style (`mapbox://styles/mapbox/dark-v11`).
  - Custom pulsing location marker as an AnimatedSVG component.
  - Map token stored in `.env.local` (`NEXT_PUBLIC_MAPBOX_TOKEN`).

---

## PHASE 8 — Page Transitions & Integration

**Goal:** Wire all pages together with seamless Barba.js transitions and a consistent feel.  
**⚠️ Dependencies:** ALL of Phases 0–7 must be complete before this phase.

### Specification Documents

- `Blueprint.md` → Section 0.3
- `Implementation_Guide.md` → Prompt 5

### Tasks

- [ ] **P8-1: Barba.js Page Transitions**
  - Use **Prompt 5** verbatim from `Implementation_Guide.md`.
  - The Three.js `<GlobalCanvas>` from Phase 0 must remain mounted throughout; Barba must only swap the page content container.
  - Test explicitly: Homepage → Solutions → Technology → About → Careers → Resources → Contact → back to Homepage.

- [ ] **P8-2: Cross-Page Component Audit**
  - Verify Navbar active state updates correctly on every page.
  - Verify Footer CTA relevance (it may need a page-specific prop).

---

## PHASE 9 — Technical Essentials & QA

**Goal:** Everything required for a professional, compliant, high-performance launch.  
**⚠️ Dependencies:** Phase 8 complete.

### Specification Documents

- `Blueprint.md` → Section 8 (entire section)
- `Implementation_Guide.md` → Prompt 6

### Tasks

- [ ] **P9-1: Custom 404 Page**
  - Build `app/not-found.tsx`.
  - Branded copy: "Signal Lost. 404 – The grid frequency you requested is not available."
  - Glitchy flatline SVG animation.
  - **Ref:** `Blueprint.md` → Section 8.2.

- [ ] **P9-2: GDPR Cookie Consent Banner**
  - Build `components/CookieBanner.tsx`.
  - "Accept All" / "Manage Preferences" with glassmorphism style.
  - Use `localStorage` to persist consent decision.
  - **Ref:** `Blueprint.md` → Section 8.3.

- [ ] **P9-3: SEO Audit (All 7 pages)**
  - Use **Prompt 6** from `Implementation_Guide.md` to ensure every `page.tsx` exports a unique `metadata` object.
  - Verify all pages have a single `<h1>` (check with browser DevTools > Elements > Ctrl+F "H1").
  - Verify all images use `next/image`.
  - **Ref:** `Blueprint.md` → Section 8.1; `Implementation_Guide.md` → Prompt 6.

- [ ] **P9-4: Performance & Lighthouse Audit**
  - Run `next build` and then `npx lighthouse http://localhost:3000 --output=html`.
  - A score of **90+ on Performance, SEO, and Accessibility** on every page is mandatory before launch.
  - Key fixes if needed: increase `priority` on LCP images, reduce Three.js particle count, split GSAP plugins.
  - **Ref:** `Blueprint.md` → Section 8.5.

- [ ] **P9-5: Cross-Browser & Mobile Manual QA**
  - Test on: Chrome (Desktop), Firefox (Desktop), Safari (Desktop), Chrome (Android), Safari (iPhone).
  - Specifically verify scroll-triggered animations fire correctly at different viewport heights.
  - Verify Three.js canvas degrades gracefully on mobile (fewer particles, no crash).
  - **Ref:** `SKILL.md` → "Mobile-First" and "3D Context" constraints; `Implementation_Plan.md` → "Manual Verification" section.

---

## Quick-Reference: Phase Dependency Map

```
Phase 0 (Foundation)
└─── Phase 1 (Homepage)
│    └─── Phase 2 (Technology)
│         └─── Phase 3 (Solutions)
│
├─── Phase 4 (About Us)   [independent after P0]
├─── Phase 5 (Careers)    [independent after P0]
├─── Phase 6 (Resources)  [independent after P0]
└─── Phase 7 (Contact)    [independent after P0]
     │
     All Phases Complete
     └─── Phase 8 (Transitions & Integration)
          └─── Phase 9 (QA & Launch)
```

> **Parallelisation Tip:** Once Phase 0 is complete, a team with multiple developers can work on Phases 2–7 in parallel, since they share no component dependencies between each other beyond the global shell.

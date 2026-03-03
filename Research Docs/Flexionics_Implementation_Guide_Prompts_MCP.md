# Flexionics: AI Implementation Guide (Prompts, Skills & MCPs)

This document provides the exact AI prompts, necessary skills, and Model Context Protocol (MCP) server integrations required to build the award-winning Flexionics website.

By feeding this document (or parts of it) into advanced AI agents, you guarantee that the underlying codebase strictly adheres to the high-performance Next.js + GSAP + Three.js architecture outlined in the strategic blueprint.

---

## 1. Required AI Agent Skills (Personas)

To execute this build, ensure your AI agent or development environment (e.g., Lovable, Google AI Studio, Cursor) is explicitly prompted to adopt the following personas and skills:

- **Next.js 14+ App Router Expert:** Advanced knowledge of Server Components vs. Client Components layout structures, especially where complex state or 3D rendering dictates client-side boundaries (`"use client"`). Must understand deep memoization to prevent canvas re-renders.
- **Creative WebGL / Three.js Developer:** Deep understanding of rendering loops, camera positioning, custom WebGL shaders, and optimizing 3D contexts inside modern React (using `@react-three/fiber` and `@react-three/drei`) to maintain a strict 60FPS.
- **GSAP Master (ScrollTrigger & Flip):** Expertise in programmatic DOM animation. The agent must precisely know how to use the `@gsap/react` `useGSAP()` lifecycle hook to prevent unmounting bugs in React strict mode.
- **Shadcn/UI & Tailwind Architect:** Utilizing minimal, accessible, copy-paste component architecture (Radix UI) combined with bespoke Tailwind layout extensions (Bento Box grids, CSS variables for exact Midnight Blue/Electric Teal branding). Must know how to configure `tailwind.config.ts` for deep animations.
- **Vercel AI & Edge Functions Specialist:** Knowledge of how to deploy Next.js optimally on Vercel, utilizing Edge computing for any potential server actions (like submitting the Contact form).

---

## 2. Recommended MCP Servers

Integrating the following Model Context Protocol (MCP) servers into your AI workflow (such as Cursor or supported cloud platforms) will drastically accelerate development and eliminate guesswork. **You must instruct your AI to utilize these specific MCPs.**

### `shadcn-mcp` (The Component Architect)

- **Why use it:** Instead of the AI hallucinating Radix primitive implementations, the Shadcn MCP allows the AI to natively read, install, and configure official Shadcn UI components directly into your codebase.
- **How to use:** Instruct the agent: _"Use the Shadcn MCP to install the Accordion, Card, and Input components, then heavily style them with our Tailwind glassmorphism variables."_

### `github-mcp` (The Boilerplate Retriever)

- **Why use it:** Section 6 of the Blueprint requires pulling Awwwards-grade GSAP/Three.js starter templates.
- **How to use:** Instruct the agent: _"Use the GitHub MCP to search for Next.js + GSAP boilerplate repositories. Analyze their `package.json` for dependency alignment before we start coding."_

### `context7` & `docfork` (The Truth Providers)

- **Why use it:** AI models often hallucinate complex API methods for Three.js, Next.js App Router, and GSAP.
- **How to use:** Before writing any animation code, instruct the agent: _"Use `context7` to read the official latest docs for `@gsap/react` and `framer-motion` to ensure you use the exact, up-to-date hooks."_

### `pencil` (The UI Generator & Validator)

- **Why use it:** The `pencil` MCP server acts as an expert design generator specifically for web applications and geometry math.
- **How to use:** When you reach the "Bento Box" UI grid phase (Section 2.3 of the blueprint), use pencil to generate `.pen` design files and validate the aesthetic geometry and whitespace before writing the raw Tailwind code.

### `Playwright` (The Animation Tester)

- **Why use it:** Scroll-triggered animations break easily across different browser heights.
- **How to use:** Deploy an MCP server connected to Playwright to have the agent write automated E2E tests that programmatically scroll down the homepage to verify the massive 3D visuals fire correctly.

### `memory` (The Brand Consistency Engine)

- **Why use it:** When building a 7-page site iteratively, the agent must maintain strict color, spacing, and motion consistency across every conversation session.
- **How to use:** Instruct the agent: _"Store and retrieve the Flexionics global design tokens (hex codes, Tailwind config keys, font families) from the `memory` MCP at the beginning of every new component session."_

---

## 3. The "Mega-Prompts" for Development

Use these prompts to initiate the development of specific complex sections.

### Prompt 1: Initializing the Tech Stack Foundation

> "You are an award-winning creative frontend architect. Initialize a new Next.js App Router project utilizing Tailwind CSS and Shadcn UI. Next, carefully install and configure Three.js (`@react-three/fiber`, `@react-three/drei`) alongside GSAP (`gsap`, `@gsap/react`). Configure the `tailwind.config.ts` to utilize our specific brand colors: Midnight Blue (`#0B0F19`) and Electric Teal (`#00E5FF`). Ensure the global layout is setup to handle a continuous background Three.js canvas across route changes safely."

### Prompt 2: Building the BBC-Style "Mission Statement" Scroll

> "Build the 'Mission Statement' section from the Flexionics blueprint across the viewport. Utilize GSAP `ScrollTrigger`. Produce massive, edge-to-edge typography where individual words fade in and transition from a muted grey to Electric Teal sequentially as they hit the center 50% of the viewport. Use the `@gsap/react` `useGSAP` hook tightly scoped to a `useRef` container to ensure React 18 strict mode doesn't break the animation on re-render."

### Prompt 3: The Iceberg/Compass Dashboard Teaser

> "Build the 'Dashboard Teaser' component. Using Shadcn UI layout paradigms, construct a highly detailed 'mock' dashboard interface representing the Flexionics 'Iceberg' telemetry app. The container must have a stark dark-mode glassmorphism styling. The trick: the dashboard elements (charts, tables, parameter cards) must start hidden and animate into their grid positions sequentially as the user scrolls into view. Build this as a standalone client component."

### Prompt 4: The Framer-Style "Bento Box" Grid

> "Create a sleek, asymmetrical Bento Box grid layout using Tailwind CSS. We need 4 total modular boxes highlighting market participation metrics. Implement a CSS-driven hover effect: when a user hovers over a specific box, gently scale it up by 1.02, add an Electric Teal outer glow, and slightly blur or dim the surrounding boxes to create a 'focus' effect. Inspiration is top-tier Framer sites like EnergyMax."

### Prompt 5: Barba.js Page Transitions

> "Implement seamless page transitions using **Barba.js** and **GSAP**. When any navigation link is clicked, a full-screen Midnight Blue (`#0B0F19`) overlay must sweep in from the bottom-left corner in under 0.4 seconds. Once complete, the new page content fades up. The Three.js background canvas must persist across the transition and never unmount. Test this by navigating from the Homepage to the Solutions page."

### Prompt 6: SEO & Semantic Foundation

> "Ensure every page meets technical SEO requirements. Each page must have: a unique, descriptive `<title>` tag, a `<meta name='description'>` under 155 characters, a single `<h1>` tag matching the page's primary heading, and proper OpenGraph tags for social sharing (especially LinkedIn, given our B2B audience). Use Next.js Metadata API to define these server-side for each route. Pages should score 90+ on Lighthouse's Accessibility and SEO audits."

---

## Conclusion

By bridging the strategic insights of the master blueprint with these explicit AI development prompts and correct MCP server usage, you can rapidly generate a bespoke, $100k-tier corporate platform.

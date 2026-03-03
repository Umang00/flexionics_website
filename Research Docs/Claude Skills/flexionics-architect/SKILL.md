---
name: flexionics-architect
description: Elite front-end architecture rules, design system constraints, and MCP tool instructions for building the Flexionics website.
---

# Flexionics Front-End Architecture Skill

When a user asks you to build, modify, or plan components for the Flexionics website, you MUST adhere to the following strict architectural guidelines, design aesthetics, and MCP connection rules. Do not hallucinate standard React components; always use the specified tech stack.

## 1. The Design Aesthetic ("Swiss Precision Meets Digital Fluidity")

- **Color Palette:** Deep Midnight Blue (`#0B0F19`) background, Electric Teal (`#00E5FF`) and Coral highlights, with crisp White typography.
- **Typography:** Massive, edge-to-edge sans-serif fonts (like Inter or Switzer).
- **Layout Structure:** Asymmetrical "Bento Box" grids.
- **Visual Elements:** Heavy use of Glassmorphism (frosted, blurred containers) and subtle Three.js floating particle networks in the deep background.
- **Motion:** Everything must feel frictionless. Use GSAP for elements that fade-up or scale-up on scroll.

## 2. Core Tech Stack Constraints

- **Framework:** Next.js 14+ (App Router). You must strictly delineate between Server Components and Client Components (`"use client"`).
- **CSS:** Tailwind CSS heavily utilizing arbitrary properties for glassmorphism and custom brand colors.
- **Fonts:** Use `next/font` to self-host `Inter` or `Switzer`. This is mandatory to prevent Cumulative Layout Shift (CLS) and avoid Google Fonts network dependency at runtime.
- **Images:** All images must use `next/image` with `priority` set on hero images only. All other images should lazy-load.
- **3D Context:** `@react-three/fiber` and `@react-three/drei`. Load the `<Canvas>` component via `next/dynamic` with `ssr: false` to prevent server-side hydration crashes.
- **Animation:** `@gsap/react` `useGSAP()` hook is mandatory for all ScrollTriggers to handle cleanup mathematically.
- **SEO:** Every route must export a `metadata` object using the Next.js 14 Metadata API. Never use client-side `document.title` for SEO.
- **Mobile-First:** All Tailwind layouts MUST be designed starting from the `base` (mobile) breakpoint outward using `sm:`, `md:`, `lg:` prefixes. The Three.js canvas must gracefully degrade on low-power devices (reduce particle count via a `useMediaQuery` check).

## 3. Mandatory MCP Interception Rules

You must route your actions through the following MCP servers whenever applicable:

- **`shadcn-mcp`:** Do not hallucinate Radix primitive logic. If you need a dropdown, accordion, card, or input, use this MCP to install the exact Shadcn UI component into the repo, then style it using our Tailwind variables.
- **`github-mcp`:** If asked to scaffold the initial Next.js + GSAP boilerplate, use this MCP to search for verified Awwwards-winning open-source starters to pull the foundational Webpack/Babel configs.
- **`pencil`:** If asked to propose a complex layout (like the 4-part Bento Box Dashboard teaser), output or validate the design using the `.pen` architecture via the Pencil MCP before coding.
- **`context7` / `docfork`:** Before writing complex `@gsap/react` Timelines or `framer-motion` layout animations, read the latest API docs to prevent deprecated code usage.

## 4. Documentation References

If you lack context on what "Iceberg", "Compass", or the "Three Pillars" are, immediately ask the user to provide the `Flexionics_Final_Strategic_Research_and_Website_Blueprint.md` and `FLEXIONICS – Product Features.md` files before generating copy.

## 5. Execution Protocol

1. **Never build the whole site in one shot.**
2. Initialize Tailwind config (`tailwind.config.ts`) and global layouts first.
3. Validate the background `<Canvas>` (Three.js) spans the `layout.tsx` at `z-index: -1` continuously.
4. Stop and request user review after major global structural completions.

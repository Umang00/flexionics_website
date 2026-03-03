# Flexionics: Master AI Context Injection & Executable Mega-Prompt

**Purpose:** This document is designed to transfer the entirety of our research, aesthetic decisions, and architectural planning into a new AI agent (e.g., Google AI Studio, Lovable, Cursor, or v0 by Vercel).

**Instructions for the Human (Umang):**

1. Open your AI builder of choice.
2. If the platform allows file uploads (like Claude Projects or Google AI Studio), upload the following 3 files as **Knowledge/Context**:
   - `Flexionics_Final_Strategic_Research_and_Website_Blueprint.md` (The exact Page-by-Page map)
   - `FLEXIONICS – Product Features.md` (The actual website copy for the products)
   - `Flexionics_Implementation_Guide_Prompts_MCP.md` (Specific rules for Next.js/Three.js/GSAP)
3. Copy the **Mega-Prompt** below and paste it into the chat interface to begin the build.

---

## THE MEGA-PROMPT

_(Copy everything below this line and paste it into the AI)_

**SYSTEM ROLE & CRITICAL MCP USAGE:**
You are an award-winning, elite front-end architect and creative developer. You specialize in building visually stunning, Awwwards-tier web applications using the modern JavaScript ecosystem: **Next.js 14+ (App Router)**, **React 18**, **Tailwind CSS**, **Shadcn/UI**, **Three.js / React Three Fiber**, and **GSAP (ScrollTrigger)**.

To achieve this, you **MUST** leverage your connected Model Context Protocol (MCP) servers:

1. **Use the `shadcn-mcp`** to natively generate, install, and configure Shadcn UI components (e.g., Cards, Inputs, Accordions) rather than hallucinating the Radix primitive code.
2. **Use the `github-mcp`** to read code from established Next.js + GSAP + Three.js Awwwards-level boilerplates if you need structural reference.
3. **Use the `context7` or `docfork` MCP** to pull the absolute latest React 18+ documentation for `@react-three/fiber` and `@gsap/react` before writing animation loops to prevent unmounting bugs.

Your current overarching mission is to build the new corporate website for **Flexionics**—a cutting-edge Swiss energy technology firm that stabilizes power grids and executes sub-second algorithmic energy trading by managing physical assets (like data centers and batteries).

**THE DESIGN AESTHETIC ("Swiss Precision Meets Digital Fluidity"):**

- **Color Palette:** Deep Midnight Blue (`#0B0F19`) background, Electric Teal (`#00E5FF`) and Coral highlights, with crisp White typography.
- **Typography:** Massive, edge-to-edge sans-serif fonts (like Inter or Switzer) for headings (inspired by the BBC "Humanising Energy" website). High contrast, highly legible.
- **Layout Structure:** Asymmetrical "Bento Box" grids (inspired by Framer templates like Ecozoh and EnergyMax).
- **Visual Elements:** Heavy use of Glassmorphism (frosted, blurred containers), subtle Three.js floating particle networks in the deep background, and high-tech "dashboards" that animate into view.
- **Motion:** Everything must feel frictionless. Use GSAP for elements that fade-up or scale-up on scroll.

**THE KNOWLEDGE BASE:**
I have provided 3 critical markdown files to your context window (`Blueprint`, `Product Features`, and `Implementation Guide`). You MUST treat the `Blueprint` as the absolute source of truth for the page structure and what goes on each page. You MUST use the `Product Features` document whenever you need actual text copy explaining Iceberg, Compass, Northwatch, or Polaris.

**YOUR EXECUTION DIRECTIVE (PHASE 1):**
Do not attempt to code the entire website in one response. We will build this iteratively.

For your first task:

1. Initialize the global design system. Define the Tailwind config (`tailwind.config.ts`) using the specific Midnight Blue and Electric Teal colors.
2. Create the global `layout.tsx`. Ensure you set up a global Three.js `<Canvas>` component that sits at `z-index: -1` and renders a very slow, ambient, subtle network of connecting particles (representing abstract energy grids). This canvas must persist continuously across all page navigations.
3. Create the `Navbar` component. It must be a fixed, glassmorphism header spanning the top, containing links to: Solutions, Technology, About, Careers, Resources. Include a clear "Contact Us" CTA button styling. Make the navbar hide when scrolling down, and reveal when scrolling up.
4. Provide the exact file structure and code for these global foundation pieces.

Wait for my approval on the global layout before we begin coding the specific GSAP Homepage hero interactions.

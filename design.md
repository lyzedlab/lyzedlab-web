# Digital Obsidian

**Version**: 1.0 (Production)
**Theme Profile**: Dark mode native, high contrast, technical precision.
**Core Aesthetic**: "Information as light traversing dark glass."

## 1. Principles

1.  **The "No-Line" Rule**: Avoid hard borders where possible. Use tonal differences in background colors (`--bg-surface`, `--bg-surface-elevated`) or soft drop-shadows to separate sections.
2.  **Typography as UI**: Use varied weights and letter-spacing to create hierarchy instead of relying on boxes or dividers.
3.  **Kinetic Readiness**: Interactive elements should feel alive before they are clicked (subtle pulses, micro-interactions on hover).
4.  **Absolute Clarity**: Despite the "cool" factor, accessibility and contrast ratios must not be compromised.

## 2. Color Palette (HSL Variables)

*Note: HSL is used to allow easy programmatic opacity shifts (e.g., `hsl(var(--primary) / 0.5)`).*

### Base Surfaces (The "Obsidian")
- **`--bg-deep`**: `230 40% 4%` (#060910) - The absolute background or "void".
- **`--bg-surface`**: `228 35% 8%` (#0D111C) - Default card or section background.
- **`--bg-surface-elevated`**: `225 30% 12%` (#151A28) - Modals, dropdowns, hovered cards.

### Accents (The "Digital Light")
- **`--primary`**: `228 100% 65%` (#4d7cff) - A vivid electric blue. Primary buttons, key text accents.
- **`--primary-glow`**: `228 100% 65% / 0.15` - Used for box-shadows to create a neon-blur effect.
- **`--primary-hover`**: `228 100% 75%`
- **`--secondary`**: `260 80% 65%` (#8a5cff) - A vibrant purple for gradients or secondary actions.
- **`--accent`**: `180 100% 50%` (#00ffff) - Cyan. Used sparingly for status dots (e.g., "System Active") or micro-highlights.

### Typography Colors
- **`--text-primary`**: `0 0% 100%` (#FFFFFF) - Headers and primary body copy.
- **`--text-secondary`**: `220 20% 70%` (#A0ABBA) - Subtitles, secondary body copy.
- **`--text-tertiary`**: `220 15% 50%` (#6D778B) - Metadata, timestamps, disabled states.

## 3. Typography Hierarchy

### Fonts
- **Sans-Serif (Primary)**: `Inter`, UI system fonts.
- **Monospace (Technical/UI details)**: `JetBrains Mono` or similar. Used for numbers, status labels, tags.

### Styles
- **Display Large**: `clamp(3rem, 6vw, 5rem)`, Bold (700), tight letter spacing (`-0.03em`).
- **Headline Medium**: `clamp(2rem, 4vw, 3rem)`, Semi-bold (600).
- **Body Large**: `1.125rem`, Line-height `1.6`, color `--text-secondary`.
- **Label Small (Mono)**: `0.8125rem`, uppercase, wide tracking (`0.05em`), color `--text-tertiary`.

## 4. Spatial System

- Base unit: `8px` (`0.5rem`).
- Spacing classes: `--sp-2` (8px), `--sp-4` (16px), `--sp-6` (24px), `--sp-8` (32px), `--sp-12` (48px), `--sp-16` (64px), `--sp-24` (96px).
- Maximum width for content: `1400px` to maintain tension on ultra-wide screens.

## 5. Components Specifications

### Buttons
- **Primary**: Pill-shaped (`border-radius: 9999px`), `--primary` background, white text. Includes a soft `--primary-glow` box-shadow. On hover: slight translateY and increased glow.
- **Secondary**: Pill-shaped, `--bg-surface-elevated` background, `--text-primary` writing. No border.
- **Tertiary (Link)**: Text only, `--primary` color. An under-stroke animates left-to-right on hover.

### Navigation / Header (Glassmorphism)
- Fixed at the top.
- Background: `hsl(var(--bg-deep) / 0.7)` with `backdrop-filter: blur(12px)`.
- Replaces a hard bottom border with a 1px solid `hsl(0 0% 100% / 0.05)`.
- The logo includes a pulsing `--primary` dot next to the text.

### Feature Cards
- **Normal State**: `--bg-surface`, soft rounded corners (`24px`). Content is vertically stacked: Icon -> Tag (optional) -> Title -> Description.
- **Hover State**: Elevates slightly (`transform`), background shifts to `--bg-surface-elevated`. A very subtle, large, heavily blurred radial gradient of `--primary-glow` reveals itself in the top right corner of the card.
- **Rule**: Absolutely no borders (`border: none`). Separation is purely tonal.

### Inputs / Forms
- Height matching buttons (`48px`).
- Background: `--bg-surface-elevated`.
- Text color: `--text-primary`.
- On Focus: Background shifts to `--bg-surface`, and a `0 0 0 2px var(--primary-glow)` ring appears.

### Status Indicators (The "Pulse")
- Small horizontal bar or dot that uses CSS keyframes to animate width/opacity, simulating "data processing" or "AI inference". Used in heroes or dashboard mockups to imply constant activity. 

---

## 6. Lyzed Lab Website Implementation Guide

This section outlines how to translate the *Digital Obsidian* language into the specific page structure of Lyzed Lab.

### A. The Hero Section
**Goal**: Establish Lyzed Lab as an *infrastructure/engine*, not just a software tool.

*   **Left Column (Copy)**:
    *   **Tag**: "[Monospace] ⬡ Inteligencia Arquitectónica"
    *   **Headline**: "Inteligencia diseñada para moverse más rápido."
    *   **Subhead**: "Lyzed Lab fusiona IA de última generación con tus datos operativos..."
    *   **CTAs**: Primary ("Solicitar Acceso") & Secondary ("Ver Cómo Funciona").
    *   **Micro-element**: A "Pulse" indicator (progress bar style) looping at the bottom, labeled "Procesamiento IA Activo".
*   **Right Column (Visual)**:
    *   Instead of a generic 3D illustration, build a CSS-only "Floating Dashboard".
    *   Use isometric/3D CSS transforms (`rotateY`, `rotateX`, `translateZ`) on overlapping `.metric-card` divs.
    *   Cards should show "Inteligencia de Ingresos: +284%" and "Decisiones / hr: 1,847".
    *   Apply a slow `float` keyframe animation so the group breathes.

### B. The "What We Build" (Features) Section
**Goal**: Communicate technical superiority without overwhelming jargon.

*   **Grid Layout**: A 3-column masonry or asymmetrical grid using the Feature Cards defined in section 5.
*   **The "Main Engine" Card**: Make the first card span 2 or 3 columns (a `.feature-card--wide`). This highlights the "Motor de Decisión Autónomo" as the core product, with standard features below it.

### C. The "How It Works" Section
**Goal**: Demystify the AI implementation process.

*   **Left Column**: A numbered list (01 to 04 in Monospace).
    1. Conecta tus Fuentes
    2. Define tus Objetivos
    3. La Inteligencia Actúa
    4. Mide e Itera
*   **Right Column**: An abstract representation of the system. A minimalist timeline or a series of dots changing from red/yellow to green as a glowing line passes through them.

### D. Social Proof (Testimonials)
**Goal**: Prove enterprise readiness.

*   Use a standard 3-card grid.
*   Avatars should not be photos, but circles with initials in monospace font, using deep blue/purple backgrounds to maintain the theme.

### E. Final Call to Action (Early Access)
**Goal**: Capture intent immediately.

*   A centered layout.
*   **Headline**: "¿Listo para construir tu ventaja competitiva?"
*   **Form**: An inline group (Email input + Submit button joined together on desktop, stacked on mobile).
*   Add a subtle neon glow (`--primary-glow`) behind the input group to draw the eye.
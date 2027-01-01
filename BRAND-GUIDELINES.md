# HybridMarket.ORG — Brand Identity Guidelines (v1.0)

**Visual Concept:** *Interlocked Monolith*  
**Positioning:** Enterprise software engineering & infrastructure studio bridging low-level systems engineering (Go, post-quantum cryptography, signed CDN delivery) with production-ready B2B web platforms.

---

## 1. The Brand Mark — Interlocked Monolith

The canonical emblem (`viewBox="0 0 64 64"`) has exact 180° rotational symmetry around `(32, 32)`:
- **Two Architectural Monolith Pillars** (`x: 13..24.5` and `x: 39.5..51`, `y: 13..51`) with matching 45° outer chamfers (`4×4` units) symbolizing systems reliability and structural precision.
- **One Ascending 45° Optical Prism Bridge** (`M26.5 32 L37.5 21 V32 L26.5 43 Z`) suspended with a crisp `2px` architectural air-gap between the monoliths — symbolizing *Hybrid* integration and upward engineering momentum.

### Clear Space & Minimum Size
- Maintain clear space equal to at least **25% of the mark height** on all four sides.
- Minimum digital size: **16×16 px** (favicon), **28×28 px** (navbar lockup).
- Never stretch, rotate, add drop shadows to the geometry, or recolor the pillars with saturated gradients.

---

## 2. Ecosystem Sub-Brand System

All live HybridMarket.ORG services share the identical Interlocked Monolith geometry and swap only the **45° optical prism bridge hue**:

| Product | Domain | Prism Accent | Hex | Gradient Stops |
|---|---|---|---|---|
| **HybridMarket.ORG** | `hybridmarket.org` | Hybrid Cobalt | `#3B82F6` | `#2563EB → #3B82F6 → #60A5FA` |
| **HybridLicenses** | `licenses.hybridmarket.org` | License Indigo | `#6366F1` | `#4F46E5 → #6366F1 → #A5B4FC` |
| **HybridDelivery** | `cdn.hybridmarket.org` | Delivery Cyan | `#0EA5E9` | `#0284C7 → #0EA5E9 → #7DD3FC` |
| **HybridTools** | `tools.hybridmarket.org` | Signal Emerald | `#10B981` | `#059669 → #10B981 → #6EE7B7` |

---

## 3. Core Color Tokens

| Role | Dark Mode | Light Mode | Usage |
|---|---|---|---|
| **Obsidian Canvas** | `#0A0B0E` | `#F8F9FB` | Primary background |
| **Slate Surface** | `#12141A` | `#FFFFFF` | Cards, panels, modals |
| **Elevated Surface** | `#191C24` | `#F0F2F6` | Hover states, code wells |
| **Border Hairline** | `#232734` | `#E2E6EE` | Structural separation |
| **Primary Foreground** | `#F3F5F8` | `#0F131A` | Headings & primary text |
| **Muted Foreground** | `#969EAE` | `#556070` | Captions, metadata |
| **Primary Accent** | `#3B82F6` | `#2563EB` | CTAs, links, active states |
| **Operational Status** | `#10B981` | `#059669` | Healthy, verified, active |

---

## 4. Typography

- **Display / Headings:** `Space Grotesk` (500, 600, 700), tight tracking (`-0.02em` to `-0.035em`)
- **Body / UI:** `Inter` (400, 500, 600)
- **Telemetry / Code / Badges:** `JetBrains Mono` (400, 500, 600)

---

## 5. Brand Kit Inventory (`brand-kit/`)

- `brand-sheet-preview.png` — Visual overview board of all marks, sub-brands & color tokens
- `logos/` — Master SVG marks (`dark`, `light`, `mono-dark`, `mono-light`) and horizontal lockups (`dark`, `light`)
- `sub-brands/` — Canonical SVG marks & dark/light horizontal lockups for `HybridLicenses`, `HybridDelivery`, and `HybridTools`
- `favicons/` — Full web & mobile icon set (`favicon.ico`, `favicon.svg`, `16px`, `32px`, `180px`, `192px`, `512px`)
- `og/` — 5 dedicated `1200×630` OpenGraph social preview cards (`og-default`, `og-products`, `og-solutions`, `og-portfolio`, `og-hire`)
- `social/` — Ready-to-upload `github-org-avatar-512x512.png`, `linkedin-cover-1584x396.png`, and `github-org-banner-1500x500.png`
- `3d-visuals/` — 4 unified 3D obsidian-and-cobalt architectural hero renders in both `.jpg` and `.webp`

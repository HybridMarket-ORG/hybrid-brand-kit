<p align="center">
  <img src="social/github-org-banner-1500x500.png" alt="HybridMarket.ORG Brand Banner" width="100%" />
</p>

<h1 align="center">HybridMarket.ORG — Official Brand Kit</h1>

<p align="center">
  Official logos, ecosystem sub-brand marks, design tokens, favicons, OpenGraph social cards, and 3D architectural visuals for <strong>HybridMarket.ORG</strong>.
</p>

<p align="center">
  <a href="https://hybridmarket.org">Website</a> ·
  <a href="BRAND-GUIDELINES.md">Brand Guidelines</a> ·
  <a href="tokens.json">Design Tokens (JSON)</a> ·
  <a href="https://tools.hybridmarket.org">HybridTools</a> ·
  <a href="https://cdn.hybridmarket.org">HybridDelivery</a>
</p>

---

## Brand Identity Overview — *Interlocked Monolith*

![HybridMarket.ORG Brand Identity System](brand-sheet-preview.png)

The **Interlocked Monolith** mark represents the core meaning of **HybridMarket.ORG**: two precision-chamfered architectural monoliths (low-level systems engineering & commercial product delivery) joined by a 45° ascending optical prism bridge.

---

## Ecosystem Sub-Brand Marks

All live HybridMarket.ORG platforms share the identical canonical geometry (`viewBox="0 0 64 64"`) with a dedicated prism accent color per product:

| Product | Domain | Mark | Lockup (Dark) | Prism Accent |
|---|---|:---:|:---:|---|
| **HybridMarket.ORG** | [hybridmarket.org](https://hybridmarket.org) | <img src="logos/hybridmarket-mark-dark.svg" width="44" alt="HybridMarket Mark" /> | <img src="logos/hybridmarket-lockup-dark.svg" width="180" alt="HybridMarket Lockup" /> | `#3B82F6` Hybrid Cobalt |
| **HybridLicenses** | `licenses.hybridmarket.org` | <img src="sub-brands/hybridlicenses-mark.svg" width="44" alt="HybridLicenses Mark" /> | <img src="sub-brands/hybridlicenses-lockup-dark.svg" width="180" alt="HybridLicenses Lockup" /> | `#6366F1` License Indigo |
| **HybridDelivery** | [cdn.hybridmarket.org](https://cdn.hybridmarket.org) | <img src="sub-brands/hybriddelivery-mark.svg" width="44" alt="HybridDelivery Mark" /> | <img src="sub-brands/hybriddelivery-lockup-dark.svg" width="180" alt="HybridDelivery Lockup" /> | `#0EA5E9` Delivery Cyan |
| **HybridTools** | [tools.hybridmarket.org](https://tools.hybridmarket.org) | <img src="sub-brands/hybridtools-mark.svg" width="44" alt="HybridTools Mark" /> | <img src="sub-brands/hybridtools-lockup-dark.svg" width="180" alt="HybridTools Lockup" /> | `#10B981` Signal Emerald |

---

## Master Logo Files (`logos/`)

| Variant | File | Recommended Use |
|---|---|---|
| Master Mark (Dark) | [`logos/hybridmarket-mark-dark.svg`](logos/hybridmarket-mark-dark.svg) | Dark UI, favicons, avatars, dark hero cards |
| Master Mark (Light) | [`logos/hybridmarket-mark-light.svg`](logos/hybridmarket-mark-light.svg) | Light UI, PDF invoices, white backgrounds |
| Monochrome White | [`logos/hybridmarket-mark-mono-light.svg`](logos/hybridmarket-mark-mono-light.svg) | Dark overlays, watermarks, laser/screen print |
| Monochrome Obsidian | [`logos/hybridmarket-mark-mono-dark.svg`](logos/hybridmarket-mark-mono-dark.svg) | Light print, legal stamps, monochrome docs |
| Horizontal Lockup (Dark) | [`logos/hybridmarket-lockup-dark.svg`](logos/hybridmarket-lockup-dark.svg) | Headers, partner slides, dark banners |
| Horizontal Lockup (Light) | [`logos/hybridmarket-lockup-light.svg`](logos/hybridmarket-lockup-light.svg) | Light headers, press releases, PDFs |

---

## Color Palette & Typography

Machine-readable tokens are available in [`tokens.json`](tokens.json).

### Core Tokens
```css
:root {
  --hm-bg: #f8f9fb;
  --hm-surface: #ffffff;
  --hm-fg: #0f131a;
  --hm-fg-muted: #556070;
  --hm-accent: #2563eb;
  --hm-status: #059669;
}

.dark {
  --hm-bg: #0a0b0e;
  --hm-surface: #12141a;
  --hm-fg: #f3f5f8;
  --hm-fg-muted: #969eae;
  --hm-accent: #3b82f6;
  --hm-status: #10b981;
}
```

### Typography
- **Display / Headings:** `Space Grotesk` (`500`, `600`, `700`)
- **UI & Body:** `Inter` (`400`, `500`, `600`)
- **Code / Telemetry:** `JetBrains Mono` (`400`, `500`, `600`)

---

## Social, OpenGraph & 3D Architectural Assets

| Directory | Contents |
|---|---|
| [`social/`](social/) | `github-org-avatar-512x512.png`, `github-org-banner-1500x500.png`, `linkedin-cover-1584x396.png` |
| [`og/`](og/) | 5 branded `1200×630` OpenGraph cards (`og-default`, `og-products`, `og-solutions`, `og-portfolio`, `og-hire`) |
| [`favicons/`](favicons/) | `favicon.ico` (16+32), `favicon.svg`, `favicon-16x16.png`, `favicon-32x32.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` |
| [`3d-visuals/`](3d-visuals/) | 4 cohesive obsidian-and-cobalt 3D architectural hero renders in both `.webp` and `.jpg` |
| [`templates/`](templates/) | Branded HTML [`email-signature.html`](templates/email-signature.html) and print-ready A4 [`b2b-proposal-onepager.html`](templates/b2b-proposal-onepager.html) |

### LinkedIn Cover Preview (`1584×396`)
![LinkedIn Cover Banner](social/linkedin-cover-1584x396.png)

### Default OpenGraph Card Preview (`1200×630`)
![OpenGraph Default Card](og/og-default.png)

---

## Usage Guidelines & License

See [`BRAND-GUIDELINES.md`](BRAND-GUIDELINES.md) for clear-space rules, minimum sizes, and prohibited modifications. Brand marks are © HybridMarket.ORG — see [`LICENSE`](LICENSE) for partner and press usage terms.

# Premium Real Estate Design System Specification
## Style Variation: Modern Luxury (Dutum & CW Lagos/Abuja Hybrid)

This design system combines the clean, high-calibre corporate aesthetic of **Dutum Group** with the sleek, high-end real estate presentation of **CW Lagos & CW Abuja**. It acts as a premium variation of the existing `styles.css`.

---

## 1. Color Palette

The color system is derived directly from the project's brand colors (with the forest green slightly toned down for enhanced luxury rendering), combining deep forest green, Prussian slate blue, champagne gold, and pure white.

| Category | CSS Token Name | Value | Purpose |
|---|---|---|---|
| **Dark Forest Green** | `--navy-deep` | `#082C22` | Deep background forest base (toned down brand green) |
| **Prussian Slate Blue**| `--navy-mid` | `#0A3F5C` | Midtone Slate Blue from project for containers |
| **Soft Slate Blue**    | `--navy-slate`| `#154D6B` | Secondary soft blue for card frames and borders |
| **Toned-Down Green**  | `--crimson` | `#0F5C4B` | Primary Forest Green for active state highlights & CTA buttons |
| **Champagne Gold**    | `--gold` | `#C5A880` | Classical luxury champagne accent highlights |
| **Neutral Dark**       | `--text-main` | `#111827` | Slate-900 off-black for body typography |
| **Neutral Muted**      | `--text-muted`| `#6B7280` | Slate-500 gray for descriptive texts |
| **White**              | `--white` | `#FFFFFF` | Canvas cards, navbar containers, and text contrast |

### Gradients
*   **Deep Hero Gradient**: `linear-gradient(135deg, #082C22 0%, #0A3F5C 100%)` (Deep Forest to Prussian Blue)
*   **Warm Card Overlay**: `linear-gradient(180deg, rgba(8, 44, 34, 0) 60%, rgba(8, 44, 34, 0.7) 100%)`

---

## 2. Typography

The system shifts headings from a purely traditional serif to a modern, geometric sans-serif for high structural clarity, while retaining serif styles as an optional typographic flourish for premium accents.

*   **Primary Sans-Serif Font Family**: `'Outfit', 'Plus Jakarta Sans', sans-serif`
*   **Secondary Classical Serif Font Family**: `'Cormorant Garamond', serif`

### Type Scale

*   **Display 1 (Hero Headlines)**: `56px` to `68px` / Line-Height: `1.15` / Weight: `800` (Ultra Bold)
*   **Heading 1 (Section Titles)**: `38px` to `46px` / Line-Height: `1.2` / Weight: `700` (Bold)
*   **Heading 2 (Card / Sub-headings)**: `24px` to `28px` / Line-Height: `1.3` / Weight: `600` (Semi-Bold)
*   **Sub-title / Taglines**: `12px` to `14px` / Letter-Spacing: `2px` / Weight: `800` (All Caps, Sans-Serif)
*   **Body (Paragraphs)**: `15px` to `16px` / Line-Height: `1.65` / Weight: `500` (Medium weight for better readability)
*   **Caption / Badges**: `11px` / Letter-Spacing: `1.5px` / Weight: `700` (All Caps)

---

## 3. UI Component Systems

### A. Buttons
1.  **Dutum-Style CTA (`.btn-dutum`)**: 
    *   *Aesthetics*: Sharp corners (`border-radius: 0`), solid forest green background, white uppercase text, high letter spacing.
    *   *Hover state*: Expands visual bounds or shifts brightness slightly.
2.  **CW-Style Pill Button (`.btn-pill`)**:
    *   *Aesthetics*: Fully rounded ends (`border-radius: 50px`), outline or solid, deep navy blue or pure white.
    *   *Hover state*: Smooth background fill transition with micro-shadow offsets.

### B. Input Capsule (`.input-capsule`)
*   *Aesthetics*: A large rounded input block (`border-radius: 50px`) combining both input field and action button inside a single visually cohesive unit.
*   *Details*: Soft border, clean white/light gray background, dark blue action button right-aligned within the frame.

### C. Cards and Grid Panels
1.  **Soft-Shadow Info Card (`.card-premium`)**:
    *   *Aesthetics*: Soft corners (`border-radius: 16px`), white background, very light border (`1px solid rgba(0,0,0,0.05)`), deep shadow on hover (`box-shadow: 0 20px 40px rgba(0, 0, 0, 0.05)`).
2.  **Glassmorphism Section (`.glass-panel`)**:
    *   *Aesthetics*: Translucent overlay (`background: rgba(255, 255, 255, 0.7)` or dark `rgba(0, 29, 51, 0.8)`), blurred backdrop (`backdrop-filter: blur(15px)`), and a hairline border.

### D. Showcase Brand Carousel (`.brand-strip`)
*   *Aesthetics*: Clean horizontal layout of white rounded-corner badges (`border-radius: 12px`) showing subsidiary brand logotypes with soft shadow states.

### E. Oversized Metric Badges (`.stat-metric`)
*   *Aesthetics*: Very large numbers (`$500M+`, `2,500+`) in thin weights (`font-weight: 300` or `400`), placed directly above a small, thick, gray uppercase label.

---

## 4. Page Layout Patterns

1.  **Split Header Block**: A grid layout where the left column houses the headline and CTA, and the right column features a complex visual collage (floating team images, metric tags, or overlapping frame structures).
2.  **Gradients as Containers**: Background layers transitioning from primary navy to active slate blue, with thin white/gold horizontal label lines to frame typography cleanly.

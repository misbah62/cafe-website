# Design System Strategy: The Artisanal Editorial

## 1. Overview & Creative North Star
The Creative North Star for this design system is **"The Digital Trattoria."** 

This system rejects the sterile, "app-like" feel of modern tech in favor of a high-end editorial experience. It is designed to feel like a boutique food journal—tactile, warm, and intentional. We move beyond the "template" look by utilizing intentional asymmetry, oversized typography scales, and a philosophy of "Tonal Layering" over structural boxing. The layout should breathe, using generous white space to evoke the flour-dusted marble of a pasta maker’s table.

---

## 2. Colors & Tonal Depth
Our palette is rooted in the earth: deep terracottas, sun-bleached creams, and charcoal shadows. We use Material Design token conventions to manage a sophisticated, layered hierarchy.

### The "No-Line" Rule
**Explicit Instruction:** Do not use 1px solid borders to section content. Traditional lines create a "grid prison" that kills the artisanal feel. Boundaries must be defined solely through:
- **Background Shifts:** Placing a `surface-container-low` section against a `background` base.
- **Tonal Transitions:** Using soft color blocks to signify the start of new content.

### Surface Hierarchy & Nesting
Treat the UI as a physical stack of fine paper. 
- **Base Layer:** `surface` (#fff8f5)
- **Secondary Sections:** `surface-container-low` (#fff1e7)
- **Interactive Cards:** `surface-container-highest` (#ffdcbe)
By nesting a higher-tier container inside a lower-tier background, you create "natural lift" without the clutter of shadows.

### The Glass & Signature Texture
- **Glassmorphism:** For floating navigation or mobile menus, use `surface` at 80% opacity with a `backdrop-blur` of 12px. This allows the warm terracotta and charcoal tones to bleed through, softening the edges of the UI.
- **Signature Gradients:** For primary CTAs or Hero sections, use a subtle radial gradient transitioning from `primary` (#8a4f2f) to `primary-container` (#eda27c). This adds "soul" and depth, preventing the flat, plastic look of standard digital buttons.

---

## 3. Typography
We use a high-contrast typographic pairing to balance tradition with modernity.

- **Display & Headlines (Noto Serif):** Our "Elegant Serif." It carries the weight of heritage. Use `display-lg` for hero statements with tight letter-spacing (-0.02em) to create an authoritative, editorial feel.
- **Body & Labels (Plus Jakarta Sans):** Our "Clean Sans-Serif." It provides a contemporary counterpoint. It must be highly legible. 
- **The Contrast Rule:** Never pair two fonts of similar scale. If a headline is `headline-lg`, the sub-header should jump down to `title-sm` to create a clear, rhythmic hierarchy that guides the eye.

---

## 4. Elevation & Depth
In this design system, depth is a feeling, not a feature.

- **The Layering Principle:** Avoid the "shadow-on-everything" trend. Use the `surface-container` tiers to create hierarchy. A `surface-container-lowest` card placed on a `surface-container-low` background creates a crisp, sophisticated lift.
- **Ambient Shadows:** When a float is required (e.g., a "Reserve a Table" modal), use a custom shadow: 
  - `box-shadow: 0 20px 40px rgba(44, 22, 1, 0.06);` 
  - The shadow color is a tinted version of `on-surface`, never pure black.
- **The "Ghost Border" Fallback:** If a container needs more definition (e.g., in high-glare environments), use the `outline-variant` token (#d8c2b9) at **15% opacity**. This creates a "whisper" of a line that defines the edge without breaking the editorial flow.

---

## 5. Components

### Buttons
- **Primary:** `primary` background, `on-primary` text. Use a `xl` (1.5rem) roundedness for a soft, inviting feel. Apply a subtle 2px inner-shadow for a "pressed into dough" tactile effect.
- **Secondary:** `surface-container-highest` background. No border.
- **Tertiary:** Text-only in `primary` color with a `label-md` weight.

### Cards & Lists
- **Rule:** Absolute prohibition of divider lines.
- **Execution:** Separate menu items using `spacing-lg` (vertical white space). For cards, use a `surface-container` shift. 
- **Images:** All images (pasta, interiors) should use `md` (0.75rem) corner radius to feel organic, never sharp.

### Input Fields
- **Style:** Minimalist. Use `surface-container-low` as the background with a `bottom-border` only, using `outline-variant` at 40%. 
- **Focus State:** Transition the bottom border to `primary` (#8a4f2f) with a 2px weight.

### Featured Menu Item (Contextual Component)
An asymmetrical layout where the pasta name (`headline-sm`) overlaps a high-quality cutout image of the dish. Use a semi-transparent `primary-container` "Glass" badge for pricing.

---

## 6. Do’s and Don’ts

### Do:
- **Do** use asymmetrical margins (e.g., 8% left, 12% right) to create a custom, high-end magazine feel.
- **Do** use large image backgrounds with the `surface-dim` overlay to create a welcoming atmosphere.
- **Do** treat "White Space" as a design element as important as the pasta photos.

### Don't:
- **Don't** use 100% opaque grey borders. It makes the site feel like a generic SaaS dashboard.
- **Don't** use "Drop Shadows" from a standard library. Only use the Ambient Shadows defined in Section 4.
- **Don't** cram content. If a section feels crowded, increase the `surface` spacing rather than adding a divider.
- **Don't** use pure black (#000000) for text. Always use `on-surface` (#2c1601) to keep the "warmth" in the reading experience.
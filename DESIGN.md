# Design System Strategy: The Academic Vanguard

## 1. Overview & Creative North Star
The Creative North Star for this design system is **"The Digital Curator."** 

We are moving away from the "template" look of standard educational portals. Instead, we are designing a high-end editorial experience that feels like a prestigious academic journal met a modern luxury brand. The aesthetic is defined by **Intellectual Air**—the use of generous white space (macro-typography) and intentional asymmetry to guide the eye. We break the rigid grid by overlapping serif display type with high-density "glass" containers, creating a sense of history (the serif) evolving into the future (the interface).

## 2. Colors
Our palette is anchored in `primary` (#000d42) and `primary_container` (#14235c), reflecting deep, scholarly authority. 

*   **The "No-Line" Rule:** We do not use 1px solid borders to section content. To separate a "Tuition" section from a "Course Outline" section, transition the background from `surface` to `surface_container_low`. Boundaries must be felt through tonal shifts, not drawn with lines.
*   **Surface Hierarchy & Nesting:** Treat the UI as physical layers of fine vellum. A `surface_container_lowest` card should sit atop a `surface_container_low` section to create a soft, natural lift. This "nested" depth replaces the need for heavy structural framing.
*   **The "Glass & Gradient" Rule:** For floating navigation or modal overlays, use a backdrop-blur (12px-20px) with a semi-transparent `surface_variant`. This ensures the deep navy of the hero sections bleeds through, softening the interface.
*   **Signature Textures:** Main CTAs should utilize a subtle linear gradient from `primary` to `primary_container` at a 135-degree angle. This adds a "visual soul" and a tactile, premium finish that flat colors cannot replicate.

## 3. Typography
The typography is a dialogue between tradition and clarity.

*   **Display & Headlines (Noto Serif):** These are our "Academic Anchors." Use `display-lg` for hero statements with tight letter-spacing (-0.02em). The serif conveys the weight of institutional heritage.
*   **Body & Labels (Inter):** These are our "Precision Tools." Inter provides a high-contrast, neutral counter-balance to the serif. Use `body-md` for standard prose to ensure maximum readability against rich backgrounds.
*   **Hierarchy as Identity:** By pairing a large `display-md` headline with a significantly smaller `label-md` uppercase sub-header (spaced at 0.1em), we create a high-fashion editorial rhythm that feels sophisticated and expensive.

## 4. Elevation & Depth
We reject the "drop shadow" defaults of the early web. Depth in this design system is achieved through **Tonal Layering**.

*   **The Layering Principle:** Stacking is our primary tool. A `surface_container_highest` element (like a search bar) should reside within a `surface_container` header. The eye perceives the shift in "paper weight" rather than a simulated light source.
*   **Ambient Shadows:** Where floating elements are required (e.g., dropdowns), use a multi-layered shadow: `0 20px 40px rgba(0, 13, 66, 0.06)`. Note the tint—we use a diluted version of our `primary` color, not grey, to mimic how light actually behaves in a room with deep blue accents.
*   **The "Ghost Border" Fallback:** If a border is required for input clarity, use the `outline_variant` at 20% opacity. It should be a suggestion of a container, never a hard cage.
*   **Glassmorphism:** Apply `surface_container_lowest` with 80% opacity and a `blur(16px)` to any element that sits over photography. This creates a "frosted glass" effect that keeps the focus on text while maintaining the "vibe" of the background imagery.

## 5. Components
All components must feel bespoke and intentional.

*   **Buttons:** 
    *   **Primary:** Gradient of `primary` to `primary_container`, `white` text, `rounded-md` (0.375rem). 
    *   **Tertiary:** No background, `primary` text, with a `primary` underline that appears on hover using a 2px offset.
*   **Input Fields:** Use `surface_container_low` as the background. No border. On focus, transition to `surface_container_highest` with a "Ghost Border" of `primary` at 20% opacity.
*   **Cards:** Forbid the use of divider lines. Separate the "Course Title" from the "Duration" using a `3` (1rem) spacing gap and a `label-sm` font for the metadata.
*   **Chips:** Use `secondary_container` for the background with `on_secondary_container` text. Keep the `rounded-full` shape to contrast against the more architectural `md` corners of the cards.
*   **Lists:** Never use dividers. Group items using `surface_container_low` for the entire list block, and use a `1.5` (0.5rem) padding-bottom on items to create separation through "breathing room."
*   **Academic Accordions:** Use a subtle background shift from `surface` to `surface_container_lowest` when expanded, rather than an outline.

## 6. Do's and Don'ts

### Do:
*   **Embrace Asymmetry:** Align a headline to the left but place the body text in a 6-column offset to create an editorial feel.
*   **Use Generous Leading:** Set the line-height for `body-lg` to at least 1.6 to ensure the text feels "breathable."
*   **Tint Your Neutrals:** Always prefer `surface_container` variants over pure `#FFFFFF` to maintain a sense of "premium paper."

### Don't:
*   **Don't Use Pure Black:** Never use `#000000`. Use `on_surface` or `primary` for high-contrast text.
*   **Don't Use 1px Dividers:** Do not "box in" the content. If the layout feels messy, add more space (`spacing-12` or `spacing-16`), don't add more lines.
*   **Don't Round Everything:** Stick to the `md` (0.375rem) for most containers. Rounding everything too heavily (like `xl`) makes the brand feel "bubbly" and tech-focused rather than academic and prestigious.
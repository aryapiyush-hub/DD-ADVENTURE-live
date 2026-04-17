# Design System Document: Grounded Opulence

## 1. Overview & Creative North Star
**The Creative North Star: "The Cinematic Manor"**
This design system moves beyond functional utility to create an immersive, editorial experience. It is rooted in the concept of "Grounded Opulence"—where the raw, earthy textures of bronze and timber meet the refined sophistication of royal purple and gold. 

To achieve a premium feel, we reject the "standard grid" in favor of intentional asymmetry and cinematic pacing. We use large-scale typography as a structural element and treat negative space not as "empty" but as a luxury "breathing room." The interface should feel like a high-end digital concierge: quiet, authoritative, and deeply tactile.

---

## 2. Colors
Our palette is a dialogue between light and shadow. We move away from the flat "web look" by using tonal depth.

### The Color Tokens
*   **Primary (Bronze):** `#f3ba9a` / `surface_tint`. Used for high-action CTAs and brand moments.
*   **Secondary (Gold):** `#d7c59e`. Used for refined accents and secondary interactions.
*   **Tertiary (Royal Purple):** `#d0c0e3`. Used as the atmospheric base for "Midnight" mode and sophisticated container layering.
*   **Neutral Surfaces:** From `#161310` (Surface) to `#383431` (Highest Container).

### Signature Color Rules
*   **The "No-Line" Rule:** 1px solid borders are prohibited for sectioning. Differentiation must be achieved through background shifts. For example, a `surface_container_low` section sitting against a `surface` background creates a soft, architectural edge that feels more "built" than "drawn."
*   **Surface Hierarchy & Nesting:** Treat the UI as physical layers. An inner card should use `surface_container_highest` if the section it sits on is `surface_container`. This "nested" depth mimics the look of high-end stationery or architectural recessed lighting.
*   **The "Glass & Gradient" Rule:** Use `surface_variant` with 60% opacity and a `20px` backdrop-blur for floating navbars or modals. CTAs should utilize a subtle linear gradient from `primary` to `primary_container` (Bronze to Deep Bronze) to give the button a "brushed metal" soul.

---

## 3. Typography
The typography is the architecture of the system. We pair the serif authority of **Newsreader** with the modernist precision of **Manrope**.

*   **Display (Newsreader):** `display-lg` (3.5rem) and `display-md` (2.75rem). Use these for hero headlines. They should be tight-kerned and feel editorial, often overlapping with images to create a "Cinematic" depth.
*   **Headline (Newsreader):** `headline-lg` (2rem) to `headline-sm` (1.5rem). Used for section titles. The serif nature conveys luxury and history.
*   **Body & Titles (Manrope):** `body-lg` (1rem) through `label-sm`. Manrope provides the functional contrast. Its geometric clarity ensures that even the most opulent layouts remain readable and modern.
*   **Hierarchy Note:** High-contrast scales are required. If a headline is `display-lg`, the subtext should be a much smaller `label-md` to emphasize the scale and "drama" of the layout.

---

## 4. Elevation & Depth
In "Grounded Opulence," depth is felt, not seen. We avoid the heavy, muddy shadows of 2010s design.

*   **The Layering Principle:** Use the Tonal Scale. To make an element "pop," do not add a shadow; instead, move it one step up the surface-container ladder (e.g., from `surface_container` to `surface_container_high`).
*   **Ambient Shadows:** If an element must float (like a FAB or a Menu), use a shadow color tinted with the `on_surface` tone. 
    *   *Values:* `Y: 8px, Blur: 24px, Spread: -4px, Opacity: 6%`.
*   **The "Ghost Border" Fallback:** If accessibility requires a stroke, use `outline_variant` at 15% opacity. It should be a suggestion of a boundary, not a hard stop.
*   **Glassmorphism:** For "Midnight" mode, use semi-transparent Royal Purple containers with backdrop blurs to allow the Bronze brand gradients to bleed through, creating a "Luminous Midnight" effect.

---

## 5. Components
Each component is a bespoke artifact within the manor.

*   **Buttons:**
    *   **Primary:** Bronze gradient, `0.25rem` (sm) corner radius. Use `on_primary` for text (Dark Brown).
    *   **Secondary:** Gold outline (`outline` token) at 40% opacity. 
*   **Cards:** Absolutely no dividers. Use `3.5rem` (Spacing 10) of vertical padding between content blocks. A card's edge is defined by the shift from `surface_container_low` to `surface_container_highest`.
*   **Inputs:** Minimalist under-line style or a very subtle `surface_container_lowest` fill. The "focus" state should be a transition of the label to `primary` (Bronze).
*   **Chips:** Use `0.75rem` (xl) roundedness to contrast with the more "architectural" squareness of buttons and cards.
*   **Cinematic Hero (Special Component):** A full-bleed container using `display-lg` typography, often with a 20% vertical offset (asymmetry) to break the grid and draw the eye.

---

## 6. Do's and Don'ts

### Do
*   **Do** embrace asymmetry. Place a small label on the far right and a large headline on the left.
*   **Do** use the Spacing Scale strictly. Luxury is defined by consistent, generous "white space" (specifically tokens `16` and `20`).
*   **Do** ensure high contrast in "Midnight" mode. Use `tertiary_fixed` (light purple) for secondary text to keep it legible against the deep background.

### Don't
*   **Don't** use 100% black or pure white. Use `surface` (Dark Charcoal) and `on_surface` (Warm Cream).
*   **Don't** use standard 1px divider lines. They clutter the visual field and break the "cinematic" immersion.
*   **Don't** use aggressive "bounce" animations. Motion should be slow, eased-out, and "heavy"—mimicking the movement of a heavy velvet curtain or a sliding stone door.
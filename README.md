# HORIZONTAL CLIP PATH // NEON CYBER SCROLL LAB

> A multi-variant GSAP experiment that blends clip-path reveals, smooth scrolling, horizontal gallery motion, and immersive cyberpunk visual storytelling.

## [SYSTEM STATUS]

- Project type: Static front-end demo set
- Runtime: Browser only (no build step required)
- Core stack: `GSAP`, `ScrollTrigger`, `Lenis`, `Flip`, `SplitType`
- Entry points: `index.html`, `index2.html`, `index3.html`

## Preview Modes

Use the in-page switcher to jump between three layouts:

1. `index.html` - Horizontal clip-path reveal with layered image choreography
2. `index2.html` - Vertical section reveal with tri-video blocks per work item
3. `index3.html` - Horizontal gallery + FLIP transition into detailed content panels

## Project Structure

```text
HorizontalClipPath/
  index.html
  index2.html
  index3.html
  css/
    index.css
    index2.css
    index3.css
    normalize.css
    normalize3.css
  js/
    index.js
    index2.js
    index3.js
    gsap.min.js
    ScrollTrigger.min.js
    lenis.min.js
    Flip.min.js
    split-type.min.js
  images/
  videos/
  fonts/
  fonts2/
```

## Architecture Overview

### 1) Variant One (`index.html` + `css/index.css` + `js/index.js`)

- Uses a sticky hero + fixed work items pattern.
- JS creates a virtual scroll timeline with injected `ghost_work-item` blocks (`300vh` each).
- Each `[data-work="item"]` is fixed and initially clipped with `clipPath: inset(0 0% 0 100%)`.
- Scroll progress drives:
- Item reveal (`clipPath`), container slide (`xPercent`), and background zoom/blur.
- Multi-image entrance from alternating off-screen positions.
- Text line movement using `[data-line]` wrappers.
- Exit transition with overlay darkening and item shift.
- Lenis is synchronized to ScrollTrigger through the GSAP ticker for smoother wheel feel.

### 2) Variant Two (`index2.html` + `css/index2.css` + `js/index2.js`)

- Similar ghost-scroll architecture, but with a different reveal language.
- Work items start with `clipPath: inset(100% 0 0% 0)`.
- Primary background image scales and blurs as the section progresses.
- Three video containers per work card animate in from left/right (`x: +/-100vw`).
- Overlay and subtle blur are applied on section handoff.
- Designed as a cinematic section stack with heavier media presence.

### 3) Variant Three (`index3.html` + `css/index3.css` + `js/index3.js`)

- Horizontal gallery experience with custom Lenis wrapper/content binding:
- `wrapper: [data-scroll="wrapper"]`
- `content: [data-scroll="content"]`
- `orientation: horizontal`
- Clicking a gallery tile:
- Captures state with `Flip.getState(...)`
- Moves the selected image into a detail panel
- Reconstructs layout via `Flip.from(...)`
- Text content is prepared with `SplitType`:
- Titles split into chars
- Supporting text split into lines
- Wrappers (`.char-wrap`, `.line-wrap`) enable clean clip/motion sequences
- Custom cursor follows pointer with `requestAnimationFrame` interpolation.
- Closing the panel reverses the animation and returns the image to the gallery.

## Styling System

- `index.css` / `index2.css`: dark, high-contrast visual direction with large display typography.
- `index3.css`: lighter base with layered grid/noise overlays and chromatic effects.
- Shared patterns include:
- fixed UI controls (`More Demos`, layout switcher)
- utility classes for line clipping wrappers
- responsive breakpoints that reshape text/video/gallery layout

## Responsive Behavior

- `css/index.css`
- Breakpoints at `767px` and `479px`
- Reflows title/text blocks and fixed utility controls for mobile safe-area spacing
- `css/index2.css`
- Breakpoint at `479px`
- Stacks text and repositions the 3 video containers into staggered vertical composition
- `css/index3.css`
- Breakpoints at `991px` and `767px`
- Moves side text panels above/below content on small screens and expands gallery tiles

## Dependencies and Their Role

- `GSAP` (`js/gsap.min.js`): timeline and tween engine
- `ScrollTrigger` (`js/ScrollTrigger.min.js`): scroll-driven animation mapping
- `Lenis` (`js/lenis.min.js`): smooth scroll integration (vertical and horizontal modes)
- `Flip` (`js/Flip.min.js`): state-based layout transitions in variant three
- `SplitType` (`js/split-type.min.js`): line/char text splitting for reveal choreography

## Run Locally

Because this is a static project, you can run it with any local server:

```bash
# Python 3
python3 -m http.server 8080
```

Then open:

- `http://localhost:8080/index.html`
- `http://localhost:8080/index2.html`
- `http://localhost:8080/index3.html`

## Customization Guide

- Swap media:
- Update assets in `images/` and `videos/`
- Keep aspect ratio expectations in mind (`16:9` blocks are used in multiple places)
- Tune scroll feel:
- Edit Lenis options (`lerp`, `wheelMultiplier`, `touchMultiplier`) in each JS entry
- Tune reveal timing:
- Adjust `start`/`end` values in ScrollTrigger configs
- Adjust style language:
- Typography and color accents are controlled directly in per-page CSS

## Implementation Notes

- Variant one and two rely on generated ghost sections for scroll distance instead of native content height.
- Variant three uses an undeclared `isOpening` flag in `js/index3.js`, which becomes an implicit global in non-strict mode. Declaring it explicitly would make state management safer.

## Credits

Designed and developed by **Csaba Farkas / Sylenia Inc.**

---

`// END OF FILE - SIGNAL STABLE`

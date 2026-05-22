# Frontend Mentor - Stats preview card component solution

This is a clean, responsive, and modern solution to the Stats preview card component challenge on Frontend Mentor.

## The challenge

The challenge was to build a stats preview card component and get it looking as close to the design as possible using HTML and CSS. The component needed to be fully responsive, handling both mobile and desktop layouts seamlessly, while matching the specific deep color palette and image blend effects.

## Links

- Solution URL: [https://github.com/veon321/Stats-preview-card-component](https://github.com/veon321/Stats-preview-card-component)
- Live Site URL: [https://veon321.github.io/Stats-preview-card-component/](https://veon321.github.io/Stats-preview-card-component/)

## Built with

- Semantic HTML5 markup (including proper `<ul>` structures for tabular data representation)
- CSS Custom Properties (Variables)
- Flexbox layout for pixel-perfect card structural alignment and responsive multi-column alignment
- Modern CSS Math Functions (`clamp()` for fluid typography, dynamic paddings, and smooth element scaling)
- Advanced CSS Blend Modes (`mix-blend-mode: multiply`) for non-destructive, professional image color overlay
- Responsive approach transitioning at a 900px breakpoint into a robust mobile-stack layout
- Google Fonts (Inter & Lexend Deca)

## Features

- **Advanced Image Colorization (Duotone Effect):** Instead of using a pre-edited fiolet image or a lazy semi-transparent color overlay, the component uses `mix-blend-mode: multiply` combined with background color and opacity. This achieves a rich, deep purple tint effect exactly like the original Figma design, while preserving full photographic contrast.
- **Fluid Typography & Adaptive Spacings:** Utilizing the power of `clamp()`, the main headline (`h1`), paragraphs, and numerical statistics scale smoothly based on the viewport width. This completely eliminates jarring, rigid text snaps between mobile and desktop form factors.
- **Perfect 50/50 Desktop Symmetry:** Left text block and right image container are strictly forced to stay at an exact 50% width breakdown using `width: 50%` and `flex-shrink: 0`, preventing long textual blocks from skewing the intentional design proportions.
- **Absolute Screen Centering:** The page wrapper forces the card layout to remain perfectly centered both vertically and horizontally across modern desktop screen heights via `height: 100vh` and Flexbox centering, gracefully falling back to a flexible scrolling viewport on mobile platforms (`height: auto`).

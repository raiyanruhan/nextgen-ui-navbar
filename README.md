# OpenAI, Apple Precision Navigation Clone

A high-fidelity, vanilla JavaScript/CSS implementation of the modern "Mega-Menu" navigation system used by OpenAI.

## Key Features

- **Intelligent Hover Logic:** Implements a debounce timer to prevent accidental menu closures during cursor travel.
- **Dynamic Height Transitions:** Uses JS `scrollHeight` to ensure smooth CSS animations regardless of content length.
- **Glassmorphism:** High-performance backdrop-blur overlay and frosted-glass aesthetics.
- **Accessibility Minded:** Includes `aria-expanded` states and Escape key support for power users.

## Technical Breakdown

- **Pure Vanilla:** No heavy libraries (No React, No Framer Motion). Just optimized HTML, CSS, and JS.
- **CSS Variables:** Easy-to-theme colors and timing speeds via `:root` variables.
- **Bezier Motion:** Custom easing for that "Apple-like" premium feel.

## How to Use

1. Copy the CSS variables from the `<style>` tag to your global stylesheet.
2. Ensure the `data-menu` attribute on your `nav-item` matches the `id` of your `dropdown-panel`.
3. The JavaScript handles the rest automatically.

## License

This is a UI Study provided for educational purposes.

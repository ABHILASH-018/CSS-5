# CSS-5
# CSS Assignment - Responsive Design Fixes for Laundry Wallah

This is my submission for the CSS responsive layout refactoring. I have rewritten the layout code and addressed the design bugs reported in the mobile views.

## What I Learned & Solved

While building and testing this page, I ran into two major bugs on small screen sizes (below `576px`) and resolved them using media queries:

### Bug 1: Navigation links cluttering mobile view
* **Problem:** On screen sizes below `576px`, the navigation links (`Home`, `Services`, `About Us`, `Contact Us`) took up too much horizontal space, wrapping awkwardly and overlapping other header content.
* **My Solution:** I added `.nav { display: none; }` inside the `576px` media query. This hides the navigation links entirely on mobile devices, keeping the top bar clean and readable.

### Bug 2: Header elements stacking vertically
* **Problem:** The original CSS was using `flex-direction: column` for the header on mobile screens. This stacked the logo, the hidden links spacing, and the username button on top of each other, making the top bar too tall and messy.
* **My Solution:** I removed the `flex-direction: column` override. By keeping the header's default horizontal row direction and using `justify-content: space-between`, the Logo remains neatly on the far left and the Username stays on the far right.

---

## Layout Breakdown by Viewport Size

Here is my styling strategy for the layout transition:

1. **Desktop View (Default)**
   * Header elements are arranged horizontally using Flexbox with space between.
   * The main Hero uses a 2-column CSS Grid (`1.15fr 0.85fr`) to align the description text and the 3D washing machine graphic side-by-side.

2. **Laptop / Large Tablet View (`max-width: 992px`)**
   * Scaled down the main heading font size from `48px` to `38px` and reduced the image size to prevent page elements from feeling squished.

3. **Small Tablet / Portrait View (`max-width: 768px`)**
   * Reduced the wrapper (`.container`) padding to `24px` to squeeze more screen real estate.
   * Decreased font and button padding slightly to keep things in proportion.

4. **Mobile View (`max-width: 576px`)**
   * Swapped the hero section grid to 1-column layout (`grid-template-columns: 1fr`) so that the text content sits comfortably above the illustration image.
   * Centered all text and CTA buttons for alignment consistency.
   * Kept the header horizontal while hiding the navbar links.

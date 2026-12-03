# Foodie – Food Delivery App (Capstone, Web Dev I Lab 5)

**Theme:** Food Delivery App  
**Tech:** HTML5 and CSS3 only (Flexbox and Grid). No JavaScript.

## Sections implemented
- **Header / Nav:** logo, internal links, Login / Sign Up buttons, "Skip to main content" link
- **Hero:** headline, tagline, "Order Now" button, slide-up keyframe animation
- **Search card:** location input and category dropdown
- **Browse by Category:** 6 category cards in a CSS Grid
- **Featured Restaurants:** 4 restaurant cards with ratings
- **Promo Offers:** 3 offer cards
- **Testimonials:** 3 customer reviews
- **Sign-up form:** labelled name and email fields with `required`
- **Footer:** links, SVG social icons, copyright

## Layout techniques
- Flexbox: header, nav, search bar, footer, offers
- CSS Grid: category list, card grids, menu + sidebar layout, contact layout
- CSS variables in `:root` for colours, fonts, spacing; rem/em/% units
- Hover effects with `transition: all 0.25s ease`

## Breakpoints
| Width | Change |
|---|---|
| ≥ 1600px | Larger root font size and wider container |
| ≤ 1024px | Restaurants 2 columns, categories 3 columns |
| ≤ 768px | Everything single column, header stacks |
| ≤ 480px | Categories 2 columns, search bar and buttons stack |

## Accessibility
Semantic tags, meaningful `alt` text, `<label>` on every field, `aria-label` on navs, visible keyboard focus, reduced-motion support.

## How to run
1. Download or clone the repository.
2. Open `index.html` in any browser.

GitHub Pages link (optional): _add your link here_

## Folder structure
```
capstone-lab5/
├── index.html
├── style.css
├── images/
├── README.md
├── screenshot-desktop.png   (add yours)
└── screenshot-mobile.png    (add yours)
```
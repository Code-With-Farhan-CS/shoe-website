# STRĪD — Premium Shoe eCommerce Website Redesign

![STRĪD Banner](https://img.shields.io/badge/STRĪD-Premium%20Footwear-ff3c00?style=for-the-badge&labelColor=0a0a0b)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Status](https://img.shields.io/badge/Status-Completed-00c853?style=for-the-badge)

> A complete transformation of an ordinary shoe eCommerce website into a **world-class, luxury-grade digital shopping experience** — designed and built with pure HTML, CSS, and Vanilla JavaScript.

---

## 📸 Preview

| Section | Description |
|---|---|
| 🦸 Hero | Full-viewport cinematic split layout with floating shoe animation |
| 🛍️ Products | 8-card grid with glassmorphic hover effects and cart interactions |
| 🖼️ Collections | Editorial magazine-style asymmetric featured banner |
| ⭐ Reviews | Auto-scrolling infinite testimonial carousel |
| 📖 About | Two-column layout with interactive thumbnail gallery |
| 📬 Newsletter | Full-width gradient CTA section |

---

## ✨ Features

### Design & Aesthetics
- **Luxury dark-mode UI** — deep charcoal blacks (`#0a0a0b`), flame-orange accent (`#ff3c00`), and warm gold highlights (`#c9a84c`)
- **Premium typography** — Bebas Neue (display) paired with Outfit (body) for high-fashion impact
- **Cinematic hero section** — floating product animation, orbital ring, radial glow, and animated grid lines
- **Editorial featured collections** — asymmetric two-column banner layout inspired by top-tier streetwear brands

### Interactions & Animations
- **Custom cursor** — glowing orange dot with a trailing ring (desktop)
- **Scroll progress bar** — gradient line tracking read progress at the top of the page
- **Scroll-reveal animations** — staggered fade-up, slide-left, and slide-right on every section
- **Product card hover effects** — shoe lifts, rotates, and glows; action buttons slide in from the right
- **Hero shoe float** — continuous CSS keyframe levitation animation
- **Auto-scrolling review carousel** — pauses on hover for readability
- **Animated intro loader** — branded splash screen with a progress bar on first load
- **Marquee announcement strip** — infinitely scrolling promotional banner

### eCommerce UI
- **Working cart system** — add-to-cart with live badge counter and toast notifications
- **Size selector** — clickable size dots per product card
- **Wishlist / Quick-view / Compare** buttons on each product card
- **Filter tabs** — All / Running / Lifestyle / Training / Limited
- **Newsletter subscription** — with client-side validation and success feedback
- **About image gallery** — clickable thumbnail switcher

### Responsiveness
- **Fully mobile-responsive** — adaptive grid layouts for all screen sizes
- **Hamburger navigation** — slide-in full-screen mobile menu
- **Fluid typography** — `clamp()` sizing scales smoothly across all breakpoints
- **Touch-friendly** — all interactive elements are appropriately sized for mobile

---

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| **HTML5** | Semantic structure, accessibility |
| **CSS3** | Custom properties, Grid, Flexbox, keyframe animations, clip-path |
| **Vanilla JavaScript** | DOM manipulation, Intersection Observer, cart logic |
| **Google Fonts** | Bebas Neue, Outfit, Playfair Display |
| **Font Awesome 6** | Icon library (CDN) |

> **Zero frameworks. Zero dependencies. Pure craft.**

---

## 📁 Project Structure

```
shoe-website-redesign/
│
├── index.html          # Main website (fully self-contained)
├── README.md           # Project documentation
│
└── image/              # All project assets
    ├── shoes.png       # Hero featured shoe
    ├── shoes1.png      # Product 1 — Air Max Velocity
    ├── shoes2.png      # Product 2 — Ultra Boost Pro
    ├── shoes3.png      # Product 3 — Street Phantom
    ├── shoes4.png      # Product 4 — Apex Runner
    ├── shoes5.png      # Product 5 — Cloud Walker X
    ├── shoes6.png      # Product 6 — Obsidian Elite
    ├── shoes7.png      # Product 7 — Terra Sport OG
    ├── shoes8.png      # Product 8 — Studio Low Core
    ├── red_shoes1.png  # Featured — Red Edition 2025
    ├── red_shoes2.png  # About gallery image
    ├── red_shoes3.png  # About gallery image
    ├── red_shoes4.png  # About gallery image
    ├── girl_dp1.jpg    # Reviewer avatar
    ├── gir_dp2.jpg     # Reviewer avatar
    ├── gir_dp3.jpg     # Reviewer avatar
    ├── man_dp1.jpg     # Reviewer avatar
    ├── man_dp2.jpg     # Reviewer avatar
    └── man_dp3.jpg     # Reviewer avatar
```

---

## 🚀 Getting Started

### Option 1 — Open directly (recommended)
```bash
# Clone the repository
git clone https://github.com/Code-With-Farhan-CS/shoe-website.git

# Navigate into the project
cd shoe-website-redesign

# Open in your browser
open index.html
```
No build step, no npm install, no server required.


## 🎨 Design System

### Color Palette
| Token | Hex | Usage |
|---|---|---|
| `--ink` | `#0a0a0b` | Primary background |
| `--ink2` | `#111114` | Section backgrounds |
| `--surface` | `#141417` | Card surfaces |
| `--card` | `#1a1a1f` | Product cards |
| `--accent` | `#ff3c00` | Primary CTA, highlights |
| `--accent2` | `#ff7a45` | Hover states |
| `--gold` | `#c9a84c` | Premium accents, serif text |
| `--white` | `#f5f4f0` | Body text |
| `--muted` | `rgba(245,244,240,.45)` | Secondary text |

### Typography
| Role | Font | Weight |
|---|---|---|
| Display / Headings | Bebas Neue | 400 |
| Body / UI | Outfit | 300–700 |
| Accent / Italic | Playfair Display | 400i, 700 |

### Breakpoints
| Name | Width | Changes |
|---|---|---|
| Desktop | > 900px | Full two-column layouts, custom cursor |
| Tablet | 600–900px | Single column, hamburger nav |
| Mobile | < 600px | 2-col product grid, stacked newsletter |
| Small | < 400px | Single column product grid |

---

## 📐 Key Sections Breakdown

### 1. Navigation Bar
Fixed header with scroll-blur effect (`backdrop-filter: blur(20px)`), brand logo, nav links with animated underlines, icon buttons, and a CTA button with a diagonal clip-path design.

### 2. Hero Section
Full-viewport split layout featuring an animated floating shoe, an orbital ring with a dot, a radial glow beneath the shoe, floating feature tags, animated statistics counter row, and a scroll indicator with an animated line.

### 3. Marquee Strip
Infinite horizontally-scrolling promotional banner using CSS `animation: marquee` with duplicated content for a seamless loop.

### 4. Product Grid
Eight product cards each containing: brand badge, badge (New / Hot / Sale), star rating, size selector dots, hover-reveal action buttons, and an add-to-cart button that triggers a toast notification.

### 5. Featured Collections
Asymmetric editorial grid — one large hero card (60% width) and two stacked smaller cards (40% width), each with parallax-style hover zoom.

### 6. About Section
Two-column layout with a thumbnail image gallery switcher, an animated accent stat card, a features grid with icon boxes, and a primary CTA button.

### 7. Review Carousel
Infinite auto-scrolling track using `animation: reviewScroll`, with edge fade masks and pause-on-hover via `animation-play-state: paused`.

### 8. Services
Three-column grid with numbered cards, icon boxes, and an animated bottom-border reveal on hover using `transform: scaleX`.

### 9. Newsletter
Two-column CTA section with client-side email validation and button state feedback (loading → success).

### 10. Footer
Four-column layout with social links, quick links, store locations, contact details, payment method badges, and legal links.

---

## 💡 What I Learned

Building this project deepened my understanding of:

- **Color psychology in eCommerce** — how dark backgrounds create perceived luxury and how orange drives urgency without aggression
- **Performance-first animation** — using `transform` and `opacity` exclusively for GPU-accelerated animations without layout reflow
- **Intersection Observer API** — for efficient scroll-triggered reveal animations without scroll event listeners
- **CSS custom properties as a design system** — single source of truth for colors, spacing, and typography
- **Clip-path for modern UI shapes** — diagonal button cuts as a signature design detail
- **Infinite carousel technique** — duplicating DOM nodes for seamless CSS-only looping
- **Mobile UX priorities** — designing touch targets, hamburger navigation, and adaptive grid systems
- **Brand identity through micro-details** — custom cursor, progress bar, and loader as signature brand moments

---

## 🔄 Before vs After

| Aspect | Before | After |
|---|---|---|
| Color scheme | Plain white / generic | Luxury dark + flame orange + gold |
| Typography | System fonts | Bebas Neue + Outfit + Playfair Display |
| Product cards | Basic image + price | Hover effects, size selector, quick-action buttons |
| Animations | None | 15+ CSS animations and transitions |
| Navigation | Static header | Scroll-blur, animated links, mobile menu |
| Hero section | Simple banner | Full-viewport cinematic split layout |
| Reviews | Static list | Auto-scrolling infinite carousel |
| Mobile | Basic responsive | Flawless adaptive design |
| Brand identity | None | Custom cursor, loader, progress bar, marquee |
| Overall feel | Template | Premium luxury eCommerce |

---

## 🗺️ Roadmap

Future enhancements planned:

- [ ] Product detail modal / quick-view lightbox
- [ ] Full cart sidebar with quantity controls
- [ ] Product filtering with animated transitions
- [ ] Dark/light mode toggle
- [ ] Search functionality with live results
- [ ] Checkout flow UI (multi-step form)
- [ ] Size guide modal
- [ ] Wishlist persistence (localStorage)
- [ ] Product image zoom on hover
- [ ] Performance audit and Core Web Vitals optimization

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 👤 Author

**Your Name**
- LinkedIn: linkedin.com/in/farhanulhassan
- GitHub: https://github.com/Code-With-Farhan-CS


---

## 🌟 Show Your Support

If you found this project helpful or inspiring, please consider giving it a **⭐ star** on GitHub — it helps others discover the project and motivates continued development!

---

<div align="center">

**Built with passion. Designed with purpose. Crafted for impact.**

*© 2025 STRĪD Redesign Project — Farhan Ul Hassan

</div>


## 🌐 Live Pages (Single-Page Application)

The website includes four distinct sections that feel like separate pages:

| Page       | URL hash      | Content                                                                 |
|------------|---------------|-------------------------------------------------------------------------|
| **Home**   | `#home`       | Hero section, philosophy cards, inspirational quote & call-to-action    |
| **About**  | `#about`      | Brand story, founder vision, practitioner team & sustainability pledge  |
| **Services**| `#services`  | Six core offerings (yoga, nutrition, meditation, coaching, etc.) + discovery call |
| **Connect**| `#contact`    | Contact form, studio address, newsletter signup & social links          |

> All navigation is handled via a sticky navbar with hash routing (`#home`, `#about`, etc.) – no page reloads, smooth transitions.

## 🎨 Design & Custom CSS (Squarespace Style)

The CSS reflects a premium wellness brand:

- **Color Palette:** Sage green (`#9bbf8f`), deep sage (`#6f8f62`), warm cream (`#fef7e8`), stone grey (`#e6dfd6`).
- **Typography:** Playfair Display (serif) for headings + Inter (sans-serif) for body – clean, readable, elegant.
- **UI Details:** Rounded cards, soft shadows, glass-morphism navbar, hover animations, and subtle fade transitions.
- **Fully Responsive:** Mobile-friendly navigation with hamburger menu, flexible grid layouts, and touch-optimized buttons.

## ✨ Features

- **Dynamic page rendering** – fast, JavaScript-powered SPA behavior.
- **Contact Form** – validation + success message (simulated submission).
- **Newsletter Signup** – email validation & feedback.
- **Internal CTAs** – buttons that navigate to other pages (e.g., “Explore offerings” links to Services).
- **Accessible & semantic HTML** – clean structure for SEO and screen readers.
- **No external dependencies** except Font Awesome icons & Google Fonts (hosted locally via CSS).

## 🛠️ How to Use

1. **Download** the `index.html` file.
2. **Open** it in any modern web browser (Chrome, Firefox, Safari, Edge).
3. **Navigate** using the top menu or internal buttons.
4. **Test the contact form** – it shows a confirmation message without actually sending an email (front-end demo).
5. **Customize** – change images, text, colors, or add real backend integration.

## 📝 Customization Tips (for Squarespace-like editing)

- **Logo/Text:** Edit the `<div class="logo">` inside the navbar.
- **Images:** The demo uses placeholder images (`placehold.co`). Replace `src` attributes with your own URLs.
- **Team Members:** Update names, roles, and profile images in the **About** page.
- **Service Prices:** Modify the `<span>` elements inside service cards.
- **Colors:** Adjust CSS custom properties in `:root` (e.g., `--sage`, `--deep-sage`).

## 📬 Contact & Form Handling

Currently, the contact form displays a success message without backend storage. To enable real submissions:

- Replace the `#contactForm` submit handler with an `fetch` API call to a form endpoint (e.g., Formspree, Netlify Forms, or a custom server).
- Add `action` and `method` attributes to the form for traditional POST.

## 🧘 Philosophy

> “Rooted in Nature. Guided by Intention.”

Sage & Co. Wellness promotes holistic harmony — blending modern wellness science with ancient rituals. This website mirrors that ethos through calming visuals, intuitive UX, and heartfelt copy.

## ✅ Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS/Android)

## 📄 License

Free to use for personal or commercial projects. Attribution is appreciated but not required.

---

🌱 *Crafted with custom CSS, inspired by Squarespace elegance.*  
🌿 *Breathe deep. Return to yourself.*
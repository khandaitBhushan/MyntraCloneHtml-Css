# Myntra Clone (HTML & CSS)

A pixel‑sharp, responsive UI clone of **Myntra** built with **HTML5** and **CSS3** (Flexbox & Grid). This project focuses on front‑end layout, typography, and component styling to practice production‑like e‑commerce UI patterns.

><a href = "https://khandaitbhushan.github.io/MyntraCloneHtml-Css/"> Live Demo</a> 
> 
><a href="https://github.com/khandaitBhushan/MyntraCloneHtml-Css"> Repository</a>

---

## ✨ Features

* **Responsive header & navigation** with logo, search bar (UI), and action icons (profile, wishlist, bag)
* **Mega menu / category bar** for Men, Women, Kids, Home & Living, Beauty
* **Hero banners & carousels (static)** for current offers and campaigns
* **Product grid cards** with image, brand, title, price, and discount badge
* **Deal & collection sections** (trending, bestsellers, categories)
* **Footer** with support links, policies, social icons, app badges
* **Reusable utility classes** for spacing and layout
* **Responsive layout** across mobile, tablet, and desktop

> **Note:** This is a UI clone for learning purposes (no backend, no real checkout, no payments). Search/cart/profile are **static**.

---

## 🧰 Tech Stack

* **HTML5**: semantic structure, accessible markup
* **CSS3**: Flexbox, Grid, custom variables (if used)
* **Fonts/Icons**: Google Fonts & icon set (e.g., Material/Font Awesome) if included
* **Tooling**: Plain HTML/CSS (no frameworks); can be opened directly in a browser

---

## 🚀 Getting Started

### 1) Clone the repo

```bash
git clone https://github.com/khandaitBhushan/MyntraCloneHtml-Css.git
cd MyntraCloneHtml-Css
```

### 2) Open in your browser

Just open `index.html` in any modern browser:

* Double‑click `index.html`, **or**
* Use VS Code Live Server extension

### 3) Optional: Serve locally (Live Server)

* Install VS Code extension **Live Server**
* Right‑click `index.html` → **Open with Live Server**

---

## 📁 Suggested Folder Structure

> *Adjust paths if your repo differs.*

```
MyntraCloneHtml-Css/
├─ index.html
├─ pages/                # other static pages if any
├─ css/
│  ├─ style.css
│  └─ utils.css          # variables, resets, helpers (optional)
├─ assets/
│  ├─ images/
│  └─ icons/
└─ README.md
```

---

## 📸 Screenshots

> Add screenshots to showcase the UI. Example placeholders:

**Home (Desktop)**
`assets/images/screenshots/home-desktop.png`

**Home (Mobile)**
`assets/images/screenshots/home-mobile.png`

**Product Grid**
`assets/images/screenshots/products-grid.png`

You can embed them like:

```markdown
![Home — Desktop](assets/images/screenshots/home-desktop.png)
![Home — Mobile](assets/images/screenshots/home-mobile.png)
![Product Grid](assets/images/screenshots/products-grid.png)
```

---

## 🧭 Pages & Sections

* `index.html`: header/nav, hero banner, category tiles, product grid, footer
* Optional pages (if present):

  * `pages/products.html`: product listing
  * `pages/product.html`: product details (static)
  * `pages/wishlist.html`, `pages/bag.html`: UI only

---

## 🧑‍🎨 Design Notes

* **Typography**: Use consistent font scale (e.g., 12/14/16/20/24/32px)
* **Spacing**: 4/8px rhythm; utilities like `.p-8`, `.mt-16` (if using)
* **Color tokens**: define CSS variables for brand colors & neutrals
* **Grid**: 2–6 columns responsive grid for product cards
* **States**: hover/focus styles on cards, buttons, links

---

## ✅ Quality Checklist

* [ ] Mobile‑first, responsive across breakpoints
* [ ] Semantic HTML (`header`, `nav`, `main`, `section`, `footer`)
* [ ] Images optimized (proper sizes, `loading="lazy"` where suitable)
* [ ] Consistent spacing and typography scale
* [ ] Accessible labels for icons & search input
* [ ] No console errors, valid HTML/CSS

---

## 🛣️ Roadmap / Ideas

* Add **carousel** behavior with a little JS (optional)
* Create **product details** template and **wishlist/bag** mock pages
* Add **filters** UI and **sorting** controls on listing page
* Add CSS **dark mode** toggle using prefers‑color‑scheme
* Improve **accessibility** (tab order, ARIA labels)

---

## 🤝 Contributing

Contributions are welcome:

1. Fork the repo
2. Create a feature branch: `git checkout -b feat/awesome-ui`
3. Commit your changes: `git commit -m "feat: add awesome ui"`
4. Push the branch: `git push origin feat/awesome-ui`
5. Open a Pull Request

---

## 📝 License

This project is for educational purposes. 

```
 Copyright (c) 2025 Bhushan Khandait
```

---

## 👤 Author

**Bhushan Khandait**

* Live Demo: [https://khandaitbhushan.github.io/MyntraCloneHtml-Css/](https://khandaitbhushan.github.io/MyntraCloneHtml-Css/)
* GitHub: [https://github.com/khandaitBhushan](https://github.com/khandaitBhushan)

---

### ⭐ If you find this helpful

Give the repo a star — it motivates further improvements!

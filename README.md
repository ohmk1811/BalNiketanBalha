# Bal Niketan Balha, Supaul — Website

A clean, light-themed, fully static website for **Bal Niketan Balha** (Ward No. 09, Balha, Supaul) — built with plain HTML, CSS and a tiny bit of JavaScript. Perfect for free hosting on **GitHub Pages**.

---

## 1. What's inside

```
website/
├── index.html         # Home
├── about.html         # About the school + Trust + Santosh Kumar Jha
├── academics.html     # Stages, subjects, activities
├── admissions.html    # Admission process + Fee Structure (accordion per class)
├── gallery.html       # Gallery placeholders (Campus, Assembly, Students, Teachers)
├── contact.html       # Contact details + enquiry form + map placeholder
├── css/styles.css     # Single stylesheet (forest green + cream + warm gold)
├── js/script.js       # Mobile menu, accordion, fade-in, form acknowledgement
└── assets/images/     # Drop your photos here
```

## 2. Theme

- **Forest green** `#1f3d2b` (primary)  
- **Cream** `#faf6ec` (background)  
- **Warm gold** `#c9a24e` (accent)  
- Fonts: **Fraunces** (serif headings) + **Manrope** (body) — loaded from Google Fonts.  
- Icons: **Font Awesome** via CDN.

Everything is loaded from CDN; you do **not** need any build step.

## 3. How to view locally

Just open `index.html` directly in your browser, or run a simple server:

```bash
cd website
python3 -m http.server 8080
# open http://localhost:8080
```

## 4. How to host on GitHub Pages

1. Create a new public repository on GitHub, e.g. `bal-niketan-balha`.
2. Copy everything from this `website/` folder into the root of the repo.
3. Push to GitHub.
4. Go to **Settings → Pages**.
5. Under *Source* select **`main` branch** and **`/ (root)`**, click *Save*.
6. In ~1 minute your site will be live at:  
   `https://<your-username>.github.io/bal-niketan-balha/`

## 5. Adding photos later

- Drop your photos into `assets/images/`.
- In `gallery.html`, replace each placeholder tile:
  ```html
  <div class="tile"><span class="lbl">School Building — Front View</span></div>
  ```
  with an image:
  ```html
  <div class="tile">
    <img src="assets/images/building-1.jpg" alt="School Building" />
    <span class="lbl">School Building — Front View</span>
  </div>
  ```
- For the **homepage hero photo**, replace the `<div class="placeholder-img">School Campus Photo</div>` in `index.html` with `<img src="assets/images/hero.jpg" alt="..." />`.

## 6. Updating the fee structure later

Open `admissions.html` and replace the `—` placeholders in each class table with real amounts. Each class is its own accordion block — easy to find and edit.

## 7. Updating contact info / trust info

Phone numbers, address and the Secretary's name are repeated in the footer and contact page. Use *Find & Replace* in your editor across all `.html` files to update them quickly.

---

**Built for:** Bal Niketan Balha, Supaul  
**Trust:** Bal Niketan Educational Welfare Trust & Society  
**Secretary & Owner:** Santosh Kumar Jha — +91 99731 92798 / +91 91530 29892

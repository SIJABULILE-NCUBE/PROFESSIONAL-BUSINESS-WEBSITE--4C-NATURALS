# 4C Hair Garden Naturals 🌿

A business website for **4C Hair Garden Naturals**, a natural Ayurvedic hair care brand. We make hair oils, mists and conditioners from herbs grown in our own garden.

The website is built with **HTML and CSS only**.

**Live site:** [4chairgardennaturals.netlify.app](https://4chairgardennaturals.netlify.app/)

**Loom video (first submission):** [loom.com/share/4db72aa21821455d85f358f2870261e1](https://www.loom.com/share/4db72aa21821455d85f358f2870261e1)

---

## Contents

1. [About This Project](#about-this-project)
2. [Version 2: What I Fixed From My Review](#version-2-what-i-fixed-from-my-review)
3. [Before And After Screenshots](#before-and-after-screenshots)
4. [All My Changes](#all-my-changes)
5. [Features](#features)
6. [Pages](#pages)
7. [Folder Structure](#folder-structure)
8. [Technologies Used](#technologies-used)
9. [Testing And Validation](#testing-and-validation)
10. [How To Open The Website](#how-to-open-the-website)
11. [Project Inspiration](#project-inspiration)
12. [What I Learned](#what-i-learned)
13. [Future Improvements](#future-improvements)
14. [Author](#author)

---

## About This Project

This was the **first project I ever built at Melsoft Academy**.

The task was to build a professional website for a real or imaginary business using only HTML and CSS. The website had to show the business, explain how it works, show the products and give contact information.

The website shows four handmade products:

- 4C Hair Growth Oil
- Hair Care Garden Mist
- 4C Herbal Leave-In Conditioner
- Lavender Hair Refresher

---

## Version 2: What I Fixed From My Review

I first submitted this project on **20 May 2026** and got a project review from Melsoft Academy. **I fixed the website according to that report.** This section shows my scores and what I did about each point.

### My review scores

| Category | Score | Out of |
|---|---|---|
| Code Quality | 16 | 20 |
| Adherence to Best Practices | 11 | 20 |
| Readability and Documentation | 18 | 20 |
| User Interface | 11 | 20 |
| Functionality | 13 | 20 |
| Presentation | 14 | 20 |
| **Total** | **83** | **120 (69%)** |

**My instructor's comment:**
> "Well done, ensure that you work on improving your UI as well as linking your external html pages correctly."

### What I did for each point

| Feedback | What I fixed |
|---|---|
| **Link the external HTML pages correctly** | My Home page menu used `#about`, `#products` and `#contact`. These only jumped down the same page, so you could never get to my other pages. Now the menu on every page opens `index.html`, `about.html`, `products.html` and `contact.html`. The page you are on is highlighted. |
| **Improve the UI** (11/20) | I redesigned the whole website. It now has a big banner on the Home page, a menu that stays at the top, product cards, "why choose us" boxes, purple sections with buttons and a proper footer. I used the same colours, fonts and spacing on every page. |
| **Functionality** (13/20) | My images were not showing on the live site. My folder was called `IMAGES` but my code said `images/`. Netlify sees capital and small letters as different, so it could not find my photos. I renamed the folder and all my photos to small letters with no spaces, and made the photos smaller so the pages load faster. I also fixed the contact form and made the phone number and email clickable. |
| **Best Practices** (11/20): linting, error handling and file organisation | **Linting:** I checked every page with the W3C validator and my CSS with Stylelint, and fixed everything they found. All files now pass with 0 errors. **Error handling:** my form now has labels and `required` boxes, so it shows a message if you leave a box empty or type a wrong email. **File organisation:** my photos now have clear names like `hair-growth-oil.jpg`. I also cleaned up my CSS. Some rules were written twice and were fighting each other. My second `BODY` rule was even turning the whole page dark green. Now each rule is written once. I also added `lang` and `charset`, added labels to my form, fixed HTML attributes that had no space between them and used proper tags like `<header>`, `<main>` and `<footer>`. |
| **Presentation** (14/20) | All four pages now have the same menu, footer and style, so it looks like one real business. I stopped making every paragraph bold so the text is easier to read. |
| **Readability and Documentation** (18/20) | I added simple comments to my CSS and HTML and rewrote this README to explain all my changes. |

---

## Before And After Screenshots

These screenshots show my website before and after I fixed it according to my review. The "before" screenshots show my first version as it looked on my laptop. On the live Netlify site the photos did not load at all, because of the `IMAGES` folder problem.

### Home page

| Before | After |
|---|---|
| ![Old Home page](screenshots/before-index.jpg) | ![New Home page](screenshots/after-index.jpg) |

**What changed:** the menu now opens the other pages, there is a big banner with buttons, and the products are in cards instead of one long list.

### About page

| Before | After |
|---|---|
| ![Old About page](screenshots/before-about.jpg) | ![New About page](screenshots/after-about.jpg) |

**What changed:** the text is no longer all bold and centred, the photos sit next to the words, and the herbs are shown as a list.

### Products page

| Before | After |
|---|---|
| ![Old Products page](screenshots/before-products.jpg) | ![New Products page](screenshots/after-products.jpg) |

**What changed:** the products are now cards that are all the same size, with an "Enquire" button that opens the contact page.

### Contact page

| Before | After |
|---|---|
| ![Old Contact page](screenshots/before-contact.jpg) | ![New Contact page](screenshots/after-contact.jpg) |

**What changed:** the form now has labels and `required` boxes, and my contact details are in their own box with a clickable phone number and email.

---

## All My Changes

### 1. Menu and links between pages
- **Before:** the Home page menu used `#about` links, so it never opened the other pages.
- **After:** every page has the same menu and it opens the real pages. The page you are on has a white highlight (I used a class called `active`). The menu also stays at the top when you scroll.

### 2. Images
- **Before:** the folder was `IMAGES` but the code said `images/`, so the photos did not load on Netlify.
- **After:** the folder is now `images` and every photo has a small-letter name with dashes instead of spaces, for example `HAIR MIST.jpg` is now `hair-mist.jpg`.
- I made the photos smaller. All 6 photos were about 12 MB, now they are under 700 KB, so the pages load much faster on phones.
- I trimmed the thin black edges off my herbs photo and the "Crop" label off my daughter's photo (they were screenshots).
- Every image has `alt` text that describes the photo.
- They are still all my own photos: my garden herbs, my products and my daughter's natural hair.

### 3. HTML
- Added `lang="en"`, `charset="UTF-8"` and a different title and description for each page.
- Used `<header>`, `<nav>`, `<main>`, `<section>` and `<footer>` to organise each page.
- Fixed attributes that were stuck together, like `src="images/BABY.PNG"alt="..."`.
- Removed `<strong>` from whole paragraphs.
- Removed the `<br><br>` in my form and used CSS for spacing.

### 4. CSS
- Removed rules that were written twice, including the second `BODY` rule.
- Fixed `.product`, which used `flex-direction` without `display: flex`.
- Put my colour codes in a comment at the top so I use the same colours everywhere.
- Used **CSS Grid** for the product cards, the "why choose us" boxes, the contact page and the footer.
- Used **Flexbox** for the menu and the buttons.
- Added short comments so it is easy to see what each part does.
- Fixed the order of some rules so the more specific ones come last, like Stylelint asked.

### 5. Design
- **Home:** big banner on my herbs photo, "What is 4C hair?", "why choose us" boxes, product cards and a purple "contact us" section.
- **About:** our story, the herbs we grow, "What is 4C hair?" and our mission.
- **Products:** cards that are all the same size, each with an "Enquire" button that opens the contact page.
- **Contact:** the form next to a box with my contact details.
- Buttons, links and product cards change when you hover on them.

### 6. Contact form
- **Before:** the boxes only had placeholders, no labels, no names and the button did nothing.
- **After:** every box has a label, a name and `required`, so you cannot send it empty. The email box checks that you typed an email.

### 7. Works on phones and tablets
- On tablets the products show 2 per row and the other sections go under each other.
- On phones the products show 1 per row and the menu goes under the logo.
- The headings get smaller on small screens.

---

## Features

- 4 pages that all link to each other
- Works on phones, tablets and computers
- Menu that stays at the top and shows which page you are on
- Big banner with buttons on the Home page
- Product cards
- Contact form with labels and required fields
- Clickable phone number and email
- Same menu and footer on every page
- One CSS file for the whole website

---

## Pages

| Page | File | What is on it |
|---|---|---|
| Home | `index.html` | Banner, what is 4C hair, why choose us, products, contact button |
| About | `about.html` | Our story, our herbs, what is 4C hair, our mission |
| Products | `products.html` | All four products with an enquire button |
| Contact | `contact.html` | Contact form and contact details |

---

## Folder Structure

```
PROFESSIONAL-BUSINESS-WEBSITE--4C-NATURALS/
├── index.html
├── about.html
├── products.html
├── contact.html
├── styles.css
├── README.md
├── screenshots/
│   ├── before-index.jpg, before-about.jpg, before-products.jpg, before-contact.jpg
│   └── after-index.jpg, after-about.jpg, after-products.jpg, after-contact.jpg
└── images/
    ├── hair-growth-oil.jpg
    ├── hair-mist.jpg
    ├── hair-refresher.jpg
    ├── herbs.jpg
    ├── leave-in-conditioner.jpg
    └── natural-4c-hair.jpg
```

---

## Technologies Used

- HTML5
- CSS3 (Flexbox, Grid and media queries)
- Git and GitHub
- Netlify (hosting)

---

## Testing And Validation

I checked my code with these tools and fixed everything they found:

| What I checked | Tool | Result |
|---|---|---|
| All 4 HTML pages | W3C Nu HTML Validator (validator.w3.org) | 0 errors, 0 warnings |
| `styles.css` | W3C CSS check (in the Nu Validator) | 0 errors, 0 warnings |
| `styles.css` | Stylelint (standard rules) | 0 problems |
| Links and images | Clicked through every page | All links open the right page and all photos show |
| Screen sizes | Phone, tablet and laptop | Layout works on all of them |

Things the tools helped me fix:

- On the Products page my headings jumped from `h1` to `h3`, so I changed the product names to `h2`.
- I wrote my colours in the newer way, for example `rgb(0 0 0 / 10%)` instead of `rgba(0, 0, 0, 0.1)`.
- I wrote my media queries in the newer way, for example `@media (width <= 800px)`.
- I moved some CSS rules so they are in the right order.

---

## How To Open The Website

1. Download the project:
   ```
   git clone https://github.com/SIJABULILE-NCUBE/PROFESSIONAL-BUSINESS-WEBSITE--4C-NATURALS.git
   ```
2. Open the folder and double-click `index.html`, or use Live Server in VS Code.

You don't need to install anything.

---

## Project Inspiration

4C Hair Garden Naturals is an imaginary business made for this project. But I really do make natural hair oils and herbal mists at home, using herbs from my own garden.

Some photos on the website are real photos of my garden, and one is a real photo of my daughter's natural hair. This made the project feel real and meaningful to me. The idea came from my love for gardening, natural hair care and Ayurvedic herbs, and one day it could become a real business.

---

## What I Learned

- File names and capital letters matter when a website is online. My photos worked on my laptop but not on Netlify.
- Big photos make a website slow, so it is good to make them smaller before using them.
- How to check my code with the W3C validator and Stylelint, and fix what they find.
- The difference between `#about` (jumps down the same page) and `about.html` (opens another page).
- If you write the same CSS rule twice, the second one wins, so each rule should only be written once.
- How to use Grid and Flexbox to make layouts that work on phones too.
- How to build a proper form with labels and `required` fields.
- How to take feedback from a review and use it to make my work better.

---

## Future Improvements

- Add prices when the business starts selling
- Add online ordering
- Add reviews from real customers
- Connect the contact form so messages get sent
- Add more products

---

## Author

**Sijabulile Ncube**

- GitHub: [Sijabulile-Ncube](https://github.com/Sijabulile-Ncube)
- LinkedIn: [linkedin.com/in/sijabulilemn](https://linkedin.com/in/sijabulilemn)
- Portfolio: [sijabulile-ncube.github.io](https://sijabulile-ncube.github.io)

#HTML #CSS #WebDevelopment #ResponsiveDesign #FrontendDevelopment #GitHub #Netlify

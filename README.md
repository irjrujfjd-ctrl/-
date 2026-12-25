# STYLE HUB — Fashion Store

A responsive multi-page front-end fashion storefront for men's and women's clothing, built with HTML, CSS and vanilla JavaScript.

## Pages
1. `index.html` — home page, collection links and featured products.
2. `men.html` — men's collection with live search and sorting.
3. `women.html` — women's collection with live search and sorting.
4. `product.html` — product details, size selection, quantity and shopping bag.
5. `cart.html` — shopping bag with saved items, remove and clear actions.
6. `contact.html` — contact form with custom JavaScript validation.

## Technologies
- HTML5 semantic elements
- CSS3 (Flexbox, Grid, responsive media queries)
- JavaScript (DOM, events, form validation, URLSearchParams, localStorage)
- Git and GitHub
- GitHub Pages

## Features
- Responsive navigation menu for mobile.
- Search products by name or type.
- Sort products by price or name.
- Product detail pages selected through a URL query string.
- Select size and quantity; add items to a bag stored in `localStorage`.
- Review bag items, remove individual items or clear the bag; subtotal updates automatically.
- Dark mode saved in `localStorage`.
- Contact form with custom validation, field-level error messages and success feedback.

## Run locally
Open `index.html` in a browser. For a more consistent local development experience, use the VS Code Live Server extension.

## Publish with GitHub Pages
1. Create a public repository on GitHub, for example `style-hub`.
2. Upload all files and folders in this project. Keep `index.html` in the repository root.
3. Open **Settings → Pages** in the repository.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for GitHub Pages to publish. Your URL will look like `https://YOUR-USERNAME.github.io/style-hub/`.

## Before submission
- Replace or supplement the demo product images with images you have permission to use. The current images are loaded from Unsplash URLs and therefore require an internet connection.
- Test all navigation links, product cards, search, sorting, bag count, theme toggle and contact validation.
- Check the browser console and confirm there are no missing files.
- Add your name and student ID to this README if your instructor requires them.

## Important project scope
This is a front-end assignment only. It has no backend, database, real checkout, payment processing or server-side message delivery. The bag and theme are stored in the current browser using `localStorage`.

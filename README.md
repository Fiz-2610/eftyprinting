# EftyPainting Website

Responsive multi-page static website for EftyPainting, a painting-services brand targeting customers in Singapore.

## Pages
- `index.html` — Home
- `services.html` — HDB, condo, landed, interior, exterior, commercial, office, repainting, touch-ups and ceilings
- `about.html` — About, mission, vision and working principles
- `projects.html` — Filterable gallery with image lightbox
- `pricing.html` — Basic / Standard / Premium enquiry pathways and non-priced estimator
- `contact.html` — Full quotation form and contact placeholders

## Run locally
Open `index.html` in a browser, or run `python -m http.server 8000` from this folder and visit `http://localhost:8000`.

## Required setup before launch
1. Open `script.js` and replace `EFTY_WHATSAPP_NUMBER = "65XXXXXXXX"` with the active business WhatsApp number (Singapore country code + 8 digits, digits only).
2. Replace `YOUR_EMAIL@example.com` and all business-hour/address/service-area placeholders with confirmed information.
3. Replace the illustrative Unsplash photographs with genuine, authorised EftyPainting project photos. Do not present stock imagery as completed company projects.
4. Add verified testimonials only with permission. No invented reviews, ratings, prices, years of experience, awards or certifications are included.
5. Add a real map embed only after the business address/service location is confirmed.

## Functional notes
- Quotation form validates required fields and opens WhatsApp with a pre-filled message.
- Project estimator sends selected details to WhatsApp; it does not calculate a price.
- No form data is stored in a database.
- Google Fonts and Unsplash images require internet access.

## Deployment
Upload the folder to a static host such as Netlify, GitHub Pages, or a static hosting provider. Set the publish directory to the folder containing `index.html`, deploy, connect your domain, then test the website and WhatsApp links on desktop and mobile.

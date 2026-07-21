# Toto Multi Distributors – Official Website

A modern, responsive single-page website for **Toto Multi Distributors**, a 100% nationally owned SME based in Lae, Papua New Guinea.

## Features

- Beautiful dark teal hero with company branding
- About section with Vision, Mission & Values
- Interactive product catalogue with category filtering
- Downloadable 2025 Product Catalogs (PDF)
- QR code for easy mobile catalogue access
- Trusted clients showcase
- “Why Choose Us” benefits
- Full contact details + enquiry form
- Bank account details for B2B payments
- Fully responsive (mobile / tablet / desktop)
- Smooth scrolling & modern animations

## How to View

1. Open `index.html` in any modern web browser (Chrome, Firefox, Edge, Safari).
2. For best experience, use a local server:

```bash
# Python
python3 -m http.server 8080

# or Node
npx serve .
```

Then visit `http://localhost:8080`

## File Structure

```
toto-website/
├── index.html              ← Main website
├── README.md
├── images/
│   ├── logo.svg            ← Company logo (recreated)
│   └── qr-code.jpg         ← Product catalog QR
└── catalogs/
    ├── Updated Business Profile 2025.pdf
    ├── PRODUCT CATALOG 2025 - General Stationeries.pdf
    ├── PRODUCT CATALOG 2025.pdf                  (Inks & Toners)
    ├── PRODUCT CATALOG 2025 - IT ACCESSERIES.pdf
    ├── PRODUCT CATALOG 2025 -PPE CONSUMABLES (1).pdf
    └── PRODUCT CATALOG 2025 -CATERING & PAPER PRODUCTS (1).pdf
```

## Customisation Notes

- Colours use a professional teal + near-black palette matching the original branding.
- The contact form currently shows a success message and instructs the user to email/call (no backend required). To make it functional, connect it to Formspree, Netlify Forms, or your own API.
- All product catalogs and the business profile are included and downloadable.

---

© 2025 Toto Multi Distributors  
Top Town, 8th Street, Luxuria Business Centre, Lae, Morobe Province, Papua New Guinea  
Phone: +675 799 28666 | Email: totomultidistributors@gmail.com

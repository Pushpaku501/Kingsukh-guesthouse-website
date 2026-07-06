# Kingsukh Guest House — Website

A responsive website for Kingsukh Guest House, located in Manpur, Baranti, Purulia district, West Bengal. Built with plain HTML, CSS, and JavaScript — no frameworks or build tools required.

## What's Inside

```
kingsukh-guesthouse-site/
├── index.html          → Main webpage (all content and structure)
├── style.css            → All styling and design
├── script.js            → Interactivity (scroll effects, animations)
├── assets/               → Images used on the site
└── README.md            → This file
```

## How to Run It

You don't need to install anything to view this website.

### Option 1 — Just open it
1. Unzip the project folder (if you downloaded a `.zip`).
2. Keep `index.html`, `style.css`, `script.js`, and the `assets` folder together in the same location — don't separate them.
3. Double-click `index.html` to open it in your browser.

### Option 2 — Using VS Code (recommended for editing)
1. Open VS Code.
2. Go to **File → Open Folder** and select this project folder.
3. Install the **Live Server** extension (search for it in the Extensions panel).
4. Right-click `index.html` in the file list and choose **"Open with Live Server."**
5. The site will open in your browser and auto-refresh whenever you save changes.

## How the Site Is Organized

The page is built as a series of sections, in this order:

1. **Navigation bar** — sticky menu with links to each section
2. **Hero** — welcome banner with a photo and headline
3. **About** — a short introduction to the guest house
4. **Rooms** — the two available room types, with pricing
5. **Amenities** — what guests can expect during their stay
6. **Gallery** — photos of the property and surrounding area
7. **Testimonials** — guest reviews
8. **Contact** — phone, email, and address for direct booking
9. **Footer** — quick links and social media

## Making Changes

- **Text content** (room names, prices, descriptions, contact info) — edit directly inside `index.html`.
- **Colors, fonts, spacing, layout** — edit `style.css`. Color values are defined once at the top of the file under `:root`, so changing a color there updates it everywhere it's used.
- **Images** — replace any file inside the `assets` folder with a new image of the *same file name*, and it will update automatically across the site. To add a brand-new image, place it in `assets` and reference it in `index.html` using `assets/your-image-name.jpg`.
- **Animations or scroll behavior** — edit `script.js`.

## Business Details Used on This Site

- **Name:** Kingsukh Guest House
- **Location:** Manpur, Baranti, Purulia district, West Bengal
- **Address:** Beside Barshal Water Tank, Manpur, Barhanti, West Bengal 723156
- **Phone:** +91 90070 62180
- **Email:** kkghosh0099@gmail.com

## Notes

- The site is fully responsive and has been designed to work on mobile, tablet, and desktop screens.
- No external libraries are used, aside from Google Fonts (Bricolage Grotesque and Work Sans), which are loaded directly in `index.html`.
- The design's color palette and recurring hill-and-sun motif are inspired by the guest house's real surroundings — Baranti's hills, lake, and the palash (flame-of-forest) blossoms that bloom there in spring.

## Deployment

To publish this site online, the simplest free options are:

- **GitHub Pages** — push this folder to a GitHub repository and enable Pages in the repository settings.
- **Netlify** — drag and drop this folder onto [netlify.com/drop](https://app.netlify.com/drop) for an instant live link.

Either option will give you a shareable URL within minutes, with no server setup required.

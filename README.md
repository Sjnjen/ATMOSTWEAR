# ATMOSWEAR — Fresh HTML build

A premium, responsive weather-led fashion discovery website built with plain HTML, CSS and vanilla JavaScript.

## Run locally
Open `index.html` in a browser. For best results, use a local static server (for example VS Code Live Server) because browser APIs and fetch requests can behave differently when opened directly as a file.

## Included
- Responsive editorial luxury storefront and landing experience
- Live current weather and 7-day forecast via Open-Meteo
- Global city search using Open-Meteo geocoding
- Weather-adaptive outfit recommendations
- Style mood and occasion selectors
- Save looks to a local wardrobe using localStorage
- Journal, curated shop placeholders and newsletter UI
- Reduced-motion support and mobile navigation

## Important before production
This is a frontend foundation, not a fully connected production platform.
- Supabase authentication, user profiles, cloud-synced wardrobes, and admin dashboard still need to be connected.
- Newsletter form currently displays a confirmation only; connect an email provider or backend endpoint.
- Product cards are editorial placeholders. Add approved affiliate URLs and tracking before publishing.
- Add Google AdSense only after approval; keep placements subtle and avoid inserting ads into the main hero or styling flow.
- Add privacy policy, terms, cookie/consent handling, analytics consent and relevant affiliate disclosures.
- Weather is provided by Open-Meteo. Review its current attribution and usage terms before commercial launch.
- Images are remote Unsplash image URLs and require an internet connection.

## Suggested project structure
```
atmoswear/
  index.html
  styles.css
  app.js
  README.md
```

## Deployment
Upload the four files to a GitHub repository and enable GitHub Pages, or deploy the folder to Netlify, Cloudflare Pages or another static host. Use HTTPS.

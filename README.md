# Ghumo Firo

A multi-page travel website for Indian travellers, built with only HTML5 and CSS3 as a Web Dev capstone project.

## Pages
- `index.html` Home: hero, India mosaic, international trio, routes, journal story, blog preview, newsletter demo
- `india.html` Explore India by region, heritage, northeast, travel tips
- `international.html` Asia, Europe, Middle East, itineraries, preparation tips
- `destinations.html` Catalogue with CSS-only radio filters
- `destination-detail.html` Kashmir guide: facts, gallery, itinerary, accordion tips
- `experiences.html` Eight alternating experience sections
- `about.html` Brand story, philosophy, what makes us different
- `contact.html` Inquiry form with labels and HTML validation

## Folder structure
```
Ghumo-Firo/
  8 HTML pages
  css/style.css        one shared stylesheet
  images/{hero,india,international,experiences,general}/
  README.md
```

## CSS architecture
`css/style.css` is split into 14 labelled sections: variables, reset, typography, layout, header, hero, components, destinations, galleries, forms, footer, dark theme, animations, media queries. Palette (three colors) lives in `:root`.

## Breakpoints
1440px and up, 1024px, 768px (single column, mobile menu), 480px, 360px.

## CSS-only features
- Dark/light theme: a hidden checkbox (`#theme`) plus `:root:has(#theme:checked)` swaps the color variables. It works on the current page only and does not persist across pages or sessions without JavaScript.
- Mobile menu: hidden checkbox (`#menu`) toggles the nav list at 768px and below.
- Accordions use `details` and `summary`.

## Limitations
The forms are frontend-only and send nothing. Social links point to platform home pages.

## Run locally
Download 29 photos, save them with the exact filenames used in the HTML `src` paths inside `images/`, then open `index.html` in a browser.

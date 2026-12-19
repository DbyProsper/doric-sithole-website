# Doric Sithole · Reveal. Refine. Radiate.

Personal brand website for Doric Sithole: communications coach, keynote speaker and personal brand strategist.

The site is a single scroll-driven 3D page built around her signature philosophy, The Diamond Touch®, and its tagline, Reveal. Refine. Radiate. A rough stone is cut into a ray-traced diamond with real refraction and fire. The diamond then carries the story: who she is (one photo, with a single jewel on its corner), the three stages of The Diamond Touch Leadership Framework®, the five Diamond principles, her ventures, a sideways timeline of milestones, and finally her logo beside testimonials. Her signature expertise and speaking work sit in a plain section between the principles and the ventures, and the booking section closes the page. The copy comes from the website text she supplied.

## What's here

| Folder | Contents |
| --- | --- |
| `site/` | The website. Plain HTML, CSS and JavaScript with no build step. This is what Vercel serves. |
| `brand/logo-kit/` | Logo A (the Family Mark) in SVG, PNG and PDF: horizontal, stacked, wordmark, DS mark, avatar and app icon, plus favicons. See `brand/logo-kit/README.txt`. |

## The site

- `site/index.html` holds the whole page: markup, styles and the 3D scene. The logo is inlined as SVG symbols at the top of `<body>`.
- Three.js 0.170 loads from jsDelivr, and the fonts (Bodoni Moda and Manrope) from Google Fonts.
- Photos and logos are WebP. The three short clips are H.264 MP4s cut from her video stories and the Blue Diamond logo reveal.
- People who prefer reduced motion, and browsers without WebGL, get a plain, fully readable version of every section. Clips then wait for a tap instead of autoplaying.

### Run it locally

Any static file server works, for example:

```
npx serve site
```

### Deploy

Vercel project settings: root directory `site`, framework preset "Other", no build command. Every push to `main` deploys to production.

## Still to decide

- **Enquiries:** the booking form doesn't send anything yet. It shows a note pointing people to her Instagram until it's decided where enquiries should go (email, a form service or a CRM).
- **Domain:** none registered yet. Add it in Vercel under Settings → Domains once it's bought.
- **Prices:** the services listed come from her website text; there are no prices on the site.

## Content and permissions

Doric approved the logo choice, the Diamond principle names, the use of her portraits and launch-event photos, the video clips, the client logos and the three named testimonials. The testimonials are quoted word for word. She asked for a realistic diamond, no diamonds circling her photos, one diamond beside her image, and the Reveal Refine Radiate tagline; the framework, expertise, speaking, podcast and booking copy is hers.

The concept board and storyboard were made in Claude's design canvas and stay there; they only render inside it.

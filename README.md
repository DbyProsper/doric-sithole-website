# Doric Sithole · Unearth the Diamond Within

Personal brand website for Doric Sithole: communications coach, keynote speaker and personal brand strategist.

The site is a single scroll-driven 3D page. A rough stone is cut into a glowing diamond that reveals her portrait. The gem then turns through who she is, the five Diamond principles orbit it, three smaller gems carry her ventures, a sideways timeline runs through her milestones, and the diamond finally settles into her logo beside testimonials and the booking section.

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
- **Services and prices:** the services listed are placeholders based on her profile.

## Content and permissions

Doric approved the logo choice, the Diamond principle names, the use of her portraits and launch-event photos, the video clips, the client logos and the three named testimonials. The testimonials are quoted word for word.

The concept board and storyboard were made in Claude's design canvas and stay there; they only render inside it.

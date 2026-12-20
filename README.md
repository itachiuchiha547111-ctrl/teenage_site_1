# Teenage Casuals — tsitecc package

Complete static site. No build step, no frameworks.

## Luxury redesign (House of Textiles inspired)

`index-lux.html` is the new ivory/gold luxury version (Cormorant Garamond +
Jost, circular category tiles, centred serif wordmark, device-aware
animations). To make it the live homepage, swap it in:

```bash
mv index-lux.html index.html
mv og-lux.svg og.svg   # og.png is already regenerated from it
```

New images: `img/hero-wide.webp` (1600x900 hero) and `img/tiles/*.webp`
(nine 600x600 category tiles, from Unsplash photos
photo-1524805444758-089113d48a6d and photo-1620799140408-edc6dcb6d633 plus
crops of the look photos).

Instagram: store profile https://www.instagram.com/teenage_74/ (top bar and
footer social button). Design Deck credit:
https://www.instagram.com/designdeck90/ (footer credit line).

## Files

```
tsitecc/
├── index.html      # the site (inline CSS + JS)
├── favicon.svg     # favicon / apple-touch-icon
├── og.svg          # social card source (1200x630)
├── og.png          # social card (already exported)
├── img/
│   ├── hero.webp       800x1000  Model in leather jacket (hero)
│   ├── look-01.webp    800x1000  Formal shirt look      -> caption "Shirts"
│   ├── look-02.webp    800x1000  Light trousers look    -> caption "Pants and Trousers"
│   ├── look-03.webp    800x1000  Denim jeans in store   -> caption "Denim and Jeans"
│   ├── look-04.webp    800x1000  Man jogging in shorts  -> caption "Shorts"
│   ├── look-05.webp    800x1000  Model wearing a cap    -> caption "Accessories"
│   └── look-06.webp    800x1000  Sneakers               -> caption "Footwear"
└── README.md
```

## Image sources and credits

All photos are from Unsplash (images.unsplash.com), free to use under the
Unsplash License. They are cropped to 4:5 and converted to WebP.

| File | Unsplash photo ID |
|------|-------------------|
| hero.webp | photo-1520975954732-35dd22299614 |
| look-01.webp | photo-1519085360753-af0119f7cbe7 |
| look-02.webp | photo-1552374196-1ab2a1c593e8 |
| look-03.webp | photo-1576995853123-5a10305d93c0 |
| look-04.webp | photo-1486218119243-13883505764c |
| look-05.webp | photo-1488161628813-04466f872be2 |
| look-06.webp | photo-1560769629-975ec94e6a86 |

Note: these are stock model photos used to complete the design. For launch,
replace them with real photos of your stores and customers, keeping the same
file names and 4:5 ratio — no code changes needed.

## Branch deep links

- `?store=nagercoil`
- `?store=cherupaloor`
- `?store=kalluthotti`

Selecting a store in the page selector updates every WhatsApp, Call and Maps
link, and the choice is remembered in localStorage.

## Deploy to Vercel (3 lines)

```bash
cd tsitecc
vercel --prod
```

Framework preset: Other. Build command: none. Output directory: `.`.

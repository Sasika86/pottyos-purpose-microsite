# Pöttyös Purpose Film — Interactive Presentation Website

**"Emlékekből élmények"** — A premium scroll-based storytelling microsite for the Pöttyös Purpose Film pitch.

## Tech Stack
- **Next.js 14** (static export)
- **React 18**
- **Framer Motion 11** — cinematic scroll animations
- **Tailwind CSS** — utility styling
- **Bebas Neue + Barlow** — typography pair

## Project Structure
```
src/
  pages/
    index.tsx          # Main page assembling all sections
    _app.tsx           # App wrapper with global CSS
    _document.tsx      # HTML document with font imports
    globals.css        # Global styles & CSS variables
  components/
    FloatingDots.tsx   # Animated red dot decorations
    ScrollProgress.tsx # Red progress bar at top
    SectionReveal.tsx  # Scroll-triggered reveal animation
    RedDivider.tsx     # Branded red divider line
  sections/
    Hero.tsx           # Fullscreen hero with floating dots
    AKihivas.tsx       # The Challenge — split layout
    NemEmlekfilmet.tsx # Not a nostalgia film — animated X
    AKerdes.tsx        # The Question — parallax ?
    AzInsight.tsx      # The Insight — portrait grid
    AFelismeres.tsx    # The Realization — microphone
    KreativIrany.tsx   # Creative direction — dark section
    AzInstallacio.tsx  # The Installation — 3D products
    ASzabaly.tsx       # The Rule — step icons
    Helyszinek.tsx     # Locations — interactive Hungary map
    KikSzolalnakMeg.tsx # Who speaks — audience cards
    EsEkkorTortenik.tsx # Something happens — heart mosaic
    AFilmVegere.tsx    # End of film realization
    ASzerepe.tsx       # The role of Pöttyös
    MiertMukodik.tsx   # Why it works — dark section
    Kiterjesztes.tsx   # Expansion — animated map
    Closing.tsx        # Final statement + credits
```

## Local Development

```bash
npm install
npm run dev
# → http://localhost:3000
```

## Build for Production

```bash
npm run build
# Outputs static files to /out directory
```

## Deploy to Netlify

### Option A: Netlify CLI
```bash
npm install -g netlify-cli
npm run build
netlify deploy --prod --dir out
```

### Option B: Netlify Dashboard (drag & drop)
1. Run `npm run build`
2. Go to https://app.netlify.com
3. Drag the `/out` folder onto the deploy area
4. Done! ✅

### Option C: Git integration
1. Push this project to GitHub/GitLab
2. Connect repo in Netlify dashboard
3. Build command: `npm run build`
4. Publish directory: `out`
5. Netlify auto-deploys on every push ✅

## Customization

### Colors
Primary red: `#E30613` — defined in `tailwind.config.js` and `globals.css`

### Fonts
- Display: **Bebas Neue** (headlines, section titles)
- Body: **Barlow** (body text, labels)

### Adding real photos
Replace the emoji/gradient placeholders in each section component with `<Image>` components:
```tsx
import Image from 'next/image'
<Image src="/images/photo.jpg" alt="..." fill className="object-cover" />
```
Place images in `/public/images/`.

## Design Notes

- **17 scroll sections** matching the PDF slide structure
- Pöttyös red (#E30613) as the sole accent color throughout
- Scroll-triggered animations via Framer Motion's `useInView`
- Interactive elements: Hungary map pins, portrait grid hover, heart mosaic
- Two dark sections (KreativIrany, MiertMukodik) for visual rhythm contrast
- Responsive: mobile-first grid layouts, fluid `clamp()` typography

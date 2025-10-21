# Legally Starter (Next.js + Tailwind + Framer Motion)

A clean, modern template matching the "Legally" UI: serif hero heading, portrait image, blue badges marquee, and a sticky navbar.

## Quickstart

```bash
npm install
npm run dev
# Visit http://localhost:3000
```

## Deploy to Vercel

1. Push this project to a GitHub repo.
2. Import the repo in Vercel (New Project → framework: **Next.js**).
3. Use default build settings.
4. Set a custom domain if you want.

## Where to edit

- `components/Hero.tsx` — headline, paragraph, CTA.
- `components/PracticeAreasMarquee.tsx` — the rolling blue badges (add/remove items).
- `styles/globals.css` — colors, utility classes (`.btn`, `.badge`).
- `tailwind.config.js` — brand palette and fonts.
- `components/Navbar.tsx` — links and Sign Up button.
- `app/page.tsx` — sections and layout.

## Add animations

We already use **framer-motion** in the Hero and Marquee. You can animate any element like:

```tsx
<motion.div initial={{opacity:0}} animate={{opacity:1}} transition={{duration:0.6}} />
```

Enjoy!

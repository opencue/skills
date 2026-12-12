---
name: site-redesign-demo
description: "Use when user says \"better demo of <url>\", \"redesign this site\", or \"csináljunk demót\". Builds a playful Vite+React+GSAP demo of a client site, keeping its brand."
category: design
triggers:
  - redesign demo
  - better demo of this site
  - pitch site for a client
  - csináljunk demót
---

# Site redesign demo

Turn a dated client site into a fast, animated, playful demo that a prospect can click
through. It is a sales tool: it must look like *their* business, done properly, not a
generic template with their logo on it.

## 1. Collect the client's material first

1. Fetch the old site (every page, not just home). Note the following:
   - **Brand colors.** Read them from the CSS or the logo. Keep them. The new site
     changes the style, not the palette.
   - **Logo and imagery.** Download the original files.
   - **Real facts.** Prices, package names, contact details, opening hours, the legal
     entity name, real testimonials.
2. Pull extra photos from the client's public social pages (e.g. Facebook albums),
   only if they are public and show the client's own work.
   - Facebook works logged out through the photo viewer: open a `photo.php` page and
     step with the "Next photo" button to reach the full-resolution `src` of each image.
   - Prefer the photo viewer over scrolling the album grid.
3. Optimize every image:
   - convert to WebP (`cwebp -q 72-80`);
   - keep a full-size copy at 1200-1400 px wide;
   - make a 600 px thumbnail for any grid or wall.
   - Without thumbnails a gallery of 20+ photos loads blank in screenshots and on
     slow phones.

## 2. Honesty rules (non-negotiable)

- Never invent prices, package contents, statistics, awards, client names or reviews.
  Use only what the client already publishes.
- Do not make up differences between packages that the old site does not state. If
  every package has the same perks, show the same perks.
- No "most popular" or "best seller" badge unless the client says so. A neutral
  "the golden middle" or a highlight that follows the selection is fine.
- Mark the deploy as a demo: add `<meta name="robots" content="noindex">` and keep
  the contact form as a `mailto:` until a real backend exists.

## 3. Stack

- Vite + React 19 + TypeScript (strict).
- TanStack Router with code-based routes and real URLs. Put state that should be
  shareable in search params, e.g. `?package=standard` or `?photo=3`, and validate it
  with `validateSearch`.
- GSAP + ScrollTrigger for motion:
  - wrap every effect in `gsap.context(..., ref)` and call `ctx.revert()` on cleanup;
  - honor `prefers-reduced-motion`.
- Fonts from Fontsource: a rounded display face, a script face for accents, and a
  readable sans for body text. Check that the script font renders the client's
  diacritics (č, ő, ű …). Many script fonts do not; fall back to a display italic.
- Plain CSS with custom properties for the brand colors. No UI kit.

## 4. Style: playful, not AI-generic

- Build a strong hero around one interactive object tied to the business, e.g. a
  photobooth whose button runs a 3-2-1 countdown, a flash and a printed photo. That
  object is the memorable part of the demo.
- Draw illustrations as inline SVG components: props, icons, decorations, cards with
  colored art panels. Glossy gradients and soft shadows are fine.
- Leave out the following, which read as AI-made:
  - every card tilted and glowing;
  - an emoji as the only illustration;
  - fake 5-star counters;
  - invented badges.
- If the user sends a mockup, take its layout and mood but keep the client's real
  logo. The mockup's logo is usually AI-generated.
- Animate with intent:
  - a reveal on scroll;
  - one looping idle motion per section at most;
  - magnetic CTAs;
  - count-ups only for real numbers.

## 5. Bilingual sites (e.g. SK + HU)

- One `content.ts` holds every UI string per language plus a `useT()` hook. Pages
  must contain no hardcoded copy.
- The default language lives at `/` and the second one under a prefix such as `/hu`.
  Build the route tree with a factory `pages(parentRoute)` and mount it twice.
- Detect the language from the pathname. Add a small `LLink` wrapper that prefixes
  links.
- Use `useSearch({ strict: false })` in pages that are mounted under both trees.
- Each language gets its own contact details, currency and VAT note when the client
  has them. Never machine-convert prices; use the client's own price list.
- Set `<html lang>` and `document.title` per language.

## 6. Footer credit: the WEBU badge (always)

Every demo and every site built this way carries the **WEBU "made by webu.hu" badge**
in the footer, the same way as the agency's other sites.

- Place it in the footer's bottom row, opposite the copyright line.
- Link it to `https://webu.hu`. It shows the WEBU logo, a thin divider, a small
  localized label ("Készítette" / "Vytvoril" / "Made by") and "webu.hu".
- **Color: always one of three options:**
  - the **site's own accent color** (pass it as the accent and a lighter accent2 for
    the animated edge line);
  - **white**, for dark footers;
  - **black**, for light footers.
  - Pick the one that matches the footer. Never use an unrelated color.
- Keep it small and quiet: it is a signature, not an ad.

## 7. QA before calling it done

- Run `tsc -b` and `vite build`; both must pass.
- Take headless screenshots of every route in every language, on desktop (1440) and
  mobile (390):

  ```bash
  google-chrome --headless=new --hide-scrollbars --window-size=1440,6000 \
    --virtual-time-budget=9000 --screenshot=out.png http://localhost:4173/
  ```

  Crop the long shots with ImageMagick and look at every crop.
- Cap the hero height (e.g. `min(100svh, 960px)`). A tall headless window otherwise
  stretches it.
- Check that the mobile menu is fully hidden when closed. A `backdrop-filter` on the
  header creates a containing block for a `position: fixed` nav.
- Click through the main interaction in a real browser at least once.

## 8. Ship

- Put the code in a private repo; land later changes through PRs.
- **Publishing needs explicit permission.** A request to redesign a site does not
  authorize putting it online. Ask before the first deploy, and check that the
  linked project is a separate demo project, never the client's live one
  (`vercel project ls`, `.vercel/project.json`). A production deploy to the wrong
  project replaces the client's real site.
- Once approved, deploy the demo with one CLI deploy (`vercel deploy --prod`) and set
  `git.deploymentEnabled: false` in `vercel.json`, so merges do not trigger paid
  builds.
- Add an SPA rewrite that skips static folders:
  `/((?!assets/|img/|favicon).*)` → `/index.html`.
- Send the user the live URL plus a short list of what was redesigned and what still
  uses placeholder behavior (e.g. the mailto form).

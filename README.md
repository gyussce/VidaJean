# Vida Jean Spot — scroll-world landing page

High-converting landing page for [Vida Jean Spot](https://vidajeanspot.com) (juice & smoothie cafe, Downers Grove, IL — 4.9 stars on Google, 186 reviews), with a scroll-scrubbed "fly through the world" hero.

**Live:** https://gyussce.github.io/VidaJean/

## How it works
- The hero is a continuous virtual camera flight through a hand-built clay-style diorama world of the cafe (storefront, smoothie counter, hero cup), scrubbed by scroll position.
- Scenes are hand-authored layered SVG dioramas (zero external assets, zero generation cost). Scroll drives scene zoom plus per-layer parallax depth; scenes crossfade with frame-consistent seams; ambient micro-animations (clouds, steam, blender whirl, sparkles) run on top.
- Flight mechanic and pacing (scroll bands, linger easing, crossfade, route rail, reduced-motion fallback) adapted from [oso95/scroll-world](https://github.com/oso95/scroll-world) (MIT).
- Everything else: full menu with live prices, Google review social proof, gallery, ordering and gift-card CTAs (Shift4/SkyTab), map, JSON-LD, mobile sticky order bar.

## Theme — "Emerald Reserve"
Deep forest-emerald grounds, illuminated jade gem surfaces and gold-foil linework, modelled on a lacquered emerald-and-gold confectionery box. Palette tokens live in `:root` (`--void/--bg/--surface`, the emerald ramp `--emerald-deep → --jade-glow`, and `--gold-deep/--gold/--gold-lit`); the reusable surface recipes are `--gem`, `--gem-lit` and `--foil`. Display type is Cormorant Garamond with Oswald for letterspaced labels and Shadows Into Light kept only as a small script flourish. A gold chestnut-leaf motif recurs across the dioramas and the gift-card panel.

## Files
- `index.html` — the entire site (styles, scenes, engine inline).
- `photos/` — every image the site uses, including `logo-vidajean.png` (the logo, now served locally instead of from the SkyTab CDN).

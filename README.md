# Vida Jean Spot — scroll-world landing page

High-converting landing page for [Vida Jean Spot](https://vidajeanspot.com) (juice & smoothie cafe, Downers Grove, IL — 4.9 stars on Google, 186 reviews), with a scroll-scrubbed "fly through the world" hero.

**Live:** https://gyussce.github.io/VidaJean/

## How it works
- The hero is a continuous virtual camera flight through a hand-built clay-style diorama world of the cafe (storefront, smoothie counter, hero cup), scrubbed by scroll position.
- Scenes are hand-authored layered SVG dioramas (zero external assets, zero generation cost). Scroll drives scene zoom plus per-layer parallax depth; scenes crossfade with frame-consistent seams; ambient micro-animations (clouds, steam, blender whirl, sparkles) run on top.
- Flight mechanic and pacing (scroll bands, linger easing, crossfade, route rail, reduced-motion fallback) adapted from [oso95/scroll-world](https://github.com/oso95/scroll-world) (MIT).
- Everything else: full menu with live prices, Google review social proof, gallery, ordering and gift-card CTAs (Shift4/SkyTab), map, JSON-LD, mobile sticky order bar.

## Files
- `index.html` — the entire site (styles, scenes, engine inline; photos hotlinked from the cafe's own CDN).

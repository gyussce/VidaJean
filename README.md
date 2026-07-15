# Vida Jean Spot — scroll-world landing page

High-converting landing page for [Vida Jean Spot](https://vidajeanspot.com) (juice & smoothie café, Downers Grove, IL — ★4.9 on Google, 186 reviews), with a scroll-scrubbed "fly through the world" hero.

**Live:** https://gyussce.github.io/VidaJean/

## How it works
- The hero is a continuous camera flight through an AI-generated clay-diorama world of the café (storefront → smoothie counter → hero cup), scrubbed by scroll position.
- Flight engine adapted from [oso95/scroll-world](https://github.com/oso95/scroll-world) (MIT): blob-loaded clips, seek coalescing, frame-locked seams (each leg's end-image = the next scene's still, chained server-side by job ID on Higgsfield), crossfaded seams.
- Phones and `prefers-reduced-motion` get a lightweight still-image dive (scale/parallax choreography) instead of video — no heavy downloads on cellular.
- Everything else: menu with live prices, Google review social proof, gallery, ordering + gift card CTAs (Shift4/SkyTab), map, JSON-LD.

## Assets
Scene stills + flight clips are generated with Higgsfield (GPT Image 2 + Seedance 2.0) and hotlinked; photos are the café's own from vidajeanspot.com.

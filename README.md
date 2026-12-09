# 365 Days With You — Anniversary Scrapbook

A custom React + Vite anniversary website with a classical burgundy-and-cream scrapbook aesthetic, responsive layout, persistent background audio, animated sections, interactive love letter, photo lightbox, video player, and final surprise.

## Run locally

1. Install Node.js 18+.
2. Open a terminal in this folder.
3. Run `npm install`.
4. Run `npm run dev`.
5. Open the local URL printed in the terminal (usually http://localhost:5173).

## Personalize

Edit **src/content.js** for your text, date, timeline, letter, and photo captions.

Put your personal media into **public/media/** using these filenames:
- `memory-1.jpg`, `memory-2.jpg`, `memory-3.jpg`, `memory-4.jpg`
- `our-song.mp3` (use music you own or have permission to use)
- `our-video.mp4`

You can also edit the paths in `src/content.js` to match your own filenames.

If photos aren't added yet, the site shows elegant placeholders. If the video is absent, it shows a video placeholder. The music button will not play until a valid MP3 is provided.

**Audio behavior:** Browsers generally block unprompted audio playback. The opening **Open our story** button starts music after a user interaction. Music continues as the user scrolls through the single-page site, and can be paused/muted.

## Build and publish

Run `npm run build` to produce a `dist/` folder. Deploy on Netlify or Vercel. For Vercel choose the Vite framework; for Netlify use build command `npm run build` and publish directory `dist`.

## Design notes

- Main burgundy: `#450611`
- Cream: `#FFF3DF`
- Dusty pink: `#EAB5B5`
- Vintage red: `#A92E43`
- Antique gold: `#E8C16A`
- Fonts: Cormorant Garamond, Caveat, DM Sans (loaded via Google Fonts)

All layout, text, and interactions are editable in source code; this is not a flattened image or Canva template.

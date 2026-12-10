# قَطْرَة (Qatra) — one pour-over, driven by scroll

A single-page Arabic (RTL) demo: scrolling moves a real pour-over video frame by frame, and the numbers of each stage (dose, grind, water temperature, bloom, pours, drawdown, yield) appear over the footage at the moment they happen.

Live: https://mohamed68-code.github.io/qatra-brew/

## How it works

- The film section is `520svh` tall. The video is `position: sticky` inside it and its `currentTime` is driven from the ScrollTrigger progress, so the footage is the scroll position.
- A GSAP ticker chases the target time (`|currentTime - target| > 0.035`), so a slow or stalled video never blocks the scroll: the page keeps moving and the video catches up when it can.
- The clip is embedded in the page as base64, in seven chunk files under `assets/` (`bv1.js` … `bv7.js`). `index.html` concatenates them, decodes to a `Uint8Array`, wraps it in a `Blob` and sets a `blob:` URL as the video source. That keeps the repo free of binary files, which GitHub's web upload refuses in this workflow, and there is no hotlink to any CDN.
- Five stage cards swap at video-time thresholds: `0s / 3.4s / 9.4s / 16.8s / 22.2s`. A brew clock runs `0:00 → 2:30` and a water counter runs `0 → 250 g` across the same scroll.
- Lenis (smooth scroll) feeds ScrollTrigger; both are vendored locally, no CDN.
- `prefers-reduced-motion: reduce`: no pinning and no scrubbing. The video renders inline with native controls and the five stage cards become a static list.
- Mobile (`max-width: 760px`) loads the portrait crop instead of the 1080p landscape file.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole page: markup, CSS and JS inline |
| `assets/bv1.js` … `bv7.js` | The clip as base64 chunks (1280×720, H.264 main, 30 fps, 25.6 s, 1.19 MB, keyframe every 24 frames), rebuilt into a Blob at runtime |
| poster | Inline base64 JPEG in `index.html`, so first paint is never blank |
| libraries | GSAP 3.13.0 + ScrollTrigger 3.13.0 + Lenis 1.1.20, inlined at the end of `index.html` |
| `assets/fonts.css` | Amiri, IBM Plex Sans Arabic and Reem Kufi, self-hosted as base64 woff2 |

## Video credit and license

- **Source:** “Person making a V60 pour over coffee from above”, Mixkit — https://mixkit.co/free-stock-video/person-making-a-v60-pour-over-coffee-from-above-88005/
- **License:** Mixkit Stock Video Free License — https://mixkit.co/license/#videoFree
- The clip is embedded inside the page, not offered as a downloadable stock file.
- **Changes made:** trimmed to the first 16 seconds of the original, slowed to 0.625× (`setpts=1.6*PTS`), re-encoded to H.264 720p (30 fps, CRF 32, 24-frame GOP, audio removed) and embedded as base64. No other edits.
- The license allows the clip to be used inside a project; it does not allow redistributing the clip itself as a standalone stock asset.

## Content note

The recipe numbers are a common V60 starting point (15 g / 250 g / 93 °C / 2:30), not a specific roaster's recipe. This is a design and motion demo, not a real business.

## Verified

- Zero horizontal overflow and no console errors at 1280, 768, 390 and 320 px.
- Video seeks correctly at every width (checked `currentTime` against scroll progress).
- Reduced-motion path renders the video with native controls and a static list of stages.

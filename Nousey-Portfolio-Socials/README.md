# Nousey-Portfolio

This is a ready-to-upload portfolio for **Nousey — VFX Editor**. Drop this folder into a GitHub repo and enable GitHub Pages (from main branch) to host the site.

## Structure
```
Nousey-Portfolio/
├─ index.html
├─ css/style.css
├─ js/threeScene.js
├─ js/glitchText.js
├─ js/main.js
└─ assets/
   ├─ intro/
   │  ├─ nousey.mp4            <-- place your intro video here
   │  └─ intro-poster.jpg
   ├─ showreel/
   │  ├─ showreel.mp4
   │  └─ showreel-poster.jpg
   └─ projects/
      ├─ neon-chase-thumb.jpg
      ├─ silent-city-thumb.jpg
      └─ ... (replace these placeholders with your images/videos)
```

## Where to add files
- **Intro video**: `/assets/intro/nousey.mp4` (the player is in the side panel under Intro — About)
- **Project thumbnails**: `/assets/projects/*.jpg` — replace the 12 placeholders in `/assets/projects/`
- **Project videos** (optional): `/assets/projects/*.mp4` and ensure the `data-video` attributes in the index.html match the filenames.
- **Showreel**: `/assets/showreel/showreel.mp4` and poster image.

## Notes
- The site uses Three.js and GSAP for cinematic background and animations (CDNs included in `index.html`).
- Ambient sound is generated with WebAudio; you can replace it by placing `audio/ambient-loop.mp3` and modifying `main.js` if you prefer a mastered loop.
- The glitch title effect is bound to the main title (`#title`). Click the title to see the scramble animation.

If you want, I can now:
- Add an automated build (npm) and minified production files.
- Create a branch with GitHub Pages enabled and push the repo for you (you'll need to provide GitHub access/token).

# Shubh Vivah — Wedding Invitation Website

Is zip mein puri wedding invitation website ka exact, clean code hai (Netlify tracking scripts hata diye gaye hain).

## Folder Structure

- `index.html` — Complete single-file website (HTML + CSS + JS + SVG + Canvas animations + embedded photos + built-in music tune).
- `photos/` — Currently embedded 3 couple photos (`photo-1.jpg`, `photo-2.jpg`, `photo-3.jpg`) reference/backup ke liye.

## Kaise Chalayein (How to Run)

1. Zip extract kijiye.
2. Seedha `index.html` ko Chrome / Safari / Edge mein double-click karke open kijiye.
   - Photos inline base64 mein rakhi gayi hain taaki `file://` pe bhi canvas blur/background bina CORS error ke chale.
3. Hosting ke liye seedha Netlify Drop, Vercel, ya GitHub Pages pe `index.html` upload kar dijiye.

## Important Note About Music / Song

Original website mein koi external MP3 song nahi hai (`MUSIC_SRC=""`). Usmein **built-in Web Audio API synthesizer tune** bajti hai.

Agar aapko apna MP3 song lagana ho:
1. Apni MP3 file ko base64 data URI mein convert kijiye (ya same folder mein `song.mp3` rakh ke URL use kijiye).
2. `index.html` mein `const MUSIC_SRC="";` line dhoondhiye aur usmein apna MP3 path ya data URI paste kar dijiye:
   ```js
   const MUSIC_SRC="song.mp3";
   ```

## Kaise Customize Karein

`index.html` mein ye cheezein easily edit kar sakte hain:
- **Couple & Family Names**: `<title>`, `#cover`, `#groom`, `#bride`, `.par`, aur `#s7` sections.
- **Wedding Date & Countdown**: `#s2` section text, `const TARGET=Date.UTC(...)`, aur `#cal` Google Calendar link.
- **Events Carousel**: `const FUNCS=[...]` array (Mata Pujan, Haldi, Mehendi, Sangeet, Baraat & Pheras, Reception).
- **Photos & Captions**: `const IMGS=[...]` (base64 data URIs) aur `const CAPS=[...]`.
- **Venue & Map Link**: `const MAPS="..."` (currently placeholder link `AbCd1234EfGh5678`) aur `const ADDRESS="..."`, plus `#map` SVG & hrefs.
- **Colors**: `:root` CSS variables (`--ivory`, `--blush`, `--wine`, `--gold`, `--gold-d`, `--ink`).

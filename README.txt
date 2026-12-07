تطبيق القرآن الكريم — نسخة قابلة للنشر على أي استضافة HTTPS
Quran app — deploy-ready PWA bundle

Files: index.html (the whole app, data embedded), manifest.json, sw.js, icon-192.png, icon-512.png, icon-maskable-512.png, icon-180.png, favicon-32.png

Deploy: upload all files in this folder to the root of any HTTPS static host (GitHub Pages, Netlify, Cloudflare Pages, Vercel).
Then open the URL in Chrome on Android -> menu (⋮) -> 'Add to Home screen' / 'Install app'.
The service worker caches everything on first open, so it keeps working offline after that.

Text: Tanzil Quran text, Uthmani, version 1.1 (Hafs 'an Asim) - tanzil.net
Tafsir: al-Mukhtasar fi al-Tafsir (المختصر في التفسير) via spa5k/tafsir_api
Adhkar and duas: Hisn al-Muslim (حصن المسلم) by Sa'id al-Qahtani - texts, counts and references as printed

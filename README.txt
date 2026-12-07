Taqreeb-e-Aqiqah — Muhammad Shah Meer
=====================================

Files
  Aqiqah-Invitation.html  single file with photos and music inside (works on its own)
  index.html              the whole invitation (HTML + CSS + JS in one file)
  assets/father-baby.webp father with baby, background removed
  assets/father.webp      father's portrait, background removed
  assets/lullaby.mp3      background lullaby (loops, starts when the seal is tapped)
  assets/og-image.jpg     link-preview picture for WhatsApp / Facebook
  assets/icon.png         browser tab icon

Hosting (GitHub Pages / Netlify / any static host)
  Upload the folder as it is, keeping index.html and the assets folder together.

After hosting — one small edit for WhatsApp previews
  In index.html, change
      <meta property="og:image" content="assets/og-image.jpg">
  to the full address, for example
      <meta property="og:image" content="https://YOUR-SITE/assets/og-image.jpg">
  WhatsApp and Facebook only show the preview picture with a full https address.

Notes
  - Fonts (Cinzel, Cormorant Garamond, Great Vibes) load from Google Fonts, so the
    page needs internet, which any hosted site has.
  - Phone links: tel:+923356667040 and wa.me/923356667040.
  - Map pin: 31.4096581, 73.0345567 (from the Google Maps link provided).

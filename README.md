# Chuyên Anh AV1K18

An interactive class banner for **Chuyên Anh AV1K18**, Nguyen Quang Dieu High School for the Gifted.

> GIVE IT A SHOT, *không thích về chót*

🌙 **Live site:** https://site.av1k18nqd.workers.dev/

## What's inside

- A space scene that reacts to your mouse or phone joystick movement
- Tap or click for a star shower; tap the title to launch the planets
- Four planets, each a corner of the site:
  - **Moon**: Literature & Memories
  - **Violet giant**: Archives
  - **Ringed planet**: Arts
  - **Azure dwarf**: About & Credits
- Shared class files: anyone can view and download, and each planet's captain can upload
- English and Vietnamese, with a language switch

## How it's built

- One static file, `index.html`, in plain HTML, CSS and JavaScript
- [Supabase](https://supabase.com) for accounts system
- Hosted on Cloudflare Workers, deployed from this repo. Used R2 Object Storage for file storage as well.

## Run it locally

Open `index.html` in a browser. To get the tilt and account features working, serve it instead:

```
python3 -m http.server 8000
```

then visit http://localhost:8000.

## Credits

| Role | Who |
|---|---|
| Idea Giver | @k18av1_danh2603 |
| Tester | @k18av1_phat0703 |
| Backend Handler | @k18av1_anh1303 |
| Marketing Person | @khenhnhuu |

## License

© AV1K18 2026. All rights reserved.

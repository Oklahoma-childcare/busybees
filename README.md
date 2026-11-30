# Busy Bees Academy LLC — Kingfisher, OK

Five-page original honeycomb-themed static website built around the provided Busy Bees Academy logo.

## Pages
Home `/` · Programs `/programs/` · About Us `/about/` · FAQs `/faq/` · Contact `/contact/`

## Local development / network preview
Open this folder in VS Code, then run:

```powershell
npm run dev
```

This uses Node's built-in HTTP server, no installation required. You should see **Local** `http://localhost:5173/` and at least one **Network** `http://192.168.x.x:5173/` URL if a suitable network is connected. If Windows Firewall blocks incoming connections, allow Node.js on your private network.

## Production build

```powershell
npm run build
```

Deploy the `dist/` folder. `vercel.json` sets the Framework Preset to **Other** and output directory to **dist** (not `public`). You can host on Cloudflare Pages or any static web host as well.

## Notes
The original logo file is in `assets/busy-bees-original-logo.png`. A small image cropped from the original is used for the favicon/header mark; the full original is displayed in the homepage hero.

This is an informational website design, not an official statement of current program offerings, tuition, enrollment openings, teacher qualifications, center facilities, or Facebook ownership.

# dubrovnikwalk.com — build notes

- Rebuild: `pip install markdown pillow && python3 build.py` → writes `public/` (Cloudflare output dir = `public`, no build command; see wrangler.jsonc). Bókun channel `f14c4660-6d26-4c93-ba58-3dad46c23e5b` (id 465089, created 18 Dec 2026).
- Content: `content/<lang>/NN-slug.md` (front matter: slug, seo_title, meta). EN master first; a language is published once `content/<lang>/` exists. Done: all 7 (EN, ES, FR, DE, IT, PL, RU; 18 Dec 2026). Conventions: ES tú, FR vous + run fr_nbsp.py, DE Sie, IT tu, PL ty. The guide has no PT.
- Product: `[text](#audio)` → Bókun experience `846835` (dubrovnikt1, 24 stops, ~2 h audio, start: Brsalje viewpoint by the Pile Gate facing Lovrijenac, end: Porporela breakwater by St John's Fortress). `&lang=` on non-EN pages.
- Cross-sell: Kotor (kotort1) exists in English only → Kotor block on EN home only. Split guide in preparation — not linked yet.
- touringbee.com product pages for dubrovnikt1: EN, ES, FR, DE, IT exist; PL and RU pages not found (18 Dec 2026).
- Facts verified 18 Dec 2026: shop.citywallsdubrovnik.hr (walls €40/€15 season, €20/€5 winter; Lovrijenac included), citywallsdubrovnik.hr FAQ (closed 25 Dec, winter 1 Nov–31 Mar, last entry = closing time), dubrovnikpass.com (winter 20/25/30; season 40/50/60 as published for 2026), dubrovnikcablecar.com (€30/€17, closed Dec–Mar, reopening 22 March), lokrum.hr 2026 price list (€30), libertasdubrovnik.hr (€2.50 on board, €1.73 1-hour), platanus.hr (€10/€15). Annual re-check: Dec 2027.
- Personal experience lines come from the "Authors' Personal Experience (video notes)" doc in the Dubrovnik Blog Drive folder; the guide script is not reproduced.
- Images: dubrovnikt1 promo photos (touringbee.com media) and stop photos p1–p24 from the guide's Drive IMG folder (our own product images, captured at ~560 px wide).
- QA: `python3 tools/qa.py public` before every push.
- Analytics: GA4 via Cloudflare Zaraz on the zone — no code in the site.

## Deployment (18 Dec 2026)
- Cloudflare Worker `dubrovnikwalk-com` (static assets from ./public), auto-deploys on push to main.
- Zone dubrovnikwalk.com on Cloudflare (NS nile/opal.ns.cloudflare.com set at Namecheap). Namecheap parking A/CNAME removed. Custom domains: dubrovnikwalk.com, www.dubrovnikwalk.com; redirect rule www → root (301). AI crawlers allowed.
- Zaraz: config imported from praguecastlewalk.com (GA4 G-VT08P699TS with hidden IP, TB click events, consent in 8 languages).
- Search Console: sc-domain:dubrovnikwalk.com verified by DNS TXT; sitemap.xml submitted (18 URLs discovered).

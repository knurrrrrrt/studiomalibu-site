# Note: bot protection vs. Malibu Live upload guard

The live domain currently answers `curl` with HTTP 429 plus a Vercel bot challenge.
Malibu Live's upload guard fetches the privacy URL over HTTPS and needs HTTP 200, so it
would stay red even after this page is published.

Action for Knut / the site owner: open bot protection (Vercel Firewall / Attack Challenge
Mode / bot rules) for `/apps/malibu-live/privacy/` before publishing.

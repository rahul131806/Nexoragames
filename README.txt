NEXORA GAMES — FRONTEND STARTER

1. Open index.html in a modern browser, or upload the folder contents to static hosting.
2. The site contains the 65 game titles supplied in the chat, category filters, search, individual game profile pages, cover-art loading from Steam's public CDN where a Steam app ID is known, and generated fallback artwork where an ID is not available.
3. Official store buttons use Steam search pages so visitors can check the publisher/store listing for the correct game and region. This project intentionally does not wire unverified third-party download mirrors.
4. OGAds button opens the supplied tracking URL with a unique aff_sub4 session value. This is NOT completion verification. For production unlocks, configure the exact OGAds postback URL in the publisher dashboard and implement a backend endpoint that validates OGAds postback parameters/signature and records conversions server-side. Never unlock based only on the visitor returning to the page.
5. Before production: verify every title's store listing, confirm image rights/availability, add a privacy policy, terms, cookie notice and contact details, and deploy with HTTPS.

OGAds tracking URL supplied by the site owner:
https://apptrck.org/cl/i/4owq51

Note: Some titles do not have a mapped Steam app ID in this starter, so they use a designed fallback cover. Replace those with publisher-authorized artwork after confirming the correct official listing.

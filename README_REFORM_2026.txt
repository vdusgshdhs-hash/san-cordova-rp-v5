SAN CORDOVA RP | WEBSITE REFORM EDITION 05+
9 December 2026

Ready-to-deploy Cloudflare Pages static website.
Upload this ZIP to the existing Cloudflare Pages project: san-cordova-rp
Public address: https://san-cordova-rp.pages.dev/

WHAT CHANGED
- The existing website Edition 05 is retained, including all images and pages.
- New "Reform" page with faction filters, search, individual details and article links.
- Draft SC-2026/12: 123 proposed charter rules for all 16 factions.
- 66 ethics statements; 12 general service rules; 6 joint operations; 6 application rules.
- FIB: only black official vehicles, designated plate F BI 00. If unavailable in the game, it is an RP-register designation.
- FIB internal division proposals: CID, ACD, ASU and OTG.
- Original 32 documents / 304 articles are retained, unchanged.
- ONLY Telegram social link: https://t.me/SanCordova
- Server access code: gcvh1s5y
- No backend, logins, databases or tokens required.

IMPORTANT LEGAL STATUS
All new amendments are only a PROJECT FOR REVIEW. They are NOT in force.
Article OZ-13 (OЗ-13) requires publishing a draft at least 48h before voting;
if approved, the final adopted text cannot enter into force until at least 24h after publication.
The website clearly shows that status and does not silently amend the old laws.

UPLOAD TO CLOUDFLARE
1. Open Cloudflare Dashboard > Workers & Pages > san-cordova-rp > Deployments.
2. Choose Create deployment, select Preview, and upload the complete ZIP without unpacking it.
3. Test home, Reform, FIB, Laws, Factions, search and mobile layout.
4. Create a Production deployment with the SAME ZIP.
5. Verify https://san-cordova-rp.pages.dev/#/reform and especially #/reform?unit=FIB

The ZIP root already contains index.html, app.js, styles.css, reform.css,
reform-ui.js, data/, assets/, etc. Do not upload a parent directory alone.
No deployment was performed automatically when this package was built.

STATIC QUALITY CHECK
- JS syntax validation (Node.js)
- Interactive browser validation, desktop 1440px and mobile 390px
- Search, filters, global search, original documents, FIB detail
- No JS errors in those tests; no mobile horizontal overflow in tested routes
- ZIP CRC and required file verification

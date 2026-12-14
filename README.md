# TELMCTiers V2

A responsive Minecraft PvP tier platform for Java and Bedrock, with PC and Mobile platforms and five testing kits: Sword, Axe, Mace, Spear and Crystal.

## Included
- Username + password accounts (Firebase Authentication uses a private synthetic email internally; users enter only usernames)
- Manual tester approval workflow
- Public approved-player leaderboard and player profile routes
- Firebase Firestore database rules
- SEO metadata, JSON-LD, robots.txt, sitemap.xml and Cloudflare Pages redirects

## Firebase setup
1. Create a Firebase Web App and paste its config into `index.html`.
2. Enable Authentication > Email/Password.
3. Create Firestore Database.
4. Publish `firestore.rules` in Firestore > Rules.
5. For an admin, create a document in the `admins` collection with the Firebase Authentication user's UID as the document ID. Do this manually in Firebase Console. Never expose admin credentials.

## Deploy to Cloudflare Pages
1. Upload all files in this folder to the root of a GitHub repository.
2. Connect the repository to Cloudflare Pages.
3. Framework preset: None; build command: blank; output directory: `/` (root).
4. After deployment, replace `YOUR-DOMAIN.pages.dev` in `index.html`, `robots.txt` and `sitemap.xml` with your actual public domain, then commit the changes.
5. Submit `https://YOUR-DOMAIN.pages.dev/sitemap.xml` in Google Search Console.

## Notes
- Username-only UI does not collect email addresses. Firebase Authentication's Email/Password provider requires an email-shaped identifier, so this site maps each username to an internal synthetic address. Users never type or receive mail at that address.
- There is no email-based password recovery. Add a trusted recovery process before opening public registration widely.
- Google indexing is not guaranteed and can take time. Client-rendered profile pages may be indexed less consistently than server-rendered pages.
- Do not publish service-account keys or private admin credentials.

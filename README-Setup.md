# iPhone Bridge Web App — setup (no Mac required)

## What it does
- The Remote Client sends a phone-number request to the SIM Host through a Supabase Realtime Broadcast channel.
- The SIM Host reviews the number and taps **Approve and open Phone**.
- iOS opens the Phone app with the number. The user must confirm/place the call.
- It does not remotely control a SIM, silently place calls, or relay cellular-call audio.

## 1. Create a free Supabase project
1. Visit https://supabase.com/ and create a project.
2. Open Project Settings → API (or API Keys).
3. Copy the Project URL and the public `anon` / `publishable` key.
4. This prototype uses Realtime Broadcast only; it does not create database tables.
5. In Supabase, make sure Realtime is available/enabled for your project.

Do not use a `service_role` or secret key in the browser. Use only the public anon/publishable key.

## 2. Publish on GitHub Pages
1. Create/open a GitHub repository named `iPhoneBridge-Web`.
2. Upload `index.html`, `manifest.webmanifest`, `service-worker.js`, and `icon.svg` to the repository root.
3. Commit the files.
4. In repository Settings → Pages, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish. The URL will look like `https://YOUR-USERNAME.github.io/iPhoneBridge-Web/`.

## 3. Configure both iPhones
1. Open the GitHub Pages URL in Safari on iPhone 6s and iPhone 18 Pro.
2. Paste the same Supabase Project URL, public anon/publishable key, and a private room code on both phones.
3. Use a long random room code (at least 12 characters). Do not share it.
4. On iPhone 6s choose **SIM Host** and tap Connect.
5. On iPhone 18 Pro choose **Remote Client** and tap Connect.
6. Send a test number. The SIM Host should receive it.

For an iPhone home-screen shortcut: in Safari tap Share → Add to Home Screen. Repeat on each device.

## Security / prototype limitations
- The room code is a shared secret for a small personal prototype, not a full authentication system. Anyone who knows it and has the public app configuration may join that channel.
- Do not use this prototype for sensitive communications or expose the room code.
- Broadcast messages are transient; both devices should be connected and the SIM Host page should remain open.
- iOS may suspend browser tabs in the background. Keep the web app open on the SIM Host while waiting for requests.
- A `tel:` link requires a user gesture and iOS confirmation. The app cannot dial silently.
- This is a prototype, not a production-grade secure calling system.

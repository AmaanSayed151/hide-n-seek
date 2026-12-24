# Setup (no card needed)

## Firebase
1. Go to console.firebase.google.com, create a project, and stay on the free **Spark** plan. Analytics is not needed.
2. **Authentication** > Get started > Sign-in method > enable **Anonymous**.
3. **Realtime Database** > Create database > pick the location nearest your players > start in locked mode.
4. Open the **Rules** tab, paste all of `database.rules.json`, and click **Publish**.
5. **Project settings** > Your apps > web icon `</>` > register. Copy the `firebaseConfig` values into the top of the script in `index.html`. Check that `databaseURL` is there.

## GitHub Pages
1. On github.com create a **public** repository.
2. **Add file > Upload files**: `index.html`, `manifest.json`, `sw.js` and the three icons, all at the top level. Commit.
3. **Settings > Pages** > Deploy from a branch > `main`, `/ (root)` > Save.
4. After a minute or two, open the `https://USERNAME.github.io/REPO/` link shown there.
5. In Firebase: **Authentication > Settings > Authorized domains** > add `USERNAME.github.io`.

## On each phone
- Android (Chrome): menu > **Add to Home screen**.
- iPhone (iOS 18.4+, Safari): Share > **Add to Home Screen**.
- Open from the new icon, allow precise location, and turn the volume up.

## First test (2 phones, outdoors)
Create a room, join from the second phone, set a 30 s head start and 5 min round. Check: blip every 30 s, sound, Pocket mode, tag, pause, and rejoin after closing the app.

## Good to know
- Do not press the power button during a round; use Pocket mode.
- If the host closes the app, nobody can pause or end the round until they reopen it.
- Hidden players are only hidden on screen; someone technical could read the database. Play with friends.

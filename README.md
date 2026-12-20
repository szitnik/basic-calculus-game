# Računska igra 🦄

A small, offline-capable math game for iPad (in Slovenian): addition and subtraction, for any child.

- On the start screen choose the level: **Do 5** (numbers and results 1–5) or **Do 10** (numbers and results 1–10).
- Each game has **10 exercises** (half addition, half subtraction). The child taps the correct answer.
- Pictures under the numbers help with counting, in rows of five (for subtraction, the "taken away" items are crossed out).
- Wrong answer: the button shakes and the child can try again. Only first-try answers earn a ⭐.
- After **5 correct answers**, a unicorn runs in under a rainbow: *"Odlično ti gre!"*
- At the end, a unicorn (gold medal / silver medal / heart balloon, depending on the score) shows
  *"Pravilnih odgovorov: X od 10!"*
- Sounds are generated in the browser. If the iPad has a Slovenian text-to-speech voice, the unicorn also speaks the messages out loud; otherwise the text is only shown.

Settings (number of exercises, when the unicorn appears) are at the top of the `<script>` in `index.html`:
`EXERCISES_PER_GAME`, `CELEBRATE_AT`.

## 1. Publish on GitHub Pages

1. Merge this branch into `main` (or skip this and pick this branch in step 3).
2. On GitHub, open the repository → **Settings** → **Pages**.
3. Under **Build and deployment** choose **Source: Deploy from a branch**, Branch: **main**, folder **/ (root)**, then **Save**.
4. After a minute the game is live at `https://<your-github-username>.github.io/basic-calculus-game/`.

> GitHub Pages on a free account requires the repository to be **public**.

## 2. Install it on the iPad as a full-screen app

1. Open the game URL in **Safari** on the iPad.
2. Tap the **Share** button → **Add to Home Screen** → **Add**.
3. Start the game from the new unicorn icon on the home screen. It opens full screen, without Safari's address bar.
4. Open it once while online; after that it also works without internet.

## 3. Lock the iPad to the game (Guided Access = kiosk mode)

One-time setup:

1. **Settings → Accessibility → Guided Access** → turn **Guided Access** on.
2. **Passcode Settings → Set Guided Access Passcode** → choose a code the child does not know (you can also enable Face ID / Touch ID to end it).
3. Optional, same screen: **Time Limits** (alarm/announcement when time runs out) and **Display Auto-Lock** → *Never* so the screen does not turn off mid-game.

Each time she plays:

1. Open the game from the home-screen icon.
2. **Triple-click the top button** (iPad 11" without home button) to start Guided Access.
3. Optionally circle areas of the screen to disable them (not needed here), and under **Options** turn off *Volume Buttons* / *Keyboards* / *Time Limit* as you prefer.
4. Tap **Start**.

Now the iPad stays in the game: home gestures, the dock, notifications and switching apps are blocked.
To exit: **triple-click the top button** again and enter the passcode (or use Face ID/Touch ID) → **End**.

### Extra (optional): restrict Safari to this page only
If you want an extra safety net outside Guided Access:
**Settings → Screen Time → Content & Privacy Restrictions** → turn on → **App Store, Media, Web & Games → Web Content → Only Approved Websites**,
remove the defaults and add your game URL.

### Tip for an update
When you change the game, bump the `CACHE` name in `sw.js` (e.g. `racunska-igra-v3`). The iPad picks up the new version after opening the game twice while online.

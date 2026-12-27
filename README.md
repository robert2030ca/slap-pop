# Slap Pop

A game for babies. Two giant smiling shapes fill the screen. Slap one and it turns into a new shape and colour with a soft chime. Put a hand on one and drag it around.

## Put it on your phone

Open the game's web address in the phone's browser, then:

- **iPhone or iPad (Safari):** tap the Share button, then **Add to Home Screen**.
- **Android (Chrome):** tap **Install app** when it pops up, or open the ⋮ menu and choose **Add to Home screen** or **Install app**.

It then opens from its own icon, full screen, and works without internet.

## For grown-ups

- Press and hold the **HOLD** button in the top corner for 2 seconds to open the menu (sound on/off, full screen).
- On iPhone, use **Guided Access** (Settings → Accessibility → Guided Access) to keep little hands from leaving the game.

## Files

- `index.html`: the whole game
- `manifest.webmanifest`, `icons/`: name and icon for the home screen
- `sw.js`: saves the game on the phone so it plays offline. Change `VERSION` in it when you update the game.

It needs to be served over `https://` (for example GitHub Pages) to install. Opening `index.html` straight from a folder plays the game but can't install it.

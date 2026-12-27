# Slap Pop

A game for babies. Two giant smiling shapes fill the screen. Slap one and it turns into a new shape and colour with a soft chime. Put a hand on one and drag it around.

## Put it on your phone

Open the game's web address in the phone's browser, then:

- **iPhone or iPad (Safari):** tap the Share button, then **Add to Home Screen**.
- **Android (Chrome):** tap **Install app** when it pops up, or open the ⋮ menu and choose **Add to Home screen** or **Install app**.

It then opens from its own icon, full screen, and works without internet.

## For grown-ups

- Press and hold the **HOLD** button in the top corner for 2 seconds to open the menu (sound on/off, full screen).
- The game ignores zoom, long-press and text selection. Android's back swipe stays in the game, and in the installed app on Android the screen won't rotate.
- The phone's own swipes (home, notifications, screenshots) can only be stopped by the phone itself:
  - **iPhone:** turn on **Guided Access** (Settings → Accessibility → Guided Access). In the game, triple-click the side button, then **Start**. Triple-click again and enter the passcode to leave.
  - **Android:** turn on **App pinning** (Settings → Security, or search Settings for "pin"). Open the app switcher, tap the Slap Pop icon, then **Pin**. On Samsung, also turn off **Palm swipe to capture** (Settings → Advanced features → Motions and gestures).

## Files

- `index.html`: the whole game
- `manifest.webmanifest`, `icons/`: name and icon for the home screen
- `sw.js`: saves the game on the phone so it plays offline. Change `VERSION` in it when you update the game.

It needs to be served over `https://` (for example GitHub Pages) to install. Opening `index.html` straight from a folder plays the game but can't install it.

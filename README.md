# Chess Arena

A chess game for the browser. Play a friend on the same device or online, or play the computer. Solve checkmate puzzles, review your games, earn points, and spend them on new boards, piece sets, win effects and sounds. You can install it on your phone's home screen, and it works offline.

**Play:** https://brenozlouzada-debug.github.io/chess/

## Features

- **Full chess rules:** castling, en passant, promotion, check, checkmate and stalemate. Games are also drawn by repetition, by the 50-move rule, or when neither side has enough pieces left to checkmate.
- **Variants:**
  - **Chess960:** the back row is shuffled into one of the 960 legal starting setups.
  - **King of the Hill:** you also win by getting your king to one of the four center squares.
  - **Three-check:** you also win by giving check three times.
- **Online:** play a friend on another device.
  - One player creates a game and shares its 8-character code or an invite link; the other types it in.
  - The two browsers connect directly through PeerJS, so no account or server is needed.
- **Computer opponent** in Easy, Medium and Hard mode.
  - The mode also sets how many hints and takebacks you get.
  - Easy warns you when your pieces are in danger.
- **Coach mode** for beginners: before you play a move that loses a piece, the coach explains why and shows the threat on the board. You can then pick another move or play it anyway.
- **Puzzles:**
  - Classic mode has 14 checkmate puzzles (mate in 1 and mate in 2).
  - **Puzzle Rush** gives you 3 minutes and 3 lives to solve as many of 83 mates as you can. It keeps your best score and a daily streak.
  - Every puzzle is checked by a solver.
- **Watch game with review:** replay a finished game move by move at slow, normal or fast speed.
  - A quick engine check marks blunders (??), mistakes (?) and inaccuracies (?!).
  - For each marked move it shows the move played in red and a better move in teal.
- **Save and load games** in PGN, the standard chess notation.
  - Copy a game, download it or share it.
  - Paste or open a PGN file to replay it with the review, or to play on from where it stopped. Chess960 games are supported.
- **Shop:** points come from games, puzzles, trophies and a daily bonus. You can spend them on:
  - 22 boards
  - 23 piece sets
  - 7 move-hint styles
  - 9 backgrounds
  - 6 checkmate win effects (confetti, the king shattering, a snow burst, fireworks and more)
  - 6 sound packs
- **Unique piece sets:** stained glass, holo foil, origami, blueprint, primary shapes, googly eyes, modern cones, nuts and bolts, space-age saucers, porcelain, and brass and pewter.
- **Winter collection:**
  - Candy cane, Pine & snow and Frozen lake boards
  - Snowcapped pieces and Snowflake move hints
  - A Snowfall background with falling snow, which stays still if your device is set to reduce motion
- **17 trophies** and win stats.
- **Also included:** move review, optional clocks, emote chat, a spectate mode with a classic game or two bots playing, and full screen.

## Install as an app

On the website you can add Chess Arena to your home screen. It then opens in its own window and works with no internet connection; only online games need the internet.

- **iPhone or iPad (Safari):** tap Share, then Add to Home Screen.
- **Android (Chrome):** tap Install app in the App section of the page, or Add to Home screen in the browser menu.
- **Computer (Chrome or Edge):** use Install app in the App section, or the install icon in the address bar.

## Files

- `index.html`: the whole game.
- `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable.png`, `apple-touch-icon.png`, `favicon-32.png`: the files that make it installable and let it work offline.

You can also open `index.html` directly in any modern browser. Points, unlocks and trophies are saved in that browser.

## Keys

- Left and Right arrows step through the moves.
- Home and End jump to the start or to the current position.
- F toggles full screen.
- Esc closes windows.

# Pee Force

A cartoon stickman browser game: aim your stream at targets, earn coins, and spend them on colours, effects and hats.

Everything is in one file, `index.html`, with no build step and no dependencies. Open it in a browser to play.

## Modes

- **Duel**: 2 players at once on one keyboard
- **Vs CPU**: solo against Sprinkler Bot
- **Party**: 2 to 4 players take turns
- **Online**: 1-vs-1 against a friend on another computer

Online play works anywhere the page is hosted (GitHub Pages, for example). One player creates a room and sends the 4-letter code; the other opens the same page, picks Play online and types it. The browsers connect directly (WebRTC through [PeerJS](https://peerjs.com/)'s free public service), so no server of your own is needed. A few strict networks, such as some school or office networks, block these direct connections.

When the game is opened as a claude.ai artifact, it uses claude.ai's live room feature instead.

## Controls

| | Walk | Aim | Pee (hold) |
|---|---|---|---|
| Player 1 | A / D | W / S | F or Space |
| Player 2 | ← / → | ↑ / ↓ | Enter or / |

Mouse or touch also steers Player 1: point to aim, hold to pee. Esc or the Menu button pauses.

## Maps

Backyard, Beach (strong wind), Snow peak (thick air), Rooftop (night), Moon base (low gravity). Each map has its own targets.

Coins and purchases are saved in the browser's local storage.

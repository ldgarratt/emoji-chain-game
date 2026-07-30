# Emoji Chain 🔗

A pass-and-play party game of dubious emoji logic. One device, 2–8 players, zero installs — it's a single HTML file.

**Play:** open `emoji-chain-game.html` in any browser (works great on a phone).

## Game modes

### 🏆 Longest Chain

Everyone secretly builds an emoji chain for a topic (e.g. *America* → 🔫🍔💰🦅🏈), then the group audits every chain anonymously, one emoji at a time. The author defends each pick, the group votes by show of hands.

- Emoji survives the vote: **+1**
- Emoji gets cut: **−1**

Spam at your peril. Highest score after 3/5/7 rounds wins.

### ⚡ Chain Reaction

Players take turns adding one emoji to a shared chain. Think the latest addition is a stretch? **Challenge it!**

- Group agrees it doesn't fit → the player who added it is out
- Group backs the emoji → the challenger is out

Each elimination brings a fresh topic. Last player standing wins.

## Rules of thumb

The banter is the game — always let the author defend their emoji before voting. Majority rules; the device holder just taps the result.

## Host it online

Rename the file to `index.html` and enable GitHub Pages (Settings → Pages → deploy from `main`). The game will be playable at `https://YOUR_USERNAME.github.io/REPO_NAME/`.

## Tech

Single self-contained HTML file. No dependencies, no build step, no server, no tracking.

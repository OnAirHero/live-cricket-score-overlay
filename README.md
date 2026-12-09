# OnAirHero live cricket score overlay for OBS Studio

OnAirHero adds a live scoreboard to your cricket or football stream. Its Chrome extension follows the match page you open, and its desktop app sends the graphics to OBS Studio. Cricket scores update ball by ball, so you can keep commentating while the scoreboard follows the match.

## Add a cricket scoreboard to OBS

1. [Download OnAirHero for Windows or Mac](https://onairhero.com/download). Open the app and choose **Add to Chrome** in the setup guide to install the companion extension.
2. Open the live match commentary on Cricbuzz or the live score page on Crex in Chrome. Keep that tab open during the stream.
3. Select **Stream this match** on the match card in OnAirHero. When the next ball arrives, look for **Live scores: Updated** in the app.
4. In your OBS scene, choose **Sources → + → Browser**. Paste the overlay URL shown at the top of the OnAirHero deck and set the source to **1920 × 1080**.
5. Place the browser source above your camera or video in the Sources list. Use **Transform → Fit to Screen** and check the score in the OBS preview before going live.

If the score stops moving, check that the match tab is still open and the extension shows the match as connected. The [cricket overlay setup guide](https://onairhero.com/guide/obs-cricket-score-overlay) covers camera setup and troubleshooting.

## Stream a football match

For football, enable football in the extension and open the match on SofaScore or FotMob. The overlay follows the match clock, goals and cards. Follow the [football overlay setup guide](https://onairhero.com/guide/football-score-overlay-obs) to connect the match to OBS.

Visit the [official OnAirHero website](https://onairhero.com) for downloads, overlay previews and product details.

## What changed

Every OnAirHero update, newest first: [CHANGELOG.md](CHANGELOG.md) (also at [onairhero.com/whats-new](https://onairhero.com/whats-new)).

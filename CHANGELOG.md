# OnAirHero changelog

Every update of [OnAirHero](https://onairhero.com), the live cricket and football score overlay for OBS Studio: TV-style scoreboards, player cards, 4 / 6 / wicket banners, AI commentary and match graphics for YouTube, Facebook and TikTok live streams. The app updates itself; the newest version is always on the [download page](https://onairhero.com/download). The same history, with every version, is at [onairhero.com/whats-new](https://onairhero.com/whats-new).

## Version 1.0.228 — 19 December 2026: Your own ticker, every goal scorer, and cams per output

- **New: Choose what the ticker says** — Match → Ticker: what it shows. Switch each part on or off, add your own lines, and use values like the score or your sponsor's name. Works in cricket, football and basketball.
- **New: Hide a cam on vertical only** — Open your vertical look in the Look designer, click Cam 1 or Cam 2 and turn off Show on vertical. The frame and name plate go there only; your landscape output keeps the cam.
- **Fix: Vertical look changes show at once** — Saving a vertical look while you are live now updates the vertical source in OBS straight away. Before, cricket streams had to refresh it by hand.
- **Football: Every goal scorer in the Host Show bar** — The Host Show score bar now names every scorer instead of “+1”. Long lists take more lines and smaller text, so no name is cut off.
- **Cricket: Over-end cards no longer get skipped** — When the score page jumps from 5.5 to 6.1, or the next ball comes quickly, the cards at the end of the over still show.
- **Fix: Player photos in front of the frame** — A frame picture on a player card no longer covers the player's photo. To put the frame on top again, use the Player photo switch in the Look designer.

## Version 1.0.220 — 17 December 2026: Football shortcuts, Stream Deck buttons and a steadier AI voice

- **Football: Keyboard shortcuts for football graphics** — Football → Keyboard shortcuts: Ctrl+Shift+F1 to F8 show or hide match stats, line-ups, momentum, the live pitch and player of the match, even with OBS in front. Change or switch off keys there.
- **Football: Stream Deck and Streamer.bot buttons** — Football → Stream Deck and Streamer.bot links gives one link per graphic with a Copy button. Put it on a Stream Deck Website button or a Streamer.bot Fetch URL action.
- **Football: Vertical keeps its own look with the Host Show** — With Host show as your main football screen, the vertical output now keeps its own vertical look. The Host Show changes the landscape output only.
- **Fix: AI voice keeps talking** — When Google's voice models reach their daily limit or are switched off, the AI commentary moves to the Gemini Live voice instead of going quiet.

## Version 1.0.220 — 17 December 2026: Cards after every over, and crowd sounds on 4, 6 and W

- **New: Cards after every over** — Graphics → Smart → Cards after every over shows the batting, bowling and partnerships cards one after another when an over ends. A card with nothing yet is skipped.
- **New: Crowd tracks on a 4, 6 or wicket** — Tick Play on 4 / 6 / wicket on any crowd track, built-in or your own, and set its level. It plays with the event sound and fades out after a few seconds.
- **Cricket: Toss in the status line** — Look designer → Status line → Toss shows the toss after the run rates. Toss wording can read TEAM OPT TO BOWL, on the toss card too.
- **App: Move runs and balls on player cards** — In the Look designer, the runs and the balls on player cards move with their own X and Y, in the preview and in OBS.
- **Football: Hide goals from other matches** — Football → What is on screen → Show goals from other matches: turn it off and goals in other matches no longer pop up on your stream.
- **Football: Steadier FotMob, goal pop-up off your cams** — Scores keep coming when FotMob's page asks for a check, and the GOAL pop-up no longer covers your cams.
- **Cricket: Crex breaks, player profiles and speed** — On Crex, drinks and innings breaks show their screens again, batting hand and bowling type are back, and the last ball of an over keeps its speed.
- **Cricket: New batter card, runs per over and worm** — The new batter card shows the live score in big tiles when no career figures come. Runs per over and the worm no longer freeze on Crex once the extension updates.
- **Fix: Steadier overlay** — The overlay no longer goes blank, change-of-ends cards follow your look's timing, the speed box never shows empty, and a stat card on a cam keeps your face cam in view.

## Version 1.0.220 — 17 December 2026: Design a look on Free, and a side rail in the deck

- **New: Design your own look on Free** — Free streamers can open the Look designer and design one look as often as they like, with a live preview. Putting it on stream, exporting and more looks are Pro.
- **App: Every section in a side rail** — The deck's sections are listed down the left, with Settings always in view, and More links is shorter. On a narrow window they wrap into rows, so nothing is hidden.
- **Football: Match simulation and a new default look** — Video & cams → Match video → Match simulation now works for football. The default football look (no Pro kit) gets a lit score band, glass panels and team-colour stripes.
- **Cricket: Bowler card, speed and win bar fixes** — The bowler card shows the bowling type and only that bowler's own speed. The SPEED piece goes off by itself. The win bar works on Crex's new page once the extension updates.
- **Cricket: A teams and stat cards** — England A and India A, women's sides included, show with their own names and flags. A vertical-only stream follows the vertical look's stat card timing.
- **App: Crop player pictures** — Crop a player's picture in the player cards, and put the player tag outside the card.
- **Fix: Steadier app and licence** — Write my YouTube title no longer blanks the app, and a panel that breaks shows Try again in its place. Freeing a PC on My subscription now takes Pro off that PC within minutes.

## Version 1.0.220 — 17 December 2026: Basketball is here

- **New: Basketball: NBA, WNBA, college and more** — Stream basketball as an unofficial watch-along with a live score that updates by itself. Open the game on NBA.com, ESPN or SofaScore in Chrome with our extension, or pick an ESPN game in the app.
- **New: A full basketball broadcast** — A full-screen layout with your video window and up to two cams, quarter scores, leaders and game flow, plus before tip-off, break and final screens.
- **New: A card for every play** — Baskets, threes, dunks, free throws, blocks, steals, fouls, timeouts and subs each get their own card. Big moments get animated banners: runs, lead changes, ties and clutch time.
- **New: Basketball polls, predictions and your own look** — Chat polls start by themselves (who wins, who scores next, a three in the next 2 minutes, overtime) and viewers predict the final score. Pro: move and style every basketball card in the Look designer.

## Version 1.0.220 — 17 December 2026: Vertical looks, and Pro looks in football

- **New: Vertical looks for Shorts, TikTok and Reels** — Pro: stream a 1080x1920 look on a second OBS source beside your normal one, for cricket and football. Look designer → Outputs: Landscape only, Landscape + vertical or Vertical only.
- **New: Stream layout on the Live page** — See which layout is on and switch it from the Live tab (cricket) or the Match tab (football). A new guide with pictures shows the OBS set-up for vertical streams.
- **New: Pro looks in football and vertical** — The Pro looks gallery now shows every kit on cricket, football and vertical 9:16. Look designer → Start a new look → Your Pro look · vertical 9:16 gives you its vertical version.
- **Fix: Football text on light Pro kits** — Scorers, league table, shots card, clock and the subs, card and VAR banners now read clearly on the broadcast and mono Pro kits.

## Version 1.0.220 — 17 December 2026: Score format, Test days, own scorecards and more

- **New: All-out scores as 379/10** — Look designer → score band → All out: show an all-out total as 379/10 or 379-10 for either team in any match. Off by default, nothing else changes.
- **New: Test day, session and DRS** — Add the Test day piece (day, session, overs left in the day) and the DRS reviews left piece (3 in Tests, 2 in ODIs and T20s). Both update by themselves.
- **New: Text that always fits its box** — THIS BALL never spills out of its box. Text fit (margin, smallest, biggest, one or two lines) for tiles, THIS BALL and stats; each stat tile can keep its own size.
- **New: Player pictures: zoom and move** — Each player card has its own photo zoom and left/right/up/down, for normal, cut-out and slim pictures. On cut shapes the photo and tag can break out of the box.
- **New: Bigger moments** — WICKET in the out batter's dimmed box, a big glowing FOUR!/SIX!/WICKET! in THIS BALL, five new player-box animations, match-end congratulations, test buttons for 100/150/200.
- **New: Exact stat-card timing** — Look designer → Stat cards → Every stat card → A new one every (s): one card every N seconds, on for its own time, nothing in between.
- **New: Crop like OBS, place the chat** — Alt+drag a side to crop, Shift+drag to stretch, on cards and video/cam windows. Drag and size the chat on screen with the mouse.
- **New: Own batting and bowling cards** — Theme → Batting & bowling card: your own picture, GIF or video background with the live rows placed where you want. Pre-match pages get backgrounds, fonts, frames and motion.
- **New: Next batters, real photos, crests, camera help** — A Next batters graphic, a Prefer real photos switch, one crest per country for A, U19 and Women teams, and a clear reason with Try again when a cam can't start.
- **Football: Guests in the Host show** — Share the host camera with one or two guests: side by side, stacked or one big plus two small, each with its own camera, name strip and on-air glow.

## Version 1.0.220 — 17 December 2026: Two football matches on one stream

- **Football: A second score bar** — Two matches open in Chrome? Turn on Football → A second score bar: the other match's score and clock show under the main bar and light up for its goals.
- **Football: Second score bar: your place, size and look** — Next to the two matches: one button to show it, then where it sits (by the main bar or any edge or corner), its size and look. It works on the Host Show too.
- **Fix: No more jumping between matches** — With two match pages open, the overlay used to switch between them every few seconds. Now the newest one is the main match, and the deck can swap them.

## Version 1.0.220 — 17 December 2026: Style every part of the stat lines

- **New: Delay graphics up to 2 minutes** — Video well behind the live score? Delay the graphics by up to 120 seconds: score, goals, cards, subs, VAR, stats and the live pitch all wait for your video.
- **New: Every part of the stat lines** — In the status line, partnership, last wicket, recent balls and ball speed cards, the figures, details, rate names, over labels and ball chips each get their own font, size and colour.
- **New: Frames round your text** — Put a square, rounded, pill or slanted frame round the team name or any text piece. It grows and shrinks with the text.
- **New: Left or right-handed** — Every few seconds the player tag shows how the batter bats and how the bowler bowls (e.g. LEFT HAND BAT), then goes back to ON STRIKE.
- **New: Stat cards anywhere** — Look designer → add "Stat cards (own place)": the partnership, worm and other stat cards then show in that box, anywhere and at any size, instead of on the match video.
- **New: Take parts off a stat card** — Look designer → Stat cards → Take off: hide the title bar, player pictures, team logos, labels or numbers on one stat card or on all of them.
- **Extension: FotMob matches found again** — FotMob changed its match addresses, so the extension stopped picking up FotMob matches. They are found again (update the Chrome extension).
- **Football: A livelier 3D live pitch** — The teams move up and down with the play and the ball keeps moving. Goals bring a celebration and a kick-off; cards and VAR stop play for a moment.
- **Football: See-through football screens** — With Background set to See-through, the football pre-match, half-time and full-time screens and the Host Show drop their stadium too: only the panels and your cams show over your own OBS background.
- **Fix: Head-to-head card: full league names** — In a narrow head-to-head card, the competition now has its own line under the date, so a long league name is no longer cut after a few letters.

## Version 1.0.220 — 17 December 2026: Women's team codes and your own commentary

- **Fix: Women's team codes** — Short women's team codes such as SA-W now show the right team: South Africa no longer appears on both sides.
- **Fix: Your commentary, your stream** — The AI commentator no longer mentions or advertises OnAirHero on your stream; it plays your own shout-out instead, if you set one.

## Version 1.0.220 — 17 December 2026: Football Host Show fixes

- **Fix: Host Show side panel** — Every card now comes round while a poll or a prediction runs, the away line-up included.
- **Fix: League table** — A table card always shows both clubs of the match, even when they are far apart and the card is small.
- **Fix: Slanted text** — Italic team and player names are no longer cut at the last letter.
- **Fix: Text colours** — A colour set on a text piece now reaches every word in it, player tags and stat chips included.
- **New: THIS BALL box** — Hide the word beside the figure (RUN, FOUR …): the number grows to fill the box, and long words fit on two lines.
- **New: Your logo per look** — Hide your logo on a look, or show it without its text.
- **New: Move the team logos** — Drag the team logos in the score band: both move together, mirrored.
- **Fix: Colour codes** — Hex colour codes can be typed or pasted in the look designer.
- **New: Crop like OBS** — Hold Alt and drag a card's handle in the look designer to crop it, like a source in OBS.
- **New: Milestone celebrations** — A batter's 50, 100, 150 and 200, and a bowler's 3, 4 and 5 wickets, now get a milestone card: the player's photo, their figures and a congratulations line.

## Version 1.0.220 — 17 December 2026: Football Host Show, 3D live pitch and Arabic commentary

- **App: Football Host Show** — A full-screen football show in the club colours: your camera big, a side panel that changes by itself, and full-screen goals, red cards and VAR. Football page → Host show.
- **App: Your own look, no real badges** — Switch off real club badges and player photos and the show uses plain emblems. Two white kits still give a coloured screen, and a line-up that is not confirmed yet says PREDICTED.
- **App: Live pitch in 3D** — Both elevens as 3D players on a floodlit pitch. Pick the camera, player size, crowd and boards, a light mode for slower PCs, or switch it off. Football page.
- **App: Arabic football commentary** — The AI football commentator can now speak Arabic.
- **App: Move the OnAirHero badge** — On the Host Show the badge can sit at the top left, middle or right of the big window.
- **App: Italian** — The app and the overlays are now available in Italian (beta).
- **Fix: Goal screens** — The scorer's name goes on the goal screen as soon as it arrives, and an earlier goal is never shown again with its scorer when a new goal has no details yet.
- **Fix: Football screens** — Long club and player names shrink instead of being cut, the goal-elsewhere alert no longer covers the panel title, and the demo match leaves the screen as soon as you switch it off.
- **Fix: No league names** — With the competition switched off, no league name shows on the table, past meetings, alerts or ticker.
- **Extension: SofaScore and FotMob** — A SofaScore match link works without #id: in it, and FotMob's league table and other live scores load again.

## Version 1.0.220 — 17 December 2026: Cleaner match names and a scenes hint

- **App: Clean match names from Crex** — Match names no longer end in “Info, Weather Report, Pitch Report & Playing XI”, “summary” or “scorecard” on the overlay and in the stream description.
- **App: Why scenes may not change** — Video & cams now says when “Change scene by itself” has fewer than two scenes ticked, or when your look places everything the same in every scene.

## Version 1.0.220 — 17 December 2026: Style every piece of text

- **App: Look designer: style each piece of text** — Give the main score, the overs, THIS BALL, the tile labels and numbers or a player's name its own font, size, colour and background, or move it inside its card. Card → Text pieces.
- **App: Your own background on the stat cards** — Partnership, match situation, worm, team XI and the other stat cards can have your picture, GIF or video behind them, and their own text style. Look → Stat cards.
- **App: A video behind any card** — A card's background can now be a short video (WebM or MP4), as well as a picture or a GIF.
- **App: Big face cam behind the graphics** — Make a cam window as big as you like and switch on Graphics on top: the score, player cards and stats are drawn over it. You can now also switch the match video window off.
- **App: Stat tile names fit on one line** — A long tile name such as BALLS LEFT shrinks to fit in a wide font instead of running into the number.
- **App: Weather and pitch report before the match** — The pre-match show now has the forecast at the ground for the start, and your own pitch report. Type the report under Live → Pre-match show; set either to 0 seconds to switch it off.
- **App: More motion: text, numbers and stat cards** — Give any text piece an entrance (pop, roll, type on…) and a loop (glow, pulse…), let numbers roll or flip when they change, and pick how each stat card comes in and goes out.
- **App: Drag text on the preview, and stat card layouts** — Drag a picked text piece on the preview to move it. Each stat card can have its own place, size and time on screen, or leave the rotation. The pre-match show can take your look's colours.
- **App: Animated weather and pitch scenes** — The weather icon moves (drifting clouds, rain, turning sun), the temperature counts up and the pitch report comes in sentence by sentence.

## Version 1.0.220 — 17 December 2026: Break pages in your look's colours

- **App: Your colours on the break and rain pages** — In the Look designer, set Panel colours to "This look's colours" on the Break, Innings break or Result page. The stadium picture, rain and live layout stay as they are.

## Version 1.0.220 — 17 December 2026: Every scorer and the whole bench

- **Football: Every scorer stays readable** — With four or more scorers, the team card and the score bar now show every one, and a player's goals share one line. No name is cut off.
- **Football: The whole bench in the line-up** — The line-up lists every substitute, not only the first nine.
- **Football: The live table counts the match once** — In some leagues the live league table gave the winning team three points too many. It now checks whether the match is already counted. This arrives with the next Chrome extension update.
- **App: Bigger pictures and clips in the Look designer** — Pictures and GIFs can be up to 12 MB and videos up to 32 MB. A video chosen for 4, 6 or WICKET is now kept when you save, and travels with an exported look.

## Version 1.0.220 — 17 December 2026: Help when setup gets stuck

- **App: Stuck on a setup step? Help in one tap** — If a step of the setup guide doesn't work for 3 minutes, it offers help on WhatsApp. The message says which step you are on, so you get the right fix straight away.

## Version 1.0.220 — 17 December 2026: Football substitutions done right

- **Football: Line-ups follow the substitutions** — When a player comes on, he takes the place of the player who went off in every line-up and on the pitch, with a small arrow. A player sent off is marked red.
- **Football: A proper substitution card** — Each change shows who came on and who went off, with numbers, pictures and the minute. Two or three changes at once come in one card.
- **Football: FotMob matches are found again** — FotMob changed its site this week and matches were not picked up. The Chrome extension reads them again.

## Version 1.0.186 — 3 December 2026: Offers count down in your time

- **App: Lifetime offer shows the time left** — During a sale, the Lifetime offer on the home screen now counts down live and shows when it ends in your own time zone. The arrow makes it one small line.

## Version 1.0.181 — 1 December 2026: Football line-ups the right way round

- **Football: Left and right no longer swapped** — Line-ups showed every line mirrored: the left back on the right, the left winger on the right. Each player now stands on his own side, on every pitch and from every score source.

## Version 1.0.179 — 1 December 2026: My scenes match your look

- **Football: My scenes show the real free space** — With the score bar at the bottom, the scene editor now draws it at the bottom and the team or player cards at the top, as on stream. A note says when a part covers them.

## Version 1.0.176 — 29 November 2026: Delay on the score, innings 4s / 6s and the last wicket's score

- **Cricket: Delay graphics now delays the score** — Settings → Delay graphics now holds the cricket score and the 4 / 6 / WICKET banners for the seconds you set. Before, the score showed at once.
- **Cricket: 4s / 6s tile counts the whole innings** — The tile added up only the two batters at the crease. It now counts every batter of the innings.
- **Cricket: Last wicket shows the batter's score** — LAST WKT now adds the out batter's own runs and balls, next to the team score and the over.
- **Cricket: Banner sound as long as the banner** — Set a 4 / 6 / WICKET banner's seconds on screen in the Look designer and its sound now lasts the same time.

## Version 1.0.173 — 28 November 2026: Football update: live pitch, match pressure, more from FotMob

- **Football: Live pitch** — Both teams in their formations on one pitch, moving with the play, with every shot where it was taken. In Graphics control, the side panel and your scenes.
- **Football: Match pressure** — A chart of who is on top: the last ten minutes, the whole match, possession, shots and expected goals.
- **Football: Player comparison** — One player from each side, number against number: goals, shots, passes, duels. It moves through forwards, midfielders, defenders and goalkeepers.
- **Football: Other live scores and goals elsewhere, on every source** — Other live scores, and goals and red cards from other grounds, now work when your match is on FotMob, followed from ESPN or run by hand.
- **Football: More cards on FotMob matches** — League table, head to head, coaches, team form, shots, top rated, player profiles and player of the match now fill in from FotMob too, with the new Chrome extension.
- **Football: A different time for each card** — In a rotating panel, give any card its own time on screen. The editor also marks the cards that have no data for the match on air.
- **Football: Keyboard keys for a hand-run match** — Football → Manual score → Keyboard keys: goal, yellow and red card for each team, kick-off, half time and undo, from the keyboard.

## Version 1.0.171 — 28 November 2026: Full scorecard pages, series graphics and FOUR / SIX every time

- **Cricket: FOUR, SIX and WICKET play every time** — The animation no longer goes missing. It also plays over a match video added as an OBS source, and when two balls arrive together.
- **Cricket: THIS BALL like Crex** — Graphics → THIS BALL style → Crex-like: a dark box with the result in gold that flashes on a 4, 6 or wicket, and the over as round balls.
- **Cricket: All partnerships page** — A new Graphics button shows every partnership of the innings: the two batters, what each made, and the stand's runs and balls.
- **Cricket: All four scorecards, and their text size** — 1st innings batting and bowling cards, so all four show at the end. Graphics → Scorecard text size makes every full page bigger or smaller.
- **Cricket: Points table, Team rankings and Next match** — Three new series pages on the Graphics tab. They need the match open on Crex and the updated browser extension.
- **Cricket: AT THIS STAGE in a chase** — See what the side batting first had made after the same number of balls. It shows in MATCH CENTRE and on the chase cards, and as a tile in the Look designer.
- **Cricket: Look designer: text size, crop, stretch and parts** — Any card's text up to 200%, crop or stretch any card, and switch off single parts like the THIS BALL heading. Your ON STRIKE tag stays.
- **App: Look designer: put layers in front or behind** — Drag a layer up or down in the Layers list, like in OBS. Higher in the list is in front. The ▲ ▼ buttons do the same.
- **Cricket: Customise each 4 / 6 / WICKET** — Look designer → Motion: each of 4, 6 and WICKET gets its own time on screen, word, font, text size, colours, place and size, and a picture, GIF or video behind it.
- **App: Stat cards keep rotating, and a crowd sound note** — Stat cards no longer stop rotating during a match. The Sounds tab now says what to tick in OBS when the crowd sound is missing on the stream.

## Version 1.0.169 — 27 November 2026: Black Friday offer, AI Help guide and cleaner error reports

- **App: Black Friday: Pro Lifetime offer** — The Lifetime offer now shows under the top bar for Free, monthly and yearly streamers. Pay once, no renewals. It ends 5 Dec. Hide it with ✕.
- **App: Step-by-step guide for AI Help** — Settings → AI Help has a new guide button: how to link ChatGPT or Claude, with pictures.
- **App: Cleaner error reports** — Errors from browser extensions on the overlay page are no longer counted as OnAirHero errors.

## Version 1.0.167 — 25 November 2026: Bowling card, A sides and background sound fixes

- **Cricket: Bowling card button** — Show every bowler's overs, maidens, runs, wickets and economy from the Graphics tab, in Classic, Hero and Arena.
- **Cricket: A sides keep their own name** — PAK-A, Pakistan A and Shaheens are their own team with the country flag. A PAK-A match no longer shows Pakistan on both sides.
- **Cricket: Real dots and maidens on the bowler card** — They always showed 0. They now come from the ball-by-ball log.
- **Cricket: A click no longer moves a card in the Look designer** — A click only selects. A card moves once you drag it.
- **App: Background sound ready to loop** — The two stadium sounds now come ticked. The Sounds tab says when the loop is off: press Loop to play it on the stream.
- **App: Background sound in a browser tab** — Overlay open in a browser tab? The background sound now starts on your first click instead of staying silent.

## Version 1.0.167 — 25 November 2026: Look designer: much more to design. AI Help (beta). Ball speed

- **Cricket: Stats and match centre as separate pieces** — In the Look designer, place This ball, This over, the tiles, win chance, partnership, last wicket and recent balls as cards of their own. Player cards can be slim.
- **Cricket: Your own frames, shapes and borders** — Put a frame picture on any card, the match video and your cams. Cut the corners, use a two-colour border or keep a card text-only.
- **Cricket: A place per scene, pages and moving pictures** — Give a card its own place in each scene. Set the background of the pre-match, break and result pages. Team-colour cards, team logos, GIFs and short videos as pictures.
- **Cricket: 4 / 6 / W and stat cards on your camera** — When your camera is the big window, open Look designer, Layout and pick Cam 1 or Cam 2. Banners and stat cards then show on your camera.
- **Cricket: Type the ball speed yourself** — No speed from the score site? On the Live tab enter it, e.g. 140.3, and press Show. Your unit (km/h or mph) is remembered.
- **App: AI Help: run your deck from ChatGPT or Claude (beta)** — A new AI Help tab explains it. Link your deck and ask for changes or a whole new look from a screenshot. Pro, switched on account by account during the beta.
- **App: Look slots: 2 looks free, more for 1 credit each** — Keep 2 looks free. One more look costs 1 credit, bought once and yours for good; the app asks first. Looks you already have stay free. Lifetime now gets 5 free credits once, not one a month.
- **Football: The match clock no longer jumps** — With FotMob or the backup source the clock could step back and forward by a few seconds. It now runs smoothly, also with a graphics delay.
- **Football: SofaScore works in every language** — Match pages opened in Spanish, Italian and other languages were not recognised. Update the Chrome extension to get this fix.
- **Football: New card: goals and red cards elsewhere** — Add it to a panel: it appears when a goal or red card comes in from another big live match, and a rotating panel turns to it at once. Needs SofaScore.

## Version 1.0.143 — 14 November 2026: Football: free panels in your scenes; cricket: score band in pieces

- **Cricket: Split the score band into three pieces** — In the Look designer, split the top band into batting team, middle and bowling team, and move each on its own. Add a copy of the score anywhere, e.g. mid-screen for Shorts or TikTok live.
- **App: Accept the Terms before you go live** — A short screen explains how to use OnAirHero on your stream, with a ready-made disclaimer for watch-along streams. Tick both boxes once; it comes back only when the Terms change.
- **Football: Free panels: every card is a box of its own (Pro)** — In My scenes, add line-ups, stats, table, player profiles and more as panels: any place, any size, one card or several taking turns. Hide or move the score bar and team cards per scene.
- **Football: Line-ups you can read, other live scores, fuller player profiles** — Bigger player names and ratings, your own colours, font and pitch colour. A panel for other live scores (ticker or list). Player profiles show passes, shots, dribbles and duels as done/tried.
- **App: Cam without the name plate** — Video & cams: untick "Show the name plate under the cam" and the camera fills the whole window.

## Version 1.0.141 — 13 November 2026: Football: line-ups, your own scenes, free hand on breaks

- **Football: Both line-ups on one pitch** — New card in Graphics control: the two teams on one pitch, each player in his formation place, with pictures and ratings. You choose the sizes and how long it stays.
- **Football: A player's card in one tap** — Under Player cards the teams are laid out as they line up. Tap a player to open his card: picture, rating, today's numbers and what he did in the match.
- **Football: Your layout at half time and full time** — Under Graphics control, Break screens, choose Keep my layout and nothing takes over on a break. Or tap Back to my layout now whenever you want.
- **App: Scenes of your own** — Under Video & cams, My scenes, draw up to four layouts: drag the match video, your cams and the panels where you want them, at any size. Break screens can show a bigger cam too.
- **Football: Goalscorers in the score bar** — The score bar lists each team's scorers and minutes. You can also switch off the stats panel, side panel or team cards, and show cards larger for phones.
- **Football: Shirts, deeper player stats, your stats rows** — Line-ups can show shirts with numbers. A player's card now has up to ten numbers (passes, duels, xG and more). Pick which match stats rows show, make them larger, and trim the score bar.

## Version 1.0.141 — 13 November 2026: Steadier live scores

- **App: Scores that keep coming** — If the match page in Chrome stops sending the score, OnAirHero keeps reloading it, and opens the match again in a new tab if that tab went to another page.
- **App: Test scores fit the top bar** — In a Test, a score with the first innings, like 434-9 & 67-3, now fits in the top bar instead of running under the overs.
- **App: Keep your layout still** — Under Video & cams, Scenes, choose Keep this layout and the video, cams and score stay where they are for the whole match. Once you set this, a Pro look no longer changes it.

## Version 1.0.134 — 12 November 2026: Player picture packs

- **App: Player pictures for a whole team** — Give every player of a team a drawn figure in the team's colours, in one of five styles. Find it under Player pictures on the Football tab and with the team photos for cricket.
- **App: OnAirHero Credits** — 1 credit gets 1 team pack, and the pack is yours to keep. Buy credits in your account at my.onairhero.com. Pro includes 1 free credit every month.
- **App: Free packs and your own colours** — India, Pakistan, Brazil and Argentina are free for everyone. For a club with its own kit, turn on Use my own colours.

## Version 1.0.134 — 12 November 2026: Football players and producer tools

- **Football: Player ratings on the line-up** — Each player's rating shows beside his number on the pitch, with the coach and the bench under it.
- **Football: Top rated card** — A new card in the side panel shows the best-rated players of the match.
- **Football: Player cards** — On the Football tab, tap any player to show his card on the overlay: number, position, rating and today's numbers.
- **Football: Goal banner with the scorer's tally** — From a player's second goal the banner shows 2 GOALS TODAY, and HAT-TRICK on the third.
- **Football: Player of the match** — A card on the full-time screen, and one button to show it as a player card.
- **Football: Graphics control** — Put any card on screen when you want it, keep or hide it, switch rotating cards off and choose how long they stay.
- **Football: Manual score** — Run a match no site covers by hand, or fix the score and clock of a live one.
- **Football: Shots and average positions** — Two new cards: shots so far with the latest attempts, and where each team's players have stood on the pitch.
- **App: Easier to find where a licence key goes** — The Enter licence key button in the top bar is larger and stands out.
- **Cricket: AI pictures in five styles** — Pictures made with your AI key are now drawn figures in the team's colours, in a style you choose, not look-alikes of real players.

---

Questions or a feature request: [support@onairhero.com](mailto:support@onairhero.com) or [WhatsApp](https://wa.me/447428325360).

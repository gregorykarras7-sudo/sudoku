# Sudoku


**v1.3.2:** 🏆 **Leaderboard win prompt** — after a win the game asks if you want to save your score to the leaderboard; Yes lets you fill in your username (prefilled if you have one), saves it and puts you on the board; No thanks and nothing is published. Asked every win, even if you're already on the board. Your best solve times go on the board too — 🏅 fastest time overall, with your best per difficulty (Easy/Medium/Hard/Expert) kept on the entry. Leaderboard medals: 👑 1st, 🥈 2nd, 🥉 3rd, 🏆 for the rest.
**v1.3.1:** 📧 Support & Suggest forms also send a backup copy to the PopMash backup folder.
**v1.3.0:** 🔊 **Narrator learns How to Play + Rules** — tapping Narrate on the welcome now speaks How to Play, Rules and Good to Know in full (not just the slide on screen); flipping slides no longer stops it, a stuck/silent utterance is skipped after ~8s so narration keeps going, and poor network voices fall back to the device default voice.

**v1.2.9:** 🩹 **Freeze fix** — the 🔊 Sound toggle repainted its label on every page change, which retriggered itself forever and could freeze the game blank on open. It now only touches the page when the label actually changes.

**v1.2.8:** 🔊 Narrate fixed on phones (Android Chrome was cancelling the speech before it started) + 🔊 Sound: ON/OFF master switch on the main window — music and effects at a comfortable volume, remembered; Narrate still speaks when tapped.
**v1.2.6:** ❤️ Donate button at the bottom — popmashgames@gmail.com, with a thank-you message: it helps keep these games free and supports local families in the developer's area.
**v1.2.5:** 💬 Support & Feedback + 💡 Suggest a Game popups fixed — real buttons (not mail links), direct tap handling, centred form that always shows; Send auto-emails popmashgames@gmail.com with thank-you.
**v1.2.5:** 👋 Welcome slides — Welcome, How to Play and Rules, with Skip.

**v1.2.3:** 💬 Support & Feedback + 💡 Suggest a Game popups with fill-out fields; Send automatically emails popmashgames@gmail.com and shows a thank-you message (email/copy fallback if auto-send fails).

Sudoku you can play on any phone — daily puzzle, four difficulties, and race-a-friend rooms with live progress bars.

**Play:** https://justsudoku.pages.dev/

**v1.2.3:** 📧 Support & suggestions now go to popmashgames@gmail.com.


## Features
- Easy / Medium / Hard / Expert — every puzzle generated with a unique solution
- 📅 Daily puzzle with streak and shareable result
- 🌐 Race a Friend: create a room, send the invite link, same puzzle, live progress bars, first to finish wins, chat emotes, rematch
- Notes/pencil mode, hints that explain, mistake counter, timer, pause
- Resume saved games (kept 7 days), stats, best times, race record
- Installable PWA, works offline after first load, auto-updates on refresh

Single-file app (`index.html`), no build step. Race rooms use public MQTT relays.

**v1.2.7:** 🔊 Narrate button in How to Play / Rules (and the welcome slides) — tap to hear the rules read aloud, tap again to stop.

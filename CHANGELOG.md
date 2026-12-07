# Nova Gold Desk - what's new

Get the latest installer from your Gumroad library: https://sparkgriddev.gumroad.com/l/nova
To update, unzip the new installer and run "Install Nova" again. Your settings, licence key and trade history are kept.

## 1.5.4 - 8 December 2026

- "Why no trade today" is shorter: the top 3 reasons show, and the rest open with "Show more reasons". Similar reasons are grouped into one line with a total, and no reason is cut off mid-sentence. The three columns line up evenly.
- The chat subtitle ("Ask anything · voice replies") is shown in full.
- If another program is using Nova's address (127.0.0.1:8765), Nova now names that program and offers to close it, instead of only saying "Nova stopped while starting".

## 1.5.3 - 8 December 2026

- Reliable restart: after an update, opening Nova always loads the new version, and reopening her while she is still closing no longer shows "can't reach this page".
- Japanese: the romaji now sits right above each kanji word, and readings are more accurate.
- Nova answers what you actually ask, whether you write in Japanese, in romaji or in English; only clear gold requests run the analysis.
- Better conversation memory: she remembers more of the chat and understands follow-ups like "why?".
- Faster first answer: Nova warms up her language models in the background when she starts.
- News: the official US jobs and inflation calendar (BLS) works again, with a saved copy as backup; Fed event names are tidier.
- Fixes: the avatar animation can no longer freeze, the journal lists trades in the right order, and the "Nova today" tile and the chat logo are no longer cut off.

## 1.5.2 - 7 December 2026

- Faster voice: Nova understands what you say in about 5 seconds instead of 13.
- Voice in the chat: what you say to Nova and her spoken replies now appear in the chat box, just like typed messages.
- History: a new History button in the chat reopens or deletes earlier conversations. New starts a fresh chat and keeps the old one in History. Conversations are kept on your PC only.
- Journal times: each trade shows when Nova entered, when she took half profit, and when the trade closed, with how long it was held. The spreadsheet download has a Closed column.
- The chat window no longer cuts off the close and Send buttons on smaller screens.
- Better chat in other languages: Nova answers in the language's own script (Japanese, Korean, Arabic...) instead of romaji or English glosses. For good quality, Setup offers a multilingual model (gemma3:4b, about 3 GB). Already installed? Open Command Prompt and type: ollama pull gemma3:4b
- Japanese learner view: every Japanese sentence in the chat shows its romaji above and its English meaning below. Readings come from the pykakasi dictionary (installed by Setup). Nova reads only the Japanese aloud.
- "Analyze gold" now works when asked in Japanese, Chinese or Korean.
- General questions such as "What does a stop loss do?" now get a real answer instead of the live gold analysis. Anything about prices, levels or "now" still comes from MT5.

## 1.5.1 - 7 December 2026

- Fixes Nova repeating the gold analysis aloud every 20 seconds after installing 1.5.

## 1.5 - 7 December 2026

- Strategy switches: in Trading status, turn each strategy on or off for your account. Trend pullback is on by default. A strategy you switch off is never traded, even after it proves itself on demo; Nova suggests it instead.
- One trade per idea: Nova no longer opens several trades of the same strategy in the same direction at once.
- Cooldown: after a trade is stopped out or closed early because its setup failed, Nova waits 60 minutes before taking that strategy in that direction again.
- No chasing: Nova skips a market entry when price has already moved more than 1.5x the stop distance in the trade's direction during the last hour.
- Voice fix: the mic no longer gets stuck on "Voice is starting". Nova uses your Windows default microphone, and tells you if none can be opened.
- Note for results tracking: these entry rules apply to trades placed from 7 December 2026 onwards, so compare results before and after this date separately.

## 1.4.1 - 7 December 2026

- Journal and MT5 Results now show every trade Nova places, including trades closed in the last couple of hours. MT5 stamps trades with the broker's clock (for example XM runs at UTC+2), and Nova now allows for that.
- Trade close times in the journal are shown correctly.
- "Nova P/L today" now counts the full trading day.
- The daily loss limit now counts all of today's closed trades, so it stops trading when it should.

## 1.4 - 3 December 2026

- Advanced journal with a trade calendar, monthly results and results by strategy, session and order flow.

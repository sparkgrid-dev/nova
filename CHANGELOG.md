# Nova Gold Desk - what's new

Get the latest installer from your Gumroad library: https://sparkgriddev.gumroad.com/l/nova
To update, unzip the new installer and run "Install Nova" again. Your settings, licence key and trade history are kept.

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

# Panda Drum Points

A song-and-games app for an 8-note **Panda Drum Mini** (tongues marked low 5, low 6, 1, 2, 3, 5, 6, high 1), made for a 6-year-old. It's one HTML file with no build step.

## What's inside

- **Songs.** Seven songs that fit the drum's notes: Hot Cross Buns, Mary Had a Little Lamb, Rain Rain Go Away, Old MacDonald, Camptown Races, Amazing Grace and Auld Lang Syne. The app lights up each note, and "Listen" plays the whole song.
- **Copy me.** The app plays a short tune and the player copies it back. Each round adds one note. You get 10 points per correct note plus a bonus for each finished round, and you have 3 hearts.
- **Find the number.** A number appears and the player hits it on the drum. There are 10 rounds, with bonus points for quick hits. "Ears only" mode hides the number so the player has to find it by sound.
- **Mic setup.** The app listens to the real drum through the microphone. "Tune the app to her drum" teaches it this drum's exact pitches, which takes about 30 seconds.

If the microphone isn't available, every game also works by tapping the drum picture on screen.

## Running it on an iPad

The microphone only works when the page is served over HTTPS, for example with GitHub Pages:

1. In the repo, go to **Settings → Pages**, set Source to **Deploy from a branch**, pick **main** and **/ (root)**, and click Save.
2. After a minute, open `https://verbosepricing.github.io/PandaDrumPoints/` in Safari on the iPad. GitHub Pages only works for a private repo on a paid GitHub plan; otherwise make the repo public.
3. Tap Share, then **Add to Home Screen**.
4. Allow microphone access when asked. Turn Silent mode off so the app's sounds play.

Scores, stars, the tuning and the drum rotation are saved in the iPad's browser.

# Panda Drum Points

A song-and-games app for Panda Drums, made for a 6-year-old (and her dad). It's one HTML file with no build step.

Choose a drum at the top of the menu:

- **Her pink drum:** an 8-note Panda Drum Mini, marked low 5, low 6, 1, 2, 3, 5, 6, high 1. 7 songs.
- **Dad's blue drum:** an 11-note Panda Drum, marked low 5 (the middle tongue), low 6, low 7, 1, 2, 3, 4, 5, 6, 7, high 1. 14 songs, including Twinkle Twinkle, Jingle Bells, Happy Birthday, Ode to Joy, Frère Jacques, London Bridge and Row Row Row Your Boat.

Each drum keeps its own tuning, best scores, song stars and picture rotation.

## What's inside

- **Songs.** The app lights up each note, and "Listen" plays the whole song. With the mic on, each song moves to the next note by itself when the right note is played.
- **Copy me.** The app plays a short tune and the player copies it back. Each round adds one note. You get 10 points per correct note plus a bonus for each finished round, and you have 3 hearts.
- **Find the number.** A number appears and the player hits it on the drum. There are 10 rounds, with bonus points for quick hits. "Ears only" mode hides the number so the player has to find it by sound.
- **Beat bubbles.** A rhythm game: bubbles slide toward a circle, and you hit the drum as each one arrives. Hits are rated Perfect (10 points) or Good (5), and every 8 in a row adds a +10 combo bonus. It starts with 4 rhythm levels (steady beat, long and short, rests, quick notes), then a level for each song's rhythm. In song levels, playing the right number adds +5. "Listen first" plays the rhythm before you try it.
- **Mic setup.** The app listens to the real drum through the microphone. "Tune the app to her drum" teaches it this drum's exact pitches, which takes about 30 seconds.

If the microphone isn't available, every game also works by tapping the drum picture on screen.

## Running it on an iPad

The microphone only works when the page is served over HTTPS, for example with GitHub Pages:

1. In the repo, go to **Settings → Pages**, set Source to **Deploy from a branch**, pick **main** and **/ (root)**, and click Save.
2. After a minute, open `https://verbosepricing.github.io/PandaDrumPoints/` in Safari on the iPad. GitHub Pages only works for a private repo on a paid GitHub plan; otherwise make the repo public.
3. Tap Share, then **Add to Home Screen**.
4. Allow microphone access when asked. Turn Silent mode off so the app's sounds play.

Scores, stars, the tuning and the drum rotation are saved in the iPad's browser.

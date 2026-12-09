# SNAP THE BOUNTY! — a poidh bounty-hunting game

60-second mobile arcade game built for poidh bounty base:1584
(https://poidh.xyz/base/bounty/1584).

A rotating "PROVE IT:" prompt sets the hunt while bounties pop up all
over town. Tap to snap photographic proof before they expire, grab
golden bounties for 50 points, never tap a rugpull. Streaks multiply
your score up to x4, with a FINAL RUSH in the last 15 seconds. At the
end, five named contributors stamp YES or NO one by one, each with a
reason tied to how you played — earn their votes and take the pot.
Lightweight by design: generated sprite art (zero emoji), no 3D engine,
runs on any phone browser.
Share your score or save a claim-card PNG from the results screen.

Play: https://poidh-mobile-game.vercel.app

## Run locally
Serve the folder with any static server, e.g. `python3 -m http.server`,
then open `index.html`. No build step.

## Assets and licenses
- Game code and generated sprite/background art: MIT License — see LICENSE.
- Animation: GSAP 3.15.1, bundled locally at `assets/gsap.min.js`,
  free under the GSAP Standard License including commercial use
  (https://gsap.com/standard-license). GSAP is not open-source;
  the MIT license covers this project's own code and art.

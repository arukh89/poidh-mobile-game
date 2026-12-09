# Proof Snap! — a poidh bounty-hunting game

60-second mobile arcade game built for poidh bounty base:1584
(https://poidh.xyz/base/bounty/1584).

Bounties pop up all over town. Tap to snap photographic proof before
they expire, grab golden bounties for 50 points, never tap a rugpull.
Streaks multiply your score up to x4. At the end, five contributors
vote on your claim — earn their YES votes and take the pot.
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

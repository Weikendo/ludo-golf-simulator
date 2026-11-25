# Ludo Golf Simulator

*A golf simulator made for the Mac, also running on Windows.*

> **Status:** private beta, version 0.9.3 (November 2026). The source code is not public. Whether and under which license it will be opened has not been decided yet. This page shows what the simulator can do.

<p align="center"><img src="images/hero.jpg" alt="Out of a greenside bunker, the clubhouse behind the green"></p>

## Highlights

- **At home on the Mac.** A native app for Apple Silicon and Intel Macs, and a Windows version. Resolution up to 4K, 60 or 30 frames per second.
- **A realistic look.** Trees built by our own generator, with real branches and drawn leaf clusters: birch, alder, oak, conifer, palm and cactus. Reeds by the water, grass blades near the camera, haze in the distance. Trees change their level of detail smoothly instead of popping.
- **Seasons.** Leaves turn and fall one by one in autumn, hoarfrost covers the twigs in winter, fresh green comes back in spring.
- **Light and weather.** The sun stands right for the place, the month and the time of day, from dawn to dusk. Clouds, rain with wet ground and rings on the water, and gusty wind that moves the grass, the trees, the flag and the ball.
- **Ball physics.** Drag and lift from ball speed and spin, spin decay, air density, wind; bounce and roll for every surface and slope; trees that catch the ball. Checked against published launch monitor averages.
- **A course generator.** Roll a new course in seconds: 1 to 18 holes, par and length for each, parkland, mountains, desert or coast, little or much water, the kinds of trees. With a scorecard, stroke index and an estimated course rating and slope.
- **A course editor.** Plant trees, bushes, reeds, cacti and rocks, paint the ground, raise and flatten terrain, move tees, doglegs and pins, and place houses and a clubhouse in several colours.
- **Ways to play.** Endless Golf, stroke play, Stableford, target games, short game practice and nearest to the pin. A TV-style camera with tracer, shot data after every shot, a mini map, and rounds you can finish later.
- **Keyboard or launch monitor.** Play with the keyboard out of the box. Launch monitors are to be connected through official interfaces.

## New: Endless Golf

Endless Golf is the new main mode. Every hole lies on its own island in the sea, and after each hole the next island is waiting. You start with three balls and play on until they are gone:

- **Net birdie or better:** one ball more (1UP).
- **Net par:** you keep your balls.
- **Net bogey or worse:** one ball is lost.

Your handicap counts for the balls, so every player has a fair chance. Points come from the gross score, from par up to the hole-in-one, with bonuses for fairways hit, greens in regulation, up and downs, sand saves and a good score in heavy rain. The wind grows from hole to hole, and playing with the keyboard the greens get faster and the gimmes shorter. Play until your balls are gone and beat the high score.

https://github.com/user-attachments/assets/da36188f-6510-4568-81b7-9a8068392200

*The video shows a game played with the space bar.*

## Video

https://github.com/user-attachments/assets/86189066-c277-4631-aebd-8cd288c739d8

## Pictures

<table>
<tr><td><img src="images/flight.jpg" alt="A 7 iron from the semi-rough over the lake, with tracer and shot data"><br>An approach with tracer and shot data</td>
<td><img src="images/summer.jpg" alt="A drive between birches in summer"><br>Teeing off in summer</td></tr>
<tr><td><img src="images/autum.jpg" alt="A fairway in late autumn, the trees turning brown, the low sun behind them"><br>Late autumn on a generated course</td>
<td><img src="images/winter.jpg" alt="A par 3 in February with hoarfrost on the grass and the twigs"><br>Hoarfrost in February</td></tr>
<tr><td><img src="images/rain.jpg" alt="A tee shot in November rain"><br>Rain in November</td>
<td><img src="images/desert.jpg" alt="A par 3 in a desert canyon with red sandstone walls"><br>A desert canyon</td></tr>
<tr><td><img src="images/putting.jpg" alt="Putting: the putt line curving into the hole over the white grid"><br>Putting: the line already aimed, the grid's dashes running downhill</td>
<td><img src="images/editor.jpg" alt="The course editor over a course seen from above"><br>The course editor</td></tr>
</table>

## Why the name "Ludo Golf"?

Literally translated from Latin, *ludo* means "I play" ("I play golf").

At the same time, it's a subtle nod to the classic European board game Ludo (known as "Mensch ärgere Dich nicht" in German, which roughly translates to "Man, don't get angry"). That's the core philosophy behind the game: golf involves plenty of luck, bad bounces, and unexplainable misses, so the goal is to keep things fun and not get too frustrated in the hitting bay.

## Requirements

- macOS on Apple Silicon or Intel, or Windows 10/11 (64 bit).
- On a MacBook Air (M3) the realistic look runs well above 60 frames per second at 1920 × 1080.

## What's next

Being considered, not promised: open interfaces for launch monitor connectors, and course export and import, so courses can be shared or designed with other tools.

## Get in touch

Interested in testing, or in connecting a launch monitor? Open an issue in this repository.

## Thanks

Built with Unity. Ground and bark photos from ambientCG and Poly Haven (CC0), typeface Barlow Condensed (SIL Open Font License), cup sound from Freesound (CC0).

Map data © OpenStreetMap contributors (ODbL 1.0). Terrain and trees © GeoBasis-DE/LVermGeo SH, CC BY 4.0 (source modified).

## Auf Deutsch

Ludo Golf Simulator ist ein Golfsimulator für den Mac und für Windows, zurzeit in einer privaten Testphase. Der Quellcode ist nicht öffentlich; ob und unter welcher Lizenz er geöffnet wird, ist noch nicht entschieden. Neu ist der Modus Endless Golf: Jede Bahn liegt auf einer eigenen Insel im Meer, gespielt wird, bis die Bälle weg sind, und es geht um den Highscore.

---

© 2026 Christian Weikert. All rights reserved. Pictures and text may not be reused without permission.

# Ludo Golf Simulator

*A golf simulator made for the Mac, also running on Windows.*

> **Status:** private beta, version 0.9.13 (December 2026). The source code is not public. Whether and under which license it will be opened has not been decided yet. This page shows what the simulator can do.

<p align="center"><img src="images/hero.jpg" alt="First tee of a Japanese-style course: a temple, stone lanterns and cherry trees in bloom, mountains in the haze"></p>

## Highlights

- **At home on the Mac.** A native app for Apple Silicon and Intel Macs, and a Windows version. Resolution up to 4K, 60 or 30 frames per second. Endless Golf also runs on iPhone and iPad, played with your fingers (in testing).
- **Seven ways to play.** Endless Golf, Island Golf, stroke play, Stableford, nearest to the pin, short game practice, and Chip & Putt.
- **Space bar or launch monitor.** Hold and release the space bar to swing, or send real shots from a launch monitor over an open interface.
- **Ball physics.** Drag and lift from ball speed and spin, spin decay, air density, wind; bounce and roll for every surface, slope and lie; trees that catch the ball. Checked against published launch monitor averages.
- **Made for small rooms, too.** Hit limited-flight balls indoors: a setting scales their ball speed by loft, so they fly almost like real ones. No room for the driver? Swing a shorter club in its place.
- **A course creator and editor.** Roll a new course in seconds, then plant, build and shape it the way you like.
- **Seasons, light and weather.** The sun stands right for the place, the month and the time of day. Leaves turn and fall in autumn, frost and snow lie on the course in winter. Clouds, rain with wet ground, and gusty wind that moves the grass, the trees, the flag and the ball.
- **A realistic look.** Trees built by our own generator, with real branches and leaf clusters, from birch and old oak to cherry and black pine. Reeds and reflections on the water, grass blades near the camera, haze in the distance.
- **Player profiles.** Every player has a name, handicap, picture, bag and way of playing. The display comes in three layouts. With Autoplay the simulator swings by itself, and you just watch.

## Endless Golf

Endless Golf is the main mode. Every hole lies on its own island in the sea, and after each hole the next island is waiting. You start with three balls and play on until they are gone:

- **Net birdie or better:** one ball more (1UP).
- **Net par:** you keep your balls.
- **Net bogey or worse:** one ball is lost.

Your handicap counts for the balls, so every player has a fair chance. Points come from the gross score, from par up to the hole-in-one, with bonuses for fairways hit, greens in regulation, up and downs, sand saves and a good score in heavy rain. The wind grows from hole to hole, and playing with the keyboard the greens get faster and the gimmes shorter. Play until your balls are gone and beat the high score.

https://github.com/user-attachments/assets/da36188f-6510-4568-81b7-9a8068392200

*The video shows a game played with the space bar.*

## More ways to play

- **Course Play.** Stroke play or Stableford with your handicap, on courses of up to 18 holes. A TV-style camera with tracer, shot data after every shot, a mini map and a scorecard. Unfinished rounds wait until you come back.
- **Island Golf.** Five round target islands per level, smaller with every level. A hit scores points, a miss costs one of your three balls.
- **Chip & Putt.** A garden with nine stations: low through gates and a window, high over a hedge, a pond, a garden hut and rain barrels. Up to three stars per station. It also works on every other course.
- **Nearest to the pin.** One club, one shot per hole, and the average distance counts.
- **Short game practice.** A new ball 25 to 110 m from the flag, on the fairway, in the rough or in the bunker. Can you get up and down?

## Course creator and editor

- **Roll a course.** 1 to 18 holes, par and length for each, five landscapes: parkland, mountains, desert, coast and islands. Much or little water, the kinds of trees, and a Japanese theme with cherry trees, temple, castle and Mount Fuji on the horizon. With a scorecard, stroke index and an estimated course rating and slope.
- **Make it your own.** Plant trees, bushes, reeds and rocks, paint the ground, raise and flatten the terrain, move tees, doglegs and pins. Set bridges, windmills, lighthouses, cottages, clubhouses, torii gates and stone lanterns.

## Space bar or launch monitor

Out of the box you play with the space bar: hold it to build up power, release it to swing, and choose club and target with the keyboard.

For launch monitors Ludo Golf listens for shots over Open Connect v1, the open interface published by GSPro. Software that can send its shots there can send them to Ludo Golf. Not every launch monitor can do this, and only a few setups have been tried so far. If you want to try yours, open an issue.

*Ludo Golf is an independent project and not affiliated with GSPro or any launch monitor manufacturer.*

## Pictures

<table>
<tr><td width="50%"><img src="images/endless.jpg" alt="The second island of an Endless Golf game: the tee, a bay to carry, the green on the far shore under tall trees"><br>Endless Golf: hole 2, four balls left</td>
<td width="50%"><img src="images/islands.jpg" alt="A tee shot coming down on a small round fairway island in the sea, a palm tree on its shore"><br>Island hopping on a generated course</td></tr>
<tr><td width="50%"><img src="images/chipputt.jpg" alt="Chip and Putt: a low chip rolling through a white gate towards the flag"><br>Chip & Putt: low through the gate</td>
<td width="50%"><img src="images/torii.jpg" alt="A chip from the rough to a green with a red torii gate and cherry trees behind it"><br>Cherry blossom on a Japanese-style course</td></tr>
<tr><td width="50%"><img src="images/summer.jpg" alt="A chip to a green in early summer, a half-timbered cottage and birches behind it"><br>A June morning in the parkland</td>
<td width="50%"><img src="images/autumn.jpg" alt="A drive between birches and beeches in yellow and brown, low sun"><br>Teeing off in October</td></tr>
<tr><td width="50%"><img src="images/winter.jpg" alt="A par 3 in January, snow around the pond and the green, snow on the firs, long shadows"><br>Snow in January</td>
<td width="50%"><img src="images/rain.jpg" alt="October rain on a pond with reeds and lily pads, the green and yellow trees behind it"><br>Rain in October</td></tr>
<tr><td width="50%"><img src="images/desert.jpg" alt="A par 3 in a desert canyon: the ball coming down on a green between bunkers, palm trees and red rock walls"><br>A desert canyon</td>
<td width="50%"><img src="images/putting.jpg" alt="Putting: the putt line curving into the hole over the white grid"><br>Putting: the line already aimed, the grid's dashes running downhill</td></tr>
<tr><td width="50%"><img src="images/editor.jpg" alt="The course editor over a Japanese-style hole seen from above, on the left the panel with houses, a windmill, a lighthouse, bridges and more to place"><br>The course editor</td>
<td width="50%"><img src="images/evening.jpg" alt="A par 5 through the dunes in warm evening light, the target and the flag marked"><br>An August evening in the dunes</td></tr>
</table>

## Why the name "Ludo Golf"?

Literally translated from Latin, *ludo* means "I play" ("I play golf").

At the same time, it's a subtle nod to the classic European board game Ludo (known as "Mensch ärgere Dich nicht" in German, which roughly translates to "Man, don't get angry"). That's the core philosophy behind the game: golf involves plenty of luck, bad bounces, and unexplainable misses, so the goal is to keep things fun and not get too frustrated in the hitting bay.

## Requirements

- macOS on Apple Silicon or Intel, or Windows 10/11 (64 bit).
- On a MacBook Air (M3) the realistic look runs well above 60 frames per second at 1920 × 1080.

## What's next

Being considered, not promised: a small connector app, so that more launch monitors can be added, and course export and import, so courses can be shared or designed with other tools.

## Get in touch

Interested in testing, or in connecting a launch monitor? Open an issue in this repository.

## Thanks

Built with Unity. Ground and bark photos from ambientCG and Poly Haven (CC0), typeface Barlow Condensed (SIL Open Font License), cup sound from Freesound (CC0). Surf sound: "Surf_loop_03-selection.wav" by andrew1280 on Freesound, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (cross-faded).

Map data © OpenStreetMap contributors (ODbL 1.0). Terrain and trees © GeoBasis-DE/LVermGeo SH, CC BY 4.0 (source modified).

## Auf Deutsch

Ludo Golf Simulator ist ein Golfsimulator für den Mac und für Windows, zurzeit in einer privaten Testphase. Der Quellcode ist nicht öffentlich; ob und unter welcher Lizenz er geöffnet wird, ist noch nicht entschieden. Gespielt wird mit der Leertaste oder mit einem Launchmonitor über die offene Schnittstelle Open Connect. Der Hauptmodus ist Endless Golf: Jede Bahn liegt auf einer eigenen Insel im Meer, gespielt wird, bis die Bälle weg sind, und es geht um den Highscore. Dazu kommen Zählspiel und Stableford, Island Golf, Chip & Putt und weitere Übungen, und mit dem Platz-Editor baust du deine eigenen Plätze.

---

© 2026 Christian Weikert. All rights reserved. Pictures and text may not be reused without permission.

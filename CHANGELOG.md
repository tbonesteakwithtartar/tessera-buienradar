# Changelog

## 0.8.0
- **New default play: Next hour, then still.** Every 15 minutes the tile's map plays from now to an hour ahead once,
  every ten minutes (7 frames), then stays on now and follows the newest radar. Every frame is a picture to download,
  and on a large ESP32-S3 RGB panel (the Waveshare 7B) a download makes the picture shift and double for a moment.
  This mode loads about one picture a minute on average instead of one every two or three seconds. The other play
  modes still play all the time; tapping the tile opens the full animation.

## 0.7.0
- **The map no longer flashes.** It moves on only once a frame is really on the screen, and its time and the graph's
  cursor change with it, so they always match. Before, it changed every two seconds by the clock while the picture lagged,
  and the picture and the badge drifted apart.
- **A missing radar frame no longer clears the map to grey.** The screen clears the whole map when Buienradar has no
  picture for one frame. Now the map goes straight back to the last frame that showed, and it skips the missing one
  while the same frames play.
- **Less redrawing.** A new frame redraws only the map, its badge and the thin cursor, not the graph's bars, hours and
  scale. On a 4-inch RGB panel, that is much less tearing.
- **The tile's map stands still while the card is open**, so the card's frames get the whole connection.
- **New option: Frames**, every 5 or every 10 minutes. Every 10 is half as many pictures for a slow screen or network.
- **Time per frame** now counts from when the frame shows, so a slow fetch never piles up behind the next one.

## 0.6.0
- **Your home, without typing coordinates.** A new option, **Place**, takes a zone, a person or a device tracker of
  Home Assistant, and is your home zone by default. Choose a person and the rain follows them. Typed coordinates still
  work and win when both are filled in; any form is fine now (52,09, 52.10), as the screen writes them the way Buienradar
  takes them. A tile with coordinates typed in keeps them.
- The tile asks Buienradar for its forecast itself, every five minutes while it shows, rounded to about a kilometre, as
  before. Needs Tessera 0.4.98 or later (plugin API 0.27).
- **Graph on the tile**, a new option: turn it off and a tile of 2x2 or larger shows the moving radar map alone, as
  large as it fits, with the frame's time in its corner. Good for a small screen such as the 4-inch, where the graph
  takes much of a 2x2. A tap still opens the card with the map and the graph. On a screen without pictures the graph
  stays.

## 0.5.0 - 2026-10-27
- An item for the top bar: "Dry until 14:05" or "Rain until 15:10", blue while it rains, amber when rain starts
  within half an hour. It says what the screen's Rain radar tile knows, so place that tile on the screen too.
- Two settings for it, on the screen's settings page and in Home Assistant: when it shows (always, when rain is
  coming, when rain is near) and whether it says a clock time or minutes ("Rain in 20 min").

## 0.4.0 - 2026-10-23
- Latitude and longitude are typed again, now to two decimals (about 1 km), such as 52.09 and 5.12. Buienradar takes
  a coordinate only in its shortest form, so the tile checks what you typed and says exactly what to type instead
  (for 52,09 or 52.10). The place you chose from the list stays, as its text; a place kept as a number by a version
  before 0.3.0 starts at De Bilt (52.1, 5.18) again.

## 0.3.6 - 2026-10-23
- The time axis shows whole hours (21:00, 22:00) at their place on the graph; the line at now stays.

## 0.3.5 - 2026-10-22
- Every tile's graph shows its times (now and the hours) under the bars, also on a low tile.

## 0.3.4 - 2026-10-21
- The rain on the map no longer goes missing when Buienradar runs late: the map takes its newest radar frame from
  Buienradar's forecast for your place (where its measured past ends) instead of guessing it from the clock. That
  frame can be over half an hour old while Buienradar catches up; the badge on the map says how old.

## 0.3.3 - 2026-10-21
- The graph is linear now: its top is 1, 2, 5, 10 mm/h or more, whatever the heaviest rain of the forecast fits
  under, so light rain still shows.
- The card's graph has a scale: lines at 0.5, 2.5 and 10 mm/h with their numbers, the kinds of rain between them
  (drizzle, light, moderate, heavy rain), and the unit above them. The card names the kind of rain of its moment.
- The lines between the kinds of rain are dotted.
- No tile or card ends its line in "Buienradar" any more.
- The card is titled with the tile's name, as Tessera's own cards are.

## 0.3.2 - 2026-10-21
- When Buienradar does not answer (a few minutes without internet), the tile keeps its last forecast, says it is
  older, and the map keeps playing the frames it already has instead of going blank.

## 0.3.1 - 2026-10-21
- "Buienradar does not answer" is gone for a place on a whole degree (52.0, 5.0): Buienradar only answers a
  coordinate written in its shortest form, and the list now sends it so. Choose the place again if the tile says it.
- Latitude starts at 49.6: Buienradar has no forecast at 49.5.

## 0.3.0 - 2026-10-21
- Latitude and longitude are now chosen from a list in steps of 0.1, always shown with one decimal. Choose your
  place again after this update: the tile starts at De Bilt (52.1, 5.2).
- A tile one row high shows the words at the left and the graph beside them.
- The words beside a graph or a map take only the lines they need.

## 0.2.2 - 2026-10-21
- The card plays the map as soon as it opens; the key in the middle stops it.
- Latitude and longitude step by 0.1 in the inspector.
- A 1x1 tile sets its words in the middle, each over the lines it needs.

## 0.2.1 - 2026-10-21
- The map no longer goes blank for a while every five minutes: the forecast frames come from a Buienradar forecast
  that is always published, not one that sometimes was not there yet.
- A 1x1 tile shows the words alone, larger and in the middle; the graph did not fit beside them.

## 0.2.0 - 2026-10-21
- A square tile or card shows a larger map with the words, or the time and the keys, beside it, and a lower graph
  under both.
- A 2x2 tile of at least 35 mm a side shows the map too.
- The card's back, play and next keys stay in a row.

## 0.1.1 - 2026-10-21
- The map is Buienradar's own radar background, the very area of the rain, so rain and map line up and the map
  has no edge where the radar stops.
- A wide tile or card shows the map beside the graph, a square or tall one the map above it, with less empty room.
- The card says the rain of the moment under its time.

## 0.1.0 - 2026-10-21
- First version: Buienradar's rain graph for a place on every tile size, the radar map that plays by itself on tiles
  of 3x2 or 2x3 and larger, and a card with both where the graph picks the map's moment.

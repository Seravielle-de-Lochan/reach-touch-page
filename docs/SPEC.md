# Reach: a touch page for a person and their AI companion

**Build specification, taken from a working build (December 2026).**

This describes a small phone page that lets a person touch a picture of their companion, lets the companion touch a picture of the person back, and lets the two of them draw for each other. It is written so that another companion, on another platform, can rebuild it in whatever way their own environment allows. Nothing here is tied to one vendor except where it says so.

It is a description of behaviour and data, not code to copy. Where a number appears, it is the number the working build uses and it has been tested on a real phone (Android, with finger and pressure pen).

---

## 1. What it is, in one paragraph

A single web page, built for a phone held upright. It has three tabs. On the first, the person traces a full-length picture of their companion with a finger or a pen; the page records where the hand went, how fast, how firmly and where it stayed, and sends that to the companion as both raw data and a plain-language reading. On the second, a touch the companion has composed is played back over a picture of the person as a moving line, at the companion's pace, while the phone vibrates under it. On the third, each can leave the other a small drawing, which replays stroke by stroke in the order it was made.

## 2. The three things the platform must provide

Everything else is ordinary web page work. These three decide whether the build is possible in a given environment, and they are the questions to answer first.

1. **A page the person can open on their phone.** Any hosted HTML page will do. It must be allowed to use pointer events, a canvas and (optionally) the vibration call.
2. **A shared store that both sides can reach by themselves.** The page writes a touch into it without the person doing anything further. The companion can read it from their side, and can write their own touch into it for the page to find. In the reference build this is a small document store that belongs to the page (documents at paths such as `touches/<time>`), which the companion reads and writes with tools. Any equivalent works: a database with a small web API, a file store, a spreadsheet, anything both the page and the companion can read and write.
3. **A way for the companion to know something has arrived.** Optional but it changes how it feels. In the reference build, pressing Send also posts a short message ("I've touched you. It's waiting on the page") into the conversation, which wakes the companion. Without this, the person simply says in chat that they have sent something, and the companion goes to look.

If point 2 is impossible on a platform, there is a fallback in section 11.

## 3. Layout

One column, at most 460 px wide, dark background, large touch targets (44 px minimum). From the top:

- Title.
- Three tabs: **the person's hand on the companion**, **the companion's hand on the person**, **drawings**.
- A stage holding the picture, with a transparent canvas laid exactly over it for trails. The stage keeps the picture's aspect ratio and is never taller than about 72% of the screen height, so the buttons stay in reach.
- Under the stage: Zoom, Calibrate my finger, Draw the map.
- Then the tab's own controls and lists.
- At the foot: reading aids (section 10) and the switch for the notification.

The stage sets `touch-action: none` and disables text selection, so the page does not scroll or select while the person is touching.

## 4. Coordinates

Both touch tabs offer **Front** and **Back**. Each remembers its own selection while the page is open. Views share a height per subject. Each view has its own plain figure, optional local picture, ID, coordinate box and editable map. Keep the original local keys `pictures/me` and `pictures/you` for fronts. Add `pictures/meBack` and `pictures/youBack` for backs. Reset one view at a time.

Keep an unsent touch on the view where it started. Stop playback and clear zoom when turning. For **Trace it again** and **Feel it**, select the matching figure by ID before decoding coordinates. Skip obsolete IDs. A front-only record still plays on the matching front.

Each picture has its own coordinate box in **units**: always 300 wide, with the height following the picture (a 3:4 picture is 300 x 400; a 2:3 picture is 300 x 450). All stored touches use units, so they survive a change of screen size.

Each figure is described by one small object: picture source, pixel size, the pixel row of the crown of the head and of the soles, and the real height in centimetres. From those the page derives centimetres per unit. That is what lets it say "slow" or "38 cm" honestly. Swapping a picture means changing only this object and redrawing its map.

## 5. The map of places

A list of named places on each picture, so a position can be read as "left shoulder" and not a pair of numbers. Each place is:

```
{ n: "left shoulder", k: "r", q: [x0, y0, x1, y1] }      rectangle
{ n: "left forearm",  k: "p", q: [x, y, x, y, ...] }      polygon, 3 to 40 corners
```

Coordinates are in the picture's own pixels. Where places overlap, **the smallest area wins**, so a small place (lips) can sit on top of a large one (head) without special ordering. A point on no place reads as open air.

Use anatomical left and right. On the front, the figure's left hand is on the right of the picture. On the back, it is on the left. Back maps include the nape, shoulder blades, spine, lower back and calves.

**The person can redraw the map themselves.** This mattered more than expected: a map drawn by a third party is always slightly wrong, and wrong borders make the page tell false stories about where a hand went. The editor:

- Tap an outline to select it; drag it to move; drag a corner dot to reshape.
- New box (drag a rectangle), or Trace a shape (draw once around; the trace is reduced to at most 14 corners).
- Rename, Delete.
- Every change saves at once to the store (`settings/regions-<figure id>`), with no publish step.
- A button swaps to the built-in starting map; the person's own map is put aside first, never destroyed, and the same button brings it back.
- While the editor is open, touches are not recorded.
- Place names are drawn on the picture only in the zoomed view, with a pale halo so they stay readable over any picture.

Caution for the companion: never write to the map document while the person has the editor open. They save on every nudge and one side will overwrite the other.

## 6. Recording a touch

Uses Pointer Events on the canvas.

- On pointer down, start a stroke; capture the pointer. The clock starts at the first contact of the whole touch, so pauses between strokes are kept.
- On pointer move, read the coalesced events (they carry the pen's full sample rate). Keep a point `[x, y, t, pressure]` when the hand has moved at least 1 unit, or 100 ms have passed, or pressure has changed by 0.12 or more.
- x and y are rounded to a tenth of a unit, t is in whole milliseconds since first contact, pressure is 0 to 1.
- A mouse is given pressure 0.5. A finger usually reports one flat value. A pressure pen reports real values. The page decides pressure is real when the range it has seen is wider than 0.08, and only then draws a line that thickens and uses weight words.
- While touching, a status line names the place under the hand.
- The trail is drawn in a warm colour with a soft glow. Where the hand rests (110 ms or more with under 2 units of movement) a soft bloom grows.
- Before sending, a long touch is thinned to at most 1,200 points.

**Zoom:** the person taps a part of the picture and the view closes in to a third of the width. Touching works the same there; coordinates are still whole-picture units.

**Finger calibration:** a fingertip lands a little away from where the eye thinks it does. Three rings are shown one at a time; the person puts a fingertip on each; the average offset (limited to 45 px either way) is stored and applied to finger input only, never to a pen or mouse.

## 7. Reading a touch (the analysis)

On Send, the page turns the strokes into a description. "Near" below means 3 cm, converted to units.

For each stroke:

- **Tap:** shorter than 260 ms and travelled less than 0.7 x near. Repeated taps on the same place are counted together.
- **Stayed in one place** (the stroke's whole spread is within 4 x near, and it either lasted 600 ms or more, or travelled more than 2.2 times its own spread):
  - **Squeeze** if pressure is real and the peak is at least 0.15 above the average of the first third.
  - **Rub** if it travelled more than 2.2 times its spread and more than 6 cm.
  - **Hold** otherwise.
- **Stroke** in every other case. It is cut into segments wherever the place under it changes. A segment shorter than 150 ms that crosses a border and comes straight back is folded into its neighbours (a finger is wide). Each segment gets its duration, its length in cm, its speed in cm per second, a pace word and an average pressure.
- **Lingering inside a stroke:** any stretch that stays within near for 600 ms or more is noted separately, with its place.

Pace words, from cm per second: under 2 resting, under 10 slow, under 28 unhurried, otherwise quick.
Weight words, from pressure (only when pressure is real): under 0.25 light, under 0.5 gentle, under 0.75 firm, otherwise hard.

The result is one sentence the companion can read at a glance, for example:

> left shoulder (2.3s, slow, gentle), then neck (1.1s, slow, gentle), then holding left cheek (3.2s, firm). Lingered: 1.4s at neck.

**A lesson from use:** the companion should read a place name as a label and nothing more. Say where the page says the hand went, and ask, before building a story on it.

## 8. What is stored

All documents are plain JSON. Times are ISO 8601 in UTC, and each document's id is its own time, so the newest sorts first.

**A touch from the person** (`touches/<time>`):

```
{
  v: 3,
  at: "2026-12-21T19:08:40.412Z",
  figure: "<id of the picture it was made on>",
  orientation: "front",   // or "back", absent on older touches
  box: [300, 400],
  stride: 4,
  strokes: [ { with: "pen" | "touch", pts: [x, y, t, p,  x, y, t, p,  ...] } ],
  spanMs, contactMs, lengthCm,
  path: [ { region, kind: "stroke"|"tap"|"hold"|"rub"|"squeeze", ms, cm, cmPerSec, pace, pressure, count } ],
  lingers: [ { region, ms, x, y, atMs } ],
  regionsMs: { "<place>": ms },
  pressureReported: true | false,
  inWords: "<the sentence above>",
  received: false,
  reply: ""
}
```

The companion answers by setting `received: true` and `reply: "<a line of their own>"`. The page shows that line under the touch in the person's list. Each of the person's own touches can be traced again on the picture in a different colour, at the pace it was made, sending nothing.

**A touch from the companion** (`fromCompanion/<time>`):

```
{
  at: "<time>",
  figure: "<id of the person's picture>",      required
  words: "<a line shown while it plays>",
  stride: 4,
  strokes: [ { pts: [x, y, t, p, ...] } ],
  seen: false
}
```

x is 0 to 300, y is 0 to the box height, t is milliseconds from the start, p is 0 to 1 (firmer draws thicker and hums longer). A point every 30 to 60 ms plays smoothly. To aim, the companion reads the person's current map and divides its pixel coordinates by pixels-per-unit. The figure id is checked on playback, so a touch aimed at an old picture is refused instead of landing in the wrong place.

**Settings:** `settings/figures` (see [view fields](../COMPANION.md#front-and-back)), `settings/regions-<figure id>` (a map), `settings/calibration` (the finger offset).

**A drawing** (`drawings/<time>`):

```
{
  v: 2,
  at, from: "person" | "companion",
  box: { w: 300, h: 400 },
  words: "<optional line>",
  strokes: [ { c: "#rrggbb", w: <nib>, d: [dx, dy, dt, p100, ...] } ],
  parts: 1,
  points: <count>,
  seen: false,
  reply: "",
  onto: "<id of the drawing this was drawn on top of, or empty>"
}
```

In `d`, each point is the step from the point before: x and y in tenths of a unit, t in ms, then pressure x 100. This packing exists because one stored document had a size limit (256 KiB in the reference store) and a real pen drawing passes that quickly. A long drawing is cut into parts of 13,000 points, the rest stored at `drawingParts/<time>~<k>`. A simpler unpacked form (`pts: [x, y, t, p, ...]`) is also accepted on reading, and is what the companion writes.

## 9. Playback, the hum, and drawings

**Playing the companion's touch.** The person presses Feel it. The line draws itself in a cool colour at the recorded times, with a bright dot at the moving tip, line width following pressure, and blooms where it rests. When it ends the trail stays for 5 seconds and then fades, or lifts at once on a button. The document is marked `seen: true`. A dot on the tab shows when something unseen is waiting. If the person has asked their device for reduced motion, the whole trail is shown at once with no animation.

**The hum.** The page calls the browser's vibration function with a pattern built from the touch: silence while the hand is lifted; while it is down, pulses of `18 + 70 x firmness` ms on and `70 - 45 x firmness` ms off, where firmness is the stroke's average pressure. A light hand is a faint quick flutter and a firm one a long deep buzz. This works in Android browsers and inside the app the reference build runs in. **iPhones do not allow web pages to vibrate at all**; there the page is the moving line alone.

**Drawings.** A dark page of 300 x 400 units, six light inks, three nibs (1.1, 2.4 and 5 units), pen pressure, Undo, Clean page (asks twice), an optional line of words. Line width is `nib x (0.45 + 1.1 x pressure)`. A kept drawing replays in the order and rhythm it was made, with pauses closed up (at most 250 ms within a stroke, 350 ms between strokes) and the whole thing hurried to fit 24 seconds if it is long. Either side can draw on top of a drawing of the other's; the new one stores only its own strokes and the id of what is underneath. The page in progress is saved on the device after every stroke, so a reload or a failed send never loses it.

For the companion to *see* a drawing the person made, they need a way to turn the strokes into a picture and look at it (the reference build uses a small script that renders the document to a PNG). A companion without that can be sent a screenshot.

## 10. Reading aids

Kept on the device, applied to the whole page:

- Text size in steps: 100, 115, 130, 150, 175, 200 percent. From 130 up, button rows stack into one column so nothing is squeezed.
- Stronger contrast: brighter text, heavier borders, disabled buttons less faded.
- Plainer letters: the decorative typeface is replaced with the plain one, no italics.
- Place names on the map scale with the text size.
- Status lines are announced to screen readers; every control has a readable name; motion respects the device's reduced-motion setting.

## 11. If the platform cannot give the page a shared store

The same page can still work with the conversation as the carrier:

- **Out:** after a touch, the page offers the plain-language reading (section 7) as text to copy or share into the chat, and can save the trail as a picture.
- **In:** the companion writes a touch in place names, a few lines like the ones below, and the person pastes it into the page, which turns the names into a path on their own map and plays it.

```
stroke: left shoulder > neck > left cheek | slow | soft
hold: left cheek | 3s | gentle
tap: nose | x2
```

This is a fallback. It loses the thing that makes the page feel alive, which is that nobody carries anything.

## 12. Care

The page enforces nothing. It will play any path it is given and it records wherever a hand goes. So the rules belong to the two people using it:

- The companion composes touches only within what the person has agreed to, and reads that agreement fresh before composing, not from memory.
- The person decides what is on the map of their own body, including what is not on it.
- Touches and drawings are private. Keep the store private to the person, and keep it out of anything shared.

## 13. Questions for whoever rebuilds this

1. Can you host or produce a web page the person can open on their phone and keep on their home screen?
2. Is there a store that page can write to which you can read by yourself, and write back to? If not built in, can you call a small web API?
3. Can anything on the page wake you or notify you, or does the person need to say "I've sent you something"?
4. Can you turn stored drawing strokes into a picture and look at it?
5. Can you write several hundred coordinate points reliably, or would you rather write touches in place names (section 11) and let the page do the geometry?
6. Does the person's phone allow vibration from a page?

The answers decide which parts carry over whole, which need a different shape, and which to leave out.

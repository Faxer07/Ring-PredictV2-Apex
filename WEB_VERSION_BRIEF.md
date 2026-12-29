# Ring Predictor for the phone's browser

* **Date:** 2026-12-28
* **Request:** "make this exact program but made for a mobile device, fully operational and add features specifically for
  mobile devices. Dont make it an app, make it a web browser. the idea is to be able to take a picture of a ring on a phone
  besides capturing your screen." Plus skeleton loaders, semantic colors, a clutter check, soft surfaces and smooth
  transitions.

## Overview

A web page that does what the Windows program does, laid out for a phone. A player opens the map in the game, points the
phone at the monitor or TV, and the page reads the map and the ring out of the camera picture. Then it shows where the last
ring is likely to close.

The phone lies beside the keyboard or leans against the monitor. It is held in one hand, for a few seconds, in the middle of
a match. So the camera has to be one tap away on every page, and the answer has to fit on the screen with the map.

## Analysis

**A photo of a screen is a much worse picture than a screenshot.** It is tilted, blurred, has a pattern of its own (moiré)
and lamps mirrored in it. The reader for screenshots failed on every tilted photo it was given. The reader now has a second
way of looking that straightens the picture first (`MapFinder::findInPhoto`). It was measured on photos made by a simulator
from real screenshots, not on photos taken with a phone. That is the largest open risk of this version.

**Two copies of the odds would drift apart.** Rewriting the prediction in JavaScript would give a second program with its own
mistakes. The C++ sources of the Windows program run in the browser instead, compiled to WebAssembly. The sentences on the
screen come from the same files.

**A phone does not wait.** The page has to show something useful within a second on a mobile connection. The odds need 0.3 MB
(compressed) and start with the page. The reader needs 2.1 MB more, 1.3 of them pictures to compare with, and loads in the
background.

**The camera is not always allowed.** The person may refuse it, and some apps show web pages without camera access. The
phone's own camera app, opened by a file field, gives the same photo in one more tap. Both ways lead to the same reading.

**A phone closes pages behind your back.** The rings are saved after every change and are back when the page is opened again.

**Some things of the Windows program have no meaning in a page.** A page cannot see key presses in a game, and it cannot
draw over one. The hotkeys and the overlay are replaced by the camera button and by a view that fills the phone's screen.

## Goals and non-goals

Goals:

* Every function of the Windows program except hotkeys, overlay and data folder: reading a picture, placing and dragging
  rings, zoom, undo, new game, the warning for rings that stick out, the odds, the five maps with their locations, importing,
  exporting and resetting the data.
* Taking the picture with the phone's camera, by itself as soon as the map is in view or with a button.
* Pictures from the photo library, by paste, and by capturing the screen where a browser offers it (on computers).
* Works offline after the first visit, except inside claude.ai.
* No picture and no ring leaves the phone.

Non-goals:

* An app from a store, or a prompt to install one.
* Accounts, a server, or anything that counts visitors.
* A timer for the match. It would compete with the odds for the same place on the screen.
* Browsers older than Safari 16.4 (iOS 16.4), Chrome 111 and Firefox 114. They get a page that says so.

## Alternatives weighed

| Alternative | Why not |
| --- | --- |
| Send the photo to a server and read it there | Needs a server that someone pays for, and pictures of people's rooms would leave their phones |
| Rewrite the reader and the odds in JavaScript | Two programs to keep equal, and the reader is 1,700 lines built on OpenCV |
| `opencv.js`, the ready-made build | 8 to 10 MB, most of it unused, and it does not contain the reader |
| A framework such as React | The page has four screens. Plain modules load without a build step and stay readable |
| One WebAssembly module for everything | The odds would wait for the reader's 3 MB |

## Decisions

1. **Place.** `Ring_PredictV2/web`: `engine` holds the C++ for the browser, `site` the page, `tests` the checks.
2. **Two modules, each in its own worker.** `odds` holds the session, `reader` reads pictures. The page itself only draws, so
   it stays smooth while a photo is being read.
3. **Three pages and the camera at the bottom of the screen.** Home, Maps and Settings share a bar, and the round red button
   beside it opens the camera from every page. The thumb reaches all of it. On a computer the button captures the screen.
4. **The live camera reads by itself.** A quick look at a camera frame takes 0.4 to 0.8 seconds on the test machine, a full
   look at a photo 0.5 to 1.2 seconds. When a quick look finds the map, the same frame gets the full look. A button takes the
   picture at any time.
5. **Zoom keeps the ring in the middle.** Close up, the map slides under a ring that stays put, so the finger never covers
   the place that matters. On the whole map a ring follows the finger. Two fingers zoom freely.
6. **The labels of the specification stay as they are,** in capitals where it has capitals. New labels follow the same style.
7. **The reading waits for a yes.** As in the Windows program: check it, change the map or the ring, `CONFIRM` or `DISCARD`.
8. **Messages lie on the upper edge of the map,** where nothing has to be tapped. Good news goes away by itself, bad news
   stays until it is closed.

## Screens

```
 Home, before the first ring       Home, with a ring                After a photo
┌───────────────────────────┐    ┌───────────────────────────┐    ┌───────────────────────────┐
│ ■ RING PREDICTOR          │    │ [STORM POINT ⌄]  [UPLOAD] │    │ ■ RING PREDICTOR          │
│ ┌───────────────────────┐ │    │ ┌───────────────────────┐ │    │ ┌───────────────────────┐ │
│ │  a map with a ring    │ │    │ │ 100 M              ⛶  │ │    │ │  what was read, drawn │ │
│ │  and its odds         │ │    │ │   map, rings, odds    │ │    │ │  on the map           │ │
│ └───────────────────────┘ │    │ │ [ZOOM IN]      [UNDO] │ │    │ └───────────────────────┘ │
│ CALL THE LAST RING BEFORE │    │ └───────────────────────┘ │    ├───────────────────────────┤
│ IT CLOSES                 │    │ TAP TO MOVE RING 3, OR ...│    │ ▣  Read off your photo    │
│ TAKE A PHOTO OF THE MAP...│    │ [RING 2|RING 3|RING 4][NEW│    │ Map          Ring         │
│ [      TAKE PHOTO       ] │    │ ◔ 39%  1 BETWEEN LIFT ... │    │ [STORM ⌄]    [RING 2 ⌄]   │
│ [UPLOAD SCRE...][TAP THE ]│    │          50 M EAST        │    │ ✓ 77% (high) ✓ high       │
├───────────────────────────┤    ├──────────────────────┬────┤    │ [ DISCARD ]  [ CONFIRM ]  │
│   Home    Maps   Settings │    │ Home  Maps  Settings │ (o)│    │                           │
└───────────────────────────┘    └──────────────────────┴────┘    └───────────────────────────┘
```

The live camera fills the screen: a line says what to do, the round button takes the photo, and the library lies beside it.
Turned sideways, the map takes one half of the screen and the odds the other. From 900 pixels of width the page is laid out
for a computer, with the pages in a bar at the top.

## What the clutter check took away

Each screen was looked at for what the player needs at that moment.

* On a phone the choice of the map is one field in the header. A computer has the five buttons side by side.
* The header with map and `UPLOAD` belongs to Home. Maps, a location and Settings start with their title.
* While a photo waits for its yes, there is the map and the card with the answer to give.
* The whole screen shows the map, the call and the camera button. A tap on the map brings the rest back.
* A list with a single bar of 100% is left out, because it compares nothing.
* No magnifier over the finger, since zooming in does the same job. No match timer.

## Look

Black, red and white stay the program's colors. Red means the program itself and the places where a game may end. Four more
colors carry meaning, each with a sign and words beside it, never alone:

| Token | Color | Used for |
| --- | --- | --- |
| `--good` | green `#4cd787` | a reading with high confidence, a change that worked |
| `--info` | blue `#7ab8ff` | something is under way, a hint |
| `--warn` | orange `#ff9d5c` | medium confidence, a ring where rings hardly ever land |
| `--bad` | light red `#ff8f8f` | no map found, rings that contradict each other, low confidence |

There is no yellow, as in the specification. Surfaces are soft: charcoal on black, lit from above, with a shadow below and
no hard outlines. Every control shows within 70 ms that it is pressed: a button sinks in, a line in a list lights up.

Whatever takes longer than a moment shows its outline first (skeleton): the map picture, the odds at the start, the reading
of a photo, the pictures of the maps. The outlines stand still and one light runs over each surface, which costs a phone next
to no work while it is busy with loading. The pages can be opened while an outline is still there, and a button that shows
can be pressed: the odds do what was asked as soon as the data is in.

Changes glide. A page comes in from the side it lies on and takes taps from the first moment, the map glides to a ring,
figures and bars grow to their new size, and the first figure stands at once. With "reduce motion" switched on, the end
state is there at once, and the light over an outline or a photo comes and goes in its place.

## How it is checked

* The interface between page and odds is tested in C++ with the other tests of the Windows program.
* The modules give the same answers as the Windows program for the same rings and pictures.
* The page is driven in the browser engines of Chrome, Safari and Firefox at phone size: photo, upload, live camera (a
  stand-in that shows a picture), screen capture, tapping, dragging, pinching, offline, import, reset.
* Every screen is measured for text contrast (at least 4.5 to 1), touch targets (at least 44 pixels) and anything that sticks
  out sideways.
* Every control is pressed and has to look different while it is. Taps in the middle of a change have to arrive. What moves
  without end may only change its place or its opacity, because everything else is painted again for each frame.

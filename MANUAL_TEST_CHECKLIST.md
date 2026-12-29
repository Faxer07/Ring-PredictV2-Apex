# Ring_PredictV2: manual test checklist

Thirteen steps, in the order of the build specification's checklist. Each step says what to do and what must
be seen. Steps 7 to 10 need Windows; the others can be done on any system the program is built on. The page for the
phone has [its own part](#the-page-on-a-phone) at the end.

## Before you start

- Build and start the program as described in [the README](../README.md#build-and-run).
- For a clean first run, delete `config.json` (Settings shows where it is) or start with
  `--settings <a new file>`.
- For steps 7 and 8 with the game: set Apex Legends to **Borderless Window** (Settings, Video, Display
  Mode). Without the game, a picture of the in-game map shown full screen stands in for it in step 7, for
  example one of the sample pictures in an image viewer.
- `docs/samples/` holds three pictures for trying the upload without the game. They are made-up
  screenshots: the real map picture, placed and marked the way the game's map screen shows it.

  | File | What it shows |
  | --- | --- |
  | `e-district-ring-2.jpg` | E-District, Ring 1 closed, Ring 2 drawn inside it |
  | `storm-point-rings-2-and-3.jpg` | Storm Point, Ring 2 closed, Ring 3 drawn inside it |
  | `no-map.jpg` | A desktop with windows on it and no map |

## The steps

### 1. Start the app

Start `Ring_PredictV2`.

- [ ] The main window opens on the Home page. The navigation bar shows a small black square, `RING PREDICTOR`,
      the labels `Home`, `Maps`, `Settings`, and the button `UPLOAD` at the right.
- [ ] The headline reads `CALL THE LAST RING BEFORE IT CLOSES`.
- [ ] The subtext reads `UPLOAD A SCREENSHOT OF YOUR MAP, OR TAP THE MIDDLE OF YOUR NEWEST RING.`
- [ ] `RING 2` and `E-DISTRICT` are the selected (red) ring card and map button.
- [ ] The overlay is on the screen, in the upper middle, on top of the main window, and reads `This is the overlay
      for your game. It steps aside where it would cover Ring Predictor.` After six seconds it is gone.
- [ ] Bring another program to the front that fills the screen: the overlay is back, now see-through, on top of
      it. Click the main window in the taskbar: the overlay goes away again.
- [ ] Drag the lower right corner of the window in and out: the window follows the mouse in both directions, down to
      about 760 by 560, and the page arranges itself anew. No text is cut.

### 2. Upload a screenshot

Click `UPLOAD SCREENSHOT` and choose `docs/samples/e-district-ring-2.jpg`.

- [ ] The status line reads `E-District, Ring 2 read from e-district-ring-2.jpg. Check it, then confirm.`
- [ ] A card titled `Read from e-district-ring-2.jpg` shows a cut-out of the picture with the circles found,
      `Match nn% (high)` for the map and `Confidence: ...` for the ring.
- [ ] Ring 2 is drawn on the map, and the results show a percentage inside a red ring, the badge `1`, a
      location, a line like `60 M NORTH-WEST OF CENTER`, and two alternatives like `25% — LOCATION`.
- [ ] `CONFIRM` makes the status read `Confirmed: Ring 2 on E-District.`

Repeat with `storm-point-rings-2-and-3.jpg`.

- [ ] The status reads `Storm Point, Rings 2 and 3 read from storm-point-rings-2-and-3.jpg. Check them, then
      confirm.`, `STORM POINT` and `RING 3` become selected, and both rings are on the map.
- [ ] `DISCARD` puts back E-District with the ring confirmed before.

Repeat with `no-map.jpg`.

- [ ] The status reads `No map detected in no-map.jpg — use a screenshot of the in-game map and try again.`
      and nothing else changes.

### 3. Tap the map

Click `NEW GAME`. The instruction under the map reads `TAP TO MOVE RING 2, OR ZOOM IN TO ADJUST.` Click
`TAP THE MAP`, then click somewhere on the map.

- [ ] `TAP THE MAP` flashes the map's frame to show where to tap.
- [ ] Ring 2 is drawn as a white circle centered where you clicked, and the map moves in close on it. The
      three places the last ring is most likely to close are dashed red circles with the badges `1`, `2` and
      `3`. The instruction now reads `DRAG UNTIL THE CIRCLE MATCHES YOUR RING 2.`
- [ ] Click `ZOOM OUT`: the whole map shows again and the instruction reads `TAP TO MOVE RING 2, OR ZOOM IN
      TO ADJUST.`
- [ ] Clicking another spot moves Ring 2 there, and the prediction changes with it.

### 4. Switch ring and map

Click `RING 3`, then `RING 4`, then `RING 2`. Click each of the five map buttons.

- [ ] The clicked ring card turns red (filled) and the others are only outlined.
- [ ] With `RING 3` selected, the instruction asks for Ring 3 (`TAP INSIDE RING 2 TO PLACE RING 3.`).
- [ ] The clicked map button turns red, and the map picture and its location names change. With the whole map
      showing, every location has its name on it.
- [ ] Every map keeps its own rings: a map you have not tapped yet shows the example ring, and coming back
      to E-DISTRICT shows the Ring 2 you placed there.

### 5. Zoom in

Select `RING 2` on E-DISTRICT. With the whole map showing (the scale bar reads `250 M`), click `ZOOM IN`.

- [ ] The map enlarges around the ring, the button now reads `ZOOM OUT`, and the scale bar changes to a
      smaller unit (for example `50 M`).
- [ ] Dragging slides the map under the ring, which moves the ring on the map; the instruction reads
      `DRAG UNTIL THE CIRCLE MATCHES YOUR RING 2.`
- [ ] `ZOOM OUT` shows the whole map again.

### 6. Overlapping rings

Place Ring 2. Select `RING 3` and tap inside Ring 2 to place Ring 3; the map moves in close on it. Drag
until part of Ring 3 is outside Ring 2.

- [ ] A red warning appears: `RING 3 STICKS OUT OF YOUR RING 2 BY ABOUT nnn M, WHICH THE GAME NEVER ALLOWS.
      ONE OF THE TWO CIRCLES IS OFF.`
- [ ] No prediction is shown while the warning is there, and the overlay shows the warning instead of odds.
- [ ] Dragging Ring 3 back inside Ring 2 removes the warning and brings the prediction back.

### 7. ALT+Z (Windows)

With the game's full map open (or a sample picture shown full screen), press ALT+Z.

- [ ] The main window does not need to be in front. The overlay goes off the screen for just under a second,
      comes back with `Reading the map...`, then shows the prediction with the note
      `Match nn% (...). Not confirmed yet.`
- [ ] In the main window, the status reads `<Map>, Ring n read off your screen. Check it, then confirm.`
      and the card `Read off your screen` shows the map, the ring and their confidence.
- [ ] Open the map only for a moment and press ALT+Z while it is up: it is read all the same.
- [ ] The map and the ring can be changed on the card before `CONFIRM`.
- [ ] Pressing ALT+Z several times quickly reads the screen once.
- [ ] With the app's own window in front of a part of the map, the rest is still read. The status then ends with
      `Ring Predictor's window hid part of the map: check the ring, then confirm.`, or, when too little of the
      rings shows, with `Move Ring Predictor's window off the map and read it again.`

Close the map (show the desktop or the game without its map) and press ALT+Z.

- [ ] The status line and the overlay read `No map detected — open the map and try again.` and the rings on
      the page are unchanged.
- [ ] A card on the Home page shows the picture the app took. It must show your screen as it was when you
      pressed the keys, not black and not an earlier moment. `SAVE PICTURE` writes it to a file.
- [ ] Put the app's window over the whole map and press ALT+Z: the card now also says to move the window away.

### 8. ALT+Y and the overlay (Windows)

Press ALT+Y while the game (or any other program) has the keyboard.

- [ ] The overlay disappears; ALT+Y again brings it back. The other program keeps the keyboard throughout.
- [ ] Clicking on the overlay clicks what is underneath it.
- [ ] The overlay stays on top of the game (Borderless Window mode).
- [ ] With the main window in front, ALT+Y shows the overlay on top of it, and pressed again hides it.

In Settings click `Move or Resize Overlay`.

- [ ] The overlay shows `Drag to move. Drag the corner to resize.` and a `DONE` button. Dragging its body
      moves it; dragging its lower right corner resizes it; right-clicking it offers `Done` and
      `Reset Position and Size`.
- [ ] After `DONE`, clicks go through it again. If it lies on the main window, it goes away after four seconds.
- [ ] Press ALT+Y: it hides. Close and restart the app: the overlay comes back where you left it, at the
      size you gave it.

### 9. Rebind a hotkey (Windows)

In Settings click the `Capture Hotkey:` field and press ALT+X.

- [ ] The field shows `ALT+X`. ALT+X now reads the screen; ALT+Z no longer does.
- [ ] Click the field again and press ALT+Y: an error says `ALT+Y is already the Overlay Hotkey. Choose a
      different combination.` and the field keeps `ALT+X`.
- [ ] Click the field and press CTRL+C: an error says `CTRL+C is a Windows shortcut. Choose a different
      combination.` and the binding is unchanged.
- [ ] `Reset to Defaults` puts back `ALT+Z` and `ALT+Y`, and both work again.
- [ ] Restart the app after a rebind: the new binding is still there.

### 10. Disable the overlay (Windows)

In Settings untick `Enable Overlay`.

- [ ] The overlay disappears, and ALT+Y does nothing.
- [ ] Tick it again: the overlay is back (over the main window for four seconds), and ALT+Y toggles it.
- [ ] Move the `Overlay Opacity` slider: the overlay shows and becomes more or less see-through at once. The default
      is 70%.

### 11. Maps and a location's page

Click `Maps`. Expand `E-DISTRICT`. Click `Resort`.

- [ ] The page lists the five maps in uppercase: `E-DISTRICT`, `OLYMPUS`, `BROKEN MOON`, `STORM POINT`,
      `WORLD'S EDGE`. Expanding one lists its locations in normal case (Resort, City Hall, ...), each with
      the share of games that ended there.
- [ ] The location's page is titled `Resort (on E-DISTRICT)` and has four sections: `COMMON ENDING ZONES`,
      `APPEARANCE FREQUENCY`, `PULL CENTER RELATION`, `RING TRANSITIONS`, each with figures. A figure the data
      does not have reads `N/A (PLACEHOLDER)`.
- [ ] The back control returns to the Maps page.

### 12. Text labels

Compare the texts on the screen with the list in section 8 of the build specification.

- [ ] Navigation bar: `RING PREDICTOR`, `Home`, `Maps`, `Settings`, `UPLOAD`.
- [ ] Home: `UPLOAD SCREENSHOT`, `TAP THE MAP`, `ZOOM IN`, `NEW GAME`, `RING 2`, `RING 3`, `RING 4`, the five
      map names, `250 M`, `HALF OF GAMES END HERE`, `8 IN 10 END IN HERE`, `WHERE IT SHOULD END`.
- [ ] Results: `BASED ON THE n RECORDED GAMES THAT ENDED WHERE THIS RING CAN STILL CLOSE, OUT OF 4,022 ON
      E-DISTRICT` and `HOW OFTEN IT'S RIGHT FROM RING 2 ON E-DISTRICT`.
- [ ] Settings: `Capture Hotkey:`, `Overlay Hotkey:`, `Reset to Defaults`, `Enable Overlay`,
      `Overlay Opacity`, `Import Data...`, `Export Data...`, `Reset Data to Defaults`.

### 13. Colors

Look at every page and at the overlay.

- [ ] Pages are black, cards on them dark gray, the text white or light gray. Main buttons, selected items,
      badges, the legend, the odds ring and the chart bars are red. Nothing is yellow.
- [ ] What is not selected has a gray outline, a red button that is switched off is dark red (maroon), and
      every text is easy to read.

## Data files (acceptance criterion 6)

Not in the specification's thirteen steps, but one of its acceptance criteria.

- [ ] On the Maps page, expand `E-DISTRICT`: `Resort` shows `1.8%`. In Settings click `Open Data Folder` and
      open `zoneStats.json` in a text editor. In the row `"map": "E-DISTRICT", "ring": 2, "poi": "Resort"`
      change `"probability": 0.01815` to `"probability": 0.5` and save. Within a second the Maps page shows
      `50.0%` for `Resort`.
- [ ] Break the file (delete a comma) and save: the Home status line names the file and the problem and says
      that the last good data stays in use. Undo the change: the message goes away.
- [ ] `Export Data...` writes the three files to a folder you choose; `Import Data...` reads edited copies
      back; `Reset Data to Defaults` restores the built-in data after asking.

## The page on a phone

Needs a phone, a monitor or TV, and the page at an https address (see
[the README](../README.md#opening-the-page)). Without the game, show `docs/samples/storm-point-rings-2-and-3.jpg` full
screen on the monitor. Note the phone, its browser and the monitor beside what does not work: neither a real phone nor a
real photo was at hand when this was built.

### A. Take a photo

Open the page. Press `TAKE PHOTO`, allow the camera, and hold the phone so that the map on the monitor fills most of the
picture.

- [ ] The first screen shows a map with a ring, `CALL THE LAST RING BEFORE IT CLOSES`, and the buttons `TAKE PHOTO`,
      `UPLOAD SCREENSHOT` and `TAP THE MAP`.
- [ ] The camera shows `Point the camera at the map on your screen.` Within about two seconds it reads
      `Found Storm Point. Hold still...`, a line lies around the map, and the photo is taken by itself.
- [ ] A card titled `Read off your photo` names the map (`Match nn% (...)`) and Ring 3 (`Confidence: ...`). Both rings
      are on the map of the page, in the same places as on the monitor.
- [ ] `SHOW PHOTO` lays the photo over the map, and the circles agree with it.
- [ ] `CONFIRM` makes the status read `Confirmed: Ring 3 on Storm Point.`

Take more photos, and count how many are read right:

- [ ] from the left and from the right, at about 30 degrees;
- [ ] with a lamp or a window mirrored in the monitor;
- [ ] in a dark room, and of a TV from the sofa;
- [ ] of the game itself, with a ring closing and with the next one revealed by a scan.

Point the camera at something else and press the round button.

- [ ] It reads `No map detected — open the map and try again.`, and the camera goes on looking.

### B. Without the camera

Refuse the camera to the page in the browser's settings and press `TAKE PHOTO`.

- [ ] The phone's own camera app opens, or the page says `THE CAMERA IS OFF FOR THIS PAGE` and offers
      `USE THE CAMERA APP`. The photo taken there is read when you come back.
- [ ] `UPLOAD SCREENSHOT` opens the phone's pictures and reads the one you pick.

### C. Fingers on the map

- [ ] `TAP THE MAP`, then a tap, puts Ring 2 there. A finger on the ring moves it, and the odds follow.
- [ ] A swipe that starts beside the ring scrolls the page.
- [ ] Two fingers zoom on what lies between them; `WHOLE MAP` goes back. `ZOOM IN` moves in close on the ring.
- [ ] `UNDO` takes back the last step.

### D. Beside the keyboard

- [ ] The button in the corner of the map leaves the map and the likeliest spots on the screen. A tap on the map goes
      back.
- [ ] Turned sideways, the map and the odds stand side by side, and nothing is cut.
- [ ] With a ring on the map the screen stays on for longer than the phone's own time limit.
- [ ] On Android, placing a ring vibrates.
- [ ] In Settings, `Say the call out loud` speaks at once. After that the likeliest spots are read out when a ring has
      moved.
- [ ] `SHARE` opens the phone's share sheet with a line such as `Ring 2 on E-District: 43% Energy Bank (...)`.

### E. Without a connection

- [ ] Wait a few seconds after the first visit, switch on flight mode, close the page and open it again: it starts, your
      rings are there, and a photo is still read.

### F. Speed

- [ ] Every button shows that it is pressed. Pages change without a jump, and dragging a ring stays smooth.
- [ ] On a slow connection the outlines come first. `Maps`, `Settings` and the ring buttons can be pressed before they are
      gone, and each press counts.

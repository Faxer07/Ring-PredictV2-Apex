# Ring_PredictV2

Ring_PredictV2 is a Windows desktop application that predicts where the final ring of an Apex Legends match
will close. It extends Ring Predictor V1 (the Electron app in the repository root) with an always-on-top red
overlay HUD and two global hotkeys: one reads the in-game map straight off the screen, the other shows or
hides the overlay. Its maps, locations and ending statistics live in JSON files that can be edited by hand,
and its look is red on black instead of V1's yellow. Every V1 feature is kept: screenshot upload, tap-the-map
input, Ring 2 / 3 / 4 selection, the five maps, zoom, the overlap warning, the prediction with its two
alternatives, the histogram of outcomes and the accuracy figures.

A second version is a web page for the phone. There the camera takes the place of the capture hotkey: point the
phone at the monitor or TV while the map is open, and the page reads the map and the ring off the photo. Both
versions use the same maps, the same recorded games, and the same code for the odds and for reading pictures.
[On a phone](#on-a-phone) says how to open it and how to use it.

Both get their information about the game from pictures of the screen and from nowhere else. They do not
read the game's memory, do not load anything into the game's process and do not send the game any input.

## Contents

1. [Technology](#technology)
2. [Architecture](#architecture)
3. [Build and run](#build-and-run)
4. [Using the app](#using-the-app)
5. [Hotkeys](#hotkeys)
6. [On a phone](#on-a-phone)
7. [Theme](#theme)
8. [Data files](#data-files)
9. [Defaults](#defaults)
10. [Acceptance criteria](#acceptance-criteria)
11. [Limits](#limits)
12. [Assumptions](#assumptions)

The step-by-step manual test is in [docs/MANUAL_TEST_CHECKLIST.md](docs/MANUAL_TEST_CHECKLIST.md). To try
the screenshot reader without the game, upload one of the pictures in [docs/samples](docs/samples).

## Technology

| Choice | Why |
| --- | --- |
| C++20 with Qt 6 Widgets (6.4 or newer) | Qt builds native Windows programs, lets every control be themed, and can make a frameless, see-through, always-on-top window that takes no focus, which is what the overlay is. |
| OpenCV 4 (`core`, `imgproc`, `imgcodecs`, `features2d`) | Finds the in-game map inside a screenshot by matching points of it (SIFT) with the known map pictures, crops to it, and finds the ring circles drawn on it. |
| nlohmann/json | Reads and writes the human-readable data and settings files, with comments allowed and exact error positions for a file that was edited wrongly. |
| Windows API `RegisterHotKey`, through one small class | Registers ALT+Z and ALT+Y with the operating system, so they fire while the game has the keyboard. Nothing is installed in the game. |
| Windows Desktop Duplication, with Qt's `QScreen::grabWindow` beside it | Takes the picture of the screen that the capture hotkey reads. The first hands over the frame the monitor has just shown, for a game that fills the screen too; the second works on every PC. |
| CMake 3.21+ and Ninja or Visual Studio | One build description for Windows and for the Linux machines the tests run on. |
| Emscripten, for the web page | Compiles the C++ that works out the odds and reads pictures to WebAssembly, so the page gives the same answers as the Windows program and there is one source to keep. |
| HTML, CSS and JavaScript without a framework, for the web page | It has four screens. The files in `web/site` are the ones the browser loads. |

Everything is native code, and a screenshot is read on a worker thread: the windows stay responsive while a
capture is being read.

## Architecture

Two windows:

- **The main window** (`AppWindow`): a navigation bar and four pages (Home, Maps, a location's detail page,
  Settings).
- **The overlay** (`OverlayWindow`): frameless, always on top, see-through, with no taskbar button. It is a
  layered window that is transparent for input (`WS_EX_LAYERED | WS_EX_TRANSPARENT | WS_EX_NOACTIVATE`), so
  clicks go through it to the game and it never becomes the active window. Only in its adjust mode does it
  take the mouse, to be moved and resized.

The parts, each a class or a small group of them in `src/`. The ones that need neither Windows nor Qt run in the
web page too:

| Module | What it does |
| --- | --- |
| `main.cpp`, `App` | Starts Qt, allows one running copy, and wires every part below together. |
| `AppWindow` | The main window: navigation bar (`Home`, `Maps`, `Settings`, the logo, `RING PREDICTOR`, `UPLOAD`) and the stack of pages. |
| `HomePage` | Headline, the two main buttons, ring cards, map buttons, the map panel, legend, warning, results, histogram, accuracy. |
| `MapRenderer` | Draws the map picture, location names, your rings, the three predicted spots with their number badges, the shaded areas where the last ring is likely to close, the `250 M` scale bar and the corner brackets. Handles tapping, dragging and zoom. |
| `MapPictures` | Finds and decodes the map pictures: the data folder first, then the ones built into the program. |
| `MapsPage`, `PoiDetailPage` | The five maps with their locations, and the page of one location. |
| `SettingsPage` | Hotkey fields, overlay options, data actions. |
| `OverlayWindow` | The HUD. |
| `MakeWay` | Takes the overlay off the screen where it would cover the main window, and brings it back in the game. |
| `PredictionEngine` | The odds: where the last ring closes, given the map and the rings placed so far. A C++ port of V1's `rings.js`, checked against V1's own output. |
| `Session`, `Words` | The session: map, rings, the overlap check, the result and every sentence about it. Used by both versions. |
| `GameState` | `Session` for the windows of the program, with Qt's strings and signals around it. |
| `PoiStats`, `PoiPage`, `PoiCopy` | The figures and sentences of a location's page. |
| `Reading` | What was read off a picture: how far to trust it, and how to say it. Used by both versions. |
| `MapDetector` | OpenCV: which map is in a picture, where it is, and where its rings are. Joins the three steps below. |
| `MapFinder` | Step 1: names the map and measures its place, with width and height apart, so a stretched game is read like any other. On a photo it also finds the angle the phone was held at. |
| `MapSheet` | Step 2: cuts the map out, lays it flat and takes the map's own picture away, which leaves what the game painted on top. On a photo it also takes out the bend of the lens and of a curved monitor, and the phone's own colors. |
| `RingReader` | Step 3: tells the storm, the white next ring and the green revealed ring apart, and measures each. |
| `ScreenGrab`, `DesktopDuplication` | A picture of every screen as it looks at this moment, taken in two ways, so that one covers for the other. |
| `ScreenshotManager` | Looks at the screens three times within a second, or opens the uploaded file, and runs the detector off the main thread. |
| `CaptureFlow`, `CaptureCards` | From a capture or an upload to rings on the page: the card that shows what was read, with its confidence, and lets the user correct it before confirming; and the card that shows what the screen looked like when no map was found. |
| `OwnWindows` | Which parts of the app's own windows are visible, so that they can be left out of a capture and the overlay can make way for them. |
| `HotkeyManager`, `Hotkey`, `HotkeyBackends` | The two bindings, the conflict rules, and the registration with Windows. |
| `SettingsManager` | `config.json`: hotkeys, overlay options and placement. |
| `DataModels` | The data schema, its validation, and `DataStore`, which loads, watches, imports, exports and resets the JSON files. |
| `Theme`, `Widgets` | The colors, the two typefaces, and the controls drawn with them. |

```
Ring_PredictV2/
  CMakeLists.txt
  cmake/DeployWindows.cmake     copies the Qt and OpenCV libraries beside the program on Windows
  src/                          the modules above
  data/
    maps.json                   maps, locations and each map's geometry
    zoneStats.json              ending statistics per map, ring and location
    recordedGames.json          the recorded games behind the odds (optional)
    README.md                   every field, and where to put real data
  resources/
    images/                     map pictures
    fonts/                      Barlow and Barlow Semi Condensed (SIL Open Font License)
    stylesheets/theme.qss       the colors and the style rules
    qt.conf                     how Qt draws text on Windows
    app.ico, app.rc             the program's icon
  tests/                        26 test programs, with real screenshots of the game in fixtures/screens
                                and photos made from them in fixtures/photos
  tools/                        scripts that rebuild the data, the test references, the photos and the icon
  web/                          the web page for the phone; web/README.md describes its parts
  docs/
    MANUAL_TEST_CHECKLIST.md    the step-by-step manual test
    WEB_VERSION_BRIEF.md        why the web page is built the way it is
    samples/                    three made-up screenshots for trying the upload without the game
```

The map pictures, the fonts, the style sheet and a copy of the data files are compiled into the program, so
it starts without any of them on disk; the files on disk are there to be edited.

## Build and run

### Windows

What is needed:

- Visual Studio 2022 (or the Build Tools) with the "Desktop development with C++" workload.
- CMake 3.21 or newer, and Ninja (both come with Visual Studio).
- Qt 6.4 or newer for MSVC 64-bit, from the Qt installer. Example location: `C:\Qt\6.7.3\msvc2019_64`. The
  Qt Image Formats component is not needed: where Qt cannot read WebP, OpenCV does.
- OpenCV 4 for Windows, from opencv.org (the self-extracting pack). Example location: `C:\opencv`, which
  contains `build\OpenCVConfig.cmake`.
- nlohmann/json needs no installation: CMake downloads it when it is not found.

In an "x64 Native Tools Command Prompt for VS 2022":

```bat
cd Ring_PredictV2
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release ^
      -DCMAKE_PREFIX_PATH=C:\Qt\6.7.3\msvc2019_64 ^
      -DOpenCV_DIR=C:\opencv\build
cmake --build build
build\Ring_PredictV2.exe
```

After linking, the build copies the libraries the program needs beside it (the OpenCV and Qt DLLs, and Qt's
plugins through `windeployqt`), so `Ring_PredictV2.exe` starts from Explorer. If `windeployqt` is not found
the build says so and names the command to run by hand. `-DRP_DEPLOY=OFF` switches this step off.

To get a folder that can be copied to another PC:

```bat
cmake --install build --prefix C:\Apps\Ring_PredictV2
```

This puts `Ring_PredictV2.exe`, the libraries, `data\`, `resources\stylesheets\theme.qss`, this file and `docs\`
into `C:\Apps\Ring_PredictV2\bin`. Visual Studio's runtime libraries are among them, so nothing has to be installed
on the other PC.

With the Visual Studio generator instead of Ninja, use `-G "Visual Studio 17 2022" -A x64`, build with
`cmake --build build --config Release`, and find the program in `build\Release`.

Run the tests with `ctest --test-dir build --output-on-failure -j 4` (add `-C Release` with the Visual Studio
generator). They need the Qt and OpenCV `bin` folders on `PATH`.

### Linux (for development and the tests)

Ubuntu 24.04 or newer (it has Qt 6.4). The windows, the data, the odds and the screenshot reader are the same
code on Linux. The Windows-only parts have stand-ins there: the hotkeys work while the app has the keyboard, and the
overlay is an ordinary always-on-top window.

```sh
sudo apt-get install cmake ninja-build g++ qt6-base-dev qt6-image-formats-plugins \
                     libopencv-dev nlohmann-json3-dev
cmake -S Ring_PredictV2 -B build -G Ninja
cmake --build build
QT_QPA_PLATFORM=offscreen ctest --test-dir build --output-on-failure -j 4
./build/Ring_PredictV2
```

### Command line

| Option | Meaning |
| --- | --- |
| `--data-dir <folder>` | Use the data files in this folder. |
| `--settings <file>` | Use this settings file. |
| `--quit-after <ms>` | Close again after this many milliseconds; for checking that the program starts. |
| `--help`, `--version` | The usual. |

## Using the app

**Home.** Pick the map and the ring you are looking at (RING 2, 3 or 4), then either tap the middle of your
newest ring on the map, or let the app read a screenshot. The map shades where the last ring should end:
the brighter red is where half of the games end, the darker red around it where 8 in 10 end. Beside the map,
or below it in a narrow window: the most likely location with its probability and rank badge, how far it is
from the ring's center and in which direction, the next two alternatives, an explanation that refers to the
pull center, the sentence with the number of recorded games behind it, the odds by location as horizontal
bars, and how often the prediction is right from this ring on this map. `ZOOM IN` enlarges the map around the
ring; a ring can be dragged for fine placement, and `NEW GAME` starts over.

**The overlap warning.** A ring can never stick out of the ring before it. When the circles on the map do,
the page shows, for example, `RING 3 STICKS OUT OF YOUR RING 2 BY ABOUT 345 M, WHICH THE GAME NEVER ALLOWS.
ONE OF THE TWO CIRCLES IS OFF.` and gives no prediction until one of the two is moved.

**Reading a screenshot.** `UPLOAD SCREENSHOT`, `UPLOAD` in the navigation bar, dropping a picture on the
window, or pasting one (CTRL+V) all do the same: the app finds the map in the picture, recognizes which map
it is and reads the rings drawn on it. PNG, JPG, BMP and WebP files are accepted.

**Reading the screen.** ALT+Z does the same with a picture of every screen. It looks at once, and again 0.3
and 0.8 seconds later, because the map is often open for less than a second and slides in when it opens; the
first look that shows the map with a ring counts. The overlay goes off the screen while the app looks, for just
under a second, and what shows of the app's other windows is cut out of the picture, so only the game's map can
be found.

**Confirming.** What was read is put on the map at once and shown on a card: a cut-out of the picture with
the circles that were found, the map with how well it matched (`Match 87% (high)`), and the ring with the
confidence in it (`Confidence: high`, `medium` or `low`). The map and the ring can be changed on the card,
and a circle that is off can be dragged on the map. `CONFIRM` keeps the reading, `DISCARD` puts back what
was there before.

**When no map is found**, the page and the overlay say `No map detected — open the map and try again.` and
your rings stay as they were. The Home page then shows what the screen looked like to the app, so you can see
whether the map was in the picture; `SAVE PICTURE` keeps it for a problem report. If the picture came out
black, the card names the display mode to set in the game. If the app's own windows covered a tenth of the screen
or more, it also says to move them off the map.

**When the app's own window is in front of the game's map**, that part of the picture is left out and the rest
is read. The page and the overlay say that part of the map was hidden, and the ring's confidence is then
never rated high. If too little of the rings shows, they ask to move the window off the map and read it
again.

**The overlay.** Shows the ring and map, the predicted closing location with its probability as a ring that
has closed that far, how far it is from the ring's center, and the next two alternatives. A warning, or what
came of a capture, stands below and makes the panel longer. The overlay appears at launch when it is enabled,
and ALT+Y shows or hides it.

The main window opens in the same part of the screen. So that the overlay does not lie on what you are working
with, it goes off the screen while it would cover a part of the main window that shows, and is back as soon as the
game is in front. It lies on top of the main window only for six seconds at launch, for four after you change
something about it in Settings, and when you ask for it with ALT+Y.

To move or resize it, click `Move or Resize Overlay` in Settings: the overlay then takes
the mouse, is dragged by its body and resized by its lower right corner; `DONE` on the overlay, its
right-click menu, or the same Settings button ends the mode. Position, size and opacity are remembered.

**Maps.** The five maps; expanding one lists its locations with the share of games that ended on each.
Clicking a location opens its page: `COMMON ENDING ZONES`, `APPEARANCE FREQUENCY`, `PULL CENTER RELATION`
and `RING TRANSITIONS`.

**Settings.** The two hotkey fields, `Reset to Defaults`, `Enable Overlay`, `Overlay Opacity`,
`Move or Resize Overlay`, and the data actions `Import Data...`, `Export Data...`,
`Reset Data to Defaults` and `Open Data Folder`. Every change is saved at once to `config.json`; the page
shows where that file and the data folder are.

## Hotkeys

**ALT+Y, overlay toggle.** Shows the overlay when it is hidden and hides it when it is shown. The overlay
is always on top and click-through, and showing it does not take the keyboard or the mouse from the game.
When `Enable Overlay` is off in Settings, ALT+Y does nothing.

**ALT+Z, screen capture.** Takes a picture of every screen and looks for the map in it. While a capture or
an upload is still being read, further presses are ignored. If no map is found:
`No map detected — open the map and try again.` If one is found, the map and ring are filled in with the
detected values and their confidence, and the user confirms or corrects them.

**Rebinding.** Click a hotkey field in Settings and press the new combination (Esc keeps the old one). A
combination is rejected, with the reason shown under the fields, when it

- is already the app's other hotkey,
- is a common Windows shortcut (ALT+TAB, ALT+F4, ALT+SPACE, ALT+ENTER, CTRL+ALT+DELETE, CTRL+SHIFT+ESC,
  CTRL+C, CTRL+V, CTRL+X, CTRL+Z, CTRL+S and the like, F1, F10, F11, F12),
- uses the Windows key, or
- has no CTRL or ALT and is not a function key, so it would fire while typing.

An accepted combination is registered and saved at once. If Windows refuses a combination because another
program holds it, Settings shows `ALT+X could not be registered: another program is already using it.` and
the Home page points there. `Reset to Defaults` restores ALT+Z and ALT+Y.

## On a phone

`web/` is a web page that does what the Windows program does, laid out for one hand. It opens in the phone's browser,
and nothing is installed. On a tablet it works the same way; on a computer it captures the screen where a phone takes
a photo.

### Opening the page

The page is a folder of plain files, so any web server can serve it. To try it out, with Node.js 22 or newer and
nothing else:

```sh
node Ring_PredictV2/web/tools/serve.mjs
```

This prints an address for the computer and one for a phone in the same network. Browsers give a page the live camera
only over https, and the second address is plain http. `TAKE PHOTO` opens the phone's own camera app there, as it does
wherever the page gets no camera, and the page reads the photo when you come back.

GitHub Pages gives the page an https address that opens anywhere:

1. In the repository's settings, under Pages, set the source to `GitHub Actions`.
2. On the Actions tab, open `Ring_PredictV2 on GitHub Pages` and press `Run workflow`. GitHub lists it there once the
   file is on the default branch.
3. When the run is through, the page is at `https://<owner>.github.io/<repository>/`.

For another host, run `node Ring_PredictV2/web/tools/build.mjs` and upload the folder `Ring_PredictV2/web/dist`.

### Taking a photo

Open the map in the game, press `TAKE PHOTO` and point the phone at the screen. The page looks at the camera's picture
about once a second. When it recognizes one of the five maps it draws a line around it, reads the rings and takes the
photo by itself. The round button takes one at any time, the button beside it opens your pictures, and `2×` zooms in if
the camera can.

The map may lean up to about 30 degrees to either side in the photo, and the photo may lie on its side or upside down.
Around 45 degrees the map is mostly not found.

What was read is put on the map at once, and a card shows it: the map and how well it matched, the ring and the
confidence in it. `SHOW PHOTO` lays the photo over the map, so you can see whether the circles agree. Pick another map
or ring if one is wrong, drag a circle that is off, then press `CONFIRM`. `DISCARD` puts back what was there before.

`UPLOAD SCREENSHOT` reads a screenshot or a photo you already have. `TAP THE MAP` needs no picture: tap the middle of
your newest ring. On a computer the main button is `CAPTURE SCREEN`: the browser asks which window or screen to show
the page, which then watches it for up to 90 seconds until the map is open.

### Features for the phone

- **Fingers on the map.** Drag a ring to move it. Pinch, or press `ZOOM IN`, to place it exactly. On the whole map a
  swipe scrolls the page, unless it starts on the ring.
- **Full screen.** The button in the corner of the map leaves the map and the likeliest spots on the screen and takes
  everything else away, for a phone that leans on the monitor. When the phone is turned sideways, the map and the odds
  stand side by side.
- **The call out loud.** The likeliest spots are read out each time your ring changes. Off until you switch it on in
  Settings.
- **The screen stays on** while a ring is on the map.
- **Vibration** when you place a ring and when a photo has been read, in Chrome on Android. Safari does not offer it to
  web pages.
- **`SHARE`** passes the call as a line of text to another app, for the team chat. Where the browser cannot, the button
  says `COPY`.
- **Without a connection** the page opens and reads photos as well, once it has been loaded over https. Your rings are
  kept in the browser until you start a `NEW GAME`.

### What the page leaves to Windows

The overlay and the two hotkeys are not in the page: a browser cannot draw over a game or hear keys pressed in it. The
phone beside the keyboard takes the overlay's place. The data files are kept in the browser. `Import Data...`,
`Export Data...` and `Reset Data to Defaults` are in Settings, and both versions read the same files.

The odds, the sentences and the picture reader are the C++ code of the Windows program, compiled to WebAssembly. The
page therefore gives the same answers.

Photos and screenshots are read on the phone. They are not sent anywhere, and the page loads nothing from other sites.

### Browsers

Safari on iOS 16.4, Chrome 111, Firefox 114, or a later version of one of them. An older browser gets a page that says
so. The first visit loads 6.3 MB, or 3.2 MB from a server that compresses. Two thirds of that is the picture reader,
which comes after the page can be used. The large picture of a map (0.4 to 1 MB) is loaded when you first zoom in on
it.

[web/README.md](web/README.md) describes the files, how to build the WebAssembly modules, and the tests.

## Theme

| Use | Color |
| --- | --- |
| Background of windows, pages and the overlay | `#000000` |
| Cards | `#121212` |
| Buttons, fields and lists on them; the same under the pointer | `#1F1F1F`, `#2E2E2E` |
| Lines around cards; lines around what can be pressed | `#2A2A2A`, `#616161` |
| Accent: the odds ring, chart bars, the map's shading and circles, the mark under the open page | `#FF0000` |
| Red areas with white text: main buttons, the selected ring card and map button, badges | `#EB0000` |
| The same under the pointer | `#C80000` |
| Inactive accent: switched-off red buttons, the part of a bar that is not filled | `#800000` (maroon) |
| Text | `#FFFFFF` |
| Secondary text | `#A8A8A8` |

Red areas that carry white text are a shade deeper than `#FF0000`, because white on `#FF0000` is only 4.0:1.
Contrast of the text and background pairings: white on black 21:1 and on a card 18.7:1, gray on a card 7.9:1
and on a button under the pointer 5.7:1, white on red 4.6:1 and on maroon 11:1. All are above 4.5:1; a test
computes them from the style sheet and fails if one drops below. Another test fails if any color of the style
sheet or of the app's own drawing is a yellow.

Sentences are set in Barlow, headings, labels and figures in Barlow Semi Condensed. Both typefaces are compiled
into the program; their license is in `resources/fonts/OFL.txt`. FreeType, which comes with Qt, draws them on
Windows as well (`resources/qt.conf`): Qt's own way there sets small letters unevenly or gives them colored edges.
Text smaller than 15 pixels is a weight heavier (medium), because thin light strokes look dim on black.

The colors are defined once, at the top of `resources/stylesheets/theme.qss`. To change them, put an edited
copy at `resources\stylesheets\theme.qss` beside the program; it is used instead of the built-in one. A
color written wrongly keeps its built-in value.

## Data files

Three files in the `data` folder beside the program (or, when that folder cannot be written to, in the
user's application-data folder; Settings shows which). [data/README.md](data/README.md) documents every
field. In short:

`maps.json` is a list of maps:

```json
{ "name": "E-DISTRICT", "pois": [ { "name": "Resort", "x": 438.5, "y": 442.8 } ] }
```

`zoneStats.json` is a list of ending statistics:

```json
{ "map": "E-DISTRICT", "ring": 2, "poi": "Resort", "probability": 0.12, "sampleSize": 4022 }
```

- Positions are in meters from the top-left corner of the map picture.
- `probability` is a fraction (`0.12`) or a percentage (`12`).
- **Placeholders:** a location at `0, 0` is "position not known", `"probability": 0.00` is "share not
  known", and `"sampleSize": 0` is "no games counted". The app shows such values as `N/A (PLACEHOLDER)` and
  never as if they were measured.
- **Where real data goes:** add the location to `pois` in `maps.json`, then add one row per ring (2, 3, 4)
  to `zoneStats.json` with the measured share and the number of games counted.

The shipped files are real data, not placeholders: 10,743 recorded games across the five maps, taken from
V1 (`tools/export_v1_data.js` rebuilds them). `maps.json` also carries optional fields the spec does not
name (map size, ring radii, pull center, measured accuracy); a map that leaves them out gets stand-in
geometry and is marked `placeholder geometry`.

A saved edit is picked up within a second. A file that is broken by an edit is refused with the file, the
entry and the reason, and the last good data stays in use. `Import Data...` copies chosen files in,
`Export Data...` copies the current ones out, `Reset Data to Defaults` restores the built-in ones. If one of the
files cannot be written, the others stay as they were.

## Defaults

| Setting | Default |
| --- | --- |
| Capture hotkey | `ALT+Z` |
| Overlay hotkey | `ALT+Y` |
| Overlay enabled | yes |
| Overlay opacity | 70% |
| Overlay size and position | 440 x 190 at most, centered in the upper part of the main screen; the panel is as tall as its text |
| Initial map | E-DISTRICT |
| Initial ring | Ring 2 |
| Colors | as in [Theme](#theme) |

`initialMap` and `initialRing` can be changed in `config.json`.

## Acceptance criteria

How each criterion of the build specification is covered. "Tests" are the automated tests in `tests/`: 26
programs with 902 test cases that run without a display, on Linux and on Windows, and two that need the desktop
of a Windows machine. Of those, `tst_desktop` captures it and `tst_desktopapp` runs the whole app beside a
stand-in for the game, at 100% and at 150% scaling. Whether every text finds its room is tried on that desktop once
more. "Windows" marks what only the game and a PC for playing can show (see [Limits](#limits)); the manual
checklist covers it.

| Criterion | Covered by |
| --- | --- |
| Launches on Windows; main window and overlay appear with the specified layout | Tests for the layout and for launch (`tst_app`, `tst_appwindow`, `tst_home`, `tst_overlay`, `tst_desktopapp`). Windows: checklist step 1. |
| All V1 features function | Tests: the odds are compared with V1's own output on recorded games (`tst_engine`), the screenshot reader on seven real screenshots of the game (`tst_realscreens`) and on generated ones (`tst_detector`, `tst_rings`); upload, tap, ring and map selection, zoom, warning and results in `tst_home`, `tst_maprenderer`, `tst_gamestate`, `tst_captureflow`, `tst_app`. |
| Overlay toggles with ALT+Y, stays on top, is draggable and resizable in adjust mode, does not interfere with game input | Tests for toggling, the window flags, dragging, resizing and persistence (`tst_overlay`, `tst_app`), for making way for the main window (`tst_makeway`), and for lying on top of the game, clicks reaching the program under it and the keyboard staying there (`tst_desktopapp`). Windows: the same over the game, checklist step 8. |
| ALT+Z captures the map or shows the "No map detected" message | Tests with pictures of a desktop, with and without a map (`tst_capture`, `tst_captureflow`, `tst_app`), and with the seven real screenshots on a Windows screen (`tst_desktopapp`). Windows: the game itself, checklist step 7. |
| Hotkeys can be rebound; invalid bindings are rejected; defaults can be restored | `tst_hotkeys`, `tst_settingspage`, `tst_app`. |
| JSON files load names and stats; edits and imports update the app | `tst_datamodels`, `tst_settingspage`, `tst_app`. |
| Maps page lists the five maps and their locations; detail pages show the four sections | `tst_maps`, `tst_poistats`. |
| Black, red and white theme, no yellow, sufficient contrast | `tst_theme`, and a pixel test over the painted pages. |
| All defaults are set | `tst_settings`, `tst_app`. |
| All UI text matches the specified labels | `tst_app` checks every fixed label on the running app; the pages' tests check the composed sentences. |

`tst_app` also walks steps 2 to 6 of the manual checklist with the mouse, so what the checklist says will
happen is what the program does.

The page for the phone has tests of its own in `web/tests`. They compare the two WebAssembly modules with V1's numbers, and
use the page in the browser engines of Chrome, Safari and Firefox: a photo, the live camera, fingers on the map, no
connection, every control.

## Limits

- **Not tried with the game by its author.** Every push is built with Visual Studio and run on the desktop of a
  Windows Server 2022 machine at GitHub, at 100% and at 150% scaling, beside a stand-in for the game: another
  program that fills the screen with the real screenshots and has the keyboard. There the capture hotkey reads each
  of the seven off the screen, clicks go past the overlay, and the keyboard stays with the game. The hotkeys are
  sent there as Windows' own message; pressed on a keyboard they were tried under Wine 9.0, which runs Windows
  programs on Linux, along with moving and resizing the overlay, upload, paste, rebinding, and the data files. Still
  open is what only a PC for playing can show: the game itself, HDR, and several or turned monitors. The manual
  checklist is the test for those.
- **The overlay needs the game in Borderless Window or Windowed mode.** No ordinary window can be shown over an
  exclusive-fullscreen game. The capture hotkey asks the graphics card for the frame on the screen and so may
  read the map there as well; that has not been tried.
- **A game running as administrator** only passes ALT+Z and ALT+Y on when Ring_PredictV2 runs as
  administrator too. That is how Windows separates privilege levels.
- **The overlay shows in screenshots, recordings and streams** of the whole screen, as any window does. Windows can
  be asked to keep a window out of them, but on the tested version it refuses that for a see-through one.
- **The screenshot reader is verified on seven real screenshots and on generated ones.** The real ones are from
  Season 31, on Storm Point and World's Edge, from a game stretched to a wider screen. On 300 generated screens in
  eight sizes, stretched and not, half of them zoomed in, it named the map every time, missed 16 of 504 rings and
  made none up. It has not been run against a live game by its author.
- **A window in front of the map costs accuracy.** On 300 generated screens with this app's window in front of the
  map, everything was read on 204. The map was not found on 24, a ring was missed on the other 72, and one ring was
  read in the wrong place. Check the ring before confirming when the app says that part of the map was hidden.
- **A redrawn map needs a new picture.** The game changes its maps from season to season. The reader matches many
  points of the map, so it copes with a changed corner, but a map redrawn as a whole needs one more picture under
  `otherMatchImages` (see [data/README.md](data/README.md)). The pictures the app shows for World's Edge and Olympus
  are V1's and older than the maps in the game now.
- **Confidence is a rating, not a probability.** `Match nn%` is how well the picture matched the map
  (25% and up is medium, 40% and up is high); the ring confidence comes from how clearly the circle stood
  out.
- **No photo from a real phone was at hand.** The photo reader was built and tested on pictures that
  `tools/photograph.py` works out from screenshots: tilted, turned and out of focus, on curved monitors and on a TV
  across the room, with the pattern a camera sees on a screen, noise, and a lamp mirrored in the glass. It found the
  map on all 115 of them. In four of the five sets every ring was right, 92 of 92 photos; in the set with a strong lamp
  on the screen it was 16 of 23. How it does with your phone and your monitor is the first thing to try; the
  [manual checklist](docs/MANUAL_TEST_CHECKLIST.md) begins with that.
- **The page was not opened on a phone by its author.** Every push runs its tests in Chromium, in Firefox and in WebKit,
  the engine of Safari, on Linux, with the size and the touch screen of a phone and a stand-in for the camera. An
  iPhone, a real camera, vibration and the share sheet are left for the checklist.
- **The numbers in the specification's example** (`43%`, `ENERGY BANK`, `625` games) depend on the ring
  placed. The tests pin the wording and format of those lines, and the values against V1.

## Assumptions

- "Initial map: E-District" is the map named `E-DISTRICT` in `maps.json`; map names are uppercase in the
  data, as in the specification's example.
- The specification's own example for adjust mode is "hold Alt or use a context menu". Holding ALT cannot
  work while both hotkeys start with ALT and the overlay takes no input, so the mode is entered from
  Settings, and the overlay then has a context menu.
- The overlay first appears centered in the upper part of the screen rather than at its exact center, where
  it would cover the crosshair.
- The specification has the overlay on at launch and near the middle of the screen, where the main window opens too.
  It therefore shows at launch, and after that leaves the main window clear, as described under
  [Using the app](#using-the-app).
- "Capture the screen (primary monitor or full desktop)": every monitor is captured and searched, and the
  monitor with the strongest match wins.
- A capture or upload is applied at once and then confirmed or discarded, rather than held back until
  confirmed, so that the prediction is on the overlay immediately in a match.
- The specification's example text `25% — [Location]` is taken literally, with an em dash.
- Labels and sentences the specification gives appear letter for letter, capitals included. Sentences it does
  not give are written in normal case, because they are easier to read that way.
- The specification calls its color codes examples. Red areas with white text use `#EB0000` instead of
  `#FF0000`, so that the text on them can be read.
- Opacity 0% is allowed, as the specification's 0 to 100 range says, with a note in Settings that the
  overlay cannot be seen at 0%.
- Closing the main window quits the app and releases the hotkeys.
- "Not an app, a web browser" for the phone: the page has no installer and no manifest, and it never asks to be put on
  the home screen. "Take a picture of a ring" means a photo of the game's screen with its map open.
- The page keeps the labels of the Windows program. Where the action is a phone's own it has a label of its own, in the
  same style: `TAKE PHOTO`, `TAP THE MAP`, `SHOW PHOTO`, `SHARE`.
- The detailed assumptions behind the data (what "probability" scales, what the placeholders mean) are in
  [data/README.md](data/README.md).

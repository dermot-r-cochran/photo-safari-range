# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working
with code in this repository.

## What this is

A one-file browser arcade about wildlife photography. Open `index.html` in
any browser: no server, no build, no dependencies, no network, no
framework. The player drives a range or sits a hide, raises the camera on
an animal, reads what the animal is doing, matches the shutter the spotter
asks for, and shoots. The plate scores on that match and on the framing.
The contact sheet saves to localStorage.

It began on 2026-09-17 as the rebuild of four hosted-builder prototypes
that Dermot abandoned that day (and retired outright on 2026-09-19: they
are not named or linked anywhere in this repository): the builder could not keep the
apps consistent across changes. The design features worth keeping were
written down first (in design notes on his machine, summarised in the README) and the source was not exported. This is not a
port of any of them.

## Status: frozen, except real defects and new plates from the field

Frozen on 30 November 2026, and confirmed on 29 December 2026 (Dermot,
verbatim: *"keep the November terms"*). Two things still land: a fix for a
real defect, and a new plate from a real outing with no engine change
(Zambia 2027 is the obvious one). No new feature, no polish, and no
next-improvement read. The page stays published and linked, and the
repository is not archived. It reopens further only when Dermot says so.

## The prime directive

**Everything the player can meet lives in the WORLD DATA section at the
top of `index.html`'s script, and the engine below it never needs editing
to add an animal, a behaviour, a range or a light.** The rules follow from
that, and they are the `four-islands-quest` rules this repository inherits:

- **No dependencies, no build step, no network calls, no framework.** Not
  in the page, not in the tools. `tools/check.js` runs on the Node that
  ships with the CI runner and installs nothing.
- **One reviewable file.** Plain literals in one place; don't split,
  minify, or move content into JSON the page fetches.
- **Never rewrite `index.html` programmatically.** Author by hand or with
  an assistant. The check loads the script into a bare VM context (no
  `document`) and reads the `RANGE` export at the end of the engine's pure
  section; everything that needs a document sits below that export inside
  the `if (typeof document !== "undefined")` block. `tools/check-play.js`
  runs the same script a second time with a stub document, so that block
  is played too (see *The page is played without a browser*); it reads
  nothing out of the file but the element ids and the canvas size.
- **The page works with no picture files.** The animals are canvas
  silhouettes, and a plate with no frame shows the crop alone.
- **The photograph comes after the verdict, as a comparison.** `PLATES`
  lists the author's own frames (file, animal, behaviours, title, alt,
  caption), copied at site size from the portfolio under its licence.
  After a shot that hit something, `plateFor` picks a frame of the same
  animal and behaviour, else any of the animal, and the card shows it
  under *The frame this was learned on*, with the player's crop inset. It
  never stands in for the score; the stars and the verdict are the
  player's plate. Dermot's choice, 2026-09-17, over generated sprites
  ("option 1"): the frames are the one asset no other safari game has.
  Captions state no settings unless the point of the frame is the
  settings (The Break); the site JPEGs carry no EXIF, so nothing is
  invented. The check holds every plate to a file, an animal, behaviours
  that animal has, and words, and every file under `images/` to a plate.
  Only the author's own photographs, ever.
- **A folder plate may show the frame the author got wrong the same
  way** (Dermot, 2026-09-25, "1 - Yes" to a miss plate by the coaching
  key). `MISSES` lists his own misses, each with a `fault` that is a key
  of `COACH.tips` (dark, slow, fast, noise, small, cut, diffraction,
  miss), an optional `animal`, and file, title, alt and caption. After a
  shot that is not a keeper, `missFor(fault, animal)` picks the plate's
  own animal first, else any frame of that fault, and `showPlate` shows
  it under *The frame this was got wrong on* with the crop inset, exactly
  as a keeper shows its frame; a fault with no frame shows the crop
  alone as before. **A miss of another subject may show a blurred or empty
  scene, never a different kind of animal; if the animal is still
  recognisable it may only be used as a miss for its own kind**
  (Dermot, 2026-09-25, in those words, after the game showed flamingos
  for a flat-topped acacia). The test is the frame, not the subject: a
  miss marked `scene` ("blurred" or "empty") has no animal in it a
  viewer could name (a soft shape in haze, *Ostrich in the Haze*; *The
  Line Before the Sun* and *Elephants at Eighteen Millimetres* were marked
  empty until 2 November 2026, when the zebra frame showed for a meteor
  and a look found the animals in both plainly nameable, so each stands
  for its own kind now) and the lesson is the same under any
  heading, so it stands in for any subject; a frame without the mark
  shows an animal that can still be named, however soft, and stands in
  for that animal alone, or, where the animal is in no cast (the
  flamingos, the wildebeest), for nothing. The gazelle at a sixtieth is
  the worked example of the second half: smeared, but plainly a
  gazelle, so it shows for gazelles only. An empty frame borrows a
  scene frame like any other. The check holds `scene` to its two values
  and walks every subject against every miss for the rule. Real frames from the archive at site size, as shot
  except for a healed dust spot; the caption may state settings, since
  the settings are the point, and the alt never does. The check holds
  every miss to those fields, to a fault the coaching knows, and every
  file under `images/` to a plate or a miss. The plate's second button
  reads *To the folder* when the frame had an animal in it and *Clear*
  when it was empty (Dermot, the same day: a non-keeper is a negative
  example to learn from, so *Discard* said the wrong thing). It only
  removes the card; the day's record keeps every shot for the coaching
  either way.

## A frame is shown only at its own hour

Dermot, 2026-10-23: *for each stop check the time of day for each photo
aligns with the hour of the stop*. Every frame in `PLATES` and `MISSES`
carries `hours`, parts of the day from `HOURS` (dawn 05:30, morning
07:00, midday 11:30, afternoon 15:00, dusk 18:00, night 19:15), and
`plateFor` and `missFor` take the clock and keep only frames whose
`hours` hold `hourOf(clock)`; with no clock (the night sky) any hour
stands. Where the caption or alt names the hour, that is the tag; where
it does not, the light in the frame is read: a low warm sun is morning
or afternoon, plain daylight is morning, midday and afternoon. The site
JPEGs carry no EXIF, so a tag read from the light is a judgement, and
the originals on `F:` can correct it. A stop with no frame of its hour
shows the crop alone; `tools/check.js` prints those stops as a note.

## A frame the portfolio took down is a miss, never a keeper

Dermot, 2026-10-23: *pull in more photos from my site as needed,
including unlisted as negative examples*. The portfolio's own rule is
that its unlisted pages are the negative examples of its bar, so a frame
it unlisted for quality goes in `MISSES` with the fault the portfolio
named, never in `PLATES`. *Vulture Landing* (wing edges moving: `slow`),
*Puffball with a Fly* (focus past the subject: `miss`) and *Bumblebee on
Giant Scabious* (a speck: `small`) moved there that day; *African Fish
Eagle* (soft all over, for no cause the record names) left the game,
since no fault here describes it. A page unlisted as a duplicate is not
a quality unlisting and may stay a plate. Before adding a plate, check
the portfolio page carries no `unlisted: true`.

## The one rule the game teaches

The shutter follows the animal. Every behaviour in `BEHAVIOURS` carries
the shutter it asks for and a one-line ethogram note; the scorer
(`score`) gives three stars for a match with a clean frame, loses one for
a stop slow, two for two stops slow, one for two stops fast, one for a
frame-edge cut, one for a speck. Two stars is a keeper. A stop fast is
free except for the ISO it costs, and the verdict names the noise from
the body's `noiseFrom`. Two stops fast is free while the ISO stays at or
under `freeIso(body)`, two steps under `noiseFrom` (400 on the DSLR, 1600
on the mirrorless), and costs a star above it; until 2026-11-07 the scorer
and the day's record held the DSLR's 400 for both bodies, so the default
hide called a shot at ISO 1600 on the mirrorless *Noise for nothing*. Change a threshold only when the field notes in
`dermot-cochran-photography` change; say which note.

`tools/check.js` pins these numbers under *the one rule, in the README's
numbers* (added 2026-11-07 on the next-improvement question): the shutter
each behaviour asks, on the animal the README names it for, the stars a
slow stop, a cut and a speck cost, and the two stops fast that cost
nothing in the heat and a star at last light. Until then the scorer check held only
the shape (a match is three stars, a keeper is two), so the walking shutter
could go to 1/500, or the star a cut costs go altogether, and every check
stayed green; a run against each of those breaks found exactly that. A
threshold change now fails the check until the number in it changes too,
which is where the note from the field goes.

## No makes or models

Dermot's rule, 2026-09-17: the game (and the tutorial) name no camera or
lens make or model, so nothing reads as endorsement or criticism. His
photography site is transparent about the gear; here the bodies are "the
older DSLR" and "the newer mirrorless", the lenses "the long zoom at
400 mm" and "the 70 mm macro", and the numbers are stated as one camera's
without the name. The frames under `images/` carry no EXIF, so nothing
leaks that way either. Keep it that way in data, verdicts, comments, the
README and the check's messages.

## Animals belong where they live

Dermot, 17 Sept 2026: "I did not see any Meerkats in Kenya last year."
Quite right: meerkats are southern Africa's, and the Mara's sentinel on a
termite mound is the banded mongoose, which replaced it the same day. The
prototype had put the meerkat there and it was carried over unchecked.
Before adding an animal to a range, check that it lives there; the
spotter's calls are only worth anything if they are true.

## Tone

- Nothing is killed on the range. Predators stalk and rush; prey runs;
  the count does not drop.
- Stay in the vehicle is the guide's hard rule and the spotter says it.
- Written by a novice for other novices; no judging register, no claims
  of expertise. The camera's numbers are one camera's and the README says
  so.
- Two registers, split by time (Dermot, 2026-09-28). **In the moment,
  imperative:** the spotter's calls and the guide's live settings advice
  (`ADVICE`, shown in the Asked panel while the camera is up) tell the
  player what to do, because *those are time-bound and time-sensitive
  decisions where a novice needs more direct guidance* (his words). *Open
  the aperture*, *rest the camera on the beanbag*, *focus on the eye*.
  **Afterwards, advisory:** the end-of-day coaching (`COACH`) says what
  happened and what would have done it, not what to do, on his general
  rule for teaching (*don't tell the reader or student what to do, but
  offer advice, wisdom and general principles*): *a click up before the
  subject moves is the whole difference*, not *turn the wheel up*. The
  controls help and the README's how-to-play steps describe the game and
  may say press and shoot.
- The portfolio carries no generated images. This game may, under
  `images/`, at its own address, never inside the portfolio's pages.

## The clock is the limit, not a stroke count

Dermot, 2026-09-19: *Range game is time limited rather than counting
shots. It was no penalty for non-keepers.* The tutorial scored like golf
(every press a stroke, par one a stop) until 2026-09-21 and now counts
keepers per stop; this game keeps neither strokes nor a per-stop count,
and should not be made to. The day's clock is the whole constraint: a plate for the
folder costs the minutes it took and nothing else, the sheet counts what
was kept, and the end-of-day card gives keepers from shots as a tally
with one piece of coaching, never as a score against par. Don't add
strokes, par or a penalty for a miss here.

## South Luangwa

Added 2026-09-17 for Dermot's 2027 Zambia trip, on his choice of small hard
subjects over elephants: `seat: "walk"` (a third of the jeep's pace, and
the shy ones run from anyone moving within a longer range), a `night`
light with `lamp: 1` (dark outside a circle that follows the aim; an
animal outside it cannot be focused or shot, and the ISO is 3200 at every
shutter), animals marked `prize` (a keeper is a "hard plate", counted on
the sheet) and `night` (spawns only on a lamp light). A range lists its
`lights`; the default is the three day windows. Until he has been, the
leopard, the serval and the hippo show his Kenyan frames, each caption
naming the place it is not (Dermot, 2026-10-23: *pull in more photos
from my site as needed*); the rest show the crop alone.

## Night Sky

Added 2026-09-17 at Dermot's one word, *Astrophotography*, and his
choice of a range in the game over a trip note or a tutorial stop. It
introduced the one structural change since the first commit: shutters are
strings on named `SCALES` (`day` in fractions, `sky` in seconds and
minutes, both ordered slowest to fastest so the scorer's stop arithmetic
is unchanged), a range names its `scale`, a light names the scale it
prices, and `SCALE_WORDS` overrides the verdict words where a stop over
means lines rather than smear. Sky subjects are animals with `sky: 1`
(hung at a height of the frame, drawn by `drawSky`), `unique: 1` (one
moon), and `only: [lights]` (no moon on a new moon, no core under the
moon). The seat is `tripod`: nothing drives, nothing spooks. Saved plates
from before the change carry a numeric shutter; `shutterLabel` reads both.
The numbers are one camera's again: the 500 rule at the 18 mm end of the
zoom on the crop body, and ISO 3200 as its ceiling.

## Beech Wood, the macro range (named Home Ground until 2026-09-19)

Added 2026-09-17 at Dermot's "a macro range for flowers, insects and
mushrooms". Same day scale, `seat: "walk"`, `wood: 1` (trunks instead of
crowns on the horizon), and the first range with its own `pulls`: the
three magnifications 1:4, 1:2 and 1:1, each with a `note` for the HUD and
the last two with a `verdict` line the scorer appends to any plate that
hit (`pullsFor`). The depth-of-field numbers are the tutorial's: about a
millimetre at 1:1 and f/8, a few millimetres at 1:2, diffraction from
f/11 and the effective aperture two stops darker at 1:1. Behaviours
`still` (1/125, the hand-held floor at 70 mm), `breeze` (1/250),
`working` (1/500) and `crawling` (1/250); insects `spook` on foot. Three
lights: bright overcast (the macro light), dappled sun, the woodland
floor. Fifteen frames from the portfolio's Macro and Nature pages;
two are stored under their page slug because the site file is a camera
name (dsc_1030, dsc_1000). Aperture is still not a control the player
sets; the pulls carry its cost in words. If that ever changes, it is a
second axis on the scorer, not a new range.

## Fifteen Acres

Added 2026-09-19 at Dermot's word (*Fifteen Acres range sounds great*),
the evening of the club's Phoenix Park deer morning in mist. The range is
the Saturday Shutters deer outing on the walk seat: a `shutters` day (the
rut at nine, the herd in mist, coffee at half eleven, back across the
acres under overcast, home at one), three behaviours of its own (`alert`,
`groaning`, `sparring`), fallow buck and doe with a jackdaw and a hooded
crow, and a rutting buck that spawns under the rut's light alone through
`only: ["rut"]`, the first use of `only` for a day light rather than a
sky one. The park's fifty metres is the range's own rule, the way "stay in
the vehicle" is the jeep's: the herd keeps it, so the long zoom is the
lens, and the note says what 50 mm gives at that distance (the field, with
deer in it a fortieth of the frame each). Its two plates are from 19
September 2026 at 50 mm, and their captions name the focal length because
the lens is the point of the frame, which is the one case captions state
a setting. Dermot's rule the same day, for this game and the tutorial:
example frames need not be on the portfolio site, but every one must be a
real photograph or an edit of a real photograph. Two frames from the rut
on 31 October 2026 joined the plates on 2 November (Dermot: *would benefit
from some of my recent deer photos*): *Doe at the Rut* (the doe, alert) and
*Reading the Air* (a young buck, alert, scenting a doe). Neither shows the
rutting buck groaning or sparring, so those stops still show the crop
alone, and that is the shooting list for next October.

## A break never interrupts a shot

Dermot, 2026-09-19: *don't suddenly stop for a break in the middle of an
active shoot*. Until then `tickClock` showed the pause card the instant
the clock crossed into a `pause` or `end` leg, and `showPause` put the
camera down on whatever it was on. Now a leg that stops the outing
(`stopsFor`) is held while the player is shooting (`shooting`: the camera
up with an animal in focus, which on a hide clears when the plate
empties): `holdLeg` records it in `state.waiting`, the guide says
`WORDS.wait`, the HUD clock names the leg waiting, and the card comes on
the first tick after the camera is down or the focus is gone, or at once
on N. The clock runs on while a stop waits and `clockAfter` keeps
`resumeAfterPause` from rewinding it, so a break taken late is short and
the legs after it come at their own times. A light window is not held:
it changes over the finder as before. The check holds `stopsFor` to the
legs' own words and `clockAfter` to never turning the clock back.

`tools/check-play.js` plays the hold itself (added 2026-11-08 on the
next-improvement question; until then the README said the hold had no
test): on the Zambezi Hide, where the camera is up from the first minute
and nothing drives, it runs the clock to a few minutes before breakfast,
puts an animal of the cast in the frame (sweeping the aim across the bank
if none is there), and crosses into the break with the camera up on it,
holding the page to each promise above: no card, the HUD and the guide
say the break waits, the clock runs on, C brings the card at a time after
the leg's start, Continue goes on to the heat and never back. The day's
second break is held the same way and taken at once with N. Then the hide
is sat again from camp and breakfast held a second time, and this time
nothing is pressed: the aim moves a pixel with the subject still in the
frame and the break is still held, then goes to a piece of empty sky (the
top of the picture, swept until the Asked panel says nothing is in the
frame), and the card comes on its own without a key, at the clock's own
time, with the HUD's *waits* gone and Continue going on to the heat
(added 2026-11-09; until then this was the one route the check did not
play). Run against a page with the hold removed, the card rewinding the
clock to the leg's start (caught on both routes), the camera-down release
removed, the HUD's *waits* dropped, the release keyed on the camera alone
so a subject leaving the frame brings no card, the focus kept on a
subject the frame no longer holds, *waits* left on the HUD under the
card, or any move of the aim releasing the hold, it fails on each.

## The sky follows the hour and the weather; short grass; a jeep

Dermot, 2026-09-25, three notes in a row: *show sunrise and sunsets in
the background graphics at appropriate times of day*, *otherwise the
background sky could be blue or gray depending on the weather*, *the
foreground could include short grass*, and *the vehicle icon could look
more like a jeep*. Each light in `LIGHTS` carries a `sky` (top and
bottom); `first` and `last` carry `sun: "rising"` or `"setting"`, and
`skyAt(range, light, clock)` in the pure section gives the sky's two
colours and the sun's height, 0 on the horizon at the start of first
light and the end of last light, 1 well up, the colours going to the
heat's blue as it climbs; without a day clock the sun sits a third of
the way up. Overcast and mist are grey, the heat and dappled sun blue,
night dark; the night sky range keeps its own scene. `draw` paints the
sun with a glow before the far band, so it sets behind it; a band of
short grass, dense and low, scrolls at the jeep's speed across the
foreground; and the jeep is a safari vehicle in profile, bonnet low at
the front, an open cab under a canvas roof on a roll cage, wheel arches,
a spare on the back and a bar on the front. The range's own `sky` is the
fallback for a light without one. The About card's *the thresholds are
one camera's* became the author's two cameras' the same day (his note:
*not just based on one camera*), since the two bodies score differently.

## An animal scrolls with the ground it stands on

Dermot, 2026-09-25: *some animals appear to walk backwards*. The grass
rows scroll by depth when the jeep moves (`0.3 + 0.7 × depth`), but every
animal scrolled at 1, so a distant animal slid across its own ground and,
with the jeep reversing, walked backwards to the eye. `parallaxOf(a)` gives
an animal the ground's factor at its depth (birds and the sky at 1), and
`boxOf`, the spook check, the respawn and the new-cast placement all use
it. An animal's own walk is still `SPEED × (0.4 + 0.6 × depth) × dir`.

## The mover's buttons follow the seat

Dermot, 2026-09-19: *Driver buttons would be just Walk or Move buttons
for Ireland*. The pad's two off-camera buttons were "Driver" on every
range. `drawPad` now labels them from the seat: "Driver" in the jeep,
"Walk" on foot (the Irish ranges, and South Luangwa, which is walked
too), and hidden in the hide and at the tripod, where `driveOn` does
nothing. The three live lines that said "drive" ("drive closer", "Drive
on", "A or D: drive on") say walk on a walk seat. `buildCamp` calls
`drawPad` so the pad matches the range picked at camp before the outing
begins. Keyed on `seat`, not `country`: a future walked range anywhere
gets it, and a driven one in Ireland would not.

## The Asked panel's empty lines follow the seat too

Found 2026-10-28 on a cold play of the page as it opens: in the hide,
with nothing under the centre of the frame, the Asked panel said *Move
the aim, or drive closer*, and with the camera down, *Drive on*; the
hide has no mover, and the HUD and the pad already knew it. The two
lines were keyed on walk against everything else. `SEAT_WORDS` in the
world data now carries a `frame` and a `range` line per seat (the jeep
drives, the walker walks, the hide and the tripod say wait in the
guide's own words from the start of the sit), `emptyWords(range, where)`
in the pure section reads them, and the check holds a seat that cannot
move to never being told to, and a seat that can to being told which.
A new seat gets the jeep's lines until it has its own.

The day's cards follow the seat on the same rule (2026-11-07): the hide
shared the drive's `safari` day, so its breakfast card had the driver
looking at the tyres. `DAYS.hide` keeps the drive's hours with its own
breakfast, on the platform, and the check holds a range that does not
drive to a day whose pause and end words name no driver, drive or tyres.

The support's answer follows the seat on the same rule (2026-11-23, on
the next-improvement question, found on a cold play of the page as it
opens). B rests the camera on the beanbag or the tripod and somebody says
so. The two lines sat in the page section, keyed on walk against
everything else, so the hide got the jeep's: at first light on the hide
the guide's advice for a still subject, at the settings the page opens
with, is *rest the camera on the beanbag*, and pressing B was answered by
*Driver: Beanbag on the sill. Engine off.*, and taking the camera back by
*Camera in the hand. Driving on.*, on a range whose own note says there
is nothing to drive. `SEAT_WORDS` now carries a `support`
per seat (who answers, and the line `on` and `off`), `supportWords(range,
on)` in the pure section reads it, and `toggleSupport` says what it
returns. The jeep's and the walker's lines are word for word what they
were. The hide's are the jeep's with the engine and the driving cut, said
by the spotter, who already speaks the hide's calls and its held breaks.
The tripod seat has none, since the tripod is always up there and B does
nothing. `tools/check.js` holds every seat but the jeep to an answer with
no driver, drive or engine in it, the jeep to its driver, the walker to
the guide and the tripod, and the tripod seat to silence;
`tools/check-play.js` sets out on every range, presses B on and off with
no time run (so no tip of the guide's is due to speak over the answer),
and holds the radio to the seat's own words. Run against the hide given
the jeep's lines, a page that ignores the data, the hide with no answer,
or one of its two lines left as it was, a check fails on each; the page
ignoring the data is caught by the play check alone.

## Three mode buttons, the range sets out, the level follows the clock

Dermot, 2026-09-19, three directions in one line. **The mode dial is
three exclusive buttons** (*Mode dial on range game as three exclusive
buttons*): the rotating dial and its face are gone; `#modes` holds S, A
and M, `setMode` picks one, `drawPad` lights it, and the S, A and M keys
pick them (Dermot, 2026-09-25: *A should mean aperture mode*; until then
A and D drove and M walked the dial, and driving is the arrows alone now,
with the camera down). **Picking a range sets out** (*Once the
hide or range is selected the sit/drive/walk should be automatic*): the
camp card is the body row first (the range's own body, the DSLR, the
mirrorless: `state.bodyChoice`, null for the range's own), then the two
light choices the day does not make, then the ranges by country, and a
range button calls `begin` straight away; the Go button is gone, and
Space or Enter at camp still begins on the last range. **The light level
follows the clock** (*light level should depend on clock time of day*):
`evAt(range, clock, light)` in the pure section gives the exposure value
the clock has, a window's `ev` at the middle of its leg, straight between
the middles of the day's light legs, and `EDGE_DROP` (1.5 stops) darker
at the first lit minute and the last, so first light at a quarter past
six is not first light at half eight. A day whose legs name no light (the
wood's walkabout) keeps the window chosen at camp and still falls off to
its two ends; a lamp light is the lamp's at any hour; a range with no day
keeps its window's value. `lightNow()` in the page hands `{ key, ev }` to
`exposeFor` through `evOf`, which takes a key or such an object, so the
check's calls by key stand; the LCD shows the EV. The wood's weather and
the sky's moon are `state.lightChoice[range]`, the only lights still
chosen, and the check holds `evAt` to the window's own value at a leg's
middle, `EDGE_DROP` darker at the day's lit ends, inside the band between,
the lamp's value at any hour, and unmoved on a range with no day.

## The camera and the dial

Added 2026-09-17 at Dermot's "Shutter Speed, Aperture, ISO and other
settings", his choice of option 2 (the tutorial's three modes) over
shutter-only and over the full camera. `LIGHTS` are exposure values at ISO
100 (`ev`), a behaviour may override with its own (`sunlit`), each range
carries a `lens` (widest and narrowest stop, hand-held `floor` on its
scale), and `exposeFor(mode, shutter, aperture, light, behaviour, scale,
lens, support)` is the camera: S picks the smallest stop that keeps ISO
100 else opens up and raises ISO; A holds ISO 100 above the floor, raises
to `ISO_CAP`, then drops the shutter (`dropped`); M follows to the cap and
reports `under` and `over` in stops. The floor is four times longer on a
support. `score` takes the exposure, not a shutter, and adds the dark,
blown, diffraction and depth-of-field lines; a pull's `depth` words are by
aperture band (`apertureBand`). `ADVICE` is the guide's settings advice,
rules with `when` and `text`, first match spoken on focus every ten
seconds; `advise` is pure and the check runs it over modes, lights,
subjects and stops. Thresholds are the tutorial's and one camera's:
diffraction from f/11, plain at f/16; ISO 1600 noise, 3200 cap. The
things ruled out of the range on the same day, as the tutorial's job:
manual ISO, picture control and the vivid trap, focus modes, burst,
exposure compensation, white balance.

## The two bodies

Added 2026-09-17 at Dermot's question "what would the newer body do in that
situation in terms of autofocus?" and his "yes please" to a body option.
`BODIES` carries the older DSLR (the tutorial's numbers, `af: "centre"`) and
the newer mirrorless (`af: "eye"`, ISO steps to 12800, noise from 6400, diffraction
soft from f/8). A range names its default `body` (Zambia ranges the newer
body, Kenya and home the older) and may carry a `zlens`, the longer zoom the
newer body is paired with. `exposeFor`, `isoStep` and `score` take a body and
default to the older DSLR, so old calls stand; `ISO_STEPS`, `ISO_CAP` and
`DIFFRACTION` are the older body's by name. The free ISO for two stops fast
is the body's too: `freeIso(body)`, two steps under its `noiseFrom`. Focus: a centre body orders the
frame by distance from the aim; an eye body by size, and holds the pick
while it stays in the plate; the finder draws the eye box at the head end
the animal faces. The bodies are Dermot's own ([[camera-gear]] in his
memory): don't add a body he does not carry.

The guide takes the body too (2026-11-13, on the next-improvement
question). `advise` has a last argument, the body, defaulting to the DSLR
like the rest, each rule's `when` receives it, and the page hands it
`BODIES[state.body]`. Until then the line *You are paying ISO for speed the
subject does not need* was said from ISO 1600 on either body, and 1600 is
the mirrorless's free ISO: on the default hide, two stops fast at first
light, the guide said the ISO was paying and the verdict on the same shot
said the light had paid. The line is said from 1600 as before and never at
or under `freeIso(body)`, so from 1600 on the DSLR and from 3200 on the
mirrorless. No other rule changed; where the ISO line now falls silent on
the mirrorless, the next rule that applies is said, or nothing.
`tools/check.js` walks both bodies
over every day range's lens, cast and support, every mode, shutter and
stop and the light from the lamp's level to the heat's, and holds the
guide to saying it only where the verdict takes the star; it pins the four
numbers (the mirrorless silent at 1600 and speaking at 3200, the DSLR
silent at 800 and speaking at 1600). `tools/check-play.js` plays it on the
hide: the shutter kept two stops fast at the free ISO until the guide has
spoken of those settings or had its ten seconds, then the plate. Run
against the page as it was, a page that does not hand the guide the body,
an `advise` that ignores it, the line keyed on `noiseFrom`, on the free
ISO alone, or a step off, a check fails on each; the page not handing the
body over is caught by the play check alone.

## Adding to the world

An animal: add to `ANIMALS` with `name`, `latin`, `size`, `shape` (one of
the silhouettes the engine draws: horse, antelope, bovid, elephant, cat,
giraffe, upright, bird, blob, tree, and the wood's mushroom, flower,
berry, insect and ladybird; the sky's moon, stars, pole, core and
meteor), `colour`, `states` (weights over `BEHAVIOURS`), `spook` (0 for
animals that do not run from a jeep), `fly` for birds. A behaviour: add
to `BEHAVIOURS` with `asked` (a shutter on the range's scale), `verb` and
`note`, and its speed to `SPEED` beside it, 0 if it stands. A range: add
to `RANGES` with `seat` (drive, hide, walk or tripod), a `country` and a
`place`, a `lens`, sky and ground colours, a `note` in the register, and
a `cast`. Then `node tools/check.js`.

## Every behaviour has a speed, and the speed is world data

Found 2026-11-01 on a read of the step: `SPEED`, the table of how fast
each behaviour carries its animal along the ground, sat in the page
section, so the check could not see it, and the three Fifteen Acres
behaviours added on 2026-09-19 (`alert`, `groaning`, `sparring`) had no
entry. `SPEED[behaviour]` was undefined, the animal's `x` became NaN on
the first tick, and it was never drawn, listed, called properly or
respawned again: a rutting buck left the range the moment it groaned,
and every deer left the moment it went alert, so the Fifteen Acres
emptied of deer within a minute or two of setting out. `SPEED` now sits
in the world data under `BEHAVIOURS`, with the three at 0 (groaning's
note says he stands to do it; alert and sparring hold the animal where
it is), and the check holds every behaviour to a finite speed and every
speed to a behaviour. The engine's three reads of it are unchanged.

## The page is played without a browser

Added 2026-11-05 on the next-improvement question: most of the
README's "no test yet" lines were there because the page section (the
camp, the clock, the cards, the keys, the sheet) sits below the `RANGE`
export and `tools/check.js` loads no document. `tools/check-play.js` runs the same
script with a stub for the browser: every element the HTML gives an id
(parsed from the markup, with its `hidden` and the canvas's size, so an
id the page asks for and the HTML lacks is null, as in a browser),
elements that keep what is written to them, a 2D context that accepts any
call and draws nothing, a localStorage in memory, a `requestAnimationFrame`
the check pumps at twenty frames a second, and a `Date.now` that does not
move, so the seeded spawn is the same on every run. It then plays: the
camp as the page opens (a sheet saved by an earlier version reads back,
with a numeric shutter and an animal the cast no longer has), every range
from its camp button, thirty seconds of the outing, every key the pad
prints, a shot, a kept plate, the break card and Continue, the end card
and its tally, Esc, B pressed on and off on every seat (see *The Asked
panel's empty lines follow the seat too*), a break held for a shot (see
*A break never interrupts a shot*), a body chosen at camp, and the
guide's ISO line against the verdict on the hide's own body (see *The two
bodies*). The stub lives in the tool;
the page gets no test hook, and a new document API the page section uses
is added to the stub when the check fails with a TypeError naming it.

Its first run found three flaws, each repaired in the page section the
same day. `state.nextCall`, `state.nextRange` and `state.nextTip` are
timestamps on the outing's own clock `state.t`, which `begin` resets; the
three were not, so on the second range picked in one visit the spotter,
the Asked panel and the guide's tips were mute for as long as the first
outing had run, and the Asked panel kept the first range's list (a hippo
on the Amber Range, seen on the live page). They start at 0 with the
outing now. Esc on a break or end card did nothing: the key handler let
it past the card's first guard on purpose and a second guard below
swallowed it, while the pad's own Pack up button worked; the line moved
above the guard. And with the camera down nothing redrew the HUD, so its
clock and the LCD's level stood still between stops; `tickClock` redraws
them when the minute changes.

## Publishing

`.github/workflows/pages.yml` serves `index.html` from GitHub Pages on
every push to `main`, like the tutorial repo. CI (`ci.yml`) runs the check
on every PR and installs nothing, with `tools/check-docs.js` beside it (the
README's relative links resolve, no Markdown file has a second front-matter
block, and the README's frame counts match `images/`) and
`tools/check-play.js` (the page boots and every range plays). Every capability the
README lists names the check in `tools/check.js` that proves it, or says
"no test yet" or "not yet implemented" (Dermot, 10 October 2026); keep that
true when a capability or a check changes. A subdomain of the photography site can
point at the Pages site later with a CNAME; it is not set up.

## Licence

Engine MIT (`LICENSE`); the range content CC BY 4.0
(`CONTENT-LICENSE.md`). Any photograph of the author's own added later is
CC BY-NC-ND 4.0, the portfolio's terms, and excluded from the CC BY grant.

## The author's shooting list

`wantedFor(range)` is the cast animals with no photograph in `PLATES`. It
is the author's own note, not a goal for the player: it was shown on the
camp card until 2026-09-19 and read as an instruction (Dermot's note that
day), so the page no longer shows it. `tools/check.js` prints it per
range instead, and a plate of an unphotographed animal says only that
the crop stands alone.

## Ranges are named for a place and grouped by country

Every range names a place or a feature, never a country (Dermot,
2026-09-19: *name the place and group by country*). Each carries a
`country`, and the camp card lists the ranges under a heading per
country, in the order the countries first appear in `RANGES`. The macro
range was Home Ground until that day and is Beech Wood now; the
tutorial's route of the same old name covers three places and keeps it.

## The page opens on the Zambezi Hide

Dermot, 2026-09-27: *Let the Zambesi hide be the default starting point.*
`state.range` began as `amber`, the Maasai Mara drive, from the first
commit; it is `zambezi` now. That one field is the whole default: the
camp card lights the range `state.range` names, and Space or Enter at
camp begins on it, so the hide is what a player who presses on without
picking gets. The camp card's order is unchanged (Kenya still heads the
list, since it is the first country in `RANGES`), and nothing else
reads the starting range. Nothing is saved across visits; the page opens
on the hide every time.

## The hide looks onto a river

Dermot, 2026-09-27, asking how a fish eagle and grazing animals could
share a scene, and choosing the second of three shapes: draw the hide
scene as a river. The cast was right for the Lower Zambezi all along
(the fish eagle is the river's own bird, and puku, elephant and buffalo
come down the bank to drink), but `drawHide` painted the water as one
translucent strip at the near edge and the rest as land, so the eye read
grassland with a bird of prey over it. Now, on any range with
`seat: "hide"`, the ground is a river: the far bank runs from the horizon
to `BANK` (0.42, a depth of the ground, in the pure section), the water
from there to the hide, painted by `drawRiver` with the sky lying on it,
the sun as a streak under itself, a lip of mud at the bank's edge and
drifting ripples; the grass rows stop at the bank and the foreground
grass band is not drawn. `spawnPlan` puts a hide's ground animals at
the bank's edge (depth just inside `BANK`) and an animal marked
`water: 1` (the hippo, the only one) past it, in the river, where
`boxOf` returns only the part above the surface (`SINK`, 0.55 of its
height) and `drawAnimal` draws the body sunk and clipped at the
waterline with a ripple ring for a shadow, so the finder, the eye box
and the framing all see what shows. Birds are untouched and the eagle
crosses over the water as before. The check holds a hide's plan to
that: no ground animal in the water, no water animal on the bank.
The world data is the only place this is switched on: a new hide range
gets the river by its seat, and a new water animal by the flag.

## Work that needs the desktop

A Claude Code cloud session has this repository in a fresh container and
nothing else of Dermot's. It cannot read `F:\` (his photographs, the working
folder and its TODO lists), the local memory store, or a key that lives only
on his Windows machine, and the GitHub path it pushes through cannot publish
tags. **When a piece of work stops at one of those limits, the step that is
left gets an issue here labelled `needs-desktop`**, saying what is owed, the
exact command or file where it is known, and anything it waits on. A sentence
in a pull request body or in a session's closing report is not a record,
because nothing reads those again (added 2026-10-05 at Dermot's direction,
after a release tag in `star-rangers` sat unpushed for three days with a
sentence in a merged pull request as the only note that it was owed).

A desktop session lists the whole queue, across every repository, with
`gh search issues --owner dermot-r-cochran --label needs-desktop --state open`.
It checks the queue when it starts work, does what it can, and closes each
issue with a line saying what was done.

Two limits on what goes in. Issues here are publicly readable, so nothing
personal goes in one. And a decision that is Dermot's is not a desktop step:
it stays in the pull request that names it and does not take this label.

In this repository the usual case is **a picture that has to be made or
fetched there**: a frame of his that the portfolio does not carry yet is on
`F:\`, and an image generated for `images/` needs a key that exists only on
his machine. Name the file the game is waiting for.

## Related repositories

The map of Dermot's public repositories and what crosses between them is
`RELATED-REPOSITORIES.md` in `dermot-r-cochran/star-rangers`; this section
names only this repository's own neighbours (added 2026-09-29 at his
direction, after a session had to discover a sibling by listing his
repositories).

- **`dermot-r-cochran/dermot-cochran-photography`** supplies the frames in
  `PLATES` and `MISSES` (copies at site size under the portfolio's
  CC BY-NC-ND terms, 65 at the time of writing) and the field notes the
  thresholds follow, as *The one rule the game teaches* says. Copies, not
  links: a frame unlisted or re-edited there stays as it was here until
  someone copies it again, and the portfolio's pull requests say so when a
  frame this game carries changes.
- **`dermot-r-cochran/photo-safari-tutorial-game`** is the sibling this game
  was rebuilt beside: the older DSLR's numbers are the tutorial's, the
  no-makes rule was made here and applied there the same day, and the two
  registers rule is shared. Deliberately not shared: the scoring. The
  tutorial counts keepers per stop; this game runs on the clock, and *The
  clock is the limit* above says not to change that. No code crosses; each
  has its own engine and check.
- **`dermot-r-cochran/four-islands-quest`** is where the prime directive above
  was written; this repository inherits it whole, and the README names both
  it and the tutorial as the author's other one-file repositories.
- **`dermot-r-cochran/applied-statistics-for-AI-engineers`** is the other
  one-file page in the account, and where *advice, not orders* was first
  given (2026-09-28), the same day it reached this game's end-of-day
  coaching.

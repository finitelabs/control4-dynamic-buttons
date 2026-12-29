# <span style="color:#7C3AED">Changelog</span>

<!--
Template for a new release entry (copy below the heading, fill in, uncomment):

## v[Version] - YYYY-MM-DD

### Added
- Added

### Fixed
- Fixed

### Changed
- Changed

### Removed
- Removed
-->

## Unreleased

### Fixed

- Fixed a button keeping an old look or badge after a driver its expressions
  read from updated, until this driver was restarted. It now follows the new
  values.

## v20261217 - 2026-12-17

### Fixed

- Fixed the Button tab's Properties card clearing a typed setting when the
  driver turned it down. The typed value now stays, with the reason under it, so
  it can be corrected.
- Fixed the Button tab's Properties card showing old values after a setting
  changed elsewhere while one of its fields was selected.
- Fixed a button showing no picture in the Control4 app on iPhone and iPad until
  it was pressed, when its look is named with only a number. Remotes now show
  that look's name after a #.

<!-- #ifdef OSS -->

- Fixed the Prerelease Update Channel installing an older release when a newer
  beta was out.
- Fixed Update Drivers going back to an older release after Update Channel was
  set to Production.
- Fixed a failed driver update leaving the driver file empty or cut short. The
  old driver file now stays in place.

<!-- #endif -->

## v20261117 - 2026-11-17

### Added

- Added a badge's place at any corner, the middle of any side or the center of
  the picture, picked on a pad of nine spots

## v20261116 - 2026-11-16

### Added

- Added syntax help to the badge text

### Changed

- Changed the syntax help for Show when to cover only what an expression there
  can use

### Fixed

- Fixed round in Show when rounding a negative half toward zero instead of away
  from it
  <!-- #ifdef DRIVERCENTRAL -->
- Fixed the DriverCentral driver stopping during startup since v20261115, which
  left the button without its looks
  <!-- #endif -->

## v20261115 - 2026-11-15

### Added

- Added each look's picture on Halo and NEEO remotes
- Added a budget for each look whose picture changes, the new pictures it can
  add between controller restarts, with Driver Status showing how many it has
  used
- Added `json(text, "$.path")` to Show when, which reads one value from a
  variable that holds JSON text
- Added a Round choice for a live badge, so the number it shows rounds to the
  nearest 0.01, 0.1, 1, 10, 100 or 1000

### Fixed

- Fixed the Android app and touchscreens showing the driver's icon instead of
  the button's look
- Fixed the button going blank for a moment when it's pressed or changes look
- Fixed remotes repeating the button's name when the shown look is named as the
  button or its name starts with the button's

## v20261113 - 2026-11-13

### Fixed

- Fixed a button's picture going blank for a moment when Navigator draws it
  again. Refresh Navigators after the update for the fix to show.

### Changed

- Changed a badge's text from 5 characters to as many as fit, up to 20, with
  longer text drawn smaller
- Changed a button on remotes, and one whose picture hasn't loaded yet, to show
  the driver's icon instead of an empty tile

## v20261112 - 2026-11-12

### Added

- Added the Dynamic Button driver, a Navigator button with up to eight looks set
  up in its Button tab
- Added three icon packs that match the OS 3 and X4 looks, along with hundreds
  of included icons
- Added a search of free icon libraries online
- Added colors, tile shapes, size, position, glow and grayscale for each look's
  picture
- Added badges, and live badges that show a variable's value
- Added My images, so a look's picture can be an uploaded file, pasted SVG, or a
  picture from a web address that can refresh on a schedule or from programming
- Added Look Control, which changes the look on each press, only from
  programming, by other devices' variables, or by the devices bound to the
  looks' Button Links
- Added a Button Link for each look, which a press of the button taps as a
  keypad button does
- Added a timer on each look that shows another look, or the one before, after a
  set time
- Added Show Look, Next Look and Previous Look commands, with a Look variable
  and a Look Changed event
- Added an event for each look and a Look Is conditional
- Added Duplicate, Copy To, Export and Import for looks

# Changelog

## 1.0.8

- Built with the plugin SDK headers of POEFixer 438. Nothing changes in what the plugin does.

## 1.0.7

- Settings that cannot be saved are named in the program log with the cause, and a power loss right after a change no longer empties them.

## 1.0.6

- Path of Exile 2 1.0: the line to a monster's skill target follows the game's new action flags again (a monster using a skill was no longer recognised).

## 1.0.5

- Built with the current plugin SDK headers (desktop 396: the Well of Souls offers; desktop 395: merchant tab listings and item granted skills). Nothing changes in what the plugin does.

## 1.0.4

- Built with the current plugin SDK: a controller that is not XInput reports no port (-1) even when ready.

## 1.0.3

- Follows the program language (ten languages).

## 1.0.2

- Works with the separate menu window (POEFixer 366): the host hands the plugin the right drawing context for its settings tab and for its overlay.

## 1.0.1

- Rebuilt with the updated plugin SDK headers (POEFixer 365 adds optional calls for UI control names, stash objects and tabs, wider entity scans and the host automation flag). No change in what the plugin does.

## 1.0.0

- First release maintained by POEFixer.
- Rings now lie flat on the ground around the monster's feet; before, they were often drawn below the monster.
- Following monsters every frame now reads only the monsters on screen and is on by default, so rings stay on
  moving monsters instead of jumping a few times a second (Performance; a choice saved with the original plugin
  is kept).
- Much lighter on performance: only the monster list is searched, an empty area or a town is no longer searched
  every frame, and the reads per monster are spread over frames, so busy maps no longer slow the game down.
- When there are more monsters than the ring limit, unique and rare monsters and the nearest ones are kept
  instead of whichever came first.
- Destination lines start at the ring's edge and stop at a marker: a filled dot for a skill target, a small ring
  for where the monster walks. A monster standing still no longer gets a line to an old destination, and a
  destination off screen gets a line up to the screen edge.
- Sizes follow the game's resolution, and rings and lines have a thin dark edge so they read on any ground.
- New settings tab in the POEFixer style with explanations on every option, plus options to draw only while the
  game is in front and to hide while the POEFixer menu is open, and a Diagnostics section.
- Bosses that have not entered the fight yet no longer get a ring.
- Settings are saved safely and automatically after each change; your settings from the original plugin are
  taken over, and a damaged settings file is kept instead of being overwritten.

## Original project

Where Are You Going was created by KaiEKum in https://github.com/KaiEKum/POEFixerPlugins (plugins/WhereAreYouGoing).
That project had no version numbers; 1.0.0 is the first version maintained by POEFixer.

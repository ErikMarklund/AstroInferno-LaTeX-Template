# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

This template is derived from the DnD5e LaTeX Template (https://github.com/rpgtex/DND-5e-LaTeX-Template), and thefork was made at commit f2b562a60bb03c688ea0d145144404deb924a2f7. One bug-fix from a pull request was cherry-picked to overcome issues with new LaTeX distribution (commit 0350b6ced20e4e77a9ac6389e08f34a0797caeb9).

This changelog is now flushed to only incorporate changes for the Astro Inferno template. For earler DnD5e changes, see its own changelog. Changelog flushed at commit 7afbaf868d2cb30d807efbb95703cba258a82077.

## [Unreleased]

### Added

### Changed

## [1.1.8] - 2026-12-20

### Added

* AIDecorKATMbox and underlying AIboxstyleDecorKATM style.
* AIFancyDecorKATMbox
* New weaponstyle katmdecor, to make katm weapons with decor.
* New monsterstyle katmdecor, to make katm monsters with decor.
* Unknown keys get passed to the tcolorboxes in katm(decor) style
  weapons and monsters from \AI[Weapon|Monster]Data.

### Changed

* decorolour removed from AIWeaponData keys. Easier to keep
  functionality robust with fewer overrides. Pass the keys colframe,
  coltitle (and AIdecorlinecolour if katmdecor) instead.

## [1.1.7] - 2026-12-10

### Added

* \AIWeaponStyle{style} changes weapon style globally.
* The different parts of \AIMonsterData can be rendered separately
  with the new commands \AIMonsterStats, \AIMonsterDescription, and
  with the old commands \AIMonsterTroubles and \AIMonsterHarvest,
  which both have got slightly different call signatures. This allows
  AIMonsters to be split and extra bits inserted between the standard parts.

### Changed

* AIWeapon changed its arguments. The style (core/katm) used to be a
  separate optional argument (\begin{AIWeapon}[...][katm]{name}), but
  the style is now set via a key in the forst optional argument:
  \begin{AIWeapon}[..., weaponstyle=katm]{name}.
* Adversaries get their style through a key provided to AIMonster, not
  AIMonsterData like before (similar to AIWeapon above).
* AIMonster now takes the monster name as a mandatory argument. Used
  to be a key provided to AIMonsterData.
* AIMonsterHarvest now also takes the name as a mandatory argument
  (consequence of the name key being removed from AIMonsterData).
* AITable[stack] now honours subsequent keys that it would otherwise change.
* Bugfix: AITable[stack=top] would unset instead of set fatfirst.
* Various fixes.

## [1.1.6] - 2026-12-07

### Added

* missing image

### Changed

* \AIWeaponData* removed. \AIWeapon stores starred/unstarred so
  \AIWeaponData can be used for both cases.

## [1.1.5] - 2026-12-07

### Added

* New box environment AIKATMbox.
* New box style AIboxstyleKATM.
* Logos and licence text can be suppresed in pre-made titlepage and TOC.
* One- or twocolumn mode after TOC chosen with colsafter option.
* KATM style weapons with \AIWeapon[][katm]{}. Second optional
  argument defaults to core, which is core rulebook style.
* \AIWeapon* now does page-wide weapon float also with katm.
* Caption can be rendered for \AIWeapon[][katm], starred and unstarred.
* New box type \AIFancyKATMbox, wrapper for AIKATMbox and a
  generalisation of the KATM-style AIWeapon for arbitrary content.

### Changed

* Fixed issue with \AIMakeDark/-Light causing an error after \AIMakeDark/-Light[backgroundfill=somecolour].
* Using package cuted

## [1.1.4] - 2026-11-26

### Added

* \AIQuote for consisten quotes e.g. under chapter headings.
* astrobase.tex was added as a starting point for new Astro Inferno documents.

### Changed

## [1.1.3] - 2026-11-16

Emergency release. Essential file was missing from repo.

### Added

* lib/astroinfernobox.sty added to repo.

### Changed

## [1.1.2] - 2026-11-16

### Added

* \AIMakeDark and \AIMakeLight take keys now for better control.
* AITable takes options to facilitate stacking.
* \AIDTier for printing damage tiers.
* Solid colour can be used for backgrounds instead of images.

### Changed

* Localisation is reduced. Will probably disappear.
* Default titleheight handled better for AIMonster.
* Refactoring of boxes. All gathered in lib/astroinfernobox.sty.
* Some dynamic colours have new names for consistency.

## [1.1.1] - 2026-11-03

### Added

* Command for unrolling new nested list AINested.
* AIMonsterHarvest can be called separately from AIMonsterData (and
  AIMonster), and suppressed from AIMonsterData (omit harvest option).
  This is inspired by Key and the Machine.
* Global monster style with AIMonsterStyle.

### Changed

* Weapons use new AINested lists for features.

## [1.1.0] - 2026-10-31

### Added

* Key and the Machine (katm) style adversaries.
* New internal nested list standard.
* AIMonsterData takes option that allows code injection ahead of
  monster name, e.g. to help alignment.
* New colours for katm adversary boxes.

### Changed

* Control of spacing aroung chapter headings much improved.
* Troubles, end troubles, harvest use new ;- and >-separated nested lists (AINested).

## [1.0.0] - 2026-09-18

### Added in 1.0.0

* AIWeapon environment
* Fallback system for fonts. Try official ones first.
* Commands for ready-made layout for titlepage and TOC page.
* Command for ready-made page with single image.
* Page borders
* Master environment
* Support for transparent boxes
* Before-code and after-code for chapters to enable more advanced headings
* Modular boxstyles

### Changed in 1.0.0

* Colour overhaul
* Monster reimplementation
* "Correct" chapter and (sub)section headings
* Improved TOC
* Consistent British English

## [Before flushing changelog]

* Changed from pdfLaTeX to LuaLaTeX
* Filenames changed to reflect Astro Inferno
* Macro/command names changed to reflect Astro Inferno
* Dark and Light modes implemented
* Monster environment redesigned and streamlined
* Spells removed
* Reformatting: fonts, sizes, page numbering, footer, ...
* New Astro Inferno symbols (damage, bones, ...)
* Reworked example.log to reflect changes and showcase new features.
* Adding backlog.tex

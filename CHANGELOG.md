# Changelog

Versions follow `major.minor`. Every change bumps the version (1.1, 1.2, 1.3, ...).

## 1.2 - 2026-12-24

A new look, clearer wording and new characters. Your characters, settings and stats are kept when you update.

### Added
- 16 new characters (216 in total) and a new gallery group, **Egyptian**: Hamed the mesaharati, Tawfik Pasha, King Tut, Queen Nefer, Abu Zeid from Upper Egypt, Samia from Nubia and more
- New hats and neckwear: tarboosh, turban, straw hat, shemagh, royal headdresses, antennas, a drum and an ancient Egyptian collar
- Ready-made reminders: add water, stretching, eye rest, medicine, a family call or bedtime with one click
- A new chat window beside the character, with message bubbles like a chat app
- Characters look towards the mouse, blink softly, breathe while standing, and move their mouth with their words

### Changed
- Characters are drawn with smooth edges, soft light and shiny eyes instead of coarse pixels, with more frames between the steps of a walk
- Updating from 1.1 switches your characters to the new drawing style. The two older styles are still there in **Appearance → Drawing style**
- One font for Arabic and English, colour icons, and rounded fields and buttons on every page
- Home shows a landscape that follows the time of day, gives every character its own place and name, and fits small windows without scrolling
- About 370 Arabic and English lines rewritten so they read naturally
- The Mac disk image now contains a shortcut to Applications, so you can drag the app straight onto it

### Fixed
- **Mac:** the characters, and the flying things in the games, did not show on the desktop. Only their speech bubbles did. They are drawn correctly now
- After changing pages very quickly, the page you left could stay on top of the new one
- On a Windows PC without speakers, the error log kept growing
- English words, numbers and punctuation inside Arabic sentences were drawn in the wrong place on Windows
- In small windows, the weather and prayer cards on Home were cut off, and the tabs of the character editor were hidden

## 1.1 - 2026-12-10

First public version. It includes all the work done before it (internal builds v4 to v30).

### Added
- Version number shown in Settings → About, the copyright window and the splash screen
- Models page with its own sidebar icon and a coloured badge per provider
- Option to open Pixel Pal when Windows starts: the installer has an unchecked box for it, and Settings has a switch
- Safe copy of characters and settings in `Documents\PixelPal_Backup`, restored automatically on an empty install
- Gallery of 200 characters, with Miss Shaimaa redesigned
- More hairstyles, beards, tops, accessories, shoes, face marks, capes, wings and backpacks
- Undo / Redo in the character editor (Ctrl+Z, Ctrl+Y)
- Birthday event: party hat and party horn on your birthday, with a test button in Settings
- Models page: paste one API key and the provider is detected. It shows tokens, time and cost per model, and you can add or remove models
- Photo face detection and exact equation solving are included in the installer

### Changed
- The installer is always named `PixelPal_Setup.exe` and installs over older versions
- "Open with Windows" now uses the per-user registry Run key instead of a `.bat` file (no flashing console window)

### Fixed
- The Models icon was missing from the sidebar
- "Missing Authentication header": the default model could be a batch-only model such as `gpt-4o-mini:batch`. Batch, embedding, moderation, whisper and tts models are no longer picked
- Data is kept when updating (stored outside the program folder)

### macOS
- "Open when I log in" now works on Mac (a per-user login item), like "Open with Windows" does on Windows
- The safe copy in `Documents/PixelPal_Backup` and the Models page work the same on Mac

### Known limits
- API keys are not saved in the safe copy or export file, so enter them again after a clean install
- Mac: no music detection, typing detection, window perching or tray icon yet
- Not yet hand-tested on every setup: 125% / 150% scaling, two monitors, real API keys

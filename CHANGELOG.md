# Changelog

## 0.23 (build 21) — 2026-12-30
- Stem files ~40 % smaller (~30 instead of 53 MB per minute): new losslessly packed stem format **STM5**
- Stems from 0.20 to 0.22 can be converted to STM5 in PREP without loss (**Convert to STM5**), no new separation needed; older layers (0.14 to 0.19) must be separated again. This firmware reads STM5 only
- Firmware: `cdjmod-2026-12-29-e` (MASTER FX with 10 effects incl. TREM/SWIRL/DRIVE/M ECHO, DRY/WET, TAG shortcuts, Global Key Shift on SHIFT+SELECTOR, Sampler Pitch −12..+12, SEARCH fix, USB-B remote control + status return channel, DSP load optimisations for MASTER TEMPO & Stems)
- Short help (`help.fw`, DE/EN) and READMEs updated to MASTER FX, TAG shortcuts, SHIFT+SELECTOR and STM5
- UI upgraded to the **CNE Audio Design System "Grafit"** (Kupfer colour scheme, CNE Gross & CNE Rund fonts, flat graphite cards, dark slots, new app icon)

## 0.22 (build 20) — 2026-12-04
- Short help updated for STEM menu (ALL STEMS / VOCAL / MELODY / BASS / DRUM, Bounce, Echo Out) and STEM FX; Intel app named `StemDock.app`

## 0.21 (build 19) — 2026-12-04
- Stacked Waveform: new grid and fixed partner deck
- 3 BAND: overview and detail no longer fall back to RGB or disappear after loading many tracks or jumping hot cues

## 0.20 (build 18) — 2026-12-03
- Fixed STM4 stem writing and single-layer export warning with link to target folder

## 0.19 (build 17) — 2026-12-01
- Firmware FL2c1 + UT5 + wd2: FLAC playback without reload stutter, independent PAD MODE / STEM MODE, Pro DJ Link detail waveform across track changes

## 0.18 (build 16) — 2026-12-01
- Sampler: delete packs from the stick (with confirmation; `samples.spk` protected); ignore macOS `._*` AppleDouble files

## 0.17 (build 15) — 2026-12-01
- Fixed CDJ "communication error" after "Update stick" (`exstem.pdb` header sequence > page sequences)

## 0.16 (build 14) — 2026-12-01
- Firmware FL2b + ks4 + SW15g + PM3 + Menu v2c: FLAC playback, unified PAD/STEM/SAMPLE menus, global Key Shift, 3-band & Stacked Waveform, Phase Meter TYPE 1/2/STACKED, Demucs float32 without per-stem rescale

## 0.15 (build 13) — 2026-12-01
- "Update stick" notice on stale `exstem.pdb`, collision-safe track IDs, update banner

## 0.14 (build 12) — 2026-11-17
- Firmware smpG update and detailed error reporting

## 0.13 (build 11) — 2026-11-13
- Firmware lbl8 (tiles, stem status box, sample names on screen); redesigned Sampler editor (New/Edit, drag & drop, preview, Save/Update)

## 0.12 (build 10) — 2026-11-09
- Firmware 07e: no more STEMS/idmap.bin (the player picks the file itself), stems over Link for the second CDJ, more robust reading over Link

## 0.11 (build 9) — 2026-11-06
- Firmware 05n: new UTILITY row STEM MODE (default ON, takes effect after a restart; OFF = pure CDJ, no stem database); PAD MODE defaults to OFF
- Navigation: LOOP MODE 1x = loop mode (PAD MODE: AUTO LOOP, JUMP, HOT CUE, SLICER), 2x = stem mode, 3rd press = normal view; BACK opens Browse
- No zoom on the pad and stem pages
- Title bar and INFO list on the pad and stem pages; push in INFO selects and updates immediately
- Fixed: hang on track change
- The app writes only C2KNXSM.UPD and C2KNXSG.UPD; input: the complete Pioneer file C2KNXS.UPD 1.44

## 0.09 (build 8) — 2026-11-04
- Optional check for new versions via GitHub releases (betas count)
- MANUAL tab removed: short help (?) on the cards, link "Manual on GitHub"
- Flash and way-back notes in the firmware help
- README with screenshots and flow diagrams

## 0.08 (build 7) — 2026-11-04
- Always 4 layers, alignment when writing, settings and texts revised
- Optional check for new versions (Settings > Info, default off); BETA notice

## 0.07 (build 6) — 2026-11-04
- writes STEMS/idmap.bin automatically after every stick write (clear error if it fails)
- stem rows keep their exstem track id across incremental writes (id kept in the manifest)
- remove a track's layers from the stick (confirmation, .cst + exstem.pdb + idmap.bin)
- optional: also save single layers (Vocal/Melody/Bass/Drums as WAV) to a chosen folder, default off (SETTINGS)

## 0.06 (build 5) — 2026-10-22
- CNE palette and web typography (Space Grotesk/Inter/IBM Plex Mono), new app icon

## 0.05 (build 4) — 2026-10-16
- firmware fix: DSP gate, no stage-1, STEM only for stem tracks

## 0.04 (build 3) — 2026-10-15
- firmware version detection, umlauts, footer cleanup

## 0.03 (build 2) — 2026-10-15
- PREP: multi-track, guided layer import, song checks

## 0.02 (build 1) — 2026-10-15
- design kit: tokens, light/dark, system font, native controls; no local HTTP server, no build paths in bundle

## 0.01 (build 0) — 2026-10-15
- First versioned state: firmware patcher, PREP (layers onto the stick), separation add-on install.

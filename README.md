<img src="docs/logo.svg" alt="CNE" width="56" align="right">

# StemDock 0.23 (BETA)

Free helper tool for the **Pioneer CDJ-2000NXS**.

- Builds an **update file** with the stem mod from **your own** original firmware 1.44.
- Prepares your **USB stick**: **4 layers** per track (Vocal, Melody, Bass, Drums).
- Runs **locally**, nothing is uploaded.

> **BETA, at your own risk:** flashing can **damage** the player. Not everything is tested on real hardware. **Keep your original 1.44 file.**

## What you need

- **Mac** with Apple chip (M1 or newer) **or** Intel Mac: one app each (`...-macOS-AppleSilicon`, `...-macOS-Intel`). The Intel app is built and checked under Rosetta, not on a real Intel Mac. **Windows:** source package only, the app has to be built on a Windows PC (`build_win.bat`, see `BUILD-WINDOWS.md`); untested
- Your **complete original file `C2KNXS.UPD`** (Pioneer firmware **1.44**); the mod is then version **1.43+**
- **FAT32** USB stick
- **rekordbox** export (folder `PIONEER/rekordbox`)
- Only for separating: **Python 3.10 to 3.12** and internet (once)

## Install (macOS)

- Put `StemDock.app` into **Applications**.
- The app is **not notarized**: first start via **right-click > Open > Open**.
- Alternatively: **System Settings > Privacy & Security > Open Anyway**.
- Confirm the **notice** on first start.

The **?** on every card shows a short help.

## 1. Firmware: create the update file

![Firmware flow](docs/flow-firmware.svg)

![Choose original](docs/screenshots/firmware-1-pick.png)

1. **Choose Original**: your 1.44 file.
2. **Check result**: StemDock rejects wrong or already modified files.
3. Tick the box, **Create Two Update Files** (about 15 s), choose the target folder.

![Short help](docs/screenshots/firmware-2-help.png)

1. **?** opens the short help (also by keyboard).
2. It contains **flashing** and **way back**.

![Done](docs/screenshots/firmware-3-done.png)

1. Exactly two files are created: **`C2KNXSM.UPD`** (MAIN) and **`C2KNXSG.UPD`** (display firmware). Put both on the root of the stick, nothing else.
2. The flashing steps are shown in the app.

**Flashing:**

- **Order:** hold **USB + RELOOP/EXIT** while switching on the CDJ-2000NXS
- Wait for the message **"Connect the USB storage device"**, **then** plug in the stick
- Wait, **do not switch off**, power must not be lost
- **Stick:** empty or the **rekordbox stick**, always **FAT32**; file in the root folder
- **Back to the original firmware including GUI:** hold **USB STOP + USB + RELOOP/EXIT** while switching on.

**Way back:**

- The mod sets the version number from **1.44 to 1.43**.
- So you can **switch back to the original firmware 1.44 at any time**: same method, your original file.

## 2. Split tracks into 4 layers (PREP)

![Stems flow](docs/flow-stems.svg)

![Stick and tracks](docs/screenshots/stems-1-stick.png)

1. **Choose stick or export**.
2. Choose a **playlist**.
3. Tick **tracks** (already split ones are marked).

![Method](docs/screenshots/stems-2-method.png)

1. **Separate with StemDock**: needs the add-on package (see Settings).
2. **Use my own layer files**: 4 files per track, StemDock matches and checks them.

![Separate](docs/screenshots/stems-3-separate.png)

1. **Separate**: one track after another, **Cancel** at any time.

![Write](docs/screenshots/stems-4-write.png)

1. **Write to the stick**: music and export stay **unchanged**, `exstem.pdb` is kept as `.bak`. Fixed track IDs of layers and packs are kept; if rekordbox has meanwhile given an ID to a real track, the layer or pack title automatically gets a new free ID.

- Tracks with layers are in the playlist folder **STEMS**.
- **Remove** deletes only the layers of one track.
- **Space:** about **30 MB per minute** of music on the stick (measured: 158 MB for 5:07; the layers are packed without loss).
- **Tracks from StemDock 0.22 and older** still have the old, larger format, which the firmware of this version no longer reads. Choose the stick in PREP and click **Convert to STM5**: the layers are converted without loss, nothing has to be separated again. Very old layers (0.14 to 0.19) have to be separated again. Firmware and stick belong together: flash the new firmware first, then convert the stick.

## Update the stick (after a new rekordbox export)

With **STEM MODE on**, the player reads `exstem.pdb` instead of `export.pdb`. Only StemDock writes `exstem.pdb`, as a snapshot of your export. If you export again from rekordbox afterwards, new tracks and playlists are missing on the CDJ.

- StemDock compares the content of both files. If the stem export is older, a notice appears at the top of the PREP page (a re-export without changes does not trigger it).
- **Update stick** rebuilds `exstem.pdb` (the old one stays as `.bak`). Your layers and sample packs are kept, nothing is separated again. The notice then disappears.
- Alternatively switch **STEM MODE off** on the player (UTILITY, takes effect after restart): it then reads the normal database again.
- If tracks with layers are no longer in the rekordbox export, StemDock asks first (with the list of files). Only after **Update and delete** are their layers deleted from the stick; **Cancel** leaves everything as it is.

## 3. Sampler: sample packs

![Sampler](docs/screenshots/sampler-1-pack.png)

1. **New / Edit:** *New* starts an empty pack. *Edit* opens a pack from the stick (it loads as soon as you pick it); **File…** opens any `.spk` from your computer.
2. **Four slots:** drag a sound (WAV, AIFF, MP3) onto a slot or click it. Each slot has a **name** (max. 7 characters, upper case, shown on the player), its length and three buttons: **▶ preview**, **⟳ replace**, **✕ clear**.
3. Sounds are converted to mono, 44.1 kHz, cut to at most 1.0 s and raised to −1 dBFS. The preview plays exactly what goes onto the stick.
4. **Pack name:** becomes the title `SAMPLES - name` on the stick. Changing the name while editing saves a new pack (save as).
5. **Use as default pack:** also writes `samples.spk`, which the player loads at start-up.
6. **Save** (New) / **Update** (Edit): writes the pack; an existing pack is kept as `.bak`.

## 4. Settings

![General and add-on](docs/screenshots/settings-1-general.png)

1. **Appearance:** System, Light or Dark.
2. **Language:** Deutsch or English.
3. **Add-on package:** installs Demucs for separating (**about 0.8 GB** + model **about 86 MB**), only after confirmation, **Remove** deletes it again. Code: MIT, licence of the model weights **not clearly settled**, please check it yourself.

![Single layers](docs/screenshots/settings-2-single-layers.png)

1. **Also save single layers:** saves the 4 layers as WAV for listening (default **off**, never onto the stick).
2. **Choose target folder:** where the WAV files go.

![Info and updates](docs/screenshots/settings-3-info.png)

1. **Manual on GitHub:** opens this page.
2. **Check for updates automatically:** default **off**. With the tick, StemDock only asks **github.com** for the latest version (betas included) at start. If a newer one exists, a notice with the release notes and a **Download** button appears at the top of the FIRMWARE and PREP pages (it opens the release page, StemDock downloads nothing itself). The **x** hides the notice for this session; it comes back at the next start.
3. Without the tick, the notice at the top shows a slim **Check for updates** button (a request is only made then).
4. **Version** of the app.

## On the player

The mod turns the CDJ-2000NXS into a player with stems, a sampler and pads. The pictures below are screen captures and photos taken straight from the deck. Buttons not listed here work as in the original.

**Basics first:**

- **SHIFT is the REC/CALL button.** Hold REC/CALL and press a second button. There is no SHIFT in BROWSE.
- **Title bar** at the top: shows the chosen mode or the values.
- **Fields at the bottom** (tiles or faders): you operate them on the **needle bar**.
- **Stems display VMBD** (white box "Stems:" below the title bar): **green** = stem audible, **red and crossed out** = muted or level 0.

### Views and mode selection

| View | Open | Back |
|---|---|---|
| **PAD** (loop mode with pads, UTILITY PAD MODE on) | **LOOP MODE** | LOOP MODE or BACK (opens Browse) |
| **STEM** (stem tracks only) | **SHIFT + TIME MODE** | BACK or SHIFT + TIME MODE again; LOOP MODE switches to PAD |
| **SAMPLE** | **SHIFT + LOOP MODE** | BACK or SHIFT + LOOP MODE again; LOOP MODE switches to PAD |

- **Turning the selector** picks a row of the menu (shown in the title bar), **pushing** switches it or triggers it.
- **INFO** shows the menu list on these pages; pick with the selector.
- **PAD:** AUTO LOOP, BEAT JUMP, KEY SHIFT, SLICER, HOT CUE, GATED CUE. **STEM:** ALL STEMS, VOCAL, MELODY, BASS, DRUM. **SAMPLE:** Sample 1..4, Sample Shoot, Sample 1..4 Step, Reset all, Volume, Offset.
- **BACK** opens Browse as usual in the normal view and in PAD; in STEM and SAMPLE it goes back to the normal view.
- **Loading a new track** switches PAD, STEM and SAMPLE back to the normal view by itself.
- **TAG/REMOVE + BACK** is **Reset all**: stops all held samples.

### Stems

![Stem page ALL STEMS with four faders](docs/screenshots/cdj-stem-fader.png)

**How to**

- **SHIFT + TIME MODE** opens the STEM view (stem tracks only), row **ALL STEMS**.
- The needle bar has four zones: Vocal, Melody, Bass, Drums. Touching a zone sets that stem's fader.
- **Push the selector** on ALL STEMS = Reset all.
- Muting works in every view with **SHIFT + HOT CUE A** (Vocal), **SHIFT + HOT CUE B** (Melody and Bass together) and **SHIFT + HOT CUE C** (Drums); press again = back on (4-stem tracks only).

**What you see**

- **Title bar:** the levels of the four stems (here `V35 M78 B62 D23`).
- **Bottom:** four fader ramps labelled VOCAL, MELODY, BASS, DRUMS, bright up to the level.
- **Stems display:** all four V M B D green, so all are audible.

#### Echo Out

![Vocal muted, Echo Out](docs/screenshots/cdj-echo-out.png)

**How to**

- Pick the row **VOCAL**, **MELODY**, **BASS** or **DRUM**.
- **Needle bar field 8 (ECHO)** or **push the selector**: the stem is muted and rings out as an echo. Again = back on, the echo is gone at once.
- **SHIFT + HOT CUE A / B / C** also triggers the echo.
- UTILITY **ECHO OUT** sets the echo spacing: 1 (one beat), 3/4, 1/2 or OFF (no echo).

**What you see**

- **Title bar:** `Voff ... – Vocal`: vocal is off, the chosen row follows.
- **Stems display:** the V is red and crossed out.
- **Bottom:** tiles `1/16 1/8 1/4 1/2 1` (bounce), next to them the level ramp of the stem (fields 6 and 7) and the **ECHO** field (field 8).

#### Bounce loop

![Bounce loop on drums, 1/4 active](docs/screenshots/cdj-bounce-loop.png)

**How to**

- Pick the stem's row (here DRUM), then hold **needle bar field 1 to 5**: a loop of **1/16, 1/8, 1/4, 1/2 or 1 beat** on that stem only. The other stems keep playing.
- **Hold the pad:** the loop keeps coming back while you hold.
- **Latch:** also press **TAG/REMOVE** (or **TAG/REMOVE + pad**); the loop keeps running without your finger. The same pad again stops it.
- Stem tracks with a known BPM only; only one loop runs at a time. Changing the track stops it.

**What you see**

- **Title bar:** levels and chosen stem (here `V98 ... – Drum`).
- **Bottom:** the active tile (here `1/4`) is filled green.

#### MASTER FX

- Requires UTILITY **FX MODE = ON** (when OFF, **DISC EJECT** and both knobs work as in the original firmware; the power-on bootloader combo `USB STOP + EJECT` always works).
- **Important (STM5):** After flashing this firmware, existing stems must be converted once: **PREP > Convert to STM5** (without loss, no new separation). The new `.cst` files are smaller; the previous stem format no longer works on the player.
- **Button combinations:**
  - **DISC EJECT:** toggles the chosen master effect globally (works everywhere, including BROWSE, INFO, STEM and SAMPLE; LED lights while active). **M ECHO** runs only while **DISC EJECT** is held.
  - **SHIFT + DISC EJECT** or **TAG/REMOVE + DISC EJECT:** opens/closes the FX menu (**turn SELECTOR** for `FX 1` / `FX 2` / `ROUTE`).
  - **Hold TAG/REMOVE + ◀ / ▶ (CUE/LOOP CALL):** previous / next effect (`FX 1` → `FX 2`).
  - **Hold TAG/REMOVE + turn SELECTOR:** **DRY/WET** in 5% steps (0..100%; shown live in the compact top-right header bar in `BROWSE`, `TAG LIST` and `INFO`).
  - **Hold TAG/REMOVE + SYNC (BEAT SYNC):** toggle FX beat sync (`SYNC` green / `FREE` grey).
  - **SHIFT (REC/CALL) + turn / push SELECTOR:** global **Key Shift** (`-6..+6` semitones / reset to `0`, independent of `FX MODE`, in every view).
- **Pages & DRY/WET curve (with a 50% center tick in all 3 displays: ramp, right FX HUD bar and `BROWSE` mini bar):**
  - **FX 1 (Send / reverb & echo effects, DJM DRY/WET):** `ECHO`, `F ECHO`, `M ECHO`, `REVERB`, `SPIRAL`. From `0..50%`, dry stays at 100% and wet rises to 100% (`50%` = both full). From `50..100%`, dry smoothly drops to 0% (`100%` = pure effect wash; with `SMPL` the main track stays dry; turning off / releasing `M ECHO` / returning `F ECHO` to centre fades dry smoothly back to 100%).
  - **FX 2 (Insert effects, classic DRY/WET):** `FILTER`, `SWIRL`, `TREM`, `DRIVE`, `NOISE` (0..100% blend).
  - **ROUTE:** `ALL`, `VOCAL`, `MEL`, `BASS`, `DRUM`, `SMPL` (active targets green; on non-stem tracks any stem choice acts as `ALL`).
- **The 10 effects & knobs** (`TOUCH/BRAKE` = Knob 1, `RELEASE/START` = Knob 2; shown live in the FX HUD on the right):

| Page | Effect | Knob 1 (`TOUCH/BRAKE`) | Knob 2 (`RELEASE/START`) | Notes |
|---|---|---|---|---|
| **FX 1** | **ECHO** | `TIME` (`1/8B..1B` / `60..700 ms`) | `MIX/FB` (send + feedback) | DJM + tail |
| **FX 1** | **F ECHO** | `LP/HP` (smooth onset off centre) | `TIME` (beats / ms) | DJM + tail |
| **FX 1** | **M ECHO** | `TIME` (`1/8..1B` / `30..740 ms`) | `FB` (feedback) | DJM + tail, momentary on `EJECT` |
| **FX 1** | **REVERB** | `DN/UP` (dark / bright club hall) | `DECAY` (rich club tail) | DJM + tail |
| **FX 1** | **SPIRAL** | `TIME` (beats / ms) | `MIX/FB` (send + feedback) | DJM + tail |
| **FX 2** | **FILTER** | `LP/HP` (low/high pass, off at centre) | `CHAR` (club resonance up to `Q = 5.0` → band pass) | classic DRY/WET |
| **FX 2** | **SWIRL** | `DEPTH` (depth + feedback) | `SPEED` (bars / Hz) | classic DRY/WET, full mix only |
| **FX 2** | **TREM** | `SHAPE` (smooth → chopper) | `RATE` (`1/1..1/16` / `1..20 Hz`) | classic DRY/WET |
| **FX 2** | **DRIVE** | `HARD` (kick distortion, 8 steps) | `TON` (dark → bright) | classic DRY/WET (`SMPL` / `DRUM` / mix) |
| **FX 2** | **NOISE** | `RISE` (noise level) | `PUMP` (steady / `1/4` / `1/8` / `1/16`) | classic DRY/WET |

- Echo and reverb tails (`FX 1`) ring out smoothly on stop or switch; during vinyl-brake pause on a stem, the echo slows down with the track.

### Sampler

The samples come from the sample pack (`samples.spk`) on the stick. **SHIFT + LOOP MODE** opens the SAMPLE view. With UTILITY **SAMPLE MODE** OFF the sampler pads are locked.

![Step sequencer on the needle bar](docs/screenshots/cdj-step-sequencer.png)

**How to (step sequencer)**

- Pick the row **Sample 1 Step** to **Sample 4 Step**.
- The needle bar shows **16 fields** (one bar, sixteenth notes). **Tapping** switches a step on or off.
- The sample plays **only on the set steps**. **Step 1 = start of the bar** per the track's beat grid, steps 5, 9, 13 = beat 2, 3, 4.
- If all steps of a lane are cleared, the lane goes silent. **Reset all** (push the selector on the row, or TAG/REMOVE + BACK) clears all steps.
- Needs a stem track with a valid beat grid and loaded samples.

**What you see**

- **Title bar:** the sample's name with STEP (here `STEP KICK`; without names in the pack it reads `SAMPLE n STEP`).
- **Needle bar:** active steps are **high**, inactive ones **low**; the colour changes per beat (4 fields).

![Sample Shoot](docs/screenshots/cdj-sample-shoot.png)

**How to (Sample Shoot)**

- Pick the row **Sample Shoot**. The needle bar has **4 zones** = sample 1..4.
- **Touching plays the sample at once, once to the end**; letting go does not stop it. Touching again restarts it.
- One finger at a time.

**What you see**

- Four big tiles with the sample names (here `KICK CLAP SNARE HIHAT`); the touched one is filled green.

**More rows**

- **Sample 1..4:** pick a sample. The needle bar plays it in time while your finger is down (field 1..8 = spacing 1/32 to 4 beats). **Hold TAG/REMOVE + field** holds the sample (keeps running without your finger); the same field again stops it.
- **Volume:** four fader zones on the needle bar = volume of sample 1..4 (default 100 %). The title bar shows the four percentages.
- **Pitch:** 25 fields on the needle bar = **-12 to +12 semitones** shared across all samples (centre = 0).
- **Offset:** your finger on the needle bar sets the offset of the samples to the beat, **±20 ms** in steps of 0.1 ms (left = earlier, right = later, centre = 0).
- A **limiter** works on the sum of the four samples; it is always on and has no button.

### Pads

**PAD view:** press **LOOP MODE** (UTILITY PAD MODE on). Turning the selector or INFO picks the pad mode, **needle bar fields 1..8** are the pads.

#### Key shift

![Key shift +2](docs/screenshots/cdj-key-shift.png)

**How to**

- Pick the mode **KEY SHIFT** and tap the **needle bar**: 13 equally wide fields = **-6 to +6 semitones**, centre = 0 = off. The step stays after you let go.
- **Global:** **SHIFT (REC/CALL) + turn the SELECTOR** shifts the key anywhere (including BROWSE, INFO, TAG LIST), **SHIFT + push the SELECTOR** resets to 0.
- Changing the track resets key shift to 0.

**What you see**

- **Title bar:** `KEY SHIFT +2`.
- The **key at the top right** (Camelot and classic) changes at once.

#### Beat jump

![Beat jump](docs/screenshots/cdj-beat-jump.png)

- Pick the mode **BEAT JUMP**. The eight pads jump by **-16, -8, -4, -1, +1, +4, +8, +16 beats**; the tiles carry these values.

#### Slicer

![Slicer](docs/screenshots/cdj-slicer.png)

- Pick the mode **SLICER**. Press a pad = jump to the slice (beat k of the 8-beat window, same spot within the beat).
- **Hold** the pad: after the jump a loop of **1 beat** runs; letting go ends it and the track plays on.
- The **eight coloured fields** at the bottom are the slices.

#### Hot cue and gated cue

- **HOT CUE:** the tiles read A, B, C (hot cues) and M1 to M5 (memory cues).
- **GATED CUE:** pad 1..8 = hot cue A..H. Press a pad = jump to the hot cue and play; hold = it plays; let go = pause.

### Display

![3-band waveform](docs/screenshots/cdj-3band-waveform.png)

**WAVEFORM** (UTILITY): **BLUE** (original blue wave), **RGB** (original colour wave) or **3 BAND**. With **3 BAND** detail and overview show three layers: **bass blue, mids amber, highs white**. The choice applies at once to the detail wave and the stacked waveform; the overview follows when the track is loaded next.

![Stacked waveform (photo)](docs/screenshots/cdj-stacked-waveform.png)

**Stacked waveform:** on top the wave of the **other player** (partner), below it your own detail waveform, with live pitch scaling. The master player number and the bars are on the left. It follows the WAVEFORM choice (3 BAND, RGB, BLUE). A photo from the deck; the title is blurred.

![Phase meter (photo)](docs/screenshots/cdj-phase-meter.png)

**PHASE METER** (UTILITY, default **STACKED**):

- **TYPE 1** = original bars.
- **TYPE 2** = beat-grid ticks in the style of the CDJ-2000NXS2: partner on top in orange, your own deck below in blue, downbeats red. You see whether both decks run in time (photo).
- **STACKED** = stacked waveform as above.

### UTILITY rows of the mod

| Row | Default | Effect |
|---|---|---|
| WAVEFORM | 3 BAND | BLUE / RGB / 3 BAND |
| PAD MODE | OFF | pads in loop mode |
| STEM MODE | ON | play stem tracks; takes effect after restart. OFF = pure CDJ without stem database. PAD MODE and STEM MODE are independent |
| SAMPLE MODE | ON | OFF locks the sampler pads |
| ECHO OUT | 1 | echo spacing: 1, 3/4, 1/2 or OFF |
| PHASE METER | STACKED | TYPE 1 / TYPE 2 / STACKED |
| FX MODE | ON | ON: MASTER FX via DISC EJECT, SHIFT/TAG+EJECT, TAG shortcuts and both knobs; OFF: original function |

### FLAC

- **FLAC playback:** the player plays FLAC tracks directly (16/24 bit, 44.1/48 kHz, block size up to 4608) without reload stutter; other FLAC is rejected. With **STEM MODE on**, bring the stick up to date with **Update stick** so new FLAC tracks show up.

## Known limits

- **BETA**, not everything tested on hardware
- Always exactly **4 layers** per track
- Separating needs the add-on package, Python 3.10 to 3.12 and time
- Windows: app not built and not tested by us; the Mac apps are only ad-hoc signed

## Thanks

- **Demucs** and Alexandre Défossez: https://github.com/adefossez/demucs
- Emulators: [CDJ-2000 Emulator](https://github.com/cdj2k-revival/cdj2000-emulator) (cdj2k-revival), [cdj-nxs2-qemu](https://github.com/Stijn-Jacobs/cdj-nxs2-qemu) (Stijn-Jacobs)

## Donation and contact

- StemDock is free, its development was not (lots of paid AI tokens): [donate on Ko-fi](https://ko-fi.com/cne_dj)
- Contact: http://cne-dj.com · http://cne-lab.de

## Disclaimer

- Hobby project, **at your own risk**, no warranty, no promise of support
- Private, non-commercial use only
- Independent, **not affiliated** with Pioneer DJ or AlphaTheta

---

[FAQ.md](FAQ.md) · [LICENSE.txt](LICENSE.txt) · [THIRD-PARTY.md](THIRD-PARTY.md) · [CHANGELOG.md](CHANGELOG.md)

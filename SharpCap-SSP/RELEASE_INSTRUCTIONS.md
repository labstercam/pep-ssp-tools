# Release Package Instructions

## Creating a GitHub Release for SharpCap-SSP

### Files to Include in Release ZIP

Package the following files from `SharpCap-SSP/Python/` (sources, scripts, assets)
and `SharpCap-SSP/` (documentation). The authoritative list is
`create_release_zip.ps1` - keep the two in step.

**Python Source Files:**
- main.py
- ssp_dataaq.py
- ssp_comm.py
- ssp_config.py
- ssp_dialogs.py            (incl. `SequenceDialog` / `SequencePickerDialog`)
- ssp_catalog.py
- ssp_extinction.py
- ssp_sequence.py           <-- NEW: sequence model, .ssp/JSON I/O, templates
- ssp_allsky.py
- ssp_location_utils.py
- night_mode.py
- ssp_docking.py
- ssp_quick_test.py
- ssp_test_serial.py
- verify_optimization.py
- test_memory_optimization.py
- test_sequence.py          <-- NEW: sequencer regression suite
- run_ipy_test.ps1          <-- IronPython test runner (used by the dev/seq docs)
- TEST_README.md            <-- testing documentation (linked from README)

> **Not shipped on purpose:** `install.bat` (superseded by `install.ps1`, and it is
> malformed) and the dev-only `test_*.py` scripts other than those listed above.

**Installation & Launch Scripts:**
- install.ps1
- Launch_SSP.bat
- Create_Desktop_Shortcut.bat

**Documentation:**
- QUICK_INSTALL.txt
- SETUP.md
- README.md (copy from parent directory)
- QUICK_START.md (copy from parent directory)
- IMPLEMENTATION_SUMMARY.md (copy from parent directory)
- OPTIMIZATION_SUMMARY.md (copy from parent directory)
- BUG_FIXES.md (copy from parent directory) - linked from README
- MEMORY_ANALYSIS.md (copy from parent directory) - linked from README/BUG_FIXES
- DOCKING.md (copy from parent directory) - docked-window guide
- SEQUENCER_DEVELOPMENT.md (copy from parent directory) - sequence design, command reference, phases

**Assets:**
- SSP.ico
- starparm_latest.csv
- first_order_extinction_stars.csv
- requirements.txt
- System.IO.Ports.dll

### ZIP Structure

```
SharpCap-SSP/
├── QUICK_INSTALL.txt          <-- Read this first!
├── README.md
├── SETUP.md
├── QUICK_START.md
├── IMPLEMENTATION_SUMMARY.md
├── OPTIMIZATION_SUMMARY.md
├── BUG_FIXES.md            <-- Bug fix record (includes the memory leak fix)
├── MEMORY_ANALYSIS.md      <-- Memory / OutOfMemoryException investigation
├── DOCKING.md    <-- Docking implementation guide
├── SEQUENCER_DEVELOPMENT.md <-- Sequencer design, command reference and phases
├── main.py
├── ssp_dataaq.py
├── ssp_comm.py
├── ssp_config.py
├── ssp_dialogs.py          <-- Utility dialogs incl. the sequence editor
├── ssp_catalog.py
├── ssp_extinction.py
├── ssp_sequence.py    <-- Sequence model, .ssp/JSON I/O, templates
├── ssp_allsky.py
├── ssp_location_utils.py
├── night_mode.py
├── ssp_docking.py
├── ssp_quick_test.py
├── ssp_test_serial.py
├── verify_optimization.py     <-- Memory optimization verification
├── test_memory_optimization.py <-- Memory diagnostic tool
├── test_sequence.py    <-- Sequencer regression suite
├── run_ipy_test.ps1    <-- IronPython test runner
├── TEST_README.md      <-- Testing documentation
├── SSP.ico
├── starparm_latest.csv
├── first_order_extinction_stars.csv
├── System.IO.Ports.dll        <-- Essential for serial communication
├── install.ps1
├── Launch_SSP.bat
├── Create_Desktop_Shortcut.bat
└── requirements.txt
```

### Creating the Release on GitHub

1. **Navigate to repository:**
   - Go to: https://github.com/labstercam/pep-ssp-tools

2. **Create new release:**
   - Click "Releases" (right sidebar)
   - Click "Create a new release"
   - Tag version: `v0.2.0`
   - Target: `main` branch (note: this work was developed on `sequencer`)
   - Release title: `SharpCap-SSP v0.2.0 - Automated Sequence Runs`

4. **Write release notes:**
   ```markdown
   # SharpCap-SSP v0.2.0 - Automated Sequence Runs
   
   Control software for Optec SSP3 and SSP5 PEP photometers with SharpCap integration.
   
   ## 🎯 Major Features in v0.2.0
   
   ### Automated Sequence Runs ⭐
   - ✅ **Unattended PEP runs** - a configurable, ordered list of steps runs a
     Var→Comp→Check cycle (or any custom pattern) without pressing START for each star
   - ✅ **Rich step vocabulary** - `GOTO` (Var/Comp/Check, absolute RA/Dec, or an
     offset), `TARGET` (switch catalog object mid-run by name or AUID), `MEASURE`,
     `SKY` (with optional RA/Dec offset), `FILTER`, `WAIT`, `WAIT_UNTIL` (absolute
     UTC), `ABORT_IF` (altitude / airmass) and `REPEAT` / `END`
   - ✅ **One offset syntax everywhere** - `offset=dRA,dDec` on `GOTO` and `SKY`,
     applied **on top of** the resolved star/coords (e.g. `GOTO, V, offset=0,0.05`)
   - ✅ **Run-length control** - run for a number of **minutes** and/or a number of
     **observations**; **STOP** aborts cleanly after the current step
   - ✅ **PAUSE / RESUME** - the current step completes, then the run holds between
     steps while the manual SSP controls (GOTO, filter, integration, START) are
     unlocked so SharpCap stays usable
   - ✅ **Sequence editor** (`Sequence → Edit Sequence…`) - add/reorder steps with a
     per-command help panel and **Save As**; built-in templates (V-C-V-C, C-V-C, V-C-K)
   - ✅ **`Sequence → Load Sequence…`** (`SequencePickerDialog`) - pick a saved
     sequence or template as the current sequence, ready for **RUN SEQ**
   - ✅ **`.ssp`-style text and JSON formats** - revived `File → Open Script File` and
     `Sequence → Export Sequence…`; legacy SSPDataq commands still parse
   - ✅ **Missing-object warnings** - unknown `TARGET` objects warn when added/edited
     and on load, and at run start (a 10-second cancellable countdown); they are
     skipped silently at run time
   - ✅ **Headless GOTO** - no modal dialogs mid-run; reuses the existing plate-solve /
     sync path and the memory-safe pumped waits
   - ✅ **Compulsory autosave** - every reading is appended silently (no prompts) to a
     per-target `YYMMDD-HHMMSS-<target>.raw` + `.tab` pair
   - ✅ **New module `ssp_sequence.py`** (model, `.ssp`/JSON I/O, templates) plus a
     `test_sequence.py` regression suite; see `SEQUENCER_DEVELOPMENT.md`
   
   ## 🎯 Previous Features (v0.1.6)
   
   ### Memory Leak / Crash Fix for Long Sessions ⭐
   - ✅ **Fixed `OutOfMemoryException` after ~100 readings** when a guide camera was running
   - ✅ **SSP waits now pump the UI message loop** instead of blocking it, so a running
     camera's frames are released rather than queued
   - ✅ **Measured** over a 99-minute soak: **+6.6 MB total** (was ~15.6 GB projected at the
     old rate), with the camera frame pool byte-identical at every 30-minute checkpoint
   - ✅ **Fixed `_dock_timer`** not stopping when the window closes
   - ✅ **Added re-entrancy guards** for closing the window mid-read and for trial mode
   - ✅ Module version strings normalised to 0.1.6
   
   See `BUG_FIXES.md` section 6 and `MEMORY_ANALYSIS.md` for the full measurement record.
   
   ## 🎯 Previous Features (v0.1.5)
   
   ### Binning for Saturation Avoidance
   - ✅ **New 6-interval read mode** - Automatically sums to 3 readings for Excel import
   - ✅ **New 8-interval read mode** - Automatically sums to 4 readings for Excel import
   
   ### .tab File Export
   - ✅ **Tab-separated export** - New export format for data acquisition results (.raw still generated)
   - ✅ **Direct Excel paste** - .tab files can be copied directly into Excel spreadsheets
   
   ### Dockable SSP Data Acquisition Window
   - ✅ **Bottom-docking** - Window snaps to SharpCap's bottom edge
   - ✅ **User-resizable** - Height and width persist between launches
   - ✅ **Dock/Undock toggle** - File menu option to switch between docked and floating
   - ✅ **Taskbar accessible** - Window always findable via taskbar click
   - ✅ **Z-order management** - Stays on top of SharpCap without stealing focus

   ### Bug Fixes & Improvements
   - 🐛 **Fixed memory leak / crash in long sessions with a guide camera** - The SSP wait
     loops now pump the UI message loop instead of blocking it, so a running camera's
     frames are released instead of queued. Measured growth per 100-star session reduced
     from ~14.9 GB to under 0.5 GB. See `BUG_FIXES.md` section 6 and `MEMORY_ANALYSIS.md`
   - 🐛 **Fixed `_dock_timer` not stopping on close** - the dock timer no longer keeps the
     window alive after it closes
   - 🐛 **Close and trial-mode re-entrancy guards** - closing the window mid-read no longer
     touches disposed controls, and trial mode can no longer re-enter itself
   - 🐛 **Timer cleanup** - Proper disposal prevents handle leaks in extended sessions
   - ✨ **Docking support module** - New ssp_docking.py with DOCKING.md documentation
   - 🚀 **Binning modes** - New 6/8-interval reads with automatic summing
   - 🚀 **.tab file export** - Direct Excel-compatible output format
   - 🚀 **Arduino SSPCARD support** - Data acquisition with Arduino interface
   
### Arduino SSPCARD Replacement
   - ✅ **Design and build instructions** - Complete guide for Arduino-based SSPCARD replacement
   - ✅ **CNC shield stepper control** - Drives filter slider and shutter mechanisms
   - ✅ **SSP protocol compatibility** - Full serial protocol support for SSP-5 communication
   - ✅ **Open-source hardware** - Arduino firmware and schematics provided
   - ✅ **Data acquisition support** - SSP data collection works with the Arduino interface

   
   ## 🎯 Previous Features (v0.1.3)
   
   ### First Order Extinction Star Selection
   - ✅ **Extinction standard star catalog** - 150+ standards from Landolt, Cousins, & Graham catalogs
   - ✅ **Airmass-based filtering** - 7 preset filters (1.0, 1.25, 1.5, 1.75, 2.0, 2.25, 2.5) with ±0.15 tolerance
   - ✅ **Automatic filter progression** - Dialog remembers last filter and auto-advances to next on reopen
   - ✅ **Sorted by airmass** - Stars displayed from lowest to highest airmass for optimal observing
   - ✅ **Real-time calculations** - Alt/Az/Airmass computed using observer location and current UTC time
   - ✅ **Catalog integration** - Selecting extinction star sets catalog dropdown to "Foe"
   - ✅ **GOTO support** - Selected extinction stars work with telescope GOTO commands
   
   ### Coordinate Display Improvements
   - ✅ **Alt/Az columns** - Both target star and extinction star grids show altitude and azimuth
   - ✅ **Fixed azimuth calculation** - Corrected to match standard astronomical conventions and planetarium software
   - ✅ **0 decimal place formatting** - Alt/Az displayed as integers for clarity (e.g., "Alt: 61, Az: 7")
   - ✅ **Below-horizon filtering** - Stars below horizon excluded from display automatically
   
   ### Night Mode Enhancements
   - ✅ **Active filter highlighting** - Selected airmass filter button clearly indicated in both normal and night modes
   - ✅ **Dark red theme** - Active buttons use dark red background with bright red border in night mode
   - ✅ **Consistent experience** - All UI elements respect night mode settings
   
   ### Bug Fixes
   - 🐛 Fixed Alt/Az showing "?" in target star selection when coordinates present
   - 🐛 Corrected azimuth calculation for proper east/west orientation
   - 🐛 Fixed auto-filter not applying on extinction dialog open
   - 🐛 Fixed button highlighting not visible in normal and night modes
   
   ## 📋 Previous Features (v0.1.2)
   
   Control software for Optec SSP-3a/SSP-5a photometers with SharpCap integration.
   
   ## 🎯 Major Features in v0.1.2
   
   ### Filter Control System
   - ✅ **Automated 6-position filter slider support** - Full implementation of SHNNN (Home) and SFNNNn (Select) serial commands
   - ✅ **Manual 2-position slider support** - User prompts for manual filter changes
   - ✅ **Auto/Manual mode toggle** - Setup menu option to switch between filter control modes
   - ✅ **Hardware verification dialog** - Confirms user has automated slider before enabling Auto mode
   - ✅ **Three filter bar configuration** - 18 filter positions (3 bars × 6 positions each)
   - ✅ **Filter Bar Setup dialog** - Edit filter names with double-click, supports Johnson/Cousins and Sloan systems
   - ✅ **"Home" command** - Return filter slider to position 1 in Auto mode
   
   ### SharpCap Integration Improvements
   - ✅ **Non-modal windows** - SharpCap interface remains responsive while SSP window is open
   - ✅ **Launch window minimize/restore** - Launcher minimizes when opening SSP, restores on close
   - ✅ **Improved launcher description** - 8 bullet points highlighting key features
   - ✅ **Enhanced status messages** - Real-time filter position feedback
   
   ### Data Collection
   - ✅ **PEP star catalog integration** - 1000+ standard stars from Arne Henden's catalog
   - ✅ **Catalog search and filtering** - Find stars by name, RA/Dec, constellation
   - ✅ **SharpCap coordinate sync** - Automatically populate target from SharpCap's current pointing
   - ✅ **Slow mode data acquisition** - Scientific photometry with configurable integration times
   - ✅ **Trial mode** - Quick test counts without saving data
   - ✅ **SSPDataq-compatible .raw files** - Export for analysis with existing SSPDataq reduction tools
   
   ### Developer Features
   - ✅ **Extensive console logging** - Detailed serial communication logs for remote debugging
   - ✅ **Filter command tracing** - Step-by-step output of filter selection process
   - ✅ **Connection status tracking** - Clear indication of COM port state and command results
   
   ## Installation
   
   **Download:** [SharpCap-SSP-v0.2.0.zip](link-will-be-auto-generated)
   
   ### Quick Start:
   1. Download and extract the ZIP file
   2. Read `QUICK_INSTALL.txt` for detailed instructions
   3. Choose SharpCap integration OR standalone mode
   
   See [SETUP.md](https://github.com/labstercam/pep-ssp-tools/blob/main/SharpCap-SSP/Python/SETUP.md) for complete documentation.
   
   ## Requirements
   
   **For SharpCap Integration:**
   - SharpCap Pro 4.1+
   
   **For Standalone Mode:**
   - IronPython 3.4+
   - Windows 10/11
   
   ## What's New in v0.1.2
   
   ### Filter Control (Major Enhancement)
   - Implemented automated 6-position filter slider control via serial commands
   - Added manual mode support with user prompts
   - Created Filter Bar Setup dialog (3 bars × 6 positions = 18 filters)
   - Added Auto/Manual Filters toggle in Setup menu
   - Implemented "Home" command to return slider to position 1
   - Added hardware verification dialog when switching to Auto mode
   - Fixed critical bug: Manual mode filter selection was falling through to Auto mode logic
   - Removed redundant Auto mode check after Manual mode handler
   
   ### PEP Star Catalog
   - Integrated 1000+ standard stars from Arne Henden's PEP catalog
   - Catalog search by star name with fuzzy matching
   - Filter by RA/Dec range and constellation
   - SharpCap coordinate synchronization (populate from current telescope pointing)
   - Johnson/Cousins UBVRI and Sloan ugriz filter system support
   
   ### SharpCap Integration
   - Windows now use Show() instead of ShowDialog() to keep SharpCap responsive
   - Launch window minimizes when opening SSP Data Acquisition
   - Launch window automatically restores when SSP window closes
   - Enhanced launcher with feature bullet points
   
   ### UI/UX Improvements
   - Launch window resized: 720×525 (20% wider, 5% taller)
   - Fixed line break issues in description text (Windows CRLF)
   - Status messages updated to reflect implemented features
   - Footer label repositioned to prevent clipping
   
   ### Documentation & Debugging
   - Added comprehensive console logging for filter commands
   - Updated QUICK_START.md with filter mode configuration section
   - Enhanced FILTER_CONTROL.md with hardware detection limitations
   - Added warnings about SSP firmware acknowledging commands without hardware
   
   ## Bug Fixes
   - Fixed Manual mode filter selection handler (was missing entirely)
   - Fixed line breaks in launcher description (required \r\n for Windows TextBox)
   - Fixed footer label clipping with window resize
   - Fixed potential recursion in filter combo box event handling
   
   ## Known Limitations
   - Fast mode not yet implemented
   - Very fast mode not yet implemented
   - SSP firmware cannot detect if automated filter slider hardware is physically present
   - User must manually configure Auto/Manual mode based on their hardware
   
   ## Important Notes
   
   ### Filter Hardware Detection
   **The SSP firmware will acknowledge filter commands even if automated filter hardware is not installed.** This is a hardware/firmware limitation, not a software bug. The software cannot detect hardware presence programmatically. Users must:
   - Verify their hardware configuration (manual vs. automated slider)
   - Select the correct mode in Setup → Auto/Manual Filters
   - Visually confirm filter movement when first enabling Auto mode
   
   See [FILTER_CONTROL.md](https://github.com/labstercam/pep-ssp-tools/blob/main/SharpCap-SSP/FILTER_CONTROL.md) for complete technical documentation.
   
   ## Documentation
   - [README](https://github.com/labstercam/pep-ssp-tools/blob/main/SharpCap-SSP/README.md)
   - [Setup Guide](https://github.com/labstercam/pep-ssp-tools/blob/main/SharpCap-SSP/Python/SETUP.md)
   - [Quick Start](https://github.com/labstercam/pep-ssp-tools/blob/main/SharpCap-SSP/QUICK_START.md)
   - [Filter Control](https://github.com/labstercam/pep-ssp-tools/blob/main/SharpCap-SSP/FILTER_CONTROL.md)
   - [Star Catalog](https://github.com/labstercam/pep-ssp-tools/blob/main/SharpCap-SSP/STAR_CATALOG.md)
   ```

5. **Upload ZIP file:**
   - Run `create_release_zip.ps1` to create `SharpCap-SSP-v0.2.0.zip`
   - Drag and drop to "Attach binaries" section

6. **Set as latest release:**
   - Check "Set as the latest release"
   - Check "Set as a pre-release" if this is a beta/testing version
   - Click "Publish release"

### After Publishing

The release will be available at:
- Direct link: `https://github.com/labstercam/pep-ssp-tools/releases/latest`
- Download link: `https://github.com/labstercam/pep-ssp-tools/releases/download/v0.2.0/SharpCap-SSP-v0.2.0.zip`

Update README.md with this download link.

---

## Release Checklist for v0.2.0

Before creating the release, verify:

- [ ] All version numbers updated to 0.2.0 in:
  - [ ] main.py
  - [ ] ssp_dataaq.py
  - [ ] ssp_comm.py
  - [ ] ssp_config.py
  - [ ] ssp_dialogs.py
  - [ ] ssp_catalog.py
  - [ ] ssp_extinction.py
  - [ ] ssp_sequence.py
  - [ ] ssp_allsky.py
  - [ ] ssp_location_utils.py
  - [ ] night_mode.py

  > **Resolved (2026-11-25, re-checked for 0.2.0):** these strings *were* inconsistent -
  > `main.py` said 0.1.5, most modules 0.1.2, `ssp_extinction.py`/`ssp_location_utils.py`/
  > `ssp_quick_test.py`/`ssp_test_serial.py` 0.1.0, `ssp_allsky.py` 1.0.0, plus two stale
  > 0.1.2 strings in `main.py` (footer label, console banner). All are now 0.2.0 and
  > `ssp_docking.py` / `ssp_sequence.py` carry a version header too. Verify before release:
  > ```powershell
  > Select-String -Path Python/*.py -Pattern '^Version:'
  > ```

- [ ] All Sky calibration tested:
  - [ ] Raw data file viewer loads .raw files
  - [ ] Extinction coefficients calculated correctly
  - [ ] Plots display magnitude vs. airmass
  - [ ] R² values and uncertainties shown
  - [ ] Results can be exported

- [ ] Filter control tested:
  - [ ] Auto mode with automated slider (if available)
  - [ ] Manual mode with user prompts
  - [ ] Home command functionality
  - [ ] Filter Bar Setup dialog
  - [ ] Auto/Manual toggle in Setup menu
  - [ ] Hardware verification dialog

- [ ] SharpCap integration tested:
  - [ ] PEP button appears in toolbar
  - [ ] Launch window minimizes when opening SSP
  - [ ] Launch window restores when SSP closes
  - [ ] SharpCap remains responsive with SSP window open
  - [ ] Coordinate sync from SharpCap works

- [ ] Automated sequence runs tested (v0.2.0):
  - [ ] `Sequence → Edit Sequence…` opens the editor; add/reorder steps works
  - [ ] Built-in templates (V-C-V-C, C-V-C, V-C-K) load and run
  - [ ] A `.ssp` file loads via `File → Open Script File`; steps match the file
  - [ ] Save As / `Sequence → Export Sequence…` round-trip (JSON and .ssp)
  - [ ] `Sequence → Load Sequence…` lists saved sequences + templates
  - [ ] RUN SEQ runs; STOP aborts after the current step; status reads "finished"
  - [ ] PAUSE finishes the current step, unlocks manual controls, then RESUME continues
  - [ ] Run-length limits stop the run (N observations and M minutes)
  - [ ] GOTO steps skip gracefully in standalone mode (no mount)
  - [ ] `TARGET` mid-run object switch updates the following GOTO/MEASURE defaults
  - [ ] Missing `TARGET` objects warn on add/edit, on load and at run start (cancellable
        10-second countdown); skipped silently at run time
  - [ ] `offset=` via GOTO and SKY slews to the offset position; `SKY`/`OFFSET` anchors
        on the last GOTO star; `plate_solve=0/1` overrides the checkbox
  - [ ] `WAIT_UNTIL` uses UTC (≤ 30 min late proceeds; > 30 min late stops)
  - [ ] Compulsory autosave writes `YYMMDD-HHMMSS-<target>.raw` + `.tab` per target
  - [ ] Closing the window mid-run unwinds cleanly (no exception in the SharpCap log)
  - [ ] `.\run_ipy_test.ps1 test_sequence.py` passes in standalone mode

- [ ] Documentation updated:
  - [ ] QUICK_START.md includes All Sky calibration instructions and the Automated
        Sequence Runs section (command reference + autosave)
  - [ ] IMPLEMENTATION_SUMMARY.md updated with latest features
  - [ ] SEQUENCER_DEVELOPMENT.md reflects the shipped sequencer (steps, phases)
  - [ ] README.md reflects v0.2.0 features (Automated Sequence Runs)
  - [ ] RELEASE_INSTRUCTIONS.md has v0.2.0 notes

- [ ] Star catalog functional:
  - [ ] Search by name works
  - [ ] RA/Dec filtering works
  - [ ] Constellation filtering works
  - [ ] SharpCap coordinate populate works

- [ ] Data acquisition verified:
  - [ ] Slow mode saves .raw files correctly
  - [ ] Trial mode displays results
  - [ ] Filter changes logged to console
  - [ ] Status messages accurate

- [ ] Console logging verified:
  - [ ] Filter commands logged with details
  - [ ] Connection status visible
  - [ ] Retry attempts tracked
  - [ ] Acknowledgments reported

- [x] Memory behaviour verified over a 99-minute soak (2026-11-25) - see `MEMORY_ANALYSIS.md` Part 11:
  - [x] `SharpCap-SSP/Python` deployed copy matched the repo (SHA256) before testing -
        a stale deployment is silent and produces no output at all
  - [x] External sampler run during the session:
        `SharpCap-SSP/tools/monitor_sharpcap.ps1 -Label soak`
  - [x] Private bytes stayed flat during capture with a camera running
        (**+0.001 MB/s**, +6.64 MB total over 99.1 min; was ~+0.6-0.9 MB/s before the fix)
  - [x] Handle count did not trend upward (moved **-5** over 99 minutes)
  - [x] SharpCap's own 30-minute watchdog agreed: **frame pool and VirtualAlloc
        byte-identical** at every checkpoint (the specific mechanism the fix targets)
  - [ ] GOTO between readings does not reintroduce growth - validated in short runs
        (Part 9.7 Run D) but not isolated during the 99-minute soak
  - [ ] Closing the window mid-read ends cleanly (no exception in the SharpCap log)
  - [ ] Docked window: no timer activity after close (undock/redock a few times)

- [ ] Documentation consistent:
  - [ ] README feature list and Development Status reflect the release
  - [ ] BUG_FIXES.md records this release's fixes
  - [ ] SEQUENCER_DEVELOPMENT.md reflects the shipped sequencer (steps, phases, history)
  - [ ] RELEASE_INSTRUCTIONS.md release notes match the tag
  - [ ] `SharpCap-SSP-vX.Y.Z.zip` rebuilt with `create_release_zip.ps1` and attached


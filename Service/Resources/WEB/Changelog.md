## [dec-2026] - Fork: fixes
  - EN50160 view works again: it crashed while grouping data per week, so the page stayed empty. Chart colors, the unbalance panel on three phase analyzers and the week selection (reset every few seconds) are fixed too.
  - API view no longer shows an internal error: descriptions were missing for the cyclic histogram and jolt functions. A missing or invalid description is now skipped and logged instead of breaking the whole page.

## [nov-2026] - Fork: Fluvius S1 port support
  - New S1 device: reads the RS-422 S1 port of Fluvius digital meters (e-MUCS H) through a USB serial adapter, single phase and three phase, with a settings dialog in the web interface.
  - The real sample rate of the meter is measured (a meter announcing 3900 Hz sends 3906.25 Hz), so frequency and energy are correct.
  - S1 analyzer is named 'Fluvius S1 meter' and uses the Europe/Brussels time zone unless configured otherwise. The disabled test device no longer shows an empty analyzer.
  - Raspberry Pi 4: build configuration, installer (local database, systemd service, choice of web port for use next to Pi-hole) and a watchdog that restarts openZmeter when the web interface stops answering.
  - Tools: s1monitor to check an S1 connection, a simulated S1 meter with unit tests, and p1monitor to compare with the P1 port.
  - Fixes for all devices:
    - THD calculated as in EN 50160 / IEC 61000-4-7 (root of the sum of squares over the fundamental).
    - Reactive energy was always 0.
    - Harmonics above the Nyquist frequency read outside the FFT output at low sample rates.
  - Builds with GCC 13 and newer.

## [feb-2021]
  - Fix in events detection and recording
  - Remote sync works

## [sep-2020]
  - Lots of internal changes to reduce memory and CPU usage.
  - API changed to stream data from database without need to load entire dataset.
  - Lots of bugs fixed in frontend:
    - Export buttons.
    - Labels.
    - Units in graphs.
    - Period/bill decoration in graphs.
    - Bar graphs alignament to hours/quarters.
    - X axes labels alignament to hours/quarters.
    - Timezone corrections.
  - Rate comparison function added. Aditionaly to current real rates, other groups of rates may be added to an analyzer. In 'Cost' view a group can be selected.
  - API documentation improved.
  - Ethernet configuration added to board with embedded ethernet (OrangePI).

## [jun-2020]
  - Alarms and Disturbances badged added to WEB menu.
  - Waveform stream function added to WEB.

## [may-2020]
  - Add pagination support in some tables than are spected to have lot of rows
  - Added ESIOS fetcher and other advanced functions to tariffs calculations

## [abr-2020]
  - Added advanced tariffs, most dialogs are rewrited to allow higher flexibility
  - Help view improved, it now allow to update and test API

## [mar-2020]
  - Symmetrical components and unbalance added
  - Implement voltage-current Lissajou plots
  - Added visual editor for alarms

## [feb-2020] - First stable release
  - Most functions works as spected
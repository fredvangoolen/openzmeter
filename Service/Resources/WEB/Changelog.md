## [dec-2026] - Fork: fixes
  - EN50160 view works again: it crashed while grouping data per week, so the page stayed empty. Chart colors, the unbalance panel on three phase analyzers and the week selection (reset every few seconds) are fixed too.
  - API view no longer shows an internal error: descriptions were missing for the cyclic histogram and jolt functions. A missing or invalid description is now skipped and logged instead of breaking the whole page.
  - Help pages (changelog, license) and the web interface itself are no longer served from a stale browser cache after an update.
  - Phasors (three phase panel), unbalance graph, power sum in the waveform and energy counter totals work again: the number of voltage channels was no longer set.
  - EN50160 event counters follow EN 50160:2010: dips (5% to 90%) and swells (above 110%) up to 1 minute, interruptions below 5% on all phases (short up to 3 minutes, long above). Rapid voltage changes are no longer counted as dips.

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

## [may-2024]
  - Dockerfile added.

## [mar-2022] - Last changes in the original repository (development moved to GitLab)
  - New read/write lock class, fixes locking problems with the OpenWrt pthreads implementation.
  - Web interface: shared button components, expand buttons fixed.
  - Clearing the cyclic histogram also clears the current histogram.

## [jan-2022]
  - Changes for the Solar device (DeviceV3).

## [nov-2021]
  - Cyclic histogram and jolt open a database connection when needed instead of keeping one open.

## [oct-2021]
  - Bugs in event list export and event samples fixed.
  - getUsers, getTariffs and getDevices return a header row and one row per item, like the other functions.

## [sep-2021]
  - Reconfiguring a device works again (its analyzer could not be removed); getSeriesNow has a timeout so threads stop cleanly.
  - Cyclic histogram is saved with events again, only after the event starts.

## [aug-2021]
  - Cyclic histogram: configuration options, voltage and current histograms, filtering on nominal voltage and ideal waveform, buttons to clear and download the data, less network traffic, stack overflow with large histograms fixed.
  - Unused, deprecated and test hardware devices removed.
  - Build version tagged with build date and branch.

## [jul-2021]
  - Cyclic histogram and jolt (voltage dV/dt) analysis added, backend and web interface.
  - Bluetooth setup wizard: configure openZmeter over Bluetooth without logging in.
  - Wifi settings dialog improved; updates are checked every 15 minutes.

## [jun-2021]
  - 2PHASE and 2PHASE+N analyzers.
  - New DC, low pass and band pass filter classes; better band pass for zero crossing detection, optional low pass in DeviceV2.
  - ESP_2.0TD (Maximeter) tariff templates, cost view bugs fixed.
  - Table pager and export bugs fixed, export dialog with pagination.
  - Changes in event timeouts and database vacuum control.

## [may-2021]
  - Solar device (DeviceV3): firmware, capture driver and settings dialog.
  - Wave stream works again (local analyzers), real time priorities fixed, less blocking in the analyzer.

## [apr-2021]
  - Maintenance: data export as JSON or CBOR, 200 ms aggregation in exports.
  - getSeriesNow API; a task pool replaces the threads that waited for work.
  - Error messages, session expiry and the no network dialog shown as toast messages.
  - Heatmap and Distribution views reload when another analyzer is selected.
  - Remote sync saves events and alarms; getSeriesNow and getStatus wait for cached data of remote analyzers.

## [mar-2021]
  - CBOR: all API calls accept and return JSON or CBOR; the web interface and remote sync use CBOR (about half the transfer size).
  - API documentation: each function registers its own description; swagger-ui replaced with RapiDoc (about 500 kB smaller).
  - Remote sync: setSeries API, also used to restore backups from the web interface.
  - Analyzer list, events and alarms update in real time, with icons for the analyzer state.
  - Wifi and VPN dialogs show connection messages; system log in Help/System.

## [feb-2021]
  - Fix in events detection and recording
  - Remote sync works
  - Device and analyzer model replaced; real time priorities for all threads; reconfiguring an analyzer only restarts the affected parts.
  - Delete entire events or only their samples, delete alarms; 2021 tariffs.
  - Permissions model and VPN configuration dialog; EN50160 and ITIC view issues solved.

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
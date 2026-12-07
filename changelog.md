# Changelog

## Sarsen Skywatch v2.2.1

### Fixes

- **Wrong flight details for some aircraft.** Callsigns were cut to 6 characters, so a flight like SWA3664 was looked up as SWA366, and the detail screen showed another flight's route. Full callsigns (up to 8 characters) are now shown and looked up.

## Sarsen Skywatch v2.2.0

RandumbRadar 2 is now **Sarsen Skywatch**, by Sarsen3D. This release brings a completely redesigned look, wireless updates and a custom radar range. Your settings carry over from RandumbRadar 2.

### New features

- **Wireless (OTA) updates:** install new firmware from the web dashboard's Update page. No USB cable or reflashing needed, and settings are kept.
- **Custom range:** any range from 5 to 500 km, set on the device (with +/- buttons and presets) or on the web dashboard. The scan rate adjusts automatically so larger areas stay within OpenSky's free daily limit.
- **Live web dashboard:** aircraft count, next scan countdown, Wi-Fi signal and status update live without reloading.
- **Route codes:** the aircraft detail screen shows airport codes (e.g. LHR > JFK) above the airport names.

### New look

- New Sarsen Skywatch branding, logo and teal colour scheme.
- Redesigned radar: smooth anti-aliased graphics, a phosphor-style fading sweep, range rings with distance labels, and a north marker.
- Aircraft are coloured by altitude, leave short fading trails, and are labelled with callsign and flight level. Emergency squawks pulse red.
- Redesigned sidebar with aircraft count, range, a next-scan ring, Wi-Fi signal bars and a settings button.
- Redesigned aircraft detail screen with route, altitude, speed, vertical speed, distance, a heading compass, aircraft type and registration.
- Redesigned touch settings menus with cards and toggle switches.
- Redesigned web dashboard that works on phones and PCs, with colour swatches and on/off switches.

### Improvements

- The radar sweep no longer freezes while aircraft data downloads. Downloads now run in the background on the ESP32's second core.
- The device and the settings button stay responsive during scans.
- More free memory, which makes aircraft and route lookups more reliable.
- The web dashboard is available at **http://skywatch.local** as well as the IP address.
- The setup Wi-Fi network is now called **SarsenSkywatch**.

### Fixes

- Touch-screen settings now survive a restart.
- The Wi-Fi setup screen logo is no longer squashed.
- Web pages no longer occasionally load blank once the radar is running.
- Large vertical speeds no longer overflow their box on the detail screen.
- The web page and the touch menu now offer the same radar colours.

### Security

- Your OpenSky client secret is no longer sent back to the browser, and logins and Wi-Fi passwords are no longer put in the page address.

---

## RandumbRadar 2 v2.0.0

This is the first stable release of RandumbRadar 2.0, bringing a complete redesign, new hardware support, and many quality-of-life improvements.

## New Features

- Support for multiple CYD display variants, ST7789 & ILI9341
- New GFX Library

## Aircraft Display

- Aircraft displayed using a new plane icon option.
- Plane icons rotate to match the aircraft's reported heading.
- Improved aircraft rendering and screen refresh.
- Improved handling of large numbers of nearby aircraft.
- User-selectable aircraft display limit.

## Customisation

- Radar Sweep added.

## User Interface

- Completely redesigned dashboard.
- New RandumbRadar branding.
- New boot logo.
- Updated boot and Wi-Fi setup screens.
- Improved sidebar layout.
- Cleaner settings and navigation.

## Web Dashboard

- Completely redesigned web interface.
- New responsive layout.
- Improved settings pages.
- Improved customisation pages.
- Firmware version displayed on the dashboard.
- Simplified navigation.

## OpenSky Improvements

- OAuth authentication support.
- Improved API handling.
- Automatic token management.
- 25-second refresh interval to remain within OpenSky Daily Free API usage limits.
- Improved aircraft filtering and sorting.

## Hardware

- Support for both original and newer CYD hardware revisions.
- Improved display initialisation.
- Improved touchscreen handling.
- Hold Boot to Reset Wifi rather than reflashing (All other Settings Saved)


## Improvements

- Major internal code cleanup.
- Improved performance.
- Reduced display flicker.
- More reliable aircraft updates.
- Numerous stability improvements and bug fixes.

## Fixes

- Fixed multiple display compatibility issues.
- Improved touch calibration.
- Improved radar rendering.
- Improved Wi-Fi setup process.
- Improved OpenSky connection reliability.
- Improved aircraft information display.
- Fixed various UI rendering issues.
- Fixed several display alignment issues.

## Known Issues

Two firmware builds are currently provided:

ST7789
ILI9341

Select the correct firmware for your display variant when flashing.

## Thank you!

Thank you to everyone who tested the beta releases and reported bugs.

# Roadmap
- OTA Updates - I had hoped to have this ready for this version, however with the two driver types it made it a tadge complicated so I will ensure this is working for the next release so only have to re-flash one more time.

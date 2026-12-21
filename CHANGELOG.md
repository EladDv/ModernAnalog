# Changelog

## [1.1.0] - 2026-12-21

### Added

- Pebble Round 2 (Gabbro) support. The minute rim and numerals follow the
  circular edge, and the center content keeps the Pebble Time 2 layout.
- Pebble Round 2 has no heart-rate sensor, so its corners offer weather and
  steps, and saved heart-rate choices show steps.
- Pebble Round 2 shows a round watch icon beside the watch battery. The icon
  follows the display shape, so Pebble Time 2 keeps its rectangular watch.

### Changed

- Built with Pebble SDK 4.44. The app declares the Location permission and
  Internet access to `api.open-meteo.com`, which SDK 4.44 apps need for weather.

### Fixed

- Fixed an Alloy `output_begin failed` crash at startup when the watch's phone
  data request met a busy AppMessage outbox.
- The watch icon now sits as close to its battery bar as the phone icon does.
  The Material Design Icons glyphs drew at the left of a wide, empty advance.

## [1.0.3] - 2026-07-17

### Fixed

- Show the Bluetooth-disconnect indicator and vibrate when the Pebble mobile app connection drops.

## 1.0.2 - 2026-07-16

- Fixed Alloy `memory full` crashes after store installation by restoring the
  firmware-managed XS heaps, allowing them to grow during rendering and
  companion settings callbacks.

## 1.0.1 - 2026-07-16

- Fixed an Alloy fatal error caused by the watch-side JavaScript stack being
  configured below Alloy's default capacity.
- Restored enough XS stack space for Poco rendering and AppMessage callbacks.

## 1.0.0 - 2026-07-15

- Initial Release
- Edge-to-edge hybrid clock design for Pebble Time 2.
- Digital time, date, current-hour highlighting, and minute progress.
- Configurable weather, health, step, heart-rate, and battery widgets.
- Independent colors for the background, clock, time, minute rim, and four corner slots.
- Cached Open-Meteo weather and live phone-battery reporting.
- Bluetooth-disconnect indication and vibration feedback.
- Schema-based settings validation and focused companion tests.
- Added Celsius, Fahrenheit, and Kelvin display options.
- Added configurable 24-hour and 12-hour time with AM/PM.
- Added condition-specific clear, cloudy, fog, rain, snow, and storm glyphs.

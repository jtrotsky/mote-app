## 0.1.48
- **Calmer room following**: opening mote still lands straight on the room you
  are in, while live room-following now waits 3 seconds for a new room to settle,
  damps ping-ponging between two adjacent rooms (requiring 25 seconds of steady
  signal before flipping back and forth, while still switching to a third room in
  3 seconds), and holds off for 30 seconds after you tap a room yourself.

## 0.1.47
- **Member permissions**: unlocking locks, disarming alarms, opening garage
  doors or gates, viewing camera stills, switching automations or scripts, and
  using the assistant now default to owners only, with toggles for owners in
  Settings → People. Lock, alarm, and entry-door actions are logged with the
  person's name in mote's log.
- **Broader thermostat, icon, and locale support**: supports thermostats using
  `auto` mode, lowers the minimum thermostat range to 4°C (39°F) for frost
  protection, respects 24-hour UK/EU clocks, recognises common US/EU device
  names and icons, and cleans up Energy and notification hints.
- **Thermostats without a saved target** while off now still open their
  controls instead of switching straight on.
- **Home Assistant sidebar polish**: Settings now shows Home Assistant sign-in
  accurately, hides end-date editing for Home Assistant users, disables the
  assistant composer and Add Routine button when no API key is set, and matches
  phones with accented names.
- **Vacuum floor plans** from non-Roborock maps now explain manual room
  matching instead of pointing to Roborock-only settings.

## 0.1.46
- **Faster room switching**: your room is now pushed live over the Home
  Assistant sidebar stream as soon as Home Assistant updates it, instead of
  polling every few seconds.

## 0.1.45
- **mote follows you between rooms** while Home stays open, switching as your
  phone's Bluetooth moves to a new room without overriding a room you tapped
  yourself.
- **Presence is combined under the room's heading**: the footprints icon shows
  whenever either your phone's Bluetooth or the room's own presence sensor
  senses someone there, replacing the old presence item in the status strip.
- **Only your phone's Bluetooth** steers which room your device shows; another
  person triggering a room's presence sensor no longer pulls your device to
  that room.

## 0.1.44
- **A quiet footprints icon** sits beside the room's heading when Home knows
  you are in that room.

## 0.1.43
- **mote opens on the room you are in**, when Home Assistant can tell from
  your phone's Bluetooth (Bermuda). Only you are told your room.

## 0.1.42
- **A heat pump's tile opens its controls** and no longer switches it on.
  Choose the temperature and mode, then press Turn on.
- Turn on and Turn off close the controls.

## 0.1.41
- **Small tiles keep their name** and lie flat, as high as a slider. Bright
  is on, dark is off.
- **Presets look like tiles** and say Active or Not active, so they are not
  mistaken for routines that are allowed to run.
- Routines that are switched off are easier to read.
- Edit room says Status bar where it said Status.


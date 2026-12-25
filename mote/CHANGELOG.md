## 0.1.52
- **Clean shutdown in Home Assistant**: the AppArmor profile now lets mote close
  properly when it is stopped, restarted or updated, and start without warnings
  about backup copies in its log.

## 0.1.51
- **Around the home house guide**: owners can add practical tips (towels,
  coffee, heating, front door) under Visits → Guest defaults; checked-in guests
  see them as native glass cards beneath their room controls.
- **Native guest check-out & Visits consistency**: reframes the guest footer as
  *Heading off? Check out* using mote's standard fact rows and glass button with
  two-step confirmation, hides pre-arrival photo upload on Guest Wi-Fi walk-ins,
  and aligns Guest defaults and stay extension with the rest of Visits.
- **Security hardening**: signing out clears everything mote was showing,
  removing a person cancels their unused invites, and members need the owner's
  permission to switch seasonal routines. Guest Wi-Fi check-ins, sign-in tries
  and open connections are limited. History no longer names messages meant for
  one person.
- **Routines from a card**: *Set up a routine* now fills in the words for you to
  check and send, instead of sending them itself.
- **Stricter app options**: `unifi_site`, `unifi_url`, `unifi_cert_sha256` and
  `origin` must be complete and well formed. If mote does not start after the
  update, check these on the Configuration tab.

## 0.1.50
- **Guest Wi-Fi overhaul**: clearer room controls with a single brightness slider
  per light (white and colour tucked behind the menu), a clean heading when one
  room is shared, a gentle power hint if a guest adjusts an off thermostat, safe
  two-step Guest Wi-Fi disconnect, and iOS captive-portal header spacing fixes.
- **Guest defaults and stay extension**: owners can set default Guest Wi-Fi
  devices and a welcome note from Visits, extend active visits by `+1 day` or
  `+3 days` (updating UniFi access automatically), and configure an optional
  `guest_host` local DNS name so guests can reopen controls without typing an IP.
- **AppArmor security profile**: adds a custom Home Assistant AppArmor profile
  for the maximum 8/8 security rating.

## 0.1.49
- **Snappier room following**: lowers the live room-switch dwell from 3s to 2s
  and only applies anti-ping-pong damping (12s) after 3+ flips between the same
  two rooms within a minute, so walking into a room and back stays quick in both
  directions.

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


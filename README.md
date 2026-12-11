# :mote

A smart-home app over Home Assistant: rooms, devices, routines, energy and
notices from the Home Assistant it is installed on, designed for phones.

## Install in Home Assistant

[![Add repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fjtrotsky%2Fmote-app)

Or add it manually:

1. In Home Assistant open **Settings → Apps → Install app**, tap the menu at
   the top right (**⋮**) and choose **Repositories**.
2. Add `https://github.com/jtrotsky/mote-app`.
3. Install **mote**, start it, and choose **Open Web UI**.
4. Switch on **Show in sidebar** (so household members can open it) and
   **Auto update**.

There is nothing to configure to get started: no token, no time zone and no
extra login.

## Getting your Home Assistant ready

mote reads your home directly from Home Assistant rather than making you build
a second setup:

- **Assign devices to rooms (areas).** Only devices in a Home Assistant area
  appear on Home. Reorder areas in Home Assistant to set room order in mote.
- **Keep your dashboard in mind.** If you use a customised Home Assistant
  dashboard, mote mirrors the devices on it; otherwise it shows every device in
  a room. You can always bring hidden or off-dashboard devices back in mote
  (**Edit room** or **Settings → This home**).
- **Tidy per device.** Press and hold any tile in mote (or tap **Edit room** at
  the bottom of a room) to switch it between Controls (Large or Small), Status
  bar, Routines (whole-home presets) or Hidden.
- **Refresh anytime.** After assigning areas or renaming devices in Home
  Assistant, open **Settings → This home → Refresh from Home Assistant** to see
  changes straight away.

Read the **Documentation** tab (`mote/DOCS.md`) for full setup tips — including
floor plans, phone notifications, Bluetooth room following, member permissions
and setting up an external address (`origin`) for passkeys and guest links.

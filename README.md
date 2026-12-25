# :mote

A smart-home app over Home Assistant: rooms, devices, routines, energy and
notices from your Home Assistant, designed for phones.

## Install in Home Assistant

[![Add repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fjtrotsky%2Fmote-app)

Or add it manually:

1. In Home Assistant open **Settings → Apps → Install app**, tap the menu at
   the top right (**⋮**) and choose **Repositories**.
2. Add `https://github.com/jtrotsky/mote-app`.
3. Install **mote**, start it, and choose **Open Web UI**.
4. Switch on **Show in sidebar** (so household members can open it) and
   **Auto update**.

Read [`mote/DOCS.md`](mote/DOCS.md) (also shown on the app's **Documentation**
tab in Home Assistant) for full details on preparing Home Assistant, floor
plans, phone notifications, Bluetooth room following, member permissions, and
setting an external `origin` for passkeys and guest links.

## Getting your Home Assistant ready

mote reads your home directly from Home Assistant:

- **Assign devices to rooms (areas).** Only devices assigned to a Home
  Assistant area appear on Home. Reorder areas in Home Assistant (**Settings →
  Areas, labels & zones**) to set room order in mote.
- **Keep the dashboard rule in mind.** If you use a customised Home Assistant
  dashboard, mote mirrors the devices on it; otherwise it shows every device in
  a room. You can override any device in mote (**Settings → This home** or
  **Edit room**).
- **Tidy per device.** Press and hold any tile on Home (or tap **Edit room** at
  the bottom of a room) to switch it between Controls (Large or Small), Status
  bar, Routines (whole-home presets) or Hidden.
- **Refresh anytime.** After assigning areas or renaming devices in Home
  Assistant, open **Settings → This home → Refresh from Home Assistant** to see
  changes straight away.

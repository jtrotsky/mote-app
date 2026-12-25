# mote as a Home Assistant app

This runs mote on the same machine as Home Assistant, for Home Assistant OS
and Supervised installs. Apps were called add-ons until recently; older
versions of Home Assistant still say add-on.

## Two ways in

**Inside Home Assistant.** Start the app and choose **Open Web UI**. mote
opens in Home Assistant's own pages, behind Home Assistant's login. Nothing
needs setting. Whoever is signed in to Home Assistant is that person in mote.
This is the way most people will use it, at home and away (through Home
Assistant's own remote access or its phone app).

**At an address of its own.** Optional. Set `origin` and mote also answers on
port 7780 with its own sign-in, by passkey. You need this for things that
cannot work inside Home Assistant's pages:

- links for guests (Visits) and guest Wi-Fi check-in: guests have no Home
  Assistant login;
- mote installed to a phone's home screen;
- people you want in mote who are not users of your Home Assistant.

## Install

1. **Settings**, **Apps**, **Install app**, the menu at the top right,
   **Repositories**. Add the address of the repository this page is in.
2. Install mote from the list and start it. Choose **Open Web UI**.
3. On its Info page switch on **Auto update**, **Show in sidebar** (so that
   people who are not administrators can reach it) and, if you want it
   restarted when it stops answering, **Watchdog**.

Home Assistant then installs each new version by itself, about a day after
it first sees it, and makes a backup first.

## First run

There is nothing to configure. The first time each person opens mote from
Home Assistant, mote makes a record for them.

- **An administrator in Home Assistant is an owner in mote.** Owners can
  change how the home is shown, see who is here, and (with `origin` set)
  make guest links and invite people. This follows Home Assistant, but not
  at once: Home Assistant's Supervisor keeps what it last heard about each
  person, and hears again when they next open mote from the sidebar, or
  when the Supervisor or the host restarts. Until then someone made, or no
  longer, an administrator keeps what they had on a mote page they already
  have open. Restarting mote does not change this. A new name waits the
  same way.
- **Everyone else is a member.** They can use the home, and have their own
  cards and settings.
- People are told apart by Home Assistant's own ID for them, not by name.
  Two people with the same name are two people. Renaming someone in Home
  Assistant keeps their settings.

## Preparing your Home Assistant

mote reflects your Home Assistant setup directly rather than asking you to
rebuild your home inside another app. A few minutes of tidying in Home
Assistant makes mote feel right straight away:

1. **Assign devices to areas (rooms).**
   - mote builds its rooms from Home Assistant's **Areas** (**Settings →
     Areas, labels & zones**).
   - Every light, switch, thermostat, blind, speaker, lock, camera, vacuum or
     sensor you want in mote must be assigned to an area (either on the device
     or on the entity itself).
   - Devices with no area are left off Home and listed under **Settings → This
     home → No room** so you can spot what still needs a room in Home
     Assistant.
   - **Room order:** mote follows the order of your areas in Home Assistant
     (**Settings → Areas, labels & zones**). Reorder them there and mote
     matches.
2. **Understand the dashboard rule.**
   - If you have **not** customised your default Home Assistant Overview
     dashboard (and do not have a single custom non-admin dashboard), mote
     shows **every** supported device in your areas.
   - If you **have** customised your default Home Assistant dashboard (or have
     one custom non-admin dashboard), mote mirrors what you chose to put on it:
     devices not on that dashboard are left off Home (except robot vacuums and
     safety/door/leak sensors), and switches on read-only cards (such as Entity
     or Glance cards without a toggle tap action) appear in the room's status
     bar instead of as controls.
   - You can override this for any device inside mote: open **Settings → This
     home → Not on your Home Assistant dashboard** and tap **Show**, or open
     **Edit room** at the bottom of a room.
3. **Name entities cleanly and hide clutter.**
   - Give entities short, natural names in Home Assistant (for example, *Desk
     lamp* instead of *Bedroom zigbee plug 2*). mote picks icons from device
     classes and common English names, and groups automations by keywords in
     their names.
   - To keep an entity out of mote (and stop alerts from it), turn **Visible**
     off on that entity in Home Assistant (**Settings → Devices & services →
     Entities**).
4. **Tidy devices inside mote.**
   - Press and hold any tile on Home — or tap **Edit room** at the bottom of a
     room — to choose how it appears:
     - **Controls (Large or Small)** — interactive tile or slider on Home.
     - **Status bar** — read-only state in the room's strip (great for smart
       plugs on washing machines or fridges that you never want switched off by
       accident).
     - **Routines** — whole-home presets (such as *Holiday mode* or *Guest
       mode*), moved to the top of the **Routines** screen instead of a room.
     - **Hidden** — kept off Home without changing Home Assistant.
5. **See Home Assistant changes straight away.**
   - mote re-reads Home Assistant's areas, devices and dashboard automatically
     every 10 minutes. Whenever you assign areas, rename devices or change your
     dashboard in Home Assistant, open **Settings → This home → Refresh from
     Home Assistant** to pull the changes immediately.

### Optional features that work with your Home Assistant setup

- **Floor plan:** optional — Home works cleanly without one. With a Roborock
  vacuum, map its rooms to areas in Home Assistant and tap **Settings → This
  home → Make from vacuum map** (see below). Other floor plan pictures go in
  the app's config folder alongside `mote.overlay.json`.
- **Phone notifications:** link your Home Assistant user to a **Person** with
  your phone tracker (**Settings → People**), then switch on **On your phone**
  in mote (**Settings → Notifications**).
- **Automatic room following:** if you run **Bermuda** (Bluetooth room
  presence) and attach its phone tracker to your Person in Home Assistant, mote
  opens on the room you are in and follows you quietly as you move.
- **Calendars:** add your calendars in Home Assistant (Google, CalDAV or
  Local), then choose which are yours on mote's **Profile** screen.
- **Energy:** configure Home Assistant's **Energy** dashboard and assign power
  or energy sensors to rooms so mote's **Energy** screen and room wattage strip
  populate automatically.
- **Room backgrounds, pins and adaptations:** advanced per-home tweaks (room
  background fields, device pins on a floor plan, away/holiday switch, cold
  night / hot day weather adaptations) live in `mote.overlay.json` inside the
  app's config folder (see **Files** below).

## What shows up

mote shows the devices in each of Home Assistant's areas: lights,
switches, thermostats, locks, blinds, speakers and the rest. Some do more
than switch:

- **Lights** that can change their white or their colour: press the dots
  beside the slider for a card with a slider for each.
- **Speakers and screens**: the same dots open a card with what is
  playing, previous, play or pause, next, and the speaker's sources, where
  it offers them; mute where it has it.
- **Thermostats** that keep a room between a low and a high temperature
  show both, and set both.
- **A room's humidity** is shown beside its temperature when a sensor in
  the room gives one.
- **Cameras**: press one to see its picture, fetched again every few
  seconds while the card is open. There is no live video, and mote cannot
  switch a camera or make it record.
- **Alarm panels** can be armed (home, away or night, where the panel
  allows it without a code) and disarmed, and disarming is asked twice. A
  panel that needs a code shows its state only: mote never asks for a
  code, keeps one or sends one. A panel that goes off is an alarm card for
  everyone.

By default, unlocking locks, disarming alarm panels, opening garage doors or
gates, viewing camera pictures, switching routines or scripts, and using the
assistant are **owners only**. Members can still lock doors, arm alarms, close
garage doors, and control everyday devices. An owner can allow members any of
those four categories in **Settings, People, What members can do**. An owner
can also hide any device from everyone: press and hold its tile (or **Edit
room**) and choose **Hidden**. A hidden alarm panel that goes off still raises
its card; hide it in Home Assistant to stop that.

## Options

All are optional. Leave a field empty to switch it off.

| Option | Meaning |
|---|---|
| `origin` | The https address people use to reach mote on port 7780, such as `https://mote.example.com`. Set, mote also answers there, with passkeys. |
| `anthropic_api_key` | An Anthropic API key. With it the assistant behind the composer is on, and can switch lights, plugs, speakers and thermostats when asked. What you type to it, with today's date and the names of the devices, rooms, routines or card it is about, is sent to Anthropic. For some questions so is what devices are doing and when they came on in the last week. Without it nothing is sent. |
| `anthropic_model` | The model to ask. Left out, mote uses its default. |
| `unifi_url`, `unifi_site`, `unifi_api_key`, `unifi_cert_sha256`, `guest_host` | Guest Wi-Fi check-in: see below. `guest_host` is an optional local DNS name (such as `home.guest`) pointing at Home Assistant on your guest Wi-Fi so guests can reopen mote in Safari without typing an IP address. |

The key is kept with the app's other options by Home Assistant, where anyone
who administers Home Assistant can read it. mote holds it in memory and does
not write it anywhere. Two things follow:

- **Backups carry it.** A backup of Home Assistant that includes mote
  includes its options, and so the key. Keep backups encrypted (Home
  Assistant's own setting), and treat a backup as you would the key.
- **Give mote a key of its own.** Make one in the Anthropic console for mote
  alone, with a spending limit, so that if a backup or an administrator's
  account goes astray you can revoke that one key without touching anything
  else.

A key file in the app's folder would be no safer: administrators can read
that folder too, and backups include it. The same goes for
`unifi_api_key`.

Restart the app after changing an option.

## Setting `origin`

Three steps, all needed.

1. **An https address.** Browsers only allow passkeys on `https://`. The app
   serves plain http on port 7780, so something must sit in front of it that
   serves https and passes requests to
   `http://<your Home Assistant's address>:7780`: a reverse proxy you already
   run (Caddy, nginx, Traefik), or a VPN that gives the machine an https
   name, such as Tailscale. The proxy must pass the public name on as the
   Host. Home Assistant's own address will not do.
2. **The option.** On the **Configuration** tab set `origin` to exactly the
   address people type, for example `https://mote.example.com`. No path and
   no trailing slash. A passkey belongs to that host name: change it later
   and everyone must be invited again.
3. **The port.** On the same tab, under **Network**, give `7780/tcp` a host
   port (7780). Until you do, nothing is published and the address cannot
   reach mote.

Restart the app. The log then says `passkey login on for …` and
`mote … on http://0.0.0.0:7780`.

### The first owner at the new address

There is no setup code in the log. Instead:

1. As an administrator, open mote **from Home Assistant**.
2. Go to Settings, People, and invite yourself by name. The name must not be
   the one you already have in Home Assistant; mote keeps the two apart.
3. Open the link on your phone and make a passkey.

The first person invited this way, and only the first, is an owner at
mote's own address. Everyone invited after that is a member, as from any
invite. Administrators remain owners inside Home Assistant whatever happens
there.

## What does not work inside Home Assistant's pages

- **Installing to the home screen.** Use Home Assistant's phone app to open
  mote, or set `origin` and use mote's own address.
- **Passkeys and signing out.** Home Assistant's login is the login.
- **Guest links and invites, until `origin` is set.** They lead to mote's own
  address, so without one there is nowhere for them to lead.
- **A guest's page.** It is only ever at mote's own address.

## Notifications

In mote, Settings, Notifications, switch on **On your phone** and send a
test. Cards then come through Home Assistant's phone app, and a tap opens
mote (with **Show in sidebar** on). Each person does this for themselves.

mote finds your phones through Home Assistant: your user must be linked to
a person (Settings, People), and the phone chosen there as a device that
tracks you. If two phones share a name, neither is used; rename one in the
phone app.

A card's title and text travel as any Home Assistant notification does,
usually through its relay and Apple's or Google's push service.

## A floor plan from the vacuum's map

With a Roborock in Home Assistant and no floor plan yet, an owner can open
**Settings → This home** and choose **Make from vacuum map**. For the rooms to
be tied to yours, first open the vacuum in Home Assistant, its settings, and
**Map vacuum segments to areas**, then tap **Refresh from Home Assistant** in
mote and make the plan (you can make it again after changing segment mappings).
Other supported vacuum integrations (`dreame_vacuum`, `xiaomi_miio`, `ecovacs`,
`valetudo`) produce the room shapes without automatic names; match each outline
to its Home Assistant area in `mote.overlay.json` and restart the app.

A floor plan is optional — Home works cleanly without one. To bring your own
floor plan picture (`.svg`, `.png`, `.jpg` or `.webp`), place it beside
`mote.overlay.json` in the app's config folder (see **Files** below) and
restart the app.

## Guest Wi-Fi check-in

For a UniFi console with a guest network of its own. A phone that joins is
sent to mote, checks in by name, and is let online for the visit. While mote
or Home Assistant's machine is down, a new guest cannot get online this way.

1. Set `origin` first (above).
2. In UniFi make an API key (Settings, Control Plane, Integrations). Set
   `unifi_url` (such as `https://192.168.1.1`), `unifi_site` (the site's ID,
   from the console's `/proxy/network/integration/v1/sites`) and
   `unifi_api_key`. `unifi_cert_sha256` pins the console's certificate.
   Optionally set `guest_host` (such as `home.guest`) if you create a local DNS
   record in UniFi pointing to Home Assistant's IP so guests have an easy name
   to reopen in their browser.
3. Under **Network**, give `7781/tcp` the host port **80**: UniFi sends
   phones there and cannot be told another. Neither Home Assistant nor
   another app may be using it (Home Assistant 2026.12 and later listen on
   port 80 by default under the Supervisor; move Home Assistant's HTTP port
   back to 8123 first if port 80 is in use).
4. Restart. The log says `guest wifi check-in on http://0.0.0.0:7781`.
5. In UniFi, let the guest network reach Home Assistant's address on TCP
   port 80 **and nothing else of it**, before and after sign-in.
6. Last, set the guest portal to an external portal server at that address,
   and try it with a phone. Check that Home Assistant itself (port 8123, or
   port 80 if Home Assistant ever falls back to it) does **not** open from
   the guest network.

## What to know

- **The Supervisor's token is an administrator's.** mote talks to Home
  Assistant with the token the Supervisor gives every app, and enforces its
  own role limits on top: non-owner members cannot unlock doors, disarm
  alarms, open garage doors, view cameras, change routines, run scripts, or
  use the assistant unless an owner turns those on in Settings. What mote can
  ask of Home Assistant is only its own fixed list, and no request from a
  phone can name a service or an entity.
- **Everyone who can sign in to your Home Assistant can open mote**, once
  "Show in sidebar" is on. That is the point of it; do not switch it on if
  it is not what you want.
- **Things mote does appear in Home Assistant as done by the Supervisor**,
  not by the person. Lock, alarm, and garage/gate actions are also logged with
  the person's name in mote's own **Log** tab.
- **Other apps on the same Home Assistant are trusted.** Any page served
  from Home Assistant's address can act as the person looking at it. This is
  true of every app shown in Home Assistant's pages.
- **Updating or restarting the app** does not sign anyone out of the sidebar.
  At mote's own address it does: sessions are kept in memory, passkeys are
  kept on disk, so people sign in again.
- **Port 7780 is only open when you set it**, and mote only listens on it
  when `origin` is set.
- **Home Assistant version.** 2024.6.0 or later.

## Files

- People, passkeys, invites, visits and settings are in the app's data
  folder (`/data/mote` inside it). Home Assistant's backups include it.
- `mote.overlay.json` and a floor plan's picture go in the app's own
  configuration folder. The Samba app shows it under the `app_configs` share
  in the app's folder (`<slug>_mote`, or `local_mote` for a local install);
  over SSH it is `/app_configs/<slug>/`. mote writes the overlay there itself
  when an owner changes how the home is shown.
- **A floor plan made elsewhere**: copy `mote.overlay.json` and its picture
  into that folder and restart the app.

## Reading the log

The app's **Log** tab. A healthy start, with no options set, reads:

```
no origin: mote is reached inside Home Assistant only; …
no anthropic_api_key: the assistant is off
mote 0.1.47 inside Home Assistant on http://0.0.0.0:8099, answering only to 172.30.32.2
home assistant 2026.12.x: 12 areas, 80 devices, 400 entities
```

- `home assistant: … retrying in …` means mote cannot reach Home Assistant
  through the Supervisor. It keeps trying.
- `options file … is not as the Supervisor writes it` means an option could
  not be read. The app stops.
- A line starting `WARNING: MOTE_INGRESS_PEER IS SET` must never appear on a
  real Home Assistant. It is a test setting.
- If mote is not listed after "Check for updates", the fault is in
  `config.yaml` and the **Supervisor's** log says what (Settings, System,
  Logs, Supervisor).

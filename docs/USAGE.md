# NetFuse user guide

## Contents

- [First start](#first-start)
- [Network roles](#network-roles)
- [Combined mode](#combined-mode)
- [Consoles and other hotspot devices](#consoles-and-other-hotspot-devices)
- [Rules](#rules)
- [Connections](#connections)
- [Downloads](#downloads)
- [Settings](#settings)
- [Tray icon and starting with Windows](#tray-icon-and-starting-with-windows)
- [Restoring your network](#restoring-your-network)
- [Questions](#questions)
- [Uninstalling](#uninstalling)

## First start

NetFuse asks for administrator rights when it starts, because Combined mode creates a
network adapter and adds routes. The **Dashboard** then shows a card for every
connected network that has internet access: Ethernet, Wi-Fi, a phone over USB or Wi-Fi.

On each card:

- **★** marks the main network. By default that's the network Windows uses. Click the
  star on another card to choose a different one.
- The **pencil** renames the network and changes its color.
- The **role** menu says what the network is used for (see below).
- Live download and upload speed, latency, and data used today.

A network shows **No internet** when NetFuse's health check can't get through it, and
then nothing is split onto it. A phone hotspot without mobile data looks connected in
Windows but shows up here as having no internet.

Two cards can appear above the networks:

- **Found on this PC** lists the launchers NetFuse knows and has no rules for yet (Steam,
  Epic Games, Rockstar, War Thunder, torrent clients). **Set them up** adds their presets.
- **This download could use all your networks** appears when a program downloads over
  several connections but uses only the main network. **Spread it** adds its download
  site to **Boost sites**, and the running download follows by itself. **Not now** hides
  the card until the next start, **Never for this site** for good.

## Network roles

Each network has a role, chosen with the menu on its card or in Settings > Networks:

| Role | Everyday traffic (browsing, games, calls) | Downloads (boosted apps and sites, the downloader) |
|---|---|---|
| **Everyday + downloads** (default) | Yes | Yes |
| **Everyday only** | Yes | Never |
| **Downloads only** | Never | Yes |
| **Not used** | Never | Never |

**Example: Ethernet for everyday use, a phone hotspot for downloads.** Set Ethernet to
**Everyday only** and Wi-Fi to **Downloads only**, then turn on Combined mode. Steam and
other boosted downloads use Wi-Fi only, and Chrome, Discord and games use Ethernet only.

- A changed role applies right away. Connections on a network that may no longer carry
  them are closed, and their programs connect again on another network.
- If a change would leave no network for everyday traffic, NetFuse warns you first,
  because browsing, games and calls would stop.
- Roles are strict. If the download network drops (a hotspot losing signal), boosted
  downloads wait and continue on it when it's back, instead of moving to Ethernet for
  the rest of the download.
- Only a network that allows everyday traffic can be the main network (★), and
  fail-over only moves everyday traffic to such networks.
- Roles apply to other apps only while **Combined mode is on**. With it off, Windows
  decides as usual. The built-in downloader follows the roles either way.
- Browser downloads use the same connections as browsing, so they go over the
  everyday network. To send a particular download site over the download network, add
  it to **Boost sites**, for example `*.githubusercontent.com`.

## Combined mode

Turn it on with the big switch on the Dashboard, or from the tray menu.

- Connections from **boost apps** and to **boost sites** are split across all networks
  whose role allows downloads. Each new connection goes to whichever of them is fastest
  at that moment.
- Everything else uses the **main network**, as without NetFuse.
- Addresses on a network's own local network (your router, a NAS, a printer) always
  go through that network.
- If NetFuse's adapter stops by itself, NetFuse cleans up and turns Combined mode on
  again. If that happens three times within two minutes, it stays off and the Dashboard
  shows why.

Turn Combined mode off with the same switch. NetFuse removes its routes and the
adapter, and your network works exactly as before.

## Consoles and other hotspot devices

A console (such as a PS5), a TV or another phone keeps working on your PC's **Mobile
hotspot** while Combined mode is on, and NetFuse can speed up its downloads too. The PC
needs to be able to run Mobile hotspot, which usually means Wi-Fi. If it can't, NetFuse
doesn't show these options.

**Getting started**

1. Turn Combined mode on.
2. On the Dashboard, click **Turn on hotspot** and connect the device to the hotspot
   (its name and password are in Windows Settings > Network & internet > Mobile
   hotspot).

You can also turn the hotspot on in Windows Settings. Windows then starts it sharing
your old network, and NetFuse has to restart it on its own adapter. Devices reconnect
within a few seconds, but apps on the PC that are downloading at that moment (Steam, for
example) pause for about 20 seconds. Turning it on from NetFuse avoids that.

**What happens while Combined mode is on**

- Devices on the hotspot go through NetFuse. In **Connections** their traffic is
  labelled **Hotspot device**.
- By default they use only the main network, as they would without NetFuse.
- Windows Settings still shows your old network under "Share my internet connection
  from". This is expected; leave it as it is.
- NetFuse turns off IP forwarding on your internet adapters while Combined mode runs
  (Windows would otherwise send NetFuse's own traffic back into NetFuse) and turns it
  back on afterwards.
- When Combined mode turns off, NetFuse puts the hotspot back on your main network. The
  hotspot stays on.

**Settings > Mobile hotspot**

- **Split downloads of hotspot devices** (off by default): hotspot devices' downloads
  are split across your networks like apps on the PC. Games, logins and online play stay
  on the main network. NetFuse explains what happens and asks you to confirm before it
  turns this on.
- **Keep the hotspot on** (on by default): while NetFuse shares the hotspot, Windows
  doesn't turn it off when no device is connected, for example while the console sleeps.
  Otherwise the hotspot comes back on sharing your old network, NetFuse has to switch it
  again, and downloads on the PC pause for about 20 seconds. When Combined mode turns
  off, Windows' own power-saving setting applies again.

**PlayStation downloads:** add the **PlayStation** preset on the Rules screen and turn on
**Split downloads of hotspot devices**. Game downloads from the console are then fetched
in parts over all your download networks at once. With NetFuse the PS5 shows NAT type 2.

**Slow or weak lines:** every download network takes part, however many you have. The
fastest fetches the parts the console needs next; a slower one fetches parts further
ahead, so they are there by the time the console reaches them. A weak phone therefore
adds its speed instead of holding the console up, and there is no need to take it out.

**Mobile data:** with splitting on, a hotspot device's downloads also use your other
networks. Console games and updates can be tens of gigabytes. To keep a phone or USB
modem out, set its role to **Everyday only**, or give it a data limit.

If a device has no internet, turn Combined mode off, or use **Restore network**.

## Rules

The **Rules** screen has four lists:

| List | Example | Effect |
|---|---|---|
| Boost apps | `steam.exe` | Every connection from this program is split |
| Boost sites | `*.steamcontent.com` | Connections to these sites are split, whatever app opens them |
| Always main | `login.example.com` | Always the main network; beats every other rule |
| Accelerate sites | `gst.prod.dl.playstation.net` | Plain HTTP downloads from these sites are fetched in parts over all download networks at once |

- `example.com` and `*.example.com` both include all subdomains. Write `=host.example.com`
  to match only that exact host.
- **Presets** add ready-made rules for Steam, Epic Games, Rockstar, PlayStation, War
  Thunder and torrent clients. The Epic preset also turns on **Epic Games: download over
  plain HTTP** (see [Questions](#questions)).
- A running download follows a changed rule within a few seconds. Only a download that
  was started before Combined mode was turned on has to be paused and resumed once.
- **Test a connection** shows which rule would decide for an app, site and port.

Rules are checked in this order, and the first match decides:

1. The site is in **Always main** → main network.
2. It's UDP and **Split UDP** is off → main network.
3. The port isn't one that may be split → main network.
4. The app is in **Boost apps** → split.
5. The site is in **Boost sites** → split.
6. Otherwise → main network.

**Ports.** By default only ports 80 and 443 (web downloads) may be split. Other ports
carry games, calls, VPNs and logins, which can break when their connections come from
different addresses. Click a port range on the Rules screen to turn it on or off. The
Steam range 27015–27050 is listed but off; the Torrent preset adds 1024–65535.

**Split UDP.** Off by default. Turn it on for torrent clients; each UDP flow still stays
on one network.

## Connections

While Combined mode is on, **Connections** lists the busiest open connections: app,
site, network, route (Main or Split), speed and total. Filter by app or site, or show
only Main or only Split.

Hover a row for quick rules:

- ⚡ **Boost this app**
- 🛡 **Always main for this site**

A download marked **one connection: one network** runs through a single connection, so it
can't be spread.

A connection whose app shows as *unknown* closed before NetFuse could look it up. It
uses the main network.

## Downloads

**New download** takes a link (filled in from the clipboard when it holds one), a
folder, and a stream mode:

| Mode | Streams per network | Use it when |
|---|---|---|
| Normal | starts at 4, grows to 16 while speed rises | almost always |
| Aggressive | starts at 8, grows to 32 | fast connections and servers that allow many connections |
| Fixed | exactly the number you set | testing or special servers |

Normal mode also opens at most 16 connections to one server, over all networks and
downloads together, so servers aren't overloaded.

- Downloads are grouped as Downloading, Queued, Paused, Needs attention and Finished.
- Click a download for details: speed per network, time left, streams, and a block map
  colored by the network that fetched each part of the file.
- **Pause** and **Resume** keep the progress, also across restarts.
- **Fix link**: when a link expires (common with signed download links), paste a fresh
  link to the same file and the download continues where it was.
- If the file on the server changed, NetFuse won't mix old and new parts. The download
  stops with "file changed on server".
- A server that doesn't support partial downloads gets a single stream over the main
  network.

## Settings

- **Main network:** Automatic (follows Windows) or a fixed network. Only networks whose
  role allows everyday traffic can be main.
- **Per network role:** the same menu as on the Dashboard cards.
- **Fail-over:** if the main network goes down, main traffic moves to another network.
- **Per network:** a download speed limit and a data allowance per day, week or month.
  A network that has used its allowance is no longer used for splitting or downloads,
  and its card shows **Data limit**. With **Stop at the data limit** on, a main network
  over its allowance also stops carrying everyday traffic in Combined mode, and another
  network with allowance left takes over.
- **Total download limit** and **Slow mode** (2 MB/s for everything, for example while
  someone else needs the connection).
- **Downloads screen:** folder, how many run at once, streams per network, connections per
  server. These apply only to NetFuse's own Downloads screen, not to Steam, Epic or other
  programs.
- **Mobile hotspot:** **Split downloads of hotspot devices** and **Keep the hotspot on**
  (see [Consoles and other hotspot devices](#consoles-and-other-hotspot-devices)). Only
  shown if this PC can run Mobile hotspot.
- **Game launchers:** **Epic Games: download over plain HTTP** (see
  [Questions](#questions)).
- **Theme:** System, Dark or Light.
- **Updates:** **Check for updates** asks GitHub which version is the newest and shows its
  release notes. **Check for updates at start** (off by default) does that once each time
  NetFuse starts. Nothing is downloaded or installed by itself.
- **Debug mode:** writes detailed logs and adds a **Developer** screen to the sidebar.
  It shows which app uses which network, the NAT table, connection details, the download
  accelerator, hotspot and forwarding state, and the live log. Turn it on when you
  report a problem.
- **About:** version, license and third-party notices.
- **Restore network:** see below.

## Tray icon and starting with Windows

Closing the window keeps NetFuse running in the tray, so Combined mode and downloads
continue. The tray menu has **Show NetFuse**, **Combined mode**, **Slow mode**,
**Restore network** and **Quit NetFuse**. Quit turns Combined mode off before NetFuse
exits.

**Start with Windows** (Settings > App) starts NetFuse in the tray when you sign in.
Because NetFuse runs as administrator, Windows won't start it from the normal startup
list, so it uses a Task Scheduler task named `NetFuse` instead. You won't see it under
Startup apps. Turning the setting off deletes the task.

## Restoring your network

If the internet stops working, try these in order:

1. Turn Combined mode off.
2. **Settings > Restore network**, or **Restore network** in the tray menu.
3. Quit NetFuse from the tray.
4. In an administrator PowerShell:
   ```powershell
   Get-NetRoute -InterfaceAlias NetFuse -ErrorAction SilentlyContinue | Remove-NetRoute -Confirm:$false
   ```
5. Restart the computer.

NetFuse doesn't touch your DNS servers or firewall. What it changes while Combined mode
is on (its routes, and IP forwarding while Mobile hotspot is on) is undone when
Combined mode turns off, also on the next start after a crash.

## Questions

**Can one download from a browser or game use both networks at once?**
A single connection always uses one network, because the server sees its address. Apps
that open many connections (Steam, most game launchers, torrent clients) get faster in
Combined mode because their connections are spread. For a single big file, use the
built-in downloader, which splits the file itself.

**Which launchers and downloads can NetFuse combine?**

- **Uses all your networks (tested):** Steam, Rockstar Games Launcher, Epic Games, and a
  PS5 on this PC's Mobile hotspot, each with its preset; and any direct link in the
  Downloads screen, if its server lets a file be fetched in parts. War Thunder and other
  Gaijin launchers get faster than on one line, but not the sum of all lines.
- **Should work, not measured:** torrent clients with the Torrent preset, and other
  programs that open several connections.
- **One network only:** Arma Reforger mods, Epic Games without its preset, and normal
  browser downloads.
- **Not tested:** EA app, Ubisoft Connect, Battle.net, Xbox app, Microsoft Store, GOG
  Galaxy, Riot.

**Does Combined mode have to be on?**
For Steam, launchers, browsers and every other app: yes. Without it, NetFuse doesn't
touch other apps' traffic. NetFuse's own Downloads screen works either way.

**Browsing gets slow while a download runs.**
Give the download its own network: set your main connection to **Everyday only** and
the other to **Downloads only** (see [Network roles](#network-roles)). Other programs
can also download on your everyday line, for example the Xbox app or Microsoft Store
(`gamingservices.exe`) or OneDrive. Add them to **Boost apps** to move their downloads
to the download network.

**Why doesn't my speed add up?**
Two adapters connected to the same router share the same internet line. The networks
must be really separate, such as home internet plus a phone.

**My phone hotspot shows "No internet".**
The phone is connected but isn't sharing mobile data. Check that mobile data is on and
that a website opens on the phone. Wi-Fi to the phone is often more reliable than USB.

**Does NetFuse work with a VPN?**
If a VPN holds the default route, NetFuse won't start Combined mode. Turn the VPN off
first. The downloader works either way.

**An Epic Games download uses only one network.**
Epic's installer normally fetches the whole game through one encrypted connection, and one
connection always uses one network. To change that:

1. Click **Epic** on the Rules screen, also if you added the preset in an earlier version.
2. Quit the Epic Games Launcher from its tray icon and open it again.
3. Start the download with Combined mode on.

The preset turns on **Settings > Game launchers > Epic Games: download over plain HTTP**.
NetFuse then keeps a few lines in the launcher's own config file, and Epic's installer
downloads through four connections that NetFuse can spread. Game files travel
unencrypted, as Steam's do; the launcher still checks every file, and sign-in and the
store stay encrypted. Turn the switch off and NetFuse takes its lines out again.

**A Rockstar Games Launcher download uses only one network.**
Click the **Rockstar** preset on the Rules screen. A download that is already running
follows by itself.

**How do I speed up War Thunder or another Gaijin launcher download?**
Click the **War Thunder** preset on the Rules screen, turn Combined mode on and start the
download. One that is already running follows by itself; only if it was started before
Combined mode was on, pause and resume it once. The launcher downloads from a handful
of servers, one connection each, and stops looking for more once it reaches about
8 MB/s, so expect a faster and steadier download than on one line, not the sum of all
your lines.

**Steam's speed jumps up and down, or one network sits idle.**
Steam keeps a few connections for a whole download. When some are much slower than the
others (for example on a line that is also busy with a console), Steam lets the fast
ones wait. Give Steam a line of its own: set the line your console and browsing use to
**Everyday only** and the other to **Downloads only**.

**My Steam download stops for a few seconds when I turn on the hotspot.**
Turn the hotspot on with **Turn on hotspot** on the Dashboard instead of in Windows, and
leave **Keep the hotspot on** on. Turned on in Windows, the hotspot first shares your old
network, and switching it to NetFuse looks like a network change to Steam.

**Where do I find more help, or report a problem?**
NetFuse has a **Help & FAQ** screen with search. Its **Report a problem** section
collects what's needed (Debug mode, system info, logs) and opens a GitHub issue.

**Windows says "Windows protected your PC" or blocks the installer.**
The installer isn't code-signed yet. Click **More info**, then **Run anyway**. With
Smart App Control on, Windows blocks unsigned apps completely.

## Uninstalling

Uninstall NetFuse from Windows Settings > Apps. To remove your settings, download list
and logs too, delete `%APPDATA%\NetFuse`.

If you used the Epic preset, first turn off **Epic Games: download over plain HTTP** in
Settings > Game launchers, so NetFuse takes its lines out of the launcher's config.

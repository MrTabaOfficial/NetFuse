# Changelog

## 1.4.0 (27 December 2026)

**New: NetFuse sets itself up, and tells you what it can do.**

- **Found on this PC**: the Dashboard lists the launchers it finds (Steam, Epic Games,
  Rockstar, War Thunder, torrent clients) and adds their rules with one click.
- **This download could use all your networks**: when a program downloads over several
  connections on one network, the Dashboard offers to spread them. **Spread it** adds
  the rule, and the running download follows by itself.
- A download that can't be spread is marked **one connection: one network** on the
  Connections screen.
- Help & FAQ: "Which launchers and downloads can NetFuse combine?", with what was
  tested, what stays on one line and what wasn't tested.

**New**

- **Epic Games** downloads use all your networks. The Epic preset now switches Epic's
  launcher to plain HTTP downloads, which use four connections instead of one. Restart
  the launcher once after adding it. Game files then travel unencrypted, as Steam's do;
  sign-in and the store stay encrypted. The switch is in Settings > Game launchers.
- **Rockstar** preset, for games downloaded by the Rockstar Games Launcher.
- **Check for updates** in Settings > App, and an optional check at start (off by
  default). Nothing is downloaded or installed by itself.
- A warning before a role change that would leave no network for browsing, games and
  calls.

**Modified**

- Running downloads follow a changed rule, role or speed limit within seconds. Before,
  they had to be paused and resumed, or Combined mode turned off and on.
- NetFuse remembers for three days how fast each network can be, so a fast line gets its
  share of connections from the start of a download.
- **Accelerate sites** fetches exactly what a program on this PC asks for, and nothing
  ahead of it. Consoles on the hotspot are served as before.
- Settings > Downloads is now called **Downloads screen**, because its settings apply
  only to NetFuse's own downloader.

**Fixed**

- Downloads with few connections, or with connections that are often replaced (Epic,
  Rockstar), could leave one network half used or empty for seconds at a time.
- Connections opened at the same moment could all go to the same network.
- A network with a speed limit was given connections as if it had none.
- If NetFuse's adapter stopped by itself, the window kept saying "on" while every
  connection hung. Combined mode now cleans up and starts again by itself.
- When another network became the main one, name lookups kept going to the old one's DNS
  server, and websites could stop loading.
- With some routers, NetFuse's own name lookups often failed, and the Downloads screen
  could then not find a server.
- A possible crash when NetFuse asked Windows for the Mobile hotspot's state.

## 1.3.0 (11 November 2026)

**New: every line is used, however many and however slow.** Downloads through
**Accelerate sites** (PS5 games, for example) are now fetched by one engine per file
that keeps all your download networks busy at once.

- The fastest network fetches the parts the console needs next. Slower networks fetch
  parts further ahead, so theirs are there in time: a weak phone adds its speed instead
  of making the console wait. The same rule applies to any number of lines.
- Each network fetches as many parts at once as fill it: 4 to start, up to 24 on fast
  lines, fewer when its parts take over a second.
- Nothing is fetched twice. A console's two connections share one engine, also when they
  go to two different servers for the same file or ask for pieces out of order.

**New**

- **War Thunder** preset on the Rules screen, for games downloaded by the Gaijin
  launcher.
- Help & FAQ: "War Thunder and other Gaijin launcher downloads" and "Do slow or weak
  lines help a console download, or hold it up?"
- The log file stops growing at 20 MB; the older part is kept as `netfuse.old.log`.

**Fixed**

- A fast network could get almost no new connections for ten minutes after it carried
  one slow server, because NetFuse took that server's speed for the network's. Apps with
  few connections, such as War Thunder's launcher, then downloaded over one line.
- Console downloads pulsed at a few MB/s when one of the download networks was very
  slow, and were slower on files whose pieces don't start on a whole megabyte.
- With several networks connected, NetFuse restarted the Mobile hotspot every minute or
  two: it read Windows' "in transition" as "turned off". Each restart paused Steam and
  dropped the console.
- A hotspot turned off and on again within a few seconds left its devices without
  internet until Combined mode was restarted.
- After a few seconds of overload every connection could be cut off until Combined mode
  was restarted.
- A connection whose app stopped reading for more than about 1.5 seconds started again
  from almost no speed.
- A game's or call's UDP port stayed on a network that had been unplugged, and UDP
  packets without a checksum were dropped.
- A network's role, name, color or the main network could be undone by the next change
  in Settings.
- While renaming a network on the Dashboard the cursor left the name field, and Space or
  Enter then closed the dialog.
- Downloads: **Remove from the list** did nothing visible, and finished downloads kept
  showing a speed.

## 1.2.0 (1 November 2026)

**New: consoles and other devices on your Mobile hotspot.** A PS5, Xbox, TV or another
phone on the PC's Mobile hotspot keeps working while Combined mode is on, and NetFuse
can speed up its downloads.

- **Turn on hotspot** on the Dashboard starts the hotspot right on NetFuse. Turned on in
  Windows, the hotspot first shares the old network and has to be switched, which makes
  apps such as Steam pause their downloads for about 20 seconds.
- Settings > Mobile hotspot (shown only if the PC can run one): **Split downloads of
  hotspot devices** (off by default; off, they use only the main network) and **Keep
  the hotspot on** (on by default; Windows doesn't switch it off while a console
  sleeps).
- Rules: a new **Accelerate sites** list and a **PlayStation** preset. Plain HTTP
  downloads from these sites are fetched in parts over every download network at once,
  even when the app uses a single connection.
- NAT type 2 on PlayStation through Combined mode: one outside UDP port per app port,
  reachable by every peer. Games and calls on the PC benefit too.
- Connections labels these devices' traffic **Hotspot device**.

**New: Help & FAQ** in the sidebar, with search, tips, and a **Report a problem** guide
(Debug mode, system info without IP addresses, logs, GitHub issue).

**New: Debug mode** (Settings > App): detailed logs and a **Developer** screen with live
usage per app and network, the NAT table, connection details, the accelerator, hotspot
and forwarding state, and the log.

**Modified**

- Combined mode runs on NetFuse's own network stack, with large TCP windows, so fast
  downloads can use the full speed of your lines.

**Fixed**

- With Mobile hotspot on, turning on Combined mode could take the PC offline, because
  Windows sent NetFuse's own traffic back into NetFuse. NetFuse now turns off IP
  forwarding on your internet adapters while Combined mode runs and turns it back on
  afterwards.
- Epic Games downloads weren't split: the game data comes from Epic's install helper
  (`EpicOnlineServicesInstallHelper.exe`), which the Epic preset didn't include. If you
  added the Epic preset before, click **Epic** on the Rules screen again.
- A network with only idle connections (for example the Epic launcher's background
  connections) could get almost no new connections for several minutes.

## 1.1.0 (26 October 2026)

**New: network roles.** Each network card has a role: Everyday + downloads, Everyday
only, Downloads only, or Not used. For example, keep Ethernet for browsing, games and
calls and use a phone hotspot only for downloads.

- Downloads from boosted apps and sites, and the built-in downloader, use only networks
  whose role allows downloads. If the download network drops, they wait for it instead
  of moving to your everyday network.
- The main network and fail-over use only networks that allow everyday traffic.
- Settings > Networks has the same role menu. The old "Use" switch is replaced: on
  becomes Everyday + downloads, off becomes Everyday only.
- Site lists (Boost sites, Always main) warn when an app name such as `chrome.exe` is
  typed, since they only take site names.

**Fixed**

- Websites hung or loaded very slowly in Combined mode on PCs without IPv6, because
  NetFuse offered IPv6 that couldn't go anywhere. NetFuse now leaves IPv6 alone unless a
  network for everyday traffic really has it.
- Chrome slowed down to a crawl while another download was running. QUIC (HTTP/3)
  connections could end on a harmless network error, and short bursts were dropped.
- "Stop at the data limit" now really stops the main network once its allowance is used.
- The speed chart's labels were cut off and used odd steps.

## 1.0.0 (22 October 2026)

First public release, for Windows 10 and 11 (x64).

- Combined mode: chosen apps and sites are split across every network; everything else
  stays on the main network.
- Rules: boost apps, boost sites and always-main sites, presets for Steam, Epic and
  torrent clients, and a box to test which rule a connection would match.
- Built-in downloader: one file over all networks in blocks, with resume, Normal and
  Aggressive stream modes, a limit on connections per server, and Fix link for expired
  links.
- Dashboard with live speed per network, Connections screen, per-network speed and data
  limits, and Slow mode.
- Tray icon, start with Windows, and Combined mode turned off cleanly on quit, sign-out,
  shutdown or after a crash.
- Restore network in Settings and in the tray menu.

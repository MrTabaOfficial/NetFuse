# Privacy

NetFuse has no accounts, no telemetry, no advertising and no crash reporting. It checks
for updates only when you ask, or at start if you turn that on. It sends nothing about you or how you use it to the developer
or to anyone else.

## What stays on your computer

Everything NetFuse stores is in `%APPDATA%\NetFuse`:

| File | Contents |
|---|---|
| `settings.json` | Your settings: rules, network names and colors, limits, and suggestions you dismissed |
| `downloads.json` | Your download list: links, file names, sizes, progress |
| `usage.json` | Data used per network per day, for the data limits |
| `network-speeds.json` | The best speed each network showed in the last three days |
| `logs\netfuse.log` | Start and stop times, errors, setting changes, and how long and how fast split downloads ran on each network. At the default level it contains no links, sites or traffic. |
| `recovery.json` | Exists only while Combined mode is on; used to clean up after a crash |

Downloaded files go to the folder you choose (by default your Downloads folder).

**Installed launchers.** To offer the right presets, NetFuse reads the names of your
installed programs from the Windows registry. The list is not stored or sent.

**Epic Games.** While "Epic Games: download over plain HTTP" is on (the Epic preset turns
it on), NetFuse adds a few lines to the Epic Games Launcher's config file `Engine.ini`,
and takes them out when you turn it off. Epic's game files then travel unencrypted, so
your internet provider could see which files are downloaded. Sign-in and the store stay
encrypted.

## Network connections NetFuse makes by itself

- **Health checks:** every 10 seconds, through each network, a connection to
  `1.1.1.1:443` (Cloudflare) and `8.8.8.8:443` (Google) to measure whether the network
  works and its latency. No data is sent; the connection is closed straight away. You
  can change these servers in `settings.json` (`health_targets`).
- **Update check:** only when you click **Check for updates**, or once at each start if you
  turn on **Check for updates at start** (off by default). NetFuse asks
  `api.github.com` for the newest release. GitHub sees your IP address and NetFuse's name
  and version; nothing else about you or your PC is sent.
- **Name lookups for downloads and the update check:** sent to your main network's DNS servers, or to
  `1.1.1.1` / `8.8.8.8` if that network has none.
- **Downloads:** only to the servers in the links you add.

## Traffic in Combined mode

While Combined mode is on, your internet traffic passes through NetFuse on your
computer, which sends each connection out over one of your networks. To apply your
rules, NetFuse looks at which app opened a connection, its destination address and
port, and the site name at its start (TLS server name, HTTP Host header or an earlier
DNS answer). This happens in memory only. Traffic isn't stored, logged at the default
level, changed or decrypted.

The Connections screen shows the busiest current connections. That list is kept in
memory and is gone when NetFuse quits.

## Removing your data

Uninstall NetFuse from Windows Settings > Apps, then delete the folder
`%APPDATA%\NetFuse`.

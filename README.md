<p align="center">
  <img src="./logo.svg" alt="Moatkeeper logo" width="120">
</p>

<h1 align="center">Moatkeeper</h1>

<p align="center">
  Your portfolio. Your moat. Your data stays with you.
</p>

Moatkeeper is a desktop app for tracking your depots, transactions and dividends, and for seeing how your portfolio really performs.
Everything runs locally on your computer, in an encrypted database, with no account and no cloud.

This repository only hosts the finished downloads. **[Get the latest release](../../releases/latest).**

## Installation

Each release has one archive per platform. Every archive holds the complete app; there is no installer. Unpack it wherever you want the
app to live and start it from there.

- **Windows (x64)**: `moatkeeper-<version>-windows-x64.zip`
- **macOS (Apple Silicon)**: `moatkeeper-<version>-macos-arm64.zip`
- **Linux (x64)**: `moatkeeper-<version>-linux-x64.tar.gz`

The app needs Java 25. It uses an installed Java if it finds one, or downloads one for you on the first start.

On the first start you create a database file and choose a password. **Keep it safe**: without it, nobody can get the data back, and
there is no recovery.

The builds are **not code-signed**, so Windows and macOS warn on the first launch. Only follow the steps below for a download you
actually wanted.

### Windows

SmartScreen shows *"Windows protected your PC"* the first time you start `Moatkeeper.exe`. Choose **More info**, then **Run anyway**.

### macOS

macOS quarantines anything downloaded by a browser and may report the unsigned app as *"damaged"*. Clear the quarantine flag once, from
a terminal:

```shell
xattr -cr <path-to-Moatkeeper.app>
```

Put the app somewhere in your home folder, e.g. `~/Applications/Moatkeeper`, rather than `/Applications`: a Java runtime the app
downloads for you is stored next to it.

### Linux

Unpack the `.tar.gz` and run the `moatkeeper` binary. On Ubuntu 24.04 and its derivatives the app may abort with *"The SUID sandbox
helper binary was found, but is not configured correctly"*. Fix it once, inside the unpacked folder:

```shell
sudo chown root:root chrome-sandbox
sudo chmod 4755 chrome-sandbox
```

## Updates

Moatkeeper checks this repository once per start and shows an indicator in its header when a newer release exists. Download the new
archive and replace the old app folder; your data lives elsewhere and is kept.

## Privacy

There is no telemetry. The app's About dialog lists every server it contacts in its *Transparency* tab.

## License

MIT, see [LICENSE](./LICENSE). Moatkeeper is based on TraQuity 1.6.0 by Armin Slopek and is not affiliated with the TraQuity project.

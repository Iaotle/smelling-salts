# Smelling Salts

Brings a Philips 346E2C monitor (connected over USB-C to a Mac) back to life after the screens go to sleep. Without
it, the monitor often stays black with "No video input" when you come back to your desk.

## Install

1. Download **[SmellingSalts.pkg](https://github.com/Iaotle/smelling-salts/releases/latest/download/SmellingSalts.pkg)**
   and double-click it. macOS says it can't verify it (the package isn't signed by Apple): click **Done**.
2. Open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** next to SmellingSalts.pkg.
3. Click **Open**, enter the Mac's password, and click through the installer.

You only do this once: updates install by themselves after that.

A small flask appears in the menu bar. That's it: it starts by itself from now on and keeps itself up to date.

Needs a Mac with Apple silicon and macOS 13 or later.

## The menu

- **Monitor is working** (or what it's doing right now)
- **Revive Monitor Now** if the monitor is ever dark anyway
- **Recent Activity**: what happened lately, for example "Screens woke up and the monitor came right back"
- **Check for Updates**: it also checks by itself, at most once a day, and installs updates without asking
- **Uninstall Smelling Salts…**

## How it works

A small background service notices when the screens go to sleep and puts the monitor into a standby it wakes from
cleanly. If the monitor still doesn't show a picture after waking, the service restarts the monitor's USB-C connection,
which is what unplugging and replugging the cable does. Updates are downloaded from this page's releases and installed
only if they carry a valid signature from the release key.

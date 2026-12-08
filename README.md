# Sigma Launcher

A DayZ launcher for Windows: a server browser that reads each server's mod list,
subscribes to the mods you are missing through Steam, and starts DayZ with them.

It passes each mod as a short link (`C:\t\a`, `C:\t\b`, ...) instead of its full
Workshop path, so servers with very long mod lists still fit on DayZ's command line.

It also un-reverses the mod list, so that mods who overwrite another mods pbo's
(mostly maps) can load on the client in the same order as the server, preventing 
some bugs that stop certain mod-lists from working.

It also has a feature for a longer server description, using a mod from the 
workshop if the server runs a mod with Σ (sigma, ALT+228) in the name.

## Download

Get `sigmalaunch.exe` from the [latest release](../../releases/latest) and run it.
Steam must be running, with DayZ installed.

- The exe is not code-signed yet, so Windows SmartScreen may warn the first time:
  choose **More info**, then **Run anyway**.
- It updates itself from this repository's releases when you ask it to. Each update is
  checked against `sha256sums.txt` before it replaces the running copy.
- It never unsubscribes you from anything.

## What it writes

- A folder of short links at the root of your system drive (`C:\t`), marked as its own.
- Its settings in `%LOCALAPPDATA%\Sigma Launcher`. A saved server password is
  encrypted with Windows' own data protection.

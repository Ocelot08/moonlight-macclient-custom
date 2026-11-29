# Moonlight NL

A personal macOS fork of Moonlight (moonlight-qt), the GameStream/Sunshine
client, for streaming from a MacBook to a Windows PC running Vibepollo (a
Sunshine/Apollo fork). `README.md` describes everything this fork adds:
read it first. Upstream's own docs cover building and the base features.

## Remotes and branches

- `origin`: upstream, `moonlight-stream/moonlight-qt`. Never push there.
- `personal`: `Ocelot08/moonlight-macclient-custom`, this fork. Public.
- `mac-input-customizations`: the fork's work, on top of upstream `master`.
  Rebase or merge upstream into it when updating.

## What it adds (summary)

Branding as "Moonlight NL" (its own bundle ID, installs beside stock
Moonlight); Command/Control swap; trackpad scroll speed and tick-based
scrolling; turning AWDL off while streaming; on-screen hotkey toasts and a
hotkey list (all `Ctrl+Alt+Shift+<key>`); a battery overlay; "Run Command
(No Stream)", "Sleep PC" and "Open in Window" in the right-click menus.

## On Windows

The Windows PC is the stream host; this project is mostly reference there.

- The client changes are for macOS. Building the Mac client needs macOS,
  Xcode and Qt 6, as upstream describes.
- Upstream builds on Windows too (Qt 6, Visual Studio, `setup-deps.ps1`),
  but most of this fork's input changes are Mac-specific and untested
  there.
- What matters on the PC is the host: Vibepollo's app list. "Sleep PC"
  looks for a host app named exactly `Sleep`; "Run Command (No Stream)"
  runs any host app's command without opening a stream.

## State

Working on the Mac; the README is current as of its last commit. No open
decisions are recorded.

## Not in git: copy or redo by hand

- The Mac's passwordless `sudo` rule for `ifconfig awdl0 down` and `up`
  (in `/etc/sudoers.d/`), which the AWDL option needs. Mac only.
- A separate small AppleScript app that toggles AWDL by hand, kept outside
  this repository.
- The host's Vibepollo configuration (apps, including `Sleep`), which
  lives on the Windows PC itself.
- `build/` and `libs/` are build output and downloaded dependencies;
  they are ignored and recreated by a build.

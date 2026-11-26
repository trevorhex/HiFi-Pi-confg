# HiFi-Pi

Raspberry Pi 4 (HiFiBerryOS) + RaspiAudio HAT into a stereo receiver, used as
a Spotify Connect target.

## Problem

Spotify Connect playback dropped out often and wouldn't reliably reconnect.

## Root cause

Not WiFi. HiFiBerryOS's bundled Spotify client (`vollibrespot`, built 2023,
now unmaintained) crashes on reconnect:

```
SessionError: Connection reset by peer
error 403 for uri hm://keymaster/token/authenticated?...
thread 'main' panicked at 'cannot poll Map twice'
```

A session reset (e.g. a second client connecting) triggers a 403 on token
refresh, which crashes the process instead of retrying. Systemd restarts it,
but it crash-loops for ~40s before recovering — read as "won't reconnect."

Also fixed along the way: WiFi power-save was enabled on `wlan0`, a
secondary source of flakiness (see `wifi-powersave-off.service`).

## Fix

Replaced `vollibrespot` with actively-maintained
[`go-librespot`](https://github.com/devgianlu/go-librespot), same ALSA
mixer config and device name.

**Gotcha (Nov 2026):** the old `spotify.service` was originally only *stopped*,
not disabled, so a reboot brought vollibrespot back. Both clients then
advertised as "HiFi-Pi" and Spotify would pick one at random, so connecting
took several tries while vollibrespot crash-looped. It is now **masked**
(`systemctl mask spotify.service`), which also stops HiFiBerryOS from
re-enabling it. To undo: `systemctl unmask spotify.service`.

## Upgrading go-librespot

HiFiBerryOS itself (build 20230404) is unmaintained and gets no updates, so
go-librespot is the only part worth keeping current. Use the
`go-librespot_linux_armv6.tar.gz` asset from GitHub releases. `scp` hangs
against this Pi, so download on the Pi itself:

```sh
cd /tmp && curl -sSLO https://github.com/devgianlu/go-librespot/releases/download/vX.Y.Z/go-librespot_linux_armv6.tar.gz
tar xzf go-librespot_linux_armv6.tar.gz
cp -p /opt/go-librespot/go-librespot /opt/go-librespot/go-librespot.prev
systemctl stop go-librespot && cp go-librespot /opt/go-librespot/ && systemctl start go-librespot
journalctl -u go-librespot -n 20   # look for "running go-librespot X.Y.Z"
```

The `libasound.so.2: no version information available` warning is harmless.

## Files

- `pi-config/systemd/go-librespot.service` — the new Spotify Connect service
- `pi-config/systemd/wifi-powersave-off.service` — disables WiFi power-save on boot
- `pi-config/go-librespot/config.yml` — go-librespot config

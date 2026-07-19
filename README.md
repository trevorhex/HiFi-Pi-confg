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
mixer config and device name. Old service stopped but left installed as a
fallback.

## Files

- `pi-config/systemd/go-librespot.service` — the new Spotify Connect service
- `pi-config/systemd/wifi-powersave-off.service` — disables WiFi power-save on boot
- `pi-config/go-librespot/config.yml` — go-librespot config

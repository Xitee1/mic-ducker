# mic-ducker

Lowers music automatically while a program records from a microphone.

- Starts ducking as soon as a capture stream reads from a real input device.
  Level meters (KDE volume applet, pavucontrol) and recordings from an output monitor are ignored.
- When the last recording ends, everything fades back to its previous volume.
- Fades follow the volume scale of the KDE volume slider (the pactl percent scale).

## Modes

Set `mode` in `~/.config/mic-ducker/config.json` and restart the service.

| Mode | What is ducked |
|---|---|
| `master` (default) | The volume of the default output device. The recording program gets quieter too. If the default device changes during ducking, the old device returns to its previous volume and the new one is ducked. |
| `apps` | Every playback stream, except the streams of the recording program (a call stays audible). The device volume is not touched. Streams that start during a recording are ducked as well. |

In `apps` mode, WirePlumber restores a program's last stream volume for its next stream. If a
stream ends while ducked and the next stream of the same program starts at exactly that ducked
volume, mic-ducker uses the remembered previous volume, so the new stream returns to it after
the recording.

## Duck level

The default duck level is 20 % of the previous volume.

Change a ducked volume by hand and the ratio of the new volume to the previous volume becomes the
new duck level. In `master` mode this is the device volume (volume keys, volume knob, KDE applet),
in `apps` mode the volume of a ducked stream. One level is shared by both modes. It is saved to
`~/.config/mic-ducker/config.json`, so it survives a restart:

```json
{"mode": "master", "level": 0.35}
```

The level is limited to 0.95, so ducked streams are always at least 5 % quieter. This also applies
to a value entered in the file by hand. The volume changes made by the fades themselves do not
count as a change by hand. After the recording, the volume returns to its previous value as usual.

## Requirements

- PipeWire only, PulseAudio is not supported:
  - `pw-dump` (package `pipewire`) watches streams and devices
  - `pipewire-pulse` and `pactl` 16 or newer (package `libpulse`) read and set the volumes
- Python 3.9 or newer, standard library only
- systemd user session for automatic start

## Install

### From the AUR

```sh
paru -S mic-ducker-git
systemctl --user enable --now mic-ducker
```

### By hand

The service starts `/usr/bin/mic-ducker`. For an install in your home directory, point it to
`~/.local/bin/mic-ducker` while copying it:

```sh
install -Dm755 mic-ducker ~/.local/bin/mic-ducker
mkdir -p ~/.config/systemd/user
sed 's|^ExecStart=/usr/bin/|ExecStart=%h/.local/bin/|' mic-ducker.service > ~/.config/systemd/user/mic-ducker.service
systemctl --user daemon-reload
systemctl --user enable --now mic-ducker.service
```

Log: `journalctl --user -u mic-ducker`

## Uninstall

### From the AUR

```sh
systemctl --user disable --now mic-ducker
paru -R mic-ducker-git
rm -r ~/.config/mic-ducker
```

### By hand

```sh
systemctl --user disable --now mic-ducker.service
rm ~/.config/systemd/user/mic-ducker.service ~/.local/bin/mic-ducker
rm -r ~/.config/mic-ducker
systemctl --user daemon-reload
```

Stopping the service restores all ducked volumes to their previous value.

## Constants

At the top of `mic-ducker`:

| Constant | Default | Meaning |
|---|---|---|
| `MODE` | `"master"` | Default mode, used until a mode is set in the config file |
| `DUCK_LEVEL` | `0.20` | Default duck level, used until a level is saved in the config file |
| `MAX_LEVEL` | `0.95` | Upper limit for the duck level |
| `FADE_OUT_SECONDS` | `0.3` | Fade from full volume down to the duck level |
| `FADE_IN_SECONDS` | `1.0` | Fade from the duck level back to full volume |
| `TICK_SECONDS` | `0.025` | Fade step interval |
| `MANUAL_TOLERANCE` | `0.01` | Volume deviation counted as a change by hand |

Options override them for one run: `--level`, `--fade-out`, `--fade-in`.

For tests, `MIC_DUCKER_TEST_SINK_FILE` names a file that contains an output device name. That
device is used instead of the default device, and in `apps` mode only streams on that device
are ducked. The real default device stays unchanged.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).

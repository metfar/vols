# Volume control scripts for PipeWire / PulseAudio

Small Bash helpers for controlling the default audio sink from keyboard shortcuts, multimedia keys, macro pads, rotary knobs, or any other launcher that can execute a command.

The scripts prefer `wpctl` (PipeWire/WirePlumber) for volume changes and use `pactl` as a fallback where implemented. Desktop notifications are updated **in place** instead of piling up one notification per key press.

## Scripts

| Script | Purpose |
|---|---|
| `volup` | Increase the default sink volume by 5%. |
| `voldown` | Decrease the default sink volume by 5%. |
| `volset [percent]` | Set the volume to an explicit percentage. With no argument, sets it to 50%. |
| `volget` | Print the current state as `Audio NN%` or `Audio Muted`. |
| `volnotify` | Display or replace the current volume notification. |

## How it works

`volup`, `voldown`, and `volset` first call `wpctl`. If that command fails, they call `pactl` with the equivalent volume operation. They then invoke `~/bin/volnotify`.

`volnotify` stores the last notification ID in:

```text
$XDG_RUNTIME_DIR/volume-notify.id
```

It passes that ID back to `notify-send --replace-id`, so repeated volume changes update one transient notification instead of creating a stack of notifications.

`volget` uses `wpctl get-volume` to format the current state for `volnotify`.

## Requirements

- Bash
- `wpctl` from WirePlumber
- `notify-send` with support for `--print-id` and `--replace-id`
- Optional: `pactl` for the fallback used by `volup`, `voldown`, and `volset`

Package names vary by distribution. Common examples include WirePlumber, libnotify, and PulseAudio client utilities (or their PipeWire-compatible equivalents).

### Important compatibility note

The volume-changing scripts contain a `pactl` fallback, but `volget` itself reads the current volume with `wpctl`. Therefore the complete notification workflow still expects `wpctl` to be available. This is intentional and matches the current scripts.

## Installation

The scripts currently call each other through `$HOME/bin`, so install them there unless you also choose to modify the scripts yourself:

```bash
mkdir -p "$HOME/bin"
cp volup voldown volset volget volnotify "$HOME/bin/"
chmod +x "$HOME/bin/volup" \
         "$HOME/bin/voldown" \
         "$HOME/bin/volset" \
         "$HOME/bin/volget" \
         "$HOME/bin/volnotify"
```

If `~/bin` is not already in your `PATH`, that is only necessary when you want to invoke the scripts by name from a shell. Desktop shortcuts may point directly to their full paths.

## Usage

```bash
~/bin/volup
~/bin/voldown
~/bin/volset 35
~/bin/volset
~/bin/volget
~/bin/volnotify
```

Typical `volget` output:

```text
Audio 65%
```

or:

```text
Audio Muted
```

## Keyboard and knob bindings

These scripts are deliberately simple commands, which makes them convenient targets for desktop keyboard shortcuts and programmable input devices.

For example:

```text
Volume Up key   -> /home/YOUR_USER/bin/volup
Volume Down key -> /home/YOUR_USER/bin/voldown
Knob clockwise  -> /home/YOUR_USER/bin/volup
Knob counter-CW -> /home/YOUR_USER/bin/voldown
Preset button   -> /home/YOUR_USER/bin/volset 50
```

The exact binding procedure depends on the desktop environment, window manager, keyboard firmware, macro-pad software, or input daemon being used.

## Design notes

The project intentionally stays small and transparent:

- no resident daemon;
- no configuration file;
- no additional parser for the `wpctl` volume value;
- one notification is reused via its notification ID;
- the default audio sink is addressed through the standard PipeWire/PulseAudio aliases;
- scripts can be bound directly to physical controls.

The commented-out `notify-send` lines in some scripts are retained as historical code and are not executed.

## License

This project is licensed under the GNU General Public License, version 2 or (at your option) any later version (`GPL-2.0-or-later`). See [`LICENSE`](LICENSE).

<p align=center><b>- oOo -</b></p>

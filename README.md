# Flameshot GNOME Silent

A small Bash wrapper that suppresses the GNOME Wayland screenshot sound and visual animation when using Flameshot.

It temporarily disables GNOME event sounds and interface animations, launches the Flameshot capture interface, then restores the user's original settings when Flameshot closes.

## Why this exists

On GNOME Wayland, Flameshot cannot capture the screen as directly as it can on Windows or many X11 desktops.

Instead, it relies on GNOME's screenshot and desktop portal infrastructure. This can trigger a camera shutter sound and visual screenshot effect even when Flameshot itself does not request them.

GNOME does not currently provide a simple per-application setting to disable these effects.

This wrapper provides a practical workaround without permanently disabling GNOME event sounds or interface animations.

## Problem this solves

This project may help if you searched for:

* Flameshot GNOME screenshot sound
* Disable Flameshot shutter sound on Fedora
* Remove GNOME Wayland screenshot flash
* Flameshot makes a camera noise on GNOME
* Silent Flameshot screenshots on Wayland
* Disable screenshot animation without disabling GNOME sounds permanently
* Flameshot Print Screen shortcut on Fedora
* GNOME screenshot sound workaround
* Flameshot Wayland portal sound
* Disable camera shutter sound only while using Flameshot

## How it works

When launched, the script:

1. Checks that `gsettings` and `flameshot` are installed.
2. Reads and stores the current GNOME event-sound setting.
3. Reads and stores the current GNOME animation setting.
4. Temporarily disables event sounds and interface animations.
5. Launches `flameshot gui`.
6. Restores the original GNOME settings when Flameshot closes.

The original settings are also restored after common interruption signals such as `Ctrl+C`.

The script preserves the user's existing settings. It does not assume that sounds or animations were originally enabled.

## Requirements

* GNOME
* Wayland
* Flameshot
* Bash
* `gsettings`

The script was initially developed and tested on:

* Fedora Workstation 44
* GNOME Shell 50
* Wayland
* Flameshot 13.3

It may also work on other GNOME Wayland distributions.

## Installation

Clone the repository:

```bash
git clone https://github.com/culum-revell/flameshot-gnome-silent.git
cd flameshot-gnome-silent
```

Install the script into your local executable directory:

```bash
mkdir -p ~/.local/bin
install -m 755 flameshot-gnome-silent ~/.local/bin/flameshot-gnome-silent
```

Confirm that `~/.local/bin` is in your shell path:

```bash
printf '%s\n' "$PATH" | tr ':' '\n' | grep -Fx "$HOME/.local/bin"
```

If that command produces no output, you can still run the script using its full path:

```bash
~/.local/bin/flameshot-gnome-silent
```

## Usage

Run:

```bash
flameshot-gnome-silent
```

Or:

```bash
~/.local/bin/flameshot-gnome-silent
```

Any additional command-line arguments are passed through to `flameshot gui`.

## Assigning it to Print Screen in GNOME

Open:

```text
Settings → Keyboard → View and Customise Shortcuts → Custom Shortcuts
```

Create or edit a custom shortcut:

```text
Name: Flameshot GNOME Silent
Command: /home/culum-revell/.local/bin/flameshot-gnome-silent
Shortcut: Print Screen
```

Replace `culum-revell` with your Linux username.

If Print Screen is already assigned to GNOME's built-in screenshot tool, clear that shortcut first.

## Testing restoration

Before running the wrapper:

```bash
gsettings get org.gnome.desktop.sound event-sounds
gsettings get org.gnome.desktop.interface enable-animations
```

Launch the wrapper and close Flameshot:

```bash
flameshot-gnome-silent
```

Check the settings again:

```bash
gsettings get org.gnome.desktop.sound event-sounds
gsettings get org.gnome.desktop.interface enable-animations
```

They should match their original values.

## Important limitations

GNOME event sounds and interface animations are disabled globally for the short period that the Flameshot capture interface is open.

This means another application may briefly miss an event sound or animation during that window.

The script restores the original settings after:

* Normal completion
* `Ctrl+C`
* `SIGHUP`
* `SIGINT`
* `SIGTERM`

No shell script can perform cleanup after `SIGKILL`, for example:

```bash
kill -9
```

Cleanup also cannot run after sudden power loss or a forced system shutdown.

If manual restoration is ever required, run:

```bash
gsettings set org.gnome.desktop.sound event-sounds true
gsettings set org.gnome.desktop.interface enable-animations true
```

If your original settings were different, restore them to their previous values instead.

## Uninstallation

Remove the installed script:

```bash
rm ~/.local/bin/flameshot-gnome-silent
```

Then remove or update the associated GNOME keyboard shortcut.

## Contributing

Bug reports, compatibility results and improvements are welcome.

When reporting an issue, include:

* Linux distribution and version
* GNOME Shell version
* Wayland or X11 session type
* Flameshot version
* The behaviour you observed

Useful commands include:

```bash
echo "$XDG_SESSION_TYPE"
gnome-shell --version
flameshot --version
```

## Licence

Released under the [MIT Licence](LICENSE).

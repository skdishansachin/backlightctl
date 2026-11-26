# backlightctl

Event-based backlight control for Linux. It reads and writes display brightness through sysfs and can watch for changes without relying on polling.

## Installation

Install the [Zig 0.17.x](https://ziglang.org/download/#release-0.17.1) compiler, then build and install:

```sh
zig build --release=small
sudo install -Dm755 zig-out/bin/backlightctl /usr/local/bin/backlightctl
sudo install -Dm644 contrib/90-backlight.rules /etc/udev/rules.d/90-backlight.rules
sudo udevadm control --reload-rules
sudo udevadm trigger --subsystem-match=backlight
```

The udev rule grants the `video` group permission to write to the brightness file. This lets you use `backlightctl set` without `sudo`. If your user is not already in the `video` group, add them:

```sh
sudo usermod -aG video "$USER"
```

Log out and back in for the group change to take effect.

## Brightness keys

Bind your brightness keys to `backlightctl set` in your Wayland compositor. For example, in Hyprland:

```ini
bindel = , XF86MonBrightnessUp, exec, backlightctl set +5%
bindel = , XF86MonBrightnessDown, exec, backlightctl set 5%-
```

Other compositors can use equivalent key bindings.

## Monitoring

By default, `backlightctl monitor` emits machine-readable output in the same format as `backlightctl get`. You can parse it for use in scripts or other tools.

If you use Quickshell, see the [Backlight.qml module](https://github.com/skdishansachin/dotfiles/blob/main/quickshell/Backlight.qml) for a status-bar integration example.

## License

MIT. See [LICENSE](LICENSE).

# Waybar configuration

A GTK/Waybar status bar with a translucent black background, scrollable laptop controls, and Nerd Font icons.

## Display controls

The screen color-temperature module sits directly after the brightness module; the existing CPU temperature is still shown in °C.

| Control | Action |
| --- | --- |
| Brightness | Scroll up/down: 1% |
| Color temperature (K) | Scroll up: +100 K (cooler); scroll down: −100 K (warmer) |
| Color temperature middle-click | Reset to 6500 K |
| Volume | Scroll up/down: 1% |

The color-temperature module expects the Home Manager `wlsunset-temperature` compatibility helper on Waybar's PATH. With the companion nixos-dotfiles change, it uses persistent state and a single running hyprsunset daemon via IPC (the command name is unchanged). Reset uses the compositor's identity transform rather than restarting a gamma client.

Both scroll fields route through `waybar-display-scroll` when available. It claims a gesture for the first field for 350 ms, drops overlapping events rather than queuing restarts, and leaves hardware backlight independent from color temperature. A smooth-scroll threshold of 2.0 and a visible hover target help discrete wheel/touchpad behavior. Older installations fall back to direct brightnessctl and the existing temperature helper, without the cross-field guard.

The display is refreshed after Waybar scroll/click events and polled every five seconds so keyboard changes are reflected too. The module is hidden if the helper is not installed. Check the helper with:

```sh
wlsunset-temperature get
systemctl --user status desktop-color-temperature.service
```

If the helper works in the terminal but is missing in Waybar's systemd environment, update the user manager's PATH and restart Waybar:

```sh
systemctl --user import-environment PATH
systemctl --user restart waybar.service
```

Memory displays available RAM and available swap in GiB (no used/total split). Hover for full usage details. Disk is shown without a decorative icon; CPU and screen temperatures retain their units but no decorative icons. Battery percentages are shown as bare numbers, with charge-dependent normal and charging glyphs.

## Keyboard and time

The Hyprland language module listens to layout changes and shows EN/RU for the existing Alt+Shift shortcut. If multiple keyboards conflict, use the main keyboard name from `hyprctl devices` as `keyboard-name` in the language module.

Caps Lock is dim when unlocked and highlighted when locked. The keyboard-state module listens to both keycode 29 (physical Left Ctrl, which becomes Caps Lock under `ctrl:swapcaps`) and keycode 58 (normal physical Caps). It requires read access to the appropriate input device; the existing NixOS configuration already includes the input group. If the automatic device selection is incorrect, set `device-path` to the actual keyboard (look in `/dev/input/by-path/` for an event-kbd link). With the swapcaps mapping, press physical Left Ctrl to toggle Caps Lock, not physical Caps Lock. The bar's local clock includes an abbreviated weekday.

## Font

Use Nerd Fonts v3. On NixOS the font can be installed system-wide:

```nix
fonts.packages = [ pkgs.nerd-fonts.jetbrains-mono ];
```

If the font is already installed this is unnecessary. Verify with `fc-match "JetBrainsMono Nerd Font"`. The battery icons use Material Design glyphs included in Nerd Fonts v3, including separate capacity-dependent charging icons.

## Black glass

The entire Waybar window uses an RGBA black background at 58% opacity in `style.css`; the labels and icons remain opaque. Change the alpha in `window#waybar` to adjust the tint (0 = fully transparent; 1 = solid).

This works without any Hyprland changes. Real background blur is optional and handled by the compositor, not GTK CSS. For the Hyprland configuration syntax using named rule blocks (0.53-era `hyprland.conf`), add:

```ini
layerrule {
    name = waybar-glass
    match:namespace = ^waybar$
    blur = on
    ignore_alpha = 0.1
}
```

Check the actual layer namespace with `hyprctl layers`, ensure compositor blur is enabled, then run `hyprctl reload`. On other Hyprland versions use the corresponding layer-rule syntax. Omit blur for the lowest rendering workload, particularly with an animated wallpaper.

## NixOS / Home Manager deployment

The companion nixos-dotfiles change declares this repository as a non-flake input called `waybar-config`. It is still pinned reproducibly in `flake.lock`, without a manual revision or SHA-256 in `home.nix`.

After both PRs are merged, in the nixos-dotfiles checkout run:

```sh
nix flake update waybar-config
sudo nixos-rebuild switch --flake .#nixos-btw
systemctl --user restart waybar.service
journalctl --user -u waybar.service -b -n 50 --no-pager
```

Commit the updated `flake.lock` if desired. If migrating an older configuration that still uses fetchFromGitHub, update its pin or apply the dotfiles changes first.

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

The color-temperature module expects the existing Home Manager `wlsunset-temperature` helper to be on Waybar's PATH. It calls `get`, `cooler`, `warmer`, and `reset`, so it shares the persisted value and service with the Hyprland shortcuts. It does not launch a second wlsunset process.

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

Memory displays available RAM and used/total swap, in GiB. Hover to see complete RAM and swap usage, including available swap. When swap is disabled, the swap total is zero.

## Font

Use Nerd Fonts v3. On NixOS the font can be installed system-wide:

```nix
fonts.packages = [ pkgs.nerd-fonts.jetbrains-mono ];
```

If the font is already installed this is unnecessary. Verify with `fc-match "JetBrainsMono Nerd Font"`. The battery and persistent-storage icons use Material Design glyphs included in Nerd Fonts v3 rather than emoji or legacy Font Awesome battery glyphs.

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

If Home Manager fetches this repository with `pkgs.fetchFromGitHub`, the installed config is pinned. After merging a change, select the desired commit on main and recompute its unpacked hash (do not reuse the previous hash):

```sh
rev=$(git ls-remote https://github.com/misssglory/waybar-config.git refs/heads/main | cut -f1)
printf 'rev: %s\n' "$rev"
nix-prefetch-url --unpack "https://github.com/misssglory/waybar-config/archive/$rev.tar.gz"
```

Set `rev` to the printed commit and `sha256` to the returned hash in the existing Home Manager `fetchFromGitHub` block. Then rebuild or activate Home Manager and restart the bar:

```sh
systemctl --user restart waybar.service
journalctl --user -u waybar.service -b -n 50 --no-pager
```

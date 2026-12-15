# Gaming

The `steam` role installs Steam from Flathub (user install) with the `gamescope` and `MangoHud`
layers. The sandbox ships its own Mesa, 32-bit included, so no RPM Fusion nor multilib. The image
adds `steam-devices` for controller and VR udev rules.

Proton-GE: install the `com.valvesoftware.Steam.CompatibilityTool.Proton-GE` flatpak.

Upscaling, in the launch options:

```
gamescope -W 1280 -H 720 -w 1920 -h 1080 -F fsr -f -- %command%
```

## Ankama

The `ankama` role downloads the Ankama Launcher v2 AppImage into `~/Applications` (`appimage_dir` in
`group_vars/all.yml`) and adds a desktop entry for the launcher (Super+D). The image ships
`fuse` and `fuse-libs`, as the AppImage runtime needs `fusermount` and `libfuse.so.2`.

The role only installs: the launcher updates itself in place, so it never overwrites the file. To
reinstall, delete `~/Applications/ankama-launcher.AppImage` and run `dotfiles -t ankama`.

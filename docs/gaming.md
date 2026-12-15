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

The `ankama` role downloads two AppImages into `~/Applications` (`appimage_dir` in
`group_vars/all.yml`) and adds a desktop entry for each one (Super+D):

- the Ankama Launcher v2 (`ankama-launcher.AppImage`);
- [Ganymede](https://ganymede-app.com/about), a guide companion for Dofus
  (`ganymede.AppImage`), from the latest GitHub release.

The list is in `ankama_appimages` (`roles/ankama/defaults/main.yml`). The image ships `fuse` and
`fuse-libs`, as the AppImage runtime needs `fusermount` and `libfuse.so.2`.

The role only installs: both apps update themselves in place, so it never overwrites the files. To
reinstall one, delete its file in `~/Applications` and run `dotfiles -t ankama`.

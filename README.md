# MetroExodusVR-Linux

A community-maintained **Linux installation and compatibility guide** for [MetroExodusVR](https://github.com/RippeR37/MetroExodusVR), the Metro Exodus VR mod by **RippeR37**.

This repository is a documentation fork, **not a native Linux port or a source-code fork of the mod**. MetroExodusVR runs as Windows software through Proton. The mod's source code is not included here.

**Download the mod from the [original project's releases](https://github.com/RippeR37/MetroExodusVR/releases).**

<p align="center">
  <img src="https://github.com/RippeR37/MetroExodusVR/blob/master/resources/header.png?raw=true" alt="Metro Exodus VR header"/>
</p>

## Status and tested configuration

The manual process below was tested successfully with **MetroExodusVR v0.9.3**, **GE-Proton 11-14** and **Stereo** rendering. It is not a guarantee for other systems or later releases.

| Component | Tested setup |
| --- | --- |
| Operating system | Arch Linux, Sway / Wayland |
| CPU | AMD Ryzen 7 5800XT |
| GPU | AMD Radeon RX 9070 XT (Mesa RADV) |
| Headset | Steam Frame, via SteamVR |
| OpenXR runtime | SteamVR through Wine OpenXR |
| Game | Metro Exodus **Standard Edition**, Steam AppID `412020` |
| VR mod | MetroExodusVR `0.9.3` |
| Proton | `GE-Proton11-14` |
| Rendering mode | **Stereo** (working) |

**Rendering note:** **Performance (AER+)** caused right-eye lag/jitter in the 3D world during head movement on the tested system. In the final **v0.9.3 / GE-Proton11-14** setup, switching to **Stereo** eliminated both the right-eye lag/jitter and the image swimming/distortion. The cause of the AER+ problem is not known.

## Requirements

- A legitimate **Metro Exodus Standard Edition** installation on Steam. **Enhanced Edition is not supported by the upstream mod.**
- Steam for Linux with Proton enabled for the game.
- SteamVR running with its OpenXR runtime selected.
- A working VR headset connected to SteamVR.
- A Proton installation. **GE-Proton11-14** is the version confirmed in this guide.
- The Windows MetroExodusVR release from the upstream project.

The instructions below assume a Steam installation. Other stores have not been tested with this Linux method.

## Manual installation

1. In Steam, install the **Windows / Standard Edition** of Metro Exodus (AppID `412020`). In **Properties → Compatibility**, force the use of a Proton compatibility tool.
2. Launch the **unmodified game once**, then exit, so Steam creates its compatibility prefix.
3. Install **GE-Proton11-14** if it is not already available in Steam. A common location is `$HOME/.steam/steam/compatibilitytools.d/GE-Proton11-14/`.
4. Download MetroExodusVR from [RippeR37's releases](https://github.com/RippeR37/MetroExodusVR/releases). Extract the archive somewhere under your home directory. For example, use `$HOME/Downloads/MetroExodusVR/`.
5. Start SteamVR and check that **SteamVR is the active OpenXR runtime**.
6. Create the game-location configuration described below. This was required because the launcher did not automatically locate the game inside Proton.
7. Launch the mod with the command below, using **the same compatibility prefix as Metro Exodus**.
8. In the game, open **Options → VR → Graphics** and select **Stereo** rendering.

### Game detection workaround: `config.yaml`

Create `config.yaml` in the extracted `MetroExodusVR` directory. The following example uses a **placeholder path**. Replace it with the location of your game:

```yaml
game:
  exe: 'Z:\path\to\SteamLibrary\steamapps\common\Metro Exodus\MetroExodus.exe'
  args:
    - "-force_rapi"
    - "2"
  envs:
    SteamAppId: "412020"
```

**Change the `exe` path** to your own installation. Proton/Wine exposes Linux files through `Z:\`, so, for example, `/path/to/Metro Exodus/MetroExodus.exe` becomes `Z:\path\to\Metro Exodus\MetroExodus.exe`.

This workaround was supplied by the mod's developer during troubleshooting; it is not a general requirement for every Proton setup.

### Launch command

This command follows the tested launch method and uses `$HOME` for standard user directories. It assumes Metro Exodus is installed in Steam's default library and MetroExodusVR is extracted to `$HOME/Downloads/MetroExodusVR`. Change the Steam library path if your game is installed on another drive.

```bash
cd "$HOME/Downloads/MetroExodusVR" && STEAM_COMPAT_DATA_PATH="$HOME/.steam/steam/steamapps/compatdata/412020" STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.steam/steam" SteamAppId=412020 SteamGameId=412020 "$HOME/.steam/steam/compatibilitytools.d/GE-Proton11-14/proton" run ./versions/0.9.3/MetroExodusVR-launcher.exe --config "Z:\\home\\$USER\\Downloads\\MetroExodusVR\\config.yaml" --console
```

Important details:

- `STEAM_COMPAT_DATA_PATH` must point to **Metro Exodus's existing Steam compatdata folder**. The default Steam library is shown above; games installed on another drive may have their compatdata there. Do not use a new, unrelated prefix.
- `STEAM_COMPAT_CLIENT_INSTALL_PATH` points to the Steam client installation.
- `SteamAppId` and `SteamGameId` identify Metro Exodus as `412020`.
- `./versions/0.9.3/MetroExodusVR-launcher.exe` is the launcher path from the tested release. Check the extracted version directory if using a different release.
- `--config` takes a **Wine-style path** to the YAML file. In the command above, Bash expands `$USER` in that path. `--console` displays launcher output.
- Keep Steam and SteamVR running while launching.

You can find Steam library locations in **Steam → Settings → Storage**. Linux Steam installations and Proton directories vary; do not assume the sample paths apply to your system.

## Troubleshooting

| Symptom | Tested finding or next check |
| --- | --- |
| Launcher cannot find Metro Exodus | Supply the full executable path with `config.yaml` as shown above. |
| DirectX error or failure during startup | Some earlier GE-Proton builds failed during testing. **GE-Proton11-14** launched successfully. This does not identify the underlying DirectX cause. |
| Right-eye 3D-world jitter in AER+ during head movement | Try **Stereo** under **Options → VR → Graphics**. Stereo eliminated the right-eye jitter in the tested v0.9.3 / GE-Proton11-14 setup. |
| Heavy distortion or swimming in Stereo | Earlier tests showed image swimming/distortion. In the final **v0.9.3 / GE-Proton11-14** setup, **Stereo eliminated the distortion and right-eye lag/jitter**. The cause of the earlier distortion is not known. |
| Game launches on the monitor but not in the headset | Confirm SteamVR is running, SteamVR is the active OpenXR runtime, and the game and mod use the intended Proton prefix. |
| Game or config file not found | Verify Linux paths and their `Z:\` Wine equivalents. |

Do not assume all right-eye issues are caused by DXVK: a GE-Proton DXVK build containing a previously reported synchronization fix was tested, but AER+ jitter remained. SteamVR frame submission, mod rendering and eye-specific history have not been isolated as the cause.

## Updates and version compatibility

The original mod includes an updater. This guide documents a **specific verified combination**, not every future mod or Proton release. After an update, check the installed `versions/` subdirectory and adjust the launch command if necessary.

If a new version causes a regression, record the MetroExodusVR, Proton, SteamVR and Mesa versions and compare with the working setup above.

## Alternative community Linux installer

[matul/metro-exodus-vr-linux on GitLab](https://gitlab.com/matul/metro-exodus-vr-linux) offers a different installation workflow.

**That installer was not used or tested** for the working setup documented here. Review its instructions separately before using it.

## Upstream features and controls

For the mod's features, VR controller bindings, settings, supported game versions and gameplay instructions, see the [original MetroExodusVR README](https://github.com/RippeR37/MetroExodusVR#readme). The original mod currently supports the main campaign; check upstream for changes to DLC support.

## Credits and support

- **MetroExodusVR and its VR functionality:** [RippeR37](https://github.com/RippeR37/MetroExodusVR).
- **Linux testing and documentation:** this community-maintained fork.
- **Upstream bug reports and discussion:** [GitHub issues](https://github.com/RippeR37/MetroExodusVR/issues) and [MetroExodusVR Discord](https://discord.gg/zxtcdbTjDF).
- **Support the original developer:** [Buy Me a Coffee](https://buymeacoffee.com/RippeR37) or [Ko-fi](https://ko-fi.com/RippeR37).

This is an unofficial community guide. It is not affiliated with or endorsed by RippeR37, 4A Games or Deep Silver. Metro Exodus and related assets and trademarks belong to their respective owners.

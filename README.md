# Fantasy Asymmetric RTS — Playable Demo

Self-contained playable demo builds (Elves vs. Goblins Vertical Slice). No Godot or .NET installation is required.

## Download Latest Demo (`v0.4.0-demo`)

Go to the **[Releases Page](https://github.com/Kordelain/Rpg-demo/releases/tag/v0.4.0-demo)** and download the archive for your OS:

- **Windows (`x86_64`):** [`FantasyRtsDemo-v0.4.0-windows-x86_64.zip`](https://github.com/Kordelain/Rpg-demo/releases/download/v0.4.0-demo/FantasyRtsDemo-v0.4.0-windows-x86_64.zip)
  - Unzip the entire archive (keep `FantasyRtsDemo.exe` and `data_GodotClient_windows_x86_64/` in the same folder) and double-click `FantasyRtsDemo.exe`.
  - If Windows SmartScreen warns about an unsigned executable, click **More info → Run anyway**.
- **Linux (`x86_64`):** [`FantasyRtsDemo-v0.4.0-linux-x86_64.zip`](https://github.com/Kordelain/Rpg-demo/releases/download/v0.4.0-demo/FantasyRtsDemo-v0.4.0-linux-x86_64.zip)
  - Unzip the entire archive (keep `FantasyRtsDemo.x86_64` and `data_GodotClient_linuxbsd_x86_64/` in the same folder), then run:
    ```bash
    chmod +x FantasyRtsDemo.x86_64
    ./FantasyRtsDemo.x86_64
    ```

## Controls

| Input | Action |
| :--- | :--- |
| `WASD` / Arrow Keys | Pan camera |
| Mouse Wheel | Smooth 3D cutaway zoom (`Surface ↔ Underground`) |
| `Tab` / Dual Minimap | Instant `Surface ↔ Underground` layer flip or jump |
| Left-Click / Drag | Select unit(s) or place selected building blueprint |
| Right-Click | Smart command (Cross-layer Move, Gather, Build, Attack, Scavenge/Capture, Drop off) |
| `Esc` | Cancel placement / Open or resume Launch Menu |
| `F1` / `F2` | Switch between Elves & Goblins *(Sandbox mode only)* |

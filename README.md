# Fantasy Asymmetric RTS — Playable Demo

Self-contained playable demo builds (Elves vs. Goblins Vertical Slice). No Godot or .NET installation is required.

## Download Latest Demo (`v0.5.1-demo`)

Go to the **[Releases Page](https://github.com/Kordelain/Rpg-demo/releases/tag/v0.5.1-demo)** and download the archive for your OS:

- **Windows (`x86_64`):** [`FantasyRtsDemo-v0.5.1-windows-x86_64.zip`](https://github.com/Kordelain/Rpg-demo/releases/download/v0.5.1-demo/FantasyRtsDemo-v0.5.1-windows-x86_64.zip)
  - Unzip the entire archive (keep `FantasyRtsDemo.exe` and `data_GodotClient_windows_x86_64/` in the same folder) and double-click `FantasyRtsDemo.exe`.
  - If Windows SmartScreen warns about an unsigned executable, click **More info → Run anyway**.
- **Linux (`x86_64`):** [`FantasyRtsDemo-v0.5.1-linux-x86_64.zip`](https://github.com/Kordelain/Rpg-demo/releases/download/v0.5.1-demo/FantasyRtsDemo-v0.5.1-linux-x86_64.zip)
  - Unzip the entire archive (keep `FantasyRtsDemo.x86_64` and `data_GodotClient_linuxbsd_x86_64/` in the same folder), then run:
    ```bash
    chmod +x FantasyRtsDemo.x86_64
    ./FantasyRtsDemo.x86_64
    ```

## Controls

| Input | Action |
| :--- | :--- |
| `WASD` / Arrows / Mouse Edge | Pan camera |
| `Space` | Center on selected unit(s) / Hold to follow across Surface & Underground |
| Mouse Wheel | Smooth 3D cutaway zoom (`Surface ↔ Underground`) |
| `Tab` / Click Cave Arch / Minimap LMB | Instant `Surface ↔ Underground` switch or jump |
| Minimap Right-Click (`Surface` or `Underground`) | Move selected unit(s) or set Rally Point for selected Manor / Breeding Pit |
| Left-Click / Drag | Select unit(s), owned building, scouted resource node, or visible enemy |
| Right-Click | Context command (move, gather, build, remote equip, attack/capture, breed, rally) |
| `Esc` | Cancel placement / Open Launch Menu (`Resume` & `Quit Game`) |
| `F11` / `Alt+Enter` | Toggle Fullscreen / Windowed |
| `F1` / `F2` | Switch between Elves & Goblins *(Sandbox mode only)* |

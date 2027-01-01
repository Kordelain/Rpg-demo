# Fantasy RTS — Playable Demo (`v0.5.3-demo`)

Standalone, login-free playable demo releases of our asymmetric 2-layer 3D Fantasy RTS (**Elves [Surface] vs. Goblins [Underground]**), built with Godot 4.8 (.NET / C#).

> **Download the latest build from the [Releases](https://github.com/Kordelain/Rpg-demo/releases) page** — no GitHub login or runtime installation required!

## How to Run
- **Windows (`FantasyRtsDemo-v0.5.3-windows-x86_64.zip`):** Extract all files to a folder and double-click `FantasyRtsDemo.exe`.
- **Linux (`FantasyRtsDemo-v0.5.3-linux-x86_64.zip`):** Extract all files and run `./FantasyRtsDemo.x86_64`.

## Highlights (`v0.5.3-demo`)
- **Smooth AoM-Inspired Gathering & Controls:** Universal 50% fallback gathering for civilians, distance-capped (`18` tile) smart auto-equip chain (`Ctrl+RMB` keeps current gear), auto-gather after constructing Farms/drop-offs, zero redundant re-equip (auto drop-off / safe-train / garrison), one-click RMB role call, `D` Garrison / `O` Ungarrison All, line-of-sight path smoothing, and soft friendly unit separation.
- **Crisp 3D Targeting & Universal Building Tooltips:** Exact 3D Ray-AABB building & resource hitboxes with ray-depth tiebreaking (fixing tall Town Center selection from any angle), subtle 3D hover highlights under cursor, and clear building descriptions/tooltips on every friendly & visible enemy structure.
- **Two-Layer World:** Surface (Elves) and Underground (Goblins) connected by cave tunnels (`Tab`, click tunnel, or right-click tunnel with units to send them through), with dual 2-layer Fog of War and persisted enemy building memory.
- **Dynastic Breeding & Genetics (`[B]`):** Dedicated Breeding Management Menu with 4-stat genetic bars (`ATH / INT / VIT / FRT`), trait/defect tags, physical in-building conception with fertility rolls, pregnancy confinement until birth, automatic return-to-work after breeding/birth, Goblin non-monogamous multi-partner pairing, and 3-generation Variant Lineages (`Wood Elf`, `Dark Elf`, `Nereid` / `Hobgoblin`, `Grindylow`, `Imp`).
- **1-HP Stun Capture & Corpse Economy:** Captive Elf females can be rescued (capturing all females no longer ends the bloodline); lethal attacks while chased by a Goblin Scavenger stun females at 1 HP for 3s; Scavengers carry captives to Breeding Pits (killing the Scavenger frees her) where you can breed or execute them into corpses for the Butchery.
- **Modes:** Skirmish vs. AI (Elves or Goblins), Sandbox (control both factions with `F1`/`F2`), and LAN/Direct-IP Multiplayer (`Host` / `Join`).

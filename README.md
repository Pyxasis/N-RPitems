# N-RPitems

N-RPitems adds simple roleplay items to an EXILED SCP: Secret Laboratory server.

## Features

### Tazer

The Tazer uses the COM-15 model but deals no damage. A successful hit drops the target's held item, prevents movement for the configured duration, and displays a **Tazered** warning.

- One round per reload
- Drops the target's held item on a successful hit
- Ten-second movement lock by default
- Seven-second reload countdown by default
- Must stay equipped during the reload
- Ready to fire immediately when the countdown ends

### Defibrillator

The Defibrillator uses the medkit model. Use it beside a recoverable body to start a revive.

- Five-second revive countdown by default
- Must stay equipped during the revive
- Consumed only after a successful revive
- Revived players return with configurable health

### Bandage

The Bandage also uses the medkit model. Use it near an injured living player to apply gradual healing.

- Visible treatment countdown
- Healing amount and duration are configurable
- Consumed when treatment starts

Each item displays a short identification hint when equipped.

### Chaos Hacking Tool

The Chaos Hacking Tool uses a Chaos keycard with no door permissions of its own. Use it on a closed door to open it, an open door to close it, or a locked locker chamber to open the container.

- Three successful hacks per tool by default
- Tool is destroyed after its final successful hack
- Keep it equipped while hacking
- Moving during the countdown cancels the hack without using a charge

### Smoke Grenade

The Smoke Grenade uses the flashbang model. Its detonation is replaced by a visual SCP-244-style smoke cloud.

- No flash effect
- No smoke damage or slowdown
- Lasts two minutes by default
- Give it with `rpitems give <player id> smoke`

### Night Vision Goggles

The Night Vision Goggles use the SCP-1344 model. Use them to put them on and create a green client-side light that only the wearer sees. Use them again, or drop them, to remove the light.

- No SCP-1344 effects
- Requires Thaumiel Map Editor on the server
- The client-side light is parented to the wearer when it spawns

### Shank

The Shank uses the SCP-1509 model.

- Five melee damage by default
- Damage is limited by the plugin
- No shield or AHP gain while held

## Remote Admin command

Give an item with:

```text
rpitems give <player id> <tazer|defib|bandage|hackcard|shank|smoke>
```

Examples:

```text
rpitems give 3 tazer
rpitems give 3 defib
rpitems give 3 bandage
rpitems give 3 hackcard
rpitems give 3 shank
rpitems give 3 smoke
rpitems give 3 nvg
```

## Installation

1. Install EXILED on the server.
2. Put `N-RPitems.dll` in `%AppData%\EXILED\Plugins`.
3. Restart the server.
4. Edit the generated EXILED configuration after the first start if desired. `config-example.yml` shows the available settings.

### Thaumiel Map Editor for NVG

The Night Vision Goggles need [Thaumiel Map Editor](https://github.com/Thaumiel-Team/ThaumielMapEditor/releases/latest) for their wearer-only light.

1. Download the latest TME release.
2. Put `ThaumielMapEditor.dll` in `%AppData%\SCP Secret Laboratory\LabAPI\plugins\global`.
3. Extract `Toolgun-Dependencies.zip` from the same release and copy its `plugins\global` and `dependencies\global` files to the matching LabAPI folders.
4. Restart the server.

The ToolGun DLL itself is optional for N-RPitems, but useful if you want to edit maps with TME.

## Configuration

```yaml
is_enabled: true
tazer_duration: 10
tazer_reload_seconds: 7
defibrillator_use_seconds: 5
defibrillator_range: 3
defibrillator_health: 40
bandage_range: 3
bandage_heal_amount: 35
bandage_heal_duration: 5
hacking_duration: 10
hacking_tool_uses: 3
hacking_move_cancel_distance: 0.25
smoke_duration: 120
shank_damage: 5
```

## License

Released under [The Unlicense](LICENSE).

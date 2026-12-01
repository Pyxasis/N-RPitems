# N-RPitems

N-RPitems adds three simple roleplay items to an EXILED SCP: Secret Laboratory server: a non-lethal Tazer, a Defibrillator, and a Bandage.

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

## Remote Admin command

Give an item with:

```text
rpitems give <player id> <tazer|defib|bandage>
```

Examples:

```text
rpitems give 3 tazer
rpitems give 3 defib
rpitems give 3 bandage
```

## Installation

1. Install EXILED on the server.
2. Put `N-RPitems.dll` in `%AppData%\EXILED\Plugins`.
3. Restart the server.
4. Edit the generated EXILED configuration after the first start if desired.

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
```

## License

Released under [The Unlicense](LICENSE).

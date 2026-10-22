Each cheat in the panel holds one number at a fixed value. To add one, put another entry into the list in `Cheats.Load`:

```csharp
new(config, "UnlimitedSomething", "SomethingBefore",
    "Unlimited something", "Your something stays at 100. Switching off gives back what you had.",
    lockedValue: 100,
    read: () => GameEvents.Player?.something,   // null while no game is loaded
    write: value => GameEvents.Player.something = (int)value,
    redraw: hud => hud.RefreshSomething()),
```

- The first two strings are the config keys for the switch and for the value from before. Don't rename them once people use the cheat: they would lose their stored values.
- `read` returns null while there's no game, which tells the cheat to leave things alone. `GameEvents.Player` from the [Mod Library](https://github.com/Mindus1/lawgivers2-mod-library) is null then, so the `?.` chain does that for you.
- `write` sets the number, and `redraw` tells the HUD to show it. The HUD doesn't notice on its own.

The panel picks up the new cheat by itself, with its switch, label and description.

## Where the numbers are

| What | Where |
|---|---|
| The local player | `GameEvents.Player`, a `ClientData` |
| Action points | `ClientData.actions`, an `ActionPoints` with `points` and `Max` |
| Party money | `ClientData.Party.money` and `ClientData.Party.black`, each a `Fund` with a `value` |
| Redrawing the HUD | `UIGame.RefreshPartyActionPoints()`, `RefreshPartyMoney()`, `RefreshPartyBlack()` |

For anything else, [Il2CppDumper](https://github.com/Perfare/Il2CppDumper) on the game's `GameAssembly.dll` gives you the game's classes to search through.

Writing the number every frame catches every way the game changes it. Patching the game's methods that change it is tempting, but there are many of them and it's easy to miss one.

| Cheat | What it does |
|---|---|
| Unlimited action points | Keeps your action points at 9. The game normally gives you up to 3. |
| Unlimited money | Keeps your party's money at 1T. |
| Unlimited black money | Keeps your party's black money at 1T. |

The padlock in the HUD is open while any cheat is on, including [[relation editing|Editing party relations]], and closed otherwise.

## How they hold the value

While a cheat is on, the Cheat Menu puts the number back every frame. That way it doesn't matter how the game changes it: spending money, ending a turn, an event. You can spend as much as you like, and a moment later it's back at 1T.

## Getting your old values back

When you switch a cheat on, it remembers the number you had. When you switch it off, you get exactly that number back, no matter what happened in between.

The switches and the remembered numbers are stored in `BepInEx\config\mindus.lawgivers2.cheatmenu.cfg`, so a restart in between changes nothing. The cheats you leave on stay on the next time you play.

The remembered number belongs to the game you switched the cheat on in. If you load a different save while a cheat is on and then switch it off there, that save gets the number from the first one. Switch cheats off before loading another save if that matters to you.

Switching a cheat on or off while no game is loaded only flips the switch: there's nothing to remember or give back yet.

## Saving

The game saves whatever the numbers are when it saves. If a cheat is on at that moment, the cheated values end up in your save. Ending a turn saves too.

## Switching the mod off

You can switch the Cheat Menu off in the MODS menu without restarting, if you have the [Mod Manager](https://github.com/Mindus1/lawgivers2-mod-manager). That switches every cheat off, gives you your old values back and hides the padlock.
